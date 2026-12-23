# Hello, World! 集

有名な言語からマイナーな言語、難解言語まで、382の言語・記法で書いた "Hello, World!" を集めたサイトです。

**公開サイト: https://rimsky-yamatov.github.io/helloworld-collection/**

## 分類

メジャー / スクリプト / シェル / システム / 関数型 / JVM・.NET / 歴史的・業務系 / BASIC / 日本語プログラミング言語 / 科学計算 / Web・テンプレート / データ・設定・ビルド / ハードウェア・低水準 / スマートコントラクト・ゲーム・ビジュアル / 難解言語

## 手元で動かす

[Hugo](https://gohugo.io/) が必要です。

```sh
git clone https://github.com/rimsky-yamatov/helloworld-collection.git
cd helloworld-collection
hugo server
```

## 言語の追加

`content/langs/言語名.md` を作成します。

```markdown
---
title: "Python"
category: "メジャー"
ext: "py"
official: "https://python.org"
---

~~~~
print("Hello, World!")
~~~~
```

## 誤りの報告

すべてのコードを実行して確認しているわけではありません。誤りを見つけたら Issue か Pull Request でお知らせください。

## 公開の仕組み

`main` ブランチにpushすると、GitHub Actions がビルドして GitHub Pages に公開します。
