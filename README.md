# Tabwright Guides & Technical Docs

[![Website](https://img.shields.io/badge/Website-tabwright.dev-ff6fa8)](https://tabwright.dev/)
[![Chrome Web Store](https://img.shields.io/badge/Chrome%20Web%20Store-v1.1.1-4285F4)](https://chromewebstore.google.com/detail/kkbickdhokfkpigkpbciccoilbhhemno)
[![Microsoft Edge Add-ons](https://img.shields.io/badge/Microsoft%20Edge-Add--ons-0078D7)](https://microsoftedge.microsoft.com/addons/detail/lhkfnaflbdeogdmlbnfjhojkeilcljje)

**Tabwright** is a local-first Chrome and Microsoft Edge tab manager and session saver built around two everyday pain points:
1. **Never losing tabs** — background auto-saves and crash snapshots before/after browser restarts.
2. **Keeping native browser tab groups intact** — preserving **group names and colors** when saving and restoring sessions, instead of flattening tabs into a plain URL list.

Everything runs locally on your computer with **no account**, **no analytics**, and **no host permissions (`<all_urls>`)**.

---

## Quick Links

- **Official Site:** [tabwright.dev](https://tabwright.dev/) · [中文介绍页](https://tabwright.dev/zh/)
- **37-Second Demo Video (YouTube):** https://www.youtube.com/watch?v=8RYnnSvSUFk
- **Chrome Web Store:** [Install Tabwright for Chrome](https://chromewebstore.google.com/detail/kkbickdhokfkpigkpbciccoilbhhemno)
- **Microsoft Edge Add-ons:** [Install Tabwright for Edge](https://microsoftedge.microsoft.com/addons/detail/lhkfnaflbdeogdmlbnfjhojkeilcljje)
- **Comparisons & Guides:**
  - [Best Tab Managers for Chrome in 2026: 7 Compared](https://tabwright.dev/blog/best-tab-managers-chrome-2026/)
  - [Tabwright vs OneTab](https://tabwright.dev/alternatives/onetab/)
  - [Tabwright vs Tab Manager Plus](https://tabwright.dev/alternatives/tab-manager-plus/)

---

## Free vs Pro (`$6.99` One-Time, Zero Subscription)

| Capability | Free (`$0`, No Account) | Pro (`$6.99` One-Time, Up to 3 Computers) |
|---|---|---|
| Native tab groups preserved (name & color) | Included | Included |
| Saved sessions | 3 saved sessions | Unlimited sessions |
| Project **Spaces** (`Alt+1…9` switching) | 2 Spaces | Unlimited Spaces |
| Background crash snapshots & auto-saves | Latest crash snapshot | 5 auto-saves + 3 crash snapshots |
| Keyboard search across open tabs (`Alt+Shift+T`) | Included | Included + search inside all saved sessions |
| Persistent **Side panel** + Copy as Markdown | Included | Included |
| Close, drag reorder, group by site, merge windows, close duplicates | Included | Included + Save & close, one-click Tidy up |
| Favorites bar & JSON import/export | — | Included |

*14-day full refund policy via `tabwright.dev@gmail.com`.*

---

## Minimal MV3 Permissions (`v1.1.1`)

Declared in `manifest.json`:

- `tabs` — list, activate, group, reorder, merge, deduplicate, and close tabs
- `tabGroups` — read and restore native Chrome/Edge tab group titles, colors, and collapse state
- `storage` — persist sessions, Spaces, and crash snapshots locally on your device
- `alarms` — trigger background auto-saves and crash snapshots cleanly in MV3 service workers
- `sidePanel` — render the persistent side-panel workspace alongside web pages

**Zero `host_permissions`, zero `<all_urls>`, zero content-script injection.** See [docs/permissions-and-privacy.md](docs/permissions-and-privacy.md).

---

## Repository Guides

- [How Tab Group Preservation & Crash Snapshots Work](docs/tab-group-preservation.md) — why flat session savers lose Chrome/Edge group names and colors, and the exact MV3 `chrome.tabs.group` + `chrome.tabGroups.update` restore sequence.
- [Tab Manager Comparison Matrix (2026)](docs/comparison-matrix.md) — objective comparison of Tabwright vs OneTab, Session Buddy, Workona, Toby, Tab Session Manager, Tab Manager Plus, and Sidebery.
- [Tablewright vs Table Capture vs Instant Data Scraper (2026)](docs/tablewright-vs-table-capture.md) — offline Edge/Chrome HTML table-to-Excel/CSV/Markdown exporter comparison.
- [Permissions & Local-First Privacy Audit](docs/permissions-and-privacy.md) — full breakdown of the 5 MV3 permissions and zero-telemetry architecture.
- **Community & Companion Extensions:**
  - [Tabwright 37s Demo Video (YouTube)](https://www.youtube.com/watch?v=8RYnnSvSUFk) · [MV3 Tab Groups & Crash Snapshots Engineering Post (Dev.to)](https://dev.to/jun_yin_6302a0bd8ff9871c1/preserving-native-browser-tab-groups-crash-snapshots-in-chromeedge-mv3-without-cloud-sync-5fog) · [Tabwright on Indie Hackers](https://www.indiehackers.com/product/tabwright) · [Tabwright Guides on LibHunt](https://www.libhunt.com/r/tabwright-guides)
  - Companion free tool: **[Fast Keyword Highlighter](https://tabwright.dev/fast-keyword-highlighter/)** ([DOM Performance Notes on Dev.to](https://dev.to/jun_yin_6302a0bd8ff9871c1/highlighting-1000-custom-keywords-in-350ms-on-any-webpage-without-breaking-reactspa-doms-2b64) · [Indie Hackers](https://www.indiehackers.com/product/fast-keyword-highlighter))

---

## Free Offline Browser Bookmark & Session Micro-Tools (0 URLs Uploaded)

- **[All Free Bookmark & Tab Session Tools Hub](https://tomyin1314.github.io/tabwright-guides/tools/)**
- **[Browser Bookmarks HTML & Session JSON Offline Deduplicator, Tracking-URL Cleaner & Domain Organizer](https://tomyin1314.github.io/tabwright-guides/tools/browser-bookmarks-session-deduplicator-cleaner.html)** — deduplicates Chrome/Edge/Brave/Firefox/Safari ookmarks.html and JSON tab dumps locally, strips 35+ tracking parameters (utm_*, bclid, gclid, msclkid, mc_eid, si, spm), flags unsafe javascript: links, and exports re-importable HTML, Markdown Knowledge Index, or clean JSON.
