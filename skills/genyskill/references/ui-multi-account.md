# Multi-Account UI (up to 8)

## Layout
- Grid view: 2x4 or 4x2 cards (one per account).
- Each card shows: account name, window position, quest in progress, last step, status, last OCR (coords/chat), and error banner.
- A top bar with start/stop all, global status, and logs panel toggle.

## Per-Account Data Model
```json
{
  "account_id": "account-1",
  "window": {"x": 100, "y": 80, "w": 1280, "h": 720},
  "quest": {"name": "Tour du Monde", "step": "read-coords"},
  "status": "running",
  "last_ocr": {"coords": "-12,34", "chat": "..."},
  "last_error": null
}
```

## Status States
- `idle`, `running`, `paused`, `error`.

## UI Behaviors
- Clicking a card focuses the associated window and shows a detail panel.
- Per-account controls: start, pause, stop, reload script, open logs.
