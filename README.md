# Bank Management Dashboard (Demo)

A bank management dashboard demo built with Next.js, featuring customer management, account verification, document handling, and reporting tools — all powered by mock data, so it runs with no backend setup.

## Features

- **Dashboard** overview with charts (Recharts)
- **Customers** management view
- **Verification** workflow page
- **Documents**, **History**, and **Search** pages
- **PDF tools** and **Excel tools** utility pages
- **Admin** and **Settings** pages
- Data layer in `src/lib/mock-data.ts` — swap it out for real API calls to go live

## Tech stack

Next.js 14 (App Router) · React 18 · TypeScript · Tailwind CSS 3 · Recharts · Lucide icons

## Getting started

```bash
npm install
npm run dev        # http://localhost:3000
```

Other scripts: `npm run build`, `npm start`, `npm run lint`.

## Project structure

```
src/
  app/
    page.tsx              Landing page
    (dashboard)/          Dashboard section (layout + pages)
      dashboard/  customers/  documents/  history/
      search/  verification/  pdf-tools/  excel-tools/
      admin/  settings/
  lib/
    mock-data.ts          Demo data (replace with API calls)
    utils.ts              Shared helpers
```

## License

Private demo project — all rights reserved.
