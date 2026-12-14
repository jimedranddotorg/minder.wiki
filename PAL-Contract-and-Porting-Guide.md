# PAL Contract and Porting Guide

> **In Plain Words:** Want to bring Minder to a new CPU architecture (like `riscv64` or `loongarch64`) or a brand-new operating system kernel (like Illumos, Haiku, or Zircon)? You never have to touch `core/`. Everything OS-specific lives behind one pure C header: `include/minder_pal.h`.

---

## 1. Porting to a New CPU Architecture on Linux or BSD

Because `core/` uses compiler intrinsics (`__atomic_*`) and standard fixed-width integers (`uint32_t`, `uint64_t`, `size_t`, `uintptr_t`), adding a new **64-bit little-endian** architecture (such as `riscv64` or `loongarch64`) on Linux or BSD usually takes less than an hour:

### Checklist for a New Linux CPU Architecture (e.g. `riscv64`)

1. **`Kbuild` compiler flags:**
   - Check whether `KBUILD_CFLAGS` passes any C-only flags that your architecture's `g++` or `clang++` rejects, and add them to `MINDER_FILTERED_CFLAGS` in `Kbuild` if needed.
   - Check `nm -u core/*.o` to verify the compiler does not emit out-of-line runtime helper calls (similar to `-mno-outline-atomics` on `arm64`).
2. **Indirect-call hardware mitigations (`pal/linux/kdeps.c`):**
   - If the architecture supports kernel forward-edge control-flow integrity (for example, RISC-V Zicfilp `LPAD` landing pads), add a landing-pad check in `minder_validate_indirect_fn()` alongside `CONFIG_X86_KERNEL_IBT` and `CONFIG_ARM64_BTI_KERNEL`.
3. **Page size & cache coherency (`pal/linux/page_range.c`):**
   - Verify `kmap_local_page()` + `vm_insert_page()` cache semantics if the architecture uses virtually indexed caches (`flush_dcache_page()` if required by the arch MM).
4. **Run `make test` and `make test-asan` natively on the target board or QEMU user/system VM!**

---

## 2. Porting to a New Operating System Kernel

A complete OS backend typically needs **3 small C11 files** (~700–1,200 lines total), modeled after `pal/freebsd/` or `pal/netbsd/`:

```text
  pal/<your_os>/
  |-- pal_<your_os>.c         (locks, condvars, memory, tasks, creds, FDs, user copy)
  |-- page_range_<your_os>.c  (demand-paged read-only mmap arena)
  +-- minder_<your_os>.c      (char device registration + open/close/mmap/poll/ioctl)
```

### The 6 Function Groups in `include/minder_pal.h`

| Group | Functions to Implement | Key Contract Rules |
| --- | --- | --- |
| **1. Memory** | `minder_pal_alloc`, `minder_pal_free` | Honor `MINDER_ALLOC_ATOMIC` (non-sleeping), `MINDER_ALLOC_ZERO`, and `MINDER_ALLOC_VMALLOC`; return non-NULL even when `size == 0` (allocate 1 byte). |
| **2. Sync Primitives** | `spinlock_*`, `mutex_*`, `condvar_*` | `condvar_wait_spin` must atomically release the spinlock, sleep (with optional timeout + signal check), and re-acquire the spinlock before returning `MINDER_WAIT_{WOKEN,SIGNAL,TIMEOUT}`. `notify_*` must wake both interruptible and uninterruptible waiters. |
| **3. Poll & Workqueue** | `poll_*`, `work_*` | `minder_pal_work_destroy()` **must not self-deadlock** when called from inside the currently executing work callback (`Process::deferred_work_cb` drops the last `RefPtr<Process>`). |
| **4. Tasks, Creds & Security** | `task_*`, `cred_*`, `sec_*`, `current_*`, `uid_in_current_ns` | `current_euid()` returns raw global UID; `uid_in_current_ns()` maps raw UID into caller's namespace once. Security hooks return `0` if your OS has no Binder LSM. |
| **5. User Copy & FDs** | `copy_from_user`, `copy_to_user`, `fget`, `fput`, `fd_reserve`, `fd_cancel`, `fd_install`, `deferred_close_fd` | `fd_reserve` reserves an unused `O_CLOEXEC` descriptor slot without installing the file yet; `fd_install` commits it once parcel fixups succeed (`fd_cancel` rolls back on error). |
| **6. Page Range & Diagnostics** | `page_size`, `page_range_*`, `monotonic_ms`, `log`, `seq_printf`, `proc_log_*`, `netlink_*`, `trace_*` | `page_range_use` / `stop_using` follow **boolean per-page `in_use`** semantics (`RangeAllocator` only calls `stop_using` when the last allocation on a page is freed). Netlink and tracepoints can be stubbed as no-ops on non-Linux OSes. |

---

## 3. Wiring Up Top-Level `ioctl` Dispatch

In your character device driver (`minder_<your_os>.c`):

1. On `open()`: call `minder_process_open(ctx, os_file, os_inode, &proc)` and attach `proc` to per-open file private data.
2. On `close()` / `release()`: call `minder_process_release(proc)`.
3. On `mmap()`: call `minder_process_mmap(proc, os_vma)`.
4. On `poll()` / `kqfilter()`: call `minder_process_poll(proc, os_file, os_poll_table)`.
5. On `ioctl()`: copy the top-level struct from userspace (unless BSD's kernel `ioctl` layer already copied `caddr_t data` for `_IOWR`!), map the command to `enum minder_ioctl_op` (`MINDER_OP_WRITE_READ`, `MINDER_OP_VERSION`, etc.), and call `minder_process_ioctl(...)`. Remember to write back `minder_write_read` even on non-`-EFAULT` partial errors so userspace sees `write_consumed` and `read_consumed`!
