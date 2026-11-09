# Collection

How `kaomojo collect` finds new sightings without re-reading every transcript.

## Scan cache

Each run records every transcript's size and mtime and skips files that match the last scan. The cache is saved right after the scan, before any upload, so a failing server never forces a full re-read of the history.

## Pending queue

Sightings found but not yet accepted wait in `<state>-pending.json`. Each run sends the queue plus new sightings and drops entries once they are sent.

Before 4.20.0 the cache was saved only after a fully successful upload; while the server returned 503 (Nov 5–9, 2026) every five-minute run re-read all changed transcripts, about 35 MB/s on the jessald app box.
