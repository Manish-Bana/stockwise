# Stockwise

Stockwise is a smart inventory tracker designed for small businesses. It gives each business its own secure workspace to record products, track every stock movement, spot risk early, and export a ready-to-share inventory report.

## What it does

- Creates a protected business workspace with account registration and sign-in.
- Stores products with SKU, category, supplier, stock count, unit price, reorder point, notes, and optional expiry date.
- Keeps an audit trail for every item created, stock adjustment, manual count change, and archive action.
- Calculates live stock value, low-stock alerts, stockouts, expiry risks, category mix, and recommended reorder quantities.
- Exports the full inventory as a CSV report.
- Keeps each user's inventory isolated from every other account.

## Run it locally

1. Install [Node.js 20 or later](https://nodejs.org/).
2. In this folder, run `npm start`.
3. Visit `http://localhost:3000`.
4. Create an account and add your first product.

No packages, database server, or paid service are required to run the project locally. Data is saved in `backend/data/inventory-db.json`, which is created automatically and intentionally excluded from Git.

## Make the site public

The included Docker setup is ready for Railway or another Docker-compatible host. Follow the complete [deployment guide](DEPLOYMENT.md) to create a public URL and connect a custom domain.

For real customer use at larger scale, replace the local JSON file with PostgreSQL and move session tokens to secure, HTTP-only cookies. The current version is intentionally self-contained so it can be demonstrated without cloud credentials.

## Internship demo script

1. Start on the Overview page and explain the live value, product count, and risk cards.
2. Add three products, including one with a reorder point and one with an expiry date.
3. Open **Smart insights** to show the automatically calculated reorder suggestion and expiry watch.
4. Adjust stock from the Inventory page and open **Activity** to show the traceable audit entry.
5. Export the CSV report to show a practical business output.

## Design and engineering choices

| Area | Choice | Why it matters |
| --- | --- | --- |
| Authentication | Salted `scrypt` password hashes and signed 7-day bearer tokens | Passwords are never saved in plain text; private routes require a valid session. |
| Data access | Every inventory and movement record is scoped to its owner | One business cannot view another business's stock. |
| Inventory intelligence | Reorder threshold, 30-day expiry watch, and three-times-threshold reorder recommendation | Turns simple counts into useful day-to-day decisions. |
| Auditability | Stock additions, removals, manual count edits, and archives create activity records | Supports accountability and easier stock reconciliation. |
| Deployment | One Node service plus a persistent data folder | Keeps the project easy to demonstrate and straightforward to host. |

## Project structure

```text
backend/
  config/              Environment and filesystem paths
  controllers/         Authentication and inventory request handlers
  middleware/          Route protection
  models/              JSON database persistence
  routes/              API route matching
  services/            Authentication, inventory rules, and static file delivery
  utils/               HTTP helpers and input validation
  server.js            Small HTTP server entry point
backend/data/          Runtime data store (generated automatically; not committed)
frontend/
  src/api/             Browser API client and report download
  src/components/      Auth screen, navbar/sidebar, topbar, modals, and feedback UI
  src/config/          Shared view labels and constants
  src/services/        Client-side session and application state
  src/utils/           Escaping and formatting helpers
  src/views/           Overview, inventory, insights, and activity pages
  styles/              CSS entry point, design tokens, and application styles
  index.html           Application shell and search-friendly metadata
Dockerfile             Public-hosting container configuration
.env.example           Environment variables for a persistent public deployment
```
