# Personal Portfolio

An Astro-based personal portfolio, configured for GitHub Pages at https://siaslas.github.io.

## Setup and usage

Requires Git, Node.js compatible with the checked-in Astro 5 dependency, and npm. Use Node.js 22.12+ for this checkout.

```bash
git clone https://github.com/siaslas/siaslas.github.io.git
cd siaslas.github.io
npm ci
npm run dev
```

Open the URL printed by Astro, normally <http://localhost:4321>. Edit routes in `src/pages/` and keep assets referenced by those pages alongside the project.

```bash
npm run build
npm run preview
```

The build writes `dist/`; preview serves that output locally. The workflow in `.github/workflows/deploy.yml` builds and deploys pushes to `main`. It currently selects Node 18, which should be aligned with Astro's engine requirements before relying on deployment.
