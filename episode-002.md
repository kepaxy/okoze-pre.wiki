# Development Environment

In the previous episode, I described what I want to build with okoze.

Now I need to decide how to build it.

okoze will be developed as a **web application**, using JavaScript initially and moving to TypeScript as the project grows.

The development environment itself is intentionally simple. I do not expect the application to depend on a particular machine, browser, or IDE, so readers should be able to follow the development using their own preferred environment.

For reference, however, I will describe the environment I use myself.

## Web Application or Standalone Application?

There are two broad approaches I could take:

* a web application
* a standalone application

A standalone application would give me direct access to the operating system and would avoid some of the complexity of the web platform.

A web application, on the other hand, has several attractive advantages for this project.

It can potentially run on many platforms without maintaining separate versions for each operating system. It can also be used on smartphones and tablets, and a web application can later be packaged as a standalone application if that becomes useful.

Most importantly for this series, a web application can be published directly through **GitHub Pages**.

This means that each working stage of okoze can potentially be made available as a **live demo**, without requiring users to install anything.

The main disadvantage is that a web application is not a single technology. It involves several layers, such as the browser, JavaScript or TypeScript, web APIs, and possibly additional tools and libraries.

For this project, however, I think the advantages outweigh the disadvantages.

So I will develop okoze as a **web application**.

## Development Machine

I will use the machine I already have:

**Mac mini M4**

There is nothing special about this choice. I am simply using the machine available to me.

The application itself should not depend on this hardware.

## Programming Language

I will start with **JavaScript**.

JavaScript is the most straightforward choice for a small web prototype, and I would rather avoid introducing additional complexity before I know what the application actually needs.

However, I expect the program to become large enough that TypeScript will eventually be useful.

My current plan is therefore:

> **Start with JavaScript, then migrate to TypeScript before the program becomes too large.**

If the migration turns out to be more difficult than expected, I may change this plan and move to TypeScript earlier.

That decision will be made based on the actual development experience.

## IDE

I will use **Visual Studio Code** as my IDE.

It is widely used for web development and has particularly good support for both JavaScript and TypeScript.

I will not spend much time explaining how to use Visual Studio Code itself. I will mainly describe the parts of the environment that are relevant to developing okoze.

For the local development server, I will use the **Live Server** extension for Visual Studio Code.

It provides a simple local web server and automatically reloads the browser when files are changed.

At this stage, I do not need a more sophisticated development server.

## Browser

I will use a **Chromium-based browser** for development and testing.

Chromium provides a mature set of Developer Tools, which are particularly useful for inspecting the application, checking logs and errors, and investigating the behavior of the program.

The application itself should not depend on Chromium-specific features.

Readers should therefore be able to use another modern browser when following the series.

## Graphics

The main graphical component of okoze will initially be based on the browser's **Canvas API**.

For the first prototype, I intend to use Canvas directly rather than introducing a graphics library.

This is partly because Canvas is a relatively low-level API, and I want to understand what facilities okoze actually needs before choosing a higher-level solution.

There are other possibilities, and I do not yet know which one will ultimately be the best fit.

Once I have built enough of the application to understand its requirements, I will compare the available approaches and decide whether to continue using Canvas directly or introduce another graphics library.

For now:

> **Start simple, and choose a higher-level graphics solution only when there is a reason to do so.**

## Version Control

The source code will be managed with **Git** and hosted on **GitHub**.

I also want the repository to serve as a record of the development process.

When a significant stage of the application is completed, I will create a Git tag.

The live demo published on GitHub Pages will correspond to one of these stages.

This makes it possible to look at both:

* the application as it existed at a particular stage, and
* the source code that produced that version.

The repository is therefore not just a place to store the latest source code. It is also part of the development record.

## Coding with AI

I will make active use of **AI when writing the code**.

This is an important part of the experiment described in the first episode.

AI can now generate a substantial amount of code, but that does not eliminate the need for requirements, design, testing, and decisions by the developer.

I want to explore how these parts of software development change when AI is used as a coding partner.

The actual way I use AI will therefore also become part of the development record.

## A Note About My Web Development Experience

There is one important thing I should mention.

My main area of expertise is **CAD and geometric processing**.

I have been developing software for a long time, but I have very little experience developing web applications.

In other words, I know quite a lot about programming and graphics, but relatively little about the web platform itself.

As a result, some of the things I write about web development may be surprisingly basic or even somewhat naive.

That is intentional.

Rather than pretending to be an expert in an area I am not familiar with, I would like to record what I learn as I go.

~~Perhaps this will also make the series useful to others who are approaching web development from a different background.~~

## Development Environment

So, at the beginning of the project, my development environment is:

| Purpose              | Tool                    |
| -------------------- | ----------------------- |
| Development machine  | Mac mini M4             |
| IDE                  | Visual Studio Code      |
| Browser              | Chromium-based browser  |
| Development server   | Live Server             |
| Programming language | JavaScript → TypeScript |
| Graphics             | Canvas API              |
| Version control      | Git / GitHub            |
| Live demo            | GitHub Pages            |
| Coding assistance    | AI                      |

This is deliberately a small environment.

~~As the project grows, I expect some of these choices to change.~~

~~When that happens, I will explain why.~~

プロジェクトが進むにつれて、今までお話しした選択肢のいくつかは変わってくるかもしれません。

もちろん選択肢のメリット・デメリットを分析して変更した理由も説明する予定です。

