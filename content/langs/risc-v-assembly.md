---
title: "RISC-V Assembly"
category: "ハードウェア・低水準"
ext: "s"
---

~~~~
# RV64 / Linux
.global _start
.text
_start:
    li a0, 1
    la a1, msg
    li a2, 14
    li a7, 64
    ecall
    li a0, 0
    li a7, 93
    ecall
msg: .ascii "Hello, World!\n"
~~~~
