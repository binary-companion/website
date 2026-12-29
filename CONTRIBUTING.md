# Contributing to the Binary Companion website

Thanks for helping improve the Binary Companion website. The site is a static site in
`public/` with no build step.

## Preview locally

```sh
cd public && python3 -m http.server 8000
```

Open <http://localhost:8000> to preview the change.

## Pull requests

- Open pull requests against `main`; the `Protect main` ruleset requires a pull request.
- Keep each pull request focused, and explain the reason for the change.
- Keep the site static: `public/index.html`, `public/styles.css` and `public/assets/` are
  the site.
- Do not change custom-domain settings in the Firebase console without checking DNS
  first. Read the deployment notes in [`README.md`](README.md).
- A merge to `main` deploys the site through the GitHub Actions workflow, so review the
  preview before merge.
- Anyone other than the owner contributes through a fork pull request.
