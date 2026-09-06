# What your browser needs

MIXI degrades rather than refuses: almost everything has a fallback. Knowing which one you are on explains most "it sounds different on my laptop" questions.

## The feature ladder

| Feature | Needed for | Without it |
| --- | --- | --- |
| **Web Audio + AudioWorklet** | Everything | MIXI does not run. Any current browser has it |
| **SharedArrayBuffer**, which needs cross-origin isolation | The Rust and Wasm DSP engine | Falls back to hand-wired Web Audio nodes. Same signal chain in intent, different implementation |
| **Wasm SIMD** | DSP performance | Slower processing, more chance of audio dropouts under load |
| **WebGPU** | The 14-effect visual shader | Falls back to Canvas 2D. The audio is untouched |
| **WebMIDI** | Controllers, MIDI clock in and out | No hardware control. **Chromium only**: not Firefox, not Safari |
| **File System Access** | Smooth recording to disk | WebM fallback instead of the WAV ring-buffer path |
| **UDP sockets**, desktop only | MIXI Sync between machines | BroadcastChannel fallback, which syncs tabs on one machine rather than across the network |

## What that means per browser

- **Chrome or Edge on desktop**: everything, including MIDI. This is the target
- **Firefox**: audio and visuals fine, **no MIDI**. If your workflow is a controller, Firefox is not usable
- **Safari**: audio works. WebGPU is present in recent versions, MIDI is not. Cross-origin isolation is enforced strictly, so the Wasm path depends entirely on the headers being right
- **Mobile**: it runs, and the README has a section on the mobile layout. Expect the Canvas 2D visual path and no MIDI

## The one that catches people: cross-origin isolation

The Rust DSP engine passes parameters through a SharedArrayBuffer, and browsers only expose SharedArrayBuffer to a **cross-origin isolated** page. That requires two response headers:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

The project sets them for `vite dev` and `vite preview`, and the Electron app sets them too. **A static build served by a host that does not send them loses the Wasm path silently**: MIXI keeps working on the Web Audio fallback and nothing announces the change.

Check it in the browser console on the page:

```js
crossOriginIsolated   // must be true
```

`false` means you are on the fallback engine. See [Self-hosting](Self-Hosting) for how to fix it.

A side effect worth knowing: `require-corp` blocks cross-origin resources that do not opt in with CORP or CORS. If you self-host and embed something external, that something has to cooperate.

## Audio problems that are not MIXI

- **Bluetooth headphones** add latency that makes beatmatching by ear miserable. Wired for cueing
- **The browser needs a user gesture** before it starts audio. A silent first load is usually this
- **Other tabs** running audio or heavy work share the same machine, and an AudioWorklet that misses its deadline produces a click. Close them for a set
- **The output never clips.** A brickwall limiter at -0.5dB with a 1ms attack sits at the end of the master bus, so if it sounds squashed, the gain staging upstream is hot rather than the limiter being broken
