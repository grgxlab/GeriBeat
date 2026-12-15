# Drum Lab

A minimal browser-based 16-step drum machine, exploring music technology, interaction design and real-time audio synthesis.

## Run
Open `index.html` in a modern browser, or serve this directory with `python3 -m http.server 8000` and visit `http://localhost:8000`. Press Play to unlock browser audio. No dependencies or build step.

## Features
- Five synthesized voices: kick, snare, hi-hat, clap, percussion
- 16 editable steps, 40–240 BPM, transport, per-voice and master gain
- Voice audition, demo pattern, clear, local pattern persistence
- Audio-clock lookahead scheduling and visual playhead

## Architecture
HTML/CSS interface; vanilla JavaScript; Web Audio API oscillators, filtered noise, amplitude envelopes and master compressor. The audio clock schedules sixteenth notes independently of the visual refresh loop. Sounds are generated locally, with no samples or network requests.

## Deployment
Publish the three web files at a static web root, or enable GitHub Pages from the repository's main branch/root. No backend or database required. On an existing server, use a separate directory or subdomain; HTTPS is recommended. Do not overwrite an existing site's files.

## Status
Version 0.1 prototype. No MIDI, export, swing, AI generation, or multi-pattern arrangement yet. Browser/device audio latency varies; background tabs may throttle scheduling. Test playback on your target browser before publishing.
