# Troubleshooting and Debugging

> **In Plain Words:** Something not starting—Waydroid complaining about Binder, `modprobe` rejected by Secure Boot, or an AIDL service returning an unexpected error? Start with the quick checks below, then turn on Minder's live diagnostics if you need to look deeper.

---

## 1. Quick Symptom-to-Fix Guide

### "`modprobe: ERROR: could not insert 'minder': Key was rejected by service`"
UEFI **Secure Boot** is enabled on your Linux machine, so the kernel refuses unsigned modules.
- **Fix A (Hybrid tarball):** Run `sudo ./install.sh --sign-key /path/to/MOK.priv --sign-cert /path/to/MOK.der` using an enrolled Machine Owner Key (`mokutil --import`).
- **Fix B (DKMS):** Configure `mok_signing_key` and `mok_certificate` in `/etc/dkms/framework.conf` and enroll DKMS's MOK certificate.

### "Waydroid says Binder node is missing"
Check both the primary Minder devices and their symlinks:

```sh
lsmod | grep minder
ls -l /dev/minder* /dev/binder*
```

If `minder` is loaded and `/dev/minder` exists, but `/dev/binder` is missing (for example, on a minimal setup without `udevd`), reload udev rules or create the symlink:

```sh
sudo udevadm control --reload-rules && sudo udevadm trigger --subsystem-match=misc
# Or on a system without udev:
sudo ln -sf minder /dev/binder
sudo ln -sf hwminder /dev/hwbinder
sudo ln -sf vndminder /dev/vndbinder
```

### "`skipping IBT-sealed indirect hook '...' (no ENDBR64)` in `dmesg`"
This is **informational, not an error**! On `x86_64` kernels with Intel CET/IBT (`CONFIG_X86_KERNEL_IBT=y`), the kernel seals unused internal symbols by replacing `ENDBR64` with a poison NOP. Minder detects sealed hooks safely before calling them and switches automatically to exported kernel fallbacks (`close_fd`, `filp_close`, `task_tgid_nr_ns`, `mmput_async`).

---

## 2. Live `debug_mask` Logging

You can turn on granular kernel log categories at runtime without reloading `minder`:

```sh
# Linux: enable transaction + open/close + user-error logs
echo 0x2206 | sudo tee /sys/module/minder/parameters/debug_mask
sudo dmesg -w | grep minder

# Reset back to quiet when done
echo 0 | sudo tee /sys/module/minder/parameters/debug_mask
```

On FreeBSD, DragonFly BSD, and NetBSD:

```sh
sudo sysctl debug.minder.debug_mask=8710
```

Common `debug_mask` bit values (`core/debug.hpp`):

| Hex Bit | Category | What It Logs |
| --- | --- | --- |
| `0x0002` | `DBG_USER_ERROR` | Invalid handles, bad offsets, malformed commands from userspace |
| `0x0004` | `DBG_FAILED_TRANSACTION` | Dropped or rejected transactions (OOM, frozen, dead target, FD failure) |
| `0x0020` | `DBG_OPEN_CLOSE` | Process open, mmap, flush, and deferred release |
| `0x0200` | `DBG_TRANSACTION` | Every outgoing and incoming transaction & reply |
| `0x2000` | `DBG_DEAD_TRANSACTION` | Undelivered work canceled when a process exits |

---

## 3. Inspecting Live State via `minder_logs/` (or `sysctl`)

When `minderfs` is mounted with `-o stats=global` (requires `CAP_SYS_ADMIN`):

```sh
sudo mkdir -p /dev/minderfs
sudo mount -t minder -o stats=global minder /dev/minderfs

cat /dev/minderfs/minder_logs/stats
cat /dev/minderfs/minder_logs/state
cat /dev/minderfs/minder_logs/transactions
cat /dev/minderfs/minder_logs/proc/<PID>
```

*(For backward compatibility with Android debugging scripts, `/dev/minderfs/binder_logs` is a VFS symlink to `minder_logs`.)*

On FreeBSD, DragonFly BSD, and NetBSD, read the equivalent live snapshots via `sysctl`:

```sh
sysctl debug.minder.stats
sysctl debug.minder.state
sysctl debug.minder.transactions
```

---

## 4. Linux `ftrace` / `perf` Tracepoints

Minder exports dedicated kernel tracepoints under `/sys/kernel/tracing/events/minder/`:

- `minder:minder_ioctl` / `minder:minder_ioctl_done`
- `minder:minder_transaction` / `minder:minder_transaction_received`
- `minder:minder_transaction_fd_send` / `minder:minder_transaction_fd_recv`
- `minder:minder_wait_for_work`
- `minder:minder_command` / `minder:minder_return`

Enable live tracing in two commands:

```sh
echo 1 | sudo tee /sys/kernel/tracing/events/minder/enable
sudo cat /sys/kernel/tracing/trace_pipe
```
