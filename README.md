## arkdr.org — Arkansas Baptist Disaster Relief

Website for Arkansas Baptist Disaster Relief providing volunteer information, IMT tools, and field assets. Deployed to [arkdr.org](https://arkdr.org) via GitHub Pages.

## Stack

- [Astro](https://astro.build/) static site generator
- GitHub Pages hosting with custom domain
- GitHub Actions deploy workflow

## Local Development

```bash
pnpm install
pnpm dev
```

Preview at `http://localhost:4321`.

## Deployment

Pushes to `main` trigger the GitHub Actions deploy workflow. It builds the site and publishes it to GitHub Pages, with HTTPS enforced.

## License

Content is licensed under [CC-BY-4.0](LICENSE).
