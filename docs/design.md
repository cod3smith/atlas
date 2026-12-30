<!--
SPDX-FileCopyrightText: 2026 Kelyn <kelyn.njeri@gmail.com>

SPDX-License-Identifier: Apache-2.0
-->

# Atlas design

Placeholder: step 1. We write this together before any code.

## Decided

- A Unix-like kernel with a shell, written in Chuma plus a little assembly.
- It runs in an emulator.
- User programs reach the kernel only through system calls.

## To decide

- The processor. `arm64` is the proposal.
- Which emulator, and which machine it imitates.
- The disk format.
