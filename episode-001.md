# Motivation and Plan


## Why am I starting this series?

The idea behind **okoze** is simple:

> Take a photograph of a pencil puzzle printed on paper, convert it into digital data, and solve it on a computer.

I actually want to use such an application myself. There are many pencil puzzles that I enjoy solving on paper, and I would like to explore what happens when they become digital.

~~Solving a puzzle slowly with paper and pencil is enjoyable in its own way. But digitalizing a puzzle can add new possibilities as well: easier editing, saving, different ways of displaying the puzzle, and perhaps eventually things that would be difficult to do on paper.~~

紙に書かれたパズルを鉛筆と消しゴムを使ってゆっくりと解いて行くのはそれなりに楽しいです。しかしパズルをデジタル化すると新しい可能性も生まれます。簡単にredo/undoができる。何度消しゴムを使っても紙が破れない。間違っているのに解けたと思っていないか。一度解けた問題も再チャレンジしてタイムトライアル。また違った楽しみ方が増えます。

Who knows? Perhaps one day something like okoze might even be usable through smart glasses.

The purpose of this series, however, is not simply to develop a puzzle application.

I have been developing software for many years, and software development has changed considerably during that time. In particular, AI can now write a substantial part of the actual code.

~~I would like to explore what software development is like in this environment.~~

小規模のプログラム開発をどの様に進めたら良いのかいろいろと迷いがあります。
そこで実際にプログラム開発を試行錯誤で進めて探って行きます。

So the real subject of this series is **software development itself**.

okoze is the subject I have chosen to explore it with.

I want to record not only the code, but also the requirements, design decisions, development process, and changes in direction along the way.

---

## Why okoze?

There are two reasons.

The first is practical: I want to use it myself.

The second is that I do not want okoze to remain a single-purpose puzzle application.

My long-term idea is to build a small puzzle framework and add different logical puzzles as plugins.

The application itself would provide common functions such as:

* importing, displaying, and editing puzzle images
* rendering the puzzle
* saving and loading puzzles
* undo and redo
* common user-interface functions
* common solver-related functions

Individual puzzle types would then be implemented as plugins.

I do not intend to build all of this at once.

The first goal is simply to make **Sudoku** playable.

After that, I would like to add **Slitherlink** and use it as an opportunity to turn the puzzle-specific part into a plugin.

This gives me a concrete application to build, while also giving me an interesting software-design problem to explore.

There is no particular reason to finish it quickly.

In fact, I deliberately want to develop it slowly.

---

## The development process is part of the subject

This series will not simply present the finished code.

I want to record **how I arrived at the code**.

In particular, I want to show:

* what I was trying to achieve
* how I designed it
* what alternatives I considered
* why I chose one design over another
* what I learned after implementing it

Sometimes a design will turn out to be wrong.

That is fine.

Changing a design after discovering a problem is a normal part of software development. I want to record those changes rather than hide them behind the final version of the code.

The actual development process is therefore part of the subject of this series.

---

## A small development habit

I have developed my own way of working over many years.

One simple habit is to write down the specification of a feature before implementing it.

It can be very small.

Sometimes a single sentence is enough.

I also write down the test cases that will tell me whether the feature is complete.

I use a **test-first development** approach: define what should work, write the tests, and then implement the feature until the tests pass.

The first version of these notes does not need to be a formal document.

In fact, I often find a small piece of scrap paper more convenient than a notebook.

I can write something down quickly, move the paper around, group related notes, and throw it away when it is no longer needed.

Once a decision becomes important, I transfer it into digital form, either by typing it or, when appropriate, simply taking a photograph of the note.

This way of working is partly inspired by ideas from **Getting Things Done (GTD)**. The important point for me is not to keep everything in my head.

I find this to be a low-stress way of developing software.

This is not intended to be a universal software-development methodology. Developers working in organizations will normally have to follow the processes and standards of their organizations.

This series is mainly about software development by an individual developer, or by a small team with relatively loose processes.

~~I will introduce these ideas when they become relevant.~~

codeを書く時にすることを簡単にまとめてみます。

* これから実装することを文章にする
* そして文章に書いてあることを実装する
* 文章に書いてないことは実装しない

もちろんこれはcodeを書く時の手順です。
実装することを文章にする、ことを文章にする、ことを文章にする...となってはいつまでたってもコードは書けません。

More importantly, I will actually **use them while developing okoze**.

---

## This is an experiment

okozeの開発方法は今までやってきたこともありますし、新しい試みもあります。開発方法自体も試行錯誤です。プロジェクトが進むに従って開発方法の追加変更削除は適宜実施するつもりです。

I do not know exactly where this project will go.

I have a rough goal for okoze v1, but I do not want to design the entire application before writing the first line of code.

Instead, I will make a small design, implement it, learn something, and then decide what to do next.

The same applies to this series.

The way I develop the software may change.

The way I write the articles may change too.

That is part of the experiment.

For now, the plan is simple:

> **Develop a little. Think a lot. Write about it. Repeat.**

Let's see where this takes us.

---

## Why the name "okoze"?

**okoze** is a temporary development name.

When the application is eventually completed, I may give it a different product name.

The name comes from a fish called **oni-okoze** (オニオコゼ), whose scientific name is *Inimicus japonicus*. Its English common name is **devil stinger**.

It is not a particularly beautiful fish, but it is known in Japan as a delicious and highly prized fish.

I happened to have several books about fish on my bookshelf, since I like fish.

One day I was flipping through one of them looking for a suitable name for the project, and I came across the oni-okoze.

It seemed like an appropriate name for a software project.

So **okoze** it became.

(repositoryはまだ空っぽなので、次は不要)
~~---~~

~~## Repository~~

~~The source code is available in the~~
~~[okoze-pre repository](https://github.com/kepaxy/okoze-pre).~~

