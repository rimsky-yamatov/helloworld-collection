---
title: "GitHub Actions"
category: "データ・設定・ビルド"
ext: "yml"
---

~~~~
on: push
jobs:
  hello:
    runs-on: ubuntu-latest
    steps:
      - run: echo 'Hello, World!'
~~~~
