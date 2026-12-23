---
title: "MIPS Assembly"
category: "ハードウェア・低水準"
ext: "s"
---

~~~~
# SPIM / MARS
.data
msg: .asciiz "Hello, World!\n"
.text
main:
    li $v0, 4
    la $a0, msg
    syscall
    li $v0, 10
    syscall
~~~~
