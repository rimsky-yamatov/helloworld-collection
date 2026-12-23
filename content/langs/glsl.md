---
title: "GLSL"
category: "ハードウェア・低水準"
ext: "glsl"
official: "https://khronos.org/opengl/"
---

~~~~
#version 430
#extension GL_EXT_debug_printf : enable
layout(local_size_x = 1) in;

void main() {
    debugPrintfEXT("Hello, World!");
}
~~~~
