# DREAMR

AI-assisted audio mixing and mastering engine for artists who want a faster way to upload, shape, preview, and export a polished track without living inside a full DAW.

> Source code is private. This repo is a public technical showcase for hiring/portfolio review.

## What I Built

- Built a React/Vite audio product with two core workflows: **Master Mode** for single-track mastering and **Mix Mode** for multi-track mixing.
- Implemented drag-and-drop audio upload for common formats including MP3, WAV, FLAC, M4A, and OGG.
- Built a FastAPI backend that accepts uploads, creates processing jobs, tracks job status, streams processed audio back to the browser, and returns downloadable WAV masters.
- Wrote a Python DSP pipeline using NumPy/SciPy/librosa/soundfile/pydub for normalization, compression, makeup gain, limiting, EQ-style parameter application, and reprocessing.
- Added progress/state tracking so the UI can show upload, processing, current stage, completion, playback, and download states.
- Built browser-side audio tooling with Web Audio API concepts: audio context, analyser nodes, gain/pan state, per-track effect chains, waveform/progress visualization, and a 3D audio-reactive scene using Three.js/react-three.
- Added project persistence and export/import logic so mix sessions and master results can survive refreshes instead of acting like one-off uploads.
- Added voice/text command endpoints and intent-mapping logic so user language like “make the vocals clearer” can map into structured mix/master parameters.
- Designed deployment for Render with separate backend API and static frontend services, persistent upload storage, and environment-based provider configuration.

## Product Surface

- **Master Mode:** upload one finished or rough track, process it server-side, preview in the browser, then download a `*_DREAMR.wav` master.
- **Mix Mode:** load multiple tracks, adjust per-track volume/pan, add or modify effects, save project state, and use AI-style commands against the full track/effect context.
- **Command Layer:** text and voice command routes translate natural-language requests into DSP or mix actions.
- **Visual Layer:** waveform playback, progress UI, processing overlays, and a Three.js audio sphere/visualizer surface.

## Technical Scope

- **Frontend:** React 18, Vite 5, Zustand, Three.js, `@react-three/fiber`, `@react-three/drei`
- **Backend:** Python, FastAPI, Uvicorn, async upload handling, background processing jobs, CORS, health/root routes
- **Audio/DSP:** NumPy, SciPy, librosa, soundfile, pydub, Web Audio API, analyser nodes, gain/pan/effect state
- **AI/commands:** voice command route, text command route, mix-command route, transcription hook, LLM intent mapper, keyword fallback logic
- **State:** Zustand stores, local project storage, saved master state, exportable project data
- **Deployment:** Render `render.yaml`, Python API service, static frontend service, persistent disk for audio uploads

## Backend API Shape

- `GET /health` for service health.
- `POST /api/audio/upload` to create an audio processing job.
- `GET /api/audio/status/{job_id}` to poll processing status and progress.
- `GET /api/audio/stream/{job_id}` for in-browser playback.
- `GET /api/audio/download/{job_id}` to download the processed master.
- `POST /api/audio/reprocess` to rerun a job with AI/generated parameter changes.
- `POST /api/voice/command`, `POST /api/voice/text-command`, and `POST /api/voice/mix-command` for voice/text-driven control.

## Engineering Notes

- Kept the heavy DSP work server-side while using the browser for fast interaction, visualization, and session state.
- Split the product into clear layers: upload/job API, DSP pipeline, command/intent mapping, audio UI state, and visual playback.
- Built the command system to return structured parameters/actions instead of letting the model directly mutate runtime state.
- Started with practical mastering primitives that work reliably, then layered in AI routing, mix context, and more advanced interaction.

## Why It Matters

DREAMR shows the intersection of frontend product design, backend media processing, AI command parsing, and real-time audio UX. It is not just a wrapper around an AI API; it has its own DSP path, state model, upload/download workflow, and audio-specific interface.
