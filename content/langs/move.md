---
title: "Move"
category: "スマートコントラクト・ゲーム・ビジュアル"
ext: "move"
official: "https://move-language.github.io/move/"
---

~~~~
module hello::hello {
    use std::debug;
    use std::string::utf8;

    #[test]
    fun hello() {
        debug::print(&utf8(b"Hello, World!"));
    }
}
~~~~
