# Tablewright vs Table Capture vs Instant Data Scraper (2026)

Comparing Chrome and Microsoft Edge extensions that copy or export HTML web tables into **Excel (`.xlsx`)**, **CSV**, and **Markdown** without uploading private data?

- **Official Page & Full Comparison:** [Tablewright](https://tabwright.dev/tables/) · [vs Table Capture & Instant Data Scraper](https://tabwright.dev/tables/vs-table-capture)
- **Install Tablewright:** [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/tablewright-table-to-exc/pdnljgfnlhdoahhcbpllfkelemmdobka) · [Chrome Web Store](https://chromewebstore.google.com/detail/ncombpiedmlmfocgdfmlkepfmcdincnd)

## Comparison Matrix

| Dimension | **Tablewright (Tabwright Labs)** | Table Capture | Instant Data Scraper |
|---|---|---|---|
| **Manifest V3 Permissions** | `activeTab`, `scripting`, `storage` (**0 upfront host permissions**) | Optional permissions / site access | Broad extraction permissions |
| **Free Excel (`.xlsx`) Export** | **Unlimited rows** on single-page tables | Paid upgrade for many Excel/multi features | CSV / XLSX export |
| **Number, Text Code & Merge Cleanup** | Keeps `007` as text, fills `rowspan`/`colspan`, converts `亿/万` & dates | Basic export + formatting | Heuristic HTML scraping |
| **Authenticated / Intranet Tables** | Reads **only** the active tab when clicked (100% offline/local) | Active tab extraction | Active page scraping |
| **Paginated Next-Button / Infinite Scroll** | **Pro (`$9.99` one-time)** with short-page integrity checks | Subscription Pro | Heuristic Next button |
| **Pricing Model** | Free unlimited single-table · **`$9.99` once** (3 browsers) | Recurring subscription | Free ad-supported/extension |

> Related guide: [Exporting Enterprise Admin & Logged-In Web Tables Locally to Excel (中文)](https://tabwright.dev/tables/zh/enterprise-login-table-export)
