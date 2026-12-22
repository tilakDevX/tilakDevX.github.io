# Portfolio development and deployment

Quick reference for working on the portfolio website and publishing it to GitHub Pages.

## Getting started

Install dependencies once:

```bash
npm install
```

Start the local development server:

```bash
npm run dev
```

Vite prints the local URL in the terminal. Stop the server with `Ctrl+C`.

## Updating the portfolio

- Update portfolio details in `src/config/portfolio.js`.
- Update page content in the relevant files under `src/data/` and `src/components/`.
- Replace the resume at `public/Tilak_Ram_Full-Stack_AI_Engineer.pdf` if needed. Keep the filename the same unless you also update its references.

## Deploying to GitHub Pages

From the project root, commit and push source changes, then publish the site:

```bash
git add .
git commit -m "Update portfolio"
git push origin main
npm run deploy
```

The `deploy` script runs `npm run build` first, then publishes the generated `dist/` files to the `gh-pages` branch. Wait for the GitHub Pages deployment to finish in the repository's **Actions** tab, then check <https://tilakdevx.github.io/>. If the page looks unchanged, hard-refresh with `Ctrl+Shift+R` or check in a private window.

Other useful commands:

```bash
npm run build    # Build the production site locally
npm run preview  # Preview the production build locally
npm run lint     # Run ESLint
```
