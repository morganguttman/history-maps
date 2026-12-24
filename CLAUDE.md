# CLAUDE.md

A briefing for Claude (and for any new collaborator). Claude Code reads this file automatically when it opens the project. In a claude.ai chat, attach this file and `PLAN.md`.

Keep it short and current. The full step-by-step plan is in `PLAN.md`. A record of every change is in the Git history and pull requests, not here.

## The project

History Maps is a travel app for people who love history. Each map shows the history of one place: points, lines and polygons for places and events, shown in two modes. **Exploration mode** (the default) shows every feature. **Chronology mode** adds a time slider that steps through chosen years and a story pane that tells the history for the selected year. Both modes have popups with text and photos when a feature is clicked, a **Listen** button that reads the popup aloud, an itinerary that visitors build from the popups, and a basemap switcher. A start page lists all the maps.

- **Team:** two brothers on separate computers. `PLAN.md` calls them Person A and Person B.
  - **Person A** owns the repository, builds the Prague map (`public/maps/prague/`) and leads the shared app.
  - **Person B** builds the second map (_place not chosen yet_) and reviews changes to the shared app.
- Each person builds his own map at the same time. Both maps use the same app code.
- **Goal:** a public web app first. Mobile apps later (see "Later" in `PLAN.md`).
- **Experience level:** we are learning React, Git and web development as we go. Explain new ideas in plain language, give complete commands, and say which folder to run them in.

## Current focus

Update this section when the work shifts.

| Person | Working on | Branch |
|---|---|---|
| Person A | Part 1: setting up the project | |
| Person B | Choosing a place and researching it | |

## Tech stack

Vite, React (JavaScript, not TypeScript), Mapbox GL JS through `react-map-gl/mapbox`, React Router, Vitest. Data is plain GeoJSON and JSON files, with no database. Hosting is on Cloudflare. VS Code on Windows, with Git Bash as the terminal. Shapes are digitized in ArcGIS Pro, in a geodatabase per map kept outside the repository (`C:\projects\gis\`), and exported to GeoJSON with `scripts/arcgis/`.

## Where things are

- `PLAN.md`: the plan, its status table and the decision log
- `public/maps/index.json`: the maps listed in the gallery. Unfinished maps stay out of it
- `public/maps/<map>/`: one folder per map, containing `map.json`, `points.geojson`, `lines.geojson`, `polygons.geojson`, `story.json`, `content.json` and `images/`
- `src/lib/`: categories, basemaps and the date logic (`time.js`, which has tests)
- `src/components/`, `src/pages/`, `src/hooks/`: the app that displays every map
- `scripts/validate-maps.js`: checks all map data
- `scripts/arcgis/`: create a map's geodatabase, and export it to GeoJSON (run with ArcGIS Pro's `propy`)

## Commands

- `npm run dev`: run the app at http://localhost:5173
- `npm run validate`: check the map data
- `npm run check`: validate, lint, test and build. Must pass before every pull request

## Rules

**Working together**
- Never commit to `main` directly. Use a branch and a pull request.
- Branch names start with `prague/`, `<map-name>/`, `app/`, `plan/` or `fix/`.
- A map folder belongs to the person building that map, who merges his own changes to it. Changes in `src/`, `scripts/` or `categories.js` affect every map, so the other person reviews them first.
- Keep each pull request to one piece of work. Don't mix map data and app code.

**Map data** (full format in `PLAN.md`, Step 10)
- Coordinates are longitude first, then latitude.
- A feature's `id` never changes once created, because `content.json` is keyed on it.
- Places that changed over time get one feature per phase, sharing a `placeId`.
- `story.json` sets the years on the time slider. The story pane tells what happened in each year. `content.json` holds each feature's popup text. Keep the two distinct.
- Exploration mode shows every feature. The time filter, slider and story pane belong to chronology mode only.
- In chronology mode, each step's view comes from its `focus` and `camera` in `story.json` (see `src/lib/camera.js`). The map flies there but must never lock: visitors stay free to pan and zoom.
- The visitor's location is shown only after they switch it on, and never leaves the browser. Don't store or send it.
- Popups and the itinerary work in both modes. Moving the slider must never open a popup. Popups open only when a feature is clicked.
- The itinerary is saved in the visitor's browser (`localStorage`), one list per map. There are no accounts yet.
- The itinerary filter only narrows what the map draws. It never filters the story pane.
- The GeoJSON files are the official copy of the shapes. Edit them in ArcGIS Pro and export, rather than by hand.
- Every photo needs `credit` and `license`. No "NC" (non-commercial) licenses.
- Never trace shapes from Mapbox or Google imagery. Check Esri's terms before tracing Esri basemaps. Trace from Prague Geoportal open data (credit "data base © IPR Praha") or out-of-copyright maps.

**Code**
- Keep the app working for every map. Nothing in `src/` may mention a specific map.
- Don't add a package without agreeing on it first.
- Keep the Mapbox logo and attribution visible.
- Never commit `.env.local` or any token.

## When Claude helps

- Read `PLAN.md` before suggesting changes to how the project works.
- Run `npm run check` after changing code or data, and fix errors before finishing.
- If a decision affects both maps, say so and suggest a line for the decision log in `PLAN.md`.
- When work finishes a step or part, update the status tables in `PLAN.md` in the same pull request.
- Update "Current focus" above when it changes.
- Check facts and dates against sources. Never invent historical details, citations or photo credits.

## Gotchas

- A file named `.env` is not ignored by Git. Use `.env.local`.
- Restart `npm run dev` after changing `.env.local`.
- Save edits in ArcGIS Pro before running the export script, or they won't be exported.
- Editing a `.geojson` file by hand and then exporting from an old geodatabase overwrites the hand edits. Rebuild the geodatabase first.
- Keep at least one feature in each `.geojson` file, so the geodatabase setup has something to start from.
- A feature whose start year has no story step appears at the next step. The validator warns about it.
- To get a step's `camera` numbers, use the **Copy map view (dev)** button while running `npm run dev`.
- Location only works on `https://` or `localhost`, so test it on phones using the live site.
- The "chunk larger than 500 kB" build warning is the Mapbox library, and it is expected.
