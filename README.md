# dhaaselab.com

Source for [dhaaselab.com](https://dhaaselab.com), my portfolio and homelab write-ups.

## Stack

- [Hugo](https://gohugo.io/) static site generator
- [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme, included as a git submodule
- [Cloudflare Pages](https://pages.cloudflare.com/) for hosting and HTTPS

## How it's built

I write and preview the site on a hardened Debian VM in my homelab, reached over Twingate. Pushing to `main` triggers a Cloudflare Pages build, which runs Hugo and serves the result. Nothing is hosted from my home network, so the public site has no path back into the lab.

## Security

- **Secret scanning before every commit:** a gitleaks pre-commit hook blocks staged secrets
- **History audited before going public:** full git history scanned with gitleaks, plus a manual review for personal info
- **Least-privilege access:** web01 pushes with a deploy key scoped to this one repo; Cloudflare's GitHub app can read only selected repos
- **GitHub push protection** enabled as a second layer
- **Security headers** (CSP, HSTS, X-Frame-Options and more) via Cloudflare Pages, rated A on securityheaders.com

## Run it locally

```
git clone --recurse-submodules https://github.com/devinhaase/dhaaselab-site.git
cd dhaaselab-site
hugo server
```

Without `--recurse-submodules` the theme folder is empty and the site won't build.