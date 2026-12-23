---
title: "LLVM IR"
category: "ハードウェア・低水準"
ext: "ll"
official: "https://llvm.org"
---

~~~~
@msg = private constant [14 x i8] c"Hello, World!\00"

declare i32 @puts(ptr)

define i32 @main() {
  call i32 @puts(ptr @msg)
  ret i32 0
}
~~~~
