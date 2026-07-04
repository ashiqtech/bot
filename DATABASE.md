# Database Design

## Database

PostgreSQL with Prisma ORM.

## Prisma Schema

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id            String          @id @default(cuid())
  walletAddress String          @unique
  createdAt     DateTime        @default(now())
  updatedAt      DateTime        @updatedAt
  watchlist      WatchlistItem[]
  sessions       WalletSession[]
}

model WalletSession {
  id            String   @id @default(cuid())
  walletAddress String
  nonce         String
  expiresAt     DateTime
  createdAt     DateTime @default(now())
  user          User?    @relation(fields: [walletAddress], references: [walletAddress])

  @@index([walletAddress])
}

model Token {
  id             String          @id @default(cuid())
  address        String          @unique
  symbol         String?
  name           String?
  imageUrl       String?
  source         String?
  firstSeenAt    DateTime        @default(now())
  updatedAt      DateTime        @updatedAt
  snapshots      TokenSnapshot[]
  watchlistItems WatchlistItem[]
}

model TokenSnapshot {
  id             String   @id @default(cuid())
  tokenAddress   String
  priceUsd       Decimal?
  marketCapUsd   Decimal?
  liquidityUsd   Decimal?
  volume24hUsd   Decimal?
  priceChange24h Decimal?
  holderCount    Int?
  capturedAt     DateTime @default(now())
  token          Token    @relation(fields: [tokenAddress], references: [address])

  @@index([tokenAddress])
  @@index([capturedAt])
}

model WatchlistItem {
  id            String   @id @default(cuid())
  walletAddress String
  tokenAddress  String
  note          String?
  createdAt     DateTime @default(now())
  user          User     @relation(fields: [walletAddress], references: [walletAddress])
  token         Token    @relation(fields: [tokenAddress], references: [address])

  @@unique([walletAddress, tokenAddress])
  @@index([walletAddress])
  @@index([tokenAddress])
}
```

## Data Notes

- `User` is identified by wallet address.
- `WalletSession` stores signed-message nonces for authentication.
- `Token` stores known token metadata.
- `TokenSnapshot` stores optional cached market data over time.
- `WatchlistItem` links wallet addresses to saved tokens.

## Environment Variables

```text
DATABASE_URL=
NEXT_PUBLIC_SOLANA_RPC_URL=
SOLANA_RPC_URL=
DEXSCREENER_BASE_URL=https://api.dexscreener.com
PUMPFUN_BASE_URL=
BIRDEYE_API_KEY=
JUPITER_BASE_URL=https://quote-api.jup.ag
```
