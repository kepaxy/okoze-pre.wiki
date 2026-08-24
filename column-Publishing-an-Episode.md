# Publishing an Episode as a Web App with GitHub Pages

The source code for each episode is stored in the Git repository and marked with a Git tag.

For example:

    episode-001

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