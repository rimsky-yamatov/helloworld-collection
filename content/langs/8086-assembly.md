---
title: "8086 Assembly"
category: "ハードウェア・低水準"
ext: "asm"
---

~~~~
; MS-DOS .COM
    org 100h
    mov ah, 9
    mov dx, msg
    int 21h
    ret
msg: db "Hello, World!$"
~~~~
