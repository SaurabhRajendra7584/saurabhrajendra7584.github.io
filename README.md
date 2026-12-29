# Saurabh Dubey: Portfolio

My portfolio website as an AI Automation Engineer, covering projects, experience and skills.

**[saurabhrajendra7584.github.io](https://saurabhrajendra7584.github.io/)**

## Built with

React, TypeScript, Vite and Tailwind CSS, with EmailJS for the contact form.

## Run it locally

```bash
npm install
npm run dev
```

| Command | Purpose |
|---|---|
| `npm run build` | Production build |
| `npm run typecheck` | TypeScript checks |
| `npm run lint` | ESLint |

The contact form needs EmailJS keys; see [EMAILJS_SETUP.md](EMAILJS_SETUP.md).

## Structure

- `src/data/portfolio.ts`: all site content, so text changes happen in one place
- `src/components/sections/`: one component per page section
- `.github/workflows/deploy.yml`: builds and deploys to GitHub Pages
