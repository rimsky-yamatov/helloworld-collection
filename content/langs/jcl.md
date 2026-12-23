---
title: "JCL"
category: "歴史的・業務系"
ext: "jcl"
---

~~~~
//HELLO    JOB
//STEP1    EXEC PGM=IEBGENER
//SYSPRINT DD SYSOUT=*
//SYSIN    DD DUMMY
//SYSUT2   DD SYSOUT=*
//SYSUT1   DD *
Hello, World!
/*
~~~~
