# AIDL Overview and Wire Protocol

> **In Plain Words:** Minder moves buffers of bytes and object handles between processes, while **AIDL** (*Android Interface Definition Language*) defines how method calls, arguments, strings, and errors are arranged inside those buffers. Minder supports every kernel feature needed by Android 10 through Android 17 AIDL runtimes.

---

## How an AIDL Call Travels Through Minder

```text
  Client Process                                       Service Process
  ==============                                       ===============
  1. Pack AidlParcel:
     [StrictMode][WorkSource]['SYST'][Descriptor]
     [Method Arguments...]
     [Flat Objects + Offset Table]
          |
          |  ioctl(MINDER_LINUX_IOCTL_WRITE_READ)
          |  -> MINDER_BC_TRANSACTION
          v
  +------------------------------------------------------------------+
  |                          Minder Core                             |
  |  - Reserves slice in Service's mmap RangeAllocator               |
  |  - Copies parcel bytes once from Client -> Service mapped pages  |
  |  - Translates BINDER <-> HANDLE and duplicates BINDER_TYPE_FD    |
  |  - Fills sender_pid (receiver PID-ns) & sender_euid (receiver ns)|
  +------------------------------------------------------------------+
                                                              |
                                      MINDER_BR_TRANSACTION   |
                                      (or _SEC_CTX)           v
                                                2. Read InterfaceToken ('SYST')
                                                3. Unpack args & run method
                                                4. Pack Reply AidlParcel:
                                                   [AidlStatus (0 = OK)]
                                                   [Return Value(s)]
                                                5. Send MINDER_BC_REPLY +
                                                   MINDER_BC_FREE_BUFFER
```

---

## Android 10–17 AIDL Feature Matrix Supported by Minder

| Android Release | AIDL / Runtime Capability | Minder UAPI / Feature |
| --- | --- | --- |
| **Android 10 (Q)** | `'SYST'` interface header + work-source UID; RT priority inheritance; SELinux security context delivery; scatter-gather buffers | `MINDER_FLAT_BINDER_FLAG_INHERIT_RT`, `MINDER_FLAT_BINDER_FLAG_SCHED_POLICY_MASK`, `MINDER_FLAT_BINDER_FLAG_TXN_SECURITY_CTX`, `MINDER_TYPE_PTR`, `MINDER_TYPE_FDA` |
| **Android 11 (R)** | Zeroing sensitive credential/key parcels on free; cgroup process freezing | `MINDER_TF_CLEAR_BUF`, `MINDER_OP_FREEZE`, `MINDER_OP_GET_FROZEN_INFO` |
| **Android 12 (S)** | Oneway transaction flood/spam detection | `MINDER_OP_ENABLE_ONEWAY_SPAM_DETECTION`, `MINDER_BR_ONEWAY_SPAM_SUSPECT`, `features/oneway_spam_detection` |
| **Android 13 (T)** | Detailed per-thread transaction failure codes | `MINDER_OP_GET_EXTENDED_ERROR`, `features/extended_error` |
| **Android 14 (U)** | Pending-frozen acknowledgment for async calls | `MINDER_BR_TRANSACTION_PENDING_FROZEN` |
| **Android 15 (V)** | Asynchronous freeze/unfreeze state listeners | `MINDER_BC_REQUEST_FREEZE_NOTIFICATION`, `MINDER_BR_FROZEN_BINDER`, `features/freeze_notification` |
| **Android 16–17** | Superseding outdated queued oneway state updates while frozen; Generic Netlink error multicast | `MINDER_TF_UPDATE_TXN`, `features/transaction_update`, `features/transaction_report` |

---

## Parcel Wire Layout Reference

All AIDL fields inside a transaction buffer are **little-endian** and padded to **4-byte boundaries** (embedded kernel objects align to **8-byte boundaries** on 64-bit ABI).

### 1. Request Header (`writeInterfaceToken`)

Modern `libbinder` (Android 10–17) prefixes every interface call with four fields:

```text
  Byte Offset   Type        Value / Meaning
  -----------   ---------   -----------------------------------------------
  0x00          int32_t     Strict-mode policy bitmask (usually 0)
  0x04          int32_t     Work-source UID (-1 = kUnsetWorkSource)
  0x08          uint32_t    0x53595354 ('SYST' packed header magic)
  0x0c          String16    UTF-16LE interface descriptor (e.g.
                            "org.minder.IMinderCalculator")
```

### 2. `String16` Encoding

- `int32_t char_count` (`-1` represents a null string; `>= 0` is the number of UTF-16 code units).
- `(char_count + 1)` `uint16_t` values (characters followed by `0x0000` NUL terminator).
- `0x00` padding bytes up to the next 4-byte boundary.

### 3. Reply Status Header (`AidlStatus`)

Every synchronous AIDL reply begins with an `int32_t` exception code:

| Constant | Value | Extra Fields Written After Code |
| --- | --- | --- |
| `EX_NONE` | `0` | None — return values follow immediately |
| `EX_SECURITY` | `-1` | `String16` error message |
| `EX_BAD_PARCELABLE` | `-2` | `String16` error message |
| `EX_ILLEGAL_ARGUMENT` | `-3` | `String16` error message |
| `EX_NULL_POINTER` | `-4` | `String16` error message |
| `EX_ILLEGAL_STATE` | `-5` | `String16` error message |
| `EX_SERVICE_SPECIFIC` | `-8` | `String16` error message + `int32_t service_specific_code` |
| `EX_TRANSACTION_FAILED` | `-129` | Transport-level failure |

### 4. Standard Meta-Transaction Codes

| Constant | Hex / Packed Chars | Behavior |
| --- | --- | --- |
| `MINDER_FIRST_CALL_TRANSACTION` | `0x00000001` | First user-defined AIDL method (`+0`, `+1`, ...) |
| `MINDER_LAST_CALL_TRANSACTION` | `0x00ffffff` | Last user-defined AIDL method |
| `MINDER_PING_TRANSACTION` | `'_PNG'` (`0x5f504e47`) | Liveness check; stub returns an empty `BR_REPLY` |
| `MINDER_INTERFACE_TRANSACTION` | `'_NTF'` (`0x5f4e5446`) | Stub replies with its `String16` interface descriptor |
| `MINDER_DUMP_TRANSACTION` | `'_DMP'` (`0x5f444d50`) | Diagnostic state dump to a passed file descriptor |
| `MINDER_SHELL_COMMAND_TRANSACTION` | `'_CMD'` (`0x5f434d44`) | Service shell command invocation |

---

## Next Pages in the AIDL Track

- **[C++17 AIDL Tutorial (AidlParcel)](AIDL-Cpp17-Tutorial)** — Write a complete C++17 AIDL service and client step by step.
- **[Running Native Android AIDL Services](AIDL-Native-Android-Services)** — Run `aidl`-generated binaries over `/dev/minder`.
