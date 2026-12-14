# C++17 AIDL Tutorial (`AidlParcel`)

> **In Plain Words:** You don't need a 100 GB Android source checkout to write programs that speak AIDL over Minder. Minder ships a single-header C++17 library (`tests/aidl_parcel.hpp`) that packs and unpacks standard Android 10–17 AIDL parcels cleanly.

---

## 1. What `tests/aidl_parcel.hpp` Gives You

`tests/aidl_parcel.hpp` is dual-licensed (`GPL-2.0-only OR BSD-3-Clause`) and depends only on `include/minder_uapi.h` and standard C++17 headers:

- **`AidlParcel`** — 4-byte aligned reads/writes (`write_int32`, `write_int64`, `write_bool`, `write_string16`), Android 10–17 `write_interface_token` / `check_interface_token`, and 8-byte aligned `write_strong_binder` / `write_file_descriptor` with automatic `offsets` array tracking.
- **`AidlStatus`** — `ok()`, `from_exception(...)`, and `from_service_specific(...)`.
- **Reference service (`org.minder.IMinderCalculator`)** — Ready-to-study Stub implementation demonstrating sync RPCs, `String16`, `IBinder` callbacks, `ParcelFileDescriptor`, `MINDER_TF_CLEAR_BUF`, and `MINDER_TF_UPDATE_TXN`.

---

## 2. Step-by-Step: Define Your AIDL Contract

Suppose we want a service `org.minder.IMinderCalculator` with three methods:

1. `int add(int a, int b)` — synchronous addition
2. `void registerCallback(IMinderCalcCallback cb)` — pass a live callback object
3. `int dupFdCheck(ParcelFileDescriptor fd)` — pass an open file descriptor

In C++17:

```cpp
#include "aidl_parcel.hpp"

using namespace minder::aidl;

constexpr const char *kCalcDesc = "org.minder.IMinderCalculator";
constexpr const char *kCbDesc   = "org.minder.IMinderCalcCallback";

enum CalcCode : uint32_t {
    TXN_ADD               = MINDER_FIRST_CALL_TRANSACTION + 0,
    TXN_REGISTER_CALLBACK = MINDER_FIRST_CALL_TRANSACTION + 1,
    TXN_DUP_FD_CHECK      = MINDER_FIRST_CALL_TRANSACTION + 2,
};
```

---

## 3. Opening `/dev/minder` and Mapping the Receive Arena

Every Minder process opens `/dev/minder` (or `/dev/binder`), calls `mmap()` once to create its receive buffer arena, and enters the looper:

```cpp
#include <fcntl.h>
#include <sys/ioctl.h>
#include <sys/mman.h>
#include <unistd.h>
#include "minder_uapi.h"

int fd = open("/dev/minder", O_RDWR | O_CLOEXEC);
void *arena = mmap(nullptr, 1024 * 1024, PROT_READ, MAP_PRIVATE, fd, 0);

// Optional for the context manager (handle 0):
struct minder_flat_binder_object mgr{};
mgr.flags = MINDER_FLAT_BINDER_FLAG_ACCEPTS_FDS |
            MINDER_FLAT_BINDER_FLAG_INHERIT_RT;
ioctl(fd, MINDER_LINUX_IOCTL_SET_CONTEXT_MGR_EXT, &mgr);

// Tell Minder this thread is ready to process transactions:
uint32_t enter = MINDER_BC_ENTER_LOOPER;
struct minder_write_read wr{};
wr.write_buffer = reinterpret_cast<minder_uintptr_t>(&enter);
wr.write_size   = sizeof(enter);
ioctl(fd, MINDER_LINUX_IOCTL_WRITE_READ, &wr);
```

---

## 4. Sending a Synchronous AIDL Call (`add(19, 23)`)

```cpp
AidlParcel req;
req.write_interface_token(kCalcDesc);
req.write_int32(19);
req.write_int32(23);

struct minder_transaction_data tr{};
req.fill_transaction(tr, /*target_handle=*/0, TXN_ADD, /*flags=*/0);

// Pack [uint32_t BC_TRANSACTION][minder_transaction_data] into a write buffer:
uint8_t wbuf[sizeof(uint32_t) + sizeof(tr)];
uint32_t cmd = MINDER_BC_TRANSACTION;
std::memcpy(wbuf, &cmd, sizeof(cmd));
std::memcpy(wbuf + sizeof(cmd), &tr, sizeof(tr));

uint8_t rbuf[1024]{};
struct minder_write_read wr{};
wr.write_buffer = reinterpret_cast<minder_uintptr_t>(wbuf);
wr.write_size   = sizeof(wbuf);
wr.read_buffer  = reinterpret_cast<minder_uintptr_t>(rbuf);
wr.read_size    = sizeof(rbuf);
ioctl(fd, MINDER_LINUX_IOCTL_WRITE_READ, &wr);
```

When `MINDER_BR_REPLY` arrives in `rbuf`, parse the reply parcel and free the kernel buffer:

```cpp
AidlParcel rep = AidlParcel::from_transaction(reply_tr);
AidlStatus st;
int32_t sum = 0;
if (rep.read_status(&st) && st.is_ok() && rep.read_int32(&sum)) {
    // sum == 42!
}
// Always send MINDER_BC_FREE_BUFFER with reply_tr.data.ptr.buffer when done!
```

---

## 5. Passing Callback Objects (The Crucial `BC_ACQUIRE` Rule!)

When a client sends a local object with `req.write_strong_binder(ptr, cookie)`, Minder converts `MINDER_TYPE_BINDER` into `MINDER_TYPE_HANDLE` inside the server's buffer.

> **Important:** The reference attached to a transaction buffer is **temporary**—Minder drops it as soon as the server sends `MINDER_BC_FREE_BUFFER`! If your server stores `fbo.handle` to call the client back later, you **must** send `MINDER_BC_ACQUIRE` on `fbo.handle` *before* sending `MINDER_BC_FREE_BUFFER`:

```text
  WRONG ORDER (handle dies on free):
    1. Read fbo.handle from parcel
    2. Send BC_FREE_BUFFER          <-- kernel deletes last ref to handle!
    3. Send BC_TRANSACTION(handle)  <-- fails with BR_FAILED_REPLY (-ENOENT)

  RIGHT ORDER (matches Android libbinder):
    1. Read fbo.handle from parcel
    2. Send BC_ACQUIRE(fbo.handle)  <-- server now owns a strong reference
    3. Send BC_REPLY + BC_FREE_BUFFER
    4. Call BC_TRANSACTION(fbo.handle) any time later!
```

---

## 6. Passing File Descriptors (`ParcelFileDescriptor`)

1. Client attaches an FD with `req.write_file_descriptor(local_fd)` and passes `MINDER_TF_ACCEPT_FDS` in `flags`.
2. Target node must have `MINDER_FLAT_BINDER_FLAG_ACCEPTS_FDS` enabled.
3. Minder validates LSM `security_binder_transfer_file()`, allocates a fresh `O_CLOEXEC` file descriptor inside the server process, and patches `fdo.fd` in place before waking the server.
4. For `MINDER_TYPE_FD`, ownership transfers to the receiver (the receiver calls `close(fd)` when finished). For `MINDER_TYPE_FDA` (`binder_fd_array_object`), Minder automatically closes translated FDs when the receiver sends `MINDER_BC_FREE_BUFFER`.

---

## 7. Wiping Sensitive Buffers (`MINDER_TF_CLEAR_BUF`)

When sending passwords, tokens, or cryptographic keys, add `MINDER_TF_CLEAR_BUF` to transaction `flags`:

```cpp
req.fill_transaction(tr, 0, TXN_AUTH, MINDER_TF_CLEAR_BUF);
```

As soon as the receiving service issues `MINDER_BC_FREE_BUFFER`, Minder zeroes every byte of that allocation in the receiver's mapped pages before returning the range to the allocator.

---

## Full Runnable Code

See `test_aidl_protocol_and_service()` in `tests/test_minder.cpp` and run `make test` to watch all 8 AIDL scenarios execute with timestamped `[STEP ... ms]` logs.
