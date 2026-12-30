# Usage Tracker

**Version:** v0.37.0

A personal product usage tracker. Log everyday products (shampoo, toothpaste, deodorant, etc.), when you start and finish them, and what they cost — then get a clear picture of per-unit and per-day cost, total spend, and which items are still active.

Hosted as a static site on GitHub Pages with a Firebase Firestore backend. Phases 1–6 are complete. UPC camera scanning added in v0.5.0; UPC database lookup with auto-fill added in v0.6.0.

---

## Current status (v0.37.0)

### ✅ Phase 1 — Data structure
Data schema and calculations are in place. Each product stores:

| Field | Type | Notes |
|---|---|---|
| `id` | string | Internal UUID, auto-generated |
| `productType` | enum | Seeded: Underarm, Toothbrush, Toothpaste, Floss, Mouthwash, Facewash, Shampoo, Soap. You can add more via **+ Add new type…** at the bottom of the dropdown. Custom types persist in `localStorage`. |
| `productName` | string | |
| `size` | number | |
| `unit` | enum | count, oz, fl oz, lb, g, kg, mL, L, gal, ft, m, pack, roll, sheet, load, serving |
| `startDate` | date | When you started using the product |
| `endDate` | date | Empty = still in use |
| `reminderDays` | number | Optional. Expected lifespan in days for this one product. Replaces the learned type average in reorder reminders. Blank = use the average. |
| `cost` | number | Pre-tax price — required |
| `costWithTax` | number | Optional. If not set, cost calculations fall back to `cost`. |
| `bundleStatus` | boolean | Part of a bundle purchase |
| `bundleSize` | number | Total units in the bundle (only when `bundleStatus = true`) |
| `store` | string | Dropdown of recently-used stores + **+ Add new…** |
| `buyer` | string | Same pattern |
| `cardLast4` | string | Same pattern, displayed as `•••• 1234` |
| `purchaseDate` | date | |
| `notes` | string | Free-form |
| `upc` | string | **Required** |

**Calculated fields** (derived on the fly, not stored):

- **Duration (days)** = `endDate − startDate` (or `today − startDate` if still in use)
- **Effective cost** = `costWithTax` if set, otherwise `cost`
- **Allocated cost** = `effectiveCost / bundleSize` if bundled, else `effectiveCost`
- **Cost per unit** = `allocatedCost / size`
- **Cost per day** = `allocatedCost / duration`
- **Total spend** (stats bar) = sum of `allocatedCost` across all products — this prevents double-counting bundles (three bundled items at $15 total count as $15, not $45).

### ✅ Phase 2 — Input form
- Full add/edit dialog covering every field
- Delete with confirmation
- Import JSON (merges custom types from the export too)
- Export JSON and CSV (CSV includes calculated fields)
- Summary stats bar: tracked count, active, finished, total spend
- **Sortable table** — click any column header to sort; click again to reverse.
- **Continue bundle** — when adding a new product, a selector at the top of the dialog lists all existing bundles. Picking one pre-fills product name, cost, UPC, bundle size, and the rest of the purchase details so you can just set a new start date and save.
- **Cost fields** show a `$` prefix and auto-format to two decimals on blur (`5` → `5.00`).

### ✅ Phase 3 — Authentication
Google Sign-In via Firebase. Scopes kept minimal — only `profile` + `email`, pulling:
- `uid` (unique Google account identifier — used as the primary key for per-user data)
- `email`
- `displayName`
- `photoURL`

No access to Gmail, Drive, contacts, or other Google services. When signed out, the app shows a sign-in card and nothing else. When signed in, the header shows the user's avatar, name, and a Sign out button.

### ✅ Phase 4 — Data storage
Firestore, with security rules scoped to `request.auth.uid` so each account can only read/write its own products. Documents:

- `/users/{uid}/products/{productId}` — one doc per tracked product
- `/users/{uid}/drafts/{draftId}` — one doc per unfinished Add form (v0.35.0). Kept out of `products` on purpose: a row with no cost or size would skew every total, average, chart, reorder reminder and export.
- `/users/{uid}/activity/{entryId}` — the activity log
- `/users/{uid}/meta/customTypes` — the user's custom product types list
- `/users/{uid}/meta/uiPrefs`, `/meta/emailPrefs`, `/meta/welcomeSeen` — per-user settings

Products and custom types use `onSnapshot` so changes propagate live across tabs and devices. The activity log and drafts are read once per session with `getDocs`, since both only ever change from the tab in front of you. On first sign-in, any leftover localStorage data is detected and the app offers to migrate it into Firestore (archived locally as `.migrated` after upload, not deleted).

### ✅ Phase 5 — Dashboard
A **Dashboard** tab beside the Table view (toggle in the page body). Extras on the dashboard:

- Summary cards: avg $/day across active products, avg lifespan of finished products, top category by spend, top store by spend.
- **Allocated spend by product type** — donut chart.
- **Allocated spend by store** — horizontal bar chart.
- **Products finished per month** — last 12 months bar chart.

All charts re-render live as Firestore data changes. Charts are rendered with [Chart.js v4](https://www.chartjs.org/) via ES module import from jsDelivr — no build step.

### ✅ Phase 6 — Deployment
Published via GitHub Pages from the `main` branch since v0.1.0.

### ✅ UPC scanning via phone camera (v0.5.0)
Tap **Scan** next to the UPC field in the Add/Edit dialog to open the camera. Works on iPhone Safari and Android Chrome; also on desktop browsers with a webcam. Uses [@zxing/browser](https://github.com/zxing-js/browser) via ESM from jsDelivr — lazy-loaded on first tap so desktop users who never scan don't pay the bundle cost. Back camera (`facingMode: environment`) is preferred on phones. On first successful decode, the UPC input is filled and the scanner closes.

Camera access requires HTTPS (✅ via GitHub Pages) and a permission grant. If the grant is blocked, the scanner dialog shows a friendly error with instructions.

### 🔭 Future discovery
- Amazon purchase history autofill

---

## Bundle workflow — worked example

You buy a 3-pack of deodorant for $15.99 + tax ($17.30 total) on 2026-04-15.

**First unit:**
1. Click **+ Add product**
2. Product type: **Underarm**
3. Product name: `Degree Cool Rush` · Size: `2.7` · Unit: `oz`
4. Start date: today (when you open the first stick)
5. Cost (pre-tax): `15.99` · Cost with tax: `17.30`
6. Purchase date: `2026-04-15` · UPC: `079400453402`
7. Check **Part of a bundle purchase** → Bundle size: `3`
8. Save.

The table now shows this product with `Bundle × 3` and `$/unit` based on `$17.30 / 3 / 2.7 oz ≈ $2.14/oz`.

**Second unit (a month later):**
1. Click **+ Add product**
2. At the top of the dialog, pick the bundle from **Continue existing bundle** → everything pre-fills.
3. Change only the Start date to today.
4. Save.

Both entries track their own start/end dates independently, but share the allocated cost.

---

## Running locally

It's a static site — no build step.

```bash
# Any static server works
python -m http.server 8080
# or
npx serve .
```

Then open http://localhost:8080.

Because the app uses Firebase Google Sign-In, your local origin needs to be whitelisted in the Firebase Console once: **Authentication → Settings → Authorized domains → Add `localhost`**. The live GitHub Pages domain `itsavibecode.github.io` must also be added there.

After signing in with Google, data lives in Firestore under `/users/{uid}/`:
- `/users/{uid}/products/{id}` — product entries
- `/users/{uid}/meta/customTypes` — custom product types

Legacy localStorage data (from v0.2.0 or earlier) is automatically offered for one-time migration on first sign-in.

---

## Firebase setup (one-time, already done for this project)

If you fork this or stand up your own instance:

1. **Create a Firebase project**, then add a Web app. Paste the resulting `firebaseConfig` into `firebase-init.js`.
2. **Enable Google Sign-In**: Firebase Console → Authentication → Sign-in method → Google → Enable.
3. **Create Firestore** (Native mode, any region).
4. **Paste `firestore.rules`** from this repo into Firebase Console → Firestore → Rules → Publish. These rules enforce per-user isolation (`request.auth.uid == userId` on everything under `/users/{uid}/…`).
5. **Authorized domains**: Authentication → Settings → Authorized domains → add your hosting domain(s) — e.g. `itsavibecode.github.io` and `localhost` for local dev.

The `apiKey` in `firebase-init.js` is safe to commit — Firebase Web API keys identify the project, they don't authenticate it. Security is enforced entirely through Firestore rules and the authorized-domains list.

---

## File layout

```
usage/
├── index.html          # markup + form + table + auth gate
├── style.css           # styling
├── app.js              # ES module: Firestore, auth, calculations, form, sort, import/export
├── firebase-init.js    # ES module: Firebase app/auth/db/analytics singletons
├── firestore.rules     # security rules (paste into Firebase Console)
├── favicon.svg         # site icon
└── README.md
```

---

## Version

Version is displayed in the site header next to the logo. It's defined in several places that must stay in sync on each release:

- `APP_VERSION` constant in `app.js`, plus the header block comment and the top `CHANGELOG` entry
- `<meta name="version">` and the visible version chip (`#version`) in `index.html`
- `SHELL_VERSION` in `sw.js` (bumping it is what makes a returning visitor pick up the new shell)
- `<meta name="version">` and the `.version` chip in `404.html` and `legal.html`
- The `**Version:**` line, the `## Current status (...)` heading and the changelog in this README

## Changelog

### v0.37.0 — 2026-12-30
- **Finishing a product offers to start the next one.** Finishing the last deodorant and opening a new one is one moment in real life, but it took two trips in the app: Finish on one row, then find the spare in Inventory and press Start. Now, if something unopened is waiting, the app asks right after Finish.
- **What it offers, in order:** the same pack, then the same product (UPC, ASIN or name), then anything else of the same type. Within each it takes the lowest pack number, then the oldest purchase. Identical units show as one entry with a count. A "Which one" list appears only when there are different products to choose from.
- **The start date is the day the last one was finished**, or the purchase date if that is later. It can be changed.
- **It asks only after the Finish was saved**, and "Not now" changes nothing. With nothing unopened of that type, there is no question at all.
- **"Start it" is held for just over half a second.** The new dialog opens in the same spot as the Finish one, so the second half of a double-click would otherwise start a product by accident.
- Reuses the v0.20.1 Start dialog, so there is no new screen to learn. Setting an end date through Edit does not ask.

### v0.36.1 — 2026-12-28
- **Two open units that are both running low remind again.** This undoes v0.27.8. That release claimed to bring reminders back once you were down to your last unit, but for one open unit it gave exactly the same answer as the rule before it. Its only real effect was to go quiet when two units were open, both nearly finished, with nothing in reserve. Checked by running all three versions of the rule over the same shelves. The rule is now: an unopened spare of the type keeps it quiet, and an open unit does not count as a spare.
- **The iPhone status bar is readable in the home-screen app.** v0.33.0 set it to `black-translucent`, which makes iOS draw the clock and battery in white, on top of a white header. It is `default` now. Icons already on a home screen can hold on to the old value, so there is also a blue strip behind the status bar in standalone mode, sized to the safe-area inset (so it is invisible wherever it is not needed).
- **Home-screen help only appears on phones and tablets.** The sign-in tip, the Settings section and the toolbar "Install app" button all showed on computers, because desktop Chrome and Edge fire `beforeinstallprompt` too. The device is checked first now.
- **The iPhone steps were out of date.** Other iPhone browsers have been able to add to the home screen since iOS 16.4, and Safari in iOS 26 can keep Share behind a three-dot button.
- **Darker field outlines.** Text boxes, dropdowns and the off state of switches use a new `--border-control` colour at 3:1 or better (was 1.24:1). Labelled buttons, chips, cards and tables keep the light border, so the page does not turn into a grid of boxes.
- **Bigger buttons on phone cards.** They were 36px tall and wrapped unevenly. Now they are 44px in two full rows, with Delete in red at the bottom left, away from where a scrolling thumb rests.
- **Needs usage-worker v0.4.1**, which has the same reminder rule for the email.

### v0.36.0 — 2026-12-27
- **Why this exists:** the user ran out of denture cleaning tablets and got no warning. Reminders are predicted from the mean lifespan of finished products of the same type, and a type needs at least 2 finished products before that mean is trusted. "Denture Care" had 1 (checked 2026-11-18), so it could never produce a reminder, and that silence looked exactly like "nothing is due."
- **New optional `reminderDays` field**, shown as **Expected lifespan (days)** after End date in the Add/Edit form. It replaces the type's learned mean for that one product and skips the 2-finished requirement. Blank, 0, negative or non-numeric values fall back to the learned mean.
- **It is a lifespan, not a timer.** The existing 85% threshold still applies, so a product set to 60 days surfaces at day 51, with time left to reorder. The label and tooltip are worded to match.
- **A spare still keeps it quiet.** The v0.27.8 rule (no reminder while 2 or more units of the type are on hand) is unchanged and applies to these products too.
- **The number follows the product.** Duplicate, "Continue existing bundle" and the ASIN "Look up" all carry it over, so re-buying the same thing does not mean entering it again. It is also in the CSV export, the CSV import template and the JSON template help.
- **Reminders say where the number came from.** A hand-set row reads "52d of 60d expected" with a "your own interval" tag instead of "of ~60d avg", because there may be no average behind it.
- **Needs usage-worker v0.4.0**, which applies the same rule to the email digest. Until both are live, the in-app panel and the email can disagree.

### v0.35.0 — 2026-11-25
- **Why this exists:** the Add dialog refuses to save without `productType`, `productName`, `size`, `unit`, `cost` and `upc`. That is correct for a product, and useless for the moment the user is actually in - interrupted mid-form, or holding an item whose price they will not know until they check the receipt. Before this, the only choices were to invent a number or lose the typing. **Save draft** keeps the form exactly as it stands and runs none of those checks.
- **Drafts are stored in their own subcollection**, `/users/{uid}/drafts/{draftId}`, never in `products`. This is the whole architectural point. A row in `products` with no `cost` or `size` would not sit quietly: it would skew total spend, YTD spend, the rolling 30-day tile, every `$/unit` and `$/day` average, the per-type mean lifespan that drives reorder reminders, the dashboard charts, the row filters, and both CSV and JSON export. Keeping drafts out of that collection means a half-finished product is incapable of reaching any of it. `draftsColl()` sits beside `activityColl()` and reads the same way. The existing security rule, `/users/{userId}/{document=**}`, already matches any depth under a user's own subtree, so **no rules change was needed** - verified rather than assumed.
- **A draft stores `id`, `createdAt`, `updatedAt` and only the fields that had a value**, read through the existing `FIELDS` array. A field added to the product schema later becomes draftable with no change to the drafts code, and the picker's "Filled in: ..." summary picks it up too - it reads each field's name from the form's own `<label>` rather than a second hardcoded map, so the two can never drift apart.
- **The one guard is that a draft cannot be empty.** `purchaseDate` is excluded from that test (`DRAFT_AUTOFILLED_FIELDS`) because the dialog pre-fills it with today's date, so without the exclusion an untouched form would always have looked worth saving.
- **Multiple drafts**, listed newest first in a small picker behind a **Drafts (N)** toolbar button that stays hidden while N is 0, so the toolbar is unchanged for anyone who never saves one. Each row shows the product name (or "Untitled draft"), how long ago it was saved in relative terms, which fields are filled, and Resume / Delete.
- **Resuming** reopens the Add dialog through `openAddDialog()` - so the dropdowns, bundle picker and image preview are all set up the usual way - then overwrites every field from the draft and remembers which draft it came from. A **successful** product save deletes that draft; cancelling leaves it alone, which is the entire reason it was saved. `openAddDialog()` clears the remembered id first, so a plain "+ Add product" can never delete an unrelated draft.
- **Deleting a draft goes through the shared confirm dialog, not a toast.** It destroys typing, and a toast cannot be answered. After a delete the picker stays open on its empty state rather than vanishing from under someone with more than one to clear.
- **Save draft is hidden when it would be wrong:** editing an existing product (the product is already somewhere to keep partial work) and favorite mode (a favorite needs only a type and a name, so there is nothing to be partway through). That visibility is JS-driven rather than `data-tracked-only`, because the editing case depends on `editingId`, which CSS cannot see.
- **Demo mode** keeps drafts in memory for the session and never writes to Firestore, matching the way `saveProduct` intercepts demo mode. The confirming toast says so rather than implying the draft will still be there tomorrow.
- Both new controls are built at the **44px touch minimum**, continuing the v0.34.0 standard for new controls rather than matching the shorter buttons beside them. The picker rows card-stack below 640px so the actions move under the details instead of squeezing the name, keeping the dialog clear of a horizontal scrollbar at any width. Colors are existing custom properties only, all of them contrast-fixed in v0.33.0.

### v0.34.0 — 2026-11-06
- **Add-to-home-screen help that exists on every browser.** The v0.23.0 "Install app" button only appeared when the browser fired `beforeinstallprompt`, which **Safari never does** - so on iOS, the platform where home-screen apps matter most, there was no route at all. It also sat in the signed-in toolbar, so a first-time visitor never saw it either. New `renderInstallHelp()` resolves one of four situations and renders the right thing: **installed** (confirm, offer nothing), **prompt** (a real install button), **ios** (the Share → Add to Home Screen steps, with the share glyph drawn inline because "the share icon" is not findable by someone who does not already know it), **manual** (browser-menu wording for desktop Chrome/Edge and Firefox).
- **Two surfaces, one source.** A **Settings → Add to home screen** section for anyone who went looking, and a short tip on the **signed-out screen** for first-time visitors, since that is the only thing a brand-new visitor sees. Both are rendered by the same function so their wording can never drift apart.
- **The first-visit tip is deliberately not a modal.** An install interstitial over a sign-in screen is the kind of nag that gets a site closed, so it is a quiet dismissible aside under the demo link. Dismissal is remembered (`usage.installHintDismissed.v1`), and it is hidden outright when the app is already installed. iPadOS 13+ reports itself as MacIntel, so the iOS check pairs the platform string with `maxTouchPoints` to tell an iPad from a desktop Mac.
- New controls here are built at the **44px touch minimum** (the install button and the tip's dismiss target), rather than matching the older, smaller buttons elsewhere in the UI.

### v0.33.0 — 2026-11-06
- **iOS home-screen app now runs edge to edge, with safe areas respected.** The A2HS plumbing was already there (apple-touch-icon, `apple-mobile-web-app-capable`, title, manifest, theme-color), but the CSS had zero `env(safe-area-inset-*)`. Added `viewport-fit=cover`, switched the status bar to `black-translucent`, and padded `.site-header` (top/left/right), `main` (left/right/bottom) and the top-center `.toast` (top) with `env()` insets. Both halves had to land together: cover or black-translucent **without** the insets is precisely what puts the header under the status bar. The mobile `@media` block previously reset header and main padding with the `padding` shorthand, which would have clobbered the insets exactly where they matter, so those were re-expressed too. `env()` resolves to 0 elsewhere, so desktop and Android are untouched.
- **Fixed three WCAG AA contrast failures**, all measured rather than eyeballed. `--text-muted` was `#6b7390`: 4.69:1 on white (pass) but **4.37:1 on `--bg`** and **4.49:1 on `--surface-alt`**, both under the 4.5:1 floor for normal text, and the second is the classic near-threshold case that displays as 4.49 and still fails. Now `#636b86`, measuring 5.28 / 4.92 / 5.05. `--success` was `#2d8a5f`: **4.28:1 on white** and only **3.77:1 on the `.badge-active` background**. Now `#277551`, measuring 5.60:1 and 4.94:1. Verified with the antislop contrast checker.

### v0.32.0 — 2026-08-07
- **ASIN-driven form fill.** The Amazon ASIN field gains a **Look up** button. It fills `productType`, `productName`, `brand`, `size`, `unit`, `upc` and `imageUrl` from the most recent product already tracked under that ASIN, then falls back to any UPCitemdb item cached this session carrying it. Never overwrites a field the user has already typed into; reports how many fields it filled.
- **Why it matches local history rather than calling an API — verified, not assumed.** There is no free ASIN → product lookup. Tested against the live endpoints: UPCitemdb's keyword search for an ASIN returns `NOT_FOUND`, and passing an ASIN as `upc` returns `INVALID`; Amazon's Product Advertising API requires affiliate credentials. What *does* work is the reverse — a UPC lookup returns an `asin` field (verified: UPC `012044039540` → `B00B30SHBA`), which v0.28.0 already captures. For a repeat-purchase tracker, an ASIN you are re-buying is nearly always one already in your own history, so that is the index we search.
- **An ASIN or Amazon URL pasted into the UPC box reroutes itself** to the ASIN field with a status message, instead of failing an `INVALID` lookup. Guarded on `normalizeUpc(raw).length >= 8` so a real or part-typed UPC is never hijacked — including the ambiguous all-digit 10-character case, which stays treated as a UPC. Detection covers bare ASINs, lowercase, `/dp/`, `/gp/product/`, `/product/` and `?asin=` URL forms (11/11 unit cases pass).
- Also noted while testing: the shared Apps Script UPC proxy was returning `EXCEED_LIMIT` — UPCitemdb rate-limits per IP and Apps Script pools IPs across many users, so UPC auto-fill is intermittently unavailable through it. Pre-existing behaviour, documented at `UPCITEMDB_URL`, not introduced here.

### v0.31.1 — 2026-08-06
- **Fixed: row action buttons appearing indented on some rows.** The actions cell used `justify-content: flex-end` (v0.17.1), which kept the right edge tidy but left the *left* edge ragged — because rows don't all have the same button count. `History` only renders when a UPC has 2+ price points (`priceHistoryCount(upc) >= 2`), so a product bought only once shows 5 buttons instead of 6 and its whole group slid right, reading as misaligned next to its neighbours. Now `flex-start`, so `Edit / Finish / Duplicate` sit in the same place on every row and a short row simply ends earlier. The `ACTIONS` header was switched from `text-align: right` to `left` to sit over the first button rather than over the ragged far edge.

### v0.31.0 — 2026-08-06
- **`$/unit` column now carries its unit** — `$1.67/oz`, `$0.067/ct`, `$0.22/load` — so the number is interpretable without cross-referencing the Size column. New `formatCostPerUnit(p)` appends the unit in a muted `.per-unit-suffix` span (smaller + `--text-muted`) so the amount stays the thing you read first. `UNIT_ABBREV` shortens only the three units too long to sit in a table cell (`count`→`ct`, `serving`→`srv`, `sheet`→`sht`); everything else passes through unchanged. The share/PNG card already displayed the unit, so this brings the table into line with it.
- **Fixed: per-unit and per-day amounts collapsing to `$0.00`.** v0.16.1 capped `moneyFine` at 2 decimals to stop these columns forcing horizontal scroll — correct for typical values, but it silently broke high-count products. 1000 sheets of toilet paper at $0.89 is `$0.00089/sheet`, which rendered as **`$0.00`**; 500 cotton swabs at $3.49 rendered `$0.01` against a true `$0.007` (a 43% error). New `moneyPrecise()` scales precision with magnitude — `>= $0.10` → 2 decimals, `>= $0.01` → 3, `< $0.01` → 4 — so ordinary values stay exactly as short as before and only genuinely tiny ones get wider. The no-horizontal-scroll constraint that motivated v0.16.1 still holds. Applied to `$/unit` and `$/day` across the table, mobile cards, and the share/PNG card.
- Formatter cache is keyed on `userCurrency` and self-invalidates, so the two existing cache-reset sites didn't need to learn about it. **CSV/JSON export is deliberately unchanged** — it still exports the raw numeric value (`0.067`), not the formatted string, so spreadsheet math keeps working.

### v0.30.0 — 2026-08-06
- **Three configurable month-by-month charts on the Dashboard**, each with a chart-type switcher (Line / Area / Bar) and a range switcher (6M / 12M / 24M / All):
  - **Cost per month** — allocated spend bucketed by `purchaseDate` (falling back to `startDate`). Inventory **is** included here: you paid for it that month even if you haven't opened it. That's deliberately different from `groupAllocatedSpend`, which excludes inventory because it answers a usage-cost question rather than a cash-spent one. Months with no purchases render as a real `0`.
  - **Average $/day by month** — amortized daily burn rate. Each in-use product contributes `allocatedCost / lifespanDays` for the days its lifespan overlaps the month; the month total is divided by *elapsed* days (so the current, partial month isn't averaged against days that haven't happened). Same honest-math approach as the rolling 30-day tile (v0.14.2) — sequential products of the same type don't double-count the way summing per-product `$/day` would. Months with nothing in use are `null` (a gap), not `0`.
  - **Average lifespan by month** — mean `calcDuration` of products **finished** in that month, bucketed by `endDate`. Sparse by nature, so it defaults to Bar; months with no finishes are `null` rather than a misleading zero.
- **Architecture:** one `renderTimeSeriesChart(key)` driven by the `TIMESERIES_CHARTS` config (canvas id, color, compute fn, formatters, empty text), so a fourth series is a config entry plus a compute function rather than another bespoke chart. Shared helpers: `monthBuckets(n)` (inclusive start / exclusive end so overlap math can't double-count a boundary day), `resolveMonthCount()` (`'all'` spans from the earliest date on any product, capped at 120 months so a typo'd year can't render thousands of buckets), `overlapDays()`, `elapsedDaysInBucket()`, `hexToRgba()` for translucent area fills.
- **Prefs persist per chart** at `usage.timeseriesCharts.v1` and mirror to Firestore `uiPrefs.timeseriesCharts` for cross-device sync (same dual-write pattern as v0.27.0). Cloud values are merged over the defaults and validated per field, so an older cloud doc missing a newly-added chart still gets that chart's default, and a malformed doc can't put a chart into an unrenderable state.
- Empty ranges show a centered message instead of an axis-only chart, and hidden canvases are skipped by the dashboard PNG export so they don't paste in as blank rectangles. Controls wrap rather than overflow on narrow screens.

### v0.29.0 — 2026-08-06
- **Bundle "create all N at once."** When "Part of a bundle purchase" is checked and the bundle size is 2+, a new **Create all N at once** checkbox appears (new adds only; hidden while editing). On Save it creates one product per unit — same details, a shared `bundleId`, auto-numbered `bundlePosition` 1…N — instead of the user entering each sibling by hand. Position 1 keeps the form's start/end dates (the unit you're opening now); positions 2…N are created as **inventory** backups (blank dates), the natural state for a just-bought multipack. This pairs with the v0.27.8 reorder-reminder on-hand counting: a fresh 3-pack is 1 active + 2 inventory (3 on hand), so it stays quiet until you're down to your last unit. While the option is on, the manual "which number" field hides (positions are assigned automatically); `syncBundleAllOption()` owns that visibility + the auto-number label. Implementation is a bulk loop in `handleSubmit` (`Promise`-sequenced `saveProduct` per unit, each logged to the activity feed). The `bundleCreateAll` checkbox is a transient UI control — not in `FIELDS`, so it's never persisted on the product.

### v0.28.1 — 2026-08-06
- **Fixed the unread "What's new" dot floating far to the right of the version number.** `.brand-text` is a flex column, so the `.version` button was stretching to the width of the "Usage Tracker" heading above it; the absolutely-positioned `.has-unread::after` dot (`right: 0`) therefore landed at the far edge. Added `align-self: flex-start` so the button shrinks to its own text and the dot sits right beside the version.

### v0.28.0 — 2026-08-06
- **Amazon ASIN field + direct reorder link.** New optional `asin` field on products. It's revealed in the Add/Edit dialog when the store is Amazon (or when an ASIN is already saved, so existing values are never hidden). Accepts either a bare 10-char ASIN or a pasted Amazon product URL — `normalizeAsin()` extracts the ASIN from `/dp/`, `/gp/product/`, `/product/`, or `?asin=` URL forms, uppercases it, and drops unrecognizable input (with a non-blocking toast) rather than storing garbage. When set, an inline "Open on Amazon" link points at `amazon.com/dp/{ASIN}` — a direct product page, far better for reordering than the existing name-based search link. Auto-filled from UPC lookups when UPCitemdb returns an `asin`. Carried over by Duplicate (same physical product → same ASIN). Included in CSV/JSON export + import templates and in search. Cleared on favorite (catalog) entries since it's a tracked-purchase field. `syncAsinField()` handles reveal/hide + link sync and is called on every dialog-open path and on store `change`.

### v0.27.8 — 2026-08-06
- **Reorder reminders no longer go permanently silent for types you keep stocked.** v0.27.3 suppressed a reminder whenever *any* inventory item of that type existed. For anyone who keeps a rolling backup (e.g. always one spare deodorant), that silenced the reminder forever — the email digest included. This was the cause of reminder emails stopping after 2026-05-24 (when the matching worker change, v0.3.1, went live). New rule: count **on-hand units** of the type (active + inventory; finished don't count) and suppress only while that count is **≥ 2** — i.e. there's a genuine spare beyond the one running low. Down to your last unit and it's running low → the reminder (and email) return. Implemented identically in `computeReorderReminders` (app) and `computeReminders` (usage-worker v0.3.3) so the in-app panel and the email digest stay in sync.

### v0.27.7 — 2026-07-20
- **Product image / brand logo promoted to its own table column.** Follow-up to v0.27.6: rather than keeping the thumbnail inline at the start of the name cell, it now has a dedicated `Image` column between `Type` and `Name`. This aligns every product name at the same left edge and lines the thumbnails up in a clean vertical strip — easier to scan a long list. Implementation: new non-sortable `<th class="col-image-head">` (no `data-sort`, so the sort handler ignores it) + a `col-image` `<td>` per row holding the logo/image `<img>`; the name cell is back to holding only the title. Column is toggleable via the existing Columns manager (`TOGGLEABLE_COLUMNS` key `image`, hidden through `body.cols-hide-image` targeting the header class + `td.col-image`), defaults visible for everyone (missing key resolves to `true` in the `{...defaults, ...saved}` merge). `.col-image` is `width:1%; white-space:nowrap` so it collapses to thumbnail width and never steals room from data columns. Bundle-siblings panel colspan bumped 17 → 18. Mobile is unaffected — the card layout hides all desktop cells generically, and the mobile card keeps its own `.mc-thumb`. The v0.27.6 `.name-cell-inner` flex rule is removed (superseded).

### v0.27.6 — 2026-07-20
- **Fixed: brand logo stacked above a wrapping product name in the desktop table.** A product with both a brand logo and a long name (e.g. "Old Spice High Endurance Pure Sport Deodorant") rendered the logo on its own line *above* the title instead of beside it. Root cause: the logo `<img>` (inline-block) and the title `<button>` (inline) shared the `.name-cell` `<td>` as inline flow; when the title wrapped, the inline-block logo ended up on its own line. Fix wraps both in a new `.name-cell-inner` span that is `display:flex; align-items:center` on desktop (`min-width: 721px`), so the logo is a fixed-width (`flex-shrink:0`) flex item pinned left and the title is a `min-width:0` flex item that wraps in the remaining space beside it. A non-wrapping flex row can't push the logo onto its own line. Considered giving the logo its own table column but rejected it — it would widen the table (against the v0.17.0 column-consolidation work) and sit empty for the many products with no brand logo. Mobile card layout (`.mc-thumb`) was already a flex row and is unaffected.

### v0.27.5 — 2026-06-12
- **New: `legal.html` — Privacy Policy, Terms of Use, and Disclaimer on one page.** Linked from the footer of the app (also visible in demo mode, since the disclaimer applies to demo visitors too). Self-contained inline CSS matching the 404 page's design tokens, so it renders cleanly even if the main app bundle breaks. Table of contents at the top jumps between the three sections. Privacy section enumerates what data is stored, where it lives (Firestore + localStorage), who else the app talks to (Google, UPCitemdb, OpenFoodFacts, openFDA, logo.dev, Resend), and what the app explicitly does *not* collect (no analytics, no ads, no location, no camera images ever leave the device). Terms section covers personal-use only, provided-as-is, no professional advice, service availability, limitation of liability. Disclaimer section is the practical version — what reorder reminders / cost math / FDA recall alerts actually mean and don't mean (reminders are averages built from your own data; recalls are brand-only matched and imprecise; always verify on the FDA site). Honors `prefers-color-scheme: dark` since this is often the first page a curious visitor reads and shouldn't blind them. Included in the OG-embed set (canonical URL, twitter card) so a shared link renders cleanly.
- **Refreshed the 404 page's version chip and meta version** from v0.15.5 / v0.18.2 to v0.27.5. The 404's layout is unchanged; just the stamped version. Custom 404 has existed since v0.14.4 — this release doesn't add one, it just makes sure its version markers keep up with the rest of the site.

### v0.27.4 — 2026-06-12
- **Fixed: Help "?" button in the toolbar looked like a broken character.** The v0.26.0 button inherited `.btn-ghost` styling, which sets background AND border to transparent. The only thing actually visible in the toolbar was a faint muted "?" floating in space — easy to read as a glyph that failed to render or an incomplete element. Now it has explicit affordance: a 30×30 circle with a visible 1.5px primary-blue border, a light primary-tinted background, and a primary-colored "?". Hover fills it solid blue with a white "?" (unchanged from before). Selector compounded as `.btn-ghost.btn-help-icon` to outrank `.btn-ghost` without depending on stylesheet order. Behavior unchanged — still opens the welcome/help dialog.

### v0.27.3 — 2026-05-24
- **Fixed: reorder reminders firing when a backup of the same product type is already in inventory.** The reminder logic computes each `productType`'s mean lifespan, then walks active products and flags any that have used ≥85% of their type's mean. Now it first builds a set of `productType`s that have at least one item in inventory (`isInventory`) and skips those types in the active-iteration loop. The point of the reminder is "buy more before you run out" — if you've already got an unopened replacement sitting on the shelf, you don't need a nudge to reorder. Matched by type (the category), not exact product/UPC, because the user mental model is "do I have any X waiting?" Both the in-app **Reorder reminders** panel and the daily email digest (`usage-worker` v0.3.1) apply the same check, so they stay in sync. See `computeReorderReminders` in `app.js` and `computeReminders` in `usage-worker/src/index.js`.

### v0.27.2 — 2026-05-15
- **Fixed: horizontal scrollbar on iPhone caused by the pre-tax toggle.** The v0.25.1 unified-toolbar layout pinned `.display-controls` to `flex-shrink: 0` so the search bar couldn't squeeze it on desktop. That pin broke mobile: when the pre-tax toggle's label "Show pre-tax prices" plus the track were wider than the viewport, the section insisted on intrinsic width and triggered a page-level horizontal scrollbar. Mobile override now lets `.display-controls` shrink, lets `.pretax-toggle` wrap internally, and lets the label break on words / anywhere if needed. Label now wraps to a second line below the track on narrow screens instead of pushing past the right edge.

### v0.27.1 — 2026-05-15
- **Trend banner is clickable.** The Trend panel at the top of the page now opens a drill-down modal showing the products that make up the trend. Each `INSIGHT_GENERATOR` returns `{text, kind, payload}` (was just a string); `openTrendDrillDown(insight)` routes by `kind`:
  - **topSpend / topPerDay** → list of products in the called-out category, sorted by allocated cost / $/day descending.
  - **longestActive** → opens the Edit dialog for that one product directly (single-product modal would have been weird).
  - **recentlyFinished** → list of products finished in the last 30 days sorted by end date, with each product's total lifespan as the right-side amount.
  - **inventoryPileUp** → list of all current inventory items with their value.
  - **cold** (educational "did you know" facts) → no drill-down; banner stays a plain `<div>` since there's no data to show.
- **`showDetailModal(detail)` extracted** from `openStatDetail` for reuse. The stat-detail-dialog now backs both stat-tile and trend drill-downs. New optional `detail` fields: `amountLabel` (override the right-column display, e.g. "92 days" instead of "$5.00"), `subline` (override the default "type · date" sub line), `hideTotal` (skip the Total bar when the column doesn't meaningfully sum), `totalLabel` (override "Total").

### v0.27.0 — 2026-05-15
- **Cross-device preference sync.** All viewing preferences — `preTaxMode`, `densityMode`, `columnVisibility`, `userCurrency`, `activityPageSize`, `changelogLastSeen` — now mirror to Firestore at `/users/{uid}/meta/uiPrefs` so they follow the user across browsers and devices. Set your favorite columns + density on the laptop, sign in on the phone, same view appears.
- **Architecture:** single combined doc (one read on sign-in instead of N), `setDoc({merge:true})` per field so concurrent writes from different fields don't clobber each other. localStorage remains the synchronous backing — every preference change writes to localStorage first (instant feedback, offline-safe) and fires a Firestore write in the background. Cloud is the cross-device source of truth and wins on conflict (applied over local on each sign-in).
- **Migration:** first-time users (no cloud doc yet) get their current localStorage values seeded to the cloud automatically, so existing users don't lose their preferences. New helper `saveUiPrefsField(field, value)` is fire-and-forget — never blocks the UI on a network call.
- **changelogLastSeen** specifically uses a loose semver comparison so the NEWER value wins regardless of which side has it. Prevents a stale device from re-arming the unread dot when sync runs the other direction.
- Demo mode (`?demo=1`) intentionally skips cloud writes — there's no real user to write under.

### v0.26.1 — 2026-05-15
- **Welcome-seen state is per-account, not per-browser.** v0.26.0 stored "you've seen the welcome" only in `localStorage`, which meant signing in on a new device or different browser re-triggered the onboarding modal. State now lives in Firestore at `/users/{uid}/meta/welcomeSeen` so it follows the user across devices. localStorage still gets written for instant same-session dedup (no Firestore round-trip needed if `onAuthStateChanged` fires twice on a page load), but the cloud doc is the cross-device source of truth.
- **Migration handled transparently.** Existing users who already dismissed the welcome modal under v0.26.0 have `localStorage.usage.welcomeSeen.v1=1` but no cloud doc. On their next sign-in we honor the local flag AND fire-and-forget a cloud write to seed the doc, so they don't see the modal again on any device.

### v0.26.0 — 2026-05-15
- **Welcome / Help modal.** New first-time onboarding gate that auto-opens once on a user's very first sign-in (tracked via `localStorage.usage.welcomeSeen.v1`). Three sections:
  - **Why this exists** — short explanation of the problem (household consumables get used up quietly, you only notice when standing at the mirror with an empty tube) and what the app does about it (visibility into when products are running low, per-day cost, brand longevity, optional email reminders).
  - **Getting started in three steps** — Add a product (UPC scan auto-fills brand/image/type) → Track when you start using it → Mark it finished when it runs out. After a few finished products in a category, the app learns the average lifespan and starts surfacing reorder reminders.
  - **Worth knowing** — pointer to the clickable stats, email reminder opt-in, bundle support, demo mode (`?demo=1`), PWA install path.
  - **Privacy callout** — quick note on where data lives + how to export.
- **"?" Help button** in the user-chip toolbar (between the user name and Install / Settings / Sign out) opens the same modal at any time. Modal marks itself seen on first open, so manually reopening it via the Help button doesn't re-arm the auto-trigger.
- Demo mode (`?demo=1`) intentionally skips the auto-open since demo users are already exploring without commitment.

### v0.25.3 — 2026-05-15
- **Semver in the browser tab title.** `document.title` now reads `Usage Tracker · v0.25.3` (or whatever the current version is). Set on `DOMContentLoaded` from `APP_VERSION` so it stays in lockstep with the header chip and the `<meta name="version">` tag — single source of truth, no manual duplication. Visible in the OS title bar, the tab strip, the Cmd/Alt-Tab switcher, and any pinned tab tooltip. `share.html` and `404.html` keep their own static titles since they don't load `app.js`.

### v0.25.2 — 2026-05-15
- **"What's filtered" visual feedback.** Two complementary signals when a stat tile applies a row filter:
  - **Selected stat tile** — the Active / Inventory / Finished tile stays highlighted in solid primary blue while its filter is in effect, so the user can see which group is on screen. The Tracked tile intentionally never highlights since `filter='all'` is the default state. Total / YTD / Last 30 days tiles don't get a selected state either — they open the drill-down modal but don't apply a persistent filter.
  - **Filter indicator pill** — a small chip appears next to the view-tabs reading `Showing only: Active` (or Inventory / Finished) with an inline `×` to clear back to "all". Visible only on the Table view and only when a specific filter is applied. Clicking `×` sets the filter back to `all` via the standard `setFilter('all')` path.
- State syncs from `currentFilter` + `currentView` via `applyStatSelectedState()` called from `setFilter()` and `setView()` plus once on page load. No new state to track — both visual signals derive from the existing filter/view state.

### v0.25.1 — 2026-05-15
- **Unified table toolbar.** Filter tabs (All / Active / Inventory / Finished / Reset), the search bar, and the display controls (Currency / Pre-tax / Density / Columns) now share a single horizontal row instead of stacking on three. Filter tabs sit on the left, search grows to fill the middle, display controls anchor the right. Wraps cleanly on narrow widths so mobile still gets a sensible stacked layout. Frees ~80px of vertical space at the top of the table view — the products list now starts much closer to the stats bar.

### v0.25.0 — 2026-05-15
- **Clickable stat tiles.** Each tile in the stats bar now drills down. Count-based tiles (Tracked / Active / Inventory / Finished) switch the Table view + apply the matching row filter. Amount-based tiles (Total spend / YTD / Last 30 days) open a new stat-detail modal listing every contributing product + its individual contribution to the total, sorted descending. Click any row in the breakdown to open that product's Edit dialog. YTD daily cost stays non-clickable — it's a category-rate sum, not a per-product breakdown, so a drill-down list wouldn't read cleanly.
- **Display controls moved.** Currency / Pre-tax toggle / Density / Columns dropdowns now sit inside the Table view directly above the search bar, instead of at the top of the page above the stats. Stats get prime visual real estate at the top; controls are still one tap away when you need them. Density + Columns continue to be hidden on mobile per v0.17.5.
- **Demo banner reworked.** Was a soft primary-tinted in-page panel; now fixed at the top of the viewport in solid primary blue with white text. Reads as "you're in a mode," not "this is part of the website." `body.is-demo-mode` adds top padding (44px desktop / 64px mobile) so the fixed banner doesn't overlay the site header.
- **Demo data fully fictional.** Replaced real consumer brands (Old Spice, Crest, Head & Shoulders, etc.) with made-up names: FreshGuard, BrightSmile, ScalpClear, MintGlide, DentalGuard, GumShield. Demo UPCs now use the reserved `000000-` prefix range so they can't collide with real products. "Demo user" / card `0000` for buyer/card fields. Demo session reads as obviously synthetic.
- **Thumb size belt-and-suspenders.** Added explicit `width`/`height` HTML attrs to the brand-logo and product-image `<img>` tags in the desktop table and mobile cards. The browser now sizes them correctly even if the service worker is serving a stale `style.css` from cache — fixes the "thumb renders at natural 64px" failure mode some users were seeing.

### v0.24.1 — 2026-05-15
- **Mobile card layout fix.** The brand logo / product thumbnail was sitting in the `mc-head` flex row at 32px, stacked above the wrapping product name like its own banner. Moved it into a new `.mc-title-row` that flows inline with the title at 22px (matches the 17px / 1.3 line-height of `mc-name`). `mc-head` now just contains the product-type chip and status pill. Reads as part of the title now.
- **Backfill report split by reason.** "Updated N, skipped M" with no explanation was confusing. Now categorizes M into: **"not found in UPC database"** (actionable — open the row and type the Brand manually for a logo), **"matched but no new data"** (rare; database has the UPC but no brand/image string), and **"errors"** (network/auth/proxy failures). Skipped products are also console.groupCollapsed'd with names + UPCs so future debug sessions can spot patterns (mistyped UPCs, store-brand items, etc.). Explains the v0.24.0 case of "I clicked backfill but 15 are still skipped" — those are UPCs that genuinely aren't in UPCitemdb + OpenFoodFacts (typically store brands like Target Up&Up, Walmart Equate, or older SKUs).

### v0.24.0 — 2026-05-15
- **Backfill bypasses the cached-miss trap.** Previously, the "Backfill brand & images" button in Settings called `lookupUpc(p.upc, { forceFresh: false })` which honored the L1/L2 cache — and that included cached *misses*. So any product whose UPC was looked up once when UPCitemdb was rate-limited or returned an error got cached as `source: 'miss'` and silently skipped on every subsequent backfill. Flipped to `forceFresh: true` so each backfill retries every candidate product from scratch.
- **Smarter brand → logo.dev domain mapping.** The v0.15.2 MVP heuristic — lowercase + strip non-alphanumerics + append `.com` — silently failed for a bunch of common brands. Examples: "Head & Shoulders" → `headshoulders.com` (real is `headandshoulders.com`); "Sam's Club" → `sam'sclub.com` (real is `samsclub.com`); "Oral-B" → `oral-b.com` (real is `oralb.com`). Two-part fix:
  - **Algorithm rewrite:** insert "and" for `" & "` *before* stripping, then strip apostrophes (curly + straight), strip periods, preserve hyphens, strip anything else. Order matters — ampersand needs to become "and" before the strip pass catches it.
  - **`BRAND_ALIASES` table** for ~15 personal-care brands whose actual domain doesn't follow the obvious pattern: Head & Shoulders, P&G, St. Ives, Mr. Clean, Dr. Pepper, Dr. Bronner's, Oral-B variants, Q-Tips, L'Oréal variants, Estée Lauder, Always, Tampax.
- **How to apply:** open **Settings → "Backfill brand & images"** to retry your older products. Logos that were missing should now resolve for the alias'd brands.

### v0.23.2 — 2026-05-15
- **Site footer with the demo link.** Pinned a small `<footer>` at the bottom of `main-wrap` with a *"Try the demo →"* link so signed-in users have a quick "share this with a friend" path without hunting through Settings. Hidden in demo mode itself via `body.is-demo-mode .site-footer { display: none }` since the demo banner already pins an Exit link there. Auth-gate's existing "Or try the demo first" link is unchanged — that one's targeted at signed-out visitors.

### v0.23.1 — 2026-05-15
- **Mirror privacy fix.** The v0.23.0 `sw.js` comment header named both the primary and secondary repos in prose, and the existing 3-pass sed scrub in the mirror workflow only caught `github.io` references — bare account names slipped through. Rewrote the comment to use generic language (primary / secondary deployment) AND added pass 4 + 5 to the workflow that rewrite bare account-name strings as defense-in-depth so future contributors can't accidentally re-introduce the leak. `SHELL_VERSION` in `sw.js` bumped so the service worker re-caches the cleaned-up shell on next visit.

### v0.23.0 — 2026-05-12
- **PWA installability.** New service worker at `sw.js` enables the `beforeinstallprompt` event on Chrome / Edge / Android Chrome — those browsers require an active SW with a fetch handler before they'll surface the install banner. (Manifest, icons, theme-color, apple-touch-icon were already in place since v0.14.4 but installability was missing without the SW.) On Chrome / Edge / Android: an **"Install app"** button now appears in the user-chip toolbar whenever the browser deems the page installable and it's not already running standalone — clicking calls the saved prompt. On iPhone: Safari users add to home via the share menu as before; Safari never fires `beforeinstallprompt`, so the button stays hidden there.
- **Cache-first app shell.** SW caches `index.html`, `style.css`, `app.js`, `firebase-init.js`, `manifest.webmanifest`, favicons, and OG images. Subsequent loads are instant. `SHELL_VERSION` constant drives cache invalidation — bumped on each release that touches the shell. Cross-origin requests (Firebase modules from gstatic, Chart.js from jsdelivr, FDA recall API, logo.dev, Identity Toolkit, the UPC Apps Script proxy) pass through untouched so live data stays live.
- **Offline-friendly demo mode.** Bonus side-effect: `?demo=1` now works fully offline once the shell is cached, since demo doesn't need network for any of its features.
- **Idle-deferred SW registration.** Service worker registration uses `requestIdleCallback` (with `setTimeout(…, 1500)` fallback) so the SW install doesn't compete with first-paint resource fetches.

### v0.22.1 — 2026-05-12
- **Hide the Dashboard tab on mobile.** Charts don't render usefully at narrow widths — six Chart.js canvases compress into illegible cramped boxes. Hiding the tab also keeps the lazy-loaded Chart.js bundle (~200KB) from ever fetching on mobile-only sessions. CSS-only change. Desktop is unchanged — all four tabs still show there.

### v0.22.0 — 2026-05-12
- **Demo mode via `?demo=1`.** Adding `?demo=1` to the URL bypasses Firebase Auth and loads the app with 10 hardcoded sample products (Underarm / Toothpaste / Shampoo / Toothbrush / Floss) in a realistic mix of active / inventory / finished — including a 4-pack toothpaste bundle and finished pairs that establish a meaningful per-type mean lifespan, so the dashboard charts and reorder reminders panel both fire on the sample data. `saveProduct` / `deleteProduct` / `saveCustomTypes` intercept demo mode to be in-memory no-ops with a `Demo mode — changes only last for this session` toast; nothing reaches Firestore. Recall API check is skipped (don't burn quota or pollute the UI with real recall data on fictional products). Visible banner at the top of `main-wrap` keeps the demo state obvious; "Sign out" relabels to "Exit demo" and strips the `?demo=1` flag on click. Auth-gate page gets a low-key "Or try the demo" link below the Google sign-in CTA. Pattern matches the `sick` repo's demo mode.

### v0.21.0 — 2026-05-12
- **Possible-recall alerts (Minimal v1).** A new banner at the top of the page surfaces any open FDA recalls for brands in your tracked products. Architecture: per-unique-brand query against `api.fda.gov/drug/enforcement.json` (free, no key, 1000 req/day quota), filter to `Ongoing`/`Pending` status + ≤12 months old, dedupe by `recall_number`, sort by severity. Results cached for 24 hours in `usage.recallCheck.v1`; dismissals persist in `usage.recallDismissed.v1`. Severity-tinted cards: Class I (red, severe) / Class II (amber, moderate) / Class III (blue, low). Each card has a `×` dismiss; panel header has a `Dismiss all`. Brand-only matching is imprecise — the panel explicitly says "verify on the FDA page before acting" and links each card to the FDA Reports portal. Polite 200ms delay between per-brand requests. Falls through silently when FDA is unreachable. No email side yet — that's the future v2 server-side cron in usage-worker.

### v0.20.1 — 2026-05-11
- **One-tap Start button for inventory products.** Mirror of the v0.14.1 Finish flow: each inventory row (desktop + mobile) now shows a Start button alongside the other row actions. Tapping it opens a small dialog with today's date pre-filled (bounded by `purchaseDate` if set, and capped at today so you can't start in the future). Confirming saves the product with that `startDate`, flipping it from inventory → active. Saves you from opening the full Edit dialog just to set one field. Mobile gets a primary-blue Start button (visually distinct from Finish's success-green) to differentiate "begin tracking" from "complete tracking."

### v0.20.0 — 2026-05-11
- **New "What's new" modal.** Inspired by the Harvest changelog pattern (per user reference screenshot). Clicking the version chip in the header opens a modal with filter tabs (All / New feature / Improvement / Fix), a vertical primary-blue dotted timeline, and short plain-English entries with status pills (NEW = primary blue, Improvement = success green, Fix = amber). Data lives in a new `CHANGELOG` const in `app.js` — separate from this verbose technical changelog so user-facing copy can stay short and action-oriented. Backfilled with 11 entries covering v0.14.1 → v0.20.0.
- **Unread indicator.** A small primary-blue dot appears on the version chip when the latest changelog entry's version is newer than what the user has previously seen (`usage.changelogLastSeen.v1` in localStorage). The dot clears the moment the user opens the modal. Encourages discovery without nagging.
- **Version chip is now a button** (was a `<span>`), with hover/focus states matching the theme. Keyboard-accessible by default.

### v0.19.0 — 2026-05-11
- **Catalog expansion: more product types + seed stores.**
  - **Six new seed product types** added to the Add-product type dropdown: **Conditioner**, **Razor**, **Skincare**, **Makeup**, **Feminine hygiene**, **Intimate**. Anyone with no custom types yet sees these alongside the original eight (Underarm, Toothbrush, Toothpaste, Floss, Mouthwash, Facewash, Shampoo, Soap). Custom types from existing users are still preserved and merged in.
  - **Fifteen seed stores** pre-populated in the store dropdown: Amazon, Target, Walmart, Costco, Sam's Club, Walgreens, CVS, Kroger, Jewel-Osco, Mariano's, Meijer, Trader Joe's, Whole Foods, Publix, Wegmans. Stores you've already used in past products are still merged in and the combined list is alphabetized for predictable scanning.
  - **UPC auto-categorization rules extended** so the productType field auto-fills correctly when scanning items in the new categories. Examples: *moisturizer / lotion / serum / sunscreen / SPF / "skin care"* → Skincare; *tampon / pad / menstrual / "period care"* → Feminine hygiene; *condom / lubricant* → Intimate; *lipstick / mascara / foundation / eyeliner / eyeshadow / concealer / blush / cosmetic* → Makeup; *razor / shaver / shaving cream / shaving gel* → Razor; *conditioner* → Conditioner.

### v0.18.2 — 2026-05-11
- **Pre-tax display now defaults ON for new users.** Most cost data entered into the app is the pre-tax price (UPC databases return MSRPs without tax, and shoppers typically remember pre-tax sticker prices). Anyone who has explicitly toggled the switch either direction keeps their choice; only users with no persisted preference yet flip to the new default.
- **New "Backfill brand & images" button in Settings.** Older products added before the UPC lookup auto-captured brand names (v0.15.2) and product images (v0.7.15) were rendering without a logo or thumbnail. The new button walks your tracked product list, looks each one up in the UPC database, and fills in any missing brand or image data — without ever overwriting fields you've already set yourself. Polite 300ms delay between lookups so we don't hammer the API.
- **Canonical URLs across all HTML pages now point at `dev.rizzo.cc/usage`.** Search engines and social-media crawlers treat that as the source-of-truth even when the page is reached via the secondary github.io deployment. Added `<link rel="canonical">` to `index.html`, `share.html`, and `404.html`; updated `og:url`, `og:image`, and `twitter:image` everywhere; share previews now show the dev.rizzo.cc URL regardless of which deployment the link was copied from.

### v0.18.1 — 2026-05-11
- **Tightened the mirror's privacy scrub.** v0.18.0 sed only rewrote full-hostname matches like `itsavibecode.github.io` → `dev.rizzo.cc`, but the v0.18.0 changelog header in `app.js` itself referenced "the github.io URL" in descriptive prose, which slipped through. Rephrased the comment header to use generic language (primary/secondary deployment), AND added a third sed pass in the workflow that rewrites bare `github.io` → `rizzo.cc` as defense-in-depth so future descriptive references can't accidentally leak the cross-account relationship.

### v0.18.0 — 2026-05-11
- **Secondary deployment at `dev.rizzo.cc/usage`.** The github.io URL stays as the source-of-truth deployment. A new GitHub Action (`.github/workflows/mirror-to-dev.yml`) automatically mirrors the static files into a `/usage` subfolder of a second repo on every push to main. After the Pages rebuild on the second repo, `dev.rizzo.cc/usage/` serves the same app.
- **Scrubbed the OG share-card image.** The `og-image` had `itsavibecode.github.io/usage` rendered into the bottom-right corner — when someone shared a `dev.rizzo.cc/usage/` link to Discord/Slack/X, the preview image leaked the github.io origin. Removed the URL text from `og-image.svg` and re-rendered `og-image.png` with `npx sharp-cli`. Same card now works at any deployment URL.
- **Mirror workflow privacy measures.** `README.md`, `.github/`, and `firestore.rules` are excluded from the copy. A sed pass rewrites any remaining `itsavibecode.github.io/usage` references in HTML / JS source comments to `dev.rizzo.cc/usage` for the mirrored copy only (the source repo keeps its github.io refs since those still work at the github.io deployment). Commit messages on the target repo are generic ("Update /usage") with `github-actions[bot]` as the author — no source-repo or personal identifiers in the commit history.

### v0.17.8 — 2026-05-08
- **PageSpeed pass round 2 — lazy-load Chart.js.** The ~200KB Chart bundle was being eagerly imported at the top of `app.js` even though it's only used on the Dashboard tab and the per-row price-history dialog. Users who never visit those paths were paying the full parse cost on every load. Replaced the top-level import with a new `ensureChart()` async helper that fetches and registers the module on first call and caches it afterward. `renderDashboard` is now async and awaits `ensureChart()` before drawing the 6 dashboard charts; `renderPriceHistoryChart` similarly awaits before instantiating its line chart. A failed import (CDN hiccup) clears the cached promise so the next call retries fresh. Same lazy pattern already used for html2canvas (PNG export) and @zxing/browser (UPC scanner).

### v0.17.7 — 2026-05-08
- **PageSpeed pass round 1 (HTML hints).** No JS changes; just markup tweaks the browser uses to overlap network with parsing.
  - `<link rel="preconnect">` for `www.gstatic.com` (Firebase modules) and `cdn.jsdelivr.net` (Chart.js + later html2canvas/zxing). DNS resolution + TLS handshake start in parallel with HTML parsing instead of waiting for the first import to discover the origin.
  - `<link rel="dns-prefetch">` for `img.logo.dev` (brand logos shown post-auth) and `identitytoolkit.googleapis.com` (sign-in). Lighter weight than preconnect — just resolves DNS — for origins hit later in the session.
  - `<meta name="color-scheme" content="light">` so browsers don't transiently apply dark-mode form-control styling during initial paint.
  - `fetchpriority="high"` + `decoding="async"` on the two LCP-candidate `favicon.svg` references (header brand 36px and auth-card 56px). The browser prioritizes them over deferred resources and decodes off the main thread.

### v0.17.6 — 2026-05-03
- **New Finished tab in the row-filter bar.** The filter strip above the table had All / Active / Inventory but no easy way to look at products you've already used up. Added a Finished tab that filters to rows with an end date — useful for sorting through history (e.g. find the longest-lasting toothpaste, see total spend on items you've actually finished). Tab state persists in localStorage like the others, and the empty-state message guides you toward the per-row Finish button on active products.

### v0.17.5 — 2026-05-03
- **Hide Density + Columns controls on mobile.** Both only affect the desktop table — mobile uses the stacked card layout where every desktop `td` is `display: none` and a `.mobile-card-cell` renders the row as a stacked card instead. So a Compact density or a hidden Cost column had nothing to act on, and the toggles were just visual noise above the cards on phones. Currency and Pre-tax stay visible because they affect cost numbers shown in the cards too.

### v0.17.4 — 2026-05-03
- **Bundle-aware cost UI in the Add/Edit dialog.** The schema treats `cost` as the FULL bundle price (allocatedCost = cost / bundleSize), but the static label "Cost (pre-tax)" never said so — easy to enter a per-item price by mistake and end up undercounting your spend by a factor of bundleSize. When you tick **Part of a bundle purchase**, the cost-field label rebrands to **Bundle total cost (pre-tax)** and a live helper line shows the per-item derivation as you type: *"Per-item cost: $3.50 each."* Updates on every change to bundle size or cost. The desktop bundle chip in the table also gets a hover tooltip with the per-item cost for confirmation without opening the row. No data-model changes — same math, just transparent.

### v0.17.3 — 2026-05-03
- **Fixed: Scan button overflow on mobile.** In the Add product dialog, the UPC field's input + Look up + Scan buttons couldn't all fit on one line at narrow widths — Scan was getting pushed past the right edge, forcing a horizontal scroll inside the dialog. Mobile flex-wrap rule now puts the input on its own first row and the two buttons sharing the second row equally below it.

### v0.17.2 — 2026-05-03
- **Fixed: duplicate row-action buttons on mobile.** v0.17.1's flex-wrap rule on `.actions-cell` accidentally won the specificity fight against the mobile-only `display: none` rule that hides desktop cells, so phones were rendering both the desktop action buttons (Edit / Finish / Duplicate / History / Share / Delete) AND the mobile card's own button row, stacked. Fixed by scoping both v0.17.1 rules (name-wrap + actions-flex) inside `@media (min-width: 721px)` so they only apply on desktop. Mobile cards are now back to their single button row.

### v0.17.1 — 2026-05-03
- **Long product names now wrap** onto multiple lines instead of forcing the Name column to grow to fit. The cell caps at 280px and uses word-break, so a long SKU title like *"Old Spice High Endurance Male Deodorant Stick Pure Sport Scent - 6 oz"* fills 2–3 vertical lines instead of one very wide horizontal one.
- **Row-action buttons** (Edit / Finish / Duplicate / History / Share / Delete) are now flex-wrap'd. When the cell is narrow they stack onto a second row instead of forcing the table to scroll horizontally. Since the row is usually already 2 lines tall thanks to the wrapping name, stacking buttons doesn't add height overall — it just lets the buttons share the existing vertical space and reclaims horizontal width for the data columns.

### v0.17.0 — 2026-05-03
- **Desktop table consolidation.** The product table was 18 columns wide and forced horizontal scrolling on most monitors. Four changes shipped together:
  1. **Store + Buyer + Card merged into one Bought by column.** Each piece keeps its filter-chip behavior; missing pieces are skipped, so a row that only has a store still reads cleanly. Sort by *Bought by* orders by store first, then buyer, then card. Saves two columns of horizontal width.
  2. **New Density toggle (Comfortable / Compact)** in the display-controls bar above the stats. Compact tightens row padding and shrinks the table font, fitting ~15% more rows per screen on the same monitor. Persists per browser.
  3. **Notes column auto-hides** when nothing in the current view actually has notes. Independent of the manual columns preference — if you turn Notes on but no current row has any, the column still hides itself for now and reappears the moment a visible row gets a note.
  4. **New Columns dropdown** in the display-controls bar lets you toggle any non-essential column on or off (everything except Name and Actions). State persists per browser. *Reset* clears the override and shows everything again.
- Combined effect on the live table: 18 columns → 16 columns by default, and you can drop further from there if you want a tighter view (e.g. hide UPC + Duration + Purchased on a 1080p screen). Compact density on top of column hiding gets the same data into a fraction of the original horizontal space, and nothing's lost — every value is still on the row, you're just choosing which to display.

### v0.16.1 — 2026-05-03
- **$/unit and $/day columns now show 2 decimal places instead of 4.** The 4-decimal precision (`$1.0412/oz`) was forcing horizontal table scrolling on reasonable-sized monitors, and at personal-tracker scale ($1–2 per oz, a few cents per day) the extra digits were noise rather than signal. Affects every place `moneyFine()` is called: table cells, dashboard cards, mobile card subtitles, chart axes/tooltips, trends-panel insight sentences, and PNG export labels.

### v0.16.0 — 2026-05-03
- **New: email reorder reminders.** A daily digest emails you when active products are approaching their average lifespan, so you can reorder before they run out. Opt in via the new **Settings** button in the user-chip toolbar — tick the box, optionally point reminders at a different email, save. The in-app reorder reminders panel is unchanged; the email is just a push version of the same algorithm so you don't have to open the app to know it's time. Backed by a small Cloudflare Worker (`usage-worker`) that runs at 8am US Eastern, computes which actives are at ≥85% of their type's average lifespan, and sends one Resend email — capped at one per week so persistent reminders don't spam. Worker source and deploy steps live in [`usage-worker/`](https://github.com/itsavibecode/usage-worker).

### v0.15.5 — 2026-04-30
- **Fixed: Duplicate button text wrapping on mobile cards.** With 5+ action buttons (Edit / Duplicate / History / Share / Delete, plus Finish for active rows), the row was forcing every button to a `min-width: 64px` while "Duplicate" needed ~100px. Result: the label wrapped to two lines mid-button, breaking text centering and stretching the row vertically. Fixed by dropping `min-width`, adding `flex-wrap: wrap` on the actions row, and `white-space: nowrap` on the buttons. Each button now sizes to its label, and if the row can't fit them all on one line, they wrap to a second line cleanly.

### v0.15.4 — 2026-04-30
- **Fixed: UPC lookup wasn't auto-filling size for many products.** UPCitemdb's dedicated `size` field is empty for a lot of records (e.g. the Old Spice deodorant has `size:""` while the actual `6 oz` is embedded in the title). New title-fallback parser scans for `<number> <unit>` patterns and uses the LAST match — titles almost always end with the size (`"... - 6 oz"`, `"... 4.7 oz"`). Validated against real titles: Old Spice 6 oz, Crest 4.7 oz, Pantene 12 fl oz, "Pack of 3 - 8 oz bottles" (correctly picks 8 oz, not the bare 3). Falls through to the same canonical-unit normalization as the `size` field.

### v0.15.3 — 2026-04-30
- **Fixed: Duplicate of a bundled product threw "Position already taken."** Was inheriting the source row's `bundleId` from v0.7.13, which made the duplicate a sibling of the original physical bundle. When you actually bought a *separate* physical bundle (e.g. a second 2-pack of the same deodorant), Duplicate is now what you want and starts a fresh bundleId. If you want a sibling within the same physical bundle, use the **Continue existing bundle** picker at the top of the dialog instead.
- **Fixed: toast notifications appeared underneath modal dialogs.** The browser's modal-dialog top layer beats CSS `z-index`, so a toast in the regular DOM was always behind. Toast is now a `<dialog>` element that uses `.show()` (non-modal) — same top layer as the modals, so it floats above everything. Also moved to top-of-viewport instead of bottom.
- **Fixed: UPC lookup error messages getting overwritten.** When `lookupUpc` set a specific error like "Lookup failed — check connection" or "UPC database busy," the wrapping `lookupAndOfferUpc` would immediately overwrite it with the generic "No match — enter details manually." Specific errors now stick.
- **Diagnostic: UPC fetch + console logging.** Added `cache: 'no-store'` to the proxy fetch (defeats any browser HTTP cache between attempts) plus `console.warn` / `console.info` for HTTP errors, parse failures, and OK-but-empty responses. If a lookup fails again, open the browser console — there'll be a clear breadcrumb explaining what came back.
- **Type chips on desktop now color-coded** per product category (matching mobile). Toothpaste always renders the same blue; Underarm always renders its color, etc. Click still adds the filter chip exactly as before.
- **Share + PNG combined into one button.** Each row now has a single **Share** button instead of separate Share and PNG. Clicking it opens the share dialog with three actions: Copy link, Open link in new tab, and Export PNG. Mobile cards too. Cleaner action row.
- **Size auto-decimals on blur** for measurement units (oz, fl oz, lb, g, kg, mL, L, gal, ft, m). Type `5` for an oz product, blur the field, it becomes `5.0` — keeps the decimal-formatted look consistent. Count / pack / roll / sheet / load / serving are integer units and stay as integers.

### v0.15.2 — 2026-04-30
- **New: company logos via logo.dev.** Each product now shows a small circular brand-logo icon (Crest, Old Spice, Pantene, etc.) in the desktop table, mobile card head, and Edit dialog. The brand name is auto-captured from UPCitemdb when you scan/lookup a UPC; you can also type or edit it manually in the new **Brand** field in the dialog. Domain is guessed from the brand (`Crest` → `crest.com`, `Old Spice` → `oldspice.com`); when the guess misses, the icon silently hides. Same `pk_` publishable token used by the stocks repo — safe to commit per logo.dev's convention.
- **Brand is also indexed by search** so you can type "crest" or "p&g" and get matching products in the autocomplete dropdown.

### v0.15.1 — 2026-04-29
- **Fixed: purchase date defaulted to tomorrow when adding a product late at night.** `new Date().toISOString().slice(0, 10)` returns the UTC date — at 10:55pm Eastern that's already 2:55am UTC the next day. Now uses a local-date helper. Also fixes the same bug in the Finish dialog and the duplicate flow.
- **Fixed: mobile save button silently failing.** HTML5 `required` validation tooltips can be invisible in scrolled mobile dialogs, so Save would do nothing without explanation. Form is now `novalidate`; JS validates explicitly and toasts the specific issue (`"Size is required"`, `"Cost is required"`, etc.).
- **New: manual "Look up" button** next to the UPC field. Forces a fresh fetch bypassing the L1 in-memory and L2 Firestore caches — useful when a previous lookup got cached as a miss (rate limit / transient error) and you want to retry now that things are working.
- **New: rolling 30-day cost stat tile** — shows total product-usage cost over the last 30 days. Math correctly attributes each product's cost proportionally to the days of its lifespan that fall within the window, so two $5 products used sequentially over 30 days correctly totals $10, not $20. Updates as the window rolls forward each day.
- **Mobile: "Where" row split into separate rows.** Was one cramped line with size · store · buyer · card all squished together; now each is its own labeled row, easier to read and tap.
- **Edit dialog: product image preview** appears near the UPC status when one's set (after lookup or for existing products with stored imageUrl).

### v0.15.0 — 2026-04-29
- **New: Favorites view.** A new top-level tab alongside Table / Dashboard / Activity. Favorites are products you remember and want to keep handy — even if you didn't formally track them. They live in their own catalog and **don't affect any stats, charts, reorder reminders, daily-cost calcs, or dashboard cards.** Each card shows the type chip (color-coded, same hash as mobile chips), product name, optional 1–5 star rating, your "why I liked it" note, the image (from UPC lookup), and — if you have a UPC and any tracked products that share it — a *"Last used Mar 14 · tracked 3 times"* line.
- **+ Add favorite** opens the existing Add dialog in a simplified mode (the date/cost/store/buyer/bundle fields are hidden via CSS; rating + "why" fields appear). Same UPC lookup auto-fills name/type/image. Same scanner. Same image thumbnail.
- **Track new** button on each favorite pre-fills the Add dialog with the catalog data so you can start tracking a new instance of a remembered product in one tap. The favorite stays in the catalog; cross-reference stats refresh automatically once you add the new tracked row.
- **Edit / Remove** per favorite, same look as elsewhere. Remove only deletes the catalog entry; tracked instances of the same product (if any) are NOT affected.
- **Filtering:** every existing aggregate (`renderStats`, `groupAllocatedSpend`, `categoryDailyRate`, all charts, reorder reminders, trends panel, search dropdown, bundle helpers, price history) now goes through a `trackedOnly()` helper that excludes favorites. `isInventory` / `isActive` / `isFinished` also got a `!p.favorite` guard at the source so favorites can never accidentally be classified as inventory items.

### v0.14.4 — 2026-04-29
- **Full favicon coverage.** v0.13.0 had only `favicon.svg` declared, which works on modern desktop browsers but doesn't cover iOS home-screen icons, Android Add-to-Home, browser-chrome tinting, or legacy fallbacks. Added: 32×32 PNG (browser tab fallback), 180×180 apple-touch-icon (iOS home-screen), 192×192 + 512×512 PNGs (Android adaptive icons / PWA install). All generated from the existing SVG via `npx sharp-cli` so the design is consistent across every output.
- **PWA manifest** at `manifest.webmanifest` — name, short_name, icons array, theme_color (`#2b5fd9`), background_color, display:standalone, scope `/usage/`. Means Android users can "Add to Home Screen" and get a real installable app icon, not a screenshot. Linked from `index.html` only — share.html and 404.html are not PWA entry points.
- **`theme-color` meta tag** (`#2b5fd9`) on all three pages — tints the browser chrome on Android Chrome, iOS PWA top bar, and other mobile browsers that respect it.
- **iOS PWA meta tags** on index.html (`apple-mobile-web-app-capable`, `-status-bar-style`, `-title`) so when iOS users add the app to their home screen, it opens in standalone mode with the right title.

### v0.14.3 — 2026-04-29
- **OG image: PNG version added.** Twitter/X, Facebook, and LinkedIn all reject SVG og-images, so v0.13.0's SVG-only setup meant those platforms fell back to a text-only embed. Generated a 1200×630 PNG (35KB) from the existing SVG and committed it. The PNG is now the primary `og:image`, with the SVG kept as a secondary entry for platforms that prefer it (Discord/Telegram render SVG fine). Result: full image-embed coverage across every major social/messaging platform.
- **Filled in smaller OG gaps:** `og:url` was missing on `share.html` and `404.html` (only set on `index.html`); added. `og:locale` set to `en_US` on all three pages.
- **Twitter Cards refinement:** `twitter:image` now points to the PNG; added `twitter:image:alt` for accessibility.

### v0.14.2 — 2026-04-27
- **Fixed: `$/day` math no longer double-counts sequential products.** The "$/day by product type" chart and the "YTD daily cost" stat tile previously summed each product's individual `$/day` rate within a category. That double-counted when you used multiple products of the same type sequentially — two $5 underarms used in succession over 30 days showed as `$0.67/day` (each product's `$5/15 = $0.33` summed) when reality is `$10 / 30 = $0.33/day`.
- **New per-category math:** total spend on that category ÷ span its products covered (earliest start to latest end-or-today). Single-product categories give the same answer as before; multi-product categories now match intuition.
- **YTD daily cost** is now the *sum* of per-category rates (correct, because categories are typically used in parallel — toothbrush + soap + shampoo all run concurrently — and summing across categories doesn't double-count). Tooltip on the tile updated to explain the math.
- **Trends panel "highest daily-cost category" insight** also uses the new math.

### v0.14.1 — 2026-04-27
- **New: One-tap Finish button on active products.** A green **Finish** button appears next to Edit on every active row (and prominently as a primary green button on every active mobile card). Tap it → a tiny dialog opens with the end date pre-filled to today; confirm and the product is marked finished. The date input enforces "can't end before start" and "can't end in the future." Replaces the old multi-step path of opening the full Edit dialog just to set the end date.

### v0.14.0 — 2026-04-27
- **New: Product search.** A search input above the row-filter tabs lets you live-filter the table across product name, type, store, buyer, notes, UPC, and card-last-4 — case-insensitive substring match. AND-combines with the existing row-filter tabs (All / Active / Inventory) and chip filters above. Reset clears search alongside everything else. Empty state explicitly says when zero products match the typed query.
- **New: Search autocomplete.** As you type, a dropdown appears below the input with up to 8 matching products. Each shows the thumbnail, name, color-coded type, and status badge. Click any suggestion to jump straight to its Edit dialog. Keyboard nav: **↑/↓** to highlight, **Enter** to open, **Escape** to clear and close.
- **Mobile: type chips are bigger and color-coded.** The Type chip in each mobile card now uses a deterministic color from the chart palette per product type (Toothpaste always renders one color, Shampoo always another, etc., based on a stable hash of the type name) — makes categories scannable at a glance. Bumped from 11px / tight padding to 13px / 5×12 padding so they're easier to tap. Custom types you add get colors automatically.
- **Re-discovery hint:** the chip-click filtering has been there since v0.7.10 desktop / v0.7.22 mobile — tap any Type / Buyer / Card chip on a row to filter to just that value, with the active filter showing as a dismissible chip above the table.

### v0.13.1 — 2026-04-27
- **Fixed: Activity log now syncs across devices.** It was localStorage-only since v0.7.17, so signing in on another device meant a blank activity page even though the products themselves synced. Now stored at `/users/{uid}/activity/{logId}` in Firestore — same per-user isolation as everything else, no security rules change required (existing wildcard match already covers any subcollection). One-time migration on first sign-in after this update copies any localStorage entries into Firestore (and archives the local key to `usage.activity.v1.<uid>.migrated` rather than deleting). The Clear button now wipes the synced log everywhere, with a clearer confirm message reflecting that.

### v0.13.0 — 2026-04-27
- **New: Open Graph + Twitter Card meta tags.** When you paste a link to the app into Slack, Discord, iMessage, Twitter/X, etc., the embed now renders a clean branded preview — Usage Tracker name, one-line description, and a 1200×630 SVG image with the wordmark, instead of the bare URL plain-text. `index.html`, `share.html`, and `404.html` each have appropriate tags. Caveat for share links: because the shared product data lives in the URL hash (`#d=...`) which crawlers can't see, the embed always shows generic share-page metadata — not the specific product. A future v0.13.x could add product-specific embeds via a parallel `?title=...&img=...` query that crawlers do see.
- The OG image is an SVG (`og-image.svg`); platforms that require raster (notably Twitter/X) will fall back to no image but still render the title/description text. Adding a parallel `og-image.png` for full coverage is a follow-up — easiest path is to screenshot the SVG at 1200×630 in a browser, save as PNG, commit, and add a second `og:image` tag.

### v0.12.0 — 2026-04-26
- **New: Multi-currency display.** A currency selector appears in the display-controls bar above the stats with 15 common options — USD, EUR, GBP, CAD, AUD, JPY, INR, MXN, CHF, CNY, BRL, KRW, NZD, SEK, NOK. Pick one and every dollar value across the table, stats, dashboard, charts, mobile cards, and exports renders in that currency, using your browser's locale conventions for symbol placement and decimals (so `$1,234.56` becomes `1.234,56 €` for a European visitor selecting EUR, `¥1,234` for JPY's no-decimal rendering, etc.). The cost-input prefix in the Add/Edit dialog updates to match. Choice persists per browser. Note: this is a display setting only — underlying stored numbers don't convert. If you bought toothpaste for $3.99 USD and switch to EUR, it'll show as €3.99 (not converted). Suitable for users who track in one currency at a time, including travelers who switch when they relocate.

### v0.11.0 — 2026-04-26
- **New: Read-only share links.** Every row and mobile card now has a **Share** button. Click it to get a public URL that anyone can open to see a clean read-only card view of just that product — its image, name, type, status, dates, duration, size, cost, store, bundle position, and UPC. The recipient can't edit anything, can't see your other products, and doesn't need a Google account. The shared data lives entirely in the URL itself (base64-encoded after `share.html#d=...`), so nothing is stored server-side and the link can't outlive your control of it. Sensitive fields (buyer, card-last-4, notes, internal IDs) are deliberately NOT included. The dialog has a "Copy link" button (plus an "Open in new tab" button to preview what the recipient will see).

### v0.10.1 — 2026-04-26
- **Fixed: Amazon "Check current price" link returning no results.** Amazon's search-by-UPC indexing is sparse — many products that DO sell on Amazon don't have their UPC in the indexed metadata, so a search for the bare UPC misses. The link now uses the **product name** when one's been entered (the most reliable Amazon search input), falling back to UPC only when the name field is blank. The link's `href` updates as you type the name so the search is always current.

### v0.10.0 — 2026-04-26
- **New: Reorder reminders.** When you have at least two finished products of a given type, the app learns your average lifespan for that category. Whenever an active product gets within 15% of (or past) that average, it shows up in a small panel above the stats bar with a one-click link to its Edit dialog. *"Crest 3D White: 28d of ~32d avg, ~4d left."* Once you mark it finished and start a new one, the reminder clears. Top 5 most-urgent shown so the panel stays compact.

### v0.9.0 — 2026-04-26
- **New: "Check current price on Amazon" link.** When you've entered a UPC of 8+ digits in the Add or Edit dialog, a small chip-link appears below the UPC field. Click it and Amazon's search page for that UPC opens in a new tab — useful for sanity-checking your purchase price against current market when adding or editing a product. Closes the v0.9.0 roadmap item (manual market-price tracking field is intentionally not included; the link gives 90% of the value with no extra data shape).

### v0.8.0 — 2026-04-26
- **New: Price history per UPC.** Whenever two or more of your products share the same UPC (e.g. recurring purchases of the same toothpaste), a **History** button appears on the row (and on the mobile card) next to Edit / Duplicate / PNG. Click it to see a line chart of cost over time across every purchase of that UPC, plus a table beneath showing each purchase, its store, buyer, and the delta vs the first purchase. Color-coded: rises in red, drops in green. Uses your current pre-tax / with-tax preference (the toggle above the stats bar) and labels which mode it's showing.
- Helps answer "is this getting more expensive over time?" without scanning the table by hand.

### v0.7.23 — 2026-04-26
- **QoL trio.**
  - **UPC field autofocuses when Add dialog opens** — start typing or scanning immediately, no extra tap.
  - **`n` keyboard shortcut opens Add product** — works anywhere on the page when no input/dialog has focus, no modifier-key conflicts (Ctrl-N still opens a new browser window).
  - **Spinner during UPC lookup** — small spinning ring in the status text while the request is in flight, so you know something is happening (especially useful with the Apps Script proxy hop).

### v0.7.22 — 2026-04-26
- **Mobile filter chips.** On desktop, tapping a Type / Buyer / Card cell in the table has filtered the view since v0.7.10. Mobile cards previously rendered those values as plain text in the *Where* line, so the same filter shortcut wasn't available. Now: Type renders as a tappable chip in each card's head, and Buyer + Card render as inline chips in the *Where* line — same look and feel as the desktop chips, same active-filter bar above the cards. Closes the deferred mobile-parity item from v0.7.10.

### v0.7.21 — 2026-04-26
- **New: persistent UPC cache.** Every successful UPCitemdb / OpenFoodFacts lookup is now saved to `/users/{uid}/upcCache/{upc}` in Firestore. Subsequent lookups of the same UPC — on any device, in any session — skip the live API entirely. **You'll never burn quota for the same product twice.** Even cache *misses* are stored (with `source: 'miss'`) so dead UPCs don't keep retrying when the rate limit resets.
- **New: OpenFoodFacts as a backup database.** When UPCitemdb misses, returns `EXCEED_LIMIT`, or has a network blip, the app now tries OpenFoodFacts as a second source. Their database is open, free, has wide-open CORS, and has grown to include personal-care products (toothpaste, soap, shampoo, deodorant) alongside food. Coverage isn't as broad as paid databases, but combining UPCitemdb + OFF significantly raises the hit rate. The cached doc records which source provided the data so we can debug coverage later.

### v0.7.20 — 2026-04-26
- **Fixed: UPC lookup actually works now.** Since v0.6.0 the auto-fill from UPCitemdb has been silently broken — UPCitemdb's free trial endpoint sends `Access-Control-Allow-Origin: https://www.upcitemdb.com`, so every fetch from `itsavibecode.github.io` was rejected by the browser before our code ever saw a response. The catch block tucked a tiny "Lookup failed — check connection" message under the field; easy to miss. Routed through a Google Apps Script web app (server-to-server, no CORS) so the request now actually reaches UPCitemdb and returns. The trial database is still rate-limited (100/day per Google Apps Script IP, shared across many users), so EXCEED_LIMIT failures still happen — but they're now clearly surfaced with the message *"UPC database busy — try again in a minute, or enter manually."*
- **More visible UPC status feedback.** The status text under the UPC field bumped from 12px muted-grey to 13px medium-weight, and error / OK states now show as tinted pills (red and green respectively) instead of inline-color-only text. Less easy to miss when the lookup fails or succeeds.

### v0.7.19 — 2026-04-26
- **New: custom 404 page.** Until now, anyone hitting a typo'd or stale URL under `itsavibecode.github.io/usage/...` saw GitHub's generic black-bar "There isn't a GitHub Pages site here" message — looked like the site itself was broken. Replaced with a clean self-contained `404.html` that matches the rest of the site (favicon, primary blue, system fonts, version footer) and offers a one-click button back to the working app. Standalone — no app.js, Firebase, or auth dependency, so it renders even for signed-out visitors and even if the main bundle has issues.

### v0.7.18 — 2026-04-26
- **Trend panel fix: "highest daily-cost category" insight now uses finished products only.** Previously this generator summed `$/day` across both finished and currently-active products. Active products use today's date as a preliminary endpoint, so their rate is a moving target — including them inflated the "burn rate" with not-yet-final data. The insight now waits until you have at least three finished products of any type before it'll fire, then reports the category with the highest combined real (finished) burn rate.

### v0.7.17 — 2026-04-26
- **New: Activity log.** A new **Activity** tab sits alongside Table and Dashboard. Every product save records a timestamped entry — `Add`, `Edit`, `Duplicate`, or `Delete` — with the product name and type. Each entry has a clickable name link that opens the product's Edit dialog (or shows the name struck-through if the product has since been deleted). Dropdown selector lets you choose how many recent entries to show — **25 / 50 / 100 / 150**. A Clear button wipes the local log.
- **Storage choice:** activity entries are kept in `localStorage` per signed-in account (capped at 500, rolling). The product timestamps themselves (`createdAt`) live durably in Firestore so the moment a product was added is preserved even if you clear the browser. Existing products from before this update get a one-time `createdAt` backfill on first sign-in (inferred from `purchaseDate` / `startDate`, falling back to a 1970 sentinel for rows with neither).
- The activity log is private to your browser — sharing the same Google account on another device starts a fresh log there.

### v0.7.16 — 2026-04-26
- **New: PNG export — three formats.** Each product row now has a **PNG** button next to Edit / Duplicate / Delete that downloads a clean **4:3 product card** (1200×900) showing the product's image, type, name, status badge, started/ended dates, duration, cost, $/day, $/unit, size, and store. The Dashboard view also has two new buttons: **Export dashboard PNG** (4:3, 1600×1200) which captures every chart plus a stats strip, and **Export overview PNG** (5:7 portrait, 1000×1400) for share-friendly mobile-shaped output. All three exports are clean rendered cards — not screenshots of the live UI — so they don't include the toolbar, scroll bars, or any other page chrome.
- The PNG library (`html2canvas`) is lazy-loaded the first time you click an export button — no impact on initial page load.

### v0.7.15 — 2026-04-26
- **New: product thumbnails next to the name.** When a UPC lookup against UPCitemdb returns one or more product images, the first HTTPS image is now stored with the product and rendered as a small square thumbnail to the left of the product name — both in the desktop table and at the top of every mobile card. Existing products without an image just show the name as before; running a fresh UPC lookup on them (clear and re-enter the UPC, then accept the prefill prompt) populates the thumbnail. HTTP-only image URLs are skipped to avoid mixed-content blocks on the HTTPS-served site, and a broken-image fallback removes the `<img>` cleanly if the host ever fails.

### v0.7.14 — 2026-04-26
- **Bundle guardrails: Continue-bundle dropdown shows fill state and disables full bundles.** Each option in **Continue existing bundle** now reads e.g. `Crest Toothpaste — Apr 12 (× 3) — 2/3` so you can see at a glance which bundles still have room. When all slots are filled, the option says `3/3 (full)` and is disabled (greyed by the browser, unselectable) so you can't accidentally try to continue a full bundle.
- **Bundle guardrails: position uniqueness on save.** If you try to save a bundle row with a position already claimed by another sibling, you get a clear toast: *"Position 2 is already taken by 'Crest 3D'. Try position 3 — that slot is open."* Editing the current row to its existing position still works fine (a row doesn't conflict with itself).

### v0.7.13 — 2026-04-26
- **New: bundle slide-out panel.** Bundle chips in the table (and on mobile cards) are now buttons. Click one and a panel reveals below the row listing every product that's part of the same bundle — each sibling shows its position number, product name, and a status badge (active / inventory / finished). Click any sibling to jump to its Edit dialog. The current row is highlighted so you can tell where you started. The panel also shows how many slots are still unfilled (e.g. "1 slot unfilled"). On mobile, the same panel renders inline at the bottom of the card. Click the chip again, the × button, or another bundle's chip to close.
- **Under the hood: shared `bundleId` field.** Every bundled product now carries a shared `bundleId` so the slide-out can find siblings without guessing. Brand new bundles get a fresh ID at save time. **Continue existing bundle** copies the source's bundleId, and **Duplicate** of a bundled row inherits its bundleId so the duplicate becomes another sibling rather than starting a separate bundle (position is intentionally NOT copied — siblings need unique numbers).
- **One-time migration runs in the background** the first time a user with legacy bundled rows signs in after this update. It groups bundled rows by `(productName, purchaseDate, bundleSize)` and assigns shared bundleIds plus sequential positions where missing. A small toast confirms how many rows were grouped. Edge case: two separate same-day same-size purchases of the same product would be merged — accepted trade-off for a personal usage tracker.

### v0.7.12 — 2026-04-25
- **New: trends panel above the stats bar.** Shows one rotating insight about your data — "You've spent the most on Toothpaste so far ($24.30 across 6 items)", "Your Crest Toothpaste has been going for 14 days — your longest active product right now", "You've finished 3 products in the last 30 days", and a few others. Five generators total, shuffled per page load so reloads surface different angles. When there's not enough data for a real insight (new accounts, or just one or two products), the panel falls back to a curated "Did you know" fact tied to a product type you actually have (toothbrush replacement timing, deodorant lifespan, shampoo water content, and so on — eight categories × three facts each). The panel hides itself entirely when there are zero products. Computed once per page load and frozen for the session, so Firestore snapshot updates don't reshuffle the line under you mid-glance.

### v0.7.11 — 2026-04-25
- **New: three dashboard charts.**
  - **$/day by product type** — horizontal bar chart of summed cost-per-day per category. Tells you which categories burn the most cash per day. Inventory rows fall through (their $/day is null until they're started).
  - **Purchases by product type** — count of all rows per category, including inventory. Tells you what you're buying most often.
  - **Longest-running products** — combined active + finished, top 10 by duration. Active products colored primary; finished colored slate so you can tell at a glance which ones are still running. Tooltips show "X days running" or "X days used" depending on status.

### v0.7.10 — 2026-04-25
- **New: clickable filter chips on Type / Buyer / Card cells.** Tap any of those table cells to drill into "only rows where this column equals this value." A new bar appears above the table showing each active filter as a dismissible chip (`Buyer: Frank ×`). Tap a chip's × to remove it, or use the **Clear all** link when two or more filters are active. Multiple filters AND together (e.g. `Buyer: Frank` + `Type: Toothpaste`). Selection persists per browser via `localStorage`. The existing **Reset** button now clears both the row-filter tabs and any active chip filters in one go.

### v0.7.9 — 2026-04-25
- **Desktop: Notes column no longer expands the table.** Long notes (>40 chars) render as a small pill-shaped chip showing the first 40 characters and an ellipsis. Click the chip to expand the cell inline (full text wraps; the row grows to fit). Click the expanded text to collapse again. Short notes still render as plain inline text — no chip overhead. Expansion state is shared with the mobile show-more state, so opening a row's detail on phone and switching to desktop keeps it open.

### v0.7.8 — 2026-04-25
- **Mobile: sort dropdown above the cards.** Desktop has clickable column headers, but on mobile the table renders as a stack of cards with no visible headers. The new dropdown (visible only at viewport ≤720px) offers Newest first / Oldest first / Name (A → Z) / Highest $/day / Highest cost — each option sets the same `sortState` the desktop headers use, so the underlying sort logic is shared.
- **Mobile: "Show more / Show less" per card.** Cards now collapse the *Where* (size · store · buyer · card) and *Notes* rows by default to keep the visible card compact. Tap **Show more** to reveal them; tap again to collapse. Cards that have nothing to hide don't show the button at all. Expansion state is per-card, kept in memory while the page is open.

### v0.7.7 — 2026-04-25
- **Fixed: inventory items no longer count toward spend tiles.** Until you actually start using a product, it's just sitting on a shelf — counting it as "spent" mixed cash-flow accounting with the app's usage-tracking purpose. Affects: **Total spend** tile, **YTD spend** tile, **Top category by spend** dashboard card, **Top store by spend** dashboard card, and both dashboard charts (Allocated spend by product type, Allocated spend by store). Inventory items snap into all spend metrics the moment you set a Start date. Counts (Active / Inventory / Finished tiles) are unchanged. Tile tooltips updated to explain the rule.

### v0.7.6 — 2026-04-24
- **New: Pre-tax display toggle.** A small switch sits above the stats bar — flip it on and every dollar value in the app (stat tiles, table cells, dashboard charts, mobile cards, YTD totals) recomputes using `cost` only and ignores `costWithTax`. Single chokepoint: every monetary calculation flows through `effectiveCost()`, so one function change drives the whole UI. The "w/ Tax" table column is hidden entirely when the toggle is on (per user preference — no `—` placeholder rows). Choice persists per browser via `localStorage`.
- **CSV import template: bundle column shows `Y` / `N` instead of `true` / `false`.** Easier to read and write in a spreadsheet. The parser already accepted both.

### v0.7.5 — 2026-04-24
- **Fixed: "Continue existing bundle" was overwriting an empty Start date with today.** When the inventory concept landed in v0.7.3, the bundle-continue handler was missed — line 890 of `app.js` still wrote `new Date().toISOString().slice(0, 10)` into `startDate` every time you picked a bundle. So even though we'd told users "leave Start date blank for inventory," picking a bundle to continue silently filled today's date back in. Reported on both mobile and desktop. Now the handler clears both `startDate` and `endDate`; the toast message changed to "Bundle details filled — leave start date blank to record as inventory."
- **New: Duplicate button** next to Edit and Delete in every row (and in the bottom of every mobile card). It opens an Add dialog pre-filled with the source row's metadata — name, type, size, unit, cost, store, buyer, card, UPC, bundle status + size — but **leaves both dates blank** so the new entry registers as inventory until you actually start using it. Bundle position is intentionally NOT carried over (siblings within a bundle should have unique positions). Title bar of the dialog reads "Duplicate product" so you can tell it apart from a fresh Add.

### v0.7.4 — 2026-04-24
- **Mobile: the table now becomes a stacked card view on phones.** Below 720px viewport width, the 1400px-min horizontal scroll is gone — each product renders as a self-contained card showing the type, name, status badge, start date + duration, cost + $/day, size/store/buyer/card, bundle position (if any), and notes. Edit/Delete buttons live at the bottom of the card with touch-friendly hit targets. Same DOM as desktop — CSS just flips the layout — so the existing event handlers and live-update plumbing keep working without changes.
- The stats bar squeezes to two columns on phones; row-filter tabs already wrap.

### v0.7.3 — 2026-04-24
- **New: Inventory concept.** A product without a `startDate` is now treated as **inventory** — purchased but not yet in use. The form's *Start date* is no longer required, and a hint under it explains the inventory behavior. Inventory items don't affect any daily-cost calculations until you set a start date.
- **New: filter tabs above the table** — *All / Active / Inventory*. Choice persists in `localStorage` per browser, and a **Reset** button clears it back to *All*. Empty-state messages are filter-aware ("No active products right now…", "No products in inventory…").
- **New: Inventory stat card** in the summary bar, between Active and Finished. Active now means "started, not yet finished" (was previously "no end date", which conflated active with inventory).
- **New: end-date column shows status badges** — `inventory` (gold) for items without a startDate, `active` (green) for items started but not finished, or the actual end date for finished items.
- **New: CSV import** alongside JSON. The Import dropdown now offers **Import from file…**, **Download CSV template**, and **Download JSON template**. CSV opens cleanly in Excel/Numbers/Sheets. Parser is RFC-4180 compliant (handles quoted fields, embedded commas/quotes/newlines, and strips Excel's UTF-8 BOM).
- The CSV template includes one example active row and one example inventory row (blank `startDate`) so the difference is immediately visible.

### v0.7.2 — 2026-04-24
- **Stat cards cap at 2 decimals** for all money values. The YTD daily cost card was rendering with 4 decimals (e.g. `$1.8597`) because it was using the fine-grained `moneyFine` formatter; swapped it to the standard `money` formatter.
- **"in use" indicator reformatted** in the Duration column — now a smaller, uppercase-muted suffix on its own line under the day count, instead of inline on the same line.
- **Bundle badge distinguishes originator from members.** The row that introduced a bundle purchase keeps the deeper-tinted "bundle × N" chip; sibling rows recorded via **Continue existing bundle** show the lighter "N of M" chip. Makes it easy to spot the canonical bundle row.

### v0.7.1 — 2026-04-24
- **Fixed: bundle fields were still showing when "Part of a bundle" was unchecked.** The HTML `hidden` attribute was being overridden by the component-level `.field { display: flex; }` rule — a classic CSS specificity gotcha. Added a global `[hidden] { display: none !important; }` rule so `hidden` works reliably on any element.
- **New: Year-to-date (YTD) summary cards** in the stats bar — **YTD spend** (sum of allocated cost for products purchased in the current calendar year) and **YTD daily cost** (sum of $/day for products that were in use at any point this year). Legacy rows without a `purchaseDate` fall back to `startDate` for the spend calculation.
- **Audit (no code change)**: verified there is no code path that can overwrite one product's UPC when another product with the same name is saved. Every Firestore write goes to `users/{uid}/products/{product.id}`, and every Add generates a fresh `crypto.randomUUID()`. If you see two rows with the same UPC, the most likely cause is the **Continue existing bundle** dropdown, which intentionally copies UPC + other fields from the source row — so you end up with a new row that shares the source's UPC, not the source being overwritten.

### v0.7.0 — 2026-04-24
- **Fixed off-by-one date display** in the table. Dates coming from `<input type="date">` are `YYYY-MM-DD` strings; `new Date("2026-04-20")` parses those as UTC midnight, which in any negative-offset timezone renders as the day before. New `parseLocalDate()` helper parses date-only strings as local dates, fixing both `formatDate()` (table display) and `daysBetween()` (duration math). The edit dialog already showed the correct value because `<input type="date">` reads the string directly.
- **New: bundle position field.** When **Part of a bundle** is checked, the form now asks two questions: how many are in the bundle, and *which number* of the bundle this row represents (e.g., #2 of 3). Enforced in validation: must be an integer between 1 and the bundle size. Table badge now reads **"2 of 3"** instead of **"bundle × 3"** when a position is known. Older rows without a position still render as before.
- **Fixed: bundle size field never cleared when unchecking.** Unchecking **Part of a bundle** now also clears `bundlePosition` alongside `bundleSize`. The size + position inputs are required only while the checkbox is on.
- **New: Import template download.** The **Import** button is now a dropdown with two options: **Import from file…** (existing behavior) and **Download template**. The template is a self-documenting JSON file with one placeholder product, a `_help` block explaining each field, and sensible today's-date defaults — edit in any text editor and re-import.

### v0.6.1 — 2026-04-24
- **Hotfix for v0.6.0 regression**: the initialization of the product form (`const f = form()`) was declared *after* the UPC field's `blur` listener tried to reference it, triggering a `const` temporal-dead-zone `ReferenceError` during `DOMContentLoaded`. That error aborted the rest of the init handler, so the auth listener never attached — which is why the sign-in UI, data table, and dashboard all appeared blank, and why scanning a UPC filled the input but never kicked off a database lookup.
- Fix: reordered the init so the form reference and its submit/bundle-size listeners are wired up *before* the UPC + scanner handlers that depend on it. No behavior changes beyond the fix.

### v0.6.0 — 2026-04-24
- **UPC field is now first** in the Add/Edit dialog and visually highlighted — fill this in first and the rest of the form can auto-populate.
- **UPC database lookup**: after a scan or manual UPC entry, we call the free [UPCitemdb](https://www.upcitemdb.com/) trial endpoint. On a hit, a **Match found** confirmation dialog shows the brand, title, category, and size from the database.
  - Choosing **Yes, use this** pre-fills product name, product type (mapped from category), and size + unit (parsed from the database's size string).
  - Fields you've already typed into are **never overwritten** — the lookup only fills blanks.
- **Click product name to edit** — on the table, the product name is now a link that opens the Edit dialog. Much easier to reach on narrow screens than the Edit button at the far right.
- UPC status line under the field tells you what happened ("Looking up product…", "Match: Colgate — …", "No match — enter details manually"). Lookups are cached in memory so re-scanning the same UPC doesn't burn another API call.
- Trial endpoint limits are 100 requests/day per IP. If you hit it, the status line tells you and you can still enter details manually.

### v0.5.0 — 2026-04-24
- **UPC camera scanning**: new **Scan** button next to the UPC field in Add/Edit. Opens a modal with a live camera preview and a reticle overlay; decodes the barcode with `@zxing/browser` and fills the UPC input on first valid read.
- Back camera (`environment`) preferred on phones; falls back to the default camera elsewhere.
- ZXing loaded as ESM from `https://cdn.jsdelivr.net/npm/@zxing/browser@0.1.5/+esm` and **lazy-loaded** — the ~100 KB bundle only downloads the first time you tap Scan.
- Friendly error states for denied permission, missing camera, and camera-in-use.
- Scanner cleanly releases the camera on close / Esc / `dialog.close`.

### v0.4.0 — 2026-04-24
- **Phase 5 — Dashboard**: new **Table / Dashboard** view tabs below the stats bar.
  - Dashboard adds four summary cards: avg $/day (active), avg lifespan of finished products (days), top category by spend, top store by spend.
  - Three Chart.js v4 charts: donut of allocated spend by product type, horizontal bar of allocated spend by store, 12-month bar of products finished per month.
  - All dashboard metrics and charts refresh live from the Firestore `onSnapshot` stream.
- Chart.js imported as ESM from `https://cdn.jsdelivr.net/npm/chart.js@4.4.0/+esm` — no build step, no new dev dependency.
- Chart instances are torn down on sign-out to avoid leaking canvases across sessions.

### v0.3.0 — 2026-04-24
- **Phase 3 — Google Sign-In**: full-page sign-in card when signed out; after sign-in the header shows avatar, name, and a Sign out button. Only `profile` + `email` scopes requested.
- **Phase 4 — Firestore backend**: product data and custom types moved from `localStorage` to `/users/{uid}/products/{id}` and `/users/{uid}/meta/customTypes`. Reads use `onSnapshot` for live cross-device sync.
- **Security rules** (`firestore.rules`): per-user isolation enforced by `request.auth.uid == userId`.
- **One-time migration**: any pre-existing localStorage entries are detected on first sign-in, the user is prompted, and the data is copied to Firestore. Local entries are suffix-archived as `.migrated` — never deleted.
- App script is now an ES module importing the Firebase v12.12.1 modular SDK from `gstatic.com`.
- New files: `firebase-init.js`, `firestore.rules`.

### v0.2.0 — 2026-04-23
- **Product type** dropdown: replaced generic list with specific seed (Underarm, Toothbrush, Toothpaste, Floss, Mouthwash, Facewash, Shampoo, Soap); added **+ Add new type…** at the bottom, custom types persist in `localStorage`.
- **Store / Buyer / Card** fields converted to recently-used dropdowns with **+ Add new…** at the bottom.
- **Cost with tax** is no longer required. When empty, calculations fall back to pre-tax cost.
- **Cost fields** display `$` prefix and auto-format to two decimals on blur.
- **Bundle purchases**: when "Part of a bundle" is checked, a `Bundle size` field appears. Allocated cost is `cost / bundleSize`, and the stats bar sums allocated costs so bundles aren't double-counted.
- **Continue existing bundle** selector at the top of the Add dialog — pick an existing bundle to pre-fill all product details for the next unit.
- **Sortable table headers** — click to sort, click again to reverse. Default sort is `startDate desc`.
- CSV export now includes `allocatedCost` and `bundleSize` columns.
- JSON export/import round-trips custom product types.

### v0.1.0 — 2026-04-23
- Initial release
- Phase 1: full data schema with 16 product fields + 3 calculated fields
- Phase 2: add/edit/delete form, localStorage persistence, JSON import, JSON + CSV export, summary stats bar
- Custom SVG favicon
- Responsive layout
