<!--
SPDX-FileCopyrightText: 2026 Kelyn <kelyn.njeri@gmail.com>

SPDX-License-Identifier: Apache-2.0
-->

# Atlas folder structure

Everything below already exists, so every piece has a home from day one. A number
in brackets marks a placeholder and is the step in the README's build order
that fills it. Until then, the file holds only a note about what belongs in it. A
numbered folder holds only a README.

To list the placeholder files still waiting:

```bash
git grep -l "Placeholder: [a-z]"
```

When you add a file the layout doesn't list, add it here too, in the same commit.

```
atlas/
  README.md
  docs/
    structure.md          this file
    design.md             [1]  what we decided, and why
    memory-map.md         [1]  what lives at which address
    syscalls.md           [4]  every system call
    lessons/              [1]  one per step, listed in its README
  shared/                 the only code both sides use
    syscall_numbers.chu   [4]
  kernel/                 runs with full control of the machine
    main.chu              [1]
    arch/
      arm64/              everything specific to one processor
        boot.s            [1]
        linker.ld         [1]
        interrupts.s      [2]
        paging.chu        [3]
        switch.s          [4]  swaps one process for another
    drivers/
      serial.chu          [1]
      timer.chu           [2]
      disk.chu            [5]
    memory/
      pages.chu           [3]
      heap.chu            [3]
      address_space.chu   [3]
    process/
      process.chu         [4]
      scheduler.chu       [4]
    syscall/
      dispatch.chu        [4]  the only door from user programs
    fs/
      files.chu           [5]  paths and open files
      disk_format.chu     [5]
  user/                   ordinary programs, with no special powers
    lib/
      syscalls.chu        [4]  wraps system calls for the programs below
    shell/
      main.chu            [5]
    bin/
      ls.chu  cat.chu  echo.chu    [5]
    iris/                 [6]  what it takes to run the Iris VM here
  tools/
    build_image.sh        [1]
    run.sh                [1]  start the emulator
  tests/                  [1]  boot in the emulator, check the output
```

## Rules

1. **`kernel/` and `user/` share only what is in `shared/`.** That is the system
   call numbers and nothing else. Programs reach the kernel only through
   `kernel/syscall/`.
2. **Processor-specific code stays in `arch/`.** Supporting another processor
   means adding a folder there, not editing the rest.
3. **The kernel uses Chuma's `core`, never `std`.** `std` expects an operating
   system, and here you are writing it.

`arm64` is a proposal, because your Mac uses the same kind of processor. We
confirm it when Atlas starts.
