# Apple clone

## Port and env (exception to the global rules)

- Run on `localhost:3001` (`pnpm dev -p 3001`), not 3000: this clone runs beside the main app on its own port.
- `.env.local` is used here; the global single-`.env` rule does not apply to this repo.
