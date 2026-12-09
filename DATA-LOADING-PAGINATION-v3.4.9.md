# v3.4.9 — Complete data loading and ride-history pagination

## Changes
- Replaced the single large Supabase read per table with ordered 1,000-row range requests that continue until the table is exhausted. This avoids the common Supabase/PostgREST 1,000-row response cap truncating application data.
- Because the app's shared `data` state now receives every batch, existing dashboard, payroll, settlement, and report calculations operate on the complete locally loaded dataset rather than only the first response batch.
- Added 100-row client-side pagination to Ride History. Month/date/search filters reset the page; CSV export and the displayed fare summary continue to use the complete filtered result set, not just the visible page.

## Important
- This patch does not add database-side aggregate RPCs. Financial totals are still calculated in the frontend, but from all fetched rows.
- The current implementation still loads the full dataset into browser memory. If the fleet grows substantially, the next scalability step should be database-side aggregate functions and server-side filtered pagination.
- Run `npm ci` and `npm run build`, then test against the live Supabase project before deploying.
