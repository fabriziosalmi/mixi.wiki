# FAQ

### Can I use MIXI at a paid gig?

Not under the shipped licence. PolyForm Noncommercial covers personal use, education, research, hobby projects and non-commercial performance. Anything commercial needs a separate licence from the author. See [Licence and contributing](Licence-And-Contributing).

### Is it open source?

Source-available rather than open source. You can read, run and modify it for noncommercial purposes. It does not meet the Open Source Definition because of the noncommercial restriction, which is also why GitHub shows no licence badge.

### Do I need to install anything?

No. It runs in the browser at [mixidaw.com/app](https://www.mixidaw.com/app/). There is also an Electron desktop app, which is the better choice for MIDI-heavy use and the only one with cross-machine sync.

### Why does it sound different on another machine?

Most likely you are on a different DSP path. The Rust and Wasm engine needs cross-origin isolation; without it MIXI uses the Web Audio fallback. Check `crossOriginIsolated` in the console. See [What your browser needs](Browser-Requirements).

### My MIDI controller is not detected

WebMIDI is Chromium only: it does not exist in Firefox or Safari. Use Chrome or Edge, or the desktop app, and serve over HTTPS since it needs a secure context.

### The visuals are plain

WebGPU is unavailable, so it fell back to Canvas 2D. Audio is unaffected. There is also an ESC kill-switch for the visual layer if you want the GPU quiet during a set.

### Can it clip the output?

The master bus ends with a brickwall limiter, threshold -0.5dB, ratio 20:1, 1ms attack, after a DC blocker and a -0.3dB headroom pad. The output should not exceed 0dBFS regardless of fader handling. If it sounds crushed, the gain upstream is too hot.

### What does the automixer actually do?

It watches phase, spectrum and headroom on a 50ms tick and applies corrections as **visible, non-destructive mutations**: you can see what it changed and undo it. It is an assistant, not an autopilot that hides its work. The [guide](https://github.com/fabriziosalmi/mixi/blob/main/docs/guide/ai-automixer.md) covers it properly.

### How good is the BPM detection?

It uses [open-bpm](https://github.com/fabriziosalmi/open-bpm), a seven-estimator architecture with metrical fusion for octave resolution, reported at 68.8% Acc1 on GiantSteps. That is a real number on a hard public benchmark, not a claim of perfection: expect to correct it on ambiguous material, which is normal for every beat tracker.

### Where are my recordings?

Recording writes through a ring buffer to disk with a fixed 1MB of RAM, with orphan recovery after a crash. Where File System Access is unavailable, it falls back to WebM in the browser.

### Do I need the Python sidecar?

No. It is optional and handles heavier offline analysis. If you run it, do not expose it without authentication: it downloads media from URLs on request.

### Does it send my audio anywhere?

The audio engine runs locally and needs no server. The sidecar, if you enable it, does reach the internet by design, and there is a [privacy note](https://github.com/fabriziosalmi/mixi/blob/main/PRIVACY.md) in the repository.

### Can I write my own skin?

Yes, in pure CSS. Seventeen ship with it.
