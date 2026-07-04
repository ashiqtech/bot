# MVP Definition

## MVP Goal

Ship a working Solana meme coin discovery app that lets users connect a Phantom wallet, discover trending and newly launched tokens, search tokens, view token details, and save tokens to a watchlist.

## Primary User Flow

```text
Open homepage
  -> view trending tokens and new launches
  -> connect Phantom wallet
  -> search or open a token
  -> inspect token details and chart
  -> save token to watchlist
  -> return later and view saved tokens
```

## MVP Pages

- `/` homepage and discovery dashboard.
- `/token/[address]` token detail page.
- `/watchlist` saved token watchlist.

## MVP Components

- `WalletConnectButton`
- `TokenSearch`
- `TrendingTokenTable`
- `NewLaunchFeed`
- `TokenCard`
- `TokenStatsGrid`
- `TokenChart`
- `WatchlistButton`
- `WatchlistTable`
- `MobileNav`
- `ErrorState`
- `LoadingSkeleton`

## Acceptance Criteria

- Users can connect and disconnect Phantom wallet.
- Homepage loads trending token data.
- Homepage loads new token launch data when provider data is available.
- Search returns relevant token results.
- Token detail page renders normalized market data.
- Connected users can add and remove watchlist tokens.
- Watchlist persists in PostgreSQL.
- Product works on desktop and mobile.
- App is deployed on Vercel.
