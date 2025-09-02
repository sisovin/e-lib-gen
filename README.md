# E-LibGen Project

The E-LibGen project is a full‑stack e‑library template with an integrated AI PDF generation pipeline. It provides a minimal, production‑ready scaffold for building a searchable e‑library, publisher dashboard, authentication, and an AI-powered content → styled PDF generation workflow.

> NOTE: This README is based on the project plan and feature list described in the design notes (AI PDF generator, publisher onboarding, Auth.js/NextAuth, Drizzle ORM, Neon/Postgres, Uploadthing, Ingest agents, browserless.io). Customize values and environment variables for your deployment.

---

## Key Features

- User authentication (email/password + OAuth providers)
- Publisher onboarding and dashboard
- Book upload and management
- Search, filter and pagination on the public library
- Book detail pages with PDF viewer and table of contents
- AI PDF Generator: user prompt → AI markdown → AI CSS → browserless HTML→PDF → upload/storage
- Generation job queue and history with download/copy links
- Upload handling powered by Uploadthing (or configurable storage)
- Built with modern Next.js (App Router), TypeScript, Tailwind CSS and shadcn/ui components

---

## Tech Stack

- Frontend & Backend: Next.js (App Router) + TypeScript
- Styling: Tailwind CSS
- UI: shadcn/ui components
- Auth: Auth.js / NextAuth (credentials + OAuth)
- DB: PostgreSQL (Neon recommended) via Drizzle ORM
- File uploads / storage: Uploadthing (configurable)
- AI: Ingest / AI agents (e.g., Gemini) for content + CSS generation
- PDF renderer: browserless.io (headless Chromium) to render HTML → PDF
- Hosting: Vercel recommended (or other Node hosts)

---

## Repository layout (top-level)

- index.html
- pages/ → static pages (about, contact, privacy, etc.)
- admin/ → legacy admin UI (if used)
- mobile/ → mobile versions (if present)
- README.md → this file

Note: The Next.js App Router app/ directory may not be present in this extracted template; the final project should use an app/ layout and route groups (e.g. (auth) route group) for shared layouts and protected routes.

---

## Quick Start (local)

Requirements

- Node 18+ (or the version required by Next.js)
- pnpm, npm or Bun (author used Bun in the design notes)
- A PostgreSQL database (Neon recommended)
- Accounts / keys for services used: Uploadthing, browserless, Ingest/AI provider

Steps

1. Clone the repo

   git clone https://github.com/sisovin/e-lib-gen.git
   cd e-lib-gen

2. Install dependencies

- npm
  npm install

- pnpm
  pnpm install

- bun
  bun install

3. Create a copy of the environment variables file

   cp .env.example .env

4. Fill in the required environment variables (see below)

5. Run the dev server

- npm
  npm run dev

- pnpm
  pnpm dev

- bun
  bun dev

---

## Environment variables (example)

The project relies on several environment values. Add them to `.env` or your host environment.

- DATABASE_URL – Postgres connection string (Neon or other Postgres)
- NEXTAUTH_SECRET – secret used by Auth.js / NextAuth
- NEXTAUTH_URL – base URL for NextAuth callbacks (e.g. http://localhost:3000)
- GITHUB_ID / GITHUB_SECRET – GitHub OAuth app credentials (optional)
- GOOGLE_CLIENT_ID / GOOGLE_CLIENT_SECRET – Google OAuth credentials (optional)
- UPLOADTHING_SECRET – Uploadthing server key (if using Uploadthing)
- UPLOADTHING_URL – Uploadthing base URL (if required)
- BROWSERLESS_API_KEY – API key for browserless.io (or equivalent)
- INGEST_API_KEY – API key for Ingest / AI provider
- OPENAI_API_KEY (optional) – if you integrate OpenAI services
- NEXT_PUBLIC_SOME_SETTING – any public client setting needed by the frontend
- SENTRY_DSN (optional) – error reporting

Adjust names to match actual environment variable names used in the codebase. If you use a different upload provider or AI backend, substitute accordingly.

---

## Database and Migrations

This template assumes Drizzle ORM and a Postgres database. Typical steps:

1. Ensure `DATABASE_URL` is set and points to your dev database.
2. Apply migrations using your migration tooling (Drizzle CLI / custom script).
3. Run seed data scripts if provided.

Example (pseudo-commands - adapt to your setup):

- npx drizzle-kit generate:migration
- npx drizzle-kit migrate

---

## AI PDF Generation Flow (high level)

1. User submits a prompt on `/generate-pdf`.
2. Server creates a job record and triggers an Ingest server action / agent.
3. Agent A generates markdown content from the prompt.
4. Markdown is converted to HTML.
5. Agent B (AI) creates custom CSS for the HTML.
6. browserless.io renders the final HTML+CSS to PDF.
7. PDF is uploaded to Uploadthing (or chosen storage).
8. Job record is updated with status and downloadable URL.

The system stores job metadata so users can re-download or manage generated PDFs.

---

## Authentication

- Uses Auth.js / NextAuth for credentials and OAuth providers.
- Sign-up and sign-in flows are implemented using server actions.
- Avatar and sign-out are implemented in the shared header layout.
- Rate limiting (Upstash) may be used to protect credential endpoints.

---

## Publisher Dashboard & Book Management

- Protected dashboard for publishers to create/update their profile.
- Book upload form with metadata validation (zod recommended in design notes).
- Upload handling delegates to Uploadthing (or configured storage provider).
- Book pages show metadata, full text or PDF, table of contents and a React PDF viewer.

---

## Deployment

- Vercel is recommended for easiest Next.js deployments.
- Ensure all environment variables are set in the Vercel project settings.
- If using browserless or Uploadthing, provide their keys and allowed callback URLs.
- For database: configure Neon (or Postgres) and ensure migrations run during deployment.

Tips

- Use Vercel’s Environment Variable UI to set secrets.
- Use Vercel Serverless Functions or Edge Functions for lightweight server actions if required.

---

## Developer notes

- The design notes reference use of the App Router, route groups (e.g. `(auth)`), and a shared root layout to show headers for authenticated and public pages.
- Components to look for: `AuthForm`, `generate-pdf` page and server actions, publisher dashboard components, `JobList` for generation history.
- If you choose different providers (S3, Supabase Storage, Google Cloud Storage), adapt the upload integrations and environment variables.

---

## Contributing

- Fork and create a branch for features or fixes.
- Follow the existing code style and TypeScript strictness.
- Add tests for any new logic (especially server actions and PDF generation pipeline).

---

## Troubleshooting

- Dev server fails to start: verify Node version and that environment variables are set.
- Auth redirect issues: ensure `NEXTAUTH_URL` matches the site URL including protocol.
- PDF generation fails: check browserless API key, and ensure the HTML/CSS pipeline produces valid HTML.

---

## Acknowledgements

The project and this README were scaffolded from the original design notes and feature list for "The Ultimate Full Stack E Library & AI PDF Generator". Thanks to the authors and contributors of Next.js, Drizzle ORM, Uploadthing, and the AI services referenced.

---

## License

Specify your preferred license (MIT, Apache-2.0, etc.).

---

## Contact

For questions about this template or to report issues, open an issue on the repository or contact the project maintainer.
