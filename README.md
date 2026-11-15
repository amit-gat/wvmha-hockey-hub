# WVMHA U13 A1 Hockey Analytics Hub

Single-file static web app for the West Vancouver MHA U13 A1 hockey team (2026–27 PCAHA season). It shows team trends, a player leaderboard, and game logs, and is meant to be embedded by URL in a Google Sites page.

This repository is served by [GitHub Pages](https://amit-gat.github.io/wvmha-hockey-hub/) from the `main` branch at the site root (`/`).

Game data is loaded in the browser from a Google Sheet via the Google Visualization (`gviz`) JSONP endpoint, so the page can refresh stats without a backend.
