# Field Reference

This page documents every field in the `products.json` schema used by the **Custom Products Loader (CPL 2.1.2)** mod. Fields are listed in the order they appear in the editor and in the exported JSON.

**Legend:**
- ✅ **Required** — must be present or the mod will not load the product correctly
- ⚙️ **Optional** — omit to use the mod's own default; only include when you need non-default behavior
- 📝 **Reference only** — parsed by the editor but not applied by the mod at runtime

---

## Top-Level Pack Fields

These fields sit at the root of `products.json`, outside `ProductLicenses`. Both are optional and only matter when more than one mod pack is loaded at the same time.

| Field | Type | Default | Description |
|---|---|---|---|
| `PackId` | string | *(none)* | A unique identifier for this pack. Used to distinguish your pack from others when multiple packs are loaded. |
| `Priority` | integer | `0` | When two packs define the same License ID or Product ID, the pack with the **higher** Priority value wins. Set this higher than competing packs to ensure your products take precedence. |

---

## License Fields

Each entry in the `ProductLicenses` array represents one license unlock. A license groups related products together and is what the player purchases in-game to unlock that product category.

| Field | Type | Required | Description |
|---|---|---|---|
| `ID` | integer | ✅ | Unique identifier for this license. Must not duplicate any other license ID in any loaded pack. |
| `LicenseName` | string | ✅ | The name shown to the player in the license purchase menu. |
| `RequiredPlayerLevel` | integer | ✅ | Minimum player level required before this license can be purchased. Must be `1` or higher. |
| `PurchasingCost` | integer | ✅ | The in-game currency cost to purchase this license. Use `0` for free licenses. |

---

## Product Fields

Each license contains a `Products` array. Each entry is one purchasable product.

### Identity

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `ID` | integer | ✅ | — | Unique identifier for this product across **all** loaded packs. Must not duplicate any other product ID. |
| `ProductName` | string | ✅ | — | The product's display name shown in-game and on shelf labels. |
| `baseProductId` | integer | ⚙️ | *(none)* | The ID of a vanilla game product to use as a template. The mod clones that product's base data and overlays your custom fields on top. Omit if building from scratch. |
| `ProductNameSizeRatio` | float | ✅ | `0.8` | Scales the font size of the product name on the shelf label. `1.0` is full size; `0.8` is 80% of full size. Smaller values fit longer names. |
| `ProductBrand` | string | ✅ | `"Brand"` | The brand name shown on the product label. |

### Display & Category

| Field | Type | Required | Valid Values | Description |
|---|---|---|---|---|
| `ProductDisplayType` | string | ✅ | `SHELF`, `FRIDGE`, `FREEZER` | Which type of display unit this product can be placed on. |
| `Category` | string | ✅ | `EDIBLE`, `DRINK`, `BAKERY`, `FRUIT`, `VEGETABLE`, `MEAT`, `CLEANING`, `HYGIENE`, `PHARMACY`, `STATIONERY` | The product category used for sorting and filtering. |
| `CustomCategory` | string | ⚙️ | Any string | Overrides the display category label shown to the player. Use this when none of the standard categories fits (e.g. `"Pharmacy"` displayed differently). Omit if not needed. |
| `ProductNameColor` | string | ⚙️ | Hex color e.g. `#FFFFFF` | Color of the product name text on the shelf label. Omit to use the game's default label color. |

### Icons

| Field | Type | Required | Description |
|---|---|---|---|
| `ProductIcon` | string | ✅ | Path to the product icon image, relative to the mod's root folder. Example: `products_icons/MyProduct.png`. Used on the shelf label and in menus. Supports `.png`, `.jpg`, `.jpeg`. |
| `BoxIcon` | string | ✅ | Path to the icon shown on the delivery box. Can be the same as `ProductIcon` or a different image. |
| `LabelIcon` | string | ⚙️ | Path to a separate label icon. If omitted, the mod uses `ProductIcon` as the label icon. Only set this if you want the label to display a different image than the product icon. |

### 3D Model (Prefab)

The `ProductPrefab` object defines the 3D mesh displayed in-game when the product is on a shelf or held in the player's hand.

```json
"ProductPrefab": {
  "objPath": "objects_meshes/MyProduct.obj",
  "mtlPath": "objects_meshes/MyProduct.mtl"
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `ProductPrefab.objPath` | string | ✅ | Path to the `.obj` mesh file, relative to the mod's root folder. |
| `ProductPrefab.mtlPath` | string | ✅ | Path to the `.mtl` material file that accompanies the `.obj`. |
| `prefabLocalPosition` | `[x, y, z]` | ⚙️ | Position offset applied to the prefab in local space. Omit for no offset. |
| `prefabLocalRotation` | `[x, y, z]` | ⚙️ | Rotation (Euler angles, degrees) applied to the prefab in local space. |
| `prefabLocalScale` | `[x, y, z]` | ⚙️ | Scale applied to the prefab in local space. Default is effectively `[1, 1, 1]`. |

### Pricing

| Field | Type | Required | Description |
|---|---|---|---|
| `BasePrice` | float | ✅ | The product's base selling price. Must be greater than `0`. |
| `MinDynamicPrice` | float | ✅ | The lowest price the dynamic pricing system can set for this product. If omitted on import, the editor defaults it to `0.8 × BasePrice` — the same fallback the mod itself uses. Must be ≥ `0` and ≤ `BasePrice`. |
| `MaxDynamicPrice` | float | ✅ | The highest price the dynamic pricing system can set. If omitted, defaults to `1.5 × BasePrice`. Must be ≥ `BasePrice`. |
| `OptimumProfitRate` | integer | ✅ | The profit rate (as a percentage) at which the product performs optimally. Typically in the range `150`–`200`. |
| `MaxProfitRate` | integer | ✅ | The maximum profit rate the dynamic system will allow. Must be ≥ `OptimumProfitRate`. |
| `cost` | float | 📝 | Your reference wholesale cost. Not read or applied by the mod at runtime — purely for your own bookkeeping. |

### Quantity

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `ProductAmountOnPurchase` | integer | ✅ | `12` | How many individual units arrive per delivery box. |

### Item Grid Size

Controls how much shelf space one unit of this product occupies.

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `ItemGridSize` | `[width, height]` | ✅ | `[1, 1]` | Width and height in shelf grid cells. `[1, 1]` is a standard single-cell item; `[2, 1]` would occupy two cells wide. |

---

## Grid Layout Fields

Both `GridLayoutInBox` and `GridLayoutInStorage` share the same structure. They define how products are arranged when packed into a delivery box (`GridLayoutInBox`) or placed in the back-room storage (`GridLayoutInStorage`).

> **Tip:** Use the **📐 3D Box Visualizer** in the editor for `GridLayoutInBox`. It lets you adjust all these values visually and writes them back to the correct fields when you save. See the [3D Box Visualizer](3D-Box-Visualizer) wiki page for a full guide.

```json
"GridLayoutInBox": {
  "boxSize": "_20x10x7",
  "productCount": 16,
  "firstObjectPosition": [-0.22, 0.07, 0.0],
  "productAngles": [0, 90, 0],
  "spacing": [-0.09, 0.022, -0.12],
  "productPlacement": [6, 1],
  "scaleMultiplier": 1.2
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `boxSize` | string | ✅ | Which delivery box size to use. See [Box Sizes](#box-sizes) below. |
| `productCount` | integer | ✅ | Total number of product units packed into this box. |
| `firstObjectPosition` | `[x, y, z]` | ✅ | World position of the **first** (anchor) product inside the box, relative to the box's origin point. |
| `productAngles` | `[x, y, z]` | ✅ | Rotation (Euler angles, degrees) applied to every product in the box. |
| `spacing` | `[x, y, z]` | ✅ | Distance between each product along each axis. `[0, 0, 0]` stacks everything at the anchor position. |
| `productPlacement` | array | ✅ | Defines the grid layout. Two values `[cols, rows]` fills a flat grid; a third value enables stacking layers. Example: `[6, 1]` = 6 across, 1 deep. `[8, 4, 2001]` = 8 × 4 × automatic layers. |
| `scaleMultiplier` | float | ✅ | Uniform scale applied to all products when displayed inside the box. `1.0` = actual size. |

### Box Sizes

| Value | Approximate Size | Typical Use |
|---|---|---|
| `_8x8x8` | Small cube | Storage layout default; small items |
| `_15x15x15` | Medium cube | Larger single items |
| `_20x10x7` | Flat/wide box | Bottles, cans, flat packaging |
| `_20x20x10` | Medium flat box | Cereal boxes, larger packaging |
| `_20x20x20` | Large cube | Bulky items |
| `_30x20x20` | Large wide box | Very large or long items |

> The box size you select should match the physical delivery box model the mod uses for products of this type. Check other similar products in your mod's file for reference.

---

## Optional Behavior Fields

These fields are omitted from the JSON entirely when not set — the mod uses its own defaults for anything missing.

### General Behavior

| Field | Type | Description |
|---|---|---|
| `CanPlaceVending` | integer (`1`) | Set to `1` to allow this product to be placed in vending machines. Omit if not applicable. |
| `IsBakeryProduct` | integer (`1`) | Set to `1` to mark this product as a bakery item. Affects how the game handles restocking. |
| `CanNOTRotate` | boolean (`true`) | Set to `true` to prevent the product from being rotated when loaded into a crate. Use for items that must always stay upright. |
| `PlacementSpeedMultiplier` | float | Multiplies the speed at which the player places this product on shelves. `1.0` is normal speed; `0.5` is half speed; `2.0` is double. |
| `productGroup` | integer | Groups this product with others for sorting or behavior purposes. |
| `shelfType` | integer | Specifies which shelf type this product is compatible with. |
| `boxType` | integer | Specifies the delivery box type for this product. |

### Vending Machine

Only needed if `CanPlaceVending` is set.

| Field | Type | Description |
|---|---|---|
| `MaxVendingSlotCount` | integer | Maximum number of slots this product can occupy in a vending machine. Default: `16`. |
| `MaxVendingColumnCount` | integer | Maximum columns used in the vending machine layout for this product. Default: `2`. |
| `VendingScaleMultiplier` | float | Scale applied to the product when displayed inside a vending machine. Default: `0.8`. |
| `VendingRotationEuler` | `[x, y, z]` | Rotation (Euler angles, degrees) applied to the product inside the vending machine. |

### Crate / In-Transit Size

| Field | Type | Description |
|---|---|---|
| `ItemGridSizeInCrate` | `[x, y, z]` | Overrides the product's grid footprint when packed in a crate (as opposed to on a shelf). Omit to use `ItemGridSize`. |

---

## Hand & Model Tweak Fields

These fields fine-tune how the product looks and feels when the player is holding it or when it's being placed. All are optional and default to no offset.

| Field | Type | Description |
|---|---|---|
| `HandOffset` | `[x, y, z]` | Position offset applied to the product model when held in the player's hand. |
| `HandRotationOffset` | `[x, y, z]` | Rotation offset (Euler, degrees) applied when held in hand. |

---

## Custom Box Model Fields

By default, products use a standard delivery box. These fields let you replace that with a custom `.obj` mesh for the box itself.

| Field | Type | Description |
|---|---|---|
| `boxObjPath` | string | Path to a custom `.obj` file to use as the delivery box mesh. |
| `boxMtlPath` | string | Path to the `.mtl` material file for the custom box mesh. |
| `boxLocalPosition` | `[x, y, z]` | Position offset for the custom box mesh in local space. |
| `boxLocalRotation` | `[x, y, z]` | Rotation (Euler, degrees) for the custom box mesh. |
| `boxLocalScale` | `[x, y, z]` | Scale for the custom box mesh. |

---

## Minimal Valid Example

The smallest `products.json` that will load correctly:

```json
{
  "ProductLicenses": [
    {
      "ID": 100100,
      "LicenseName": "My First License",
      "RequiredPlayerLevel": 1,
      "PurchasingCost": 0,
      "Products": [
        {
          "ID": 200001,
          "ProductName": "My Product",
          "ProductNameSizeRatio": 0.8,
          "ProductBrand": "My Brand",
          "ProductIcon": "products_icons/myproduct.png",
          "BoxIcon": "products_icons/myproduct.png",
          "ProductDisplayType": "SHELF",
          "Category": "EDIBLE",
          "ProductPrefab": {
            "objPath": "objects_meshes/myproduct.obj",
            "mtlPath": "objects_meshes/myproduct.mtl"
          },
          "ProductAmountOnPurchase": 12,
          "BasePrice": 2.99,
          "MinDynamicPrice": 2.39,
          "MaxDynamicPrice": 4.49,
          "OptimumProfitRate": 175,
          "MaxProfitRate": 210,
          "GridLayoutInBox": {
            "boxSize": "_20x10x7",
            "productCount": 12,
            "firstObjectPosition": [0.0, 0.05, 0.0],
            "productAngles": [0, 0, 0],
            "spacing": [0.1, 0.0, 0.0],
            "productPlacement": [6, 2],
            "scaleMultiplier": 1.0
          },
          "GridLayoutInStorage": {
            "boxSize": "_8x8x8",
            "productCount": 24,
            "firstObjectPosition": [0.0, 0.01, 0.0],
            "productAngles": [0, 0, 0],
            "spacing": [0.1, 0.1, 0.1],
            "productPlacement": [4, 3],
            "scaleMultiplier": 1.0
          },
          "ItemGridSize": [1, 1]
        }
      ]
    }
  ]
}
```

---

## Related Pages

- **[Getting Started](Getting-Started)** — loading files, navigation, saving
- **[TSV / Google Sheets Workflow](TSV-Google-Sheets-Workflow)** — editing products in a spreadsheet
- **[3D Box Visualizer](3D-Box-Visualizer)** — visually positioning products in the delivery box
- **[Troubleshooting](Troubleshooting-&-FAQ)** — common issues and fixes
