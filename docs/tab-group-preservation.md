# How Tabwright Preserves Native Tab Groups & Crash Snapshots

Many classic tab and session managers were built before Chrome introduced native color-coded **Tab Groups**. When they save a window, they only serialize `[url, title]` or a flat `windowId` array — so restoring a saved project brings back a flat row of ungrouped tabs without group titles or colors.

## The MV3 Tab Group Restoration Sequence

To restore Chromium tab groups with both their **title** and **color** intact across `Google Chrome` and `Microsoft Edge`, an extension must treat group creation as a two-step transaction:

1. **Snapshot Phase (`tabs` + `tabGroups`)**
   - Query `chrome.tabs.query({})` and read `tab.groupId` alongside `tab.pinned`, `tab.index`, and `tab.url`.
   - When `tab.groupId !== chrome.tabGroups.TAB_GROUP_ID_NONE` (`-1`), fetch `chrome.tabGroups.get(tab.groupId)` to capture:
     - `title` (string)
     - `color` (`grey`, `blue`, `red`, `yellow`, `green`, `pink`, `purple`, `cyan`, `orange`)
     - `collapsed` (boolean)
   - Store the group metadata indexed alongside each saved window/session in local extension storage.

2. **Restore Phase (`chrome.tabs.create` → `chrome.tabs.group` → `chrome.tabGroups.update`)**
   - Create restored tabs in their original window and pin state order first, collecting the newly assigned `tabIds` mapped to each saved group key.
   - Group each batch into the target window via:
     ```ts
     const newGroupId = await chrome.tabs.group({
       tabIds,
       createProperties: { windowId },
     });
     await chrome.tabGroups.update(newGroupId, {
       title: savedGroup.title,
       color: savedGroup.color,
       collapsed: savedGroup.collapsed,
     });
     ```
   - Grouping first and updating metadata in the same async sequence prevents Chrome from creating duplicate untitled grey groups or losing group names after a restart.

## Spaces vs Ad-Hoc Windows

- **Spaces**: Name any window to turn it into a dedicated workspace (e.g., *Client Audit*, *Docs*, *Shopping*). Switch between windows directly with `Alt+1…9` while keeping tabs saved live in the background.
- **Selective Restore**: Instead of forcing an all-or-nothing 60-tab restore, Tabwright lets you restore a **whole session**, **one window**, or a **single tab** directly from search.

## Crash Snapshots & Auto-Saves (`alarms` + `storage`)

MV3 service workers can unload when idle, so background state cannot live in memory variables. Using `chrome.alarms` plus debounced tab events persisted in `chrome.storage.local` ensures a recent snapshot remains intact after browser crashes, OS updates, or accidental `Close all`.

---

Related guides on [tabwright.dev](https://tabwright.dev/):
- [Tabwright Overview & Download](https://tabwright.dev/)
- [Best Tab Managers for Chrome in 2026](https://tabwright.dev/blog/best-tab-managers-chrome-2026/)
- [OneTab Alternative That Keeps Tab Groups](https://tabwright.dev/alternatives/onetab/)
