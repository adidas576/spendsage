# Setting up OAuth Providers (Google, Microsoft, Apple) for NextAuth

This file outlines steps to configure Google, Microsoft and Apple OAuth providers for production use with NextAuth.

## 1) Google
1. Go to Google Cloud Console -> APIs & Services -> Credentials
2. Create OAuth 2.0 Client ID (Application type: Web application)
3. Add Authorized redirect URI: `https://your-domain.com/api/auth/callback/google`
4. Copy Client ID and Client Secret to environment variables:
   - GOOGLE_CLIENT_ID
   - GOOGLE_CLIENT_SECRET

## 2) Microsoft (Azure AD v2)
1. Go to Azure Portal -> App registrations -> New registration
2. Add Redirect URI: `https://your-domain.com/api/auth/callback/azure-ad`
3. Note Client ID and Client Secret; set environment variables:
   - MICROSOFT_CLIENT_ID
   - MICROSOFT_CLIENT_SECRET

## 3) Apple Sign-In
Apple is more involved; see NextAuth docs:
- https://next-auth.js.org/providers/apple
Set environment variables:
- APPLE_ID, APPLE_TEAM_ID, APPLE_KEY_ID, APPLE_PRIVATE_KEY

## Environment variables (example .env.local)
NEXTAUTH_URL=https://your-deployed-url.vercel.app
NEXTAUTH_SECRET=GENERATE_A_RANDOM_SECRET
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
MICROSOFT_CLIENT_ID=...
MICROSOFT_CLIENT_SECRET=...
APPLE_ID=...
APPLE_TEAM_ID=...
APPLE_KEY_ID=...
APPLE_PRIVATE_KEY=-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----

