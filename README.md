# Real Estate Management

A bilingual property marketplace for exploring homes in Egypt and managing listings. Visitors can browse rentals and properties for sale, search by location, inspect listing details, and contact owners. Signed-in owners can publish and manage their properties.

**[Live site](https://real-estate-management-mu.vercel.app/)** · **[Project repository](https://github.com/abdallahedreeso/real-estate-management)**

## Screenshots

Captured from the current UI running locally with public listing data. The desktop screenshots show the home page, listing filters and map, and a property detail page. The mobile screenshot shows the responsive home page.

### Home page

![Desktop home page showing the redesigned hero and navigation](docs/screenshots/home-hero.png)

### Explore listings

![Listing search, filters, property cards, and map](docs/screenshots/explore-listings.png)

### Property details

![Property detail page with a listing photo, address, and price](docs/screenshots/property-details.png)

<details>
<summary>Mobile home page</summary>

![Responsive mobile home page](docs/screenshots/home-mobile.png)

</details>

## Features

- **Discover properties:** Browse rentals and sales with property type, price, city, address, and nearby location filters. Explore results in a list and on a map.
- **Inspect listings:** Open a property page for photos, location, price, details, and sharing options.
- **Manage properties:** Authenticated owners can create, edit, and view their listings.
- **Connect with owners:** Signed-in users can save favorites and start property conversations, with message notifications.
- **Use the app your way:** English and Arabic interfaces, right-to-left layout, dark mode, responsive screens, and installable PWA support.
- **Prepare protected sales:** Sale listings support authority evidence review, versioned buyer and seller terms, private deal documents, case timelines, disputes, and a staff review queue. The closing flow includes a clearly labeled **simulation** for training. Real payments, funding instructions, and payouts are disabled. See [Sale operations](SALE_OPERATIONS.md).

Sale listings require staff approval before becoming public. Staff access is provisioned through database administration. The review queue is at `/SalesReview`, and participants can access their deals at `/Deals`.

## Tech stack

| Area | Technology |
| --- | --- |
| Frontend | React 18, Vite, React Router |
| UI | Ant Design, Tailwind CSS, Lucide icons |
| Data and storage | Supabase, Zustand |
| Authentication | Clerk |
| Maps | Leaflet and React Leaflet |
| Localization | i18next and react-i18next |
| Testing | Vitest and Playwright |
| Hosting | Vercel |

## Run locally

Use Node.js 20 and npm, a Clerk application, and a Supabase project with the application schema and migrations applied. The frontend uses Clerk for authentication and Supabase for data and storage.

1. Install dependencies:

   ```bash
   npm ci
   ```

2. Copy `.env.example` to `.env` and fill in the client configuration:

   On PowerShell, copy the example with `Copy-Item .env.example .env`. Set:

   ```dotenv
   VITE_CLERK_PUBLISHABLE_KEY=...
   VITE_SUPABASE_URL=...
   VITE_SUPABASE_ANON_KEY=...
   ```

   Use the Clerk publishable key and the Supabase anonymous key, never server-side secret keys. The app shows a configuration screen when a required value is missing. The optional `VITE_PROTECTED_SALES_ENABLED=false` setting hides the protected sales UI for an emergency rollback.

   The Supabase client requests a Clerk token using the `supabase` JWT template. Configure the template and Supabase JWT verification so authenticated requests carry the Clerk user ID in `sub`. Database policies use that ID for ownership and staff access.

3. Start the development server:

   ```bash
   npm run dev
   ```

   Open the local URL printed by Vite, normally `http://localhost:5173`.

The SQL changes in [`supabase/migrations`](supabase/migrations) cover property categories, inquiries, secure images, protected sales, and closing simulation. They assume an existing application schema, including `properties`, and are not a complete initial database setup. Apply them to a compatible Supabase project in timestamp order. For deployment and reviewer access details, use the [sale operations runbook](SALE_OPERATIONS.md).

## Project commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |
| `npm test` | Run Vitest unit and component tests |
| `npm run test:e2e` | Run Playwright browser tests |
| `npm run test:sales-db` | Verify protected sales database behavior in an in-memory PostgreSQL runtime |

Install Playwright browsers with `npx playwright install` before running end-to-end tests. Playwright starts the Vite server automatically and uses your local configuration.

### Supabase integration tests

The [sales integration workflow](.github/workflows/sales-integration.yml) also exercises Auth, Storage, PostgREST, and row-level security against a disposable local Supabase project. To run it locally, install Docker and the Supabase CLI, then use PowerShell from the repository root.

```powershell
npm ci --prefix integration
Copy-Item supabase/migrations/20260924*.sql integration/supabase/migrations/
supabase --workdir integration start
node integration/test-sales-api.mjs
supabase --workdir integration stop --no-backup
```

This test uses the baseline in `integration/supabase/migrations` and synthetic accounts. The workflow pins Supabase CLI version `2.117.0`.

## Project structure

| Path | Purpose |
| --- | --- |
| `src/` | React pages, components, state, localization, and sales UI |
| `api/` | Listing share previews and disabled payment provider boundary |
| `supabase/migrations/` | Application database changes and access policies |
| `integration/` | Disposable Supabase integration environment |
| `tests/` | Playwright browser tests |
| `scripts/` | Database verification and link preview generation |
| `.github/workflows/` | Build and integration automation |

## Deployment and sharing

The project includes [Vercel routing](vercel.json) and a listing-specific preview endpoint for shared `/property/:id` links. Set the same required `VITE_` variables in the deployment environment. `SITE_URL` is optional when deploying outside the configured Vercel production domain; it supplies the public origin for social metadata. The homepage preview image can be regenerated with `node scripts/generate-link-preview.mjs`.

## Team

- Abdallah Edrees — team lead
- Shahd AlSayed
- Emad Mostafa
- Yousef Halawa
- Rana Amr

Built by **Component Crafterz**. Additional project materials: [presentation](https://docs.google.com/presentation/d/18HFNo-JX4dboGwW9HEB05ByOMCMeOB_D/edit) and [proposal](https://docs.google.com/document/d/1vuSesYbvglFRYP84SxC5njGoCeFObM9x/edit).
