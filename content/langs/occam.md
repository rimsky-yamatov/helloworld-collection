---
title: "Occam"
category: "歴史的・業務系"
ext: "occ"
---

~~~~
#INCLUDE "hostio.inc"
#USE "hostio.lib"
PROC hello(CHAN OF SP fs, ts)
  so.write.string.nl(fs, ts, "Hello, World!")
:
~~~~
