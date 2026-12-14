# Minder for Beginners (ELI5)

Welcome! You do not need to be a kernel hacker to understand what Minder does or how to use it. This page explains every piece using everyday ideas first, then shows you the real commands.

---

## 1. What Problem Does Minder Solve?

Imagine two apps on your computer as two kids sitting in **locked rooms** next to each other:

- Kid A (say, a camera service) has a photo.
- Kid B (say, a chat app) wants to show that photo on screen.

For safety, your operating system locks each room so apps cannot sneak into each other's memory. If Kid A wants to talk to Kid B, they need a **trusted messenger** in the hallway who can carry notes—and occasionally hand over a key to a locker—after checking the rules.

```text
  +----------------+         +------------------+         +----------------+
  |   App A Room   | ------> |  Minder Hallway  | ------> |   App B Room   |
  | (Camera App)   |  "Here" | (Kernel Driver)  |  "Here" |  (Chat App)    |
  +----------------+         +------------------+         +----------------+
```

That hallway messenger is called **IPC** (*Inter-Process Communication*). **Minder** is that messenger.

---

## 2. What Is a Kernel Module?

Your operating system has two floors:

1. **Userspace (upstairs):** Where normal apps live (browsers, games, Waydroid, terminal commands). If an app crashes, only that app closes.
2. **Kernel space (downstairs):** The engine room that talks to hardware and enforces rules between apps.

A **kernel module** (like `minder.ko` on Linux or FreeBSD, or `minder.kmod` on NetBSD) is a plug-in for the downstairs engine room. You can load it when you need it—without rebooting your computer!

---

## 3. Why Is It Called "Minder" Instead of "Binder"?

Android originally created a messenger called **Binder**, written in C (`binder.c` inside the Linux kernel).

In **Linux 7.4**, Linux removed `binder.c` and switched to a version written only in the **Rust** programming language. That works great if your kernel uses Rust, but:

- Some Linux kernels and hardware setups only build with C/C++.
- BSD operating systems (FreeBSD, DragonFly BSD, NetBSD, OpenBSD) have their own C kernels.

**Minder** continues the C/C++ path as its own independent driver.

---

## 4. How Symlinks Keep Old Apps Happy

Wait—if old apps (like Waydroid) look for a mailbox named `/dev/binder`, and Minder creates a mailbox named `/dev/minder`, won't old apps get confused?

Not at all! Minder puts up a **forwarding sign** (called a **symlink**):

```text
  App asks for:   /dev/binder
                      |
                      v  (symlink: forwarding sign)
  Opens instead:  /dev/minder
```

Here are the three default mailboxes Minder creates, plus their forwarding signs:

| Minder Mailbox | Forwarding Sign (Symlink) | What Uses It |
| --- | --- | --- |
| `/dev/minder` | `/dev/binder` | Normal apps and system services |
| `/dev/hwminder` | `/dev/hwbinder` | Hardware services (audio, sensors, graphics) |
| `/dev/vndminder` | `/dev/vndbinder` | Vendor helper services |

And when a container tool mounts a whole folder of mailboxes (`minderfs`), Minder does the exact same trick inside that folder (`binder-control -> minder-control`, `binder -> minder`, and so on). Old apps work without changing a single line of code, and new apps can use `/dev/minder` directly.

---

## 5. What Is AIDL?

If Minder is the messenger carrying envelopes, **AIDL** (*Android Interface Definition Language*) is the **form printed on the paper inside the envelope**.

Instead of inventing messy raw bytes every time two programs talk, AIDL agrees on neat boxes:

```text
  +----------------------------------------------------------+
  | Envelope Header: "This form is for IMinderCalculator"    |
  +----------------------------------------------------------+
  | Box 1: First number  = 19                                |
  | Box 2: Second number = 23                                |
  +----------------------------------------------------------+
```

The receiver checks the header, reads `19` and `23`, writes `Status: OK` and `42` on a reply sheet, and hands it back to Minder.

---

## 6. Try Minder in 3 Commands (No Root Needed!)

Want to see Minder send real messages right now without even touching your kernel? Minder includes a safe "practice mode" (`pal/userspace/`) that runs as a regular program:

```sh
git clone https://github.com/jimedranddotorg/minder.git
cd minder
make test
```

You will see 15 tests run in a few milliseconds, printing step-by-step `[STEP ... ms]` logs as simulated apps pass numbers, text, files, and callbacks through Minder.

---

## Next Steps

- Ready to install the real kernel driver on Linux? Go to **[Installing on Linux](Installation-Linux)**.
- Running FreeBSD, DragonFly BSD, NetBSD, or OpenBSD? Go to **[Installing on BSD](Installation-BSD)**.
- Setting up Waydroid? Go to **[Waydroid and Containers](Waydroid-and-Containers)**.
