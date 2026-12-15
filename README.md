# SF Microclimates — TRMNL recipe

San Francisco weather, neighborhood by neighborhood. Live temperatures
for 10 SF neighborhoods on a map of the city, with a Warmest to Coldest
ranking. Data from Open-Meteo (HRRR model, 3 km grid).

**Install it:** https://trmnl.com/recipes/san-francisco-microclimates-560759

Set the playlist item to **4 Grays** for the best look.

## Settings

- **Temperature Unit** — Fahrenheit or Celsius, for all temperatures on
  the map and in the ranking.

## How it works

- The four `.liquid` templates are the four TRMNL layouts (full,
  half-horizontal, half-vertical, quadrant). The ranking is computed in
  the templates from the polled data.
- TRMNL polls the Cloudflare Worker for data instead of Open-Meteo
  directly, because TRMNL's shared origin kept getting rate-limited
  (429) by Open-Meteo. The Worker fetches Open-Meteo once and caches it
  for 10 minutes, serving both the map image and the ranking data:
  - Map image: `https://sf-microclimates-map.250degrees.workers.dev/map?temp_unit=fahrenheit`
  - Ranking data (raw Open-Meteo array, verbatim):
    `https://sf-microclimates-map.250degrees.workers.dev/data?temp_unit=fahrenheit`
- If polling returns no data, the plugin shows "Weather data
  unavailable — check back at the next refresh." instead of a blank
  ranking.
- In the half-horizontal layout on a portrait (X) screen, the map is
  hidden and the ranking takes the full width — the map is too small
  to read there. The map is shown in every other layout and orientation.

## Files

- `full.liquid`, `half_horizontal.liquid`, `half_vertical.liquid`,
  `quadrant.liquid` — the four layouts.
- `settings.yml` — plugin settings, including the polling URL and the
  `temp_unit` custom field.

Note: the `.liquid` files carry a `__BASE_MAP_DATA_URI__` token where
the base-map image goes. The deploy script replaces it with the base
map (an 8 KB PNG) at deploy time, so the image itself is not in this
repo.

## Feedback

Found a bug or have an idea? Open an issue here on GitHub.
