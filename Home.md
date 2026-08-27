# okoze Development Series

This wiki is the development log for the okoze project.

## Episodes

* [Motivation and Plan](episode-001)
* [Development Environment](episode-002)
* [Setting Up the Development Environment](episode-003)
* [Implementation 1: Paste an Image into Canvas](episode-004)

## Wiki Tools

* [Publishing an Episode as a Web App with GitHub Pages](wiki-tools-001)

----

あります。ただ、**かなり少なくなってきました**。

ここまでの `okoze-pre` は、単なる試作リポジトリではなく、

> 「本番のokoze連載を始める前に、開発・公開・記事運用の仕組みを一度通してみる場所」

として十分機能しています。

記事本文を吟味するのは後回しにして、**仕組みとして確認しておく項目**を整理すると、次のくらいだと思います。

## もう確認できたもの

* GitHub Wikiを使う
* Wikiのページ命名規則

  * `episode-*`
  * `column-*`
* Wikiの目次を自動生成する
* Git tagで各episodeのコードを保存する
* `episode-*` tagからLive Demoを生成する
* GitHub PagesでLive Demoを公開する
* 過去episodeのLive Demoを残す
* tag削除時の扱い
* GitHub Discussionsを使えるようにする
* GitHub Pagesのトップページ
* Live DemoのURL体系

このあたりは、かなり実戦的に試せています。

---

## あと試しておくと良さそうなもの

### 1. Episodeの一連の作業を実際に通してみる

これはかなり重要です。

例えば、

```text
実装
 ↓
commit
 ↓
tag episode-006
 ↓
push
 ↓
GitHub Actions
 ↓
Live Demo
 ↓
Wiki記事を書く
 ↓
Wiki Contents更新
```

を**一度最初から最後までやってみる**。

これで「実際の連載時に面倒なところ」が見つかります。

---

### 2. Episodeのtag命名規則

今の

```text
episode-001
episode-002
...
```

でよいと思います。

ここはもう変更しなくていいでしょう。

コードの通常のバージョン番号とは別物なので、

```text
episode-017
```

が「17回目の記事で完成したコード」という意味になる。

これは今回の連載には非常に分かりやすいです。

---

### 3. Episode記事とコードの対応

これは明確に決めておいた方がいいです。

例えば、

```text
Wiki
episode-005

Git
episode-005

Live Demo
/episode-005/
```

の3つが**同じ番号を持つ**。

これを連載全体のルールにする。

私はかなり重要だと思います。

---

### 4. 「途中コード」の扱い

例えばEpisode 12の記事を書いている途中で、

```text
episode-012
```

を作った。

その後、記事を修正してコードも変えた。

という場合にどうするか。

私は、

> **tagは記事公開時点の成果物に付ける**

くらいのルールで十分だと思います。

開発途中のcommitは普通のGit履歴として残るので、episode tagまで細かく管理する必要はありません。

---

### 5. Live Demoに何を含めるか

今は、

```text
index.html
main.js
style.css
```

だけをdeployしていますね。

将来、

```text
assets/
images/
...
```

が増えたときに、

> 「必要なファイルを個別指定する」

のではなく、

> **tagのリポジトリ全体をLive Demoとしてdeployする**

方式に変える可能性があります。

これはokoze本体が少し成長してからでいいでしょう。

---

### 6. Discussionsの使い方

これは設定そのものより、

> **どこまでをWiki記事のコメントで扱い、どこからDiscussionへ移すか**

くらいの簡単なルールを決めておくとよいでしょう。

例えば、

```text
記事の誤字・簡単な質問
    → その場

技術的な議論
    → GitHub Discussions

バグ・改善要求
    → GitHub Issues
```

くらい。

厳密なルールは不要だと思います。

---

## 逆に、今はやらなくていいもの

ここは結構重要です。

私は今の段階では、

* Jekyll
* Wiki自動更新の完全自動化
* Prev/Nextの自動生成
* Wikiの独自テーマ
* 高度なCI
* 自動翻訳
* Zennへの自動転載
* Redditへの自動投稿
* Wiki APIとの連携

などは**全部保留**でいいと思います。

必要になったら作ればいい。

---

## そして一番大事な「開発環境」

最後に一つだけ、これは `okoze-pre` で確認しておいた方がいいと思います。

**本番のokozeを作り始めるとき、まっさらなMacから環境を再現できるか。**

今回の連載では、

> 開発環境を決める
> ↓
> 環境を構築する
> ↓
> 最初のコードを書く

という記事を書く予定です。

なので、

```text
Node.js
VS Code
Live Server
Chrome/Brave
Git
GitHub
```

などを、実際に一度再構築してみる。

ただし、これは「okoze-preで全部やり直す」という意味ではありません。

**本番開始前に、何が必要なのかを一度リストにしておく**くらいで十分です。

---

### 結論

私なら `okoze-pre` では、あと

**「Episodeを最初から最後まで一回通す」**

ことだけやって、一旦終了にします。

つまり、

```text
okoze-pre
│
├─ Wiki
├─ Contents生成
├─ Git tag
├─ GitHub Actions
├─ GitHub Pages
├─ Live Demo
├─ Discussions
└─ Episode一連の流れ
```

が一度通れば、**もう本番の `okoze` を始めていい**と思います。

むしろここから仕組みを磨き始めると、また「okozeを作るための準備をするプロジェクト」になってしまいます（笑）。

今回の `okoze-pre` の役割は、**本番で迷いそうなところを先に一度踏んでおくこと**。その役割はもうほぼ果たせていると思います。

