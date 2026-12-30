# TapCard MVP starter
Next.js App Router, Clerk, Neon, Drizzle, Tailwind. One card per account; three templates; public publishing, QR, vCard, sharing, basic page-hit count. English/French editor toggle; landing/public labels are not fully localized. No billing, premium enforcement, photo upload or multi-card support yet.

## Setup
1. Use Node 22. Run `npm install`.
2. Copy `.env.example` to `.env` and fill Clerk and Neon credentials. Configure Clerk sign-in/sign-up URLs.
3. Run `npm run db:push` against a new Neon database.
4. Run `npm run typecheck`, `npm run build`, then `npm run dev`.
5. Import the repository into Vercel, add the environment variables, deploy.

## Smoke test
Create two accounts, save distinct cards, check duplicate slug rejection, verify unpublished cards return 404, publish and scan QR from another device, import vCard, confirm second account cannot edit first card. Views count requests, not unique visitors. Review authentication, rate limiting, dependency security and privacy before production.
