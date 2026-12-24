---
date: 2026-12-24
updated: 2026-12-24
aliases: []
tags:
  - note/publish
description: ObsidianのCSSスニペットや自作プラグインを使い、テーマ・レイアウト・コールアウト・プロパティ表示をカスタマイズして、使いやすい画面に整える方法を紹介します。
---

# はじめに

> [!note] 
> 
> 本記事は[Obsidian Advent Calendar 2026](https://adventar.org/calendars/13120)とは関係なく、ただObsidianのことを書いている記事です。前回の個人参加の記事は[Obsidianの仕事での使い方と便利なプラグイン（2026） - 0番線デルタ](https://kinkamome.hatenablog.com/entry/2026/12/22/214323)になります。

本記事では私がObsidianの見た目をどう整えているかを解説する。見た目は意外と重要で、気分や作業効率にも影響する。

# CSSスニペット

ObsidianはCSSで見た目を調整する機能がある。大体のObsidian使いは、まずはプラグイン沼にハマり、ワークフローが安定したらCSS沼にハマる(偏見)。

[バックアップのリポジトリ](https://github.com/masaki39/snippets)を作っているのでいくつか紹介する。

## 使わない部分は隠す

使わない部分は見えないようにする。Hiderというプラグインでも似たことができる。

![](https://i.gyazo.com/73c66a7a8ca25ec36848493961d4a7cb.webp)
↑タブバーのボタンを隠す

![](https://i.gyazo.com/940d42470972b104d266468140cdbf5c.webp)
↑Profileを隠す

## アクティブなものは示す

![](https://i.gyazo.com/b6e1d5cc36174645f738f292f33ce0f2.webp)
↑アクティブなPaneに枠をつける

![](https://i.gyazo.com/1993c6bedb79fb8d466eba31d395e85f.webp)
↑Vimのモードを表示する(ただしCSSではVISUALの区別はつかない)

![](https://i.gyazo.com/688323dd9bbe589536d1b5572b290c8d.webp)
↑スタックタブ時にアクティブタブを赤にする(ついでにタブバーを隠す)

## エディターの見た目を整える

![](https://i.gyazo.com/a5e110dcbca4924a7dd38ef23c5145f9.webp)
↑リストを四角くする

![](https://i.gyazo.com/194ed04c5f0e2b5b79a00d7e38d390e0.webp)
↑チェックボックスを四角くする

![](https://i.gyazo.com/fb01fa96c6e50c9a8ae2075f0e924c96.webp)
↑ヘッダーのレベルを表示する

## レイアウトを固定する

![](https://i.gyazo.com/aa1af9b7a12c3366acac02b6963bba52.webp)
↑下に分割したときのPaneの高さを制限する。大体Basesを置いている。

![](https://i.gyazo.com/1419a82503e688d44ce1330f1ebb186c.webp)
↑サイドバーの幅を固定し下に分割したPaneの高さも固定する

## 色を全面的に変更する

[[📘ObsidianをTokyo Nightにする]]の手法でCSS変数を上書きする。

![](https://i.gyazo.com/370e85de331ed9f7d5a49bd4ae2f8be0.webp)
↑Tokyo Nightカラーにする

## 特定のコールアウトの見た目を変える

![](https://i.gyazo.com/e1950599bd4c3af089efd1e37beb5a7c.webp)
↑コールアウトはCSSで指定がしやすい。私はtimelineと書いたコールアウトをデイリーノートに追記するようにしているので、それのみを対象にする(Bluesky投稿は区別)。

# 自作プラグインを使う

静的な見た目はCSSで調整できるが、動的なものや頻回に変更を挟むものは[自作プラグイン](https://github.com/masaki39/obsidian-crystal)で対応する。個人向けに最適化されているので人に進められるものではないが、AIに頼めば再現は容易だ。

![](https://i.gyazo.com/33dd9a6e1b1344bafdcf1f09d20655f5.webp)
↑全体像

基本的には自作プラグインでしかできないことを実装している。

- ウィンドウの透明化(opacity調節可)
- 背景のマトリックスっぽい効果
- 特定のステータスバーの無効化
- 特定のプロパティの色分け
- などなど

その他、Claude Code全任せの視覚効果が多くついている(Hacker modeとして搭載)

## レイアウトの考え方

長い間1つのタブのみを使ってサイドバーは使っていなかったが、Pane幅が700px以上ある場合は左右がデッドスペースになるのでこれを有効活用することにしている。Hide Sidebar on Window Resizeプラグインに近い挙動で、ウィンドウ幅が1000pxを超えると左に300pxのサイドバーが表示(CSSで幅固定)される。1300pxを超えると右サイドバーが表示される。メイン作業を邪魔することなく適宜情報が表示される設計で、基本的にサイドバーにフォーカスすることはない。

### 左サイドバー

デイリーノートとローカルグラフビューを置いている。デイリーノートは[Silhouette](https://github.com/tadashi-aikawa/silhouette)によるタスク管理、自動で作成したファイルのリンク付、コマンドによるBluesky投稿などが記録される。

### 右サイドバー

デイリーノートをフィルタリングしながら無限スクロール可能な[Daily Notes Timeline View](https://github.com/masaki39/daily-notes-timeline)をおいている。

### 下の分割ペーン

CSSで高さ制限をかけつつBasesを置いている。

## リーダーキー

コマンドを覚えられないので、リーダーキーの仕組みを採用している。

![](https://i.gyazo.com/1926ad738725127cc8aeabe690b9500c.webp)
↑リーダーキー(Space)でプラグインのコマンドは起動できるようになっている。

## プロパティを色分け

![](https://i.gyazo.com/452a7dfc0d32212761abe98e78542ccb.webp)
↑全てのノートに使用するプロパティはdate, updated, aliases, tagsの4つで黄色表示。特別な関係を示すプロパティはparents, children, friends, opposed, next, previousの6つで青表示。あとは緑表示。

# おわりに

何だかんだ、手触りがよくここまで柔軟に対応できるマークダウンエティターはObsidianしかないと思っている。
