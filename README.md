# EmDash Starter Template

A general-purpose starting point for building sites with [EmDash](https://github.com/emdash-cms/emdash). Runs on any Node.js server with SQLite and local file storage. Includes posts, pages, categories, and tags with minimal styling -- designed as a base you can build on rather than a finished theme.

## What's Included

- Posts with category and tag archives
- Static pages via slug routing
- Seed data with demo content
- Minimal layout and styling

## Pages

| Page | Route |
|---|---|
| Homepage | `/` |
| All posts | `/posts` |
| Single post | `/posts/:slug` |
| Category archive | `/category/:slug` |
| Tag archive | `/tag/:slug` |
| Static pages | `/:slug` |
| 404 | fallback |

## Infrastructure

- **Runtime:** Node.js
- **Database:** SQLite (local file)
- **Storage:** Local filesystem
- **Framework:** Astro with `@astrojs/node`

## Getting Started

### Requirements

- Node.js 22.16+ (installed here with `sudo apt-get install -y nodejs-24 npm`; verified on Node 24.22.3 / npm 11.21.3)

### Install

```bash
npm install
```

This folder sits on a virtiofs mount that rejects `symlink(2)` (EPERM), which makes npm's default `node_modules/.bin` symlink farm fail. The repo's `.npmrc` sets `bin-links=false` so install succeeds, and package.json scripts call the astro binary by path instead. You do not need any extra flags — plain `npm install` reads `.npmrc`.

On a normal filesystem (no symlink restriction) you can delete `.npmrc` and revert the `scripts` block to the upstream form (`"dev": "astro dev"`, ...).

### Start (development)

```bash
npm run dev        # starts in the background, listens on :4321
npm run dev:status # is it running?
npm run dev:logs   # tail the server log
npm run dev:stop   # stop it
```

The dev server prints its pid and stays running in the background. Site: http://localhost:4321

### First-run setup

EmDash completes setup through the admin UI at http://localhost:4321/_emdash/admin, which runs migrations and applies the seed in `seed/seed.json`. Setup normally asks you to register an admin passkey in the browser.

In a headless environment (no browser for WebAuthn), EmDash ships a dev-only shortcut that does the same migrations + seed and creates a local dev admin (`dev@emdash.local`, dev mode only):

```bash
curl -s "http://localhost:4321/_emdash/api/setup/dev-bypass?redirect=/_emdash/admin"
```

Run it once while `npm run dev` is up. `emdash:setup_complete` flips to true in `data.db`, the seed content is applied, and `/_emdash/admin` serves the login page. This endpoint returns 403 outside dev mode, so it is not a production path.

### State this repo ignores

`.env` (generated `EMDASH_ENCRYPTION_KEY`), `data.db*` (SQLite), and `uploads/` are gitignored local state. Deleting `data.db` resets the site to pre-setup.

## Want Cloudflare Instead?

See the [Cloudflare variant](../starter-cloudflare) for a version that deploys to Cloudflare Workers with D1 and R2.

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/emdash-cms/templates/tree/main/starter-cloudflare)

## See Also

- [All templates](../)
- [EmDash documentation](https://docs.emdashcms.com/)
