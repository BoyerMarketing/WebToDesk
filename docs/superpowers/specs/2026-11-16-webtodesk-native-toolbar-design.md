# WebToDesk native toolbar for Operant Cloud

## Intent
Add a compact Electron-owned toolbar that makes frequent desktop actions available without duplicating or rewriting Operant Cloud navigation.

## Selected approach
Inject the toolbar from preload.js into the remote page inside a Shadow DOM. This keeps the feature in the desktop shell, isolates its styles, and avoids a second always-on-top window.

## Toolbar actions

- Atrás and Adelante through the current webContents history.
- Inicio to the configured Operant Cloud origin.
- Recargar for the current page.
- Imprimir through the existing guarded printPage IPC path.
- Connection indicator based on the existing offline/loading flow.
- Compact collapse control so the toolbar does not obstruct ERP content.

## Security constraints

- No Node integration in remote content.
- The toolbar exposes only the minimum contextBridge methods required by the buttons.
- Renderer requests are handled by fixed IPC channel names; no arbitrary code, URL or shell command is accepted.
- External navigation remains controlled by the main-process origin guard.
- The toolbar is visual assistance only; it does not replace ERP permissions or business logic.

## Non-goals

- No changes to Vue or Supabase.
- No second BrowserWindow.
- No arbitrary URL field, downloads manager or offline mode.

## Validation

- Static syntax checks for main.js and preload.js.
- WebToDesk build/AppImage on Lenovo.
- Manual startup, toolbar visibility, navigation, print action and offline/retry state.
- Existing modified WebToDesk files remain untouched unless required by the toolbar.
