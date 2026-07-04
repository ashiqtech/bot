# Product Requirements Document

## Product Name

Solana Meme Radar

## Product Summary

Solana Meme Radar is a real-time discovery and analytics platform for Solana meme coins. It helps users find newly launched Pump.fun tokens and trending Solana DEX tokens, inspect their market data, and save interesting tokens to a wallet-based watchlist.

## Problem

Solana meme coin discovery is fragmented. Users move between Pump.fun, DEX tools, social links, block explorers, and community chats to evaluate tokens. This creates friction, especially for beginners and researchers who need a fast way to identify new projects, inspect basic risk signals, and track tokens over time.

## Target Users

- Solana traders looking for early token opportunities.
- Meme coin investors tracking new and trending projects.
- Crypto beginners who need a simpler discovery interface.
- Web3 researchers monitoring token launches and market behavior.
- Community members looking for early Solana projects.

## User Goals

- Discover newly launched Pump.fun tokens.
- View trending Solana meme coins.
- Search any Solana token by contract address, name, or symbol.
- Connect Phantom wallet.
- Save favorite tokens to a personal watchlist.
- View token details, charts, and social links.
- Use the product comfortably on desktop and mobile.

## MVP Scope

### Must Have

- Landing/home dashboard.
- Phantom wallet connect.
- Trending token table.
- New Pump.fun launches feed.
- Token search.
- Watchlist tied to connected wallet.
- Token detail page.
- Live chart embed or chart component.
- Responsive design.

### Should Have

- Token age.
- Liquidity and volume filters.
- Holder statistics when available.
- Social links.
- Contract copy button.
- Loading, error, and empty states.

### Out of Scope for MVP

- Telegram alerts.
- AI risk analysis.
- Whale wallet tracking.
- Smart money dashboard.
- Portfolio tracker.
- Multi-language support.
- Paid subscriptions.

## Functional Requirements

### Wallet Connection

- Users can connect Phantom wallet.
- Connected wallet address is displayed in shortened form.
- Watchlist actions require wallet connection.
- Disconnection clears client wallet state.

### Token Discovery

- Users can view trending tokens from DexScreener.
- Users can view recently launched Pump.fun tokens where available.
- Token cards and tables show market cap, liquidity, volume, price change, token age, and contract address.

### Token Search

- Users can search by contract address.
- Users can search by token symbol or name when supported by external APIs.
- Search results link to token detail pages.

### Watchlist

- Users can save tokens to a personal watchlist.
- Users can remove tokens from the watchlist.
- Watchlist records are associated with wallet address.

### Token Detail Page

- Page displays token identity, contract address, market cap, liquidity, volume, price change, age, social links, chart, and watchlist action.
- Page handles missing data gracefully.

## Success Metrics

- MVP shipped within four weeks.
- At least one Solana wallet connection path works end to end.
- At least three token discovery surfaces work: trending, new launches, search.
- Watchlist persistence works for connected users.
- Public repository and deployment are ready for Superteam review.
