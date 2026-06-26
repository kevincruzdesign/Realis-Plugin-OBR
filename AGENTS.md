# Realis-Plugin-OBR

An [Owlbear Rodeo](https://www.owlbear.rodeo) extension. This repo is the official "Hello, World!" starter built with [Vite](https://vite.dev) + **TypeScript** and the [`@owlbear-rodeo/sdk`](https://github.com/owlbear-rodeo/sdk).

## Project layout

- `index.html` – app entry, loaded by Vite and used as the extension popover (`/`).
- `src/main.ts` – renders the UI and wires up the counter button.
- `src/counter.ts` – counter logic; calls `OBR.notification.show(...)` via the SDK.
- `src/vite-env.d.ts` – Vite client type references.
- `public/manifest.json` – the Owlbear Rodeo extension manifest (served at `/manifest.json`).
- `public/icon.svg` – the action icon referenced by the manifest.
- `vite.config.ts` – enables CORS for `https://www.owlbear.rodeo` so OBR can embed the dev server.
- `tsconfig.json` – TypeScript configuration (strict mode on).

## Owlbear Rodeo API reference

`docs/owlbear-rodeo-api-reference.md` is a condensed, build-focused summary of the Owlbear Rodeo extension platform and `@owlbear-rodeo/sdk` (manifest, all `OBR.*` API namespaces, scene/items, builders, reference types, and gotchas). Consult it before building extension features.

## Common commands

- `npm run dev` – start the Vite dev server at `http://localhost:5173/`.
- `npm run typecheck` – run the TypeScript type-checker (`tsc --noEmit`).
- `npm run build` – type-check then production build into `dist/` (`tsc && vite build`).
- `npm run preview` – serve the production build locally.

There is no separate lint setup; TypeScript strict-mode type-checking (`npm run typecheck`, also run during `npm run build`) is the primary static check.

## Cursor Cloud specific instructions

- The extension's OBR features (e.g. `OBR.notification.show`) only run when the page is loaded **inside Owlbear Rodeo** as an extension popover. Loading `http://localhost:5173/` directly in a plain browser renders the UI and the counter increments, but SDK calls are no-ops because there is no parent Owlbear Rodeo window to receive them — this is expected, not a bug.
- To exercise the full extension end-to-end you must, in a browser logged into your own Owlbear Rodeo account, open a room and add the extension by its manifest URL (`http://localhost:5173/manifest.json` while the dev server runs locally, or your deployed URL). This requires an Owlbear Rodeo account and cannot be done purely from the cloud VM without those credentials.
- Vite v6 disables dev-server CORS by default; `vite.config.ts` re-enables it for `https://www.owlbear.rodeo`. Owlbear Rodeo will fail to load the extension if that origin is removed.
- `tsconfig.json` sets `allowImportingTsExtensions: true`, so intra-`src` imports use explicit `.ts` extensions (e.g. `import { setupCounter } from "./counter.ts"`).
