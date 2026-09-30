# TSV / Google Sheets Workflow

The editor includes a **Config Converter** that lets you work with your product data in a flat spreadsheet format — useful when you need to manage a large number of products at once, compare values across products side by side, or bulk-edit things like prices or icon paths that are tedious to change one product at a time in the editor.

The converter works in both directions:
- **JSON → Sheets:** Export your current `products.json` into a tab-separated format you can paste directly into Google Sheets (or Excel)
- **Sheets → JSON:** Paste your spreadsheet data back in and convert it into a valid `products.json` ready to load into the editor or save to disk

---

## Opening the Converter

Click **📊 Config Converter (JSON ↔ Sheets)** in the sidebar Tools section. The converter opens as a two-panel modal:

```
┌─────────────────────┬────────────┬─────────────────────────┐
│                     │            │                         │
│  Product_Config     │  ➔         │  Google Sheets Data     │
│  JSON               │  To Sheets │  (TSV)                  │
│                     │            │                         │
│  [JSON textarea]    │  🔄 Switch  │  [TSV textarea]         │
│                     │            │                         │
└─────────────────────┴────────────┴─────────────────────────┘
   📄 Show Current  📋 Copy          📋 Copy for Sheets
```

**Left panel** — JSON. Paste or load your `products.json` content here.

**Center** — the direction button. Click **➔ To Sheets** to convert left → right, or click **🔄 Switch** to flip to **⬅ To JSON** mode and convert right → left.

**Right panel** — TSV (tab-separated values). This is what you paste into or copy out of Google Sheets.

---

## Workflow A: Editing an Existing File in Sheets

Use this when you already have a `products.json` loaded in the editor and want to bring it into a spreadsheet.

### Step 1 — Load the current data into the converter

Open the converter and click **📄 Show Current** in the top-left of the JSON panel. This fills the JSON textarea with the data currently loaded in the editor.

> Alternatively, paste a `products.json` you have copied from elsewhere directly into the JSON textarea.

### Step 2 — Convert to TSV

Make sure the direction button reads **➔ To Sheets**, then click it. The right panel fills with tab-separated data — one row per product, with all license fields repeated on each row.

The status line below the direction button confirms success: **✅ Converted to Sheets!**

### Step 3 — Copy into Google Sheets

Click **📋 Copy for Sheets** above the right panel. Open your Google Sheet, click any empty cell (cell A1 in a fresh sheet works well), and paste (`Ctrl+V` / `Cmd+V`).

Google Sheets automatically splits the tabs into columns. Row 1 is your header row with all column names; each subsequent row is one product.

### Step 4 — Edit in Sheets

Make your changes. You can:
- Add new product rows (copy an existing row as a starting point and change the ID, name, icon paths, etc.)
- Edit prices, names, brands, or any other field across multiple products at once
- Sort and filter by license, category, display type, or any other column
- Use Sheets formulas — for example, to auto-calculate `MinDynamicPrice` as `=D2*0.8` where D2 is `BasePrice`

> **Important:** do not add or remove columns, and do not change the column header names. The converter uses the header row to map values back to the correct JSON fields. Extra columns not recognized as valid field names are silently ignored on import.

### Step 5 — Copy back to the converter

Select all your data in Sheets (including the header row), copy it, and paste it into the **right panel** (TSV textarea) of the converter.

### Step 6 — Convert back to JSON

Click **🔄 Switch** so the direction button shows **⬅ To JSON**, then click it. The left panel fills with your updated `products.json`.

The status line confirms: **✅ Converted to JSON!**

### Step 7 — Load into the editor

Click **⚡ Create File From This JSON** (if no file is currently loaded) or **⚡ Load JSON into Editor (replaces current)** (if one is). If a file is already open, you'll be asked to confirm before replacing it — you can save first from that prompt.

---

## Workflow B: Building a New File in Sheets

Use this when you want to design a whole new set of products in a spreadsheet before touching the editor at all.

### Step 1 — Get the header row

Download the latest TSV header file from the repository (see [Releases](https://github.com/thawizanator/cpl-product-editor/releases)) or copy it from below. This gives you a blank spreadsheet template with all the correct column names in the right order.

Paste it into row 1 of a new Google Sheet.

### Step 2 — Fill in your products

Add one row per product. Every row must have values for all **required** columns — see the [Field Reference](Field-Reference) for which fields are required and what values are valid. Optional columns can be left blank (the editor will omit them from the JSON output).

A few tips:
- **`LicenseID` and `LicenseName`** — repeat these on every product row that belongs to the same license. Products with the same `LicenseID` are grouped into one license on import.
- **`ID`** (Product ID) — must be unique across every product in every row, and must not clash with any vanilla game product IDs.
- **Array fields** (positions, angles, spacing, etc.) — enter them as comma-separated numbers in a single cell: `0.22, 0.07, 0.0` — **not** as separate columns.
- **Boolean/flag fields** (`CanPlaceVending`, `IsBakeryProduct`, `CanNOTRotate`) — enter `1` or `true` to enable, leave blank to omit.

### Step 3 — Convert and load

Follow Steps 5–7 from Workflow A above to paste back, convert, and load.

---

## The TSV Header Reference

These are the columns the converter produces and understands, in order. This is the header row to use for a blank spreadsheet template:

```
LicenseID	LicenseName	RequiredPlayerLevel	PurchasingCost	ID	ProductName	baseProductId	ProductNameSizeRatio	ProductBrand	ProductIcon	BoxIcon	LabelIcon	ProductDisplayType	Category	CustomCategory	ProductPrefab.objPath	ProductPrefab.mtlPath	ProductAmountOnPurchase	BasePrice	MinDynamicPrice	MaxDynamicPrice	OptimumProfitRate	MaxProfitRate	cost	CanPlaceVending	IsBakeryProduct	CanNOTRotate	PlacementSpeedMultiplier	ProductNameColor	productGroup	shelfType	boxType	MaxVendingSlotCount	MaxVendingColumnCount	VendingScaleMultiplier	VendingRotationEuler	ItemGridSizeInCrate	HandOffset	HandRotationOffset	prefabLocalPosition	prefabLocalRotation	prefabLocalScale	boxObjPath	boxMtlPath	boxLocalPosition	boxLocalRotation	boxLocalScale	GridLayoutInBox.boxSize	GridLayoutInBox.productCount	GridLayoutInBox.firstObjectPosition	GridLayoutInBox.productAngles	GridLayoutInBox.spacing	GridLayoutInBox.productPlacement	GridLayoutInBox.scaleMultiplier	GridLayoutInStorage.boxSize	GridLayoutInStorage.productCount	GridLayoutInStorage.firstObjectPosition	GridLayoutInStorage.productAngles	GridLayoutInStorage.spacing	GridLayoutInStorage.productPlacement	GridLayoutInStorage.scaleMultiplier	ItemGridSize
```

> A pre-formatted `.tsv` version of this header is available in the repository for easy download and import directly into Google Sheets.

### Column groups at a glance

| Columns | What they cover |
|---|---|
| `LicenseID` → `PurchasingCost` | License-level fields (repeated on every product row in that license) |
| `ID` → `ProductBrand` | Core product identity |
| `ProductIcon` → `LabelIcon` | Icon paths |
| `ProductDisplayType` → `CustomCategory` | Display and category |
| `ProductPrefab.objPath`, `ProductPrefab.mtlPath` | 3D mesh paths |
| `ProductAmountOnPurchase` → `cost` | Pricing and quantity |
| `CanPlaceVending` → `boxType` | Optional behavior flags and type IDs |
| `MaxVendingSlotCount` → `VendingRotationEuler` | Vending machine settings |
| `ItemGridSizeInCrate` | Crate override |
| `HandOffset`, `HandRotationOffset` | Hand position tweaks |
| `prefabLocalPosition` → `prefabLocalScale` | Prefab transform overrides |
| `boxObjPath` → `boxLocalScale` | Custom box model |
| `GridLayoutInBox.*` | Box grid layout (7 columns) |
| `GridLayoutInStorage.*` | Storage grid layout (7 columns) |
| `ItemGridSize` | Shelf grid footprint |

---

## What the Converter Handles Automatically

### Dollar signs and thousands commas in prices
The converter strips `$` and `,` from the four price columns (`PurchasingCost`, `BasePrice`, `MinDynamicPrice`, `MaxDynamicPrice`) before parsing. So `$3.50` and `3.50` both import as the number `3.5`. This means you can format your Sheets price columns with currency formatting and the import will still work correctly.

### Type detection
The converter automatically detects types on import:
- Numbers (`3.5`, `16`, `-0.22`) → parsed as numbers
- `true` / `false` → parsed as booleans
- Comma-separated numbers in a single cell (`-0.22, 0.07, 0.0`) → parsed as a `[x, y, z]` array
- Empty cells → field is omitted from the JSON (optional fields) or defaulted (required fields)

### Dotted column names → nested JSON
Columns like `ProductPrefab.objPath` and `GridLayoutInBox.boxSize` use dot notation to represent nested objects. The converter reconstructs the correct nested JSON structure on import automatically — you don't need to do anything special.

### New dropdown values
If your TSV data contains a `ProductDisplayType`, `Category`, or `GridLayoutInBox.boxSize` value that isn't already in the editor's dropdown menus (for example, a new display type added in a CPL update), the editor adds it to the dropdown automatically when you load the converted JSON. A toast notification tells you what was added.

---

## Things to Watch Out For

**Do not change column headers.** The converter uses the header row as a map. Renaming, reordering, or deleting columns will cause values to land in the wrong fields or be dropped entirely.

**Pack-level fields (`PackId`, `Priority`) are not in the TSV.** These are whole-file settings, not per-product, so they don't fit the one-row-per-product structure. Set them directly in the **📦 Pack Settings** section at the top of the editor instead.

**Optional fields left blank are omitted from the JSON.** This is correct behavior — the mod uses its own defaults for anything not present. But if you intentionally set an optional field and then clear it in Sheets, it will be removed from the JSON on re-import.

**Array fields must be comma-separated in a single cell.** If Google Sheets splits `0.22, 0.07, 0.0` across three cells (e.g. because of a formula), the import will not reconstruct it correctly. Keep array values as plain text in one cell.

**`productPlacement` can have two or three values.** `[cols, rows]` for a flat grid, or `[cols, rows, layerValue]` for stacked layers. The third value (commonly `2001` in existing mod data) controls layer stacking — keep it as-is when copying from working data.

---

## Tips for Managing a Large Product Set

- **Freeze row 1** in Google Sheets (View → Freeze → 1 row) so the header stays visible as you scroll through hundreds of products.
- **Color-code by license** using conditional formatting on column A (`LicenseID`) — makes it easy to see which products belong to which license at a glance.
- **Use a separate sheet per license** if your pack has many licenses. Copy the header row to each sheet, then copy all sheets' data (header once, data from each sheet) into the converter when you're ready to export.
- **Keep a backup column** for your own notes (e.g. "Status", "Notes") — the converter ignores any column it doesn't recognize, so extra columns are safe to add as long as you don't rename the real ones.
- **Validate IDs before import** — use a `COUNTIF` formula in Sheets to check for duplicate Product IDs across your whole dataset before loading back into the editor. The editor will catch and fix duplicates automatically, but it's better to catch them in Sheets where they're easier to see.

---

## Related Pages

- **[Getting Started](Getting-Started)** — opening files, the editor interface, saving
- **[Field Reference](Field-Reference)** — every field explained, with valid values and examples
- **[3D Box Visualizer](3D-Box-Visualizer)** — setting up `GridLayoutInBox` visually
- **[Troubleshooting](Troubleshooting-&-FAQ)** — common issues and fixes
