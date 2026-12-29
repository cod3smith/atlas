<!--
SPDX-FileCopyrightText: 2026 Kelyn <kelyn.njeri@gmail.com>

SPDX-License-Identifier: Apache-2.0
-->

# Atlas

A Unix-like kernel with a shell, written in Chuma plus a little assembly.

**Status:** waiting on Chuma, which needs native code and a way to run without
an operating system underneath it.

## What it should become

- Boots in an emulator and gives you a shell
- Feels like Ubuntu's terminal, without its desktop, drivers or apps
- Runs Iris programs, on their own VM, as the finale

## What you'll learn by building it

- Booting, interrupts and timers
- Virtual memory
- Processes, system calls and scheduling
- Filesystems and device drivers

## Order

1. Boot and print to the serial console
2. Interrupts and a timer
3. Memory management
4. Processes and system calls
5. Filesystem and shell
6. The Iris VM

## Layout

See [docs/structure.md](docs/structure.md).
