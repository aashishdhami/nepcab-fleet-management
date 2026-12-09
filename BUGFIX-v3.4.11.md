# v3.4.11 — Owners white-screen regression fix

## Root cause
The v3.4.10 ride pagination change accidentally changed the shared `Master` component table to render `visibleRideRows`. That variable is scoped to the Rides component and is undefined in the Owners/Drivers master-data component, causing a runtime ReferenceError and a blank screen when opening Owners.

## Fix
Restored `rows.map(...)` in the shared Master table. Kept `visibleRideRows.map(...)` only in Ride History, where the 100-row page slice is defined.

## Scope
No database schema or data changes. No financial calculation changes. This is a frontend rendering regression fix.
