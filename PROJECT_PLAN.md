# Meow AI – Project Plan

## Goal

Build a local-first desktop prototype that listens to human speech, interprets intent and tone, and answers only with expressive cat meows.

The first version targets desktop with Tauri, Svelte/TypeScript, and Rust. Android support may be explored later.

## Core Idea

The app should not generate normal speech. It should convert text, tone, and later voice features into a structured `MeowPlan`. The Rust backend then turns this plan into meow playback using a sample bank.

Initial MVP pipeline:

```text
manual text input
→ mocked or local LLM planner
→ MeowPlan JSON
→ sample-based meow playback
```

Later pipeline:

```text
microphone input
→ speech-to-text
→ voice/audio features
→ local LLM planner
→ MeowPlan JSON
→ sample-based meow playback
```

## Technology

Frontend:

- Tauri v2
- Svelte
- TypeScript
- Web microphone APIs for the desktop prototype

Backend:

- Rust
- Tauri commands/events
- Sample playback
- Later: audio feature extraction and model runner integration

AI:

- Start with mocked responses or an OpenAI-compatible local endpoint
- Target model: Qwen3.5-2B or Qwen3 1.7B/4B, quantized if needed
- The model must return strict JSON only

## MVP Scope

The first MVP does not need microphone input, speech-to-text, Android support, or real cat samples.

Required MVP features:

- A text input field for a simulated transcript
- A button to create a `MeowPlan`
- Display of the generated JSON
- A button to play a meow sample
- A small sample bank with placeholder `.wav` files
- Rust-side playback command
- Strong typing for `MeowPlan`

## Non-Goals for the MVP

- No real-time conversation loop
- No voice cloning
- No generative audio model
- No fine-tuning
- No Android build
- No advanced audio DSP
- No speech-to-text
- No dependency on cloud APIs

## Design Principle

The project should stay modular. The UI, planner, model runner, microphone input, speech-to-text, and meow playback should be replaceable independently.
