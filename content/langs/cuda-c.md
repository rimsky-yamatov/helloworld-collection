---
title: "CUDA C++"
category: "システム"
ext: "cu"
---

~~~~
#include <cstdio>

__global__ void hello() {
    printf("Hello, World!\n");
}

int main() {
    hello<<<1, 1>>>();
    cudaDeviceSynchronize();
}
~~~~
