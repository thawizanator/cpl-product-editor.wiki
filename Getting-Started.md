# Getting Started

Welcome to the **Supermarket Simulator — Product License Editor**, a browser-based tool for creating and editing `products.json` files used by the **Custom Products Loader (CPL 2.1.2)** mod.

This page covers everything you need to go from a fresh download to editing your first product.

---

## Requirements

### Browser
This tool uses the [File System Access API](https://developer.mozilla.org/en-US/docs/Web/API/File_System_Access_API) for direct in-place file saving, and WebGL for the 3D Box Visualizer.

| Browser | Support |
|---|---|
| **Google Chrome** ✅ | Fully supported — recommended |
| **Microsoft Edge** ✅ | Fully supported |
| **Firefox** ⚠️ | Partial — the editor opens and works, but **direct file saving and the "Set Mod Root Folder" / "Link to File" features are unavailable**. You can still use Download to export your work. |
| **Safari** ⚠️ | Not tested — the File System Access API has incomplete support. Use Chrome or Edge for the best experience. |

### No installation needed
The editor is a single self-contained `.html` file. Download it, save it anywhere, and open it in Chrome or Edge — that's it. No server, no dependencies, no internet connection required once downloaded.

---

## Downloading the Editor

1. Go to the [GitHub repository](https://github.com/thawizanator/cpl-product-editor), or visit the [Live Page](https://thawizanator.github.io/cpl-product-editor/)
2. Download the latest `index.html` from the **Releases** page, or click the file in the repository and use the **Download raw file** button
3. Save it somewhere convenient — your mod's working folder or your desktop both work fine
4. Open the file in Chrome or Edge

> **Note:** Some browsers may show a security warning when opening a locally-saved HTML file. This is normal — the file contains no external network requests and does not send your data anywhere.

---

## The Interface at a Glance

The editor has three main areas:

```
┌─────────────────┬──────────────────────────────────────────┐
│                 │  Toolbar (navigation + add/delete)        │
│   Sidebar       ├──────────────────────────────────────────┤
│   (always       │                                          │
│   visible)      │   Main Editor Area                       │
│                 │   (collapsible sections)                  │
│                 │                                          │
├─────────────────┴──────────────────────────────────────────┤
│  ℹ️  Status Bar  ·  Current Message  ·  License/Product Count│
└─────────────────────────────────────────────────────────────┘
```

**Sidebar** — always visible on the left. Contains all file operations, tools, search, and settings. Sections like Grid Import, Asset Locations, and Search only appear once a file is loaded.

**Toolbar** — appears across the top once a file is loaded. Use it to navigate between licenses and products, and to add, duplicate, or delete them.

**Main Editor Area** — the bulk of the screen. Organized into collapsible sections (click any section header to expand or collapse it). All fields auto-save into memory as you type — there is no separate "apply" step.

**Status Bar** — a thin bar at the bottom. The left side shows the current file state; the center shows the most recent message (errors, warnings, confirmations); the right shows your license and product count.

---

## Loading a File

You have three ways to get data into the editor:

### Option A — Open an existing `products.json`
Click **📁 Open File…** in the sidebar. A native file picker opens — navigate to your mod folder and select your `products.json`.

Opening a file this way gives the editor a **direct write link** to that file, so **💾 Save** will overwrite it in place without a dialog. This is the recommended flow for editing existing files.

### Option B — Paste JSON
Click **📋 Import / Export JSON** in the sidebar Tools section. Paste the raw contents of your `products.json` into the text area and click **⚡ Load JSON**.

This is useful when you've copied JSON from somewhere else (another editor, a reference file, a forum post). Note that because no file was opened directly, **Save will trigger a Download** rather than writing in place — use **🔗 Link to File for Direct Save…** if you want to reconnect it to a file on disk.

### Option C — Start a new file from scratch
Click **🆕 New File**. The editor creates a blank `products.json` structure with one starter license and one placeholder product ready to edit. Use **💾 Save (as Download)** or **💾 Download** from the sidebar to export it once you're ready.

---

## Import Validation

Whenever you load a file, the editor automatically validates and normalizes it against the CPL schema. If any fields were missing, had wrong types, or contained duplicate IDs, it fixes them silently and shows you an **Import Report** listing everything it touched. Review this report before making further edits — it tells you exactly what was defaulted so you know what to double-check.

Common auto-repairs include:
- Missing `GridLayoutInBox` or `GridLayoutInStorage` → filled with safe zero defaults
- Missing `MinDynamicPrice` / `MaxDynamicPrice` → defaulted to `0.8×` / `1.5×` of `BasePrice`, matching the mod's own fallback
- Duplicate License or Product IDs → reassigned to avoid conflicts
- A license with zero products → a placeholder product is inserted so the editor doesn't crash

> None of these repairs are written back to your file until you explicitly Save or Download.

---

## Navigating Licenses and Products

Once a file is loaded, the toolbar shows your current position:

```
License 2 / 5   |◀◀  ◀ Prev  Next ▶  ▶▶|   Product 3 / 12   ◀ Prev  Next ▶
```

**Keyboard shortcuts** (when focus is not in a text field):

| Key | Action |
|---|---|
| `←` / `→` | Previous / Next Product |
| `Ctrl` + `←` / `→` | Previous / Next License |
| `Delete` | Delete current Product (with confirmation) |
| `Ctrl` + `Delete` | Delete current License (with confirmation) |
| `Ctrl` + `Z` | Undo |
| `Ctrl` + `Shift` + `Z` or `Ctrl` + `Y` | Redo |
| `Ctrl` + `S` | Save (or Download if no direct file link) |
| `Escape` | Close the Settings or About panel |

---

## Saving Your Work

| Button | What it does |
|---|---|
| **💾 Save** | Writes directly to the linked file (no dialog). Only available when a file was opened via **📁 Open File…** or linked via **🔗 Link to File**. |
| **💾 Save (as Download)** | Same button — this label appears when no direct file link exists. Triggers a browser download instead. |
| **🔗 Link to File for Direct Save…** | Opens a file picker so you can connect your current in-memory session to an existing file on disk. After linking, **Save** writes to that file directly. |
| **📋 Copy** | Copies the current JSON to your clipboard. |
| **💾 Download** | Downloads the current JSON as `products.json`. |

> **If you're on Firefox:** direct saving is unavailable due to browser limitations. Use Download and manually replace your mod file.

---

## Closing a File

Click **✕ Close File** in the sidebar. If you have unsaved changes, you'll be prompted to **Save & Close** or **Close Without Saving** before anything is discarded.

Starting a new file (**🆕 New File**) while one is already open works the same way — it will always ask you to save first.

---

## What's Next

- **[Field Reference](Field-Reference)** — every field in the `products.json` schema explained, with valid values and examples
- **[TSV / Google Sheets Workflow](TSV-Google-Sheets-Workflow)** — how to use the Config Converter to edit your products in a spreadsheet
- **[3D Box Visualizer](3D-Box-Visualizer)** — how to use the positioning tool for `GridLayoutInBox`
- **[Troubleshooting](Troubleshooting-&-FAQ)** — common issues and how to fix them
