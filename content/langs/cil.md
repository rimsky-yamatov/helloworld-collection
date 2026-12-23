---
title: "CIL"
category: "JVM・.NET"
ext: "il"
---

~~~~
.assembly extern mscorlib {}
.assembly Hello {}
.method static void Main() {
    .entrypoint
    ldstr "Hello, World!"
    call void [mscorlib]System.Console::WriteLine(string)
    ret
}
~~~~
