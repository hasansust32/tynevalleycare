# Tyne Valley Care website

A small static website for a home care service: a homepage and an enquiry page with a contact form.

## Built with

- [Eleventy](https://www.11ty.dev/) (static site generator)
- GitHub Pages, deployed with GitHub Actions
- Formspree for the enquiry form

## Run locally

Requires Node.js 18+.

```bash
npm ci          # install dependencies
npm start       # dev server at http://localhost:8080
npm run build   # production build into _site/
```

## Deploy

Push to `main`. GitHub Actions builds the site and publishes it automatically.
