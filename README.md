# VV Home

A shared household prioritization app for Carlos and Mira.

## Current status

- Initial responsive design preview: `index.html`
- Supabase project and initial database schema created
- Household onboarding and invitation functions created
- The preview is a static design shell and is not yet connected to authentication or live household data

## Preview

This repository is `t3r1r1n.github.io`. Enable GitHub Pages in **Settings → Pages** and select **Deploy from a branch → main → /(root)**. The site will then be available at https://t3r1r1n.github.io/ after GitHub finishes publishing.

## Planned stack

- React + Vite
- Supabase Auth and PostgreSQL
- GitHub Pages deployment

## Security

Only Supabase publishable keys belong in browser code, with Row Level Security enabled. Never commit service-role or secret keys, database passwords, or `.env` files.
