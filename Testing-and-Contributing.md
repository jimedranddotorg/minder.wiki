# Testing and Contributing

> **In Plain Words:** Kernel bugs can freeze a whole machine, so Minder makes testing fast, loud, and safe in userspace first. Every test run prints timestamped steps by default and enforces a 15-second watchdog so nothing can hang silently on your laptop or in GitHub Actions.

---

## 1. Running the Mandatory Verbose Test Suite

You do not need root privileges or kernel headers to run the core & AIDL verification suite:

```sh
# 1. Standard optimized GCC run (verbose mode on by default: TEST_VERBOSE=1)
make test

# 2. AddressSanitizer + LeakSanitizer + UndefinedBehaviorSanitizer
make test-asan

# 3. Clang++ compiler verification
make test-clang
```

### Controlling Verbosity and Watchdog Output

By default, `tests/test_minder` prints every test's `[STEP ... ms]` milestones and elapsed runtime, and aborts with exit code `124` (printing the active test name and last completed `[STEP]`) if any single test takes longer than **15 seconds**:

```sh
./tests/test_minder --verbose        # explicit verbose output (default)
./tests/test_minder --quiet          # compact summary-only output
make test TEST_VERBOSE=0             # compact mode via Makefile
```

### What the 15 Test Groups Cover

1. `test_uapi_abi` — Exact struct sizes and offsets against Linux 64-bit Binder UAPI.
2. `test_range_allocator` — Array-to-Tree transitions, neighbor coalescing, and `FreedRange` page boundaries.
3. `test_context_manager_and_basic_ioctls` — `SET_CONTEXT_MGR[_EXT]`, `VERSION`, `SET_MAX_THREADS`, LSM denials.
4. `test_sync_transactions_and_nested_callback` — Synchronous call stacks and nested re-entrant callbacks.
5. `test_refcounting_and_node_wrapper` — Strong/weak `INCREFS`/`ACQUIRE`/`RELEASE`/`DECREFS` across processes.
6. `test_scatter_gather_and_fd_passing` — `MINDER_TYPE_PTR`, parent pointer fixups, `MINDER_TYPE_FD`, and `MINDER_TYPE_FDA` `close_on_free`.
7. `test_security_context` — `MINDER_FLAT_BINDER_FLAG_TXN_SECURITY_CTX` and `BR_TRANSACTION_SEC_CTX`.
8. `test_oneway_spam_and_netlink` — Per-node async FIFO ordering, 50% async cap, spam detection, and Netlink reports.
9. `test_freezing_update_txn_and_freeze_notifications` — `FREEZE`, `BR_FROZEN_BINDER`, `BR_FROZEN_REPLY`, and `TF_UPDATE_TXN` coalescing.
10. `test_death_notifications_and_thread_unwind` — `BR_DEAD_BINDER` and `BR_DEAD_REPLY` on crash/exit.
11. `test_extended_error_shrinker_and_debug` — `GET_EXTENDED_ERROR`, shrinker page reclaim + re-fault, `minder_logs`, and tracepoints.
12. `test_page_range_multi_alloc_shrinker` — Multiple allocations sharing a single page + full shrinker reclaim.
13. `test_uid_namespace_mapping` — Single-hop user-namespace `sender_euid` mapping without `overflowuid` corruption.
14. `test_atomic_outstanding_and_thread_error` — Concurrent atomic `exchange(__ATOMIC_ACQ_REL)` verification.
15. `test_aidl_protocol_and_service` — End-to-end Android 10–17 AIDL `org.minder.IMinderCalculator` RPCs, callbacks, FDs, `TF_CLEAR_BUF`, and frozen coalescing.

---

## 2. Freestanding Kernel Object Gates

Whenever you modify `core/`, confirm that zero C++ runtime symbols or forbidden ELF sections were introduced:

```sh
make modules
nm -u core/*.o | grep -E '__cxa_|_Zn|_Zd|_ZTV|_Unwind_|__gxx_' || echo "Clean!"
readelf -S core/*.o | grep -E '\.init_array|\.ctors|\.eh_frame' || echo "Clean!"
```

---

## 3. Guidelines for Submitting Patches

1. **Keep `core/` 100% OS-independent:** Never include `<linux/*>`, `<sys/*>`, or STL headers in `core/`. Add new OS primitives to `include/minder_pal.h` and implement them in each `pal/*/` backend (including `pal/userspace/`).
2. **Think cross-architecture (`x86_64` & `aarch64`):**
   - Never assume `PAGE_SIZE == 4096`; always use `minder_pal_page_size()`.
   - Never sleep or call `GFP_KERNEL` / `vm_insert_page()` inside a `SpinLockGuard`.
   - Use `__ATOMIC_ACQ_REL` (not paired `__ATOMIC_RELAXED` load+store) for shared lock-free flags so weak-ordered `aarch64` CPUs stay race-free.
   - Respect Intel CET/IBT (`ENDBR64`), ARM64 BTI (`BTI c` / `PACIASP`), and Clang KCFI (`__nocfi`) when touching `pal/linux/kdeps.c`.
3. **Preserve Minder-first naming + symlink compatibility:** Keep `/dev/minder*` and `minder` primary while ensuring `/dev/binder*` and `/dev/binderfs` symlinks/aliases never break.
4. **Instrument new tests with `VERBOSE_LOG(...)`** and verify `make test` + `make test-asan` + `shellcheck` before opening a PR.
