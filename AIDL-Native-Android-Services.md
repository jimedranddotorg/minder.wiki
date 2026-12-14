# Running Native Android AIDL Services

> **In Plain Words:** Already have services and clients compiled with Android's official `aidl` compiler (`libbinder` or `libbinder_ndk`)? You do not need to recompile or patch them. Minder's UAPI, ioctls, `features/` flags, and `/dev/binder*` symlinks match what Android 10–17 expects.

---

## How `libbinder` and `libbinder_ndk` Talk to Minder

When an Android binary starts up, `ProcessState::init()` inside `libbinder` performs four steps:

1. **Opens the device path:** `/dev/binder` (or `/dev/vndbinder`, `/dev/hwbinder`, or `/dev/binderfs/binder`).
   - Minder's symlink (`/dev/binder -> /dev/minder` or VFS symlink inside `minderfs`) routes `open()` transparently to Minder.
2. **Checks protocol version:** Calls `BINDER_VERSION` (`_IOWR('b', 9, struct binder_version)`).
   - Minder returns `MINDER_CURRENT_PROTOCOL_VERSION` (`8` on 64-bit ABI).
3. **Configures thread pool & oneway spam detection:** Calls `BINDER_SET_MAX_THREADS` and `BINDER_ENABLE_ONEWAY_SPAM_DETECTION` (checking `/dev/binderfs/features/*` when mounted).
   - Minder exposes `oneway_spam_detection`, `extended_error`, `freeze_notification`, `transaction_report`, and `transaction_update` under `features/` (each returning `"1\n"`).
4. **Maps the receive window:** Calls `mmap()` (typically `1 MiB - 8 KiB` for regular apps or `4 MiB` max).
   - Minder registers the read-only `VM_DONTCOPY | VM_MIXEDMAP` VMA and faults physical pages on demand as transactions arrive.

---

## Checklist Before Starting Android Services

Run these three checks on your Linux host:

```sh
# 1. Confirm minder.ko is loaded
lsmod | grep minder

# 2. Confirm primary devices and compatibility symlinks exist
ls -l /dev/minder /dev/binder

# 3. (If using container / binderfs mode) Confirm minderfs mount & features
ls -l /dev/minderfs /dev/binderfs /dev/minderfs/features
```

---

## Pointing Custom `libbinder` Builds Directly at `/dev/minder`

If you build `libbinder` on Linux outside Android (for example, standalone Linux daemons using AIDL IPC without legacy `binder` naming), you can pass `/dev/minder` directly to `ProcessState::initWithDriver()`:

```cpp
#include <binder/IPCThreadState.h>
#include <binder/ProcessState.h>

int main() {
    // Talk directly to Minder's native device node without going through /dev/binder
    android::sp<android::ProcessState> proc(
        android::ProcessState::initWithDriver("/dev/minder"));
    proc->setThreadPoolMaxThreadCount(4);
    proc->startThreadPool();
    android::IPCThreadState::self()->joinThreadPool();
    return 0;
}
```

---

## 32-bit Android Apps on 64-bit Kernels (`x86_64` & `aarch64`)

Modern 64-bit Android kernels (Android 8+) use the **64-bit Binder wire ABI** (`binder_uintptr_t = __u64`, protocol version `8`) for **both** 64-bit and 32-bit userspace apps.

Minder wires `.compat_ioctl = compat_ptr_ioctl` on both device nodes (`minder_fops`) and `minder-control` (`minder_ctl_fops`), sanitizing 32-bit user pointers cleanly on `x86_64` (IA32 compat) and `aarch64` (AArch32 compat) so 32-bit Android apps inside Waydroid communicate seamlessly with 64-bit system services.
