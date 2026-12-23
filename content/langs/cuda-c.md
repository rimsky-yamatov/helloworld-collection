---
title: "CUDA C++"
category: "システム"
ext: "cu"
official: "https://developer.nvidia.com/cuda-zone"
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
