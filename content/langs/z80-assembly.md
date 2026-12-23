---
title: "Z80 Assembly"
category: "ハードウェア・低水準"
ext: "z80"
---

~~~~
; CP/M
    org 100h
    ld de, msg
    ld c, 9
    call 5
    ret
msg: db "Hello, World!$"
~~~~
