# Component Structure

## Layout Components

- `AppHeader`: Logo, navigation, token search entry, watchlist link, wallet button.
- `PageShell`: Consistent page width, spacing, and responsive structure.
- `MobileNav`: Mobile navigation for dashboard, search, watchlist, and wallet.

## Wallet Components

- `WalletProvider`: Wraps Solana Wallet Adapter providers.
- `WalletConnectButton`: Connects and disconnects Phantom wallet.
- `WalletAddressBadge`: Displays shortened wallet address.

## Token Discovery Components

- `TokenSearch`: Search input with token/address lookup.
- `TrendingTokenTable`: Desktop table for trending meme coins.
- `NewLaunchFeed`: Card feed for new Pump.fun launches.
- `TokenCard`: Compact token summary for mobile and card grids.
- `TokenMetric`: Reusable metric cell for market cap, liquidity, volume, and price change.

## Token Detail Components

- `TokenDetailHeader`: Token name, symbol, contract address, social links, and save action.
- `TokenStatsGrid`: Market cap, liquidity, volume, price change, age, and holders.
- `TokenChart`: Live chart embed or chart provider wrapper.
- `ContractAddressCopy`: Contract address display with copy action.

## Watchlist Components

- `WatchlistButton`: Add or remove a token from the wallet watchlist.
- `WatchlistTable`: Saved token list with current stats.
- `EmptyWatchlistState`: Friendly empty state for new users.

## State Components

- `LoadingSkeleton`: Consistent loading placeholder.
- `ErrorState`: Recoverable error message and retry action.
- `EmptyState`: Used when searches, watchlists, or feeds have no results.

## Component Rules

- Components should receive normalized token data, not raw provider responses.
- Components should avoid direct database or external API calls.
- Wallet-gated actions should show a clear connect-wallet prompt.
- Tables should collapse into cards on mobile.
- Token metrics should handle missing values gracefully.
