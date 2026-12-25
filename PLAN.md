# History Maps: Project Plan

**Repository:** `history-maps` · **Last updated:** 24 December 2026

This is the one plan for the whole project, and both of you follow it. It lives in the repository as `PLAN.md`. The copy on the `main` branch in GitHub is always the current one.

## Who is who

|                             | Builds                              | Also                                                                      |
| --------------------------- | ----------------------------------- | ------------------------------------------------------------------------- |
| **Person A** (you)          | The Prague map                      | Creates the shared repository, leads the shared app, puts the site online |
| **Person B** (your brother) | A second map, of a place he chooses | Reviews changes to the shared app                                         |

Tip: use **Find and Replace** in VS Code to change "Person A" and "Person B" to your names.

**Every step starts with a "Who" line**, so you can tell at a glance whether it is yours:

> **Who:** Person A · Person B · Both, each on your own computer · Each of you, for your own map

## Contents

- [How it fits together](#how-it-fits-together)
- [Your checklists](#your-checklists)
- [Status](#status)
- [Part 1: Set up](#part-1-set-up) (Steps 1–8)
- [Part 2: Start your map folder](#part-2-start-your-map-folder) (Steps 9–11)
- [Part 3: Build the shared app](#part-3-build-the-shared-app) (Steps 12–20)
- [Part 4: Research and finish your map](#part-4-research-and-finish-your-map) (Steps 21–26)
- [Part 5: Put it online](#part-5-put-it-online) (Step 27)
- [Part 6: Polish](#part-6-polish) (Step 28)
- [Later: more maps and mobile](#later-more-maps-and-mobile)
- [Reference](#reference)
- [Decision log](#decision-log)

---

# How it fits together

## What we are building

A travel app for people who love history. A visitor opens the app, picks a place from a list, and gets an interactive map of that place's history and the sites worth visiting. Each map:

- Can be panned and zoomed
- Shows places and events as points, lines and polygons
- Has two modes:
  - **Exploration mode** (when the map opens): every feature is on the map, ready to click and explore. There is no time slider and no story pane
  - **Chronology mode** (a button turns it on and off): a **time slider** appears at the bottom and a **story pane** opens at the side. The slider steps through a chosen series of years, and features appear and disappear as you move it. The pane tells the history as a narrative and follows the slider: choose 1344 and it describes what happened in 1344, while St Vitus Cathedral appears on the map
  - At each step, the map **flies to the place the story is about**, at a zoom and angle you set for that step. It never locks there: visitors can pan and zoom freely, and returning to the step brings its view back
- Opens a **popup** when you click a feature, in either mode, with text about that place, sources, visiting tips and historical or modern photos. A **Listen** button reads the popup's text aloud, so the map can work as a tour guide while you walk your itinerary. Popups open only when you click. The slider never opens them
- Lets you build an **itinerary**, in either mode: an "Add to itinerary" button in each popup puts the feature on your list. The list opens in its own panel, and you can filter the map to show only your itinerary items
- Can show **your own location** as a blue dot, if you allow it, which helps when you're on the spot following your itinerary
- Lets you switch the basemap (topographic, aerial, light)

**Not in the proof of concept:** user accounts, payments, a database, offline use, mobile apps. Without accounts, a visitor's itinerary is saved in their own browser only.

## One app, many maps

There is **one** shared repository on GitHub. Inside it is **one** app that can display any map, plus **one folder per map**:

```
history-maps/                    the shared repository
├── src/                         THE APP: shows whichever map is chosen (shared)
└── public/maps/
    ├── index.json               the list of maps on the start page (shared)
    ├── prague/                  Person A's map
    └── <his-map>/               Person B's map
```

A map is just a folder of data files: shapes, dates, the story, text and photos. No code. So building a map means filling in your own folder, and the app does the rest. Later maps are new folders too.

## Three kinds of work

| Kind of work                                         | Who                                     | Where                     | Part    |
| ---------------------------------------------------- | --------------------------------------- | ------------------------- | ------- |
| **Setup:** tools, accounts, the repository           | Both (Person A creates the repository)  | Your computer, GitHub     | 1       |
| **The shared app:** the code that displays every map | Person A builds it, Person B reviews it | `src/`, `scripts/`        | 3       |
| **Your map:** research, shapes, story, text, photos  | Each of you, for your own map           | `public/maps/<your-map>/` | 2 and 4 |

## Working at the same time

Yes, you can both build your maps at the same time. Each of you works on your own **branch** (a private copy of the project for one piece of work) and changes only your own map folder. Because your changes are in different folders, Git combines them without any trouble.

Only three things are shared, and they need a little care:

- **`src/` (the app).** Changes here affect every map, so the other person looks at them before they are merged.
- **`public/maps/index.json`.** You each add one line to it. If you both do this at once, Git may ask one of you to choose the order. This takes a minute (see [Step 7](#step-7-follow-the-daily-routine)).
- **The data format** ([Step 10](#step-10-learn-the-data-format)). Both maps use it. Change it only after you've both agreed.

## How the work runs side by side

| Stage | Person A                                                        | Person B                                                                             |
| ----- | --------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| 1     | Install tools, create the project and repository (Steps 1–4, 6) | Install tools, get a Mapbox account (Steps 1, 6). Choose a place to map              |
| 2     | Create the Prague starter folder (Step 11)                      | Join the repository (Step 5). Start researching his place                            |
| 3     | Build the shared app (Steps 12–20)                              | Create his starter folder (Step 11). Review Person A's app changes. Keep researching |
| 4     | Research and finish Prague (Steps 21–26)                        | Research and finish his map (Steps 21–26). He can now see it in the app              |
| 5     | Put the site online (Step 27)                                   | Check the live site on his phone                                                     |
| 6     | Polish together (Step 28)                                       | Polish together (Step 28)                                                            |

**The one thing Person B waits for:** he can research and prepare his data at any time, but he can only **see** his map in the app once Part 3 is merged.

---

# Your checklists

Follow your own list from top to bottom. Each item links to the step that explains it.

### Person A: Prague map, shared app, hosting

- [ ] [Step 1](#step-1-install-the-tools): Install the tools
- [ ] [Step 2](#step-2-create-the-project): Create the project
- [ ] [Step 3](#step-3-add-the-plan-and-claudemd): Add `PLAN.md` and `CLAUDE.md`
- [ ] [Step 4](#step-4-create-the-shared-repository): Create the shared repository and invite Person B
- [ ] [Step 6](#step-6-add-your-mapbox-token): Add your Mapbox token
- [ ] Read [Step 7](#step-7-follow-the-daily-routine) (daily routine) and [Step 8](#step-8-keep-the-plan-and-claudemd-current) (keeping the plan current)
- [ ] [Steps 9–11](#part-2-start-your-map-folder): Create the Prague starter folder
- [ ] [Steps 12–20](#part-3-build-the-shared-app): Build the shared app, with Person B reviewing
- [ ] [Steps 21–24](#part-4-research-and-finish-your-map): Research and digitize Prague
- [ ] [Step 25](#step-25-write-the-story): Write the Prague story for chronology mode
- [ ] [Step 27](#step-27-deploy-to-cloudflare): Put the site online
- [ ] [Step 28](#step-28-improve-it-with-real-users): Polish together

### Person B: the second map

- [ ] [Step 1](#step-1-install-the-tools): Install the tools, and create a free Mapbox account
- [ ] Choose the place you'll map, and start reading about it. This needs nothing else to be ready
- [ ] [Step 5](#step-5-join-the-repository): Join the repository (once Person A has done Step 4)
- [ ] [Step 6](#step-6-add-your-mapbox-token): Add your own Mapbox token
- [ ] Read [Step 7](#step-7-follow-the-daily-routine) (daily routine) and [Step 8](#step-8-keep-the-plan-and-claudemd-current) (keeping the plan current)
- [ ] [Steps 9–11](#part-2-start-your-map-folder): Create your starter folder (once the Prague folder is on GitHub)
- [ ] [Part 3](#part-3-build-the-shared-app): Review Person A's app pull requests. You don't need to write this code
- [ ] [Steps 21–24](#part-4-research-and-finish-your-map): Research and digitize your map. Once Part 3 is merged, you can see it in the app
- [ ] [Step 25](#step-25-write-the-story): Write your map's story
- [ ] [Step 26](#step-26-add-your-map-to-the-gallery): Add your map to the gallery
- [ ] [Step 28](#step-28-improve-it-with-real-users): Polish together

---

# Status

Update these tables in the same pull request as the work.

### Shared work

| Part                    | Done when                                                      | Owner    | Status      |
| ----------------------- | -------------------------------------------------------------- | -------- | ----------- |
| 1. Set up               | Both of you can run the app from the shared repository         | Both     | Done        |
| 3. Build the shared app | The checklist in Step 18 passes and GitHub shows a green check | Person A | Not started |
| 5. Put it online        | The site opens from a public link on both of your phones       | Person A | Not started |
| 6. Polish               | You'd be happy to show it to a stranger                        | Both     | Not started |

### Maps

| Map    | Folder   | Owner    | Stage                   | Features finished |
| ------ | -------- | -------- | ----------------------- | ----------------- |
| Prague | `prague` | Person A | Starter folder (Part 2) | 0 of about 25     |
| Split  | `split`  | Person B | Starter folder (Part 2) |                   |

Stages: Choosing a place → Starter folder (Part 2) → Researching and digitizing (Part 4) → In the gallery (Step 26)

---

# Part 1: Set up

## Step 1: Install the tools

> **Who:** Both, each on your own computer

You need:

- **Node.js 22 or newer.** Check with `node --version`. Install or update at [nodejs.org](https://nodejs.org).
- **Git** ([git-scm.com](https://git-scm.com)) and **Visual Studio Code** ([code.visualstudio.com](https://code.visualstudio.com))
- **A GitHub account** ([github.com](https://github.com))
- **A Mapbox account** ([mapbox.com](https://www.mapbox.com)). The free plan is enough. Each of you needs your own.
- **ArcGIS Pro** for drawing map shapes. You both have it already.

**Check your ArcGIS Pro license before you digitize.** The license type decides what you may use it for. ArcGIS for Personal Use is [limited to personal, noncommercial use](https://www.esri.com/en-us/arcgis/products/arcgis-for-personal-use/buy), and student licenses are usually limited the same way. A license through an employer may only cover the employer's work. Because you plan to sell the app, you need a license that allows this project. If you're unsure, ask whoever provides your license, or Esri.

Useful VS Code extensions: **Prettier**, **Oxc** (shows code problems as you type), **GitLens** and **GitHub Pull Requests**.

**On Windows, use Git Bash as the VS Code terminal.** It comes with Git, and every command in this plan works in it. Press `Ctrl+Shift+P`, choose **Terminal: Select Default Profile**, then **Git Bash**. On a Mac, the normal terminal works.

Tell Git who you are (once per computer):

```bash
git config --global user.name "Your Name"
git config --global user.email "your-github-email@example.com"
```

## Step 2: Create the project

> **Who:** Person A

Keep the project out of Dropbox and OneDrive, because they can corrupt Git's files. GitHub is your backup.

```bash
mkdir -p /c/projects
cd /c/projects
npm create vite@latest history-maps -- --template react
```

If it asks whether to install and start now, choose **No**. Then:

```bash
cd history-maps
npm install
npm install mapbox-gl react-map-gl react-router
npm install -D vitest prettier
code .
```

| Package        | What it does                                            |
| -------------- | ------------------------------------------------------- |
| `mapbox-gl`    | Draws the map                                           |
| `react-map-gl` | Lets you use Mapbox as React components                 |
| `react-router` | Gives each page its own address, such as `/maps/prague` |
| `vitest`       | Runs automatic tests                                    |
| `prettier`     | Keeps code formatting consistent between the two of you |

Run `npm run dev` and open `http://localhost:5173`. You should see the Vite starter page. Press `Ctrl+C` in the terminal to stop it.

Remove the starter files you won't use:

```bash
rm -rf src/assets src/App.css public/icons.svg
```

The starter page will now show an error. That is expected until Part 3.

## Step 3: Add the plan and CLAUDE.md

> **Who:** Person A

1. Save this plan in the project's main folder as `PLAN.md`.
2. Create `CLAUDE.md` in the same folder, with the content below.

`CLAUDE.md` is a short briefing about the project. Claude Code reads it automatically when it opens the project. In a claude.ai chat, Claude can't see your repository, so attach `CLAUDE.md` and `PLAN.md` at the start of a new chat.

The project is recorded in three places:

| Where                     | What goes in it                                                          | When it changes                    |
| ------------------------- | ------------------------------------------------------------------------ | ---------------------------------- |
| `PLAN.md`                 | Steps, status tables, decision log                                       | When something major changes       |
| `CLAUDE.md`               | What the project is, where things are, the rules, who is working on what | When the work shifts               |
| Commits and pull requests | Every small change                                                       | All the time, with no extra effort |

`CLAUDE.md` is **not** a change log. Git already records every change, so write clear commit messages and pull request descriptions instead. You can read the history with `git log --oneline` or on GitHub.

**`CLAUDE.md`**

```markdown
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

| Person   | Working on                          | Branch |
| -------- | ----------------------------------- | ------ |
| Person A | Part 1: setting up the project      |        |
| Person B | Choosing a place and researching it |        |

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
```

Some lines mention files you'll create later. That is fine: the briefing describes the finished setup.

## Step 4: Create the shared repository

> **Who:** Person A

1. On GitHub, create a new repository named `history-maps`. Make it **Private**, and don't add a README or `.gitignore`.
2. In the VS Code terminal, inside the project folder:

```bash
git init -b main
git add .
git status
```

3. Check the list. `PLAN.md` and `CLAUDE.md` **should** be in it. `.env.local` and `node_modules` should **not**. Then:

```bash
git commit -m "Start history maps project"
git remote add origin https://github.com/YOUR_USERNAME/history-maps.git
git push -u origin main
```

4. On GitHub, open the repository and go to **Settings → Collaborators → Add people**. Invite Person B.
5. Optional: open the old Red Mountain repository and choose **Settings → Archive this repository**. It becomes read-only, and nothing is lost.

## Step 5: Join the repository

> **Who:** Person B

1. Accept the invitation in your email or on GitHub.
2. Download the project:

```bash
mkdir -p /c/projects
cd /c/projects
git clone https://github.com/PERSON_A_USERNAME/history-maps.git
cd history-maps
npm install
code .
```

On a Mac, use `~/projects` instead of `/c/projects`.

You now have the whole project on your computer. You never need to copy files back and forth. You send changes through GitHub, as described in Step 7.

## Step 6: Add your Mapbox token

> **Who:** Both, each on your own computer, with your own Mapbox account

1. In your [Mapbox account](https://console.mapbox.com/), create a new token named `history-maps-dev`. Keep only the default **public** scopes.
2. Under URL restrictions, add `http://localhost:5173`.
3. In the project's main folder, create a file named `.env.local`:

```
VITE_MAPBOX_TOKEN=pk.your_token_here
```

- The name must start with `VITE_`, or the app can't read it.
- Use the exact file name `.env.local`. Git ignores files ending in `.local`, but it does **not** ignore a file named just `.env`.
- This file stays on your computer and never goes to GitHub, so each of you makes your own.
- Restart `npm run dev` whenever you change this file.

**Cost:** Mapbox allows [50,000 free web map loads a month](https://www.mapbox.com/pricing/). One load is one opening of a map page, however much the visitor pans or zooms.

## Step 7: Follow the daily routine

> **Who:** Both, every time you work

These are the same five moves whatever you are working on.

**1. Start from the latest version**

```bash
git checkout main
git pull
npm install                     # in case a package was added
```

**2. Make a branch for one piece of work**

```bash
git checkout -b prague/add-charles-bridge
```

Start the name with what it's about:

| Start with                 | For                      | Example                     |
| -------------------------- | ------------------------ | --------------------------- |
| `prague/` or `<your-map>/` | Your map's data          | `prague/add-charles-bridge` |
| `app/`                     | The shared app           | `app/timeline-controls`     |
| `plan/`                    | `PLAN.md` or `CLAUDE.md` | `plan/update-status`        |
| `fix/`                     | Fixing a bug             | `fix/popup-close-button`    |

**3. Work, and save as you go**

```bash
git add .
git commit -m "Add Charles Bridge line and photos"
```

**4. Send it to GitHub**

```bash
npm run check                   # once it exists (Step 19)
git push -u origin prague/add-charles-bridge
```

On GitHub, click **Compare & pull request**, write what you changed, and create it.

**5. Merge it**

| What your pull request changes                      | Who merges                                   |
| --------------------------------------------------- | -------------------------------------------- |
| Only your own map folder                            | You, straight away                           |
| `src/`, `scripts/`, `index.json` or the data format | You, after the other person has looked at it |
| `PLAN.md` or `CLAUDE.md`                            | You. Mention it to the other person          |

Then clean up:

```bash
git checkout main
git pull
git branch -d prague/add-charles-bridge
```

**Rules**

- Never work directly on `main`. Always use a branch.
- Keep each pull request to one piece of work. Don't mix map data and app code.
- Pull `main` at the start of every session. That way you get the other person's work, and conflicts stay small.

**If Git reports a conflict:** you both changed the same lines in the same file. On your branch, run `git pull origin main`. VS Code highlights the lines and offers **Accept Current**, **Accept Incoming** or **Accept Both**. Choose, save, then run `git add .` and `git commit`. If you're unsure, ask the other person before choosing.

## Step 8: Keep the plan and CLAUDE.md current

> **Who:** Both

- The copies on GitHub are the only copies. Don't keep others in Dropbox or email.
- Update the [status tables](#status) in the same pull request as the work.
- Update the "Current focus" table in `CLAUDE.md` when either of you starts something new.
- When you make a choice that affects both of you, add a line to the [Decision log](#decision-log).
- If you change either file with Claude in a chat, attach the versions from GitHub, then save the result over the file and push it.

To change only these files, use a `plan/` branch:

```bash
git checkout main
git pull
git checkout -b plan/update-status
# edit PLAN.md or CLAUDE.md
git add PLAN.md CLAUDE.md
git commit -m "Update plan: Part 1 done"
git push -u origin plan/update-status
```

Then open a pull request and merge it.

**Person A:** create this file so that every pull request shows a reminder checklist.

**`.github/pull_request_template.md`**

```md
## What changed

## Checklist

- [ ] `npm run check` passes on my computer
- [ ] I looked at the change in the browser
- [ ] PLAN.md is up to date (status table, steps, decision log), or nothing in it changed
- [ ] CLAUDE.md is up to date (current focus, rules), or nothing in it changed
- [ ] New photos have a credit and a licence that allows commercial use
```

**Part 1 is done when** both of you can run `npm run dev`, and a small test pull request from each of you has been merged.

---

# Part 2: Start your map folder

## Step 9: Know the folder structure

> **Who:** Both (read only)

```
history-maps/
├── PLAN.md                       this plan
├── CLAUDE.md                     briefing for Claude
├── .env.local                    your Mapbox token (never on GitHub)
├── .github/                      pull request template and automatic checks
├── public/
│   └── maps/
│       ├── index.json            the maps shown on the start page
│       ├── prague/               Person A's map
│       │   ├── map.json          title, summary, map area, eras
│       │   ├── points.geojson    shapes, names and dates
│       │   ├── lines.geojson
│       │   ├── polygons.geojson
│       │   ├── story.json        the story pane's narrative, year by year
│       │   ├── content.json      popup text for each feature, sources, photo details
│       │   └── images/           photos
│       └── <his-map>/            Person B's map: the same seven files
├── scripts/
│   ├── validate-maps.js          checks every map for mistakes
│   └── arcgis/                   moves shapes between ArcGIS Pro and the map files
└── src/                          the shared app
    ├── main.jsx, App.jsx, index.css
    ├── pages/                    the start page and the map page
    ├── components/               map, popup, timeline, legend, basemaps
    ├── hooks/                    loading data, running the timeline
    └── lib/                      categories, basemaps, date logic
```

**Your map is only the seven files in your folder.** You never need to touch `src/` to build a map.

## Step 10: Learn the data format

> **Who:** Both. This is the agreement between your two maps. Change it only after you've both agreed, because a change affects every map.

Each map has seven files:

| File               | What it holds                                                                   |
| ------------------ | ------------------------------------------------------------------------------- |
| `map.json`         | The map's title, summary, starting area and eras                                |
| `points.geojson`   | Features drawn as points                                                        |
| `lines.geojson`    | Features drawn as lines                                                         |
| `polygons.geojson` | Features drawn as areas                                                         |
| `story.json`       | The narrative: an introduction, then one entry for each year on the time slider |
| `content.json`     | Each feature's popup text, sources and photo details                            |
| `images/`          | The photo files                                                                 |

Shapes and dates go in the `.geojson` files. Writing goes in `story.json` and `content.json`. That way, redrawing a shape in ArcGIS Pro never touches your text.

**There are two kinds of writing, and they do different jobs:**

|              | `story.json` (the story pane)                     | `content.json` (popups)                                  |
| ------------ | ------------------------------------------------- | -------------------------------------------------------- |
| Organized by | Year                                              | Feature                                                  |
| Tells you    | What happened at this moment, and why it mattered | What this place is, and what you can see there today     |
| Shown when   | You move the time slider                          | You click a feature                                      |
| Example      | "1344: Work begins on a Gothic cathedral…"        | "St Vitus Cathedral: the largest church in the country…" |

### `map.json`

| Field     | Meaning                                                                                            |
| --------- | -------------------------------------------------------------------------------------------------- |
| `title`   | Shown on the start page and the map                                                                |
| `summary` | One sentence for the start page                                                                    |
| `bounds`  | `[west, south, east, north]`. The map opens showing this area, and every feature must be inside it |
| `eras`    | Named periods shown on the timeline, each with `label`, `startYear` and `endYear`                  |

### Feature properties (in the `.geojson` files)

| Property    | Required | Meaning                                                                                                                                 |
| ----------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `id`        | Yes      | Unique within your map, lowercase with hyphens: `charles-bridge`. Don't change it later, because the text and photos are attached to it |
| `name`      | Yes      | Shown on the map and in the popup                                                                                                       |
| `kind`      | Yes      | `place` or `event`                                                                                                                      |
| `category`  | Yes      | One of the categories in `src/lib/categories.js`                                                                                        |
| `startYear` | Yes      | Whole number, used for ordering. Use negative numbers for BCE                                                                           |
| `endYear`   | No       | Year it disappeared or was replaced. `null` if it still exists. For events, use it only if the event lasted several years               |
| `dateLabel` | No       | The date shown to readers, such as `c. 1170 – 1342` or `17 November 1989`. Without it, the app shows the years                          |
| `placeId`   | No       | The same value on each phase of one place, such as `st-vitus`                                                                           |

**How dates work**

- **Uncertain dates:** give your best single year in `startYear` and be honest in `dateLabel` ("c. 880", "late 9th century").
- **Places that changed:** when a place changed in a major way, make one feature per phase with the same `placeId`. End one phase in the year the next begins. St Vitus, for example, was a rotunda, then a basilica, then a cathedral. The timeline then shows a swap instead of "Gone".
- **Small changes:** a new tower or a repair belongs in the description, not in a new phase.
- **Events** appear in chronology mode only at their own step. In exploration mode, every feature is shown, whatever its dates.

**Coordinates are always longitude first, then latitude.** Google Maps shows them the other way around.

### `content.json`

Each entry uses the feature's `id`:

```json
{
  "charles-bridge": {
    "description": "Two to four short paragraphs' worth of text at most.",
    "visit": "Optional tip for travelers.",
    "sources": ["Author, Title (Year), p. 12", "https://example.org/page"],
    "images": [
      {
        "file": "charles-bridge-1870.jpg",
        "caption": "The bridge from the Old Town side, c. 1870",
        "type": "historical",
        "credit": "Photographer or archive",
        "license": "Public domain"
      }
    ]
  }
}
```

`type` is `historical` or `modern`. Every photo needs `credit` and `license`, because you plan to sell the app.

### `story.json`

```json
{
  "intro": {
    "title": "Prague through eleven centuries",
    "text": ["First paragraph.", "Second paragraph."]
  },
  "steps": [
    {
      "year": 1344,
      "dateLabel": null,
      "title": "Work begins on a Gothic cathedral",
      "text": ["First paragraph.", "Second paragraph."],
      "focus": ["st-vitus-cathedral"],
      "camera": { "zoom": 16, "bearing": -20, "pitch": 45 }
    }
  ]
}
```

| Field       | Meaning                                                                                                                  |
| ----------- | ------------------------------------------------------------------------------------------------------------------------ |
| `intro`     | Shown when chronology mode starts, before the slider is moved. A short overview of the whole place                       |
| `steps`     | **The years on the time slider**, in order, each year once. Only these years appear on the slider                        |
| `year`      | The year of this step. The map shows what existed in this year                                                           |
| `dateLabel` | Optional. Shown instead of the bare year, such as `c. 930` or `17 November 1989`                                         |
| `title`     | A short headline for the step                                                                                            |
| `text`      | The narrative, as a list of paragraphs                                                                                   |
| `focus`     | Optional. The `id`s of features the step is about. The map fits itself around them. Their popups don't open              |
| `camera`    | Optional. Exact view settings for the step, which override the automatic fit. Use `null` until you've decided. See below |

**How the slider, the story and the map stay together in chronology mode:** the slider only stops at the years listed in `story.json`. At each stop, the story pane shows that step's text, and the map shows every feature that exists in that year, based on each feature's `startYear` and `endYear`. So if St Vitus Cathedral has `startYear` 1344, it appears when the slider reaches the 1344 step.

### Setting the view for each step

At each step in chronology mode, the map flies to that step's view. Visitors can then pan and zoom freely. Moving to the step again, or pressing **Return to this view** in the story pane, brings the view back. The view comes from `focus` and `camera`:

| You set              | The map                                                                                                                    |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `focus` only         | Fits itself around those features, zooming in no closer than level 15. A good automatic start                              |
| `focus` and `camera` | Starts from the fit, then applies whatever `camera` sets. For example, `{ "zoom": 16.5 }` zooms in closer on the same spot |
| `camera` only        | Goes exactly where `camera` says. Useful when the place has no feature, such as where a lost bridge stood                  |
| Neither              | Stays where it was. The checker warns about this                                                                           |

`camera` can hold any of these. Leave out the ones you don't need:

| Setting   | Meaning                                                      | Range                   |
| --------- | ------------------------------------------------------------ | ----------------------- |
| `center`  | `[longitude, latitude]` the map centers on                   | Inside the map's bounds |
| `zoom`    | How close: 13 is a district, 16 is a single building         | 0–22                    |
| `bearing` | Rotation in degrees. 0 is north up                           | -360–360                |
| `pitch`   | Tilt in degrees. 0 is straight down, 60 is a strong 3D angle | 0–85                    |

The easiest way to get the numbers is to set the view by eye. While running `npm run dev`, a **Copy map view (dev)** button appears at the bottom left of the map. Pan, zoom and tilt to the view you want (right-click and drag tilts and turns the map), press the button, and paste the result into the step. The button never appears on the live site.

The intro can have a `camera` too. Without one, the intro shows the whole map area.

If a feature starts in a year that has no story step, it appears at the next step. The checker (Step 19) warns you about this, so you can decide whether that year deserves its own step.

### Categories

Both maps share one list of categories, which sets each feature's color and legend entry. The list is in `src/lib/categories.js` (Step 12). If your map needs a new one, such as `mine` or `battlefield`, add it in a separate `app/` pull request so the other person can see it.

## Step 11: Create your starter files

> **Who:** Each of you, for your own map

A starter folder has a few rough features, so the map can be displayed and tested before the real research. You'll replace them in Part 4.

### Person A: the Prague starter files

Do this first, because Part 3 uses these files to test the app. Create the folders, then the files below.

```bash
mkdir -p public/maps/prague/images scripts .github/workflows
mkdir -p src/pages src/components src/hooks src/lib
```

**`public/maps/index.json`** (the start page list. Prague goes in now so there is something to test)

```json
["prague"]
```

**`public/maps/prague/map.json`**

```json
{
  "title": "Prague",
  "summary": "Eleven centuries of Prague, from the first castle to the Velvet Revolution.",
  "bounds": [14.385, 50.06, 14.45, 50.105],
  "eras": [
    { "label": "Early settlement", "startYear": 800, "endYear": 1230 },
    { "label": "Medieval towns", "startYear": 1230, "endYear": 1346 },
    {
      "label": "Charles IV and the Gothic city",
      "startYear": 1346,
      "endYear": 1419
    },
    { "label": "Hussites to Habsburgs", "startYear": 1419, "endYear": 1620 },
    {
      "label": "Baroque and Enlightenment",
      "startYear": 1620,
      "endYear": 1848
    },
    {
      "label": "Industry and national revival",
      "startYear": 1848,
      "endYear": 1918
    },
    {
      "label": "Republic, war and communism",
      "startYear": 1918,
      "endYear": 1989
    },
    {
      "label": "After the Velvet Revolution",
      "startYear": 1989,
      "endYear": 2100
    }
  ]
}
```

**`public/maps/prague/points.geojson`**

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": { "type": "Point", "coordinates": [14.4005, 50.0909] },
      "properties": {
        "id": "st-vitus-rotunda",
        "placeId": "st-vitus",
        "name": "Rotunda of St Vitus",
        "kind": "place",
        "category": "religious",
        "startYear": 930,
        "endYear": 1060,
        "dateLabel": "c. 930 – 1060"
      }
    },
    {
      "type": "Feature",
      "geometry": { "type": "Point", "coordinates": [14.4005, 50.0909] },
      "properties": {
        "id": "st-vitus-basilica",
        "placeId": "st-vitus",
        "name": "Basilica of St Vitus",
        "kind": "place",
        "category": "religious",
        "startYear": 1060,
        "endYear": 1344,
        "dateLabel": null
      }
    },
    {
      "type": "Feature",
      "geometry": { "type": "Point", "coordinates": [14.4005, 50.0909] },
      "properties": {
        "id": "st-vitus-cathedral",
        "placeId": "st-vitus",
        "name": "St Vitus Cathedral",
        "kind": "place",
        "category": "religious",
        "startYear": 1344,
        "endYear": null,
        "dateLabel": "Begun 1344, completed 1929"
      }
    },
    {
      "type": "Feature",
      "geometry": { "type": "Point", "coordinates": [14.4022, 50.0903] },
      "properties": {
        "id": "second-defenestration",
        "placeId": null,
        "name": "Defenestration of Prague",
        "kind": "event",
        "category": "event",
        "startYear": 1618,
        "endYear": null,
        "dateLabel": "23 May 1618"
      }
    },
    {
      "type": "Feature",
      "geometry": { "type": "Point", "coordinates": [14.4185, 50.0818] },
      "properties": {
        "id": "velvet-revolution",
        "placeId": null,
        "name": "Velvet Revolution begins",
        "kind": "event",
        "category": "event",
        "startYear": 1989,
        "endYear": null,
        "dateLabel": "17 November 1989"
      }
    }
  ]
}
```

**`public/maps/prague/lines.geojson`**

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [14.4078, 50.0872],
          [14.4137, 50.0864]
        ]
      },
      "properties": {
        "id": "judith-bridge",
        "placeId": "charles-bridge",
        "name": "Judith Bridge",
        "kind": "place",
        "category": "infrastructure",
        "startYear": 1170,
        "endYear": 1342,
        "dateLabel": "c. 1170 – 1342"
      }
    },
    {
      "type": "Feature",
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [14.4076, 50.087],
          [14.4137, 50.0861]
        ]
      },
      "properties": {
        "id": "charles-bridge",
        "placeId": "charles-bridge",
        "name": "Charles Bridge",
        "kind": "place",
        "category": "infrastructure",
        "startYear": 1357,
        "endYear": null,
        "dateLabel": "Begun 1357"
      }
    }
  ]
}
```

**`public/maps/prague/polygons.geojson`**

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [14.3935, 50.0905],
            [14.3955, 50.0918],
            [14.4035, 50.0922],
            [14.406, 50.0905],
            [14.403, 50.0893],
            [14.396, 50.0895],
            [14.3935, 50.0905]
          ]
        ]
      },
      "properties": {
        "id": "prague-castle",
        "placeId": null,
        "name": "Prague Castle",
        "kind": "place",
        "category": "castle",
        "startYear": 880,
        "endYear": null,
        "dateLabel": "Founded c. 880"
      }
    },
    {
      "type": "Feature",
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [14.4137, 50.0861],
            [14.4135, 50.0815],
            [14.4241, 50.0838],
            [14.4285, 50.0875],
            [14.4268, 50.0925],
            [14.42, 50.092],
            [14.4155, 50.09],
            [14.4137, 50.0861]
          ]
        ]
      },
      "properties": {
        "id": "old-town",
        "placeId": null,
        "name": "Old Town (Staré Město)",
        "kind": "place",
        "category": "district",
        "startYear": 1230,
        "endYear": null,
        "dateLabel": "Town privileges c. 1230"
      }
    }
  ]
}
```

**`public/maps/prague/story.json`**

```json
{
  "intro": {
    "title": "Prague through eleven centuries",
    "text": [
      "Prague grew from a fortified hill above the Vltava into four separate towns, which were joined into one city in 1784.",
      "Starter text: rewrite this introduction once the research is done."
    ],
    "camera": null
  },
  "steps": [
    {
      "year": 880,
      "dateLabel": "c. 880",
      "title": "A fortified seat above the river",
      "text": [
        "Prince Bořivoj of the Přemyslid family builds a fortified settlement on the hill above the Vltava. It grows into Prague Castle, the seat of Bohemian rulers for the next thousand years."
      ],
      "focus": ["prague-castle"],
      "camera": null
    },
    {
      "year": 930,
      "dateLabel": "c. 930",
      "title": "A round church at the castle",
      "text": [
        "Prince Wenceslas builds a rotunda dedicated to St Vitus inside Prague Castle. It is the first church on the site where the cathedral stands today."
      ],
      "focus": ["st-vitus-rotunda"],
      "camera": null
    },
    {
      "year": 1060,
      "dateLabel": null,
      "title": "A larger basilica",
      "text": [
        "Prince Spytihněv II replaces the rotunda with a bigger Romanesque basilica."
      ],
      "focus": ["st-vitus-basilica"],
      "camera": null
    },
    {
      "year": 1170,
      "dateLabel": "c. 1170",
      "title": "The first stone bridge",
      "text": [
        "The Judith Bridge, named after Queen Judith, links the castle side of the river with the settlements on the other bank. It is one of the first stone bridges in Central Europe."
      ],
      "focus": ["judith-bridge"],
      "camera": null
    },
    {
      "year": 1230,
      "dateLabel": "c. 1230",
      "title": "The Old Town becomes a town",
      "text": [
        "The settlement on the right bank of the river receives town privileges. Its market square becomes the heart of the city."
      ],
      "focus": ["old-town"],
      "camera": null
    },
    {
      "year": 1342,
      "dateLabel": null,
      "title": "A flood destroys the bridge",
      "text": [
        "Floodwater and ice bring down the Judith Bridge. Prague is left without a stone bridge for fifteen years."
      ],
      "focus": [],
      "camera": {
        "center": [14.4107, 50.0867],
        "zoom": 15.5
      }
    },
    {
      "year": 1344,
      "dateLabel": null,
      "title": "Work begins on a Gothic cathedral",
      "text": [
        "Prague becomes the seat of an archbishop, and the foundation stone of a new Gothic cathedral is laid where the basilica stood.",
        "Its first architect, Matthias of Arras, comes from France. The cathedral will not be finished until 1929."
      ],
      "focus": ["st-vitus-cathedral"],
      "camera": null
    },
    {
      "year": 1357,
      "dateLabel": null,
      "title": "Charles IV starts a new bridge",
      "text": [
        "Charles IV lays the foundation stone of a new stone bridge near the site of the old one. Today it is known as the Charles Bridge."
      ],
      "focus": ["charles-bridge"],
      "camera": null
    },
    {
      "year": 1618,
      "dateLabel": "23 May 1618",
      "title": "The Defenestration of Prague",
      "text": [
        "Protestant nobles, angry at the Catholic Habsburg rulers, throw two royal governors and their secretary out of a window at Prague Castle. All three survive the fall.",
        "The revolt that follows helps start the Thirty Years' War."
      ],
      "focus": ["prague-castle"],
      "camera": {
        "zoom": 16,
        "bearing": -20,
        "pitch": 45
      }
    },
    {
      "year": 1989,
      "dateLabel": "17 November 1989",
      "title": "The Velvet Revolution",
      "text": [
        "Police break up a student march in Prague. Within weeks, mass protests bring communist rule in Czechoslovakia to an end."
      ],
      "focus": ["velvet-revolution"],
      "camera": null
    }
  ]
}
```

**`public/maps/prague/content.json`**

```json
{
  "charles-bridge": {
    "description": "Charles IV began this stone bridge in 1357 to replace the Judith Bridge, which had been destroyed by a flood in 1342.",
    "visit": "Go early in the morning to avoid the crowds.",
    "sources": ["Placeholder: add your source"],
    "images": []
  }
}
```

The shapes are rough placeholders, and the story is starter text to check and rewrite in Part 4. Commit these files on a `prague/starter` branch and merge them.

### Person B: your starter files

Wait until the Prague starter files are on GitHub. You then copy them and change them to fit your place.

Pick a short folder name for your map, in lowercase with hyphens, such as `kyoto` or `gettysburg`. It becomes the web address: `/maps/kyoto`. Below, replace `<map-name>` with it.

```bash
git checkout main
git pull
git checkout -b <map-name>/starter
cp -r public/maps/prague public/maps/<map-name>
```

Then change each file in your new folder:

| File               | What to change                                                                                                             |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| `map.json`         | Your `title` and `summary`. Your `bounds`: the west, south, east and north edges of your area. Your own `eras`             |
| `points.geojson`   | Delete all features but one. Give it your own `id`, `name`, `kind`, `category` and years, and coordinates inside your area |
| `lines.geojson`    | The same: keep one feature and make it yours                                                                               |
| `polygons.geojson` | The same: keep one feature and make it yours                                                                               |
| `story.json`       | Write your own short `intro`. Keep one step, in a year when your starter features exist, and set its `focus` to `[]`       |
| `content.json`     | Replace everything with `{}`                                                                                               |
| `images/`          | Leave it empty                                                                                                             |

Keep one feature in each `.geojson` file. The ArcGIS Pro setup in Step 23 starts from these files. Rough shapes are fine.

**Don't add your map to `public/maps/index.json` yet.** Maps that aren't listed don't appear on the start page, so your unfinished map stays out of sight. You can still open it directly at `http://localhost:5173/maps/<map-name>` once Part 3 is merged. You'll add it to the list in Step 26.

Commit, push and merge, as in Step 7.

**Part 2 is done for your map when** your starter folder is merged into `main`.

---

# Part 3: Build the shared app

> **Who:** Person A writes the code. Person B reviews each pull request: read the description, run it, and say whether anything is confusing. Person B can also take on any step you agree on.

This code displays every map. Nothing in it mentions a specific map, so Person B's map works without changes.

Commit after each step. The app won't run properly until Step 18, when all the pieces are connected.

## Step 12: Add the shared settings

**`src/lib/categories.js`**

```js
// One entry per kind of thing shown on any map. The map colours, the legend
// and the data checker all read this list, so add new categories only here.
export const CATEGORIES = {
  district: { label: "District or town", color: "#8c6d31" },
  castle: { label: "Castle or fortification", color: "#7b3294" },
  religious: { label: "Religious site", color: "#2166ac" },
  civic: { label: "Civic building or square", color: "#d95f02" },
  infrastructure: { label: "Bridge, road or railway", color: "#555555" },
  event: { label: "Event", color: "#c51b2b" },
};
```

**`src/lib/basemaps.js`**

```js
export const BASEMAPS = [
  { label: "Topographic", url: "mapbox://styles/mapbox/outdoors-v12" },
  { label: "Aerial", url: "mapbox://styles/mapbox/satellite-streets-v12" },
  { label: "Light", url: "mapbox://styles/mapbox/light-v11" },
];
```

## Step 13: Add the date logic

These rules decide what is on the map at each point in time. They are kept apart from the display code so they can be tested.

**`src/lib/time.js`**

```js
// Is this feature on the map in the given year?
// year === null means no year is chosen (exploration mode, or the story's
// introduction), so every feature is shown.
export function isVisible(properties, year) {
  const { kind, startYear, endYear } = properties;
  if (year === null) return true;

  if (startYear > year) return false;
  // Events show during the year(s) they happened.
  if (kind === "event") return year <= (endYear ?? startYear);
  // Places show until the year they end. In that year the next phase takes over.
  return endYear == null || year < endYear;
}

// Every year in which something on the map appears or disappears, in order.
export function buildSteps(features) {
  const years = new Set();
  for (const { properties: p } of features) {
    years.add(p.startYear);
    if (p.kind === "place" && p.endYear != null) years.add(p.endYear);
  }
  return [...years].sort((a, b) => a - b);
}

// What appeared and what disappeared in this year.
export function changesIn(features, year) {
  const started = features.filter((f) => f.properties.startYear === year);
  const replaced = new Set(
    started.map((f) => f.properties.placeId).filter(Boolean),
  );
  const ended = features.filter(
    ({ properties: p }) =>
      p.kind === "place" && p.endYear === year && !replaced.has(p.placeId),
  );
  return { started, ended };
}

export function formatYear(year) {
  return year < 0 ? `${-year} BCE` : String(year);
}
```

**`src/lib/time.test.js`**

```js
import { describe, expect, it } from "vitest";
import { buildSteps, changesIn, formatYear, isVisible } from "./time";

const make = (properties) => ({ type: "Feature", properties });
const oldBridge = make({
  id: "a",
  kind: "place",
  placeId: "bridge",
  startYear: 1170,
  endYear: 1342,
});
const newBridge = make({
  id: "b",
  kind: "place",
  placeId: "bridge",
  startYear: 1357,
  endYear: null,
});
const event = make({ id: "c", kind: "event", startYear: 1618, endYear: null });

describe("isVisible", () => {
  it("shows a place from its start year until the year it ends", () => {
    expect(isVisible(oldBridge.properties, 1169)).toBe(false);
    expect(isVisible(oldBridge.properties, 1170)).toBe(true);
    expect(isVisible(oldBridge.properties, 1341)).toBe(true);
    expect(isVisible(oldBridge.properties, 1342)).toBe(false);
  });
  it("shows an event only in its own year", () => {
    expect(isVisible(event.properties, 1617)).toBe(false);
    expect(isVisible(event.properties, 1618)).toBe(true);
    expect(isVisible(event.properties, 1619)).toBe(false);
  });
  it("shows everything when no year is chosen", () => {
    expect(isVisible(oldBridge.properties, null)).toBe(true);
    expect(isVisible(newBridge.properties, null)).toBe(true);
    expect(isVisible(event.properties, null)).toBe(true);
  });
});

it("builds one step per year of change", () => {
  expect(buildSteps([event, newBridge, oldBridge])).toEqual([
    1170, 1342, 1357, 1618,
  ]);
});

it("reports endings, but not when a new phase replaces the old one", () => {
  expect(changesIn([oldBridge, newBridge], 1342).ended).toEqual([oldBridge]);
  const phase2 = make({
    id: "d",
    kind: "place",
    placeId: "bridge",
    startYear: 1342,
    endYear: null,
  });
  expect(changesIn([oldBridge, phase2], 1342)).toEqual({
    started: [phase2],
    ended: [],
  });
});

it("formats years before the common era", () => {
  expect(formatYear(-50)).toBe("50 BCE");
});
```

**`src/lib/geometry.js`**

```js
function corners(features) {
  const numbers = features.flatMap((f) =>
    f.geometry.coordinates.flat(Infinity),
  );
  const lngs = numbers.filter((_, i) => i % 2 === 0);
  const lats = numbers.filter((_, i) => i % 2 === 1);
  return [
    Math.min(...lngs),
    Math.min(...lats),
    Math.max(...lngs),
    Math.max(...lats),
  ];
}

// The box around one or more features: [west, south, east, north].
export function boundsOf(features) {
  return corners(features);
}

// The middle of a feature's box: good enough to place a popup.
export function centerOf(feature) {
  if (feature.geometry.type === "Point") return feature.geometry.coordinates;
  const [west, south, east, north] = corners([feature]);
  return [(west + east) / 2, (south + north) / 2];
}
```

**`src/lib/camera.js`** (works out each story step's view, from `focus` and `camera`)

```js
import { boundsOf } from "./geometry";

// How close the map zooms when it fits itself around features.
const FIT = { padding: 80, maxZoom: 15 };

// Works out where the map should look for a story entry (a step, or the intro).
//
//   focus:  feature ids. The map fits itself around them.
//   camera: optional exact settings that override the fit, any of:
//           { "center": [lng, lat], "zoom": 16, "bearing": -20, "pitch": 45 }
//
// Returns settings for map.flyTo(), or null to leave the map where it is.
export function viewFor(map, entry, features, fallbackBounds = null) {
  const camera = entry.camera ?? {};
  const targets = features.filter((f) =>
    entry.focus?.includes(f.properties.id),
  );
  const bounds = targets.length > 0 ? boundsOf(targets) : fallbackBounds;
  const fitted = bounds ? map.cameraForBounds(bounds, FIT) : null;

  if (!fitted && Object.keys(camera).length === 0) return null;

  // Without features to fit, start from the current view, so a step can
  // change only the zoom or only the angle.
  const start = fitted ?? {
    center: map.getCenter().toArray(),
    zoom: map.getZoom(),
  };
  return {
    center: camera.center ?? start.center,
    zoom: camera.zoom ?? start.zoom,
    bearing: camera.bearing ?? 0,
    pitch: camera.pitch ?? 0,
  };
}

// The current view, written ready to paste into story.json.
export function currentCamera(map) {
  const round = (n, places) => Number(n.toFixed(places));
  const { lng, lat } = map.getCenter();
  return {
    center: [round(lng, 5), round(lat, 5)],
    zoom: round(map.getZoom(), 2),
    bearing: round(map.getBearing(), 1),
    pitch: round(map.getPitch(), 1),
  };
}
```

**`src/lib/camera.test.js`**

```js
import { describe, expect, it } from "vitest";
import { viewFor } from "./camera";

// A stand-in for a Mapbox map: fitting always gives the same answer.
const map = {
  cameraForBounds: () => ({ center: [14.4, 50.09], zoom: 15 }),
  getCenter: () => ({ toArray: () => [14.42, 50.08] }),
  getZoom: () => 12,
};
const castle = {
  properties: { id: "castle" },
  geometry: { type: "Point", coordinates: [14.4, 50.09] },
};

describe("viewFor", () => {
  it("fits the map around the focus features", () => {
    expect(viewFor(map, { focus: ["castle"] }, [castle])).toEqual({
      center: [14.4, 50.09],
      zoom: 15,
      bearing: 0,
      pitch: 0,
    });
  });
  it("lets camera settings override the fit", () => {
    const entry = { focus: ["castle"], camera: { zoom: 16.5, pitch: 45 } };
    expect(viewFor(map, entry, [castle])).toEqual({
      center: [14.4, 50.09],
      zoom: 16.5,
      bearing: 0,
      pitch: 45,
    });
  });
  it("can change only the zoom, from the current view", () => {
    expect(viewFor(map, { focus: [], camera: { zoom: 14 } }, [castle])).toEqual(
      { center: [14.42, 50.08], zoom: 14, bearing: 0, pitch: 0 },
    );
  });
  it("leaves the map alone when nothing is set", () => {
    expect(viewFor(map, { focus: [] }, [castle])).toBeNull();
  });
  it("uses the fallback area for the introduction", () => {
    expect(
      viewFor(map, { title: "Intro" }, [castle], [14.3, 50, 14.5, 50.1]).zoom,
    ).toBe(15);
  });
});
```

Run `npx vitest run`. All eleven tests should pass.

## Step 14: Load the data and run the timeline

**`src/hooks/useMapData.js`**

```js
import { useEffect, useState } from "react";

async function getJson(url) {
  const response = await fetch(url);
  if (!response.ok) throw new Error(`Could not load ${url}`);
  try {
    return await response.json();
  } catch {
    throw new Error(`${url} is missing or is not valid JSON`);
  }
}

// Loads one map folder: settings, story, feature text and shapes.
export function useMapData(slug) {
  const [state, setState] = useState({ data: null, error: null });

  useEffect(() => {
    let cancelled = false;
    const base = `/maps/${slug}`;

    Promise.all([
      getJson(`${base}/map.json`),
      getJson(`${base}/story.json`),
      getJson(`${base}/content.json`),
      getJson(`${base}/polygons.geojson`),
      getJson(`${base}/lines.geojson`),
      getJson(`${base}/points.geojson`),
    ])
      .then(([config, story, content, ...collections]) => {
        if (cancelled) return;
        const features = collections.flatMap((c) => c.features);
        setState({
          data: { base, config, story, content, features },
          error: null,
        });
      })
      .catch((error) => {
        if (!cancelled) setState({ data: null, error });
      });

    return () => {
      cancelled = true;
    };
  }, [slug]);

  return state;
}
```

**`src/hooks/useTimeline.js`**

```js
import { useEffect, useState } from "react";

// Moves through a list of years. index === null means the start: the story's introduction.
export function useTimeline(steps, delay = 8000) {
  const [index, setIndex] = useState(null);
  const [isPlaying, setIsPlaying] = useState(false);
  const last = steps.length - 1;

  useEffect(() => {
    if (!isPlaying) return;
    const timer = setTimeout(() => {
      if (index >= last) setIsPlaying(false);
      else setIndex(index + 1);
    }, delay);
    return () => clearTimeout(timer);
  }, [isPlaying, index, last, delay]);

  function goTo(newIndex) {
    setIsPlaying(false);
    setIndex(newIndex);
  }

  return {
    index,
    last,
    isPlaying,
    year: index === null ? null : steps[index],
    goTo,
    toStart: () => goTo(null),
    next: () => goTo(index === null ? 0 : Math.min(index + 1, last)),
    previous: () => goTo(index === null || index === 0 ? null : index - 1),
    pause: () => setIsPlaying(false),
    play: () => {
      if (index === null || index >= last) setIndex(0);
      setIsPlaying(true);
    },
  };
}
```

**`src/hooks/useUserLocation.js`**

```js
import { useEffect, useState } from "react";

// The visitor's GPS position, only while they have switched it on.
// It stays in the browser: it is never saved or sent anywhere.
export function useUserLocation() {
  const [on, setOn] = useState(false);
  const [position, setPosition] = useState(null); // { lng, lat, accuracy }
  const [error, setError] = useState(null);

  useEffect(() => {
    if (!on) return;
    if (!navigator.geolocation) {
      setError("This browser cannot share your location.");
      return;
    }
    const id = navigator.geolocation.watchPosition(
      ({ coords }) => {
        setError(null);
        setPosition({
          lng: coords.longitude,
          lat: coords.latitude,
          accuracy: coords.accuracy,
        });
      },
      (e) =>
        setError(
          e.code === e.PERMISSION_DENIED
            ? "Location is blocked. Allow it for this site in your browser settings."
            : "Your location could not be found right now.",
        ),
      { enableHighAccuracy: true, maximumAge: 10000 },
    );
    return () => navigator.geolocation.clearWatch(id);
  }, [on]);

  return {
    on,
    position: on ? position : null,
    error: on ? error : null,
    toggle: () => {
      setOn(!on);
      setPosition(null);
    },
  };
}
```

The visitor's location is used only to draw the blue dot. It never leaves their browser, and it is only collected while they have it switched on. Browsers ask permission the first time, and only allow location on secure (`https://`) sites and on `localhost`.

**`src/hooks/useSpeech.js`**

```js
import { useEffect, useRef, useState } from "react";

// Reads text aloud with the voice built into the visitor's device
// (the browser's speech synthesis). No sound files and no extra cost.
const supported = typeof window !== "undefined" && "speechSynthesis" in window;

// Written shorthand that sounds wrong read aloud: "c. 1170 – 1342".
function forSpeech(text) {
  return text.replace(/\bc\.\s*/g, "circa ").replace(/\s*[–—]\s*/g, " to ");
}

// Some browsers stop reading long text partway through,
// so the text is read one sentence at a time.
function sentences(text) {
  return (text.match(/[^.!?]+[.!?]*/g) ?? [text])
    .map((s) => s.trim())
    .filter(Boolean);
}

export function useSpeech() {
  const [speaking, setSpeaking] = useState(false);
  const run = useRef(0); // ignores events from text that was stopped

  // Stop reading when the popup closes or switches to another feature.
  useEffect(() => () => supported && speechSynthesis.cancel(), []);

  function speak(paragraphs) {
    speechSynthesis.cancel();
    const current = ++run.current;
    const done = () => current === run.current && setSpeaking(false);
    const parts = paragraphs.filter(Boolean).map(forSpeech).flatMap(sentences);

    parts.forEach((part, i) => {
      const utterance = new SpeechSynthesisUtterance(part);
      utterance.lang = "en";
      utterance.onerror = done;
      if (i === parts.length - 1) utterance.onend = done;
      speechSynthesis.speak(utterance);
    });
    setSpeaking(parts.length > 0);
  }

  function stop() {
    run.current++;
    speechSynthesis.cancel();
    setSpeaking(false);
  }

  return { supported, speaking, speak, stop };
}
```

Read-aloud uses the voice built into the visitor's phone or computer (the browser's speech synthesis), so it needs no sound files and costs nothing. The voice depends on the device. It reads one sentence at a time, because some browsers stop partway through long text. It also turns written shorthand into speech, so "c. 1170 – 1342" is read as "circa 1170 to 1342".

**`src/hooks/useItinerary.js`**

```js
import { useEffect, useState } from "react";

// The visitor's itinerary for one map: a list of feature ids, in the order added.
// It is saved in this browser only, so it survives a page reload.
function load(key, knownIds) {
  try {
    const saved = JSON.parse(localStorage.getItem(key) ?? "[]");
    return saved.filter((id) => knownIds.has(id)); // drop features that no longer exist
  } catch {
    return [];
  }
}

export function useItinerary(slug, features) {
  const key = `itinerary:${slug}`;
  const [ids, setIds] = useState(() =>
    load(key, new Set(features.map((f) => f.properties.id))),
  );

  useEffect(() => {
    try {
      localStorage.setItem(key, JSON.stringify(ids));
    } catch {
      // Private browsing can block storage. The itinerary still works until reload.
    }
  }, [key, ids]);

  return {
    ids,
    has: (id) => ids.includes(id),
    toggle: (id) =>
      setIds((list) =>
        list.includes(id) ? list.filter((x) => x !== id) : [...list, id],
      ),
    remove: (id) => setIds((list) => list.filter((x) => x !== id)),
    clear: () => setIds([]),
  };
}
```

Each map has its own itinerary. It is saved in the visitor's browser (in `localStorage`), so it survives a page reload but doesn't follow them to another device. Features removed from a map later are dropped from saved itineraries automatically.

The slider steps through the years listed in the map's `story.json`. Before the slider is moved, no year is chosen, so every feature is shown. That is the case in exploration mode, and at the start of chronology mode, while the story pane shows the introduction. Pressing Play or Next, or moving the slider, starts the history from the first step. Play waits eight seconds between steps, to leave time for reading.

## Step 15: Draw the map

**`src/components/layers.js`**

```js
import { CATEGORIES } from "../lib/categories";

const HIGHLIGHT = "#ffd400";

const categoryColor = [
  "match",
  ["get", "category"],
  ...Object.entries(CATEGORIES).flatMap(([key, { color }]) => [key, color]),
  "#888888",
];

// Layers the user can click.
export const CLICKABLE = ["points", "lines-hit", "polygons-fill"];

// Layers are drawn in this order: first at the bottom, last on top.
export function buildLayers(selectedId) {
  const ifSelected = (yes, no) => [
    "case",
    ["==", ["get", "id"], selectedId ?? ""],
    yes,
    no,
  ];
  const color = ifSelected(HIGHLIGHT, categoryColor);
  const only = (type) => ["==", ["geometry-type"], type];

  return [
    {
      id: "polygons-fill",
      type: "fill",
      filter: only("Polygon"),
      paint: { "fill-color": color, "fill-opacity": ifSelected(0.45, 0.2) },
    },
    {
      id: "polygons-outline",
      type: "line",
      filter: only("Polygon"),
      paint: { "line-color": color, "line-width": ifSelected(4, 2) },
    },
    {
      id: "lines",
      type: "line",
      filter: only("LineString"),
      layout: { "line-cap": "round", "line-join": "round" },
      paint: { "line-color": color, "line-width": ifSelected(8, 5) },
    },
    {
      // Invisible and wide, so thin lines are easy to click or tap.
      id: "lines-hit",
      type: "line",
      filter: only("LineString"),
      paint: { "line-color": "#000000", "line-opacity": 0, "line-width": 20 },
    },
    {
      id: "points",
      type: "circle",
      filter: only("Point"),
      paint: {
        "circle-color": color,
        "circle-radius": ifSelected(11, 8),
        "circle-stroke-color": "#ffffff",
        "circle-stroke-width": 2,
      },
    },
    {
      id: "point-labels",
      type: "symbol",
      filter: only("Point"),
      layout: {
        "text-field": ["get", "name"],
        "text-size": 13,
        "text-anchor": "top",
        "text-offset": [0, 0.9],
        "text-optional": true,
      },
      paint: {
        "text-color": "#222222",
        "text-halo-color": "#ffffff",
        "text-halo-width": 1.5,
      },
    },
  ];
}
```

**`src/components/MapView.jsx`**

```jsx
import { useMemo } from "react";
import Map, {
  Layer,
  NavigationControl,
  ScaleControl,
  Source,
} from "react-map-gl/mapbox";
import "mapbox-gl/dist/mapbox-gl.css";
import { buildLayers, CLICKABLE } from "./layers";

const TOKEN = import.meta.env.VITE_MAPBOX_TOKEN;

export default function MapView({
  mapRef,
  bounds,
  features,
  basemap,
  selectedId,
  onSelect,
  children,
}) {
  const collection = useMemo(
    () => ({ type: "FeatureCollection", features }),
    [features],
  );
  const layers = useMemo(() => buildLayers(selectedId), [selectedId]);

  function handleClick(event) {
    const hit = event.features?.[0];
    if (!hit) return onSelect(null);
    // Points: anchor to the point itself. Lines and polygons: where you clicked.
    const at =
      hit.geometry.type === "Point"
        ? hit.geometry.coordinates
        : event.lngLat.toArray();
    // Every feature under the click, top first, each once. Phases of one place
    // often sit on the same spot, so the popup can offer the others.
    const ids = [...new Set(event.features.map((f) => f.properties.id))];
    onSelect(hit.properties.id, at, ids);
  }

  return (
    <Map
      ref={mapRef}
      initialViewState={{ bounds, fitBoundsOptions: { padding: 40 } }}
      mapStyle={basemap}
      mapboxAccessToken={TOKEN}
      interactiveLayerIds={CLICKABLE}
      onClick={handleClick}
      style={{ width: "100%", height: "100%" }}
    >
      <NavigationControl position="bottom-right" />
      <ScaleControl />
      <Source id="history" type="geojson" data={collection}>
        {layers.map((layer) => (
          <Layer key={layer.id} {...layer} />
        ))}
      </Source>
      {children}
    </Map>
  );
}
```

- Import from `react-map-gl/mapbox`. The older `react-map-gl` import no longer works.
- The selected feature turns yellow because each layer compares the feature's `id` with `selectedId`.
- A click collects **every** feature under the pointer. In exploration mode, the phases of one place often sit on the same spot (the rotunda, basilica and cathedral of St Vitus, for example), so the popup lists the others under "Also here".
- When the basemap changes, react-map-gl puts your layers back on top.
- Keep the Mapbox logo and attribution visible. Mapbox requires them.

## Step 16: Build the popup

**`src/components/FeaturePopup.jsx`**

```jsx
import { useState } from "react";
import { Popup } from "react-map-gl/mapbox";
import { useSpeech } from "../hooks/useSpeech";
import { formatYear } from "../lib/time";

function dateText({ kind, startYear, endYear, dateLabel }) {
  if (dateLabel) return dateLabel;
  if (endYear != null)
    return `${formatYear(startYear)} – ${formatYear(endYear)}`;
  return kind === "event"
    ? formatYear(startYear)
    : `From ${formatYear(startYear)}`;
}

export default function FeaturePopup({
  feature,
  content,
  base,
  at,
  alsoHere = [],
  onSwitch,
  inItinerary,
  onToggleItinerary,
  onClose,
}) {
  const [photo, setPhoto] = useState(0);
  const { name } = feature.properties;
  const { description, images = [], sources = [], visit } = content ?? {};
  const image = images[photo];
  const speech = useSpeech();

  // What "Listen" reads: the name, date, description and visiting tip.
  // Sources and photo captions are left out.
  function listen() {
    speech.speak([
      `${name}.`,
      `${dateText(feature.properties)}.`,
      description,
      visit && `Visiting tip: ${visit}`,
    ]);
  }

  return (
    <Popup
      longitude={at[0]}
      latitude={at[1]}
      onClose={onClose}
      closeOnClick={false}
      maxWidth="340px"
    >
      <article className="popup">
        <h2>{name}</h2>
        <p className="muted">{dateText(feature.properties)}</p>
        <div className="row popup-actions">
          <button
            className="itinerary-button"
            aria-pressed={inItinerary}
            onClick={onToggleItinerary}
          >
            {inItinerary
              ? "✓ In your itinerary (remove)"
              : "+ Add to itinerary"}
          </button>
          {speech.supported && description && (
            <button
              className="listen-button"
              aria-pressed={speech.speaking}
              aria-label={speech.speaking ? "Stop reading aloud" : "Read aloud"}
              onClick={speech.speaking ? speech.stop : listen}
            >
              {speech.speaking ? "■ Stop" : "🔊 Listen"}
            </button>
          )}
        </div>

        {image && (
          <figure>
            <img src={`${base}/images/${image.file}`} alt={image.caption} />
            <figcaption>
              <strong>
                {image.type === "historical" ? "Historical" : "Modern"}:
              </strong>{" "}
              {image.caption}{" "}
              <span className="muted">
                ({image.credit}, {image.license})
              </span>
            </figcaption>
            {images.length > 1 && (
              <div className="row">
                <button
                  disabled={photo === 0}
                  onClick={() => setPhoto(photo - 1)}
                >
                  Previous
                </button>
                <span>
                  {photo + 1} / {images.length}
                </span>
                <button
                  disabled={photo === images.length - 1}
                  onClick={() => setPhoto(photo + 1)}
                >
                  Next
                </button>
              </div>
            )}
          </figure>
        )}

        <p>{description ?? "No description yet."}</p>
        {visit && (
          <p>
            <strong>Visiting:</strong> {visit}
          </p>
        )}
        {sources.length > 0 && (
          <p className="muted">Sources: {sources.join("; ")}</p>
        )}

        {alsoHere.length > 0 && (
          <p className="also-here">
            Also here:{" "}
            {alsoHere.map((f, i) => (
              <span key={f.properties.id}>
                {i > 0 && ", "}
                <button
                  className="link"
                  onClick={() => onSwitch(f.properties.id)}
                >
                  {f.properties.name}
                </button>
              </span>
            ))}
          </p>
        )}
      </article>
    </Popup>
  );
}
```

The popup works the same in both modes. "Also here" lists other features at the same spot, and clicking one switches the popup to it.

**Listen** reads the feature's name, date, description and visiting tip aloud. Sources and photo captions are left out. While it reads, the button becomes **Stop**. Closing the popup, or switching to another feature, stops the reading. The button only appears when the feature has a description and the browser can speak.

## Step 17: Build the story pane and controls

**`src/components/StoryPane.jsx`**

```jsx
import { changesIn, formatYear } from "../lib/time";

// Does this entry move the map? The introduction always shows the whole area.
function hasView(entry, step) {
  return !step || entry.focus?.length > 0 || entry.camera != null;
}

// The narrative beside the map, shown in chronology mode. It follows the time slider.
export default function StoryPane({
  story,
  step,
  eras,
  features,
  onPick,
  onReturnToView,
}) {
  const entry = step ?? story.intro;
  const era =
    step && eras.find((e) => step.year >= e.startYear && step.year < e.endYear);
  const { started, ended } = step
    ? changesIn(features, step.year)
    : { started: [], ended: [] };

  return (
    <aside className="story" aria-live="polite">
      {step && (
        <p className="story-date">
          <strong>{step.dateLabel ?? formatYear(step.year)}</strong>
          {era && <span className="muted"> · {era.label}</span>}
        </p>
      )}
      <h2>{entry.title}</h2>
      {entry.text.map((paragraph, i) => (
        <p key={i}>{paragraph}</p>
      ))}

      {hasView(entry, step) && (
        <button className="return-view" onClick={onReturnToView}>
          Return to this view
        </button>
      )}

      {!step && (
        <p className="muted">
          Move the time slider, or press Next, to step through the history.
        </p>
      )}

      {(started.length > 0 || ended.length > 0) && (
        <section className="story-changes">
          <h3>On the map</h3>
          <ul>
            {started.map((f) => (
              <li key={f.properties.id}>
                New:{" "}
                <button className="link" onClick={() => onPick(f)}>
                  {f.properties.name}
                </button>
              </li>
            ))}
            {ended.map((f) => (
              <li key={f.properties.id} className="muted">
                Gone: {f.properties.name}
              </li>
            ))}
          </ul>
        </section>
      )}
    </aside>
  );
}
```

The pane appears only in chronology mode. It shows the introduction first, then the current step's narrative once the slider is moved. **Return to this view** flies the map back to the step's view after the visitor has moved around. It only appears when the step has a view. Below the narrative, "On the map" lists what appeared and disappeared in that year. Clicking a name there opens that feature's popup. It is the only way the pane opens a popup, and only because the reader chose to click.

**`src/components/TimelineControls.jsx`**

```jsx
import { formatYear } from "../lib/time";

// The time slider at the bottom of the map, shown in chronology mode.
export default function TimelineControls({ timeline, steps }) {
  const { index, last, year, isPlaying } = timeline;
  const atStart = index === null;

  return (
    <section className="panel timeline" aria-label="Time slider">
      <div className="row">
        <strong className="year">
          {atStart ? "Introduction" : formatYear(year)}
        </strong>
        <span className="muted">
          {atStart ? "" : `Step ${index + 1} of ${steps.length}`}
        </span>
      </div>

      {/* The far left of the slider is the introduction, then one stop per story year. */}
      <input
        type="range"
        aria-label="Choose a year"
        min={-1}
        max={last}
        value={index ?? -1}
        onChange={(e) => {
          const value = Number(e.target.value);
          if (value < 0) timeline.toStart();
          else timeline.goTo(value);
        }}
      />
      <div className="row ends muted">
        <span>Intro</span>
        <span>{formatYear(steps[last])}</span>
      </div>

      <div className="row">
        <button onClick={timeline.previous} disabled={atStart}>
          Back
        </button>
        <button onClick={isPlaying ? timeline.pause : timeline.play}>
          {isPlaying ? "Pause" : "Play"}
        </button>
        <button onClick={timeline.next} disabled={index === last}>
          Next
        </button>
      </div>
    </section>
  );
}
```

The slider appears only in chronology mode. Its far left is the introduction, and each stop after it is one year from the story.

**`src/components/ItineraryPanel.jsx`**

```jsx
import { CATEGORIES } from "../lib/categories";
import { formatYear } from "../lib/time";

// The visitor's list of places to see, in a panel over the map.
export default function ItineraryPanel({
  itinerary,
  features,
  visibleIds,
  year,
  onlyItinerary,
  onOnlyItinerary,
  onPick,
  onClose,
}) {
  const items = itinerary.ids.map((id) =>
    features.find((f) => f.properties.id === id),
  );
  const hidden = items.filter((f) => !visibleIds.has(f.properties.id)).length;

  return (
    <section className="panel itinerary" aria-label="Itinerary">
      <div className="row spread">
        <h2>Your itinerary</h2>
        <button onClick={onClose} aria-label="Close itinerary">
          ✕
        </button>
      </div>

      {items.length === 0 ? (
        <p className="muted">
          Click a feature on the map, then "Add to itinerary" in its popup.
        </p>
      ) : (
        <>
          <label className="row">
            <input
              type="checkbox"
              checked={onlyItinerary}
              onChange={(e) => onOnlyItinerary(e.target.checked)}
            />
            Show only my itinerary on the map
          </label>

          <ol>
            {items.map((f) => {
              const onMap = visibleIds.has(f.properties.id);
              return (
                <li key={f.properties.id}>
                  <span
                    className="swatch"
                    style={{
                      background: CATEGORIES[f.properties.category]?.color,
                    }}
                  />
                  <span className="grow">
                    {onMap ? (
                      <button className="link" onClick={() => onPick(f)}>
                        {f.properties.name}
                      </button>
                    ) : (
                      <span className="muted">{f.properties.name}</span>
                    )}
                  </span>
                  <button
                    onClick={() => itinerary.remove(f.properties.id)}
                    aria-label={`Remove ${f.properties.name}`}
                  >
                    Remove
                  </button>
                </li>
              );
            })}
          </ol>

          {hidden > 0 && (
            <p className="muted">
              {hidden} {hidden === 1 ? "item is" : "items are"} not on the map
              in {formatYear(year)}. Move the time slider, or leave chronology
              mode, to see {hidden === 1 ? "it" : "them"}.
            </p>
          )}

          <button
            onClick={() => {
              if (confirm("Remove everything from your itinerary?"))
                itinerary.clear();
            }}
          >
            Clear itinerary
          </button>
        </>
      )}
    </section>
  );
}
```

**`src/components/LocationButton.jsx`**

```jsx
import { useEffect, useRef } from "react";
import { Marker } from "react-map-gl/mapbox";

function isInside([lng, lat], [west, south, east, north]) {
  return lng >= west && lng <= east && lat >= south && lat <= north;
}

// Distance in km between two [lng, lat] points.
function kmBetween([lng1, lat1], [lng2, lat2]) {
  const rad = Math.PI / 180;
  const a =
    Math.sin(((lat2 - lat1) * rad) / 2) ** 2 +
    Math.cos(lat1 * rad) *
      Math.cos(lat2 * rad) *
      Math.sin(((lng2 - lng1) * rad) / 2) ** 2;
  return 12742 * Math.asin(Math.sqrt(a));
}

// The button that turns GPS location on and off, and the note beside it.
export function LocationButton({ location, mapRef, bounds }) {
  const { on, position, error } = location;
  const here = position && [position.lng, position.lat];
  const inside = here && isInside(here, bounds);
  const movedTo = useRef(false);

  // The first time a position arrives, move the map there, but only if the
  // visitor is inside this map's area. Otherwise leave the map alone.
  useEffect(() => {
    if (!on) movedTo.current = false;
    else if (inside && !movedTo.current) {
      movedTo.current = true;
      mapRef.current?.easeTo({
        center: here,
        zoom: Math.max(mapRef.current.getZoom(), 16),
      });
    }
  }, [on, inside, here, mapRef]);

  let note = null;
  if (error) note = error;
  else if (on && !position) note = "Finding your location…";
  else if (position && !inside) {
    const center = [(bounds[0] + bounds[2]) / 2, (bounds[1] + bounds[3]) / 2];
    note = `You are about ${Math.round(kmBetween(here, center)).toLocaleString()} km from this map's area.`;
  }

  return (
    <div className="locate">
      <button
        className="panel locate-button"
        aria-pressed={on}
        onClick={location.toggle}
      >
        {on ? "Hide my location" : "Show my location"}
      </button>
      {note && <p className="panel locate-note">{note}</p>}
    </div>
  );
}

// The blue dot on the map.
export function LocationDot({ position }) {
  if (!position) return null;
  return (
    <Marker longitude={position.lng} latitude={position.lat}>
      <div
        className="user-dot"
        title={`Your location (accurate to about ${Math.round(position.accuracy)} m)`}
      />
    </Marker>
  );
}
```

**Show my location** turns GPS on and off. If the visitor is inside the map's area, the map moves to them once, then leaves them free to pan. If they are elsewhere, the map stays put and a note says how far away they are. If the browser blocks location, the note says how to allow it.

**`src/components/CopyViewButton.jsx`**

```jsx
import { useState } from "react";
import { currentCamera } from "../lib/camera";

// For map makers only: appears when running `npm run dev`, never on the live site.
// Pan, zoom and tilt the map to the view you want for a story step, press this,
// and paste the result into that step in story.json.
export default function CopyViewButton({ mapRef }) {
  const [copied, setCopied] = useState(false);
  if (!import.meta.env.DEV) return null;

  async function copy() {
    const text = `"camera": ${JSON.stringify(currentCamera(mapRef.current))}`;
    try {
      await navigator.clipboard.writeText(text);
    } catch {
      window.prompt("Copy this into story.json:", text);
    }
    setCopied(true);
    setTimeout(() => setCopied(false), 1500);
  }

  return (
    <button className="panel copy-view" onClick={copy}>
      {copied ? "Copied" : "Copy map view (dev)"}
    </button>
  );
}
```

This is the helper for setting step views (Step 10). It only appears while you run `npm run dev`.

**How the itinerary works:**

- The popup's **Add to itinerary** button adds the feature, and changes to **In your itinerary (remove)** so the same button removes it.
- The **Itinerary** button, below the map's title, opens the panel. It shows how many items you have.
- **Show only my itinerary on the map** hides every other feature, in either mode. In chronology mode the time slider still applies: an item that doesn't exist in the chosen year stays hidden, and the panel says how many items that affects. The story pane is never filtered.
- Clicking an item's name moves the map to it and opens its popup.

**`src/components/BasemapSwitcher.jsx`**

```jsx
import { BASEMAPS } from "../lib/basemaps";

export default function BasemapSwitcher({ value, onChange }) {
  return (
    <fieldset>
      <legend>Basemap</legend>
      {BASEMAPS.map(({ label, url }) => (
        <label key={url}>
          <input
            type="radio"
            name="basemap"
            checked={value === url}
            onChange={() => onChange(url)}
          />
          {label}
        </label>
      ))}
    </fieldset>
  );
}
```

**`src/components/Legend.jsx`**

```jsx
import { CATEGORIES } from "../lib/categories";

// Lists only the categories this map actually uses.
export default function Legend({ features }) {
  const used = new Set(features.map((f) => f.properties.category));
  return (
    <fieldset>
      <legend>Legend</legend>
      {Object.entries(CATEGORIES)
        .filter(([key]) => used.has(key))
        .map(([key, { label, color }]) => (
          <div key={key} className="legend-item">
            <span className="swatch" style={{ background: color }} />
            {label}
          </div>
        ))}
    </fieldset>
  );
}
```

## Step 18: Connect the pages and test

**`src/pages/MapPage.jsx`**

```jsx
import { useEffect, useMemo, useRef, useState } from "react";
import { Link, useParams } from "react-router";
import BasemapSwitcher from "../components/BasemapSwitcher";
import CopyViewButton from "../components/CopyViewButton";
import FeaturePopup from "../components/FeaturePopup";
import ItineraryPanel from "../components/ItineraryPanel";
import Legend from "../components/Legend";
import { LocationButton, LocationDot } from "../components/LocationButton";
import MapView from "../components/MapView";
import StoryPane from "../components/StoryPane";
import TimelineControls from "../components/TimelineControls";
import { useItinerary } from "../hooks/useItinerary";
import { useMapData } from "../hooks/useMapData";
import { useTimeline } from "../hooks/useTimeline";
import { useUserLocation } from "../hooks/useUserLocation";
import { BASEMAPS } from "../lib/basemaps";
import { viewFor } from "../lib/camera";
import { centerOf } from "../lib/geometry";
import { isVisible } from "../lib/time";

export default function MapPage() {
  const { slug } = useParams();
  const { data, error } = useMapData(slug);

  if (error)
    return (
      <p className="message">
        {error.message}. <Link to="/">All maps</Link>
      </p>
    );
  if (!data) return <p className="message">Loading…</p>;
  return <HistoryMap key={slug} slug={slug} {...data} />;
}

function HistoryMap({ slug, base, config, story, content, features }) {
  const mapRef = useRef(null);
  const [basemap, setBasemap] = useState(BASEMAPS[0].url);
  const [selection, setSelection] = useState(null); // { id, at: [lng, lat], ids: [all under the click] }
  const itinerary = useItinerary(slug, features);
  const [showItinerary, setShowItinerary] = useState(false);
  const [onlyItinerary, setOnlyItinerary] = useState(false);
  const location = useUserLocation();

  // Exploration mode (the default) shows every feature.
  // Chronology mode shows the time slider and the story pane.
  const [chronology, setChronology] = useState(false);
  const steps = useMemo(() => story.steps.map((s) => s.year), [story]);
  const timeline = useTimeline(steps);
  const year = chronology ? timeline.year : null;
  const step =
    chronology && timeline.index !== null ? story.steps[timeline.index] : null;

  function toggleChronology() {
    timeline.toStart(); // always begin at the introduction, and stop playing on exit
    setChronology(!chronology);
  }

  // What exists in the chosen year (everything, if no year is chosen).
  const inYear = useMemo(
    () => features.filter((f) => isVisible(f.properties, year)),
    [features, year],
  );
  const inYearIds = useMemo(
    () => new Set(inYear.map((f) => f.properties.id)),
    [inYear],
  );

  // What the map draws: the same, or only itinerary items if that filter is on.
  const filterOn = onlyItinerary && itinerary.ids.length > 0;
  const visible = filterOn
    ? inYear.filter((f) => itinerary.has(f.properties.id))
    : inYear;
  const visibleById = new Map(visible.map((f) => [f.properties.id, f]));

  // Look the feature up in our own data, and only while it is on the map.
  const selected = visibleById.get(selection?.id);
  const alsoHere = (selection?.ids ?? [])
    .filter((id) => id !== selection.id)
    .map((id) => visibleById.get(id))
    .filter(Boolean);

  // The story pane opening or closing changes the map's width. Tell the map.
  useEffect(() => {
    mapRef.current?.resize();
  }, [chronology]);

  // In chronology mode, each time the step changes, fly the map to the view
  // set for it in story.json (see lib/camera.js). The visitor can still pan
  // and zoom freely afterwards. This never opens a popup.
  function flyToStep() {
    const map = mapRef.current;
    if (!map) return;
    const entry = step ?? story.intro;
    const view = viewFor(map, entry, features, step ? null : config.bounds);
    if (view) map.flyTo({ ...view, duration: 2000 });
  }

  useEffect(() => {
    if (chronology) flyToStep();
    // Run only when the step or mode changes, not on every render.
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [chronology, step]);

  function pickFeature(feature) {
    const at = centerOf(feature);
    timeline.pause();
    setSelection({
      id: feature.properties.id,
      at,
      ids: [feature.properties.id],
    });
    mapRef.current?.easeTo({ center: at });
  }

  return (
    <main className={chronology ? "map-page chronology" : "map-page"}>
      {chronology && (
        <StoryPane
          story={story}
          step={step}
          eras={config.eras}
          features={inYear}
          onPick={pickFeature}
          onReturnToView={flyToStep}
        />
      )}

      <div className="map-area">
        <MapView
          mapRef={mapRef}
          bounds={config.bounds}
          features={visible}
          basemap={basemap}
          selectedId={selected?.properties.id}
          onSelect={(id, at, ids) => setSelection(id ? { id, at, ids } : null)}
        >
          {selected && (
            <FeaturePopup
              key={selected.properties.id}
              feature={selected}
              content={content[selected.properties.id]}
              base={base}
              at={selection.at}
              alsoHere={alsoHere}
              onSwitch={(id) => setSelection({ ...selection, id })}
              inItinerary={itinerary.has(selected.properties.id)}
              onToggleItinerary={() => itinerary.toggle(selected.properties.id)}
              onClose={() => setSelection(null)}
            />
          )}
          <LocationDot position={location.position} />
        </MapView>

        <LocationButton
          location={location}
          mapRef={mapRef}
          bounds={config.bounds}
        />
        <CopyViewButton mapRef={mapRef} />

        <header className="panel title">
          <Link to="/">All maps</Link>
          <h1>{config.title}</h1>
          <button
            className="mode-button"
            aria-pressed={chronology}
            onClick={toggleChronology}
          >
            {chronology ? "Exit chronology mode" : "Chronology mode"}
          </button>
        </header>

        {showItinerary ? (
          <ItineraryPanel
            itinerary={itinerary}
            features={features}
            visibleIds={inYearIds}
            year={year}
            onlyItinerary={onlyItinerary}
            onOnlyItinerary={setOnlyItinerary}
            onPick={pickFeature}
            onClose={() => setShowItinerary(false)}
          />
        ) : (
          <button
            className="panel itinerary-toggle"
            onClick={() => setShowItinerary(true)}
          >
            Itinerary ({itinerary.ids.length}){filterOn && " · filtered"}
          </button>
        )}

        <aside className="panel side">
          <BasemapSwitcher value={basemap} onChange={setBasemap} />
          <Legend features={features} />
        </aside>

        {chronology && <TimelineControls timeline={timeline} steps={steps} />}
      </div>
    </main>
  );
}
```

`MapPage` holds the two modes:

|                      | Exploration mode               | Chronology mode                            |
| -------------------- | ------------------------------ | ------------------------------------------ |
| Starts               | When the map opens             | When you press **Chronology mode**         |
| Features on the map  | All of them                    | Those that exist in the chosen year        |
| Time slider          | Hidden                         | At the bottom of the map                   |
| Story pane           | Hidden. The map fills the page | Open at the side (below the map on phones) |
| Popups and itinerary | Yes                            | Yes                                        |

Turning chronology mode on always starts at the introduction. Turning it off stops Play, hides the slider and pane, and brings every feature back. The map is resized each time, because the pane changes the space it has.

In chronology mode, `flyToStep` runs each time the step changes. It asks `viewFor` (Step 13) for the step's view and flies there. Nothing stops the visitor moving the map afterwards.

**`src/pages/Gallery.jsx`**

```jsx
import { useEffect, useState } from "react";
import { Link } from "react-router";

export default function Gallery() {
  const [maps, setMaps] = useState([]);

  useEffect(() => {
    async function load() {
      const slugs = await fetch("/maps/index.json").then((r) => r.json());
      const configs = await Promise.all(
        slugs.map((slug) =>
          fetch(`/maps/${slug}/map.json`).then((r) => r.json()),
        ),
      );
      setMaps(configs.map((config, i) => ({ ...config, slug: slugs[i] })));
    }
    load().catch(console.error);
  }, []);

  return (
    <main className="gallery">
      <h1>History Maps</h1>
      {maps.map(({ slug, title, summary }) => (
        <Link key={slug} to={`/maps/${slug}`} className="card">
          <h2>{title}</h2>
          <p>{summary}</p>
        </Link>
      ))}
    </main>
  );
}
```

**`src/App.jsx`** (replace everything)

```jsx
import { Route, Routes } from "react-router";
import Gallery from "./pages/Gallery";
import MapPage from "./pages/MapPage";

export default function App() {
  return (
    <Routes>
      <Route path="/" element={<Gallery />} />
      <Route path="/maps/:slug" element={<MapPage />} />
      <Route path="*" element={<p className="message">Page not found.</p>} />
    </Routes>
  );
}
```

**`src/main.jsx`** (replace everything)

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { BrowserRouter } from "react-router";
import App from "./App";
import "./index.css";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </StrictMode>,
);
```

**`src/index.css`** (replace everything)

```css
* {
  box-sizing: border-box;
}
html,
body,
#root {
  height: 100%;
  margin: 0;
}
body {
  font-family: system-ui, sans-serif;
  color: #222;
}
h1,
h2,
h3 {
  font-family: Georgia, serif;
  margin: 0;
}

.muted {
  color: #666;
  font-size: 0.85rem;
}
.message {
  padding: 2rem;
}
.row {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}
.link {
  background: none;
  border: 0;
  padding: 0;
  color: #1a5fb4;
  text-decoration: underline;
  cursor: pointer;
  font: inherit;
}

/* Exploration mode: the map fills the page.
   Chronology mode: story pane on the left, map on the right. */
.map-page {
  display: grid;
  grid-template-columns: 1fr;
  height: 100%;
}
.map-page.chronology {
  grid-template-columns: 380px 1fr;
}
.map-area {
  position: relative;
  min-height: 0;
}

.story {
  overflow-y: auto;
  padding: 1rem 1.25rem 2rem;
  border-right: 1px solid #ddd;
  background: #fbf8f2;
  line-height: 1.55;
}
.story h2 {
  font-size: 1.3rem;
  margin-bottom: 0.5rem;
}
.story-date {
  margin: 0 0 0.25rem;
  font-size: 1.1rem;
}
.story-changes {
  margin-top: 1.25rem;
  padding-top: 0.75rem;
  border-top: 1px solid #ddd;
  font-size: 0.9rem;
}
.story-changes h3 {
  font-size: 1rem;
}
.story-changes ul {
  margin: 0.25rem 0;
  padding-left: 1.25rem;
}

.panel {
  position: absolute;
  z-index: 1;
  background: rgb(255 255 255 / 0.95);
  border-radius: 8px;
  padding: 0.75rem 1rem;
  box-shadow: 0 2px 8px rgb(0 0 0 / 0.2);
}
.title {
  top: 1rem;
  left: 1rem;
  max-width: calc(100% - 2rem);
}
.title h1 {
  font-size: 1.3rem;
  margin: 0.15rem 0 0.5rem;
}
.mode-button {
  font: inherit;
  font-weight: bold;
  padding: 0.4rem 0.8rem;
  cursor: pointer;
  border-radius: 6px;
  border: 1px solid #7a5c2e;
  background: #fff;
  color: #7a5c2e;
}
.mode-button[aria-pressed="true"] {
  background: #7a5c2e;
  color: #fff;
}
.side {
  top: 1rem;
  right: 1rem;
  font-size: 0.85rem;
}
.side fieldset {
  border: 0;
  padding: 0;
  margin: 0 0 0.5rem;
}
.side legend {
  font-weight: bold;
  padding: 0;
}
.side label,
.legend-item {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  margin-top: 0.25rem;
}
.swatch {
  width: 14px;
  height: 14px;
  border-radius: 50%;
}

.timeline {
  bottom: 2rem;
  left: 50%;
  transform: translateX(-50%);
  width: min(440px, calc(100% - 2rem));
}
.timeline input {
  width: 100%;
  margin-bottom: 0;
}
.timeline .ends {
  justify-content: space-between;
  margin-bottom: 0.5rem;
}
.year {
  font-family: Georgia, serif;
  font-size: 1.5rem;
}

.popup {
  max-height: 340px;
  overflow-y: auto;
  font-size: 0.9rem;
  line-height: 1.4;
}
.popup h2 {
  font-size: 1.1rem;
  padding-right: 1rem;
}
.popup p {
  margin: 0.4rem 0;
}
.popup figure {
  margin: 0.5rem 0;
}
.popup img {
  width: 100%;
  max-height: 200px;
  object-fit: cover;
  border-radius: 4px;
}
.popup figcaption {
  font-size: 0.8rem;
}
.popup-actions {
  flex-wrap: wrap;
  margin: 0.25rem 0;
}
.popup-actions .itinerary-button {
  margin: 0;
}
.listen-button[aria-pressed="true"] {
  background: #7a5c2e;
  color: #fff;
  border-color: #7a5c2e;
}
.also-here {
  border-top: 1px solid #ddd;
  padding-top: 0.4rem;
  font-size: 0.85rem;
}

.gallery {
  max-width: 720px;
  margin: 0 auto;
  padding: 2rem 1rem;
}
.card {
  display: block;
  margin-top: 1rem;
  padding: 1rem;
  border: 1px solid #ddd;
  border-radius: 8px;
  color: inherit;
  text-decoration: none;
}
.card:hover {
  border-color: #888;
}

/* Your location, and the dev-only view copier */
.locate {
  position: absolute;
  right: 1rem;
  bottom: 7.5rem;
  z-index: 1;
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.4rem;
}
.locate .panel {
  position: static;
}
.locate-button {
  font: inherit;
  cursor: pointer;
  padding: 0.45rem 0.8rem;
  border: 0;
}
.locate-button[aria-pressed="true"] {
  background: #1a73e8;
  color: #fff;
}
.locate-note {
  margin: 0;
  max-width: 240px;
  font-size: 0.85rem;
  padding: 0.5rem 0.75rem;
}
.user-dot {
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: #1a73e8;
  border: 3px solid #fff;
  box-shadow: 0 0 0 6px rgb(26 115 232 / 0.25);
}
.copy-view {
  left: 1rem;
  bottom: 4.5rem;
  font: inherit;
  font-size: 0.8rem;
  cursor: pointer;
  padding: 0.35rem 0.6rem;
  border: 1px dashed #999;
}
.return-view {
  margin: 0.25rem 0 0.75rem;
  font-size: 0.85rem;
}

/* Popups sit above the panels */
.mapboxgl-popup {
  z-index: 2;
}

/* Itinerary */
.itinerary-button {
  margin: 0.25rem 0;
}
.itinerary-toggle {
  top: 8.5rem;
  left: 1rem;
  font: inherit;
  font-weight: bold;
  cursor: pointer;
  padding: 0.5rem 0.9rem;
  border: 0;
}
.itinerary {
  top: 8.5rem;
  left: 1rem;
  width: min(320px, calc(100% - 2rem));
  max-height: calc(100% - 17rem);
  overflow-y: auto;
  font-size: 0.9rem;
}
.itinerary h2 {
  font-size: 1.1rem;
}
.itinerary ol {
  padding-left: 1.25rem;
}
.itinerary li {
  margin: 0.35rem 0;
}
.itinerary li,
.itinerary label {
  display: flex;
  align-items: center;
  gap: 0.4rem;
}
.itinerary li .swatch {
  flex: none;
}
.spread {
  justify-content: space-between;
}
.grow {
  flex: 1;
}

/* Phones: map on top, story underneath */
@media (max-width: 700px) {
  .map-page.chronology {
    grid-template-columns: 1fr;
    grid-template-rows: 60% 40%;
  }
  .title {
    padding: 0.5rem 0.75rem;
  }
  .title h1 {
    font-size: 1.1rem;
  }
  .itinerary-toggle,
  .itinerary {
    top: 7.25rem;
  }
  .map-area {
    order: -1;
  }
  .story {
    border-right: 0;
    border-top: 1px solid #ddd;
  }
  .side {
    display: none;
  }
  .locate {
    top: 1rem;
    bottom: auto;
  }
  .locate-note {
    max-width: 40vw;
  }
  .copy-view {
    display: none;
  }
  .itinerary {
    max-height: calc(100% - 9rem);
  }
  .chronology .itinerary {
    max-height: calc(100% - 15rem);
  }
  .timeline {
    bottom: 1.75rem;
    padding: 0.5rem 0.75rem;
  }
  .mapboxgl-ctrl-group,
  .mapboxgl-ctrl-scale {
    display: none;
  } /* pinch to zoom */
}
```

In `index.html`, change the `<title>` to `History Maps`.

### Test it

Run `npm run dev`, open `http://localhost:5173` and check:

**Exploration mode**

- [ ] The start page lists Prague, and clicking it opens the map
- [ ] The map fills the page. There is no time slider and no story pane
- [ ] Every starter feature is on the map, including both bridges
- [ ] The map pans and zooms
- [ ] Clicking a point, a bridge and the Old Town area each turns it yellow and opens a popup
- [ ] Clicking the St Vitus point lists the other two phases under "Also here", and clicking one switches the popup to it
- [ ] Clicking empty map closes the popup and removes the highlight
- [ ] All three basemaps work, and your features stay visible on each

**Chronology mode**

- [ ] **Chronology mode** opens the story pane with the introduction, and shows the time slider
- [ ] Next and the slider move through 880, 930, 1060, 1170, 1230, 1342, 1344, 1357, 1618 and 1989, and the pane shows each year's narrative
- [ ] At 1344, the pane says work began on the Gothic cathedral, the cathedral replaces the basilica on the map, and the map moves to it
- [ ] At 1618, the map flies to Prague Castle, zoomed in, turned slightly and tilted (the `camera` example)
- [ ] You can then pan and zoom freely. **Return to this view** flies back, and so does leaving 1618 and coming back to it
- [ ] At 1342, the pane lists "Gone: Judith Bridge", and the map centers on where it stood (a `camera`-only example)
- [ ] Moving the slider **never** opens a popup, but clicking a feature still does
- [ ] Back, Play and Pause work. The slider's far left returns to the introduction
- [ ] **Exit chronology mode** hides the slider and pane, and every feature comes back. The map fills the page again

**Itinerary (try in both modes)**

- [ ] In a popup, **Add to itinerary** changes to **In your itinerary (remove)**, and the Itinerary button's count goes up
- [ ] The itinerary panel lists your items. Clicking one opens its popup, and **Remove** takes it off
- [ ] **Show only my itinerary on the map** hides everything else, and unticking it brings it back
- [ ] In chronology mode with the filter on, moving the slider to a year before your items existed hides them, and the panel says so
- [ ] After reloading the page, your itinerary is still there

**Read aloud**

- [ ] The Charles Bridge popup has a **Listen** button. Pressing it reads the name, date, description and visiting tip aloud
- [ ] While reading, the button shows **Stop**, and pressing it stops the reading
- [ ] Closing the popup stops the reading
- [ ] Features with no description yet have no **Listen** button

**Your location** (on your computer: the browser uses its rough network location)

- [ ] **Show my location** asks for permission. If you allow it, a note says how far you are from Prague, and the map doesn't move
- [ ] If you block it, the note says how to allow it
- [ ] **Hide my location** removes the dot and the note
- [ ] While running `npm run dev`, **Copy map view (dev)** copies the current view, ready to paste into `story.json`

**Phones**

- [ ] In a narrow window (or on a phone), chronology mode puts the map on top and the story underneath
- [ ] Two test photos, once added to `content.json` and `images/`, show in the popup with Previous and Next
- [ ] **Person B:** after pulling `main`, your own map opens at `/maps/<map-name>`

**If the map is blank,** press F12 and read the Console. An error with 401 or 403 means the token is missing, wrong, or not allowed for this address.

## Step 19: Add the data checker

The checker reads every map folder and catches mistakes that are easy to make by hand: duplicate ids, misspelled categories, dates that end before they start, swapped coordinates, missing photos and missing photo credits. It also checks the story: steps in order, each year once, every `focus` feature on the map in that step's year, and `camera` settings within their ranges. It warns about steps with no `focus` or `camera`. It checks unfinished maps too, even if they're not on the start page yet.

**`scripts/validate-maps.js`**

```js
// Checks every map folder for mistakes. Run with: npm run validate
import { existsSync, readdirSync, readFileSync } from "node:fs";
import { CATEGORIES } from "../src/lib/categories.js";
import { buildSteps, isVisible } from "../src/lib/time.js";

const ROOT = "public/maps";
const FILES = {
  "points.geojson": "Point",
  "lines.geojson": "LineString",
  "polygons.geojson": "Polygon",
};
const errors = [];
const warnings = [];

function readJson(path) {
  try {
    return JSON.parse(readFileSync(path, "utf8"));
  } catch (error) {
    errors.push(`${path}: ${error.message}`);
    return null;
  }
}

function checkFeature(feature, where, expectedType, bounds, ids) {
  const p = feature.properties ?? {};
  const label = `${where} "${p.id ?? "no id"}"`;
  const fail = (message) => errors.push(`${label}: ${message}`);

  if (!p.id) fail("needs an id");
  else if (ids.has(p.id)) fail("id is used twice");
  ids.add(p.id);

  if (!p.name) fail("needs a name");
  if (!["place", "event"].includes(p.kind))
    fail('kind must be "place" or "event"');
  if (!(p.category in CATEGORIES)) fail(`unknown category "${p.category}"`);
  if (!Number.isInteger(p.startYear)) fail("startYear must be a whole number");
  if (p.endYear != null && !Number.isInteger(p.endYear))
    fail("endYear must be a whole number or null");
  if (p.endYear != null && p.endYear < p.startYear)
    fail("ends before it starts");
  if (p.kind === "place" && p.endYear === p.startYear)
    fail("a place cannot start and end in the same year");

  // ArcGIS Pro may save a shape as Multi... even when it has one part. Both work.
  const type = feature.geometry?.type;
  if (type !== expectedType && type !== `Multi${expectedType}`) {
    return fail(`geometry must be ${expectedType}, found ${type}`);
  }
  const numbers = feature.geometry.coordinates.flat(Infinity);
  const [west, south, east, north] = bounds;
  for (let i = 0; i < numbers.length; i += 2) {
    const [lng, lat] = [numbers[i], numbers[i + 1]];
    if (lng < west || lng > east || lat < south || lat > north) {
      return fail(
        `[${lng}, ${lat}] is outside the map bounds (swapped longitude and latitude?)`,
      );
    }
  }
}

function isText(value) {
  return (
    Array.isArray(value) &&
    value.length > 0 &&
    value.every((p) => typeof p === "string" && p)
  );
}

function checkCamera(label, camera, bounds) {
  if (camera == null) return;
  const { center, zoom, bearing, pitch, ...other } = camera;
  for (const key of Object.keys(other))
    errors.push(`${label}: camera has an unknown setting "${key}"`);
  if (center !== undefined) {
    const [lng, lat] = Array.isArray(center) ? center : [];
    const [west, south, east, north] = bounds;
    if (!(lng >= west && lng <= east && lat >= south && lat <= north)) {
      errors.push(
        `${label}: camera center must be [longitude, latitude] inside the map bounds`,
      );
    }
  }
  if (zoom !== undefined && !(zoom >= 0 && zoom <= 22))
    errors.push(`${label}: camera zoom must be 0 to 22`);
  if (bearing !== undefined && !(bearing >= -360 && bearing <= 360))
    errors.push(`${label}: camera bearing must be -360 to 360`);
  if (pitch !== undefined && !(pitch >= 0 && pitch <= 85))
    errors.push(`${label}: camera pitch must be 0 to 85`);
}

function checkStory(slug, story, features, bounds) {
  if (!story) return;
  const where = `${slug}/story.json`;
  if (!story.intro?.title || !isText(story.intro?.text)) {
    errors.push(
      `${where}: intro needs a title and text (a list of paragraphs)`,
    );
  }
  checkCamera(`${where} intro`, story.intro?.camera, bounds);
  if (!Array.isArray(story.steps) || story.steps.length === 0) {
    return errors.push(`${where}: needs at least one step`);
  }

  let previous = -Infinity;
  for (const step of story.steps) {
    const label = `${where} step ${step.year}`;
    if (!Number.isInteger(step.year))
      errors.push(`${label}: year must be a whole number`);
    else if (step.year <= previous)
      errors.push(`${label}: steps must be in order, each year once`);
    previous = step.year;
    if (!step.title) errors.push(`${label}: needs a title`);
    if (!isText(step.text))
      errors.push(`${label}: text must be a list of paragraphs`);
    checkCamera(label, step.camera, bounds);
    if (!step.focus?.length && step.camera == null) {
      warnings.push(
        `${label}: no focus or camera yet, so the map stays wherever it was`,
      );
    }
    for (const id of step.focus ?? []) {
      const feature = features.find((f) => f.properties?.id === id);
      if (!feature) errors.push(`${label}: focus "${id}" matches no feature`);
      else if (!isVisible(feature.properties, step.year)) {
        errors.push(
          `${label}: focus "${id}" is not on the map in ${step.year}`,
        );
      }
    }
  }

  // A feature that starts or ends between steps only shows up at the next step.
  const stepYears = new Set(story.steps.map((s) => s.year));
  for (const year of buildSteps(features)) {
    if (!stepYears.has(year)) {
      warnings.push(
        `${slug}: something on the map changes in ${year}, but the story has no step for that year`,
      );
    }
  }
}

// Check every map folder, including ones not yet listed in the gallery.
const listed = readJson(`${ROOT}/index.json`) ?? [];
const slugs = readdirSync(ROOT, { withFileTypes: true })
  .filter((entry) => entry.isDirectory())
  .map((entry) => entry.name);
for (const slug of listed) {
  if (!slugs.includes(slug))
    errors.push(
      `index.json lists "${slug}", but there is no folder with that name`,
    );
}
for (const slug of slugs) {
  if (!listed.includes(slug))
    warnings.push(
      `${slug} is not in index.json yet, so it is not in the gallery`,
    );
}

for (const slug of slugs) {
  const dir = `${ROOT}/${slug}`;
  const config = readJson(`${dir}/map.json`);
  const content = readJson(`${dir}/content.json`);
  if (!config || !content) continue;

  for (const key of ["title", "summary", "bounds", "eras"]) {
    if (!config[key]) errors.push(`${dir}/map.json: needs "${key}"`);
  }
  if (!config.bounds) continue;

  const ids = new Set();
  const features = [];
  for (const [file, type] of Object.entries(FILES)) {
    const collection = readJson(`${dir}/${file}`);
    for (const feature of collection?.features ?? []) {
      checkFeature(feature, `${slug}/${file}`, type, config.bounds, ids);
      features.push(feature);
    }
  }

  checkStory(slug, readJson(`${dir}/story.json`), features, config.bounds);

  for (const id of ids) {
    if (!content[id]?.description)
      warnings.push(`${slug} "${id}": no description yet`);
    if (!content[id]?.sources?.length)
      warnings.push(`${slug} "${id}": no sources yet`);
  }
  for (const [id, { images = [] }] of Object.entries(content)) {
    if (!ids.has(id))
      errors.push(`${slug}/content.json: "${id}" matches no feature`);
    for (const image of images) {
      if (!existsSync(`${dir}/images/${image.file}`))
        errors.push(`${slug} "${id}": missing photo ${image.file}`);
      for (const key of ["caption", "type", "credit", "license"]) {
        if (!image[key])
          errors.push(`${slug} "${id}": photo ${image.file} needs "${key}"`);
      }
    }
  }
}

warnings.forEach((w) => console.warn(`Warning: ${w}`));
errors.forEach((e) => console.error(`Error: ${e}`));
console.log(
  `Checked ${slugs.length} map(s): ${errors.length} error(s), ${warnings.length} warning(s)`,
);
process.exit(errors.length ? 1 : 0);
```

In `package.json`, change the `scripts` section to:

```json
"scripts": {
  "dev": "vite",
  "build": "vite build",
  "lint": "oxlint",
  "preview": "vite preview",
  "test": "vitest run",
  "validate": "node scripts/validate-maps.js",
  "check": "npm run validate && npm run lint && npm test && npm run build"
}
```

Run `npm run check` before each pull request. **Errors** must be fixed. **Warnings** list features that still need text or sources, so they double as your to-do list. The Prague starter data gives 16 warnings.

The build also notes that a file is larger than 500 kB. That is the Mapbox library, and it is fine for now.

## Step 20: Run the checks on GitHub

**`.github/workflows/check.yml`**

```yaml
name: Check
on:
  pull_request:
  push:
    branches: [main]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm run check
```

GitHub now runs the same checks on every pull request from either of you. Merge only when it shows a green check.

**Part 3 is done when** every box in Step 18 is checked and a pull request shows a green check.

---

# Part 4: Research and finish your map

> **Who:** Each of you, for your own map. Steps 21–26 are the same for every map. Prague appears as the example.

This will be the largest part of the work, and it is what makes the app worth using. Finish a first batch of about five features from start to end before doing the rest, so problems show up early.

A good routine is one branch per batch of features, such as `prague/castle-district`, merged when the batch is done.

## Step 21: Choose your features

Aim for about 25. A few places with good stories are better than many thin ones. Include:

- The main districts or areas, as polygons
- The key buildings and sites a visitor can still see, as points or polygons
- Routes, bridges, walls or railways, as lines
- A handful of turning-point events, as points
- At least one place that changed over time, using phases

At the same time, start a list of the **years for your story** (Step 25): the 10 to 20 moments a visitor should stop at. Most features will start in one of those years.

Write your list as a table like the Prague one below, and keep it in your map folder as `features.md` until it is done.

### Prague's feature list

The dates are **leads from general knowledge and need checking** against your sources.

| Feature                                     | Shape            | Kind            | Date to check                    |
| ------------------------------------------- | ---------------- | --------------- | -------------------------------- |
| Prague Castle                               | Polygon          | Place           | c. 880                           |
| Vyšehrad                                    | Polygon          | Place           | 10th century                     |
| St Vitus: rotunda, basilica, cathedral      | Point or polygon | Place, 3 phases | c. 930, 1060, 1344–1929          |
| Judith Bridge                               | Line             | Place           | c. 1170 – 1342                   |
| Old Town                                    | Polygon          | Place           | 1230s                            |
| Old Town walls                              | Line             | Place           | 13th century                     |
| Malá Strana (Lesser Town)                   | Polygon          | Place           | 1257                             |
| Old-New Synagogue                           | Point            | Place           | c. 1270                          |
| Hradčany                                    | Polygon          | Place           | c. 1320                          |
| Old Town Hall and Astronomical Clock        | Point            | Place           | 1338, 1410                       |
| New Town                                    | Polygon          | Place           | 1348                             |
| Charles University                          | Point            | Place           | 1348                             |
| Charles Bridge                              | Line             | Place           | 1357                             |
| First Defenestration                        | Point            | Event           | 1419                             |
| Second Defenestration                       | Point            | Event           | 1618                             |
| Old Town Square executions                  | Point            | Event           | 1621                             |
| St Nicholas Church, Malá Strana             | Point            | Place           | 1704–1755                        |
| Four towns united as one city               | Polygon          | Event           | 1784                             |
| National Theatre                            | Point            | Place           | 1881, reopened 1883 after a fire |
| Clearance of the Jewish Quarter             | Polygon          | Event           | From 1893                        |
| Czechoslovak independence, Wenceslas Square | Point            | Event           | 1918                             |
| Prague Uprising                             | Point            | Event           | 1945                             |
| Stalin Monument, Letná                      | Point            | Place           | 1955–1962                        |
| Warsaw Pact invasion                        | Point            | Event           | 1968                             |
| Velvet Revolution                           | Point or line    | Event           | 1989                             |

Two strong candidates lie outside the current Prague area: the Battle of White Mountain (1620) and the attack on Heydrich (1942). To include them, make `bounds` larger in `map.json`.

## Step 22: Research each feature

For each feature, record what it is, why it matters, its dates, what a visitor sees today, and where you learned it.

- Use at least **two sources** for each date. Sources really do disagree: the city's own history says Hradčany [emerged in the 1330s](https://praha.eu/web/eng/prague-historical), while Wikipedia's [history of Prague](https://en.wikipedia.org/wiki/History_of_Prague) gives 1320.
- When they disagree, choose the best-supported year for `startYear` and explain in `dateLabel` or the description.
- Use Wikipedia to find sources rather than as the only source.
- Write the text in your own words.

**Where to look, for any place:** the city or regional government's history pages, UNESCO listings, national heritage registers, university and museum websites, local archives, and historical newspapers.

**Prague:**

- [UNESCO: Historic Centre of Prague](https://whc.unesco.org/en/list/616)
- [City of Prague: short history in dates](https://praha.eu/w/short_history_of_prague_in_dates_700484)
- [Prague Geoportal: archival plans](https://geoportalpraha.cz/en/data-and-services/articles-and-projects/archivni-plany)
- [Prague Geoportal: historical aerial images](https://geoportalpraha.cz/en/data-and-services/articles-and-projects/ortofoto)

## Step 23: Digitize the shapes in ArcGIS Pro

### What you may trace from

This matters because you plan to sell the app. The rules are the same for every map.

| Source                                                                            | Can you trace it?                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| --------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Government open data** with a license that allows commercial use, such as CC BY | **Yes.** Credit it as its license requires. For Prague, the [city Geoportal](https://geoportalpraha.cz/en/data-and-services/open-data) is CC BY 4.0: credit "data base © IPR Praha"                                                                                                                                                                                                                                                                                                    |
| **Old printed maps**                                                              | Usually fine if the map itself is out of copyright. Check the terms of the library that scanned it                                                                                                                                                                                                                                                                                                                                                                                     |
| **Esri basemaps in ArcGIS Pro**, such as World Imagery                            | **Check first.** Esri says World Imagery [may be used for data collection and editing](https://community.esri.com/t5/imagery-and-remote-sensing/arcgis-online-basemap-imagery-licensing/m-p/257788), but what you may do with the result depends on your license and Esri's terms. Esri's [terms summary](https://www.esri.com/content/dam/arcgisonline/docs/tou_summary.pdf) also limits commercial use of Living Atlas content. Ask Esri before relying on it for a product you sell |
| **Mapbox maps and satellite**                                                     | **No.** The [Product Terms](https://www.mapbox.com/legal/product-terms) (section 1.6) allow tracing satellite imagery only for non-commercial use or for OpenStreetMap                                                                                                                                                                                                                                                                                                                 |
| **Google Maps or Google Earth**                                                   | Assume no                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **OpenStreetMap**                                                                 | Possible, but its license requires credit and can require you to share your resulting data under the same license. Avoid copying shapes from it unless you accept that                                                                                                                                                                                                                                                                                                                 |

**Person B:** search for your area's government open data or geoportal, and check its license allows commercial use. In the United States, for example, USGS historical topographic maps are public domain.

You can still **display** Mapbox basemaps under your shapes in the app. The limit is on tracing them. This is a summary, not legal advice, so check the terms again before you launch.

### How ArcGIS Pro fits in

The app reads GeoJSON files, but ArcGIS Pro edits best in a **file geodatabase**. So each map has both:

|           | Geodatabase (`prague.gdb`)                     | GeoJSON files (`points.geojson` and so on) |
| --------- | ---------------------------------------------- | ------------------------------------------ |
| Where     | `C:\projects\gis\`, **outside** the repository | Your map folder, inside the repository     |
| Used by   | ArcGIS Pro, for editing                        | The app, and GitHub                        |
| Backed up | Rebuild it any time from the GeoJSON files     | On GitHub                                  |

You edit in the geodatabase, then run a script that saves your edits into the GeoJSON files. **The GeoJSON files on GitHub are the official copy.** The geodatabase stays outside the repository because Git can't store it well.

Two small scripts move the shapes between the two. Create them in `scripts/arcgis/`.

**`scripts/arcgis/maps_common.py`**

```python
"""Shared settings for the ArcGIS Pro scripts. Not run on its own."""
import os
import re
import sys

REPO = os.path.dirname(os.path.dirname(os.path.dirname(os.path.abspath(__file__))))
GIS_FOLDER = os.path.join(os.path.dirname(REPO), "gis")  # C:\projects\gis

# Feature class name -> ArcGIS geometry type
LAYERS = {"points": "POINT", "lines": "POLYLINE", "polygons": "POLYGON"}

# The properties from PLAN.md Step 10: (name, type, length)
FIELDS = [
    ("id", "TEXT", 64),
    ("name", "TEXT", 200),
    ("kind", "TEXT", 10),
    ("category", "TEXT", 30),
    ("startYear", "LONG", None),
    ("endYear", "LONG", None),
    ("dateLabel", "TEXT", 100),
    ("placeId", "TEXT", 64),
]


def map_name():
    if len(sys.argv) != 2:
        sys.exit("Give the map's folder name, for example: prague")
    name = sys.argv[1]
    if not os.path.isdir(map_folder(name)):
        sys.exit(f"There is no folder public/maps/{name}")
    return name


def map_folder(name):
    return os.path.join(REPO, "public", "maps", name)


def gdb_path(name):
    return os.path.join(GIS_FOLDER, f"{name}.gdb")


def categories():
    """Read the category keys from src/lib/categories.js."""
    with open(os.path.join(REPO, "src", "lib", "categories.js"), encoding="utf-8") as f:
        return re.findall(r"^\s+(\w+): \{ label:", f.read(), flags=re.M)
```

**`scripts/arcgis/setup_gdb.py`**

```python
"""Create an ArcGIS Pro geodatabase for one map, filled from its GeoJSON files.

Run once per map, with ArcGIS Pro's Python (see PLAN.md Step 23):
    propy scripts/arcgis/setup_gdb.py prague
"""
import os

import arcpy

from maps_common import FIELDS, LAYERS, GIS_FOLDER, categories, gdb_path, map_folder, map_name

name = map_name()
gdb = gdb_path(name)
if arcpy.Exists(gdb):
    raise SystemExit(f"{gdb} already exists. Rename or delete it first if you really want a fresh one.")

os.makedirs(GIS_FOLDER, exist_ok=True)
arcpy.management.CreateFileGDB(GIS_FOLDER, f"{name}.gdb")

# Drop-down lists, so kind and category can only take allowed values.
arcpy.management.CreateDomain(gdb, "kinds", "Place or event", "TEXT", "CODED")
for value in ("place", "event"):
    arcpy.management.AddCodedValueToDomain(gdb, "kinds", value, value)
arcpy.management.CreateDomain(gdb, "categories", "Feature category", "TEXT", "CODED")
for value in categories():
    arcpy.management.AddCodedValueToDomain(gdb, "categories", value, value)

wgs84 = arcpy.SpatialReference(4326)
for layer, geometry in LAYERS.items():
    fc = os.path.join(gdb, layer)
    arcpy.management.CreateFeatureclass(gdb, layer, geometry, spatial_reference=wgs84)
    for field, field_type, length in FIELDS:
        arcpy.management.AddField(fc, field, field_type, field_length=length)
    arcpy.management.AssignDomainToField(fc, "kind", "kinds")
    arcpy.management.AssignDomainToField(fc, "category", "categories")

    # Copy in the features already in the map folder.
    geojson = os.path.join(map_folder(name), f"{layer}.geojson")
    temp = os.path.join(gdb, f"import_{layer}")
    arcpy.conversion.JSONToFeatures(geojson, temp, geometry)
    arcpy.management.Append(temp, fc, "NO_TEST")
    arcpy.management.Delete(temp)
    print(f"{layer}: {arcpy.management.GetCount(fc)[0]} features")

print(f"Created {gdb}")
```

**`scripts/arcgis/export_geojson.py`**

```python
"""Save one map's ArcGIS Pro edits into its GeoJSON files.

Save your edits in ArcGIS Pro first, then run (see PLAN.md Step 23):
    propy scripts/arcgis/export_geojson.py prague
"""
import os

import arcpy

from maps_common import LAYERS, gdb_path, map_folder, map_name

name = map_name()
gdb = gdb_path(name)
if not arcpy.Exists(gdb):
    raise SystemExit(f"No geodatabase at {gdb}. Run setup_gdb.py first.")

arcpy.env.overwriteOutput = True
for layer in LAYERS:
    out = os.path.join(map_folder(name), f"{layer}.geojson")
    arcpy.conversion.FeaturesToJSON(
        os.path.join(gdb, layer),
        out,
        True,   # formatted, so changes are easy to read on GitHub
        False,  # no Z values
        False,  # no M values
        True,   # GeoJSON
        True,   # convert to longitude and latitude (WGS84)
        False,  # use field names, not aliases
    )
    print(f"Saved {out}")

print("Now run: npm run validate")
```

The scripts use the Python that comes with ArcGIS Pro. To run it easily from the VS Code terminal (Git Bash), add this shortcut once per computer:

```bash
echo 'alias propy="\"/c/Program Files/ArcGIS/Pro/bin/Python/Scripts/propy.bat\""' >> ~/.bashrc
source ~/.bashrc
```

If ArcGIS Pro is installed somewhere else, change the path to match.

### Set up your geodatabase (once per map)

With your map's starter files merged (Step 11), run this from the project folder, using your map's folder name:

```bash
propy scripts/arcgis/setup_gdb.py prague
```

It works with a **Basic** ArcGIS Pro license. It creates `C:\projects\gis\prague.gdb` with three feature classes: `points`, `lines` and `polygons`. Each has the fields from Step 10. `startYear` and `endYear` are whole-number fields, and `kind` and `category` have drop-down lists, so typing mistakes are hard to make. The script also copies in your starter features.

Then, in ArcGIS Pro:

1. Create a new project (**Map** template) and save it in `C:\projects\gis\`.
2. Add the three feature classes from `prague.gdb`.
3. Add a background you may trace from, such as a historical plan or aerial image. Open data portals often offer map services: use **Insert → Connections → Server**. The Prague Geoportal provides [WMS, WMTS and ArcGIS services](https://geoportalpraha.cz/en/data-and-services/map-services).
4. To line up a scanned old map with the real world, use **Imagery → Georeference**.

### Each editing session

1. Start the routine from Step 7: pull `main` and make a branch, such as `prague/castle-district`.
2. In ArcGIS Pro, edit with the **Edit** tab: **Create** to draw new features, and **Modify** to reshape. Fill in the fields in the **Attributes** pane.
3. Click **Save** on the **Edit** tab.
4. Save the edits into the map files:

```bash
propy scripts/arcgis/export_geojson.py prague
npm run validate
```

5. Check the result in the app with `npm run dev`. Then commit the changed `.geojson` files and open a pull request.

Tips:

- Only you edit your map, so your geodatabase always matches the files on GitHub. If you lose it, or switch computers, delete it and run `setup_gdb.py` again.
- If you ever change a `.geojson` file by hand, run `setup_gdb.py` again (after deleting the old geodatabase) before editing in ArcGIS Pro. Otherwise the next export overwrites your hand edits.
- The exported files include ArcGIS's own fields, such as `OBJECTID` and `Shape_Length`. The app ignores them.
- Shapes with several parts are fine. ArcGIS may save them as `MultiLineString` or `MultiPolygon`, and the app shows them normally.
- Draw large polygons first and small ones later, so that small ones stay clickable on top.
- Work with a level of detail that matches the evidence. For lost walls or early settlements, a rough shape and the word "approximate" in the text are more honest than a precise line.
- If you add a new category to `src/lib/categories.js`, add it to the geodatabase's drop-down list too: right-click the geodatabase in the **Catalog** pane and choose **Domains**.

## Step 24: Add text and photos

1. Write each entry in `content.json`. Aim for 60–150 words, starting with why the place matters. Visitors may **hear** it rather than read it, so press **Listen** and check it sounds right. Short sentences work best, and spell out anything a voice could stumble on.
2. Find photos on [Wikimedia Commons](https://commons.wikimedia.org), in archives and in your own collection.
3. **Use:** public domain, CC0, CC BY, CC BY-SA, or your own photos. **Don't use:** any license with "NC" (non-commercial), or images with no license stated.
4. Resize photos to about 1200 pixels wide and save them as JPG or WebP, ideally under 300 kB. Large photos make both the app and the repository slow.
5. Name files in lowercase with hyphens, such as `charles-bridge-1870.jpg`, and put them in your map's `images/` folder.

## Step 25: Write the story

The story is what a visitor reads while moving the time slider. It turns a set of dots on a map into history, so give it as much care as the research.

1. **Choose the steps.** Pick the 10 to 20 moments that explain how the place became what it is. Use the year list you started in Step 21. Every year you list becomes a stop on the slider, and only those years do.
2. **Check that the map changes.** At most steps, something should appear, change or disappear on the map. If a step's event has no feature yet, add one, even a single point for an event.
3. **Write each step.** Aim for 80 to 200 words, in two or three short paragraphs. Say what happened, who was involved, and why it mattered. Refer to what is on the map ("the bridge you see appearing here…"), so the pane and map work together.
4. **Set the view.** Put the feature the step is about in `focus`, so the map moves there. Then try the step in chronology mode. If the automatic view isn't right, set `camera`: arrange the map by eye, press **Copy map view (dev)**, and paste the result into the step (Step 10 explains each setting). For example, the 1618 Defenestration step focuses on Prague Castle and adds a closer, tilted view.
5. **Write the introduction** last. In two or three paragraphs, give a first-time visitor the shape of the whole story.
6. **Run `npm run validate`.** Look at the warnings about years with no step. Each one is a feature that appears between steps. Either add a step for that year, or accept that it appears at the next one.

Keep the two kinds of writing separate. The story says **what happened when**. Each popup says **what this place is and what to see there today**. Some overlap is fine, but a visitor who reads both shouldn't feel they read the same thing twice.

As with all the text, use your own words, and keep your sources for each step in `features.md` or the matching feature's `sources` list.

## Step 26: Add your map to the gallery

Your map is ready for the start page when:

- [ ] About 25 features have text and sources
- [ ] The story has an introduction and a step for each key moment, with no starter text left
- [ ] `npm run check` shows no errors
- [ ] The other person has used the whole map as a first-time visitor and you've fixed what confused them

Then, on a branch, add your folder name to `public/maps/index.json`:

```json
["prague", "<map-name>"]
```

Run `npm run check`, open a pull request, and tell the other person, because this file is shared. Prague is already listed from Step 11.

---

# Part 5: Put it online

## Step 27: Deploy to Cloudflare

> **Who:** Person A, once. After this, the site updates automatically whenever either of you merges to `main`, including new maps.

Cloudflare suits this project because both of you can push from a private repository. [Vercel's free plan doesn't support that](https://vercel.com/docs/deployments/troubleshoot-project-collaboration).

1. In the project's main folder, create `wrangler.jsonc`:

```json
{
  "name": "history-maps",
  "compatibility_date": "2026-12-20",
  "assets": {
    "directory": "./dist",
    "not_found_handling": "single-page-application"
  }
}
```

The `single-page-application` setting lets links such as `/maps/prague` open directly.

2. Merge it to `main`.
3. Create a free [Cloudflare](https://dash.cloudflare.com) account. In **Workers & Pages**, create an application by importing your GitHub repository.
4. Use `npm run build` as the build command and `npx wrangler deploy` as the deploy command.
5. In Mapbox, create a second token named `history-maps-live`. Add it to Cloudflare as a **build** variable named `VITE_MAPBOX_TOKEN`.
6. Deploy, then restrict the live token in Mapbox to your site's address.

Anyone can see the live token in their browser. That is normal for Mapbox public tokens, and it is why the address restriction matters.

**Part 5 is done when** the public link works on both of your phones, including a direct link to `/maps/prague`. Also check **Show my location** and a popup's **Listen** button on a phone. The live site is the first place you can try them with real GPS and the phone's own voice.

---

# Part 6: Polish

## Step 28: Improve it with real users

> **Who:** Both. Changes to the app go through `app/` branches with the other person reviewing, as usual.

Show the maps to three to five people who travel. Watch them use it without helping. Then choose from this list based on what you saw:

**Likely to matter most**

- [ ] Itinerary: reorder items, show them as numbered markers, and draw a walking route between them
- [ ] Itinerary: share it as a link, or print it with each item's visiting tips
- [ ] Read-aloud: a **Listen** button for the story pane, a choice of voice and speed, and reading the next itinerary item when you arrive near it
- [ ] Location: an option to keep the map centered on you as you walk, an arrow showing which way you face, and the distance to each itinerary item
- [ ] Put the mode and the step in the web address, so a link can open the map in chronology mode at a chosen year
- [ ] Briefly highlight the features that are new in the current step
- [ ] Photos in the story pane, such as a historical image for each step
- [ ] On phones, a button for the legend and basemaps, and a way to enlarge the story pane
- [ ] In the popup, link to the other phases of the same place (using `placeId`)
- [ ] Click a photo to see it full screen
- [ ] An "About and credits" page with data and photo credits for every map

**Good additions**

- [ ] A custom vintage-style basemap made in Mapbox Studio
- [ ] An old map as an optional overlay with a transparency slider
- [ ] A different line style for approximate shapes
- [ ] A list or search of all features
- [ ] Features that fade in and out
- [ ] Filters by category
- [ ] Suggested walking routes between sites

If a map needs special treatment in `src/`, improve the shared code so that every map benefits.

---

# Later: more maps and mobile

Don't build these yet. They are here so today's choices don't block them.

### More maps

Every new map follows Steps 11 and 21–25 for its own folder. No app code needs to change.

| When this happens                             | Consider                                                                        |
| --------------------------------------------- | ------------------------------------------------------------------------------- |
| The start page has more than about 10 maps    | Search, regions, and a world map as the start page                              |
| Photos make the repository slow               | Moving photos to online file storage, such as Cloudflare R2                     |
| People who don't use Git want to contribute   | An editing tool and a database such as PostGIS                                  |
| Visitors want their itinerary on every device | Accounts, so itineraries are saved online instead of in one browser             |
| You want to charge money                      | Accounts and payments, plus a review of the Mapbox terms and all photo licenses |

### Mobile app

| Option                                     | Good                                                     | Less good                   |
| ------------------------------------------ | -------------------------------------------------------- | --------------------------- |
| **Installable website**                    | Almost no extra work                                     | Not in the app stores       |
| **Capacitor** (wraps this web app)         | Reuses nearly all the code, and gets into the app stores | Offline maps are limited    |
| **React Native** with Mapbox's mobile maps | Best performance and proper offline maps                 | The screens must be rebuilt |

A sensible order is to make the website work well on phones, then try Capacitor. Move to React Native only if travelers need offline maps, which is likely for a travel app because of roaming costs. Your map data and date logic carry over in every case. Mapbox's mobile map kits are priced separately, with [25,000 free monthly users](https://www.mapbox.com/pricing/).

---

# Reference

### Commands

| Command                                        | What it does                                             |
| ---------------------------------------------- | -------------------------------------------------------- |
| `npm run dev`                                  | Runs the app on your computer at `http://localhost:5173` |
| `npm run validate`                             | Checks the map data                                      |
| `npm run check`                                | Runs every check. Use before each pull request           |
| `propy scripts/arcgis/export_geojson.py <map>` | Saves your ArcGIS Pro edits into the map files (Step 23) |
| `npx prettier --write src scripts`             | Tidies code formatting                                   |
| `git status`                                   | Shows what you have changed                              |
| `git log --oneline`                            | Shows the history of changes                             |
| `git stash`, `git stash pop`                   | Sets unfinished changes aside, then brings them back     |

### Common problems

| Problem                                               | Likely cause                                                                                                                                    |
| ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Blank map                                             | Token missing, or `npm run dev` not restarted after changing `.env.local`                                                                       |
| "missing or is not valid JSON"                        | A misspelled file name, or a missing or extra comma                                                                                             |
| Your map isn't on the start page                      | It isn't in `index.json` yet. Open it at `/maps/<map-name>`                                                                                     |
| Feature doesn't appear in chronology mode             | It ended before the year shown, or it is an event in a year with no story step. Exploration mode shows everything                               |
| Two features sit on top of each other                 | Phases of one place share a spot. The popup's "Also here" lets you switch between them                                                          |
| The story pane shows the wrong text for a year        | A year in `story.json` is wrong, or the steps are out of order. Run `npm run validate`                                                          |
| The itinerary is empty on another computer or browser | It is saved in each browser separately. That is expected until there are accounts                                                               |
| The map doesn't move at a story step                  | The step has no `focus` or `camera`. Run `npm run validate`                                                                                     |
| **Listen** makes no sound                             | Check the device's volume and silent mode. The voice comes from the device, and some phones mute it in silent mode                              |
| No **Listen** button                                  | The feature has no description yet, or the browser can't speak                                                                                  |
| **Show my location** does nothing on a phone          | Location only works on `https://` sites. Test it on the live site, not by opening your computer's dev server on the phone                       |
| Your ArcGIS edits don't show in the app               | The edits weren't saved in ArcGIS Pro, or the export script wasn't run                                                                          |
| Feature appears in the ocean                          | Longitude and latitude are swapped                                                                                                              |
| Popup says "No description yet"                       | The `id` in `content.json` doesn't match the feature                                                                                            |
| Checker says a year must be a whole number            | A year was saved as text. Remove the quotation marks around it, or rebuild the geodatabase with `setup_gdb.py`, which makes years number fields |
| You don't see the other person's work                 | Run `git checkout main` and `git pull`                                                                                                          |

### Main technical choices

| Choice                                   | Why                                                                                                                                                           |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Vite** to create and run the React app | Create React App, used in the Red Mountain plan, has been retired                                                                                             |
| **Mapbox GL JS** with **react-map-gl**   | react-map-gl lets you write map layers as React components                                                                                                    |
| **React Router**                         | Gives each map its own address, such as `/maps/prague`                                                                                                        |
| **Plain files** for data                 | GeoJSON and JSON in the repository are enough for many maps. No database needed yet                                                                           |
| **JavaScript**, not TypeScript           | Less to learn at once. You can switch later                                                                                                                   |
| **ArcGIS Pro** for digitizing            | You both have it through work. Check that your licenses allow a personal side project. Shapes are edited in a geodatabase and exported to GeoJSON for the app |
| **Cloudflare** for hosting               | Vercel's free plan does not support two people deploying from a private repository                                                                            |

### What changed from the Red Mountain plan

| Red Mountain plan                         | This plan                                                                |
| ----------------------------------------- | ------------------------------------------------------------------------ |
| One map, with more added later            | Built for many maps from day one, one folder each                        |
| Both people working on the same map       | Each person builds his own map, and the app is shared                    |
| Timeline moves one year at a time         | Timeline jumps between years when something changed                      |
| Each place has one start and one end      | A place can have several phases                                          |
| Places only                               | Places **and** events                                                    |
| No way to save places                     | An itinerary, saved in the visitor's browser                             |
| Timeline always on                        | Exploration mode by default. Chronology mode adds the slider and story   |
| Information only in popups                | A story pane that follows the time slider, plus a popup for each feature |
| QGIS for digitizing                       | ArcGIS Pro, with scripts to move shapes in and out                       |
| Text and photos stored inside GeoJSON     | Text and photos in a separate file                                       |
| One file per theme (towns, mines)         | One file per shape type, with a `category` on each feature               |
| Data mistakes found by looking at the map | A checker script finds them                                              |

### Documentation

[Mapbox GL JS](https://docs.mapbox.com/mapbox-gl-js/) · [react-map-gl](https://visgl.github.io/react-map-gl/) · [React](https://react.dev/learn) · [Vite](https://vite.dev/guide/) · [React Router](https://reactrouter.com) · [ArcGIS Pro editing](https://pro.arcgis.com/en/pro-app/latest/help/editing/overview-of-editing.htm) · [GitHub pull requests](https://docs.github.com/en/pull-requests)

### Versions this plan was tested with

The code in this plan was built and clicked through in a browser in December 2026, using a stand-in for the Mapbox basemaps. Not tested: the live basemaps, the Cloudflare account setup, and the ArcGIS Pro scripts, which were checked without ArcGIS installed. Expect to fix small things the first time you run them.

Node 22 · Vite 8.4 · React 19.3 · mapbox-gl 3.37 · react-map-gl 8.1 · react-router 8.5 · Vitest 5.1

---

# Decision log

| Date       | Decision                                                                                                                                             | Why                                                                                                         |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| 2026-12-20 | Prague replaces Red Mountain as the first map                                                                                                        |                                                                                                             |
| 2026-12-20 | One shared repository, one folder per map                                                                                                            | Both maps use the same app and data format, with little overlap in daily work                               |
| 2026-12-20 | Vite instead of Create React App                                                                                                                     | Create React App has been retired                                                                           |
| 2026-12-20 | Timeline steps through years of change, not every year                                                                                               | Prague covers 1,100 years                                                                                   |
| 2026-12-20 | Trace only from open data or out-of-copyright maps, not Mapbox                                                                                       | Mapbox terms don't allow tracing for a commercial product                                                   |
| 2026-12-20 | Cloudflare for hosting                                                                                                                               | Free, and works with two people and a private repository                                                    |
| 2026-12-21 | Add CLAUDE.md as a project briefing, not a change log                                                                                                | Claude Code reads it automatically. Git already records every small change                                  |
| 2026-12-21 | Plan organized by person: Person A builds Prague and the shared app, Person B builds the second map                                                  | Each person can follow his own checklist                                                                    |
| 2026-12-21 | The data checker checks every map folder, listed or not                                                                                              | Unfinished maps get checked before they go on the start page                                                |
| 2026-12-21 | A story pane, driven by `story.json`, tells the history year by year. The slider stops only at the story's years. Popups open only when clicked      | The history reads as a narrative, and the map follows it                                                    |
| 2026-12-21 | ArcGIS Pro instead of QGIS, with one geodatabase per map kept outside the repository                                                                 | You both have ArcGIS Pro. The GeoJSON files on GitHub stay the shared copy                                  |
| 2026-12-22 | Stay with ArcGIS Pro (Person A has a Basic license through work)                                                                                     | Familiarity. QGIS remains an option for anyone without a suitable license, since the app only reads GeoJSON |
| 2026-12-22 | Itinerary: added from popups, shown in a panel, optional map filter, saved in the browser                                                            | Visitors can plan what to see. No accounts needed yet                                                       |
| 2026-12-22 | Two modes: exploration (all features, no slider, the default) and chronology (slider and story pane)                                                 | Visitors can explore freely, and choose the guided history when they want it                                |
| 2026-12-22 | Each story step can set its view with `focus` (automatic fit) and `camera` (exact center, zoom, bearing, pitch). The map flies there but never locks | Each moment of the story is shown where it happened, and visitors stay free to explore                      |
| 2026-12-22 | Show the visitor's GPS location on request. It never leaves their browser                                                                            | Helps people on the spot follow their itinerary                                                             |
| 2026-12-24 | A **Listen** button in popups reads the text aloud with the device's own voice                                                                       | Turns the map into a tour guide. No recordings or extra cost                                                |
| 2026-12-24 | Person B decided on a location for their map (Split, Croatia)                                                                                        |
