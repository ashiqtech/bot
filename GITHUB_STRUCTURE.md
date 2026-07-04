# GitHub Repository Structure

```text
solana-meme-radar/
  app/
    api/
      auth/nonce/route.ts
      auth/verify/route.ts
      pumpfun/route.ts
      tokens/[address]/route.ts
      tokens/search/route.ts
      trending/route.ts
      watchlist/[address]/route.ts
      watchlist/route.ts
    token/[address]/page.tsx
    watchlist/page.tsx
    globals.css
    layout.tsx
    page.tsx
  components/
    charts/TokenChart.tsx
    layout/AppHeader.tsx
    layout/MobileNav.tsx
    layout/PageShell.tsx
    tokens/NewLaunchFeed.tsx
    tokens/TokenCard.tsx
    tokens/TokenDetailHeader.tsx
    tokens/TokenSearch.tsx
    tokens/TokenStatsGrid.tsx
    tokens/TrendingTokenTable.tsx
    wallet/WalletConnectButton.tsx
    wallet/WalletProvider.tsx
    watchlist/WatchlistButton.tsx
    watchlist/WatchlistTable.tsx
    ui/
  lib/
    api/birdeye.ts
    api/dexscreener.ts
    api/jupiter.ts
    api/normalize-token.ts
    api/pumpfun.ts
    auth/nonce.ts
    auth/session.ts
    auth/verify-signature.ts
    db/prisma.ts
    solana/address.ts
    solana/rpc.ts
    utils/format.ts
    utils/validators.ts
  prisma/schema.prisma
  prisma/seed.ts
  public/logo.svg
  tests/api/
  tests/components/
  docs/
  .env.example
  .gitignore
  README.md
```

## Branch Strategy

- `main`: production-ready branch.
- `dev`: active development.
- feature branches: `feature/wallet-connect`, `feature/token-search`, `feature/watchlist`.

## Initial GitHub Milestones

- Milestone 1: Foundation and wallet integration.
- Milestone 2: Data integrations and search.
- Milestone 3: Watchlist and token details.
- Milestone 4: Deployment and grant submission.
