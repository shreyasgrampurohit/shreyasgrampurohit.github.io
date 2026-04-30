# shreyasgrampurohit.github.io — Redirect to /website/

This folder contains a minimal GitHub Pages user-site that redirects the root domain to the project site at `https://shreyasgrampurohit.github.io/website/`.

How to publish:

1. Create a new **public** repository on GitHub named `shreyasgrampurohit.github.io`.
   - You can create it via the web UI or with the GitHub CLI:

```bash
# (optional) create the repo using GitHub CLI
gh repo create shreyasgrampurohit/shreyasgrampurohit.github.io --public --confirm
```

2. From this directory, push the files to the new repo:

```bash
cd shreyasgrampurohit.github.io
git init
git add index.html README.md
git commit -m "Add redirect to /website/"
# replace URL below with the repo URL shown by GitHub
git remote add origin https://github.com/shreyasgrampurohit/shreyasgrampurohit.github.io.git
git branch -M main
git push -u origin main
```

3. Wait a minute — your user site at `https://shreyasgrampurohit.github.io/` will now redirect visitors to `https://shreyasgrampurohit.github.io/website/`.

Notes:
- If you prefer the root to *serve* the site (no redirect), copy the contents of the `website/` repo into this repo instead of using the redirect.
- For a custom domain, add a `CNAME` file with the domain and configure DNS.
