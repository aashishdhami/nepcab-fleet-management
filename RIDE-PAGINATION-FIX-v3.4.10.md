# NepCab Fleet Management v3.4.10 — Ride table pagination fix

## Fix
The Rides history table now renders `visibleRideRows` (the 100-row slice for the selected page) instead of rendering the full filtered `rows` array.

## Preserved behaviour
- Filtering and search are applied before pagination.
- Page count is calculated from all matching rides.
- The matching-record count and total agreed fares continue to use the complete filtered dataset.
- CSV export continues to use all matching rows, not only the current page.
- Changing month, search, or date range resets the current page to page 1.

## Expected result
With 1,130 matching rides and a page size of 100, page 6 displays only rows 501–600, while the footer still reports 1,130 matching rides and the full filtered fare total.
