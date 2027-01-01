# Momken POS

Momken POS is a React and TypeScript point-of-sale application built with IBM Carbon components. The Express server serves the Vite application in development and serves the production build in production.

## Prerequisites

- Node.js 22 or later
- npm

## Install and run

```bash
npm ci --legacy-peer-deps
npm run dev
```

The development server listens on `http://localhost:3000`.

`npm run dev` runs `tsx server.ts`, which starts Express and mounts Vite middleware, and is the only supported development command for serving both the UI and API.

## Build and run the production bundle

```bash
npm run build
npm start
```

The build creates the Vite client assets and `dist/server.cjs`. `npm start` runs that bundled Express server on port `3000`.

## Other commands

- `npm run lint` - run the TypeScript no-emit check.
- `npm run preview` - preview the Vite client build.
- `npm run clean` - remove generated `dist` and legacy `server.js` artifacts.

## Configuration

Copy `.env.example` to `.env` when you need to override the server configuration:

```bash
cp .env.example .env
```

- `JWT_SECRET` - secret used to sign and verify API authentication tokens. The server has a development fallback, so set a secret before production use.
- `NODE_ENV=production` - selects the production static-file server. `npm start` sets this automatically; set it yourself if running `node dist/server.cjs` directly.

The server stores its JSON application data in `data.json` at the repository root. It creates the file and seeds default users, products, customers, and sales on first startup.

Default API accounts:

| Username | Password | Role | 2FA |
| --- | --- | --- | --- |
| `admin` | `admin123` | Admin | Code `123456` |
| `cashier` | `cashier123` | Cashier | Disabled |

These credentials are seeded by `server.ts` for local development. They should be replaced before any production deployment.

The browser login screen is currently demo-backed by `mockCashiers` and local storage; it is separate from the Express API login endpoints. The offline POS database is stored in IndexedDB/local storage under the IBM Carbon POS database name.

## Deploy the demo UI to GitHub Pages

GitHub Pages hosts static files only. The deployment publishes the Vite UI; it does not run the Express API or persist the server's `data.json`. The UI's demo login and browser-side data remain available, but this is not a deployment of the full server-backed application.

The `Deploy to GitHub Pages` workflow builds and publishes the UI on pushes to `main` and can also be started manually from the Actions tab. In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**. The workflow builds with the repository's Pages base path and publishes a `404.html` fallback so React Router routes load on refresh.

After the first successful workflow run, open the Pages URL shown in the repository's **Settings → Pages**.

