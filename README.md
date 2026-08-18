# Pick and Peck — public site

Static pages for **App Store Connect** and **Google OAuth branding**.

| Page | Public URL |
|------|------------|
| Home | https://peck.rodrcode.com/ |
| Privacy | https://peck.rodrcode.com/privacy.html |
| Terms | https://peck.rodrcode.com/terms.html |
| Support | https://peck.rodrcode.com/support.html |

Do **not** use `*.github.io` as the OAuth homepage. Google’s branding bot requires a domain you own (Search Console Domain + DNS). Sibling of Connection Canvas (`canvas.rodrcode.com`).

## DNS (Squarespace)

`account.squarespace.com` → Domains → **rodrcode.com** → DNS → Custom records → ADD RECORD:

| Type | Name | Data |
|------|------|------|
| CNAME | `peck` | `rodrcode.github.io` |

Leave the existing **canvas** CNAME and Search Console `google-site-verification` TXT on `@` alone.

## GitHub Pages

This repo is the Pages source (root / `main`). `CNAME` is `peck.rodrcode.com`.

## Cloud branding

See [OAUTH_BRANDING.md](OAUTH_BRANDING.md). **App name** in Cloud must match `<title>` and `<h1>` exactly: **Pick and Peck**.

## Editing

Edit the HTML and push to `main`. HTTPS can lag a few minutes after the CNAME is added.
