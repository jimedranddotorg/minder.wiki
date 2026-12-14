# Welcome to the Minder Wiki

**Minder** is an independent, portable C++17 inter-process communication (IPC) kernel driver for Linux and BSD operating systems.

> **In Plain Words:** Think of Minder as a high-speed post office inside your operating system's kernel. Programs (like Android apps, Waydroid containers, or native C++ services) hand envelopes to Minder, and Minder delivers them safely—even when they include open files or live callback handles.

---

## Why Minder Exists (The Post-Linux 7.4 Story)

For years, Android and Linux containers relied on a C kernel driver called `binder.c` to pass messages between processes. In **Linux 7.4**, upstream Linux removed `binder.c` (~11,470 lines of C) and replaced it exclusively with `rust_binder`, making a kernel Rust compiler toolchain mandatory for upstream Binder.

That left an important gap:

- Linux distributions, custom kernels, and architectures building **without a kernel Rust toolchain** lost the C driver.
- Non-Linux kernels—**FreeBSD, DragonFly BSD, NetBSD, and OpenBSD**—could not share an upstream Rust-only Linux subsystem.

**Minder** carries the non-Rust C/C++ lineage forward as an **independent project**:

- Its core engine is written in **freestanding C++17** (no STL, no exceptions, no RTTI, no OS headers).
- Each operating system plugs into a small **C11 Platform Abstraction Layer (PAL)**.
- Minder uses its own primary identity (`/dev/minder`, `/dev/hwminder`, `/dev/vndminder`, and the `minder` filesystem), while automatically providing `/dev/binder*` symlinks and a `binder` filesystem alias so **existing tools never break**.

---

## Architecture at a Glance

```text
  Userspace Apps, Waydroid, LXC, libbinder, or C++17 AidlParcel Services
  ======================================================================
          |                              |
   /dev/minder*                   /dev/binder*  (symlinks -> minder*)
   /dev/minderfs                  /dev/binderfs (symlink or 'binder' fs alias)
          |                              |
          +--------------+---------------+
                         |
                         v
  +--------------------------------------------------------------------+
  |  Public Interface (include/)                                       |
  |  minder_uapi.h  |  minder_core.h  |  minder_pal.h                  |
  +--------------------------------------------------------------------+
                         |
                         v
  +--------------------------------------------------------------------+
  |  Portable Core Engine (core/) — Freestanding C++17                 |
  |  Transactions, Nodes, Handles, RangeAllocator, Freeze, Debug/Stats |
  +--------------------------------------------------------------------+
          |            |            |            |            |
          v            v            v            v            v
     pal/linux/   pal/freebsd/ pal/dragonfly/ pal/netbsd/ pal/openbsd/
                                                       (+ pal/userspace/)
```

---

## Where Should You Start?

Pick the path that matches what you want to do today:

### 1. New to Kernel Drivers or IPC?
- **[Minder for Beginners (ELI5)](Minder-for-Beginners)** — Start here if terms like "IPC", "kernel module", or "device symlink" feel unfamiliar. No background required.

### 2. Installing Minder & Running Containers
- **[Installing on Linux](Installation-Linux)** — Source builds, DKMS, prebuilt tarballs, openSUSE (KMP & DKMS), Fedora/RHEL, Mageia/OpenMandriva/ROSA, and PCLinuxOS.
- **[Installing on BSD](Installation-BSD)** — Native kernel drivers and packages for FreeBSD, DragonFly BSD, NetBSD, and OpenBSD.
- **[Waydroid and Containers](Waydroid-and-Containers)** — Mounting `minderfs`, verifying `/dev/binder*` symlinks, and running Waydroid or LXC/Incus containers.
- **[Troubleshooting and Debugging](Troubleshooting-and-Debugging)** — Quick fixes for Secure Boot, permissions, `debug_mask`, `minder_logs`, `ftrace`, and Netlink alerts.

### 3. Building & Running AIDL Services
- **[AIDL Overview and Wire Protocol](AIDL-Overview-and-Wire-Protocol)** — How Android 10–17 AIDL parcels work over Minder.
- **[C++17 AIDL Tutorial (AidlParcel)](AIDL-Cpp17-Tutorial)** — Build a working C++17 service, client, callback, and file-descriptor transfer without Android's build tree.
- **[Running Native Android AIDL Services](AIDL-Native-Android-Services)** — Run `aidl`-compiled `libbinder` and `libbinder_ndk` binaries on Minder unchanged.

### 4. Kernel Internals, Porting & Packaging
- **[Core Internals (Freestanding C++17)](Core-Internals)** — Inside `RefPtr`, `RBTree`, `RangeAllocator`, oneway queues, and the boolean `in_use` page shrinker.
- **[Cross-Architecture and Hardening](Cross-Architecture-and-Hardening)** — `x86_64` (Intel CET/IBT) and `aarch64` (4K/16K/64K pages, ARM64 BTI, Clang KCFI, weak atomics).
- **[Security and Isolation](Security-and-Isolation)** — LSM/SELinux hooks, PID/UID namespaces, `TF_CLEAR_BUF` secret wiping, and spam detection.
- **[UAPI and Protocol Reference](UAPI-and-Protocol-Reference)** — Complete tables of ioctls, `BC_*` commands, `BR_*` returns, and flat objects.
- **[PAL Contract and Porting Guide](PAL-Contract-and-Porting-Guide)** — Port Minder to a new CPU architecture (like `riscv64`) or a new operating system.
- **[Packaging and Release Engineering](Packaging-and-Release-Engineering)** — Rolling `yymmdd-<commit>` versions, OBS/RPM specs, hybrid tarballs, and BSD packages.
- **[Testing and Contributing](Testing-and-Contributing)** — Mandatory verbose tests (`TEST_VERBOSE=1`), ASan/UBSan, freestanding ELF checks, and patch guidelines.
