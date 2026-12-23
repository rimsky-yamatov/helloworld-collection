---
title: "6502 Assembly"
category: "ハードウェア・低水準"
ext: "s"
---

~~~~
; Apple II / ca65
COUT = $FDED
    ldx #0
loop:
    lda msg,x
    beq done
    ora #$80
    jsr COUT
    inx
    bne loop
done:
    rts
msg:
    .byte "Hello, World!", 0
~~~~
