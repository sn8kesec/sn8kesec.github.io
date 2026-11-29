# sn8kesec.github.io

Source for [sn8kesec.github.io](https://sn8kesec.github.io), a blog about offensive security. It is a [Jekyll](https://jekyllrb.com) site that uses the [Just the Docs](https://just-the-docs.github.io/just-the-docs/) theme.

## Add a post

Add a Markdown file to `blog/Blogs/` with this front matter, and put its images in `assets/images/`:

```yaml
---
layout: default
title: Post title
parent: Blogs
nav_order: 2
---
```

Pushing to `main` builds and publishes the site with `.github/workflows/pages.yml`. A change can take up to 10 minutes to appear.

## Preview locally

With Ruby and Bundler installed:

```sh
bundle install
bundle exec jekyll serve
```

The site is served at `http://localhost:4000`.

## License

The site scaffolding comes from [just-the-docs-template](https://github.com/just-the-docs/just-the-docs-template) and is under the MIT License (see `LICENSE`).
