---
title: "CS Fundamentals: OS - Operating System"
description:  Operating System
pubDatetime: 2026-10-10T22:11:07.000+05:30
author: Aayushmaan Soni
slug: /cs-fundamentals/os
tags: ["os"]
draft: true
featured: false
series:  CS Fundamentals
seriesOrder:  3
---

# 0. What an OS Is
- **OS (Operating System)**: Software that has 2 main job; it manages hardware (scheduling CPU time, allocating RAM, and handling network/disk I/O, ...); it provides abstractions and isolation (gives every process the illusion that it has the entire CPU and all the RAM to itself; You never write code to spin a hard drive platter; you just call a socket or a file descriptor and the OS handles the physics (abstraction))
- **Kernel Space**: Ring 0 (CPU Privlage Ring); Has absolute, unrestricted access to all hardware, memory, and CPU instructions. If code crashes here, the entire machine halts (Kernel Panic / Blue Screen of Death)
- **User Space**: Ring 3; Where your code, databases, and web servers run. It is heavily restricted. A user-space process cannot directly read the disk, send a network packet, or access another process's memory. If a program tries to access memory it doesn't own, the hardware catches it and the OS kills the process (Segmentation Fault), but the rest of the system keeps running
- Rings 1 and 2 could be used for operating system services or device drivers that needed more privileges than ordinary applications but fewer than the kernel
- System Call**: Since user-space apps are restricted, they must ask the kernel to do privileged tasks for them. A system call (`syscall`) is the API for the kernel (e.g., `open()`, `read()`, `write()`, `fork()`, `execve()`).
- `strace` command in linux logs all ssystem clal happening ins system we cna use it to see why a node.js server is stuck or anyhitng like that
- **kernel types**
  - **Monolithic**: The entire kernel runs in Ring 0. Device drivers, file systems, and network stacks are all part of one massive binary. It is incredibly fast because there is no overhead to communicate between components, but a bug in a niche audio driver can crash the whole machine. Linux is monolithic.
  - **Microkernel**: Only the absolute bare minimum (scheduling, basic memory management, and IPC) runs in Ring 0. Everything else, including file systems and drivers, runs as standard user-space processes. It is extremely stable—if the network driver crashes, it just restarts like a normal app—but slower because components must talk to each other via inter-process communication (IPC). MINIX and QNX (used in cars and industrial systems) are microkernels
  - **Hybrid**: A pragmatic mix. They run a large monolithic core but pull certain vulnerable components (like third-party drivers or graphics subsystems) into user space for stability. Windows NT and macOS (XNU) use this approach
- **The Boot Process**:
  - **Firmware (UEFI/BIOS)**: When the power button is pressed, the hardware runs firmware embedded on the motherboard. It performs a basic hardware check (POST) and looks for a bootable drive
  - **Bootloader (GRUB)**: The firmware loads the bootloader from the drive's master boot record or EFI partition. The bootloader's only job is to locate the OS kernel on the disk and load it into RAM
  - **Kernel**: The kernel takes control of the CPU. It initializes memory management, sets up hardware drivers, and mounts the root filesystem as read-only
  - **Init (systemd)**: The kernel spawns the very first user-space process, which is always assigned Process ID (PID) 1. On modern Linux, this is usually `systemd`. PID 1 is the ancestor of all other processes. It starts the background services (network daemons, sshd, Docker daemon) and brings up the login prompt. If PID 1 ever dies, the kernel intentionally crashes the system

# 1. Processes
- **Process**: program in execution; To the OS, a process is represented by a PCB (Process Control Block)—a C struct in the kernel that holds the process ID (PID), memory limits, open file descriptors, and current CPU registers
- **Process States**:
  - **New**: being created.
  - **Ready**: loaded in RAM, waiting for a CPU core to become available.
  - **Running**: actively executing instructions on a CPU.
  - **Waiting (Blocked)**: paused, waiting for I/O (disk, network, or a lock).
  - **Terminated**: finished execution
- **`fork()`**: Clones the current process exactly. To make this instant, Linux uses Copy-on-Write (CoW): it doesn't actually copy the RAM; both processes point to the same physical memory pages until one of them tries to modify a page. (Real-world: Redis uses fork() for its background RDB snapshots (BGSAVE)—it gets a frozen-in-time copy of your database with almost zero memory overhead).
- **`exec()`**: Replaces the cloned process's memory space with a brand new program (e.g., loading the ls binary)
- - **`wait()`**: The parent process pauses to collect the exit status of the child. This is exactly what your shell does when you type a command
- **Orphan**: The parent dies before the child. The OS re-parents the orphan to PID 1 (init), which acts as a foster parent
- **Zombie**: The child dies, but the parent forgot to call wait() to read its exit code. The process is dead, its memory is freed, but its PCB remains in the process table
- **The Docker PID 1 problem**: If your Node or Python app runs as PID 1 in a container and spawns children, it usually doesn't have the code to "reap" zombies. If a child dies, it becomes a zombie forever, eventually exhausting the OS process table. Fix: Use docker run --init or ENTRYPOINT ["/sbin/tini", "--"] in your Dockerfile to inject a tiny init system that reaps zombies properly
- **SIGINT (2)**: Triggered by Ctrl+C. A polite request to interrupt
- **SIGTERM (15)**: A polite request to terminate. The app can catch this, stop accepting new requests, finish inflight HTTP responses, close DB connections, and exit cleanly. Kubernetes and Docker always send SIGTERM first when shutting down a pod/container
- **SIGKILL (9)**: "Drop everything and die." The app cannot catch, block, or ignore this. The OS kernel immediately destroys the process. If your app ignores `SIGTERM`, Kubernetes waits 30 seconds (`terminationGracePeriodSeconds`) and then drops the hammer with `SIGKILL`
- **SIGHUP (1)**: Originally "terminal hangup" (when SSH drops). Now widely used as a convention to tell daemons (like Nginx or Prometheus) to reload their config files without dropping active connections
- **`143` (128 + 15)**: Killed by SIGTERM. Normal behavior during a Kubernetes rolling deployment or scale-down
- **`137` (128 + 9)**: Killed by `SIGKILL`. Engineer note: 99% of the time, an exit code of 137 means the Linux OOM (Out Of Memory) Killer assassinated your process because your container exceeded its RAM limit
