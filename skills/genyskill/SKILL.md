---
name: genyskill
description: Build or update a local automation tool for the game Dofus focused on questing, including OCR for map position and chat, mouse/keyboard input, JSON-based scripts, and a multi-account UI (up to 8 accounts). Use when designing the architecture, data formats, or implementation plan for such a local questing tool.
---

# Genyskill

## Overview
Design a local Dofus questing tool with OCR, input automation, JSON-driven scripts, and a multi-account UI (up to 8 accounts).

## Workflow
1. Clarify platform constraints (OS, resolution, windowed mode, multi-monitor, number of accounts) and verify the tool must remain local-only.
2. Propose the core architecture: window capture, OCR pipeline, input controller, script runner, and UI/dashboard.
3. Define JSON script schema and runtime behaviors (state, steps, guards, timeouts, retries).
4. Outline OCR targets and parsing rules for map position and chat.
5. Define UI layout for up to 8 accounts and required per-account metadata (window position, current quest step, status, errors).
6. Provide an implementation plan with milestones and risk notes.

## Core Capabilities
### 1) Window capture + OCR
- Capture each Dofus window independently.
- Crop regions of interest (map coordinates, chat area) before OCR.
- Use confidence thresholds and simple post-processing for coordinates/chat parsing.
- Reference: `references/ocr-input.md`.

### 2) Input automation
- Route mouse/keyboard events to a specific account/window.
- Keep input steps deterministic (click positions, waits, key sequences).
- Reference: `references/ocr-input.md`.

### 3) JSON script runner
- Execute quest steps defined as JSON actions.
- Support conditions based on OCR outputs and timeouts/retries.
- Reference: `references/json-scripting.md`.

### 4) Multi-account UI (up to 8)
- Provide a grid view with per-account details: window position, quest in progress, status, and last OCR.
- Reference: `references/ui-multi-account.md`.

## Resources
### references/
- `ocr-input.md`: OCR zones, preprocessing, and input routing guidelines.
- `json-scripting.md`: JSON schema and example quest scripts.
- `ui-multi-account.md`: UI layout and data model for 8 accounts.
