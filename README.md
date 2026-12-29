# GMAO Pro

Maintenance software for factories: the machine warns, the work order opens, the repair is recorded.

<img src=".github/assets/poster.svg" width="100%" alt="GMAO Pro. Maintenance software for factories: the machine warns, the work order opens, the repair is recorded. Each machine has its record, its sensors and its limits. When a reading passes a limit, the machine turns to warning or critical. A work order follows the repair, with parts and hours.">

## How it works

1. Each machine has its record, its sensors and its limits.
2. When a reading passes a limit, the machine turns to warning or critical.
3. A work order follows the repair, with parts and hours.

## What is inside

- Machines, sites and preventive maintenance
- Work orders, checklists, spare parts and suppliers
- Sensor screen, alerts, technician figures

## Good to know

A demo. Sensor readings are sample data, not a live factory.

## Run it

```bash
npm install
echo DATABASE_URL="file:./dev.db" > .env
npx prisma db push
npm run dev        # http://localhost:3001
```

These commands come from the project files. They have not been tested again for this page.

## Built with

Next.js, Prisma, SQLite, Vitest, Playwright.

---

Made by [Selma Haci](https://github.com/selmahacii).
