# Hetanshi Shah, Personal Portfolio

A simple, fast portfolio site built with [Astro](https://astro.build) and deployed to GitHub Pages.

## Local Development

You need [Node.js](https://nodejs.org) version 18 or later installed.

```bash
# 1. Install dependencies
npm install

# 2. Run the dev server
npm run dev
```

The site will be available at `http://localhost:4321`.

## Project Structure

```
hetanshi-portfolio/
├── src/
│   ├── layouts/
│   │   └── Layout.astro          # Shared page layout (nav, footer, styles)
│   ├── components/
│   │   └── ProjectCard.astro     # Reusable project card
│   ├── pages/
│   │   ├── index.astro           # Home page
│   │   ├── about.astro           # About page
│   │   ├── contact.astro         # Contact page
│   │   └── projects/
│   │       ├── index.astro       # All projects listing
│   │       ├── wheelturtle-ota.astro
│   │       ├── braketurtle-bluetooth.astro
│   │       └── esp32-firmware.astro
│   └── styles/
├── public/                       # Static assets (images, favicon)
├── .github/workflows/
│   └── deploy.yml                # Auto-deploy to GitHub Pages on push
├── astro.config.mjs
└── package.json
```

## Adding a New Project

1. Create a new `.astro` file in `src/pages/projects/` (e.g. `my-project.astro`)
2. Copy the structure from one of the existing project pages
3. Add a `<ProjectCard>` entry in `src/pages/index.astro` and `src/pages/projects/index.astro`
4. Commit and push, GitHub Actions will deploy automatically

## Deployment to GitHub Pages

### One-time setup

1. Create a new GitHub repo named `hetanshishah.github.io` (replace with your actual GitHub username)
2. Push this code to the `main` branch of that repo
3. In the repo on GitHub, go to **Settings** → **Pages**
4. Under "Build and deployment", set **Source** to **GitHub Actions**
5. The workflow in `.github/workflows/deploy.yml` will run automatically on every push to main

### If you use a different repo name

If your repo isn't named `<username>.github.io`, the site will be served from a subpath like `https://yourusername.github.io/repo-name/`. To make this work:

1. Open `astro.config.mjs`
2. Uncomment the `base:` line and set it to `/repo-name`
3. Update the `site:` line if your username is different

## Things to update before going live

- [ ] Replace placeholder GitHub URL in `src/pages/contact.astro`
- [ ] Update GitHub username in `astro.config.mjs` if not `hetanshishah`
- [ ] Add a favicon at `public/favicon.svg`
- [ ] Optional: add screenshots to `public/images/` and reference them in project pages
- [ ] Optional: link to live GitHub repos for projects where you have public source

## Build for Production

```bash
npm run build
```

Output goes to `dist/`.
