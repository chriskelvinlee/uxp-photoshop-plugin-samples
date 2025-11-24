# Action Logger UXB Plugin — Delivery Plan

## 1. Purpose & Success Criteria
- Build a Photoshop UXP panel plugin that records defined user actions (document lifecycle, layer edits, selections, custom commands) and persists them as well-formed XML.
- Provide a manifest v4 configuration describing panel UI plus optional command entrypoints so the logger can run in the background.
- Ensure users can review logs, configure capture scope, and export/append to XML via the UXP file system dialog.
- Ship documentation (README, usage guide) and smoke tests/demos proving the logger works on PS 24+.

## 2. Reference Patterns Pulled from Repo Samples
- **Manifest structure** — follow the panel entrypoint shape from the vanilla sample to define sizing, icons, and labels.

```15:36:vanilla-js-sample/manifest.json
    {
      "type": "panel",
      "id": "vanilla",
      "label": {
        "default": "Vanilla JS Sample"
      },
      "minimumSize": { "width": 230, "height": 200 },
      "maximumSize": { "width": 2000, "height": 2000 }
```

- **Action notifications** — reuse the `action.addNotificationListener` pattern to observe Photoshop events without blocking the UI.

```16:26:vanilla-js-sample/index.js
action.addNotificationListener(["open", "newDocument", "close", "duplicate", "select"], (event, descriptor) => {
    if (!descriptor.documentID) {
        return;
    }
    resetOpenDocuments();
});
```

- **File export flow** — mirror the `localFileSystem.getFileForSaving` workflow from the direct-action sample to prompt for an XML target and write string content.

```45:53:direct-action-js-sample/index.js
const fs = require("uxp").storage.localFileSystem;
const file = await fs.getFileForSaving("layer names.txt", { types: [ "txt" ]});
if (!file) {
  return;
}
await file.write(`Layers for document ${activeDocName}\n\n${layerNames.join('\n')}`);
```

## 3. Architecture Outline
- **Core services**
  - `EventBridge`: wraps `photoshop.action.addNotificationListener`, normalizes events into an internal schema (`timestamp`, `actionId`, `payload`), allows start/stop and configurable event lists.
  - `LogBuffer`: in-memory queue with max size + debounce flush support; exposes CRUD for UI.
  - `XmlSerializer`: converts buffered events into XML (root `<ActionLog>` with `<Event>` children), handles append vs overwrite, escapes values.
  - `FilePersistence`: wrapper over `uxp.storage.localFileSystem` and optional `secureStorage` to remember last save dir (inspired by secure-storage sample).
- **UI/UX (panel)**
  - Controls for start/stop capture, filter toggles per action type, live event table, search bar, and “Export XML / Append XML” buttons.
  - Status banner showing active log path + error states.
- **Background Command (optional)**
  - Command entrypoint to quickly toggle logging without opening the panel (set via manifest commands array).
- **Manifest**
  - Panel entry plus command entry; ensure icons, sizes, host ranges align with PS requirements.
- **Testing hooks**
  - Dev-mode diagnostics (e.g., console + panel log viewer) and stub event injection for unit tests.

## 4. Work Breakdown
1. **Scaffold plugin**
   - Copy minimal structure from `vanilla-js-sample` (HTML, CSS, JS) into `action-logger-plugin/`.
   - Initialize npm/yarn config if bundler needed (likely plain JS to start).
2. **Draft manifest**
   - Update identifiers, entrypoints, icons, host targets; document optional command entrypoint referencing Section 2 snippet.
3. **Implement event pipeline**
   - Create `EventBridge` using `action.addNotificationListener`.
   - Define default event list (document open/close, layer add/delete, selection, transform).
   - Add ability to register/unregister listeners when panel unloads.
4. **Logging & XML serialization**
   - Build `LogBuffer` data model (array with auto IDs, JSON schema).
   - Implement `XmlSerializer` (string builder or DOM) that ensures encoding + newline formatting.
   - Write unit-level tests (Jest or simple assertions) to verify XML output and edge cases.
5. **File persistence workflow**
   - Implement `FilePersistence` using `localFileSystem.getFileForSaving` / `createFile`.
   - Support both “Export (new file)” and “Append to existing log” flows; guard concurrent writes with `core.executeAsModal` if necessary.
6. **Panel UI & Controls**
   - Build Spectrum-based UI (start/stop toggles, filter checkboxes, table list).
   - Bind UI state to services; show preview of serialized XML snippet.
7. **Diagnostics & Documentation**
   - Instrument console logging, error toasts, and user notifications via `app.showAlert`.
   - Write README (setup, install, usage) plus usage GIF if time permits.
8. **Validation**
   - Manual QA against Photoshop 24.x: open docs, perform actions, verify XML content, export file.
   - Linting + bundler/test scripts.

## 5. Risks & Open Questions
- **Event coverage** — Clarify which Photoshop actions count as “user actions.” Some (e.g., brush strokes) may flood notifications; need throttling/filter strategy.
- **File access permissions** — Continuous append may require persistent file handles, but UXP currently prompts per session; consider caching folder access tokens.
- **Performance** — Large logs could impact panel responsiveness; may need chunked writes or log rotation.
- **XML schema governance** — Need confirmation on required schema (DTD/XSD?) or if simple custom structure suffices.
- **Cross-app scope** — Requirement currently targets Photoshop; confirm if future-proofing for other hosts (Illustrator, XD) is necessary, affecting manifest host list.

## 6. Deliverables
- `action-logger-plugin/` source (HTML, JS/CSS, manifest, assets).
- `Plan.md` (this file) + README with setup instructions.
- Optional: sample exported XML + screenshot/GIF demonstrating logging UI.
