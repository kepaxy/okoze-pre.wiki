# Setting Up the Development Environment

This is the first episode in which I actually start developing okoze.

In the previous episode, I decided on the development environment.

Now I will set it up and make sure that it works.

I will also start applying the development process described in the first episode.

## What I will implement

The first feature is very simple:

> 🟧 Development environment

Before starting the implementation, I write down the tests that will tell me whether the environment is ready.

```text
🔴 VS Codeでプロジェクトの編集ができる
🔴 Web Serverを起動し、ブラウザにCanvasと図形が表示される
🔴 GitHub repositoryにプロジェクト内容が表示される
```

These tests are intentionally simple.

I am not trying to build a complete development environment. I only need enough to start developing the application.

## My development environment

The development environment is the one I described in the previous episode.

I use:

| Purpose              | Tool               |
| -------------------- | ------------------ |
| Development machine  | Mac mini M4        |
| IDE                  | Visual Studio Code |
| Browser              | Chromium           |
| Development server   | Live Server        |
| Programming language | JavaScript         |
| Graphics             | Canvas API         |
| Version control      | Git / GitHub       |

The exact versions are not particularly important for this project.

For reference, my environment is:

* macOS: ...
* Visual Studio Code: ...
* Chromium: ...
* Git: ...

I may also use some Visual Studio Code extensions.

The extensions I use are not requirements for this project. Readers can use whatever tools they prefer.

The same applies to the operating system, IDE, and browser.

## Creating the repository

I first create a new repository on GitHub and then clone it to my development machine.

I will keep the initial project very small.

The first version only needs a few files:

```text
okoze/
├── index.html
├── main.js
└── style.css
```

There is no build system or framework at this point.

I want to start with the smallest possible working application.

## Creating the first page

The first `index.html` contains a canvas element and loads the JavaScript program.

The JavaScript program obtains the canvas context and draws a simple shape.

At this point, the shape itself is not important.

The purpose is simply to verify that the browser can execute my program and that I can draw something on the canvas.

For example, the first program might draw a rectangle.

## Starting the development server

I start Live Server from Visual Studio Code.

The application can then be opened in Chromium through the local development server.

If everything is working, the browser displays the canvas and the test shape.

This is enough for the second test to pass.

```text
🔴 VS Codeでプロジェクトの編集ができる
🟢 Web Serverを起動し、ブラウザにCanvasと図形が表示される
🔴 GitHub repositoryにプロジェクト内容が表示される
```

The first test is also satisfied simply by editing the project files in VS Code.

## Committing the project

Next, I commit the project to Git and push it to the GitHub repository.

The repository should now contain the same project that I have been running locally.

This gives me the third test:

```text
🔴 VS Codeでプロジェクトの編集ができる
🟢 Web Serverを起動し、ブラウザにCanvasと図形が表示される
🟢 GitHub repositoryにプロジェクト内容が表示される
```

And finally:

```text
🟢 VS Codeでプロジェクトの編集ができる
🟢 Web Serverを起動し、ブラウザにCanvasと図形が表示される
🟢 GitHub repositoryにプロジェクト内容が表示される
```

All tests are now green.

## The first feature is complete

The development environment is now ready.

It is a very small environment, but that is exactly what I wanted.

There is no framework, build system, or complicated development server.

I can edit the source code, run it in a browser, draw something on a canvas, and commit the result to GitHub.

That is enough to start developing okoze.

This is also my first example of the development process I described in the first episode:

```text
write a small specification
        ↓
write test cases
        ↓
implement
        ↓
Red → Green
```

The actual application has barely started yet.

But from the next episode onward, I can use this environment to start working on okoze itself.

## Source code and live demo

The source code for this episode is available in the GitHub repository with the tag:

```text
episode-003
```

A live demo is also available on GitHub Pages.

> **Live demo:** [okoze episode-003](...)

The live demo is intentionally very simple.

It only demonstrates that the development environment is working and that a canvas can be displayed and used from JavaScript.

