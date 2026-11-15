# WVMHA U13 A1 Hockey Analytics Hub — Technical Handoff

## 1. Project Overview & What Has Been Built So Far

The **WVMHA U13 A1 Hockey Analytics Hub** is a single-file, zero-dependency web application (`HTML5` + `Tailwind CSS CDN` + `Vanilla JavaScript`) designed to run inside a **Google Sites Full Page Embed** (`<iframe>`) for the **West Vancouver MHA U13 A1 Tier 3** hockey team (2026–27 PCAHA season).

### Key Milestones & Design Decisions Completed

1. **Automated Weekly Data Pipeline (`wvmha-spordle-weekly-stats` skill):**
* Official Spordle PDF game sheets are parsed weekly for completed games.
* Each game is converted into a compact, single-line JSON object and automatically appended to **Column A (`Game_JSON`)** of the **`Games_DB`** tab in the **`WVMHA U13 A1 Stats Database`** Google Sheet (with duplicate-ID checks before appending).
* Columns **B through H** in the Google Sheet use `REGEXEXTRACT` formulas (`B2:H50`) to automatically extract human-readable summary fields (`Game_ID`, `Date`, `Competition`, `Opponent`, `Home_Away`, `Score_WV_Opp`, `Result`) whenever a new JSON row is added to Column A.
* The Google Sheet currently holds **23 games** (21 baseline games from Sept 10 – Nov 2, 2026 across Exhibition, Placement, and Fall Classic, plus 2 League games from Nov 12 and Nov 14, 2026 that auto-sync into the app on load).

2. **Roster & Data Hygiene Rules:**
* **Active Roster:** 14 permanent skaters (`#2, #3, #4, #5, #6, #7, #8, #11, #14, #15, #16, #22, #23, #27`) and 2 goaltenders (`#29` Ethan Loe as starter, `#1` William MacPherson as AP goalie).
* **Excluded Temporary Players:** Pre-season exhibition-only players *Kris Yifan Xu* and *Hajun Yoo* are permanently excluded from all leaderboards, chemistry pairs, and reports.
* **Absentee Tracking:** Players have a `missed: [...]` array of Game IDs so `GP` (Games Played) and `Pts/GP` reflect actual games dressed rather than total team games.

3. **Zero-CDN-Dependency Visualizations:**
* External charting libraries (`Chart.js`) were replaced with pure **HTML/CSS/SVG charts** so sandboxed iframe restrictions or CDN delays can never break rendering.

4. **Streamlined Navigation & Inline Expansion:**
* Removed clutter controls (Venue/Result dropdowns, Team ID badge, Next Scheduled Game card, manual sync/JSON import buttons, and the separate Neil #22 Spotlight tab), leaving a **Competition filter** and **3 core tabs**:
1. `1. Overview & Trends`
2. `2. Player Leaderboard`
3. `3. Game Log & Scores`

* Replaced fixed bottom pop-up modals with **inline expandable drawers** that open immediately below the clicked player or game row/card.

5. **Mobile-First Dual Layout (`< 768px` vs. `>= 768px`):**
* On phone screens (`< md`), wide multi-column tables automatically switch to **touch-friendly stacked cards**, while tablets/desktops display full tables.
* Expanding a player filters their game log to show **only games where they recorded at least 1 Goal, Assist, or Penalty** (`g > 0 || a > 0 || pim > 0`).

---

## 2. What the Web App Does

All statistical aggregation happens client-side inside `computeStats(games)` whenever the page loads, finishes syncing from Google Sheets, or changes the **Competition** filter:

* **KPI Summary Grid (6 Cards):** Record (`W-L-T` & `GP`), Goals For (`GF` & `GF/Game`), Goals Against (`GA` & `GA/Game`), Goal Differential (highlighting 2nd-period differential), Special Teams (`PP` / `SH` / `EV` goals), and Penalty Minutes (`PIM` & `PIM/Game`).
* **Tab 1 — Overview & Trends:**
* **Game-by-Game Goal Trend Timeline:** Interactive vertical bar sparkline across all games (top bar = WV `GF`, bottom bar = Opp `GA`). Tapping any game bar jumps straight to Tab 3 and opens that game's box score.
* **Period-by-Period Scoring Splits:** Horizontal comparison bars for 1st, 2nd, and 3rd period `GF` vs. `GA`.
* **Top Scoring & Playmaking Leaders:** Horizontal stacked bars (`Goals` + `Assists`) for the top 7 scorers.
* **Home vs. Away Performance Split:** Side-by-side comparison bars for Record, `GF/G`, `GA/G`, and `PIM/G` at Home vs. Away.
* **Scoring Situation & Team Penalty Breakdown:** Stacked `EV` / `PP` / `SH` goal distribution bar + ranked horizontal bars of the team's most frequent penalty infractions.
* **Competition Breakdown Table, Goaltending Tandem Cards (`GAA` & Shutouts), Top Assist-to-Goal Chemistry Pairs, and Head-to-Head Opponent Series Tracker Table.**

* **Tab 2 — Player Leaderboard:**
* Searchable by player name or jersey `#`.
* Mobile stacked cards (`< md`) and sortable desktop table (`>= md`) with inline drawers showing **active-stat games only** (`g > 0 || a > 0 || pim > 0`).
* **Clutch & Multi-Point Impact Leaders Table:** Tracks `2+ Pt Games`, `2+ Goal Games`, `1st Goal of Game`, `GWG / Tying Goals`, and `Team Goal Involvement %`.

* **Tab 3 — Game Log & Scores:**
* Chronological list of all games (mobile cards on phones, full table on desktop) with inline box score drawers showing period-by-period scoring (scorer, primary/secondary assists, `EV`/`PP`/`SH` tag) and penalties (player, infraction, minutes, clock time).

---

## 3. How the Google Sheets Sync Works (Architecture for Grokbot)

### Why JSONP `<script>` Injection Is Used

Google Sites hosts custom HTML inside a triple-nested sandboxed `<iframe>` (`googleusercontent.com` with an opaque `null` origin). Standard `fetch()` or `XMLHttpRequest` calls to Google Sheets fail due to browser CORS restrictions on `null` origins, and `localStorage` / `window.alert()` are blocked inside the sandbox.

To achieve **CORS-proof live persistence** with zero backend server:

1. The Google Sheet (`WVMHA U13 A1 Stats Database`, tab `Games_DB`) is shared with **"Anyone with the link can view"**.
2. On page load, `syncFromGoogleSheet()` dynamically appends a `<script>` tag to `document.body` targeting Google's Visualization (`gviz/tq`) JSONP endpoint:
```text
https://docs.google.com/spreadsheets/d/{GOOGLE_SHEET_ID}/gviz/tq?tqx=responseHandler:__handleSheetJsonp&sheet=Games_DB&tq=SELECT%20A&_cb={timestamp}

```

3. Google Sheets responds with executable JavaScript calling `window.__handleSheetJsonp(response)`.
4. `__handleSheetJsonp` loops through `response.table.rows`, reads every non-empty string in Column A (`row.c[0].v`) starting with `{`, parses it with `JSON.parse()`, merges it into `GAMES` via a `Map` keyed by `game.id` (overwriting/appending cleanly without duplicates), sorts chronologically by `date`, updates `#syncBadge` to `XX Games Synced`, and calls `renderAll()`.

### Game JSON Schema (Stored One Per Row in `Games_DB` Column A)

```json
{
  "id": "U13Q1625",
  "date": "2026-11-02",
  "time": "7:30 PM",
  "comp": "Placement",
  "opp": "Cloverdale MHA (1) U13 A2 Tier 2",
  "venue": "Cloverdale Sport & Ice Complex - 2-Red",
  "ha": "Away",
  "gf": 2,
  "ga": 4,
  "res": "L",
  "goalie": 29,
  "enGA": 0,
  "oppPer": [0, 2, 2],
  "goals": [
    { "per": 2, "time": "16:44", "sc": 22, "a1": 6, "a2": null, "type": "EV" }
  ],
  "pens": [
    { "per": 2, "num": 2, "inf": "Tripping", "min": 2, "time": "19:49" }
  ]
}

```

* **Field Notes for Grokbot:**
* `comp`: `"Exhibition"`, `"Placement"`, `"Fall Classic"`, `"League"`, or `"Regular Season"`.
* `goalie`: Starting goalie jersey number (`29` = Ethan Loe, `1` = William MacPherson). `enGA` = empty-net goals allowed (subtracted from goalie `GA` when computing `GAA`).
* `oppPer`: Array of `[1st, 2nd, 3rd]` period opponent goals (`GA`).
* `goals[]`: `sc` (scorer jersey #), `a1` (primary assist jersey # or `null`), `a2` (secondary assist jersey # or `null`), `type` (`"EV"`, `"PP"`, or `"SH"`). Note: `sc: 0` or `num: 0` represents an unmapped pre-season player whose team goal/PIM still counts toward team totals without appearing on the active roster table.
