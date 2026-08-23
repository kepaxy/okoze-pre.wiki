# Publishing an Episode as a Web App with GitHub Pages

The source code for each episode is stored in the Git repository and marked with a Git tag.

For example:

    episode-001

It would be nice if readers could not only read the source code, but also actually run the application at that stage.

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

The Wiki article can then contain a link such as:

    Live Demo: https://kibi2.github.io/okoze-pre/episode-001/

The reader can read the article, inspect the source code, and try the application.

## Why Not Just Publish the Current Version?

GitHub Pages normally publishes files from a selected branch.

However, the purpose of this series is to preserve the state of the application at each episode.

If the application continues to evolve, the current version will no longer represent what was implemented in Episode 001.

Therefore, we want to publish the application from the corresponding Git tag.

For example:

    episode-001 → Episode 001 application
    episode-002 → Episode 002 application
    episode-003 → Episode 003 application

This also makes it possible to reproduce the application that was described in an old article.

## GitHub Pages

GitHub Pages is a service provided by GitHub for publishing static websites directly from a repository.

The application in the early stages of okoze consists only of HTML, JavaScript, CSS, and Canvas.

Therefore, a static hosting service is sufficient.

There is no need for a web server or database at this stage.

## Creating the GitHub Pages Site

First, open the repository's **Settings** page.

Select:

    Pages

Under **Build and deployment**, select:

    Source: GitHub Actions

GitHub Pages can then be deployed using a GitHub Actions workflow.

## Deploying a Tagged Version

We create a GitHub Actions workflow that is triggered when a tag matching the episode naming convention is pushed.

For example:

    episode-001
    episode-002
    episode-003

The workflow checks out the tagged version of the repository and publishes its static files to GitHub Pages.

A simplified workflow looks like this:

```yaml
name: Deploy Episode

on:
  push:
    tags:
      - 'episode-*'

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

      - name: Setup Pages
        uses: actions/configure-pages@v5

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: .

      - name: Deploy
        uses: actions/deploy-pages@v4