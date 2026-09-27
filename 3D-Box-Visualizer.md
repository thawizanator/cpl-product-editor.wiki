# 3D Box Visualizer

The **3D Box Visualizer** is a built-in tool for positioning products inside a delivery box visually in real time. Instead of guessing at `firstObjectPosition`, `spacing`, and `productAngles` values and reloading the game to check them, you can drag sliders, see the result immediately in 3D, and save the values directly back into the `GridLayoutInBox` fields for the current product.

> **What it edits:** The visualizer only affects `GridLayoutInBox`. `GridLayoutInStorage` (how products are arranged in the back room) is edited manually in the Grid Layout In Storage section of the main editor.

---

## Opening the Visualizer

1. Load a file and navigate to the product you want to configure
2. Scroll down to the **📦 Grid Layout In Box** section and click **📐 Open 3D Box Visualizer**

The editor hides the main form and the visualizer takes over the right side of the screen. A label at the top confirms which product you are editing — for example, **Editing: Tomato Ketchup Sweet Sriracha (ID 200096)**. The toolbar navigation buttons are disabled while the visualizer is open to prevent accidentally switching products mid-edit.

---

## The Interface

The visualizer has three panels:

```
┌─────────────────┬──────────────────────────┬─────────────────┐
│                 │                          │                 │
│  Left Panel     │   3D Viewport            │  Right Panel    │
│  (Box setup)    │                          │  (Layout)       │
│                 │   [Front][Back][Top]...  │                 │
│  Box Preset     │                          │  Anchor X Y Z   │
│  Box Sliders    │   ● = origin             │  Count & Scale  │
│  Origin/Pivot   │   — = axes               │  Cols / Rows    │
│                 │   🔵 = products           │  Spacing X Y Z  │
│                 │                          │  Rotation       │
└─────────────────┴──────────────────────────┴─────────────────┘
                    [✕ Cancel]  [💾 Save to Grid Layout]
```

**Left panel** — controls the box itself (size and origin point). These are for visual reference only; see [Box Sliders](#box-sliders-preview-only) below.

**3D viewport** — the live preview. Use your mouse to navigate: **drag** to rotate, **right-click drag** to pan, **scroll** to zoom. Six face buttons (**Front**, **Back**, **Top**, **Bottom**, **Left**, **Right**) snap the camera to a clean orthographic-style view of that face — useful for precise alignment checking.

**Right panel** — controls the actual product layout. Every change here is what gets written to the JSON when you save.

---

## Left Panel — Box Setup

### Box Preset *(saved)*

The **Box Preset** dropdown selects which delivery box size this product uses. This is the only left-panel control that **is** saved to `GridLayoutInBox.boxSize` when you click Save.

| Preset | Use case |
|---|---|
| `_8x8x8` | Small cube — common for storage layouts |
| `_20x10x7` | Flat, wide box — bottles, cans, flat packaging |
| `_15x15x15` | Medium cube |
| `_20x20x10` | Medium flat box — cereal, larger packaging |
| `_20x20x20` | Large cube |
| `_30x20x20` | Large wide box — bulky or long items |

Match this to the box size used by similar products in the mod. The physical box model in-game is tied to this value.

### Box Sliders *(preview only)*

The **Box W (X)**, **Box H (Y)**, and **Box D (Z)** sliders adjust the visual size of the wireframe box in the viewport. They are **locked by default** — check **Unlock Box Sliders** to enable them.

> ⚠️ **These values are never saved.** The box dimensions shown in the viewport are an approximation for visual reference. The actual in-game box dimensions are determined by the `boxSize` preset you selected above, not by these sliders. Use them to better match the viewport's visual scale to what you expect in-game, but do not treat the slider values as real measurements.

### Origin / Pivot

The **Origin / Pivot** control sets where the coordinate `[0, 0, 0]` point is located relative to the box. This affects how `firstObjectPosition` (Anchor) values are interpreted — a position of `[0, 0, 0]` places the first product exactly at the origin point.

The **red sphere** in the viewport always shows where the origin currently is.

| Preset | What `[0, 0, 0]` means |
|---|---|
| **Bottom-Center** *(default)* | Center of the box floor — the most common game convention |
| **Top-Center** | Center of the box lid |
| **Front-Center** | Center of the front face |
| **Back-Center** | Center of the back face |
| **Bottom-Left-Back** | The `[0, 0, 0]` corner of the box |
| **Bottom-Right-Back** | Bottom right back corner |
| **Bottom-Right-Front** | Bottom right front corner |
| **Bottom-Front-Center** | Center of the front floor edge |
| **Bottom-Back-Center** | Center of the back floor edge |
| **Top-Front-Center** | Center of the front top edge |
| **Top-Back-Center** | Center of the back top edge |
| **Center** | Exact geometric center of the box |

The **Origin sliders** (Orig X, Y, Z) let you fine-tune the origin position manually. Check **Unlock Origin Sliders** to enable them. Like the box dimension sliders, these are visual aids only — they don't map to any saved field.

**In practice:** leave the origin at **Bottom-Center** unless you are referencing existing working product data that clearly uses a different convention. Most CPL mod products are authored with bottom-center as origin.

---

## Right Panel — Product Layout

These are the controls that matter — everything here maps directly to a saved `GridLayoutInBox` field.

### Anchor (firstObjectPosition)

**X**, **Y**, **Z** sliders — Range: `-1.0` to `1.0`, step `0.05`

Sets where the **first product** is placed inside the box, relative to the origin point. All other products are placed relative to this anchor using the Spacing values.

- **X** = left/right
- **Y** = up/down (height off the box floor)
- **Z** = front/back

Saved to: `firstObjectPosition`

> **Tip:** Start by setting Y to a small positive value (e.g. `0.05`–`0.10`) to lift products slightly off the box floor. A Y of `0` places the product's origin exactly on the floor, which can cause the model to clip through.

### Count & Placement

**Total Count** — integer, `1`–`100`

The total number of products to pack into this box. This should match the `ProductAmountOnPurchase` value on the product — if you're packing 16 units per delivery, set this to `16`.

Saved to: `productCount`

---

**Scale** — Range: `0.1` to `2.0`, step `0.05`

Uniform scale applied to every product in the box preview. Use this to make the product model fit visually inside the box. `1.0` is the model's natural size.

Saved to: `scaleMultiplier`

---

**Cols (X)** and **Rows (Z)** — integers

Defines the grid layout: how many products are placed along the X axis (columns) and Z axis (rows) before starting a new layer upward on Y. The visualizer fills positions left-to-right (`Cols`) then front-to-back (`Rows`) then upward (Y layers) until `Total Count` is reached.

Examples:
- `Cols: 6, Rows: 1` → single row of 6, stacked in layers if Count > 6
- `Cols: 4, Rows: 3` → 4×3 grid, stacked in layers if Count > 12
- `Cols: 1, Rows: 1` → single column stacking straight up on Y

Saved to: `productPlacement` as `[Cols, Rows]`

> **Note on the third `productPlacement` value:** Some products in CPL mod data have a third value in `productPlacement` (e.g. `[8, 4, 2001]`). The visualizer saves only `[Cols, Rows]` — the third value is not exposed in the UI. If you loaded a product that already had a third value, it will be replaced with a two-value array on save. Keep a copy of the original if you need that value preserved.

### Spacing

**Spc X**, **Spc Y**, **Spc Z** — Range: `-0.5` to `0.5`, step `0.05`

The distance between each product along each axis. `0` means all products stack at the same position (on top of each other). Increase spacing to spread products out; use negative spacing to overlap them slightly.

- **Spc X** = spacing between columns (left/right)
- **Spc Y** = spacing between vertical layers (up/down)
- **Spc Z** = spacing between rows (front/back)

Saved to: `spacing`

> **Tip:** For a single-layer flat grid (Rows and Cols > 1, Spc Y = 0), only X and Z spacing matter. For stacked layers (Count > Cols × Rows), add Y spacing to separate the layers vertically.

### Rotation

**Rot X**, **Rot Y**, **Rot Z** — degrees, step `15`

Euler rotation applied to **every** product in the box. Useful for items that need to lie on their side or face a particular direction inside the box.

- `Rot Y: 90` rotates every product 90° around the vertical axis — common for bottles and cans
- `Rot X: 90` tips products onto their back — useful for flat items
- `Rot Z: 45` tilts products diagonally

Saved to: `productAngles`

---

## Entering Precise Values

Every slider label is interactive:

- **Double-click the label** (e.g. the number next to "Spc X") to open an inline number input. Type any value — including values outside the slider's range — and press **Enter** to apply, or **Escape** to cancel. The typed value is used exactly as entered and is not rounded to the nearest step.
- **Double-click the slider track** to reset that slider to its startup default value.

---

## Loading a Custom Model Preview

The **Load Custom Model** file picker at the top of the left panel lets you load your own `.obj` file as the product placeholder in the viewport. The blue default box placeholder is replaced with your actual product mesh.

This is for **visual reference only** — the loaded model does not affect any saved values and is discarded when you close the visualizer. The model is automatically centered on the X/Z plane and placed with its bottom at Y=0.

> Only `.obj` format is supported for preview. Material (`.mtl`) files are not loaded — the model renders in a solid blue color regardless.

---

## Camera Controls

| Action | Control |
|---|---|
| Rotate the view | Left-click drag |
| Pan (move without rotating) | Right-click drag |
| Zoom in/out | Scroll wheel |
| Snap to a face | **Front / Back / Top / Bottom / Left / Right** buttons |

The **red sphere** marks the origin point. The **colored axis lines** show X (red), Y (green), and Z (blue) directions.

---

## Saving

When you're happy with the layout, click **💾 Save to Grid Layout** at the bottom of the visualizer. This writes the following values back to the current product's `GridLayoutInBox`:

| Saved | Visualizer control |
|---|---|
| `boxSize` | Box Preset dropdown |
| `firstObjectPosition` | Anchor X, Y, Z |
| `productAngles` | Rot X, Y, Z |
| `spacing` | Spc X, Y, Z |
| `productCount` | Total Count |
| `scaleMultiplier` | Scale |
| `productPlacement` | Cols (X), Rows (Z) |

**Not saved:** Box dimension sliders, Origin sliders, custom model preview. These are viewport aids only.

After saving, the visualizer closes, the main editor returns, and the Grid Layout In Box section shows the updated values. The save is added to the undo stack — press `Ctrl+Z` if you want to revert.

Click **✕ Cancel** to close without saving any changes.

---

## Workflow Tips

**Start with a single product at `[0, 0, 0]` before adding more.** Set Count to `1`, Anchor to `0, 0.05, 0`, and Scale to roughly what looks right. Once a single product is positioned well, increase the count and adjust Cols, Rows, and Spacing to fill the box.

**Use the face snap buttons for precise checking.** After arranging your products, snap to **Top** to confirm the grid layout from above, **Front** to check the vertical stacking, and **Side** to check depth. Products poking through the box walls will be visible from these angles.

**Copy working values from a similar product.** If the mod already has a product similar to yours (same box size, similar shape), open that product in the visualizer first and note the values before closing. Use those as your starting point for the new product.

**The visualizer only affects GridLayoutInBox.** After saving, you still need to set `GridLayoutInStorage` manually in the main editor's Grid Layout In Storage section. Many products use the same pattern for storage as for the box — just with a different `boxSize` (usually `_8x8x8`) and adjusted positions.

---

## Related Pages

- **[Field Reference — Grid Layout Fields](Field-Reference#grid-layout-fields)** — full documentation of every `GridLayoutInBox` field
- **[Getting Started](Getting-Started)** — loading files, navigation, saving
- **[Troubleshooting](Troubleshooting-&-FAQ)** — common issues and fixes
