# iRacing schedule browser

Builds a single self-contained HTML page from the official iRacing season schedule PDF:
category tabs (Oval, Sports Car, Formula Car, Dirt Oval, Dirt Road, Unranked), a week 1–12 picker,
and a Special Events tab. Two views: **List** (every class on one desktop screen; type scales with window height)
and **Cards** (one licence class at a time, badge buttons / arrows / swipe to change class).
Clicking a series opens a detail panel: this week's race format, cars, session rules and the season calendar.
URL hash carries the state, e.g. `#sports-car/10` or `#sports-car/10/cards/C`.

## Rebuild

    pdftotext -layout ~/Downloads/2027S1.pdf 2027s1.txt
    python3 parse_all.py 2027s1.txt        # -> schedule.json (prints per-category counts and parse problems)
    python3 build_all.py index.html --standalone   # full HTML document for GitHub Pages / opening from disk
    python3 build_all.py 2027s1-schedule.html     # fragment without <html>/<head>, for the Claude artifact wrapper

Requires `poppler` (pdftotext) and Python 3, no other dependencies.

## GitHub Pages

Push this folder to a public repo and enable Pages (Settings → Pages → deploy from branch, root). `index.html` is served as is;
no build step is needed. Google Fonts are loaded from fonts.googleapis.com, everything else is inline.

## New season checklist

- `parse_all.py`: set `SEASON_START` to the Tuesday of week 1 and `SEASON_LABEL` (e.g. `2027 Season 1`; title and header use it).
- `parse_all.py`: `SEASON_NOTE` shows a banner (e.g. for a preliminary PDF); set it to `''` for the final schedule.
- `build_all.py`: replace the `SPECIAL` list (read from the yearly Special Events poster; dates, track, car classes, Team Event / Super Session tag).
- Run the parser and check its output: `problems: 0` and the "extra under-track tokens" list should only contain
  track-name fragments (e.g. "Prix", "Oval", "Course Long"). Anything else means a layout change in the PDF.

## Parsing notes

- "Forecast regenerated for each race" sets the regenerated-forecast flag: as a series header line (PDF revision of 2026-09-21, series-level `wx`) or in a round's settings (earlier revisions, round-level `wx`). The page shows it as "↻ per race".
- Rain wording: "Rain chance N%" / "Rain chance None" (older), "All dry events" (dry), "Rain possible" (regenerated-forecast series; no temperature is given for those rows), "Constant weather".

- The licence line reads "Rookie (4.0) --> Pro/WC (4.0)" in older PDFs and "Rookie 4.0 --> Pro/WC 4.0" in the final 2026 S4 PDF; both are matched (a miss silently drops cars, cadence and Team tags, so the parser now reports it as a problem).
- Series names are prefixed with a form-feed character in the pdftotext output; it is stripped up front.
- Columns are sliced by character position from the "Week N" line (track / weather+settings / length).
  Continuation lines are split on 2+ spaces and assigned by position; tokens straddling the boundary are cut at a word boundary.
- Dirt oval rows carry heat/consolation/feature lap counts (`H:8L`, `C:10L`, `F:50L`) in the length column; they are skipped.
- Series whose car changes weekly (header says "See race week for cars in use that week", e.g. Ring Meister, Outlaw Micro Showdown)
  list the car under the track; it is captured as `car` and shown after the track.
- Year-long series (NASCAR iRacing Series, NEC, DTM, Creventic, ...) number rounds differently; the page matches rounds to
  season weeks by date and shows "No round this week · next dd.mm." when there is none.
