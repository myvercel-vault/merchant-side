# Seamless Project Migration

/skill:migrate-external-project Source: code archive. Migrate the attached project into Lovable.

This project was built with [Lovable](https://lovable.dev).

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/847c15f8-c2c1-4a6b-b9e9-419b0d5e94e9).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```

## Supabase on Netlify

The browser bundle intentionally includes the Supabase URL and publishable key, and
`supabase/config.toml` contains the public project reference. Netlify's scanner
excludes only the six environment variable names for these public values, including
their `VITE_` aliases. All other variables remain subject to scanning.

Use only a Supabase publishable key in `SUPABASE_PUBLISHABLE_KEY` and
`VITE_SUPABASE_PUBLISHABLE_KEY`. Never put a secret or service-role key in those
variables or any `VITE_` variable. Keep `SUPABASE_SERVICE_ROLE_KEY` server-only and
out of the scanner exception. Local `.env` files are already ignored by Git.
