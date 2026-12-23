---
title: "Mercury"
category: "関数型"
ext: "m"
---

~~~~
:- module hello.
:- interface.
:- import_module io.
:- pred main(io::di, io::uo) is det.
:- implementation.
main(!IO) :- io.write_string("Hello, World!\n", !IO).
~~~~
