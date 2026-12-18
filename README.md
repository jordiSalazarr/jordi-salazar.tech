# jordi-salazar.tech

Personal blog of Jordi Salazar. Built with [Hugo](https://gohugo.io), no theme dependency, deployed to GitHub Pages.

## Write a post

```sh
hugo new content articles/my-post-slug.md   # or copy an existing post
hugo server -D                           # preview at http://localhost:1313, drafts included
```

Front matter for a post:

```yaml
---
title: "Post title"
slug: "post-slug"
date: 2027-01-11
draft: false
description: "One sentence, shown in the post list and in link previews."
tags: ["event sourcing"]
images: ["/articles/post-slug.png"]   # optional cover; also used for link previews
revisions:            # add an entry every time you change a published post
  - version: "1.1"
    date: "2027-01-20"
    change: "What changed"
    reason: "Why it changed"
---
```

Push to `main` and the site deploys automatically.

## One-time setup

1. **Repository:** push this folder to a GitHub repo (e.g. `blog`).
2. **Pages:** repo Settings → Pages → Source: **GitHub Actions**.
3. **Domain (optional, recommended):** buy the domain, add a file `static/CNAME` containing just the domain (e.g. `jordisalazar.dev`), set the same domain under Settings → Pages → Custom domain, and point DNS at GitHub Pages as GitHub's instructions describe. Then update `baseURL` in `hugo.toml`.
4. **Newsletter:** create a [Buttondown](https://buttondown.com) account and put your username in `hugo.toml` under `[params.newsletter] buttondown`. The signup form appears once it's set.
5. **Links:** add your GitHub profile URL to `params.github` in `hugo.toml`.

## Book reviews

Add a file to `content/books/`:

```yaml
---
title: "Implementing Domain-Driven Design"
author: "Vaughn Vernon"
date: 2026-03-01          # when you finished it; newest shows first
rating: 5.0
difficulty: "Medium"
description: "One-line summary shown in the list."
cover: "/books/implementing-ddd.jpg"   # put the image in static/books/
---
Your review in Markdown.
```

## Structure

- `layouts/`: the templates (home, post, lists, tags, 404)
- `layouts/partials/revisions.html`: the revision history shown at the end of every post
- `assets/css/main.css`: all styles
- `content/`: posts and pages
