# DREAMR

AI-assisted audio mixing and mastering engine with upload, processing, playback preview, and downloadable output.

> Source code is private. This repo is a public technical showcase for hiring/portfolio review.

## What I Built

- React/Vite frontend for uploading tracks, watching processing progress, previewing audio, and downloading the mastered result.
- FastAPI backend for receiving audio files, running processing steps, and returning processed masters.
- Audio processing chain covering format handling, normalization, compression, limiting, and export.
- Support for common source formats such as MP3, WAV, FLAC, M4A, and OGG.
- Planned product direction for voice commands, genre detection, AI conversation, 3D visualization, and PWA-style usage.

## Technical Scope

- **Frontend:** React 18, Vite, Zustand
- **Backend:** FastAPI, Python
- **Audio DSP:** NumPy, SciPy, librosa, soundfile, pydub
- **Product flow:** upload, process, progress tracking, playback, download

## Engineering Notes

- Built as a productized workflow instead of a one-off audio script.
- Separates browser UX from the processing backend so heavier DSP work stays server-side.
- Uses practical mastering steps first, with AI-assisted features layered in as the product evolves.

