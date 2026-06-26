# Owlbear Rodeo Extension API — Reference Summary

A condensed, build-focused summary of the Owlbear Rodeo (OBR) extension platform and SDK, distilled from the official docs. Use this as a quick reference when building features for this extension.

- Official docs: https://docs.owlbear.rodeo/extensions/getting-started
- API index: https://docs.owlbear.rodeo/extensions/apis/
- Reference types: https://docs.owlbear.rodeo/extensions/reference/
- SDK on GitHub: https://github.com/owlbear-rodeo/sdk
- SDK package: `@owlbear-rodeo/sdk` (written in TypeScript)

> Convention: all methods that mutate or read live state are `async` (return Promises). All `on...Change` / `on...` subscriptions return an **unsubscribe function** — call it to stop listening (great for React `useEffect` cleanup).

---

## 1. Architecture overview

An extension is a normal website (hosted anywhere with CORS allowing `https://www.owlbear.rodeo`) described by a **`manifest.json`**. Users load an extension by pasting the manifest URL into the Owlbear Rodeo UI. OBR embeds your site as an **iframe** and your code talks to OBR through the SDK via `postMessage` under the hood.

Because it's an iframe, the SDK only works when your page is actually embedded **inside** Owlbear Rodeo. Standalone in a browser, `OBR.isAvailable` is `false` and SDK calls are no-ops/rejected.

### Interface surfaces your extension can add
| # | Surface | API | Notes |
|---|---------|-----|-------|
| 1 | **Action** | `OBR.action` | Button top-left of the room; defined in manifest. Click opens the action **popover**. |
| 2 | **Action Popover** | manifest `action.popover` | Your site embedded as a popover when the action is clicked. |
| 3 | **Context Menu** | `OBR.contextMenu` | Custom buttons shown when an item is selected. |
| 4 | **Popover** | `OBR.popover` | Floating custom UI over the OBR interface (can anchor to elements). |
| 5 | **Tool** | `OBR.tool` | Custom toolbar tool. Only visible when a scene is open. |
| 6 | **Tool Mode** | `OBR.tool.createMode` | Sits left of the tool menu; receives click/drag/key events when active. |
| 7 | **Tool Action** | `OBR.tool.createAction` | Sits right of the tool menu; a click button (does not "activate"). |
| – | **Modal** | `OBR.modal` | Full overlay dialog. |

---

## 2. Manifest (`public/manifest.json`)

Served at the root of your site (e.g. `/manifest.json`). It must be reachable by OBR.

```json
{
  "name": "Hello, World!",
  "version": "1.0.0",
  "manifest_version": 1,
  "action": {
    "title": "Hello, World!",
    "icon": "/icon.svg",
    "popover": "/",
    "height": 600,
    "width": 400
  }
}
```

`Manifest` fields:
| Field | Type | Notes |
|-------|------|-------|
| `name` | string | ≤ 45 chars |
| `version` | string | extension version |
| `manifest_version` | number | targeted manifest version (currently `1`) |
| `description` | string | ≤ 128 chars (optional) |
| `icon` | string | optional path to extension icon |
| `author` | string | optional |
| `homepage_url` | string | optional |
| `action` | ManifestAction | optional — see below |
| `background_url` | string | optional URL loaded as a background script |
| `permissions` | ManifestPermission[] | optional iframe `allow` permissions |

`ManifestAction`: `title`, `icon`, `popover` (URL of the popover page), optional `width`, `height`.

`ManifestPermissionName` values: `"clipboard-write" | "clipboard-read" | "autoplay" | "bluetooth" | "camera" | "microphone" | "usb" | "display-capture" | "hid"`.

---

## 3. Getting started with the SDK

```ts
import OBR from "@owlbear-rodeo/sdk";

OBR.onReady(() => {
  // Safe to call SDK methods here
});
```

`OBR` base:
- **Properties**: `OBR.isReady` (boolean), `OBR.isAvailable` (boolean — true if embedded in OBR).
- **`OBR.onReady(callback)`** → returns unsubscribe fn. Always wait for ready before interacting.

React pattern (the docs use this everywhere):
```ts
useEffect(() => OBR.onReady(() => { /* ... */ }), []);
useEffect(() => OBR.scene.items.onChange((items) => { /* ... */ }), []);
```

---

## 4. API namespaces

### `OBR.action` — the top-left action button/popover
Getters/setters (all async): `getWidth`/`setWidth`, `getHeight`/`setHeight`, `getBadgeText`/`setBadgeText` (set `undefined` to remove), `getBadgeBackgroundColor`/`setBadgeBackgroundColor`, `getIcon`/`setIcon`, `getTitle`/`setTitle`.
Control: `open()`, `close()`, `isOpen()`, `onOpenChange(cb: (isOpen) => void)`.

### `OBR.notification` — toast messages
- `show(message, variant?)` → returns notification id. `variant`: `"DEFAULT" | "ERROR" | "INFO" | "SUCCESS" | "WARNING"`.
- `close(id)`.
```ts
await OBR.notification.show("Saved!", "SUCCESS");
```

### `OBR.contextMenu` — buttons on item selection
- `create(contextMenuItem)`, `remove(id)`.

`ContextMenuItem`: `id`, `icons: ContextMenuIcon[]`, `onClick(context, elementId)`, optional `shortcut`, optional `embed`.
`ContextMenuIcon`: `icon` (url), `label`, optional `filter`.
`ContextMenuIconFilter` (controls when the item appears): `min` (default 1), `max`, `permissions`, `roles` (`"GM" | "PLAYER"`), `every: KeyFilter[]`, `some: KeyFilter[]`.
`ContextMenuContext`: `items: Item[]` (currently selected), `selectionBounds: BoundingBox`.

```ts
OBR.contextMenu.create({
  id: "com.example/hide",
  icons: [{ icon: "/icon.svg", label: "Hide" }],
  onClick(context) {
    OBR.scene.items.updateItems(context.items, (items) => {
      for (const item of items) item.visible = false;
    });
  },
});
```

### `OBR.popover` — floating custom UI
- `open(popover)`, `close(id)`, `getWidth(id)`/`setWidth(id, width)`, `getHeight(id)`/`setHeight(id, height)`.

`Popover`: `id`, `url`, `width`, `height`, optional `anchorElementId`, `anchorPosition {left, top}`, `anchorOrigin`/`transformOrigin` (`{horizontal: "LEFT"|"CENTER"|"RIGHT", vertical: "TOP"|"CENTER"|"BOTTOM"}`), `anchorReference: "ELEMENT" | "POSITION"`, `hidePaper`, `disableClickAway`, `marginThreshold`.

### `OBR.modal` — full overlay dialog
- `open(modal)`, `close(id)`.

`Modal`: `id`, `url`, optional `width`, `height`, `fullScreen`, `hideBackdrop`, `hidePaper`, `disablePointerEvents`.

### `OBR.player` — the current player
Property: `id` (string, synchronous).
Methods (async): `getSelection()` → item IDs or `undefined`; `select(items, replace?)`; `deselect(items?)` (omit to deselect all); `getName()`/`setName(name)`; `getColor()`/`setColor(color)`; `getSyncView()`/`setSyncView(bool)`; `getId()`; `getRole()` → `"GM" | "PLAYER"`; `getMetadata()`/`setMetadata(update)`; `hasPermission(permission)`; `getConnectionId()`; `onChange(cb: (player) => void)`.

### `OBR.party` — other players in the room
- `getPlayers()` → `Player[]`; `onChange(cb: (players) => void)`.

### `OBR.room` — the current room
Property: `id`.
Methods: `getPermissions()` → `Permission[]`; `onPermissionsChange(cb)`; `getMetadata()`/`setMetadata(update)` (room metadata total must stay **under 16 kB**); `onMetadataChange(cb)`.

### `OBR.broadcast` — ephemeral messages between players
- `sendMessage(channel, data, options?)` — `data` must be JSON-serializable, ≤ 16 kB.
- `onMessage(channel, cb: (event: BroadcastEvent) => void)` → unsubscribe.
`BroadcastEvent`: `data`, `connectionId`.
`BroadcastOptions.destination`: `"REMOTE" | "LOCAL" | "ALL"` (default `"REMOTE"`).
```ts
OBR.broadcast.sendMessage("com.example/ping", { hello: true });
```

### `OBR.theme` — match OBR's look
- `getTheme()` → `Theme`; `onChange(cb)`.
`Theme`: `mode: "DARK" | "LIGHT"`, `primary`, `secondary` (`ThemeColor {main, light, dark, contrastText}`), `background` (`{default, paper}`), `text` (`{primary, secondary, disabled}`).

### `OBR.viewport` — the player's camera
- `reset()` → `ViewportTransform`; `animateTo(transform)`; `animateToBounds(bounds: BoundingBox)`; `getPosition()`/`setPosition(Vector2)`; `getScale()`/`setScale(number)` (1 = 1:1); `getWidth()`; `getHeight()`; `transformPoint(point)` (viewport→screen); `inverseTransformPoint(point)` (screen→viewport).
`ViewportTransform`: `{ position: Vector2, scale: number }`.

### `OBR.interaction` — high-frequency item updates (dragging, etc.)
- `startItemInteraction(itemOrItems)` → `InteractionManager` = `[update, stop]`.
  - `update((draft) => { ... })` — Immer-style mutation, applied locally instantly, sampled to the network.
  - `stop()` — end the interaction. **Interactions auto-expire after 30s.**
- Only `position`, `rotation`, `scale` (plus a few per-item values like Shape `width`/`height`, Line `start/endPosition`, Curve `points`, Path `commands`, Label/Image text/size) can be updated in an interaction.

### `OBR.assets` — user storage / pickers
- `uploadImages(images: ImageUpload[], typeHint?)` — opens a folder picker. Build uploads with `buildImageUpload(file)`.
- `uploadScenes(scenes: SceneUpload[], disableShowScenes?)` — build with `buildSceneUpload()`.
- `downloadImages(multiple?, defaultSearch?, typeHint?)` → `ImageDownload[]` (image picker).
- `downloadScenes(multiple?, defaultSearch?)` → `SceneDownload[]` (scene picker).
`ImageAssetType`: `"MAP" | "PROP" | "MOUNT" | "CHARACTER" | "ATTACHMENT" | "NOTE"`.

> Note: uploaded `File` objects must be re-created from `arrayBuffer()` due to browser security (see docs example).

---

## 5. `OBR.scene` — the infinite canvas

Top-level `OBR.scene`:
- `isReady()` → boolean (is a scene open?); `onReadyChange(cb: (ready) => void)`.
- `getMetadata()`/`setMetadata(update)`; `onMetadataChange(cb)`.

The toolbar and scene items only exist when a scene is open — gate scene work behind `isReady()` / `onReadyChange`.

### `OBR.scene.items` — shared items (everyone sees them)
- `getItems(filter?)` → `Item[]`. `filter` is a type guard or predicate.
- `updateItems(filterOrItems, (draft) => void)` — Immer `WritableDraft` mutation.
- `addItems(items)` — create with Builders.
- `deleteItems(ids)`.
- `getItemAttachments(ids)` → items + attachments + sub-attachments.
- `getItemBounds(ids)` → `BoundingBox`.
- `onChange(cb: (items) => void)` — array includes **all** scene items, not just changed ones.

```ts
import OBR, { buildShape, isShape } from "@owlbear-rodeo/sdk";

// Create
const circle = buildShape().width(100).height(100).shapeType("CIRCLE").build();
await OBR.scene.items.addItems([circle]);

// Update
await OBR.scene.items.updateItems(isShape, (shapes) => {
  for (const s of shapes) s.style.fillColor = "pink";
});
```

### `OBR.scene.local` — local-only items (only current user sees them)
Mirror of `items` (same methods), for temporary feedback like tool labels. `updateItems` also accepts a `fastUpdate` boolean for a faster path.

### `OBR.scene.grid`
- DPI: `getDpi()`. Scale: `getScale()` → `GridScale`, `setScale("5ft")`. Color: `get/setColor` (`"DARK" | "LIGHT" | "HIGHLIGHT" | string`). Opacity: `get/setOpacity` (0–1). Type: `get/setType` (`"SQUARE" | "HEX_VERTICAL" | "HEX_HORIZONTAL" | "DIMETRIC" | "ISOMETRIC"`). Line: `get/setLineType` (`"SOLID" | "DASHED" | "DOTTED"`), `get/setLineWidth`. Measurement: `get/setMeasurement` (`"CHEBYSHEV" | "ALTERNATING" | "EUCLIDEAN" | "MANHATTAN"`).
- `snapPosition(position, snappingSensitivity?, useCorners?, useCenter?)` → snapped `Vector2`.
- `getDistance(from, to)` → distance using current measurement (exact for EUCLIDEAN, else cell count).
- `onChange(cb: (grid) => void)`.

### `OBR.scene.fog`
- `get/setColor`, `get/setStrokeWidth`, `get/setFilled`, `onChange`. `Fog`: `{ filled, style: { color, strokeWidth } }`.

### `OBR.scene.history`
- `undo()`, `redo()`, `canUndo()`, `canRedo()`.

---

## 6. Items (scene building blocks)

All items extend the base **`Item`** interface:
| Field | Type | Notes |
|-------|------|-------|
| `id` | string | read only |
| `type` | string | e.g. `"IMAGE"`, `"SHAPE"` |
| `name` | string | |
| `visible` | boolean | |
| `locked` | boolean | |
| `position` | Vector2 | |
| `rotation` | number | degrees |
| `scale` | Vector2 | |
| `zIndex` | number | depth within layer |
| `layer` | Layer | see below |
| `metadata` | Metadata | custom data |
| `attachedTo` | string | optional parent item id |
| `createdUserId` / `lastModifiedUserId` | string | |
| `lastModified` | string | read only |
| `disableHit`, `disableAutoZIndex`, `disableAttachmentBehavior`, `description` | optional | |

`Layer` values: `"MAP" | "GRID" | "DRAWING" | "PROP" | "MOUNT" | "CHARACTER" | "ATTACHMENT" | "NOTE" | "TEXT" | "RULER" | "FOG" | "POINTER" | "POST_PROCESS" | "CONTROL" | "POPOVER"`.
`AttachmentBehavior`: `"VISIBLE" | "SCALE" | "ROTATION" | "POSITION" | "DELETE" | "LOCKED" | "COPY"`.

Item types (full list at https://docs.owlbear.rodeo/extensions/reference/items): **Billboard, Curve, Effect, Image, Label, Light, Line, Path, Pointer, Ruler, Shape, Text, Wall**.

**Image** (`type: "IMAGE"`): `image: ImageContent {width, height, mime, url}` (url must be CORS-enabled), `grid: ImageGrid {offset, dpi}`, `text: TextContent`, `textItemType: "LABEL" | "TEXT"`.

**Shape** (`type: "SHAPE"`): `width`, `height`, `shapeType: "RECTANGLE" | "CIRCLE" | "TRIANGLE" | "HEXAGON"`, `style: ShapeStyle {fillColor, fillOpacity, strokeColor, strokeOpacity, strokeWidth, strokeDash}`.

---

## 7. Builders & type guards

Items are created with **builder** functions (chainable, ending in `.build()`), imported from `@owlbear-rodeo/sdk`. Full list: https://docs.owlbear.rodeo/extensions/reference/builders

Known builders (from docs examples): `buildShape()`, `buildLabel()`, `buildPointer()`, `buildImage()`, `buildText()`, `buildLine()`, `buildCurve()`, `buildPath()`, `buildRuler()`, `buildLight()`, `buildWall()`, `buildBillboard()`, `buildEffect()`, plus upload builders `buildImageUpload(file)` and `buildSceneUpload()`.

```ts
import OBR, { buildShape, buildLabel } from "@owlbear-rodeo/sdk";
const shape = buildShape().width(10).height(10).shapeType("CIRCLE").build();
const label = buildLabel().plainText("Test").position({ x: 0, y: 0 }).build();
```

Type guards for filtering (used with `getItems` / `updateItems`): e.g. `isImage`, `isShape` (and similarly named guards per item type). With TypeScript, write your own narrowing guard when combining conditions:
```ts
import { Image, isImage } from "@owlbear-rodeo/sdk";
const chars = await OBR.scene.items.getItems(
  (item): item is Image => item.layer === "CHARACTER" && isImage(item),
);
```

---

## 8. Common reference types

- **`Vector2`**: `{ x: number, y: number }`. **`Vector3`**: adds `z`.
- **`BoundingBox`**: axis-aligned bounding box (e.g. from `getItemBounds`, selection bounds).
- **`Matrix`**: 3×3 2D transform.
- **`Metadata`**: `Record<string, unknown>`. Stored on items, players, room, scene, tools.
- **`Permission`**: enum strings of the form `LAYER_ACTION`, e.g. `"CHARACTER_CREATE"`, `"FOG_UPDATE"`, `"DRAWING_DELETE"`, plus `"CHARACTER_OWNER_ONLY"`. Full set covers FOG/MAP/PROP/MOUNT/CHARACTER/ATTACHMENT/NOTE/DRAWING/RULER/POINTER/TEXT × CREATE/UPDATE/DELETE.
- **`TextContent`**: describes text (e.g. `plainText`) for labels/text/images.
- Other references: **Filters**, **KeyFilter**, **Dynamic Fog** (Light + Wall items), **Effects** (custom GPU shaders), **Math** helpers.

---

## 9. Metadata best practices (avoid namespace collisions!)

Metadata is shared across all extensions. **Always** prefix your keys with a reverse-domain identifier unique to your extension:

```ts
await OBR.scene.items.updateItems(myIds, (items) => {
  for (const item of items) {
    item.metadata["com.realis.plugin/data"] = { hp: 10 };
  }
});
```

`setMetadata` performs a shallow spread/merge — it only overrides the keys you pass, leaving other keys intact. Keep room metadata under 16 kB total.

---

## 10. Practical patterns / gotchas

- **Always gate SDK calls behind `OBR.onReady(...)`** (and scene work behind `OBR.scene.isReady()` / `onReadyChange`). The toolbar/tools only exist while a scene is open.
- **Unsubscribe** from every `on...` subscription (return the unsubscribe fn from `useEffect`).
- **Updates use Immer**: in `updateItems`/interactions you mutate a draft; don't return a new object.
- **`onChange` for items returns ALL items**, not just changed ones — diff yourself if needed.
- **Use unique IDs** for tools/menus/popovers/modals using reverse-domain notation (e.g. `com.realis.plugin/...`).
- **CORS**: your dev server (and any image URLs you reference) must allow `https://www.owlbear.rodeo`. This project sets that in `vite.config.ts`.
- **Standalone vs embedded**: outside OBR, `OBR.isAvailable === false`; guard optional behavior or the page will appear inert for SDK features.
- **Roles & permissions**: check `OBR.player.getRole()` (`"GM" | "PLAYER"`) and `hasPermission(...)` before privileged actions; use context-menu/tool `filter`s to hide UI when not allowed.

---

## 11. Further reading / examples

- Tutorial source (Hello World): https://docs.owlbear.rodeo/extensions/tutorial-hello-world/whats-next
- Larger examples referenced by the docs: official **Dice** and **Initiative Tracker** extensions.
- For React/Vue UIs, the SDK works the same — just call it inside `onReady`/`useEffect`.
