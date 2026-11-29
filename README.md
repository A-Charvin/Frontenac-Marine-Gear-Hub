# Frontenac Marine Gear Hub

An internal tool for handing out staff gear and keeping the storage room's stock accurate.
It runs in a web browser. The inventory and request data live in ArcGIS Online, so nothing is
installed and everyone sees the same numbers.

The app is two files: `index.html` (the page) and `script.js` (the behaviour). There is no build
step and nothing to install.

---

# Part 1 - Using the Hub

## What it does

There are three tabs.

| Tab | What it's for |
|---|---|
| **Requests** | See what staff have asked for, hand the items over, and track what is still outstanding. |
| **Storage Room** | A picture of the physical shelves. Click a bin to see what is inside, change stock, or add a new item. |
| **Audit Log** | A running list of what changed, by whom, and when. You can export it to a spreadsheet. |

> **Why the shelves look the way they do:** the Storage Room is a digital twin of the real storage
> area. Bins are placed to mirror where things actually sit on the physical shelves (A, B, C, and the
> cupboards), so staff can find items the same way they would on site. The layout is intentionally
> fixed to match real-world placement.

## Signing in

1. Open the Hub.
2. Click **Sign In with ArcGIS** and use your ArcGIS Online account.
3. Your name appears in the top-right corner.

If the page sits on "Loading..." for a long time, your sign-in has probably expired. Reload and
sign in again.

## Filling a request

1. Open the **Requests** tab. Each card is one staff member's request.
2. Click a card to expand it. Every line shows the item, size, how many were asked for, and how
   many are on the shelf right now.
3. Click **Fulfill** next to a line.
4. Enter how many you are handing over and an optional note (for example "picked up at the dock").
5. Click **Confirm**.

The Hub subtracts the stock and records who took what. If the request is only partly filled, the
card shows **Partial**. When every line is done it moves to **Complete** and drops into the
Completed Archive.

**If the button says "No record"**, that exact item/size has never been added to the Storage Room.
Add it there first. **If it says "Out of stock"**, receive a shipment first (see below).

## Receiving a shipment

1. Go to **Storage Room** and pick the shelf (A, B, C, or Cupboards).
2. Click the bin the items belong in.
3. Use **+** to add one, or the **wrench** button to add a larger quantity with a note such as
   "Received 10 from supplier, PO 4492".

The bin's colour tells you the state at a glance: green is fine, amber is at or below the reorder
level, red is empty.

## Adding a brand-new item

1. Open the bin where it will live.
2. Click **Add First Item** or **Add Another Item**.
3. Fill in name, style, sizes, starting stock, and reorder level. If the bin already has items, the
   **Quick Fill** dropdown copies an existing item's details so you only change the size.
4. Click **Create Item**.

## Inviting a staff member

On the **Requests** tab, click **Invite Staff**, enter their name and email, and send. This opens
your own email app with a ready-made message containing the request form link. The Hub does not
send email itself.

## Reading the Audit Log

The log lists every stock change, handover, new item, and invite, newest first. Use the search box
and the type filter to narrow it down. **Export CSV** downloads a spreadsheet of everything shown.

> **Important:** the Audit Log is kept in *your* browser, not on the server. It is a convenience for
> the person at the desk. The official record of who received gear is the gear log in ArcGIS Online,
> and the last action note stored on each inventory item. Clearing your browser data erases the local
> log. Export it if you need to keep a copy.

## Words used in this guide

- **Bin** - one physical container on a shelf, for example `A-M1a Hoodies L`.
- **Line** - one item/size inside a staff request.
- **Fulfil** - hand the item over and subtract it from stock.
- **Partial** - some lines handed over, some still outstanding.
- **Reorder level** - the stock number at which a bin turns amber as a warning to reorder.
- **Gear log** - the ArcGIS Online record of what was handed over, to whom, and when.

---

# Part 2 - How it works (maintainer reference)

## Files

| File | Contents |
|---|---|
| `index.html` | Markup, Tailwind utility classes, custom shelf/bin styling, all modals. |
| `script.js` | Data access, state, rendering, audit log, OAuth. Loaded as an ES module. |
| `README.md` | This document. |

Keep it to these two application files. There is deliberately no framework, bundler, or config file.

## Data layers

All three are private ArcGIS Online FeatureServer layers. Access uses the signed-in user's OAuth
token; there are no server-side credentials in the app.

Configured in `script.js` → `AGOLClient.config`.

| Layer | Purpose | Fields used |
|---|---|---|
| `UniformInventory` | One row per item/size, assigned to a bin | `OBJECTID`, `ItemName`, `Style`, `Size1`, `Size2`, `Category`, `Bin`, `Stock` (numeric), `Reorder`, `Active`, `LastAct` |
| `service_a25ddf…` (Survey123 intake) | Staff requests | `OBJECTID`, `globalid`, `staffName`, `staffEmail`, `staffType`, `reqDate`, plus one `*Qty` / size / colour field per item type |
| `gearLog` | Fulfilment state per request | `OBJECTID`, `surveyId`, `staffName`, `gearState`, `orderStatus`, `lastUpdated`, `updatedBy` |

`gearLog.surveyId` matches the survey row's `globalid`. Only the newest row per `surveyId` should be
used.

### How a request becomes a status

1. The survey row's quantity fields are read by `parseSurveyRecord()`. Each quantity above zero
   becomes a line with `qtyRequested`.
2. The matching `gearLog` row, if any, holds `gearState` - a compact map of how many of each line
   have been handed over.
3. `computeStatus()` compares the two:
   - nothing fulfilled → **New**
   - some but not all → **Partial**
   - everything → **Complete**
   - request has no items at all → **Empty**

`Complete` and `Empty` requests are shown in the Completed Archive.

### `gearState` - the one rule you must not break

`gearState` is JSON such as `{"0":2,"7":1}`. The numbers are **positions in the `itemDictionary`
array** at the top of `script.js`. That array is **append-only**:

> Never insert, remove, or reorder entries in `itemDictionary`. Doing so re-maps every existing
> fulfilment record in the live layer to the wrong item, silently.

Adding a brand-new item type also requires a new column on the Survey123 layer, which the current
schema does not have. The 15 types are fixed by that schema.

### Matching a request line to inventory

`findInventoryItem()` matches on name (partial), style (exact), size 1 (exact), and size 2 (exact,
with `N/A` and blank treated as the same). It returns the first match, so duplicate inventory rows
for the same item/size/style are a data-quality problem. Avoid creating them.

### Writing to the server

Fulfilment is ordered so a failure cannot silently lose stock:

1. Subtract stock in `UniformInventory`.
2. Write the updated `gearState` and status to `gearLog` (create the row if it is the first time).
3. If step 2 fails, add the stock back and tell the user.
4. Only after both succeed does the on-screen state change.

There is no cross-layer transaction in ArcGIS Online. If the browser is closed between steps, the
rollback cannot run - the gear log is then the source of truth and stock may need a manual
correction.

## Running locally

ES modules and the OAuth popup need a real HTTP origin; opening the file directly will not work.

```powershell
python -m http.server 8000
# open http://localhost:8000
```

The origin must be registered as a redirect URI on the ArcGIS OAuth app (the `clientId` in
`script.js`). Add `http://localhost:8000` in the app's settings if you test locally.

## Deploying

The app is static and deployed from the GitHub repository (for example GitHub Pages). Requirements:

- HTTPS, and the deployed origin registered on the same OAuth app.
- The three layers shared with the staff group. The app has no credentials of its own.

Nothing needs to be built. Pushing the two files is the deploy.

## External dependencies

| Dependency | Version | Note |
|---|---|---|
| Tailwind CSS Play CDN | 3.4.17 | Runtime compiler. The console warning is expected; a prebuilt stylesheet would add a third file, which this project avoids. |
| Phosphor Icons | 2.1.2 | Only the `regular` and `fill` weights are loaded. |
| ArcGIS Maps SDK for JavaScript | 5.1 | Identity modules only. |
| Google Fonts | - | Outfit, JetBrains Mono. |

Versions are pinned in the URL on purpose. Do not remove the version numbers.

## Changing the shelves

`shelfLayout` in `script.js` defines every shelf, row, and bin. Each bin has an `id` (stored in the
inventory `Bin` field), a label, and an icon. Changing a bin's `id` orphans the items already stored
under the old id; change the label instead unless you also update those inventory rows.

## Known limitations

- **Two-file architecture.** No modules, no build, no config file. This is intentional; accept the
  trade-offs rather than splitting the code.
- **Local audit log.** Stored in the browser, capped, per-device. See the warning in Part 1.
- **Single user at a time.** Stock writes are last-write-wins; concurrent editors can overwrite each
  other.
- **No item deletion UI.** `Active` is honoured when loading but nothing sets it from the app yet.
- **Fixed item types.** Adding a type needs a schema change on the survey layer.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| "Session expired" on every action | OAuth token expired | Reload and sign in again. |
| "Data Load Failed" banner | One of the three layers is unreachable or not shared with you | Check sharing/permissions, then click Retry. |
| Request line says "No record" | No inventory row matches that name/style/size | Add the item in the correct bin. |
| Stock looks wrong | A write failed midway, or two people edited at once | Compare with `LastAct` and the gear log; correct with a bulk adjustment and a note. |
| Bin is empty after renaming | Bin `id` changed | Restore the old id or update the inventory `Bin` values. |
| Icons missing | CDN blocked | Allow `cdn.jsdelivr.net`. |
| Audit Log is empty on another computer | It is local to each browser | Expected; see the warning above. |
