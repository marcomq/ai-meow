# Agent Instructions

## Working Style

Work in small, reviewable steps. Do not implement multiple project phases at once.

For non-trivial changes:

1. Inspect the existing files first.
2. Explain the intended solution shape before changing code.
3. Mention the files that will likely change.
4. Implement only the requested step.
5. Run relevant checks if available.
6. Summarize the final diff.

Avoid speculative features. Do not add Android support, speech-to-text, model serving, advanced DSP, fine-tuning, or voice cloning unless explicitly requested.

## Project Architecture

This project is a local-first Tauri app.

The frontend should use Svelte and TypeScript.

The backend should use Rust and Tauri commands/events.

The first MVP is text-to-meow:

```text
manual text input
→ MeowPlan JSON
→ Rust sample playback
```

Keep these concerns separate:

- UI components
- MeowPlan types and validation
- Model/planner integration
- Sample bank
- Playback
- Microphone input
- Speech-to-text
- Audio feature extraction

## Implementation Rules

Prefer simple, explicit code.

Use strict TypeScript types for shared data structures.

Do not add large dependencies without explaining why.

Do not introduce cloud-only APIs.

Do not hardcode user-specific absolute paths.

Do not make the LLM produce natural-language answers. The planner must return JSON only.

## Current Priority

Build the desktop MVP first. Android is a later experiment.
