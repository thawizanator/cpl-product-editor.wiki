# Troubleshooting & FAQ

This page covers common issues, error messages, and frequently asked questions. If something isn't working as expected, check here first.

---

## Browser Compatibility

### Which browsers are supported?

| Browser | Status | Notes |
|---|---|---|
| **Google Chrome** | ✅ Full support | Recommended |
| **Microsoft Edge** | ✅ Full support | Recommended |
| **Brave** | ✅ Full support | Chromium-based, works like Chrome |
| **Firefox** | ⚠️ Partial | Editing and downloading work; direct file saving, "Set Mod Root Folder", and "Link to File" are unavailable |
| **Safari** | ⚠️ Not tested | File System Access API has incomplete support — use Chrome or Edge |

### Why does Firefox show a banner or fail to save directly?

Firefox does not support the [File System Access API](https://developer.mozilla.org/en-US/docs/Web/API/File_System_Access_API), which is what allows the editor to open and write back to a file on disk without a download dialog. On Firefox:

- **📁 Open File…** works, but the editor has no write-back handle — Save will trigger a download instead
- **🔗 Link to File for Direct Save…** and **📂 Set Mod Root Folder…** are unavailable
- Everything else (editing, undo, the converter, the visualizer, download) works normally

**Workaround:** use Download to export your file, then manually move it to your mod folder to replace the original.

### The 3D Box Visualizer is black / not rendering

WebGL may be disabled or unavailable. In Chrome, go to `chrome://settings/system` and ensure **"Use graphics acceleration when available"** is on. If it's already on, try disabling and re-enabling it, then restart the browser.

On some systems with older GPUs or display drivers, WebGL may be blocked. The editor's other features still work fully without the visualizer.

---

## File Loading

### "Invalid: missing ProductLicenses" on load

The file you loaded is either not a `products.json` file, or it is structured differently than the CPL format. Check that:

- The file has a top-level `"ProductLicenses"` array
- The JSON is not truncated or corrupted (open it in a text editor and check the last few lines — it should end with `}`)
- You are not accidentally loading a `CustomProductGrids` grid layout file — that is a different file format, imported separately via **📐 Import Grid Layouts…**

### "Parse Error: Unexpected token..."

The file contains invalid JSON. Common causes:

- A trailing comma after the last item in an array or object (e.g. `[1, 2, 3,]`) — JSON does not allow trailing commas
- A missing comma between two fields
- A missing or extra `{`, `}`, `[`, or `]` bracket
- Smart quotes (`"` `"`) instead of straight quotes (`"`) — can happen if the file was edited in Word or a notes app

**Fix:** Open the file in a proper code editor (VS Code is free and works well) and use its JSON validation. VS Code highlights JSON errors inline. Once fixed, reload the file in the editor.

### I loaded a file and got an Import Report — is my data okay?

Yes. The Import Report means the editor found and automatically repaired some issues — your original file on disk has **not** been changed. The repairs are applied only to the in-memory copy. Review the report to understand what was changed, then decide whether to keep the repairs or investigate the underlying issue.

Common repairs and what they mean:

| Message | What it means | What to do |
|---|---|---|
| `missing ProductName, defaulted` | A product had no name | Set the correct name in the editor |
| `missing MinDynamicPrice, defaulted to 0.8× BasePrice` | Price field was absent | Review the defaulted value; adjust if needed |
| `duplicate ID, reassigned to X` | Two licenses or products shared an ID | Check the reassigned ID doesn't clash with vanilla game IDs |
| `missing GridLayoutInBox, defaulted` | Grid layout was absent | Configure the grid layout using the 3D Box Visualizer |
| `had zero products, added a placeholder` | A license had an empty Products array | Edit or delete the placeholder product |
| `ItemGridSize fixed` | The shelf grid size was missing or malformed | Set the correct width/height in Pricing & Quantity |

### The file loads but some products are missing

The most common cause is **duplicate Product IDs**. If two products share the same ID, the validator reassigns one — the original ID appears in the Import Report with a note that it was changed. Check the Import Report for any "duplicate ID, reassigned" messages and resolve them by assigning unique IDs to all products.

---

## Saving

### Clicking Save downloads a new file instead of saving in place

The editor only writes directly to a file when it was **opened via 📁 Open File…** in Chrome or Edge, establishing a direct write handle. If the data was loaded by:

- Pasting JSON into Import / Export
- Loading from the Config Converter
- Starting a new file with 🆕 New File

...then no direct write handle exists, and Save downloads a copy instead. The button label will read **💾 Save (as Download)** to indicate this.

**Fix:** Click **🔗 Link to File for Direct Save…** in the sidebar, select your `products.json` on disk, and confirm. After linking, Save will write directly to that file.

### "Save error: ..." appears when clicking Save

The most common causes:

- The file was moved, renamed, or deleted on disk after you opened it
- The file is open and locked by another application
- You do not have write permission to the folder

**Fix:** Close any other application that might have the file open, then try again. If the file was moved, use **🔗 Link to File for Direct Save…** to re-link to its new location. If the problem persists, use **💾 Download** as a fallback and manually copy the file to your mod folder.

### "No file handle. Use Download" toast appears

Same as above — no direct file link exists. See [Clicking Save downloads a new file](#clicking-save-downloads-a-new-file-instead-of-saving-in-place).

---

## Editing

### I changed a field and nothing seemed to happen

All field changes take effect immediately in memory — there is no separate Apply or Confirm step. If the value looks unchanged after editing:

- Click somewhere else to commit the field (some browsers require focus to leave an input before the `onchange` fires)
- Check that the value you typed is valid (e.g. a non-numeric value in a number field silently falls back to `0`)
- If the field has a red highlight, hover over it to read the validation message

### A field has a red border — what does that mean?

The editor flags fields with obviously invalid values to help catch mistakes before they reach the JSON. A red border means the value is out of the expected range or conflicts with another field. Hover over the red field to see the specific message.

Common causes:

| Field | Red border means |
|---|---|
| License ID / Product ID | The value is `0`, negative, or duplicates another existing ID |
| Required Player Level | The value is less than `1` |
| Base Price | The value is `0` or negative |
| Min Dynamic Price | Greater than Base Price, or negative |
| Max Dynamic Price | Less than Base Price, or negative |
| Amount On Purchase | Less than `1` |
| Item Grid Width / Height | Less than `1` |

Red borders are warnings only — they do not prevent saving. The JSON is written exactly as the values appear, red or not.

### Undo (Ctrl+Z) isn't working

- Undo only works when focus is **not** inside a text input, textarea, or select — when typing, Ctrl+Z is handled by the browser's own text undo instead
- Click somewhere outside any input field, then press Ctrl+Z
- If you just loaded a file, there is nothing to undo yet — the undo stack starts empty on every load

### I accidentally deleted a product / license and Undo isn't available

If the undo stack is empty (you've undone past the point of the deletion, or the app was reloaded), the deletion cannot be recovered from within the editor. Check whether you have a backup of your `products.json` on disk — the editor never modifies your file until you explicitly click Save or Download, so the original file is untouched unless you saved after deleting.

### Arrow keys aren't navigating between products

Arrow key navigation is disabled while focus is inside any input field or textarea. Click somewhere outside all inputs first, then use the arrow keys.

Arrow keys are also blocked while the **3D Box Visualizer** is open — this is intentional to prevent accidentally navigating away from the product you are positioning.

---

## Config Converter

### TSV → JSON conversion produces wrong values or missing products

Check these in order:

1. **Header row is missing.** The first row of your TSV must be the header row with column names — not a data row. If you accidentally deleted or modified the header row in Google Sheets, paste the correct header from the [TSV / Google Sheets Workflow](TSV-Google-Sheets-Workflow#the-tsv-header-reference) page.

2. **Column headers were renamed.** The converter maps values by column name, not position. If any header was changed (e.g. `BasePrice` → `Base Price`), that column is silently ignored on import.

3. **Array values are split across cells.** If Google Sheets expanded `0.22, 0.07, 0.0` into three separate cells, the converter can't reconstruct it as an array. Format the column as Plain Text in Sheets and re-enter the values as a single comma-separated string in one cell.

4. **Dollar signs in price fields.** The converter automatically strips `$` and `,` from the four price columns (`PurchasingCost`, `BasePrice`, `MinDynamicPrice`, `MaxDynamicPrice`). If prices appear correct after conversion, this is not the issue. If they appear as `0`, check that the cell is not using a formula that produces a formatted string rather than a plain number.

### "JSON box is empty" when clicking Load JSON into Editor

The JSON left panel of the converter is empty. Either:

- Click **📄 Show Current** to load from the currently open file, or
- Paste your `products.json` content directly into the left panel, or
- Convert your TSV data first (right panel → click ⬅ To JSON), which fills the left panel, then load from there

### The converter loaded data but replaced my current file without asking

If a file is already open in the editor, clicking **⚡ Load JSON into Editor (replaces current)** shows a confirmation dialog — **Cancel**, **Save & Load**, or **Discard & Load**. If you saw no dialog, the editor may have had no data loaded at the time (the button reads **⚡ Create File From This JSON** when nothing is loaded), meaning there was nothing to protect.

---

## 3D Box Visualizer

### The visualizer opens but all my saved values are gone / reset to zero

This was a bug in earlier versions where the visualizer skipped loading real data if it detected "all-zero" values (the product was freshly created or already had zero positions). It has been fixed — the visualizer now always loads the current saved values unconditionally when it opens.

If you are on an older version of the editor, download the latest `index.html` from the [Releases](https://github.com/thawizanator/cpl-product-editor/releases) page.

### I saved in the visualizer but the Grid Layout In Box fields still show old values

After saving, the visualizer closes and `GridLayoutInBox` is updated in memory. The main editor fields refresh immediately. If the values look unchanged:

- Check that you clicked **💾 Save to Grid Layout** and not **✕ Cancel**
- Scroll down to the **📦 Grid Layout In Box** section — it may be collapsed. Click the section header to expand it and see the updated values
- The section's fields are locked by default (the **🔒 Unlock fields for manual editing** checkbox). The values are still there — the lock only prevents accidental typing, it doesn't hide the saved data

### Products are invisible or outside the box in the visualizer

- **Products invisible:** Scale may be too small. Increase the Scale slider on the right panel.
- **Products outside the box:** The Anchor position (firstObjectPosition) may be placing the first product outside the box volume. Reset Anchor X, Y, Z to `0, 0.05, 0` and adjust from there.
- **All products stacked at one point:** Spacing X, Y, Z are all `0`. Increase spacing along the axes that should spread products out.
- **Wrong box size shown:** The Box Preset dropdown shows the preset but the box dimensions may not match expectations. Remember the box dimension sliders are preview only — the actual in-game size is determined by the preset name, not the slider values.

### "The product this panel was editing no longer exists" error on Save

This means the product the visualizer was opened for was deleted (via undo, or some other path) while the visualizer was open. The save is cancelled to prevent writing data to the wrong product. Close the visualizer, verify the correct product is selected, and reopen it.

---

## Import Report Messages

The Import Report appears whenever you load a file and the editor had to repair something. Here is a full explanation of every message you might see:

| Message pattern | Explanation |
|---|---|
| `License #N: missing/invalid ID, reassigned to X` | A license had no ID, a non-numeric ID, or a duplicate — a new unique ID was assigned |
| `License #N "Name": missing LicenseName, defaulted` | License name was blank — set to `"Unnamed License"` |
| `License #N "Name": missing RequiredPlayerLevel, defaulted to 1` | Level field was absent — set to `1` |
| `License #N "Name": missing PurchasingCost, defaulted to 0` | Cost was absent — set to `0` |
| `License #N "Name": missing Products array, created empty` | The license had no Products array at all — an empty one was created. A placeholder product was also added (see next row) |
| `License #N "Name": had zero products, added a placeholder` | A license with zero products would crash the editor — a blank placeholder product was inserted. Edit or delete it |
| `Product #N: missing/invalid ID, reassigned to X` | Same as the license ID issue, for a product |
| `"Product Name": missing ProductName, defaulted` | Product name was blank |
| `"Product Name": missing BasePrice, defaulted to 1` | Required price field was absent |
| `"Product Name": missing MinDynamicPrice, defaulted to 0.8× BasePrice` | Dynamic price floor was absent — defaulted to match the mod's own fallback |
| `"Product Name": missing MaxDynamicPrice, defaulted to 1.5× BasePrice` | Dynamic price ceiling was absent — same |
| `"Product Name": missing ProductPrefab, defaulted` | The entire 3D model block was absent — set to empty paths |
| `"Product Name": missing ProductPrefab.objPath` | The `.obj` path was absent |
| `"Product Name": missing ProductPrefab.mtlPath` | The `.mtl` path was absent |
| `"Product Name": missing GridLayoutInBox, defaulted` | The entire box grid layout block was absent — filled with zero defaults |
| `"Product Name": GridLayoutInBox.firstObjectPosition fixed` | Position array was missing or had fewer than 3 values — set to `[0, 0, 0]` |
| `"Product Name": GridLayoutInBox.productAngles fixed` | Angles array was missing or malformed |
| `"Product Name": GridLayoutInBox.spacing fixed` | Spacing array was missing or malformed |
| `"Product Name": GridLayoutInBox.productPlacement fixed` | Placement array had fewer than 2 values |
| `"Product Name": GridLayoutInBox.boxSize defaulted` | Box size was absent — set to `_8x8x8` |
| `"Product Name": GridLayoutInBox.productCount defaulted` | Count was absent or non-numeric — set to `0` |
| `"Product Name": GridLayoutInBox.scaleMultiplier defaulted` | Scale was absent or non-numeric — set to `0` |
| `"Product Name": ItemGridSize fixed` | Shelf grid size was missing or had fewer than 2 values — set to `[1, 1]` |
| *(same messages for GridLayoutInStorage)* | All of the above apply equally to `GridLayoutInStorage` |

---

## General FAQ

### Do my changes save automatically?

Changes are saved to **memory** immediately as you type or change any field — no Apply button needed. They are **not** written to disk until you click **💾 Save**, **💾 Download**, or **📋 Copy**. If you close the browser tab without saving, unsaved changes are lost.

### Can I have multiple products.json files open at the same time?

No — the editor works with one file at a time. Open two browser tabs with the editor if you need to work on two files simultaneously and copy values between them.

### Does the editor work offline?

Yes, completely. Once downloaded, the `index.html` file has no external dependencies and makes no network requests. It works without an internet connection.

### Why does the editor show "Save (as Download)" instead of "Save"?

No direct file write handle is available for the current session. See [Clicking Save downloads a new file](#clicking-save-downloads-a-new-file-instead-of-saving-in-place) for details and the fix.

### Can I use this editor for mods other than Custom Products Loader?

The editor is purpose-built for the CPL `products.json` schema. The field names, structure, and validation rules are all specific to CPL. It will load any JSON file that has a `ProductLicenses` array, but the fields it edits and the JSON it outputs are designed for CPL and may not match another mod's expected format.

### The editor was working fine and now something looks broken after an update

Clear your browser cache for the editor file, or do a hard reload (`Ctrl+Shift+R` / `Cmd+Shift+R`). If the editor stores any data in `localStorage` (settings, autosave drafts), those persist across versions — if a new version changed the expected format, stale data in `localStorage` can occasionally cause unexpected behavior. Opening browser DevTools (`F12`) → Application → Local Storage → clear the entries starting with `cpl_editor` will reset it to a clean state.

### Where do I report a bug or request a feature?

Open an issue on the [GitHub repository](https://github.com/thawizanator/cpl-product-editor/issues). Include:
- What you were trying to do
- What happened instead
- Your browser and version
- If possible, a copy of the `products.json` that triggered the problem (with any personal info removed)

---

## Related Pages

- **[Getting Started](Getting-Started)** — downloading, opening files, the interface
- **[Field Reference](Field-Reference)** — every JSON field explained
- **[TSV / Google Sheets Workflow](TSV-Google-Sheets-Workflow)** — spreadsheet editing and the converter
- **[3D Box Visualizer](3D-Box-Visualizer)** — visual product positioning
