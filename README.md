# Adarsh Hegde — Personal Website

Modern technical portfolio built with Astro. Designed for GitHub Pages, search-engine discoverability and a clear professional identity.

## 1. Before publishing
Update these placeholders:
- `hegdecadarsh` in `astro.config.mjs`, `src/layouts/BaseLayout.astro`, and `public/robots.txt`.
- `base: '/adarsh-personal-site'` if you choose a different GitHub repository name.
- Verify project descriptions, dates, role claims and links before publishing.
- Add only projects and achievements you can substantiate publicly.

## 2. Run locally
Requires Node.js 20.3+.

```bash
npm install
npm run dev
```

## 3. Build
```bash
npm run build
npm run preview
```

## 4. Deploy to GitHub Pages
1. Create a public GitHub repository named `adarsh-personal-site`.
2. Push this project to its `main` branch.
3. In `astro.config.mjs`, set `site` to `https://hegdecadarsh.github.io` and `base` to `/adarsh-personal-site`.
4. Add `.github/workflows/deploy.yml` (provided in this project).
5. In GitHub, open Settings → Pages and set Build and deployment source to GitHub Actions.
6. Push a commit; the workflow builds and deploys the site.

For a custom domain later, configure the domain in GitHub Pages, add DNS records with your registrar, update `site` and remove the repository `base` path.

## 5. SEO checklist
- Replace placeholders and keep the canonical URL accurate.
- Verify the domain in Google Search Console after deployment.
- Submit `/sitemap-index.xml`.
- Keep About, project and article pages original, specific and accurate.
- Add descriptive alt text to any future images.
- Link your site from LinkedIn, GitHub and Substack.
- `public/llms.txt` is an optional machine-readable orientation file, not a ranking guarantee.

## 6. Content accuracy
This starter uses a conservative public bio based on details supplied by Adarsh. Review all copy before publishing. Project statuses are explicitly marked as concepts or work in progress where appropriate. Do not add confidential employer/client information.
