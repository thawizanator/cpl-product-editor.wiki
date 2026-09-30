# Supermarket Simulator — Custom Product License Editor

**A free, browser-based editor for creating and managing custom product mods for Supermarket Simulator.**

Built for use with the **Custom Products Loader (CPL 2.1.2)** mod, this tool gives you a full visual interface for editing `products.json` files — no manually writing JSON, no hunting for typos, no guessing at field names.

---

## What It Does

The editor covers the complete CPL schema end to end:

- **License & product management** — create, edit, duplicate, and delete licenses and products, with full navigation via toolbar buttons or keyboard shortcuts
- **All required fields** — product identity, icons, 3D prefab paths, pricing, quantity, display type, category, and grid sizes
- **All optional fields** — vending machine settings, hand offsets, model tweaks, custom box models, bakery flags, placement speed, name color, and more
- **Grid Layout editor** — set how products are arranged inside delivery boxes and back-room storage, with a built-in **3D Box Visualizer** for positioning products visually in real time
- **Pack settings** — `PackId` and `Priority` for managing multi-pack load order
- **Import validation** — every file you load is automatically checked against the schema and repaired where possible, with a full report of what was changed
- **Config Converter** — convert between `products.json` and a flat TSV format for editing in Google Sheets, then convert back
- **Undo / Redo** — full history stack so mistakes are never permanent
- **Direct file saving** — open your `products.json` directly and save back to it in place with one click (Chrome and Edge)

---

## Requirements

- **Google Chrome** or **Microsoft Edge** — recommended for full functionality including direct file saving
- **Firefox** — works for editing and downloading, but direct file saving is unavailable due to browser limitations
- No installation, no server, no internet connection required after download

---

## Quick Start

1. Download `index.html` from the [Releases](https://github.com/thawizanator/cpl-product-editor/releases) page
2. Open it in Chrome or Edge
3. Click **📁 Open File…** and select your `products.json`
4. Edit, then click **💾 Save** to write changes directly back to the file

That's it. Full details in the **[Getting Started](Getting-Started)** page.

---

## Wiki Pages

| Page | What it covers |
|---|---|
| **[Getting Started](Getting-Started)** | Downloading, opening files, navigating the interface, saving |
| **[Field Reference](Field-Reference)** | Every `products.json` field — type, default, valid values, and what it does |
| **[TSV / Google Sheets Workflow](TSV-Google-Sheets-Workflow)** | Using the Config Converter to edit products in a spreadsheet |
| **[3D Box Visualizer](3D-Box-Visualizer)** | Visually positioning products inside delivery boxes |
| **[Troubleshooting](Troubleshooting-&-FAQ)** | Common issues, browser compatibility, and fixes |

---

## Credits

Created by **ThaWizanator** — originally built for personal use, now open to the Supermarket Simulator modding community.

Schema reference based on documentation from the **Custom Products Loader** mod authors. If you're a CPL mod author and would like to link to or reference this tool, you're welcome to do so — that's exactly why it's here.

Licensed under the **Apache License 2.0** — you're free to use, modify, and redistribute this tool, with attribution. See [`LICENSE`](https://github.com/thawizanator/cpl-product-editor/blob/main/LICENSE) for details.

---

> **Found a bug or have a suggestion?** Open an issue on the [GitHub repository](https://github.com/thawizanator/cpl-product-editor/issues). Pull requests are also welcome.
