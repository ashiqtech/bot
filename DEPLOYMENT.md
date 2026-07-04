# Deployment

## Target Platform

Vercel for application hosting and serverless API routes.

## Required Services

- Vercel project.
- PostgreSQL database provider.
- Solana RPC endpoint.
- Optional API keys for Birdeye or other paid data providers.

## Environment Variables

```text
DATABASE_URL=
NEXT_PUBLIC_SOLANA_RPC_URL=
SOLANA_RPC_URL=
DEXSCREENER_BASE_URL=https://api.dexscreener.com
PUMPFUN_BASE_URL=
BIRDEYE_API_KEY=
JUPITER_BASE_URL=https://quote-api.jup.ag
NEXT_PUBLIC_APP_URL=
SESSION_SECRET=
```

## Deployment Steps

1. Create GitHub repository.
2. Push Next.js project to GitHub.
3. Create Vercel project from repository.
4. Add environment variables in Vercel.
5. Provision PostgreSQL database.
6. Run Prisma migration.
7. Deploy preview build.
8. Test wallet connection, token search, trending page, token details, and watchlist.
9. Promote production deployment.

## Production Checklist

- Environment variables configured.
- Database migrations applied.
- Wallet connect tested with Phantom.
- Public API routes handle provider failures.
- Watchlist persistence tested.
- Mobile layout tested.
- Loading and error states tested.
- README and grant docs updated.
- Live URL and GitHub repo ready for Superteam.

## Grant Proof Package

After shipping, submit:

- Live Vercel URL.
- Public GitHub repository.
- AI coding tool receipts totaling $200.
- Short demo notes showing wallet connect, token discovery, token search, and watchlist.
