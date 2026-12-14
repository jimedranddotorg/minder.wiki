# Waydroid and Containers

> **In Plain Words:** Tools like Waydroid run an entire Android system inside a lightweight Linux container (LXC). That container needs its own private IPC mailboxes—and accurate PID/UID translation between the container and your host PC—without interfering with anything else on your system. Minder's `minderfs` filesystem handles all of that automatically.

---

## How Waydroid Finds Minder Without Any Hacks

Waydroid expects either:

1. A dynamic filesystem it can mount with `mount -t binder binder /dev/binderfs`, **or**
2. Pre-existing character devices at `/dev/binder`, `/dev/hwbinder`, and `/dev/vndbinder` (or `/dev/anbox-binder` / `/dev/waydroid-binder` created via `binder-control`).

Minder satisfies **every** path simultaneously while keeping Minder's own names primary:

```text
  Waydroid / LXC Container
  ========================
       |
       +--> mount -t binder binder /dev/binderfs  (works via 'binder' fs alias!)
       |      or
       +--> /dev/binderfs -> /dev/minderfs        (works via host symlink!)
              |
              +-- minder-control  <--- binder-control (VFS symlink)
              +-- minder          <--- binder         (VFS symlink)
              +-- hwminder        <--- hwbinder       (VFS symlink)
              +-- vndminder       <--- vndbinder      (VFS symlink)
              +-- features/       (oneway_spam_detection, freeze_notification, ...)
```

---

## Quick Start: Running Waydroid on Minder

### Step 1: Load `minder` and Check Symlinks

```sh
sudo modprobe minder
ls -l /dev/minder* /dev/binder*
```

You should see `/dev/minder`, `/dev/hwminder`, and `/dev/vndminder`, along with `/dev/binder -> minder`, `/dev/hwbinder -> hwminder`, and `/dev/vndbinder -> vndminder`.

*(Note: Waydroid checks `modprobe binder_linux` at startup. Because `minder.ko` exports `MODULE_ALIAS("binder_linux")`, Waydroid's `modprobe binder_linux` automatically loads `minder.ko`!)*

### Step 2: Initialize and Start Waydroid

```sh
sudo waydroid init
sudo systemctl start waydroid-container
waydroid session start
```

Check Waydroid's container status:

```sh
sudo waydroid status
```

---

## Mounting `minderfs` Manually (Multi-Container & LXC / Incus Setups)

If you run multiple isolated Android containers or rootless LXC / Incus guests, each container can mount its own independent `minderfs` instance (`FS_USERNS_MOUNT` is enabled):

```sh
# Minder-native mount with /dev/binderfs symlink
sudo mkdir -p /dev/minderfs
sudo mount -t minder -o max=64,stats=global minder /dev/minderfs
sudo ln -sfn /dev/minderfs /dev/binderfs
```

Inspect what Minder created inside `/dev/minderfs`:

```sh
ls -la /dev/minderfs
```

```text
crw------- 1 root root 511, 0 ... minder-control
lrwxrwxrwx 1 root root     14 ... binder-control -> minder-control
crw------- 1 root root 511, 1 ... minder
lrwxrwxrwx 1 root root      6 ... binder -> minder
crw------- 1 root root 511, 2 ... hwminder
lrwxrwxrwx 1 root root      8 ... hwbinder -> hwminder
crw------- 1 root root 511, 3 ... vndminder
lrwxrwxrwx 1 root root      9 ... vndbinder -> vndminder
drwxr-xr-x 2 root root      0 ... features
drwxr-xr-x 3 root root      0 ... minder_logs
lrwxrwxrwx 1 root root     11 ... binder_logs -> minder_logs
```

### Mount Options

| Option | Values | Meaning |
| --- | --- | --- |
| `max=<N>` | `0` .. `4096` | Cap the number of devices that can be allocated inside this mount (non-init IPC namespaces are capped at `1024` minors to prevent minor exhaustion). |
| `stats=global` | `global` | Expose `minder_logs/` (and `binder_logs` symlink) with `stats`, `state`, `transactions`, and `proc/<pid>` diagnostic files. Requires `CAP_SYS_ADMIN`. |

---

## Creating Custom Isolated Devices via `minder-control`

Container managers often allocate dedicated device nodes (such as `waydroid-binder`) using the `MINDER_LINUX_IOCTL_CTL_ADD` ioctl (`_IOWR('b', 1, struct minder_binderfs_device)`):

```c
#include <fcntl.h>
#include <sys/ioctl.h>
#include <unistd.h>
#include "minder_uapi.h"

int ctl_fd = open("/dev/minderfs/minder-control", O_RDONLY | O_CLOEXEC);
struct minder_binderfs_device req = { .name = "waydroid-minder" };
ioctl(ctl_fd, MINDER_LINUX_IOCTL_CTL_ADD, &req);
close(ctl_fd);
/* /dev/minderfs/waydroid-minder now exists with major=req.major, minor=req.minor */
```

---

## PID and User Namespace Accuracy in Containers

Containers run inside isolated Linux **PID namespaces** and often **unprivileged user namespaces** (where container `root` UID `0` maps to an unprivileged host UID like `100000`). Minder handles both accurately:

- **PID namespaces (`sender_pid`):** Minder resolves `sender_pid` against the **receiver's active PID namespace** via `task_tgid_nr_ns()`, so Android's `servicemanager` and `ActivityManager` inside LXC see container-local PIDs (like PID `1` or `420`) rather than leaking host PIDs or `0`.
- **User namespaces (`sender_euid`):** Minder captures the sender's raw kernel `kuid_t` once and translates it into the receiver's user namespace on delivery—avoiding double-translation bugs that would turn container UIDs into `overflowuid` (`65534`).
