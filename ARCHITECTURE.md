# Architecture

## Overview

Solana Meme Radar is a Next.js 15 full-stack application. The frontend renders discovery dashboards and token pages. The backend uses Next.js API Routes to normalize token data from external Solana ecosystem APIs and persist user watchlists in PostgreSQL through Prisma.

## High-Level Architecture

```text
User Browser
  |
  | Next.js UI, Phantom Wallet
  v
Next.js App Router
  |
  | API Routes
  v
Data Aggregation Layer
  |       |          |
  v       v          v
DexScreener   Pump.fun   Solana RPC
  |
  v
PostgreSQL + Prisma
```

## Application Layers

### UI Layer

- App Router pages.
- ShadCN UI components.
- Token cards, token tables, chart panels, watchlist controls.
- Wallet provider wrapper.

### API Layer

- `/api/trending` returns normalized trending token data.
- `/api/pumpfun` returns newly launched Pump.fun token data.
- `/api/tokens/search` searches token data.
- `/api/tokens/[address]` returns token detail data.
- `/api/watchlist` manages wallet-based watchlists.
- `/api/auth/nonce` and `/api/auth/verify` support wallet authentication.

### Data Layer

- Prisma manages PostgreSQL schema and queries.
- Token snapshots can be cached for performance.
- Watchlist records persist user preferences by wallet address.

## Data Normalization

External APIs return different field names and formats. The app should normalize all token data into a shared shape.

```ts
type TokenSummary = {
  address: string;
  symbol: string;
  name: string;
  imageUrl?: string;
  marketCapUsd?: number;
  liquidityUsd?: number;
  volume24hUsd?: number;
  priceUsd?: number;
  priceChange24h?: number;
  ageMinutes?: number;
  holders?: number;
  socials?: TokenSocialLink[];
  source: "dexscreener" | "pumpfun" | "solana-rpc" | "birdeye";
};
```

## Reliability Strategy

- Use server-side API routes to hide keys and normalize errors.
- Add short cache windows for trending and token detail endpoints.
- Return partial data if one provider fails.
- Log provider errors without exposing raw failure details to users.
- Add request validation for wallet address and token address inputs.

## Security Considerations

- Never store private keys.
- Wallet authentication uses signed messages only.
- Validate wallet addresses and token mint addresses.
- Use rate limiting on public API routes.
- Store API keys in environment variables.
- Avoid trusting external social links without safe rendering.
