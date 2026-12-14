# UAPI and Protocol Reference

> **In Plain Words:** This page is your quick-lookup dictionary for `include/minder_uapi.h`—every ioctl number, `BC_*` command sent *to* Minder, `BR_*` return code sent *from* Minder, and flat object structure embedded inside parcels.

---

## 1. Top-Level Device `ioctl` Operations

All Linux ioctls (and BSD Linuxulator ioctls) use type `'b'`. Native BSD callers can include `<sys/ioccom.h>` before `minder_uapi.h` to use `MINDER_BSD_IOCTL_*`.

| Normalized Op | Macro (`MINDER_LINUX_IOCTL_*`) | Number / Payload Type | Direction | Description |
| --- | --- | --- | --- | --- |
| `1` | `WRITE_READ` | `('b', 1, struct minder_write_read)` | `IOWR` | Primary IPC batch write (`BC_*`) + blocking/non-blocking read (`BR_*`) |
| `3` | `SET_IDLE_TIMEOUT` | `('b', 3, int64_t)` | `IOW` | Legacy idle timeout ioctl |
| `5` | `SET_MAX_THREADS` | `('b', 5, uint32_t)` | `IOW` | Maximum spawned looper threads (`BR_SPAWN_LOOPER` threshold) |
| `6` | `SET_IDLE_PRIORITY` | `('b', 6, int32_t)` | `IOW` | Legacy idle thread priority |
| `7` | `SET_CONTEXT_MGR` | `('b', 7, int32_t)` | `IOW` | Claim handle `0` with default flags (`arg` may be `0`/NULL) |
| `8` | `THREAD_EXIT` | `('b', 8, int32_t)` | `IOW` | Tear down calling thread's Minder state and unwind active stack |
| `9` | `VERSION` | `('b', 9, struct minder_version)` | `IOWR` | Returns `protocol_version = 8` (64-bit ABI) or `7` (`BINDER_IPC_32BIT`) |
| `11` | `GET_NODE_DEBUG_INFO` | `('b', 11, struct minder_node_debug_info)` | `IOWR` | Query next local node's ptr, cookie, and strong/weak ref status |
| `12` | `GET_NODE_INFO_FOR_REF` | `('b', 12, struct minder_node_info_for_ref)` | `IOWR` | Query strong/weak reference counts for a handle |
| `13` | `SET_CONTEXT_MGR_EXT` | `('b', 13, struct minder_flat_binder_object)` | `IOW` | Claim handle `0` with explicit node flags (e.g. `TXN_SECURITY_CTX`) |
| `14` | `FREEZE` | `('b', 14, struct minder_freeze_info)` | `IOW` | Freeze (`enable=1`) or unfreeze (`enable=0`) a PID with `timeout_ms` drain |
| `15` | `GET_FROZEN_INFO` | `('b', 15, struct minder_frozen_status_info)` | `IOWR` | Query whether sync/async transactions arrived while frozen |
| `16` | `ENABLE_ONEWAY_SPAM_DETECTION` | `('b', 16, uint32_t)` | `IOW` | Opt in (`1`) or out (`0`) of `MINDER_BR_ONEWAY_SPAM_SUSPECT` |
| `17` | `GET_EXTENDED_ERROR` | `('b', 17, struct minder_extended_error)` | `IOWR` | Read and clear last per-thread `{id, command, param}` error |
| Control | `CTL_ADD` | `('b', 1, struct minder_binderfs_device)` | `IOWR` | Allocate a new device node on `minder-control` / `binder-control` |

---

## 2. Driver Command Protocol (`MINDER_BC_*` — Userspace -> Minder)

Always encoded with Linux ioctl bit layout (`type = 'c'`) inside `write_buffer` across **all** OSes:

| Command | Nr | Payload Struct / Type | Purpose |
| --- | --- | --- | --- |
| `MINDER_BC_TRANSACTION` | `0` | `minder_transaction_data` (64 B) | Send sync or oneway transaction to `target.handle` |
| `MINDER_BC_REPLY` | `1` | `minder_transaction_data` (64 B) | Reply to top transaction on calling thread's stack |
| `MINDER_BC_ACQUIRE_RESULT` | `2` | `int32_t` | Legacy attempt-acquire result |
| `MINDER_BC_FREE_BUFFER` | `3` | `minder_uintptr_t` | Release a kernel-allocated receive buffer back to `RangeAllocator` |
| `MINDER_BC_INCREFS` | `4` | `uint32_t` (handle) | Increment weak reference on handle |
| `MINDER_BC_ACQUIRE` | `5` | `uint32_t` (handle) | Increment strong reference on handle |
| `MINDER_BC_RELEASE` | `6` | `uint32_t` (handle) | Decrement strong reference on handle |
| `MINDER_BC_DECREFS` | `7` | `uint32_t` (handle) | Decrement weak reference on handle |
| `MINDER_BC_INCREFS_DONE` | `8` | `minder_ptr_cookie` (16 B) | Acknowledge `BR_INCREFS` for local node |
| `MINDER_BC_ACQUIRE_DONE` | `9` | `minder_ptr_cookie` (16 B) | Acknowledge `BR_ACQUIRE` for local node |
| `MINDER_BC_ATTEMPT_ACQUIRE` | `10` | `minder_pri_desc` (8 B) | Legacy weak-to-strong promotion |
| `MINDER_BC_REGISTER_LOOPER` | `11` | *(none)* | Thread spawned in response to `BR_SPAWN_LOOPER` enters pool |
| `MINDER_BC_ENTER_LOOPER` | `12` | *(none)* | Main/app-created thread enters looper pool |
| `MINDER_BC_EXIT_LOOPER` | `13` | *(none)* | Thread leaves looper pool |
| `MINDER_BC_REQUEST_DEATH_NOTIFICATION` | `14` | `minder_handle_cookie` (12 B, packed) | Subscribe to `BR_DEAD_BINDER` when handle's owner dies |
| `MINDER_BC_CLEAR_DEATH_NOTIFICATION` | `15` | `minder_handle_cookie` (12 B, packed) | Unsubscribe from death notification |
| `MINDER_BC_DEAD_BINDER_DONE` | `16` | `minder_uintptr_t` (cookie) | Acknowledge `BR_DEAD_BINDER` delivery |
| `MINDER_BC_TRANSACTION_SG` | `17` | `minder_transaction_data_sg` (72 B) | Transaction with `buffers_size` scatter-gather arena |
| `MINDER_BC_REPLY_SG` | `18` | `minder_transaction_data_sg` (72 B) | Reply with `buffers_size` scatter-gather arena |
| `MINDER_BC_REQUEST_FREEZE_NOTIFICATION` | `19` | `minder_handle_cookie` (12 B, packed) | Subscribe to `BR_FROZEN_BINDER` state changes |
| `MINDER_BC_CLEAR_FREEZE_NOTIFICATION` | `20` | `minder_handle_cookie` (12 B, packed) | Unsubscribe from freeze notification |
| `MINDER_BC_FREEZE_NOTIFICATION_DONE` | `21` | `minder_uintptr_t` (cookie) | Acknowledge `BR_FROZEN_BINDER` delivery |

---

## 3. Driver Return Protocol (`MINDER_BR_*` — Minder -> Userspace)

Always encoded with Linux ioctl bit layout (`type = 'r'`) inside `read_buffer`:

| Return Code | Nr | Payload Struct / Type | Meaning |
| --- | --- | --- | --- |
| `MINDER_BR_ERROR` | `0` | `int32_t` (negative errno) | Fatal command/copy error |
| `MINDER_BR_OK` | `1` | *(none)* | Operation succeeded |
| `MINDER_BR_TRANSACTION` | `2` | `minder_transaction_data` (64 B) | Incoming call delivered to this thread |
| `MINDER_BR_TRANSACTION_SEC_CTX` | `2` | `minder_transaction_data_secctx` (72 B) | Incoming call + `secctx` user pointer |
| `MINDER_BR_REPLY` | `3` | `minder_transaction_data` (64 B) | Synchronous reply arrived |
| `MINDER_BR_DEAD_REPLY` | `5` | *(none)* | Target process/thread died before replying |
| `MINDER_BR_TRANSACTION_COMPLETE` | `6` | *(none)* | Kernel accepted outgoing transaction or reply |
| `MINDER_BR_INCREFS` / `ACQUIRE` / `RELEASE` / `DECREFS` | `7`..`10` | `minder_ptr_cookie` (16 B) | Local node refcount lifecycle transitions |
| `MINDER_BR_NOOP` | `12` | *(none)* | Padding no-op |
| `MINDER_BR_SPAWN_LOOPER` | `13` | *(none)* | Pool exhausted; process should spawn a new worker thread |
| `MINDER_BR_DEAD_BINDER` | `15` | `minder_uintptr_t` (cookie) | Monitored remote binder died |
| `MINDER_BR_CLEAR_DEATH_NOTIFICATION_DONE` | `16` | `minder_uintptr_t` (cookie) | Death listener removal completed |
| `MINDER_BR_FAILED_REPLY` | `17` | *(none)* | Transaction rejected (bad handle, OOM, LSM denial, etc.) |
| `MINDER_BR_FROZEN_REPLY` | `18` | *(none)* | Synchronous call rejected because target is frozen |
| `MINDER_BR_ONEWAY_SPAM_SUSPECT` | `19` | *(none)* | Oneway flood threshold crossed |
| `MINDER_BR_TRANSACTION_PENDING_FROZEN` | `20` | *(none)* | Oneway call queued on frozen target |
| `MINDER_BR_FROZEN_BINDER` | `21` | `minder_frozen_state_info` (16 B) | Monitored remote process froze or unfroze |
| `MINDER_BR_CLEAR_FREEZE_NOTIFICATION_DONE` | `22` | `minder_uintptr_t` (cookie) | Freeze listener removal completed |

---

## 4. Embedded Flat Objects (`enum minder_binder_object_type`)

| Type Constant | Packed Tag | Struct (64-bit Size) | Behavior During Transaction Copy |
| --- | --- | --- | --- |
| `MINDER_TYPE_BINDER` | `'sb*\x85'` | `minder_flat_binder_object` (24 B) | Strong local node -> translated to `MINDER_TYPE_HANDLE` for remote receiver (or kept `BINDER` for same-process loopback) |
| `MINDER_TYPE_WEAK_BINDER` | `'wb*\x85'` | `minder_flat_binder_object` (24 B) | Weak local node -> translated to `MINDER_TYPE_WEAK_HANDLE` |
| `MINDER_TYPE_HANDLE` | `'sh*\x85'` | `minder_flat_binder_object` (24 B) | Strong remote handle -> translated to `BINDER` if receiver owns the node, else cloned into receiver's handle table |
| `MINDER_TYPE_WEAK_HANDLE` | `'wh*\x85'` | `minder_flat_binder_object` (24 B) | Weak remote handle -> translated analogously |
| `MINDER_TYPE_FD` | `'fd*\x85'` | `minder_fd_object` (24 B) | Duplicates sender FD into receiver (`O_CLOEXEC`); receiver owns closing it |
| `MINDER_TYPE_PTR` | `'pt*\x85'` | `minder_buffer_object` (40 B) | Scatter-gather buffer copied into `buffers_size` tail; optionally patches parent pointer at `parent_offset` |
| `MINDER_TYPE_FDA` | `'fda\x85'` | `minder_fd_array_object` (32 B) | Array of `num_fds` inside a parent `MINDER_TYPE_PTR` buffer; auto-closed on `BC_FREE_BUFFER` |
