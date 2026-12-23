---
title: "PromQL"
category: "データ・設定・ビルド"
ext: "promql"
official: "https://prometheus.io"
---

~~~~
label_replace(vector(1), "msg", "Hello, World!", "", "")
~~~~
