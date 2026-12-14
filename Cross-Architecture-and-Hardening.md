# Cross-Architecture and Hardening (`x86_64` & `aarch64`)

> **In Plain Words:** Modern CPUs (`x86_64` PCs/servers and `aarch64` ARM phones/SBCs/Apple Silicon) have very different rules about page sizes, memory ordering, and security traps against hacked function pointers. Minder is built and tested specifically to run cleanly across both architectures without tripping hardware traps.

---

## Comparison: What Changes Between `x86_64` and `aarch64`?

| Hardware / Kernel Behavior | `x86_64` | `aarch64` (`arm64`) | How Minder Handles It |
| --- | --- | --- | --- |
| **Page Size (`PAGE_SIZE`)** | Always `4 KiB` | `4 KiB`, `16 KiB` (Apple Silicon / Android 15+), or `64 KiB` (RHEL/SUSE ARM servers) | Queries `minder_pal_page_size()` dynamically; boolean `in_use` shrinker handles dozens of buffers sharing 16K/64K pages |
| **Indirect Branch Hardware Trap** | Intel CET / **IBT** (`ENDBR64` + `objtool` symbol sealing) | ARMv8.5-A **BTI** (`BTI c` / `BTI jc` / `PACIASP` / `PACIBSP`) | `kdeps.c` inspects target entry instructions via `copy_from_kernel_nofault()` before calling |
| **Compiler Forward-Edge CFI** | Clang **KCFI** (`CONFIG_CFI_CLANG`) | Clang **KCFI** (`CONFIG_CFI_CLANG`, standard on Android GKI) | Dynamic symbol wrappers in `kdeps.c` carry `__nocfi` |
| **Memory Ordering** | Strong (**TSO** — hides many relaxed-atomic bugs) | Weak (loads and stores reorder freely across CPUs) | Uses `__ATOMIC_ACQ_REL` atomic `exchange()` / `fetch_sub()` and explicit spinlocks |
| **Atomics Helper Calls** | Inline `lock xadd` / `cmpxchg` | GCC defaults to `__aarch64_ldadd*` libgcc calls | `Kbuild` passes `-mno-outline-atomics` on `arm64` so `minder.ko` needs zero libgcc symbols |
| **`char` Signedness** | `signed char` by default | `unsigned char` by default | Explicit `uint8_t` / `int32_t` / `uint32_t` types everywhere in UAPI and `core/` |

---

## 1. Intel CET / IBT on `x86_64` (`CONFIG_X86_KERNEL_IBT`)

On modern `x86_64` kernels (Linux 5.18+, openSUSE, Fedora, Arch, Ubuntu), Indirect Branch Tracking enforces two traps in Ring 0:

1. **`kprobe` +4 offset:** `register_kprobe()` places its probe *after* the 4-byte `ENDBR64` (`f3 0f 1e fa`) instruction, returning `entry + 0x4`. Calling `entry + 0x4` via a function pointer causes an immediate `Missing ENDBR` kernel `BUG()` in `arch/x86/kernel/cet.c`.
2. **Sealed unreferenced symbols:** At link/boot time, `objtool` and `apply_seal_endbr()` overwrite `ENDBR64` with a poison NOP on internal functions that have no in-tree indirect callers (including `kallsyms_lookup_name` and unexported LSM/MM helpers on some builds).

How `pal/linux/kdeps.c` solves both safely:

```text
  register_kprobe("symbol") -> kp.addr
        |
        +--> Read 4 bytes at (kp.addr - 4) with copy_from_kernel_nofault()
        |    Matches __is_endbr()?  --> Step back to true function entry!
        v
  Validate first 4 bytes at entry == gen_endbr() when X86_FEATURE_IBT is active
        |
        +-- Valid ENDBR64 --> Safe to call!
        +-- Sealed (NOP)  --> Skip cleanly & use exported fallback (close_fd,
                              filp_close, task_tgid_nr_ns, mmput_async)
```

---

## 2. ARM64 BTI & PAC on `aarch64` (`CONFIG_ARM64_BTI_KERNEL`)

On ARMv8.5-A+ processors with kernel Branch Target Identification enabled (`system_supports_bti()`), every indirect `BLR` call into a guarded kernel page must land on an architectural landing-pad instruction—otherwise the CPU raises a synchronous BTI fault (`Oops - BTI`).

In `pal/linux/kdeps.c`, `minder_validate_indirect_fn()` reads the first 32-bit little-endian AArch64 instruction at the resolved address via `copy_from_kernel_nofault()` and verifies it matches one of the four valid kernel entry encodings:

- `0xd503245f` — `BTI c`
- `0xd50324df` — `BTI jc`
- `0xd503233f` — `PACIASP` (Pointer Authentication prologue, valid implicit `BTI c` landing pad)
- `0xd503237f` — `PACIBSP` (Pointer Authentication prologue, valid implicit `BTI c` landing pad)

---

## 3. Clang KCFI (`CONFIG_CFI_CLANG`)

Kernels compiled with `CONFIG_CFI_CLANG=y` (such as Android GKI `aarch64` kernels and hardened Clang distros) embed a 32-bit type hash immediately before every indirectly callable function and verify it before jumping. Because `kdeps.c` resolves unexported hooks dynamically, its wrapper functions are annotated with `__nocfi` so forward-edge kCFI checks do not fault on typedef mismatches.

---

## 4. `16 KiB` and `64 KiB` Page Sizes on `aarch64`

Apple Silicon Linux (`16 KiB`), Android 15+ (`16 KiB` page-size mode), and enterprise ARM64 distros (`64 KiB`) pack many more IPC allocations onto a single physical page than `4 KiB` `x86_64`.

Minder avoids hardcoded `4096` assumptions:

- `core/` queries `minder_pal_page_size()` at runtime for all page index and `FreedRange` math.
- `page_range` tracks each page with a boolean `in_use` state matching `RangeAllocator::reservation_abort()`, ensuring shared 16K/64K pages return cleanly to the `list_lru` shrinker as soon as the final allocation on that page is freed.

---

## 5. Cross-Compiling for `aarch64`

From an `x86_64` workstation with cross-toolchains and an ARM64 kernel build tree:

```sh
# GCC cross-build
make modules ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- KDIR=/path/to/arm64-kdir

# Clang/LLVM cross-build
make modules ARCH=arm64 LLVM=1 KDIR=/path/to/arm64-kdir
```
