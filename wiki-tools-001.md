# Publishing an Episode as a Web App with GitHub Pages

The source code for each episode is stored in the Git repository and marked with a Git tag.

For example:

    episode-003

I would like readers to be able not only to read the source code, but also to actually run the application corresponding to each episode.

GitHub Pages provides a simple way to do this.

The goal of this experiment is to publish the web application corresponding to the `episode-001` tag.

## What We Want

Ideally, each episode will have two things:

- the source code for that episode
- a live web application corresponding to that source code

For example:

    Episode 001
        ├── Source Code
        │     └── tag: episode-001
        │
        └── Live Demo
              └── GitHub Pages

The Wiki article can then contain links to both the source code and the live application.

A reader can read the article, inspect the source code, and try the application.

## feature and test case

    🟧tag "episode-*" がついたcodeをGitHub Pagesにlive demoとして公開する
    🔴repositoryにtag "episode-*" をつけるとGitHub Pages "live-demo/episode-*" にokozeを配布する
    🔴配布する内容はtag が参照しているcode
    🔴repositoryからtag "episode-*" を削除するとGitHub Pages "live-demo/episode-*" も削除する
    🔴配布と同時に"live-demo"にindexを作成する

これをAIに作ってもらいます。
GitHub Actions に関して私は全くの素人です。

こちらの作りたいものを示してAIに作ってもらう
AIが作ったものをテストし不具合があれば直してもらう
これの繰り返しでGitHub Actionsが完成しました

codeの内容は[`github/workflows/deploy-pages.yml`]()を参照してください。
codeの内容を解説するには私はまだ技術不足です。

改善したい内容を書き出しておきます
    🔴このepisodeで実装の対象となった機能と、greenになったテスト項目一覧を表示したい



## Why Not Just Publish the Current Version?

GitHub Pages normally publishes files from a branch or a build process.

However, the purpose of this series is to preserve the state of the application at each episode.

If the application continues to evolve, the current version will no longer represent what was implemented in Episode 001.

Therefore, I want to publish the application from the corresponding Git tag.

For example:

    episode-001 → Episode 001 application
    episode-002 → Episode 002 application
    episode-003 → Episode 003 application

This makes it possible to reproduce the application that was described in an old article.

## GitHub Pages

GitHub Pages is a service for publishing static websites directly from a GitHub repository.

The application in the early stages of okoze consists only of HTML, JavaScript, CSS, and Canvas.

Therefore, a static hosting service is sufficient.

There is no need for a web server or database at this stage.

## Creating the GitHub Pages Site

First, open the repository's **Settings** page.

Select:

    Pages

Under **Build and deployment**, select:

    Source: GitHub Actions

No custom domain is necessary for this project.

The application can be accessed using the standard GitHub Pages URL.

## Deploying Episode 001

The first version of the deployment workflow is intentionally simple.

Instead of automatically deploying every tag, I decided to make the episode tag an input to a manually triggered GitHub Actions workflow.

The workflow checks out the specified tag and copies the application files into an episode-specific directory.

For example, when `episode-001` is specified:

    episode-001
         ↓
    checkout
         ↓
    _site/episode-001/
         ↓
    GitHub Pages

The workflow is:

```yaml
name: Deploy Episode

on:
  workflow_dispatch:
    inputs:
      tag:
        description: "Episode tag to deploy"
        required: true
        default: "episode-001"

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          ref: ${{ inputs.tag }}

      - name: Setup Pages
        uses: actions/configure-pages@v5

      - name: Prepare site
        run: |
          episode="${TAG#episode-}"
          mkdir -p "_site/episode-${episode}"
          cp index.html main.js style.css "_site/episode-${episode}/"
        env:
          TAG: ${{ inputs.tag }}

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: _site

      - name: Deploy
        uses: actions/deploy-pages@v4
````

I can now open GitHub Actions, select `Deploy Episode`, specify `episode-001`, and run the workflow.

The application is then available at:

```
https://kibi2.github.io/okoze-pre/episode-001/
```

## Why Use a Manually Triggered Workflow?

At first, I considered automatically deploying whenever an `episode-*` tag was pushed.

That would be convenient, but there is a problem.

The deployment process needs to preserve the applications from previous episodes.

If `episode-002` is deployed, I do not want the application from `episode-001` to disappear.

For this reason, I decided to keep the first version of the deployment process simple and explicit.

I can choose which episode to publish from the GitHub Actions interface.

This also gives me an opportunity to experiment with the deployment process before automating it.

## A Problem to Solve

The current workflow is not yet the final solution.

The workflow creates a new Pages artifact every time it runs.

Therefore, if I deploy `episode-002`, the previous `episode-001` deployment will not automatically remain available.

Ideally, I want the final site to look like this:

```
/episode-001/
/episode-002/
/episode-003/
...
```

Each directory should contain the application corresponding to that episode's Git tag.

This means that the deployment process will eventually need to collect the applications from all published episodes, or otherwise preserve the previously published episodes.

I will solve this problem when it becomes necessary.

## The Goal

The final result should look something like this:

```
GitHub Wiki
     │
     ├── Episode 001
     │      │
     │      ├── Source Code → tag: episode-001
     │      │
     │      └── Live Demo
     │             ↓
     │        GitHub Pages
     │             ↓
     │        /episode-001/
     │
     ├── Episode 002
     │      │
     │      ├── Source Code → tag: episode-002
     │      │
     │      └── Live Demo
     │             ↓
     │        GitHub Pages
     │             ↓
     │        /episode-002/
     │
     └── ...
```

This will allow an article to point to the exact source code and executable application that belong to that episode.

## Why This Is Useful

The purpose is not simply to put a demo online.

I want each episode to be reproducible.

A reader should be able to:

1. Read the development story.
2. Try the application.
3. Look at the source code.
4. Compare it with the previous episode.
5. Continue reading to see how the application evolved.

The source code and the live application should therefore represent the same stage of development.

This makes the development history itself part of the project.

## Next Step

The basic mechanism now works for `episode-001`.

The next question is how to preserve all previous episodes when new episodes are published.

For now, this is deliberately left as a future problem.

This is also part of the development process of okoze:

```
try something
    ↓
find a problem
    ↓
think about the next design
    ↓
implement it
```

I do not want to solve every future problem in advance.


