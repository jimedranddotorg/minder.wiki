# Installing on Linux

> **In Plain Words:** On Linux, Minder compiles into a single loadable kernel module named `minder.ko`. Once installed, it loads automatically at boot, creates `/dev/minder*` devices, and sets up `/dev/binder*` symlinks so tools like Waydroid work right away.

---

## Before You Start

You need three things installed from your distribution's package manager:

1. **Kernel build headers** for your running kernel (`uname -r`).
2. **`make`** and standard build tools.
3. **A C++ compiler matching your kernel's C compiler** (`g++` for GCC kernels, `clang++` for Clang-built kernels).

Quick package hints by distro family:

```sh
# openSUSE Tumbleweed / Leap
sudo zypper install make gcc gcc-c++ kernel-default-devel

# Fedora / RHEL / CentOS Stream / Alma / Rocky
sudo dnf install make gcc gcc-c++ kernel-devel

# Mageia / OpenMandriva / ROSA
sudo dnf install make gcc gcc-c++ kernel-devel dkms

# Arch / CachyOS (add clang + llvm if running a Clang-built kernel)
sudo pacman -S base-devel linux-headers
```

---

## Option 1: Build and Install Directly from Source

Best when you want full control or are testing patches:

```sh
git clone https://github.com/jimedranddotorg/minder.git
cd minder

# Compile minder.ko against your currently running kernel
make modules

# Install minder.ko, boot-time autoload config, and udev symlink rules
sudo make install

# Load the module now
sudo modprobe minder
```

### Building for Specific Kernels or Cross-Compiling

```sh
# Build against a Clang-compiled kernel
make modules LLVM=1

# Build against a custom kernel directory
make modules KDIR=/usr/src/linux-6.18.67-obj/x86_64/default

# Cross-compile for ARM64 (aarch64) from an x86_64 host
make modules ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- KDIR=/path/to/arm64-kernel
```

To uninstall a source build cleanly:

```sh
sudo make uninstall
```

---

## Option 2: Install with DKMS (Automatic Kernel Updates)

With DKMS, your system automatically recompiles `minder.ko` every time a kernel update arrives. Minder's `dkms.conf` detects Clang-built kernels (`CONFIG_CC_IS_CLANG=y`) automatically.

```sh
sudo ./INSTALL.sh
```

To remove the DKMS module and config files later:

```sh
sudo ./UNINSTALL.sh
```

---

## Option 3: Hybrid Prebuilt + Source Release Tarballs

Release archives ship a prebuilt `minder.ko` alongside full bundled source code. If the prebuilt binary matches your running kernel's `vermagic`, it installs immediately; otherwise it compiles from the bundled source automatically:

```sh
tar -xJf minder-kmod-*.tar.xz
cd minder-kmod-*
sudo ./install.sh
```

Useful installer flags:

- `sudo ./install.sh --source-only` — Always compile from bundled source.
- `sudo ./install.sh --sign-key key.pem --sign-cert cert.x509` — Sign `minder.ko` for UEFI Secure Boot before installing.
- `sudo ./uninstall.sh` — Unload and remove the module.

---

## Option 4: RPM Distribution Packages

Minder ships tailored `.spec` files under `src-rpm/` so each RPM ecosystem gets native integration (and clean upgrades from retired `binder-dkms` or `binder-kmp` packages via `Provides`/`Obsoletes`).

### openSUSE (Tumbleweed, Leap, MicroOS, SLES)

openSUSE has two native options in `src-rpm/opensuse/`:

1. **`minder-kmp` (Kernel Module Package):** Builds flavour-specific RPMs (`minder-kmp-default`, `minder-kmp-longterm`) via `%kernel_module_package` on OBS (`osc build`).
2. **`minder-dkms`:** Source DKMS package with an automatic systemd rebuild unit.

### Mageia, OpenMandriva Lx, and ROSA Linux

Build `src-rpm/mandriva-family/dkms-minder.spec`:

```sh
./scripts/release-helper.sh rpm mandriva-family dist
sudo dnf install dist/dkms-minder-*.rpm
```

### PCLinuxOS (SysVinit, Zero systemd)

`src-rpm/pclinuxos/dkms-minder.spec` uses `/etc/modprobe.preload.d/minder` and udev rules with zero `systemd` dependencies or macros:

```sh
./scripts/release-helper.sh rpm pclinuxos dist
sudo apt-get install ./dist/dkms-minder-*.rpm
```

### Fedora, RHEL, and Other RPM Distros

Use the vendor-neutral specs in `src-rpm/generic/` (`minder-dkms.spec` or `minder-source.spec`):

```sh
./scripts/release-helper.sh rpm generic dist
sudo dnf install dist/minder-dkms-*.noarch.rpm
```

---

## Verifying Your Installation

After loading `minder`, check that the module is active and the compatibility symlinks point to Minder's device nodes:

```sh
lsmod | grep minder
ls -l /dev/minder* /dev/binder*
```

Expected layout:

```text
crw-rw-rw- 1 root root 10, ... /dev/minder
crw-rw-rw- 1 root root 10, ... /dev/hwminder
crw-rw-rw- 1 root root 10, ... /dev/vndminder
lrwxrwxrwx 1 root root       6 /dev/binder -> minder
lrwxrwxrwx 1 root root       8 /dev/hwbinder -> hwminder
lrwxrwxrwx 1 root root       9 /dev/vndbinder -> vndminder
```

### Module Parameters

You can customize Minder via `/etc/modprobe.d/minder.conf`:

| Parameter | Default | Description |
| --- | --- | --- |
| `devices` | `"minder,hwminder,vndminder"` | Comma-separated static devices created in `/dev` (and default nodes inside `minderfs`) |
| `static_devices` | `true` (`1`) | Set to `0` if you only want dynamic `minderfs` mounts and no global `/dev` nodes |
| `fs_name` | `"minder"` | Primary filesystem type name (`binder` alias is also registered when available) |
| `debug_mask` | `0` | Runtime diagnostic logging bitmask (writable live via `/sys/module/minder/parameters/debug_mask`) |
