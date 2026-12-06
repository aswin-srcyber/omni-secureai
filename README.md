# Omnisecure AI — Complete Source

Complete React and TypeScript source for the Omnisecure AI website, including the latest account creation and email sign-in redirect fix.

## Included

- Landing page, legal page, authentication, onboarding, dashboard, knowledge uploads, AI summaries, search, AI assistant, team management, and settings
- Lovable Auth integration and hosted account controls
- Lovable Cloud database schema, migration, and access policies
- Private document storage integration
- Lovable AI Gateway server functions
- Tests, assets, configuration, and dependency lockfile

## Run locally

1. Install Bun from https://bun.sh.
2. Install dependencies:

   ```sh
   bun install
   ```

3. Copy the environment template:

   ```sh
   cp .env.example .env
   ```

4. Fill `.env` with the values from your own Lovable project. Never commit real credentials.
5. Start the development server:

   ```sh
   bun run dev
   ```

## Checks

```sh
bun run test
bun run build
```

## Backend

The database schema and migration are in `drizzle/`. The included Lovable Cloud and Lovable Auth integrations require the corresponding services and environment values in your Lovable project. Existing user records and uploaded document contents are not part of this source archive.

## Main stack

TanStack Start, React 19, TypeScript, Tailwind CSS 4, Lovable Auth, Lovable Cloud, and Lovable AI Gateway.
