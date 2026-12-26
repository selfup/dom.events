[![Netlify Status](https://api.netlify.com/api/v1/badges/20ea67c8-078e-4e47-9656-702ed08bbaa7/deploy-status)](https://app.netlify.com/projects/competent-rosalind-92e02c/deploys)

# dom.events

Blog for [dom.events](https://dom.events), built with [Zola](https://www.getzola.org/).

### Development

Install Zola:

```bash
brew install zola
# or via cargo:
cargo install --locked --git https://github.com/getzola/zola
```

Run the local dev server with live reload at `http://127.0.0.1:1111`:

```bash
zola serve
```

Build the static site into `public/`:

```bash
zola build
```

Validate templates and links:

```bash
zola check
```

### Adding a post

Create a Markdown file in `content/posts/`:

```toml
+++
title = "Post Title"
date = 2026-12-26
+++

Post content here.
```
