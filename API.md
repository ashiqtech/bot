# API Architecture

## Principles

- Keep provider-specific logic on the server.
- Normalize external data before sending it to the UI.
- Validate all token addresses and wallet addresses.
- Cache public market data for short periods.
- Return clear error messages without leaking secrets.

## Endpoints

### `GET /api/trending`

Returns trending Solana meme coins.

Query parameters:

- `limit`: optional number of tokens.
- `minLiquidity`: optional liquidity filter.
- `minVolume`: optional volume filter.

### `GET /api/pumpfun`

Returns recently launched Pump.fun tokens.

Query parameters:

- `limit`: optional number of launches.

### `GET /api/tokens/search`

Searches tokens by address, symbol, or name.

Query parameters:

- `q`: required search query.

### `GET /api/tokens/[address]`

Returns detailed token data for a Solana token address, including identity, market data, age, holder count when available, social links, and chart metadata.

### `GET /api/watchlist`

Returns the connected wallet watchlist. Requires verified wallet session.

### `POST /api/watchlist`

Adds a token to the connected wallet watchlist.

```json
{
  "tokenAddress": "token mint"
}
```

### `DELETE /api/watchlist/[address]`

Removes a token from the connected wallet watchlist.

### `POST /api/auth/nonce`

Creates a nonce for wallet signature authentication.

### `POST /api/auth/verify`

Verifies signed wallet message and creates a session.

## Provider Modules

```text
lib/api/dexscreener.ts
lib/api/pumpfun.ts
lib/api/birdeye.ts
lib/api/jupiter.ts
lib/solana/rpc.ts
lib/api/normalize-token.ts
```

## Error Model

```json
{
  "error": {
    "code": "TOKEN_NOT_FOUND",
    "message": "No token data was found for this address."
  }
}
```
