# Earth Field decisions

## 2026-12-12 — Textured, physically lit globe

The flat continent polygons are replaced by real imagery: NASA Blue Marble Next Generation (day) and VIIRS Black Marble 2016 city lights, fetched once from NASA GIBS WMS and preprocessed into `assets/earth-day.jpg` (2048×1024, ocean recoloured to a deep blue) and `assets/earth-data.png` (R = city lights keyed as red − 0.6 × blue of the Black Marble, G = ocean mask), embedded like the icons. No clouds: a static cloud layer would look live and isn't.

- Each globe pixel is ray-traced against the same camera as `project()` (eye at z = 12) and mapped back to latitude/longitude through the GSM frame and GMST, so the terminator and night side are exact for the moment shown. Lighting: Lambert-ish day, soft twilight band, city lights on the night side, ocean sun glint, blue limb haze.
- Aurora (OVATION or the Kp oval) is rasterised to a 1° geographic grid and drawn as surface emission plus limb curtains: green at about 0.004–0.05 Rᴇ above the limb, red above when strong (real altitudes ~100–300 km, exaggerated about 2×). The ionosphere layer is a violet limb glow scaled by TEC, as before.
- The globe image is cached and only re-rendered when the camera, size, readings or the half-minute change (about 16 ms at 2× DPR); it renders at lower resolution while dragging. The old flat drawing remains as the fallback until the textures load.

## 2026-11-16 — Live imagery gallery, loaded directly from providers

"Watch it live" shows seven feeds in Sun-to-Earth order: GOES-19 SUVI 195/304 Å, SDO HMI continuum, SOHO LASCO C3/C2, WSA–Enlil (model), OVATION north/south maps (model), GOES-19 GeoColor full disk and NASA EPIC. Each card is labelled Observed or Model, with instrument, frame time and credit. All are public NOAA/NASA/ESA products used with credit.

- `/api/imagery` returns only a manifest of timestamped frame URLs: SWPC `products/animations/*.json` (24 h of frames), the EPIC `api/natural` list and a HEAD for GOES Last-Modified, cached 4 min (EPIC 30 min). The browser loads images straight from the providers; the Toughbook does not proxy image bytes.
- Frame time comes from SWPC `time_tag` or the file name; files that are not images and malformed EPIC IDs are rejected, so only provider-built URLs are emitted.
- Live shows the latest frame (Enlil: the frame nearest now). In replay each card shows the newest frame at or before the cursor, within a per-feed tolerance (15 min to 3 h); otherwise it says there is no image for that moment. Updates are throttled to about one per 1.2 s, and each image swaps only after its preload completes.
- Loops are on demand only and subsampled (SUVI frames are about 700 KB each, so 12 frames over 6 h).

## 2026-11-16 — Diorama driven by physical models

The scene was hand-tuned decoration; it is now built from published models fed by the readings, in `worker/model.js` (pure functions, unit-tested, shipped to the browser via `toString()` like `history.js`).

- Geometry is real for the moment shown: low-precision solar and lunar ephemerides, GMST Earth rotation, and the IGRF-14 (2025) geomagnetic north pole at 80.85° N, 72.68° W define the GSM frame. Continents, the day/night terminator, the observer and GOES-19 (75.2° W, geostationary) sit where they are. Scene axes: x = −X_GSM (Sun left), y = Z_GSM, z = Y_GSM (dusk, toward the viewer).
- Magnetopause: Shue et al. (1998) from live dynamic pressure and Bz. Without wind data it falls back to 2 nPa and Bz 0 and says so. Bow shock: a conic with its nose at 1.3 × the standoff (typical high-Mach ratio, e = 0.9).
- Field lines: dipole L-shells, compressed on the dayside to fit inside the magnetopause, stretched tailward at night, and omitted where they would cross the dayside boundary. Open polar-cap lines increase with southward Bz. The observer's own L-shell is drawn.
- Energy input: the Newell et al. (2007) coupling function, relative. Clock angle is approximated from Bz/Bt because By is not ingested.
- Aurora: live mode uses NOAA OVATION (new `/api/aurora`, compacted to cells ≥ 4%, 5-minute upstream cache) with brightness proportional to the model value. Replay has no OVATION history and uses a Kp oval (equatorward edge 66.5° − 2.04 Kp magnetic latitude at midnight). The panel names the source in use.
- One logarithmic radial scale (1 + 0.7 ln r Rᴇ) for every distance, with 10 and 100 Rᴇ rings drawn. Particle streams and field-line paths remain illustrative; the Sun is drawn at the frame edge because it lies beyond the scale.

## 2026-11-15 — Plain-language interpretation layer

The page leads with a live sentence ("Space weather is quiet.") and a summary generated from the readings, followed by the 18 readings grouped in the order the Sun's influence travels: Sun, solar wind, magnetosphere, local sky, cosmic rays. Interpretation stays per-measurement; there is still no combined score.

- The headline word and the R/S/G chips use NOAA's published scales only: R from GOES X-ray flux (M1 = R1 … X20 = R5), S from ≥10 MeV protons (10 pfu = S1, decades upward), G from Kp (5 = G1 … 9 = G5). Flare class (A/B/C/M/X) is derived from the same flux. Kp 3/4 and Dst ≤ −30/−50 nT add "unsettled"/"active" below storm level.
- Per-card badges use NOAA thresholds where they exist (electron alert at 1,000), standard storm classes for Dst, and widely used descriptive bands for wind speed, density, Bt, Bz and F10.7. Ionosphere, ground field and GOES field get no badge where no accepted band exists.
- Badges and sentences are computed in the browser from the same readings shown, so replay produces past-tense text for the selected moment and missing inputs simply drop their clause.

## 2026-11-15 — Self-hosted Node container is production

Earth Field is its own repository (https://github.com/sardistic/earthfield) and production is https://earthfield.sardistic.com, a container built from `Dockerfile`. `server.mjs` adapts Node's HTTP server to the unchanged Worker module (`worker/main.js`), so the Worker code stays portable and the `dist/` Worker build remains available but is not what production runs. Under Node there is no `caches.default`; the existing optional-cache fallback and in-memory TTL cache apply. Still no database, credentials or scheduler; the container is stateless and read-only. Script tags carry `data-cfasync="false"` because the zone's script rewriting must not touch them.

## 2026-11-14 — Scientific metrics with explicit geographic and historical scope

Standalone dependency-free Cloudflare Worker Site, defaulting to Greenville, North Carolina (35.6127, -77.3664). Official feeds are fetched server-side and cached by source cadence. Failures are isolated and observation timestamps govern freshness. No combined radiation dose or safety score is synthesized.

Current readings, historical arithmetic means/ranges, trends and source age retain their own units. F10.7 uses its published 90-day reference. GloTEC retains the provider 30-day median and sparse historical snapshots with coverage quality. Current-only D-RAP has no invented baseline. Current estimated Kp is distinguished from three-hour history.

Nearest operational USGS observatory and model grid centers are selected by coordinates; distances are displayed. Newark and Oulu neutron monitors are named reference stations, not measurements at the chosen address. Global/orbital data do not change geographically. User-initiated geolocation and manually selected coordinates are saved only in browser local storage.

No database, external account credentials, or unattended ingestion. History comes from provider feeds. Cosmic-ray data are noncommercial and credited to station owners and NMDB.

## 2026-11-14 — Hosted cache access is optional

Sites dispatch can deny access to `caches.default`, including throwing when the property is accessed. Cache lookup failures must also fall back to direct provider fetches, and cache writes must never affect successful readings. Retain the bounded in-memory TTL cache and in-flight request coalescing. Regression tests cover denied default-cache access, reads and writes. Verify provider responses on the deployed Site using supported service access rather than relying solely on local tests and deployment status.

## 2026-11-14 — Data-driven Earth diorama and recorded playback

Replace the small text table and marketing copy with a large interactive canvas diorama, readable metric cards and a unified play/pause/scrub timeline. Keep expanded source descriptions behind reading details and a collapsed notes section. Native canvas projection avoids external graphics dependencies; drawing geometry, particle paths and layer extents are illustrative and exaggerated, not a physical reconstruction. Solar wind, Bz, density, F10.7, electron flux, cosmic-ray intensity, TEC and Kp drive selected visual properties. Missing or stale live inputs cannot drive their visual effect.

Day/week/month/year/decade playback uses recorded observations: NASA OMNIWeb daily data, NOAA HAPI solar-wind archives and Oulu corrected neutron counts, supplemented by recent existing feeds. Query history on demand; no database or scheduler is needed. NASA publication lag and per-variable missing sentinels are respected; NOAA quality-zero samples are used. Hourly/daily source cadence is retained with each point. Binary-search sampling never looks forward or fills beyond a source interval. Unavailable local/orbital history stays blank instead of reusing current readings. Daily averages are labeled and cannot represent individual flares.

Period statistics aggregate equal time bins and prefer the finest available cadence within a bin. This prevents dense recent samples from dominating older daily history. Long replay averages/ranges only describe available records; they do not imply complete source coverage. The selected observation point still controls nearby live USGS and GloTEC sources, while named archived cosmic-ray/global sources retain their identity.
