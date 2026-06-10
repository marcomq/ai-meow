# Meow AI Planning Kit

This is a planning and Codex handoff kit for a local-first Meow AI prototype.

The project goal is to build a Tauri desktop app that listens to human input, interprets intent and tone, and answers only with expressive cat meows.

Start with desktop. Android can be explored later. If Tauri mobile audio becomes too fragile, keep the Rust core and replace only the shell with native Android/Kotlin.

Recommended first implementation order:

1. Create a Tauri v2 + Svelte + TypeScript desktop app.
2. Build a text-to-meow MVP with mocked planning.
3. Add strict `MeowPlan` types and validation.
4. Add Rust-side sample playback.
5. Add local model integration.
6. Add microphone recording.
7. Add speech-to-text and audio features.
8. Add a personal cat sample bank.
9. Try Android.

Important MVP rule: do not start with speech-to-text, Android, voice cloning, or generative audio. First make the loop feel good: text → meow plan → meow playback.
