# Permissions & Local-First Privacy Audit (`v1.1.1`)

Tabwright is intentionally scoped to the minimum Chrome/Microsoft Edge MV3 permissions required to organize tabs and save sessions locally.

## Exact `manifest.json` Permissions

```json
"permissions": [
  "tabs",
  "storage",
  "alarms",
  "tabGroups",
  "sidePanel"
]
```

| Permission | Why It Is Requested | What It Cannot Do |
|---|---|---|
| `tabs` | List open windows/tabs, jump on search, reorder, merge windows, group by site, close duplicates | Cannot inject scripts into web pages or read DOM content |
| `tabGroups` | Save and restore native Chromium tab group titles, colors, and collapsed states | Only manages browser tab-bar group metadata |
| `storage` | Store sessions, Spaces, favorites bar, and crash snapshots locally on your machine | Does not sync or transmit tab data externally |
| `alarms` | Schedule background MV3 auto-saves and crash snapshots reliably | Runs purely locally on browser timer events |
| `sidePanel` | Provide a side panel that stays open alongside active browsing | Restricted to extension UI views |

## What Is Explicitly Absent

- **Zero `host_permissions` / `<all_urls>`**: Tabwright does not request permission to read or modify webpage contents on the sites you visit.
- **No Account Required**: Works immediately after install with no email signup.
- **No Analytics SDKs**: Browsing URLs and saved sessions stay on your computer; the only optional network request occurs if you paste and activate a Pro license key.

Links:
- [Privacy Policy](https://tabwright.dev/privacy)
- [Terms & Refunds](https://tabwright.dev/terms)
- [Chrome Web Store Listing](https://chromewebstore.google.com/detail/kkbickdhokfkpigkpbciccoilbhhemno)
- [Microsoft Edge Add-ons Listing](https://microsoftedge.microsoft.com/addons/detail/lhkfnaflbdeogdmlbnfjhojkeilcljje)
