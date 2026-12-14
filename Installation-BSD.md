# Installing on BSD

> **In Plain Words:** Because Minder's core engine has zero Linux dependencies, it runs natively inside BSD kernels—not through an emulation layer. Each BSD gets a small C11 adapter under `pal/` that connects Minder to that BSD's virtual memory, locks, and `/dev` filesystem.

---

## Overview Across the BSDs

| BSD | Module Type | Device Nodes & `/dev/binder*` Symlinks | Diagnostics |
| --- | --- | --- | --- |
| **FreeBSD** | Loadable `minder.ko` (`kldload`) | Automatic in `devfs` via `make_dev` + `make_dev_alias` | `sysctl debug.minder.*` |
| **DragonFly BSD** | Loadable `minder.ko` (`kldload`) | Automatic in `devfs` via `make_dev` + `make_dev_alias` | `sysctl debug.minder.*` |
| **NetBSD** | Loadable `minder.kmod` (`modload`) | Created once with `mknod` + `ln -sf` | `sysctl debug.minder.*` |
| **OpenBSD** | Static `pseudo-device minder` (`libminder_core.a`) | Created once with `mknod` + `ln -sf` | `dmesg` kernel logs |

All BSD backends accept **both** native BSD ioctl encodings (`MINDER_BSD_IOCTL_*`) and Linuxulator ioctl encodings (`MINDER_LINUX_IOCTL_*`), so native BSD C/C++ programs and Linuxulator guests can talk to the same Minder driver.

---

## 1. FreeBSD

### Install from a Prebuilt `.pkg`

```sh
sudo pkg add minder-kmod-*.pkg
sudo kldload /boot/modules/minder.ko

# Optional: load automatically on every boot
sudo sysrc kld_list+="/boot/modules/minder.ko"
```

If your running kernel differs from the release version the package was built against, run the bundled rebuild helper:

```sh
sudo /usr/local/sbin/minder-freebsd-rebuild
```

### Build from Source

Make sure FreeBSD kernel sources are installed under `/usr/src/sys` (or set `SYSDIR`), plus `clang++` (base system):

```sh
cd pal/freebsd
make
sudo kldload ./minder.ko
```

Verify devices and `devfs` symlinks:

```sh
ls -l /dev/minder* /dev/binder*
sysctl debug.minder.stats
```

---

## 2. DragonFly BSD

### Install from a Prebuilt `.pkg`

```sh
sudo pkg add minder-kmod-*.pkg
sudo kldload /boot/modules/minder.ko
```

### Build from Source

DragonFly BSD's base `c++` (GCC) compiles the freestanding C++17 core directly:

```sh
cd pal/dragonfly
make
sudo kldload ./minder.ko
ls -l /dev/minder* /dev/binder*
sysctl debug.minder.stats
```

---

## 3. NetBSD

### Install from a Prebuilt `.tgz` Package

```sh
sudo pkg_add minder-kmod-*-netbsd-*.tgz
sudo /usr/pkg/sbin/minder-netbsd-install
sudo modload minder
```

### Build from Source

```sh
cd pal/netbsd
make
sudo modload ./minder.kmod
```

### Create Device Nodes and Compatibility Symlinks

Check `dmesg | tail` for the character major number (`<CMAJOR>`) assigned to `minder`, then create the primary nodes and compatibility symlinks:

```sh
sudo mknod -m 0666 /dev/minder         c <CMAJOR> 0 && sudo ln -sf minder         /dev/binder
sudo mknod -m 0666 /dev/hwminder       c <CMAJOR> 1 && sudo ln -sf hwminder       /dev/hwbinder
sudo mknod -m 0666 /dev/vndminder      c <CMAJOR> 2 && sudo ln -sf vndminder      /dev/vndbinder
sudo mknod -m 0600 /dev/minder-control c <CMAJOR> 3 && sudo ln -sf minder-control /dev/binder-control
```

---

## 4. OpenBSD (Static Kernel Integration)

OpenBSD disables untrusted runtime kernel modules by default (`securelevel`). Minder integrates cleanly into `/usr/src/sys` as a static `pseudo-device minder` linked against a freestanding `libminder_core.a` archive (zero C++ runtime symbols, zero `.init_array`/`.eh_frame` sections).

### Step 1: Build `libminder_core.a` (or Install the `.tgz` Package)

```sh
cd pal/openbsd
make -f Makefile.core
```

*(If installing from a release package, `doas pkg_add -D unsigned minder-kmod-*-openbsd-*.tgz && doas /usr/local/sbin/minder-openbsd-integrate` stages everything into `/usr/src/sys/dev/minder` automatically.)*

### Step 2: Wire into `/usr/src/sys`

1. Stage sources into `/usr/src/sys/dev/minder/`:
   ```sh
   doas mkdir -p /usr/src/sys/dev/minder
   doas cp -r include core pal/openbsd/* /usr/src/sys/dev/minder/
   ```
2. Append `pal/openbsd/files.minder` to `/usr/src/sys/conf/files`.
3. Register `cdev_minder_init(NMINDER, minder)` and `cdev_decl(minder);` in your architecture's `conf.c` (for example, `sys/arch/amd64/amd64/conf.c` or `sys/arch/arm64/arm64/conf.c`).
4. Add to your kernel config (e.g. `GENERIC`):
   ```text
   pseudo-device minder
   makeoptions CPPFLAGS+="-I$S/dev/minder/include -I$S/dev/minder -DMINDER_KERNEL=1 -DMINDER_OS_OPENBSD=1"
   makeoptions LIBMINDER="$S/dev/minder/libminder_core.a"
   ```
5. Add `$(LIBMINDER)` to the link rule in `Makefile.${MACHINE}`, compile, install the new kernel, and reboot.

### Step 3: Create Device Nodes and Symlinks

Using the `<MAJOR>` index from `conf.c`:

```sh
doas mknod -m 0666 /dev/minder         c <MAJOR> 0
doas mknod -m 0666 /dev/hwminder       c <MAJOR> 1
doas mknod -m 0666 /dev/vndminder      c <MAJOR> 2
doas mknod -m 0600 /dev/minder-control c <MAJOR> 3

doas ln -sf minder         /dev/binder
doas ln -sf hwminder       /dev/hwbinder
doas ln -sf vndminder      /dev/vndbinder
doas ln -sf minder-control /dev/binder-control
```
