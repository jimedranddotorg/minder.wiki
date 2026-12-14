# Security and Isolation

> **In Plain Words:** Because Minder carries messages, file descriptors, and credentials between untrusted apps and privileged system services, every transfer has to respect your OS's security walls—SELinux/LSM policies, container PID/UID namespaces, memory zeroing, and hardware control-flow guards.

---

## 1. Linux Security Modules (SELinux / AppArmor / Custom LSMs)

Whenever `CONFIG_SECURITY` is active and the kernel's binder LSM hooks are callable, Minder enforces all four standard permission checks on every sensitive action:

| Operation | LSM Hook Checked |
| --- | --- |
| Becoming context manager (`SET_CONTEXT_MGR[_EXT]`) | `security_binder_set_context_mgr(mgr_cred)` |
| Sending a transaction (`BC_TRANSACTION[_SG]`) | `security_binder_transaction(from_cred, to_cred)` |
| Passing a `BINDER` / `HANDLE` object | `security_binder_transfer_binder(from_cred, to_cred)` |
| Passing a `BINDER_TYPE_FD` / `BINDER_TYPE_FDA` file | `security_binder_transfer_file(from_cred, to_cred, file)` |

### Security Context Delivery (`MINDER_BR_TRANSACTION_SEC_CTX`)

When a node is registered with `MINDER_FLAT_BINDER_FLAG_TXN_SECURITY_CTX` (used by Android's `servicemanager` and HALs), Minder queries the sender's LSM context (`security_cred_getsecid` + `security_secid_to_secctx`, supporting both legacy `char *` and Linux 6.13+ `struct lsm_context`), appends the NUL-terminated context string into the receiver's transaction buffer, and delivers `MINDER_BR_TRANSACTION_SEC_CTX`.

---

## 2. Container Namespace Isolation (PID, User, and IPC Namespaces)

```text
  Container A (User-NS + PID-NS + IPC-NS)
  ---------------------------------------
  App UID 10050 (Host UID 110050)
  App PID 42    (Host PID 18420)
         |
         |  Minder Transaction
         v
  Service UID 0 (Host UID 100000)
  Service sees: sender_pid = 42, sender_euid = 10050  (never host IDs!)
```

- **PID Namespace Safety:** `sender_pid` is resolved in the **receiver's** `task_active_pid_ns(current)` via `task_tgid_nr_ns()`. If the sender and receiver live in unrelated PID namespaces, `sender_pid` evaluates to `0` rather than leaking host PIDs.
- **User Namespace Safety:** `minder_pal_current_euid()` records the raw global `kuid_t` value once at send time, and `minder_pal_uid_in_current_ns()` maps it via `from_kuid_munged(current_user_ns(), ...)` into the receiver's user namespace on delivery.
- **Unprivileged `minderfs` Minor Cap:** Mounts created inside non-initial IPC namespaces are capped at `MINDER_BINDERFS_MAX_MINOR_CAPPED` (`1024`) minors, reserving minors `1024..4095` so an unprivileged container cannot starve the host of `minderfs` device numbers.

---

## 3. Sensitive Memory Zeroing (`MINDER_TF_CLEAR_BUF`)

Receive buffers live in a read-only `VM_DONTCOPY | VM_MIXEDMAP` VMA (`VM_MAYWRITE` explicitly cleared so userspace can never `mprotect(..., PROT_WRITE)` its arena).

For sensitive transactions (passwords, keystore blobs, auth tokens), setting `MINDER_TF_CLEAR_BUF` instructs `Allocation::~Allocation()` to zero the entire buffer across all backing physical pages immediately upon `MINDER_BC_FREE_BUFFER` (or process exit).

---

## 4. Denial-of-Service & Oneway Spam Protection

- **50% Async Arena Reservation:** Oneway (`MINDER_TF_ONE_WAY`) allocations can never consume more than half of a target process's mapped buffer space, keeping the remaining 50% available for synchronous transactions and replies.
- **Spam Detection & Netlink Alerts:** When free async space drops below 10% and a single PID accounts for >50 queued buffers or >25% of total space, Minder notifies the caller (`MINDER_BR_ONEWAY_SPAM_SUSPECT`, if opted in) and multicasts structured failure/spam telemetry over Generic Netlink (`binder` family, `report` multicast group).
- **Checked Arithmetic Everywhere:** All offset, size, scatter-gather buffer, and `KVec` allocations in `core/` use overflow-checked helpers (`checked_add`, `checked_mul`, `ptr_align`).

---

## 5. Continuous Sanitizer & Memory-Safety Verification

Because the entire `core/` engine runs identically in userspace via `pal/userspace/`, every pull request and commit runs all 15 protocol and concurrency test suites under:

- **AddressSanitizer (ASan)** — catches out-of-bounds reads/writes and use-after-free
- **LeakSanitizer (LSan)** — catches leaked `RefPtr`, `RBNode`, or `KVec` allocations
- **UndefinedBehaviorSanitizer (UBSan)** — catches signed overflow, misaligned loads, and null references
