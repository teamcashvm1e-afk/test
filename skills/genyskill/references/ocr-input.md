# OCR + Input Guidelines

## OCR Targets
- **Map position**: define a fixed crop region for coordinates (e.g., top-right map area). Store per-account crop rectangles.
- **Chat**: define a fixed crop region for the chat log. Keep line height consistent to improve OCR stability.

## Preprocessing
- Convert to grayscale.
- Apply contrast/thresholding.
- Optional denoise or sharpen when text is faint.

## Parsing Rules
- **Coordinates**: parse patterns like `-12, 34` or `[-12,34]`. Reject if confidence < threshold.
- **Chat**: keep raw OCR text and a normalized text variant for matching triggers.

## Input Routing
- Map account IDs to window handles/positions.
- When clicking, convert relative coordinates to absolute screen coordinates using the window bounds.
- Ensure deterministic waits between input actions.

## Minimal OCR Config (example)
```json
{
  "accounts": {
    "account-1": {
      "window_bounds": {"x": 100, "y": 80, "w": 1280, "h": 720},
      "ocr_zones": {
        "coords": {"x": 1100, "y": 80, "w": 160, "h": 40},
        "chat": {"x": 40, "y": 520, "w": 520, "h": 180}
      }
    }
  },
  "ocr": {
    "lang": "fra",
    "min_confidence": 0.65,
    "preprocess": ["grayscale", "threshold"]
  }
}
```
