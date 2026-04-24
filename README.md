# ninety_second_website

A minimum-viable [Hugo](https://gohugo.io) + [Cloudflare Pages](https://pages.cloudflare.com) scaffold. Goal: 90 seconds from `git init` to a live URL.

No CSS. No JavaScript. No GitHub Actions. Every page is a pre-built HTML file.

## The 90-second path

1. **Use this repo as a starting point** — clone it, or use GitHub's "Use this template" if it's set up for that:
   ```sh
   git clone <this-repo-url> my-site
   cd my-site
   rm -rf .git && git init && git add -A && git commit -m "initial"
   ```

2. **Create a GitHub repo and push.** Fastest path is the [GitHub CLI](https://cli.github.com) (`brew install gh` then `gh auth login` if you don't have it):
   ```sh
   gh repo create my-site --public --source=. --push
   ```
   Or do it by hand: create the repo on github.com, then `git remote add origin <url> && git push -u origin main`.

3. **Connect it to Cloudflare Pages:**
   - [Cloudflare dashboard](https://dash.cloudflare.com) → Workers & Pages → Create → Pages → Connect to Git
   - Pick your repo
   - Build command: `hugo`
   - Output directory: `public`
   - Add environment variable: `HUGO_VERSION = 0.160.1`

4. **Save and deploy.** You're live at `<project>.pages.dev` in under a minute.

From now on, every `git push` to `main` rebuilds and redeploys.

## Editing

- `content/_index.md` — the home page. Body is Markdown; front matter is the `---` block at the top.
- `hugo.toml` — site title and base URL. Update `baseURL` to your production URL.

Drop more `.md` files in `content/` for more pages. `content/about.md` becomes `/about/`.

## Local preview

```sh
brew install hugo    # or whatever your package manager uses
hugo server
```

Hot-reloads on http://127.0.0.1:1313.

## What's here

```
content/             Markdown source
layouts/             Hugo templates (bare minimum)
  _default/
    baseof.html      page shell
    single.html      regular pages
  index.html         home page
  partials/head.html <head> contents
hugo.toml            site config
```

Every file is load-bearing. Add things as you need them, not before.
