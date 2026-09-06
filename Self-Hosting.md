# Self-hosting

MIXI builds to a static site. Serving it correctly is mostly one decision about headers.

## Build

```bash
npm install
npm run build
```

Output is a static `dist/`. It needs no server of its own.

## The headers that matter

To get the Rust and Wasm DSP engine, the page has to be **cross-origin isolated**, which means your host must send:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

The Vite dev and preview servers set these ([`vite.config.ts`](https://github.com/fabriziosalmi/mixi/blob/main/vite.config.ts)), so **it works locally and quietly degrades in production** if you forget them. That is the failure mode to plan for: nothing errors, the audio path simply changes.

Nginx:

```nginx
add_header Cross-Origin-Opener-Policy   same-origin   always;
add_header Cross-Origin-Embedder-Policy require-corp  always;
```

Caddy:

```
header {
    Cross-Origin-Opener-Policy   same-origin
    Cross-Origin-Embedder-Policy require-corp
}
```

Netlify, in `public/_headers`:

```
/*
  Cross-Origin-Opener-Policy: same-origin
  Cross-Origin-Embedder-Policy: require-corp
```

Verify with `crossOriginIsolated` in the console. `true` means the Wasm engine is available.

**GitHub Pages cannot send custom headers**, so a Pages deployment always runs the Web Audio fallback. That is a fine way to publish a demo and the wrong way to host the engine.

## The Docker image

The [`Dockerfile`](https://github.com/fabriziosalmi/mixi/blob/main/Dockerfile) builds the frontend, including the Rust and Wasm toolchain, then serves it from the Python API container with Uvicorn on port 8000, together with the optional sidecar.

Note that it is the sidecar's server doing the serving, so the cross-origin isolation headers are its responsibility. If you deploy this image and want the Wasm path, confirm those two headers on the response, and add them at the reverse proxy if they are not there.

## The desktop app

Electron packages for macOS, Windows and Linux, and sets the isolation headers itself, so the desktop build sidesteps the whole question. It is also the only path with real UDP for MIXI Sync across machines: in the browser, sync falls back to BroadcastChannel, which is one machine only.

The README offers a one-line installer:

```bash
curl -sL https://raw.githubusercontent.com/fabriziosalmi/mixi/main/install.sh | bash
```

That pipes a remote script into your shell. It is convenient and it is the pattern worth being deliberate about: read [`install.sh`](https://github.com/fabriziosalmi/mixi/blob/main/install.sh) first, or download the release and install it by hand.

## The optional Python sidecar

Heavier offline analysis, plus `yt-dlp` with ffmpeg in the image. Two things follow. It is optional, so MIXI is fully usable without it. And it fetches from the internet on request, so if you expose it, put it behind authentication: an open endpoint that downloads arbitrary URLs is a service you are running for other people.

## A sensible deployment

1. `npm run build`
2. Serve `dist/` from a host you control, with both isolation headers
3. Confirm `crossOriginIsolated === true` in the console
4. Serve over HTTPS: WebMIDI and several other APIs require a secure context
5. Add the sidecar only if you need it, and never expose it unauthenticated
