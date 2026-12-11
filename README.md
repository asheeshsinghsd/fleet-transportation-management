
---

> **FleetFusion** is a next-gen SaaS platform for trucking companies to manage vehicles, drivers,
> loads, compliance, and analytics. Built with the latest Next.js, React Server Components, Prisma
> ORM, and Neon Postgres. 🚀

---

## ✨ Features

- **🚦 Dispatch Board:** Drag-and-drop load assignment, real-time status, and notifications
- **🚚 Vehicle Management:** Maintenance, inspections, compliance docs, and analytics
- **🧑‍✈️ Driver Management:** Licensing, HOS, performance, and alerts
- **🛡️ Compliance:** Central dashboard, document uploads, and automated reminders
- **⛽ IFTA Reporting:** Automated miles/fuel, tax calculation, and export
- **📊 Analytics:** Real-time dashboards for performance, utilization, and finance
- **🔐 Role-Based Access:** Admin, Dispatcher, Driver, Compliance, Account Manager
- **🏢 Multi-Tenancy:** Company-level data isolation and org-based access
- **🌗 Modern UI:** Responsive, accessible, dark/light mode, mobile-friendly

---

## 🛠️ Tech Stack

- **Frontend:** Next.js 15 (App Router), React 19 (Server Components), Tailwind CSS 4
- **Backend:** Node.js/Edge, React Server Actions, Next.js API Routes
- **Database:** PostgreSQL (Neon), Prisma ORM
- **Auth:** Clerk (org-based, RBAC)
- **Storage:** Vercel Blob Storage
- **Monitoring:** Vercel Analytics
- **Testing:** Vitest, React Testing Library, Playwright
- **Coverage:** Codecov reports via GitHub Actions

---

## 🚀 Getting Started

### Prerequisites

- Node.js 20+
- pnpm 8+
- Neon.tech Postgres or compatible
- Clerk account

### Quickstart

```bash
git clone 
pnpm install
cp .env.example .env.local # Edit with your DATABASE_URL and DIRECT_URL
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000)

### Running Tests

Install project dependencies before running tests:

```bash
pnpm install
pnpm test
```

### Project Structure (App Router)

```
src/
  app/
    (marketing)/              # Public landing page
    sign-in/, sign-up/         # Clerk authentication pages
    (tenant)/[orgId]/          # Tenant workspace with domain routes
      dispatch/                # Load board placeholder
      vehicles/                # Fleet readiness placeholder
      drivers/                 # Driver roster placeholder
      compliance/              # Document vault placeholder
      ifta/                    # Fuel + miles placeholder
      analytics/               # Reporting placeholder
      settings/                # Org + subscription placeholder
    api/health, api/ready/     # Health and readiness probes
  shared/                      # UI primitives, utils, hooks
  domains/                     # Domain modules (to be filled in)
```

### PDF Storage Provider

Generated PDF reports are uploaded via a configurable provider.
Set `STORAGE_PROVIDER` to `filesystem` (default) or `s3`.
For S3, also define `S3_BUCKET`, `S3_REGION`, `S3_PUBLIC_URL`,
`AWS_ACCESS_KEY_ID`, and `AWS_SECRET_ACCESS_KEY`.
Local storage writes to the path defined in `config/pdf.ts`.

## Feature Flags

FleetFusion supports runtime toggles via environment variables. See [docs/feature-flags.md](./docs/feature-flags.md) for details.

---

### Linting & Formatting

Run `pnpm lint` and `pnpm format:check` to check code quality and formatting. Use `pnpm format` to apply Prettier formatting, and `pnpm type-check` to generate framework and Prisma types before running the TypeScript checker.

---

## 📝 License

MIT License. See [LICENSE](LICENSE) for details.

---

<p align="center">
  <b>FleetFusion – The Future of Fleet Management SaaS 🚚✨</b>
</p>

<!-- End of README -->
