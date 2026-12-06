# NEXDIS AI

Arabic-first Discord developer workspace built with Next.js App Router, TypeScript, Tailwind-free custom CSS, Auth.js Discord OAuth, Prisma, and a server-side AI endpoint.

## Run locally
1. Install Node.js 20+.
2. Copy `.env.example` to `.env.local`.
3. Create a Discord application at https://discord.com/developers/applications.
4. In OAuth2, add `http://localhost:3000/api/auth/callback/discord` as a redirect URL. Copy its Client ID and Client Secret into `.env.local`.
5. Generate `AUTH_SECRET` (for example: `openssl rand -base64 32`).
6. Add a valid AI provider key to `AI_API_KEY`; keep it only in `.env.local`.
7. Run `npm install`, `npx prisma generate`, `npx prisma db push`, then `npm run dev`.

Open http://localhost:3000.

## Important security notes
- The API key previously pasted into chat should be revoked at its provider and replaced. This project does not contain that key.
- Never put API keys, Discord client secrets, or bot tokens in `NEXT_PUBLIC_*` variables or frontend files.
- Discord login requests only `identify`. Server listing requires separately configured OAuth scopes and should only be added with a clear permission screen.
- This starter does not invite bots, execute generated code, or control servers. Generated code is displayed as text for review.
- Before production: use a managed PostgreSQL database, set production callback URL and AUTH_URL, configure HTTPS, add rate limiting and abuse monitoring, and review privacy/legal requirements.
