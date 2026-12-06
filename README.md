# Dashboard

An admin dashboard built with the Next.js App Router: authentication with protected routes, data fetched from a public demo API, reusable CRUD screens for users and orders, charts, and a small in-house UI kit.

**Live demo:** https://dashboard-ten-eosin-95.vercel.app/

Demo credentials are shown on the login page (username `gouda`, password `goudapass`). You can also register your own account from the register page.

## Features

- **Authentication** - sign in and register, session kept in Redux and persisted to `localStorage` and synced across tabs.
- **Protected routes** - `AuthGuard` wraps every dashboard route, re-validates the stored token with the API, and signs the user out on `401` / `403`.
- **Overview** - stat cards (revenue, orders, average order value, delivery rate), recent orders table and a daily revenue chart.
- **Analytics** - daily revenue, status breakdown, top products and top customers, all computed from the loaded orders.
- **Orders** - paginated table with add, edit and delete, form validation and live stats.
- **Users** - paginated list with add, edit and delete, plus a user detail page at `/users/[id]`.
- **Reusable CRUD** - one `ResourceManager` + `EntityForm` pair builds a paginated table, add/edit modal, delete confirmation and validation from a column list and a field config. Users and orders both use it.
- **UI kit** - own components in `src/components/customizeComponents` (Button, Card, DataTable, Modal, Field, Select, Pagination, Badge, Avatar, charts and more), light/dark theme with no flash on load, responsive sidebar shell, toast notifications and a notification bell that keeps toast history.
- **Developer notes** - `/dev` lists what is implemented and what is not.

## Tech stack

- Next.js 16 (App Router, route groups) and React 19
- TypeScript
- Tailwind CSS 4
- Redux Toolkit and react-redux for the auth session
- sonner for toast notifications

## Getting started

```bash
git clone https://github.com/Gouda95M/dashboard.git
cd dashboard
npm install
npm run dev
```

Open http://localhost:3000 - you will be redirected to the login page.

Optional: the API base URL comes from `NEXT_PUBLIC_API_URL`. If it is not set, the app falls back to `https://dummyjson.com`.

```bash
# .env.local
NEXT_PUBLIC_API_URL=https://dummyjson.com
```

Other scripts:

```bash
npm run build   # production build
npm start       # run the production build
npm run lint    # eslint
```

## Project structure

```
src/
  app/
    (dashboard)/        protected route group: overview, analytics, orders, users, users/[id]
    login/              sign in page
    register/           register page
    dev/                developer notes
    layout.tsx          root layout, fonts, Redux provider, toaster
  components/
    auth/               AuthGuard, LoginForm, RegisterForm
    crud/               ResourceManager, EntityForm, field types
    customizeComponents/  the UI kit
    charts/             BarChart
    layout/             DashboardShell, Sidebar, PageHeader, ThemeToggle
    *.tsx               page content: OverviewContent, AnalyticsContent, OrdersManager,
                        OrdersTable, UsersManager, UserDetails, StatGrid, StoreProvider
  hooks/                useRequester, useErrorHandler, useOrders
  lib/                  api (requester, endpoints, types), auth, orders, users, theme
  store/                Redux store, authSlice, typed hooks
```

## Data source and limitations

The app has no backend of its own. Authentication uses the DummyJSON demo API and users and orders come from a public fake store API, so the data is sample data.

- Add, edit and delete on orders and users update local state only; they reset when the page reloads.
- Registration is simulated: the account is saved in this browser so you can sign in with it, and it is not stored anywhere else.
- The orders API only holds 20 orders from a single month, so there are no month-over-month trends.
- The header search box and the Export report button are not wired up yet, and there are no automated tests.
