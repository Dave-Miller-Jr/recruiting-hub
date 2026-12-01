# Air Methods Recruiting Hub

A phone-first website for the recruiting team, built from the public Air Methods careers portal and refreshed
every morning. It answers the questions recruiters get all day, at career events and on phone screens: what's open,
where, and what's the closest base hiring for this role?

**Live site:** https://dave-miller-jr.github.io/recruiting-hub/

It's an unofficial quick reference. The careers portal is always the official version, and only public job data
belongs here.

## What it does

### Job boards
- **Four separate boards:** Maintenance (mechanic, AMT, avionics and quality), Pilots (helicopter and fixed wing),
  Flight nurses and Flight paramedics.
- **Grouped by state, then city,** with a row of state buttons to jump straight to a state. Regional, float and
  home-based roles get their own section.
- **Filters:** all roles, the board's own role types (Mechanic / AMT or Quality, Helicopter or Fixed wing),
  roles with a bonus or stipend, and new roles. Each filter shows its count, and the board remembers your last pick.
- **Details pulled from each posting,** exactly as the posting words them: sign-on bonuses, stipends, hourly pay
  ranges, temporary positions, Blue Hawaiian roles, Part 135 or 145, the aircraft named, and VFR or IFR for pilots.
- **"New" tag** for 5 days after a role first appears.
- **Recent changes:** roles added in the last 5 days and roles closed in the last 14 days, with dates.
- Every role links straight to its posting on the careers portal to read and apply.

### Openings map
- One numbered dot per city with openings (the number is how many roles are open there). Tap a dot to see the roles,
  the aircraft named in that city's postings, and rotor or fixed wing and VFR or IFR where a pilot posting states them.
- Switch between the Maintenance, Pilots, Flight nurses, Flight paramedics and All bases maps. Each map has its own
  link (for example `map.html?b=pilots`), so you can send someone straight to it.
- Filter by aircraft named in postings and by base type (rotor wing, fixed wing, VFR, IFR).
- The six maintenance regions are shaded, with a legend, and the shading fades as you zoom in.
- Quick buttons jump to the Lower 48, Alaska or Hawaii.
- Roles that can't be pinned to a city (regional, float and home-based) are listed under the map, never guessed.

### All bases map
- Every Air Methods base location, hiring or not, with the aircraft assigned to each and whether it's rotor or fixed
  wing. Maintenance facilities are marked.
- Filter by aircraft type or by rotor or fixed wing.
- Only base name, state and aircraft are published. No street addresses, headcounts or people.

### City living guides
- For base cities with openings, a "View living in [city]" panel on the map with tabs for Family, Outdoors, Food and
  nightlife, Sports and game day, Cost of living and housing, Climate and seasons, Veteran friendly, and Getting around.
- Each guide lists its sources and the month it was checked. A city with no guide yet simply shows none, and
  `data/guides-needed.txt` lists the cities still waiting for one.

### Closest base lookup
- Pick a role (mechanic and quality, pilot, flight nurse or flight paramedic), a state and a city, and see the nearest
  base hiring for that role today, plus the next four closest, with their open roles and straight-line miles.
- City names auto-complete as you type, and common spellings work (St. or Saint, Ft. or Fort, Mt. or Mount). If a city
  isn't found, it suggests close matches.
- Remembers your last search, and a search can be shared as a link (`closest.html?role=pilot&st=PA&city=Pittsburgh`).
- City centers come from ZIP code data stored with the site, so the lookup calls no outside service.

### Contact a recruiter
- Pick a team (Maintenance, Pilots or Clinicians), then a recruiter, to pull up their business card QR code. Scan it
  with a phone camera to save the card. Each recruiter can show a focus line with the regions they cover.

### HEMS base map
- An embedded map of every helicopter air medical base in the country, all operators, colored by operator, with the
  aircraft at each base. It's an outside reference created and maintained by Adan Moreno on Google My Maps.

### Works like an app
- Installs on a phone's home screen (iPhone and Android) with its own icon, and has a Share button where the phone
  supports it.
- A service worker always loads fresh data first and keeps a saved copy, so pages still open with a weak or no signal.
- Light and dark mode follow the phone's setting. Large tap targets, keyboard focus outlines and reduced motion
  settings are built in.
- Kept out of search engines (`robots.txt` and `noindex`).

## How it works

```
careers portal --> scripts/fetch.py --> data/raw.json --> scripts/build.py --> site/ --> GitHub Pages
                                                                |
                                     data/state-*.json  <-------+  (yesterday's openings, to spot new and closed roles)
```

- `.github/workflows/refresh.yml` runs every morning before 6 AM Central, with a second pass an hour later in case
  the first is delayed or the portal was briefly unreachable. It can also be run by hand from the Actions tab, and it
  runs on any push to `main` that changes the code or templates.
- `scripts/fetch.py` reads every page of the public careers portal into `data/raw.json`. It stops, writing nothing,
  if the portal can't be reached or the pages don't parse.
- `scripts/build.py --date YYYY-MM-DD` (today in US Central) sorts roles onto the four boards, compares with
  `data/state-*.json` to find new and closed roles, and writes every page: the hub home page, the boards, the map, the
  closest base lookup, the city guides file and the per-state city lists. **It stops without writing anything if the
  read looks incomplete** (no roles on a board, or far fewer than the last run), so a broken read never shows up as
  "everything closed."
- The workflow saves the day's state back to the repo, then publishes `site/` to GitHub Pages. If GitHub is slow to
  register the upload, it waits and tries the publish once more.
- Each build stamps the service worker with a fingerprint of the site, so phones pick up the new version.

## What's in the repo

| Path | What it is |
|---|---|
| `site/` | What gets published. `index.html`, `jobs/*.html`, `map.html`, `closest.html`, `guides.json`, `places/` and `sw.js` are generated. |
| `templates/` | The page designs the build fills in. To add a tool, add a page under `site/` and a card in `templates/hub.html`. |
| `scripts/fetch.py`, `scripts/build.py` | The daily read and build (Python standard library, plus curl for the read). |
| `scripts/make_bases.py` | One-time builder for `data/bases.json` from a base location list (name, state and aircraft only). The source list is not kept here. |
| `scripts/make_regions.js` | One-time builder for the maintenance region shapes in `site/vendor/us-regions.json`. |
| `data/state-*.json` | Yesterday's openings per board, used to find new and closed roles. |
| `data/us-places.json`, `data/place-overrides.json` | City centers from ZIP code data, plus fixes for spellings the ZIP data doesn't use. |
| `data/guides/*.txt` | City guides, one `## ST\|City` block each with `key: item ; item` lines. Only researched, source-checked text goes here. |
| `data/recruiters.json` | Teams and recruiter cards for the contact section. QR images live in `site/contacts/`. |
| `site/vendor/` | Leaflet and the US state outlines, stored with the site. |

The map draws on OpenStreetMap tiles when they load, and falls back to the stored state outlines and city names when
they don't. Map dots sit at the city of each posting, not the exact base address.

## Run it yourself

```
python3 scripts/fetch.py
python3 scripts/build.py --date "$(TZ=America/Chicago date +%F)"
```

Then serve the published folder with `python3 -m http.server -d site` and open http://localhost:8000.

## Rules

- Only what the portal lists. Never invent jobs, pay or bonuses.
- Aircraft, VFR or IFR, and rotor or fixed wing appear only where a posting states them.
- A city that can't be matched is listed under the map, never guessed.
- Only public information belongs in this repo.

## Built with

Python, GitHub Actions on a schedule, GitHub Pages, Leaflet, plain HTML, CSS and JavaScript, and a service worker
and web app manifest for the phone install.
