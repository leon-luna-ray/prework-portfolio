# Prework Portfolio
This is my very first coding project assigned as prework for my coding bootcamp at University of Oregon. It is a basic HTML website with information about me. It has a short bio and a list of my featured coding projects. It is a single HTML page with CSS and Vanilla JavaScript, deployed on Netlify. It was originally a static HTML site that I have since refactored to pull all of my project content from Sanity.io.

[![Deploy to Netlify](https://github.com/leon-luna-ray/prework-about-me/actions/workflows/deploy.yml/badge.svg?branch=master)](https://github.com/leon-luna-ray/prework-about-me/actions/workflows/deploy.yml)
[![Website](https://img.shields.io/website?url=https%3A%2F%2Fprework-portfolio-rldev.netlify.app&label=website)](https://prework-portfolio-rldev.netlify.app/)
[![Last commit](https://img.shields.io/github/last-commit/leon-luna-ray/prework-about-me/master)](https://github.com/leon-luna-ray/prework-about-me/commits/master)
[![Node version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fleon-luna-ray%2Fprework-about-me%2Fmaster%2Fpackage.json&query=%24.engines.node&label=node&color=339933)](./package.json)

My very first coding project, assigned as prework for the University of Oregon coding bootcamp. It began as a static HTML page and now loads its content from Sanity. Kept as a record of earlier work: search engines are asked not to index it, and my current site is [www.rayluna.dev](https://www.rayluna.dev/).

[🚀 https://prework-portfolio-rldev.netlify.app/](https://prework-portfolio-rldev.netlify.app/)

![Prework portfolio home page](./docs/images/prework-portfolio.png)

## Features

- **Shared content:** bio, links and projects come from Sanity, so every portfolio stays up to date from one place.
- **Light and dark:** follows your device's setting.

## Setup

You need [pnpm](https://pnpm.io/installation) and the Node version in `.nvmrc`.

Create a `.env` file in the project root:

```sh
VITE_SANITY_PROJECT_ID=your_project_id
VITE_SANITY_DATASET=production
```

Then:

```sh
nvm install
pnpm install
pnpm dev
```

`pnpm build` writes the site to `dist`.

## Technologies

- HTML
- CSS
- JavaScript
- Vite
- Sanity
- Netlify
- GitHub Actions

## Links

- Live site: [https://prework-portfolio-rldev.netlify.app/](https://prework-portfolio-rldev.netlify.app/)
- Repo: [https://github.com/leon-luna-ray/prework-about-me/](https://github.com/leon-luna-ray/prework-about-me/)
- Content: [https://github.com/leon-luna-ray/dev-cms/](https://github.com/leon-luna-ray/dev-cms/)

## Contact

Author: Ray Luna

- GitHub: [leon-luna-ray](https://github.com/leon-luna-ray/)
- Website: [https://www.rayluna.dev/](https://www.rayluna.dev/)
