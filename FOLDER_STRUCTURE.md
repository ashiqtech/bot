# Folder Structure

## Recommended Repository Layout

```text
solana-meme-radar/
  app/
    api/
      auth/
      pumpfun/
      tokens/
      trending/
      watchlist/
    token/[address]/
    watchlist/
    globals.css
    layout.tsx
    page.tsx
  components/
    charts/
    layout/
    tokens/
    wallet/
    watchlist/
    ui/
  lib/
    api/
    auth/
    db/
    solana/
    utils/
  prisma/
  public/
  tests/
  docs/
```

## Folder Responsibilities

- `app/`: Next.js App Router pages, layouts, and API routes.
- `app/api/`: Backend endpoints for token data, watchlists, and wallet auth.
- `components/`: Reusable React components grouped by product area.
- `lib/api/`: External data providers and token normalization logic.
- `lib/auth/`: Wallet nonce, signature verification, and session helpers.
- `lib/db/`: Prisma client and database utilities.
- `lib/solana/`: Solana address validation and RPC helpers.
- `lib/utils/`: Formatting, validation, and shared helpers.
- `prisma/`: Database schema, migrations, and seed scripts.
- `tests/`: API, component, and utility tests.
- `docs/`: Product and architecture documentation.

## Production Notes

- Keep provider secrets server-side only.
- Keep UI components presentation-focused.
- Keep provider-specific response parsing inside `lib/api/`.
- Keep Prisma access behind API routes or server-only modules.
- Keep wallet authentication logic separate from UI components.
