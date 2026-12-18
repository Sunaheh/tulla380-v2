# Tulla380 V2 — split-flap edition

A380 arrivals and departures at Melbourne Airport (Tullamarine), presented
as an old-style split-flap departure board. Live at
https://sunaheh.github.io/tulla380-v2/

The original Tulla380 (https://sunaheh.github.io/tulla380/) is unchanged.
This version reads the same live data feed the original's relay publishes
(`data/live.json` in Sunaheh/tulla380, refreshed about every ten minutes
from community ADS-B receivers via adsb.lol, adsb.fi and adsbdb.com), so
there is only one relay to maintain.

Flap characters flip on load and whenever a flight number or time changes.
Tap a row for live detail, registration, ETA and tracker links. Wind,
runway prediction and spotting locations are below the board.
