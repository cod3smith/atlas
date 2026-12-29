<!--
SPDX-FileCopyrightText: 2026 Kelyn <kelyn.njeri@gmail.com>

SPDX-License-Identifier: Apache-2.0
-->

# Atlas folder structure

Create a folder when its first real file arrives, not before. The number in
brackets is the step in the README's build order that brings it.

```
atlas/
  README.md
  docs/
    structure.md          this file
    design.md             [1]  what we decided, and why
    memory-map.md         [1]  what lives at which address
    syscalls.md           [4]  every system call
    lessons/              [1]  one per step
  kernel/                 runs with full control of the machine
    main.chu              [1]
    arch/
      arm64/              [1]  everything specific to one processor
        boot.s            [1]
        linker.ld         [1]
        interrupts.s      [2]
        paging.chu        [3]
        switch.s          [4]  swaps one process for another
    drivers/
      serial.chu          [1]
      timer.chu           [2]
      disk.chu            [5]
    memory/               [3]  page allocator, heap, address spaces
    process/              [4]  processes and the scheduler
    syscall/              [4]  the only door from user programs
    fs/                   [5]
  user/                   ordinary programs, with no special powers
    lib/                  [4]  wraps system calls for the programs below
    shell/                [5]
    bin/                  [5]  ls, cat, echo and friends
    iris/                 [6]  what it takes to run the Iris VM here
  tools/                  [1]  build a disk image, start the emulator
  tests/                  [1]  boot in the emulator, check the output
```

## Rules

1. **`kernel/` and `user/` share no code except system call numbers.** Programs
   reach the kernel only through `syscall/`.
2. **Processor-specific code stays in `arch/`.** Supporting another processor
   means adding a folder there, not editing the rest.
3. **The kernel uses Chuma's `core`, never `std`.** `std` expects an operating
   system, and here you are writing it.

`arm64` is a proposal, because your Mac uses the same kind of processor. We
confirm it when Atlas starts.
