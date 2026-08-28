# Setting Up the Development Environment

This is the first episode in which I actually start developing okoze.

In the previous episode, I decided on the development environment.

Now I will set it up and make sure that it works.

I will also start applying the development process described in the first episode.

## What I will implement

The first feature is very simple:

    🟧 1A Development environment

(1A というのはこの機能のIDです)

Before starting the implementation, I write down the tests that will tell me whether the environment is ready.

    🔴 The project can be edited in VSCode
    🔴 The Web Server can be started and the Canvas and a shape can be displayed in the browser
    🔴 The project contents can be viewed in the GitHub repository

These tests are intentionally simple.

I am not trying to build a complete development environment. I only need enough to start developing the application.

## My development environment

The development environment is the one I described in the previous episode.

I use:

| Purpose | Tool |
| -------------------- | ------------------ |
| Development machine | Mac mini M4 |
| IDE | Visual Studio Code |
| Browser | Chromium |
| Development server | Live Server |
| Programming language | JavaScript |
| Graphics | Canvas API |
| Version control | Git / GitHub |

The exact versions are not particularly important for this project.

For reference, my environment is:

* macOS: Tahoe 26.5.2
* Visual Studio Code: 1.133.0
* Chromium: 151.0.7922.137
* Git: 2.50.1

I also use some Visual Studio Code extensions, but these are not requirements for the project. Readers can use whatever extensions they prefer.

The same applies to the operating system, IDE, and browser.

## Creating the repository

First, I create an empty repository on GitHub.

I then clone the repository to my development machine.

At this point, the repository contains no application code yet.

That's all I need to do here.

## Creating the first page

I open the cloned project in Visual Studio Code.

I create three files:

```text
index.html
main.js
style.css
```

There is no framework or build system.

The first `index.html` contains a canvas element and loads `main.js`.

`main.js` obtains the canvas context and draws a simple shape.

`style.css` contains the minimum CSS needed for the page.

The complete initial code is:

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>okoze</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <canvas id="canvas" width="400" height="300"></canvas>
  <script src="main.js"></script>
</body>
</html>
```

### `main.js`

```javascript
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

ctx.fillRect(50, 50, 300, 200);
```
(AIが最初に提示したコードは矩形の枠線を描くだけでしたが、canvasの枠なのかcanvasに描いた図形なのか一目では区別がつかないため矩形を塗りつぶす様に変更してあります)

### `style.css`

```css
canvas {
  border: 1px solid black;
}
```
(AIが最初に提示したコードはcanvasの枠がありませんでした。そのためcanvasがどこにどんな大きさで配置されているのかわかりませんでした。そこでcanvasの枠を表示する様に変更してあります)

The code is deliberately simple.

At this point, I only want to confirm that I can create and edit the project using Visual Studio Code.

~~The first test is now green:~~

最初のテストがgreenになったのでcommitしておきます。

これは最初のcommitなので実装している機能の名前もcommitしてlogに残しておきます。

```bash
git commit --allow-empty -m "🟧 1A1 Development environment"
git add -A
git commit -m "🟢 The project can be edited in VSCode"
```

## Starting the development server

Next, I start Live Server from Visual Studio Code.

The application opens in Chromium.

The browser displays the Canvas and the rectangle drawn by `main.js`.

~~The second test is now green:~~

2番目のテストもgreenになりました。これもcommitしておきます。commit messageはテスト内容です。

```text
🟢 The Web Server can be started and the Canvas and a shape can be displayed in the browser
```

While looking at the result, I notice something else.

The Canvas is currently a fixed size. Eventually, I will want it to fill the available window and respond when the window is resized.

So I add two more tests:

```text
🔴 The Canvas can fill the available window
🔴 The Canvas can be resized when the window size changes
```

I could implement these now.

But I won't.

~~This episode is about setting up the development environment. I will record these as tests and leave them for a later episode.~~

今実装している機能はテスト環境です。今気づいた内容はcanvasの配置に関することで今実装している機能とは関係ありません。今は記録をするだけに留めておきます。

If I start implementing every little thing I happen to notice, the list of things to do will keep growing, and the series may end right here.

For now, these tests remain red.

This is one of the useful aspects of the development process: **a newly discovered requirement does not necessarily mean that I have to implement it immediately.**

## Committing the project

~~Finally, I commit the project to Git and push it to the GitHub repository.~~

Finally, I push the project to the GitHub repository.

The project files are now visible in the repository.

The third test is now green:

```text
🟢 The project contents can be viewed in the GitHub repository
```

The three original tests have passed.

The two new tests remain open:

```text
🔴 The Canvas can fill the available window
🔴 The Canvas can be resized when the window size changes
```

They are now recorded as work for a later episode.

## The first feature is complete

これで最初の機能"🟧 1A Development environment"は完成しました。変更をcommitしてpushします。GitHubでPRをmainにmergeして完了です。

The development environment is now ready.

It is a very small environment, but that is exactly what I wanted.

There is no framework, build system, or complicated development server.

I can edit the source code, run it in a browser, draw something on a Canvas, and commit the result to GitHub.

That is enough to start developing okoze.

This is also the first practical example of the development process I described in the first episode:

```text
write a small specification
        ↓
write test cases
        ↓
implement
        ↓
Red → Green
```

There is another important point here.

During development, I discovered two additional requirements. Instead of immediately implementing them, I recorded them as tests and kept working on the original feature.

This gives me a simple way to keep the scope of an episode under control.

The actual application has barely started yet.

But from the next episode onward, I can use this environment to start working on okoze itself.

~~## Source code and live demo~~

## Source code and live demo and developement workflow

The source code for this episode is tagged `episode-003`.

> **Code:** [episode-003](https://github.com/kepaxy/okoze-pre/tree/episode-003)

When a Git tag is pushed, a GitHub Actions workflow publishes the source code associated with that tag to GitHub Pages.

The live demo for this episode is therefore available at:

> **Live demo:** [okoze episode-003](https://kepaxy.github.io/okoze-pre/episode-003/)

If you are interested in how this works, see [Publishing an Episode as a Web App with GitHub Pages](wiki-tools-001)
in the repository.

If you are interested in development workflow, see
[`docs/development.md`](https://github.com/kepaxy/okoze-pre/blob/main/docs/development.md) in the repository.

* README, LICENSE

最後にREADME.mdとLICENSE.mdを追加します。MIT LICENSEです。
最終的にgit logは次の様になりました。 (実際の出力と差し替え)

```bash
$ git log --online -10 --reverse
aa39123 🟧1A1 feat
ef9c290 🟢test1
2937c96 🟢test2
0b4bbac (HEAD -> main, origin/main, origin/HEAD) doc: add README.md, xxxx
```

