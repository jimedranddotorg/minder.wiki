# Core Internals (Freestanding C++17)

> **In Plain Words:** Writing C++ inside an operating system kernel is completely different from writing normal desktop C++. You cannot use `std::vector`, `new`, `try/catch`, or static global constructors because the C++ runtime library (`libstdc++` / `libc++`) does not exist in kernel space. Minder solves this by building a small, rock-solid foundation in `core/` that compiles down to plain machine code on every OS.

---

## 1. Freestanding C++17 Rules Enforced in `core/`

Every translation unit in `core/*.cpp` compiles with:

- `-ffreestanding -nostdinc` (only the compiler's own `<stdint.h>`, `<stddef.h>`, `<stdarg.h>`, `<stdbool.h>`)
- `-fno-exceptions -fno-rtti` (no stack-unwinding tables, no `typeinfo`, no vtable bloat)
- `-fno-threadsafe-statics -fno-use-cxa-atexit` (no `__cxa_guard_acquire` or global `.init_array` / `.ctors`)
- `-fno-unwind-tables -fno-asynchronous-unwind-tables` (no `.eh_frame`)

CI verifies every compiled `core/*.o` object with `nm -u` and `readelf -S` under both GCC and Clang to guarantee zero `__cxa_*`, `_Zn*` (`operator new`), `_Zd*` (`operator delete`), `_ZTV*` (vtables), or `_Unwind_*` symbols ever slip in.

---

## 2. Core Building Blocks (`core/types.hpp` & `core/containers.hpp`)

```text
  +-------------------------------------------------------------------+
  |  types.hpp                                                        |
  |  - PlacementTag + explicit knew<T>() / kdelete() via PAL alloc    |
  |  - Optional<T>, UniquePtr<T>, ScopeGuard<Fn>                      |
  |  - Atomic<T> (__atomic_* builtins)                                |
  |  - RefCounted + RefPtr<T> (intrusive Arc<T>, ACQ_REL release)     |
  |  - SpinLock / SpinLockGuard, Mutex / MutexGuard, CondVar          |
  +-------------------------------------------------------------------+
  |  containers.hpp                                                   |
  |  - IntrusiveList<T, Member> (O(1) push/remove, zero allocations)  |
  |  - KVec<T> (fallible dynamic array; returns bool on OOM)          |
  |  - RBTree<K, V> + RBNodeReservation / RBNodeHandle                |
  |    (pre-allocate outside spinlocks, free outside spinlocks!)      |
  +-------------------------------------------------------------------+
```

### Why `RBNodeReservation` and `RBNodeHandle` Matter

Inside a kernel spinlock, sleeping memory allocations (`GFP_KERNEL` / `M_WAITOK`) are illegal. Minder's red-black tree separates **allocation** from **insertion**, and **unlinking** from **deallocation**:

1. Before taking a spinlock, allocate a `RBNodeReservation<K, V>`. If memory is exhausted, return `-MINDER_ENOMEM` cleanly.
2. Acquire the spinlock and call `tree.insert_with(reservation, key, val)`—guaranteed `O(log N)` and **infallible**.
3. On removal inside a spinlock, `RBNodeHandle h = tree.remove_node(node)` unlinks the node without freeing memory; `h.reset()` frees it safely **after** the spinlock is released.

---

## 3. Object Graph & Transaction Lifecycle

```text
  Context ("minder", "hwminder", ...)
    |
    +-- manager_node_ (handle 0 — e.g. servicemanager)
    +-- procs_ list
          |
          +-- Process (one per open /dev/minder file descriptor)
                |-- pages (minder_pal_page_range_t *)
                |-- inner.mapping -> RangeAllocator<AllocationInfo>
                |-- inner.threads (RBTree<int32_t, RefPtr<Thread>>)
                |-- inner.nodes   (RBTree<uint64_t, RefPtr<Node>>)
                |-- inner.work    (process-wide WorkList)
                +-- node_refs     (handle <-> NodeRef mapping, death & freeze listeners)
```

### Static Polymorphism for `WorkItem` (`core/work_item.hpp`)

Instead of C++ `virtual` functions (which emit `_ZTV` vtable symbols and indirect calls penalized by retpolines, IBT, BTI, and KCFI), `WorkItem` stores an explicit `WorkKind` tag (`Transaction`, `Node`, `NodeWrapper`, `NodeDeath`, `FreezeMessage`, `DeliverCode`, `ThreadError`) and dispatches statically in `work_item.cpp`.

### Synchronous vs. Oneway Transactions

- **Synchronous (`!MINDER_TF_ONE_WAY`):**
  - Pushes onto a ready `Thread` (or process `WorkList`) and links onto the target thread's **transaction stack** (`from_parent`) so nested callbacks route back to the original caller thread ( preventing priority/thread deadlocks).
- **Oneway (`MINDER_TF_ONE_WAY`):**
  - Serialized **per target `Node`**. Only one async transaction runs on a given `Node` at a time; subsequent oneway calls queue in `Node::oneway_todo_` and promote automatically when the receiver frees the previous buffer (`AllocationInfo::oneway_node`).
  - While the target process is frozen, `MINDER_TF_ONE_WAY | MINDER_TF_UPDATE_TXN` scans `oneway_todo_` for an older matching `(sender_pid, target_node, code, flags)` transaction and supersedes it in place.

---

## 4. Hybrid `RangeAllocator` & Boolean Page Shrinker

Each process maps up to `4 MiB` of read-only virtual address space (`core/range_alloc.hpp` + `pal/*/page_range*.c`).

### Two-Tier `RangeAllocator`

1. **`ArrayRangeAllocator` (`<= 8` active buffers):** Fast cache-friendly sorted `KVec` with zero tree node overhead—ideal for typical client processes.
2. **`TreeRangeAllocator` (`> 8` active buffers):** Dual red-black trees (`tree_` by offset for neighbor coalescing, `free_tree_` by `(size, offset)` for best-fit lookup) when a busy service juggles many concurrent parcels.
3. **Oneway budget:** Caps asynchronous buffers at **50% of total mapped space** so an async flood can never starve synchronous RPC replies, triggering spam detection when free async space drops below 10% and a single caller holds >50 buffers or >25% of the arena.

### Per-Page `in_use` Tracking & Demand Shrinker

Multiple small allocations frequently share a single physical page (especially on 16 KiB and 64 KiB `aarch64` kernels):

```text
  Page 0 (e.g. 4096 or 65536 bytes):
  +------------------+------------------+---------------------------+
  | Alloc A [0..64)  | Alloc B [64..128)|         Free space        |
  +------------------+------------------+---------------------------+
  page[0].in_use = true  (kept true while ANY allocation touches Page 0)
```

- `Process::buffer_alloc()` calls `minder_pal_page_range_use()`, which faults and maps any missing pages (under sleepable `map_lock` + `mmap_read_lock`, never under a spinlock) and sets `in_use = true`.
- `RangeAllocator::reservation_abort()` computes `FreedRange`, emitting a page index **only when the last buffer touching that page is freed**.
- `minder_pal_page_range_stop_using()` marks those pages `in_use = false` and places them onto the kernel's `list_lru` shrinker (`minder-ipc`). Under memory pressure, the shrinker zaps the user PTE and reclaims the physical `struct page`; if a later transaction reuses that offset, Minder transparently allocates and maps a fresh zeroed page.
