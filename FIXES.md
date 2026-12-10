# Revenue dashboard fixes

## What I fixed

1. The dashboard wasn't reading the database. The DB pool read settings that don't exist (`supabase_db_*`), used `QueuePool` (which doesn't work with an async engine), and `greenlet` wasn't installed. Any error was caught and replaced with hard-coded mock totals. It now uses `DATABASE_URL`, connects once, and errors show up as errors.
2. Ocean saw another company's revenue. The cache key was `revenue:{property_id}`, and both companies have a `prop-001`. The key is now `revenue:v2:{tenant}:{property}:{year}:{month}`. Unknown users no longer fall back to Sunset's tenant.
3. Sunset's March total was wrong. There was no month filter. The month now starts and ends in each property's own time zone, so a booking at 23:30 UTC on 29 Feb counts as 1 March in Paris.
4. Totals were a few cents off. The backend turned the total into a float and React rounded it again. It's now Decimal end to end, rounded once to 2 decimals and sent as a string.

## How I checked

Sunset, Beach House Alpha, March 2024: 2,250.00 from 4 bookings (was 1,000.00 from 3). Ocean, same property ID: 0.00. Both match a `SELECT SUM` on the database.

## Not fixed

- Totals assume USD. With mixed currencies it should show one total per currency.
- The property list in the dashboard is hard-coded for both companies. It should come from the logged-in tenant.
- The "12%" trend badge is hard-coded.
- `pyproject.toml` and `uv.lock` don't list `asyncpg` or `sqlalchemy[asyncio]` yet. Docker uses `requirements.txt`, which does.
