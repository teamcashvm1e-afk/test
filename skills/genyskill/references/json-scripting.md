# JSON Script Schema

## Goals
- Define quest automation steps as JSON.
- Allow conditional logic using OCR outputs.
- Keep actions deterministic and account-scoped.

## Core Concepts
- **script**: a list of steps executed in order.
- **step**: an action or condition with optional retries and timeouts.
- **context**: shared state (last coordinates, last chat line, per-account flags).

## Minimal Schema
```json
{
  "name": "Quest: Example",
  "account_id": "account-1",
  "globals": {
    "retry_delay_ms": 800
  },
  "steps": [
    {
      "id": "read-coords",
      "type": "ocr",
      "target": "coords",
      "store_as": "coords",
      "timeout_ms": 3000
    },
    {
      "id": "check-position",
      "type": "condition",
      "expression": "coords == '-12,34'",
      "on_true": "click-npc",
      "on_false": "move-left"
    },
    {
      "id": "move-left",
      "type": "input",
      "actions": [
        {"kind": "key", "key": "left", "duration_ms": 250}
      ],
      "retry": 3
    },
    {
      "id": "click-npc",
      "type": "input",
      "actions": [
        {"kind": "click", "x": 640, "y": 360}
      ]
    },
    {
      "id": "wait-chat",
      "type": "ocr",
      "target": "chat",
      "store_as": "chat",
      "timeout_ms": 3000
    }
  ]
}
```

## Step Types
- `ocr`: capture and parse OCR target (`coords` or `chat`).
- `input`: click/keyboard actions routed to the account window.
- `condition`: evaluate expression against context (e.g., coords, chat).
- `wait`: sleep for `duration_ms`.

## Input Actions
```json
{
  "type": "input",
  "actions": [
    {"kind": "click", "x": 100, "y": 200},
    {"kind": "double_click", "x": 200, "y": 300},
    {"kind": "key", "key": "enter", "duration_ms": 80},
    {"kind": "text", "value": "/travel 12,34"}
  ]
}
```

## Conditions
- Use simple expression grammar (e.g., `coords == '-12,34'`, `chat contains 'ok'`).
- Always define both `on_true` and `on_false` branches.
