# TRADEX PRO

A full-stack Indian stock trading platform inspired by Zerodha — with live market data, portfolio tracking, order management, and a professional dark/light UI.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm --filter @workspace/tradex-pro run dev` — run the frontend (port 23923)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string, `SESSION_SECRET` — JWT signing secret

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React 18 + Vite, Tailwind CSS v4, Wouter (routing), TanStack Query, Recharts
- API: Express 5 with JWT auth (bcryptjs + jsonwebtoken)
- DB: PostgreSQL + Drizzle ORM, 35 seeded Indian stocks
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- DB schema: `lib/db/src/schema/` — users, stocks, wallets, transactions, orders, portfolios, watchlists, notifications, priceHistory
- OpenAPI spec: `lib/api-spec/openapi.yaml` (source of truth for all API contracts)
- Generated API hooks: `lib/api-client-react/src/generated/api.ts`
- API routes: `artifacts/api-server/src/routes/`
- Frontend pages: `artifacts/tradex-pro/src/pages/`
- Auth context: `artifacts/tradex-pro/src/contexts/AuthContext.tsx`
- Layout: `artifacts/tradex-pro/src/components/layout/`
- Theme/CSS: `artifacts/tradex-pro/src/index.css` (HSL CSS variables, dark + light)
- Formatting utils: `artifacts/tradex-pro/src/lib/format.ts`

## Architecture decisions

- **Contract-first API**: OpenAPI spec → Orval codegen → typed React Query hooks. Never write fetch calls manually.
- **JWT in localStorage**: Token stored as `tradex_token`, user as `tradex_user`. `setAuthTokenGetter` wires bearer token into all API calls automatically.
- **Query hooks vs mutation hooks**: Orval generates query hooks as `export function useXxx` and mutation hooks as `export const useXxx`. Query hooks need `{ query: { queryKey: getXxxQueryKey(...) } }` when passing options.
- **Indian Rupee formatting**: All monetary values formatted via `formatCurrency()` in `src/lib/format.ts` using `Intl.NumberFormat('en-IN', { currency: 'INR' })`.
- **Path-based routing**: Wouter with `base={import.meta.env.BASE_URL}`. All routes are flat (no nested routers).
- **Sidebar layout**: Authenticated pages use `<AppLayout>` which renders `<Sidebar>` + main content. Auth redirect is handled inside AppLayout.

## Product

- **Landing Page**: Hero, live ticker, feature grid, CTAs
- **Auth**: Login + Register with split-panel design, JWT tokens
- **Dashboard**: Market sentiment banner, portfolio stats, top gainers/losers, watchlist preview, recent trades
- **Market**: Live stock table with search + sector filter, trending stocks strip, market overview
- **Stock Detail**: Area chart (6 periods), key stats, buy/sell order panel (market/limit)
- **Portfolio**: Performance chart (invested vs value), sector pie chart, holdings table with P&L
- **Orders**: Full order history with status/type filters, cancel pending orders
- **Wallet**: Balance card, deposit/withdraw with quick amounts, transaction history
- **Watchlist**: Search + add stocks, manage watchlist with live prices
- **Notifications**: Mark read/all read, color-coded by type
- **Profile**: Edit name/phone, account stats
- **Admin**: Stats overview, user management (enable/disable), all orders view

## User preferences

- Indian Rupee (₹) formatting throughout
- Deep navy dark theme as primary aesthetic
- Zerodha-inspired professional trading UI

## Gotchas

- `pnpm --filter @workspace/api-spec run codegen` must be re-run after any OpenAPI spec change
- Orval query hook options require `queryKey` when passing partial `query` options: `{ query: { enabled: !!x, queryKey: getXxxQueryKey(x) } }`
- `ListOrdersStatus` and `ListOrdersType` are const enums — use them for typed filter values
- Admin routes require `role === 'ADMIN'` — set in DB or use the seed admin account
- Do NOT run `pnpm dev` at workspace root; use workflow restarts instead

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
