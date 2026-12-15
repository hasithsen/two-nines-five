# Two Nines Five

The landing page is plain HTML, CSS, and JavaScript. Hugo generates the blog
without a theme or frontend framework.

## Add a post

Create a new post:

```bash
hugo new content blog/post-slug.md
```

Edit the generated front matter and write the post in Markdown. Set `draft: false`
when it is ready. The post will appear automatically on `/blog/`.

## Preview locally

```bash
hugo server
```

Open the URL printed by Hugo. The workflow in `.github/workflows/hugo.yml`
builds and deploys the site to GitHub Pages on pushes to `main`.

In repository settings, set GitHub Pages' source to **GitHub Actions**.
