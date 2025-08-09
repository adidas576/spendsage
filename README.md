# SpendSage — Demo Prototype

This is a **demo prototype** of SpendSage — a minimalist credit card expense manager web app.
It is a Next.js app (Pages router) with TailwindCSS and Chart.js for visualizations.
The demo stores user data locally (browser localStorage) so you can run it immediately without setup.
It also includes placeholders and instructions for adding NextAuth (Google, Microsoft, Apple) and connecting a database for production.

## What's included
- Minimal dashboard: add cards, add expenses, mark bill paid
- Pie charts per card and total usage
- Currency rates API proxy (serverless) using exchangerate.host
- Demo auth: "Demo login" uses localStorage. NextAuth config file provided (requires OAuth client IDs).
- Ready to deploy to Vercel.

## Quick start (run locally)
1. Install dependencies:
```bash
npm install
```
2. Run development server:
```bash
npm run dev
```
3. Open http://localhost:3000

## Deploy to Vercel (recommended, free)
1. Create an account on https://vercel.com (free tier).
2. Import this repository (you can upload the project or connect a GitHub repo).
3. Set environment variables (optional for demo):
   - NEXTAUTH_URL (e.g. https://your-deployed-url.vercel.app)
   - For Google/Microsoft/Apple OAuth: set provider client IDs and secrets as described in README_PROVIDERS.md
4. Deploy — Vercel will provide your-app.vercel.app domain.

## Domain purchase & costs
Recommended affordable registrars: Namecheap, Porkbun, Google Domains.
Estimated costs:
- Domain (example spendsage.com): ₹600–₹1,200/year (varies by registrar & TLD)
- Vercel Hosting: Free (Hobby) — may be enough for demo
- Optional: Firebase / MongoDB (free tiers available; scale later)

See README_PROVIDERS.md for steps to enable Google, Microsoft, Apple sign-in.

## Notes
This demo intentionally uses browser localStorage to keep it zero-config. For production, connect a real database (Firestore or MongoDB) and secure OAuth keys with NextAuth.
