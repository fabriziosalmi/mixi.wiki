# MIXI Wiki

A dual-deck DJ engine and step sequencer that runs in a browser: Rust and Wasm DSP in an AudioWorklet, WebGPU visuals, MIDI, and a headphone cue bus. It also packages as an Electron desktop app.

[Launch it](https://www.mixidaw.com/app/) · [Documentation site](https://www.mixidaw.com/) · [Guide](https://github.com/fabriziosalmi/mixi/tree/main/docs/guide)

The documentation site covers the instrument: getting started, the mixer, the groovebox, TurboBass, the automixer, the Web Audio internals, and the architecture, in a lot of languages. This wiki covers the three things around it that are easy to get wrong.

## Pages

- **[Licence and contributing](Licence-And-Contributing)**: MIXI is **not** open source in the usual sense, and GitHub does not show you that. Read this before using it at a paid gig or sending a pull request
- **[What your browser needs](Browser-Requirements)**: which features are required, which are optional, and exactly what you lose when one is missing
- **[Self-hosting](Self-Hosting)**: the header configuration that decides whether you get the Rust DSP engine or the fallback
- **[FAQ](FAQ)**

## The two headlines

**The licence is PolyForm Noncommercial 1.0.0.** Free for personal use, education, research, hobby projects and non-commercial performance. **Commercial use needs a separate licence.** GitHub reports the repository as `NOASSERTION` and shows no licence badge, so nobody sees this unless they open the file.

**Cross-origin isolation decides your audio path.** SharedArrayBuffer needs `Cross-Origin-Opener-Policy` and `Cross-Origin-Embedder-Policy` headers. Without them the Rust and Wasm DSP engine cannot run and MIXI falls back to hand-wired Web Audio nodes. It still works; it is not the same engine. See [Self-hosting](Self-Hosting).
