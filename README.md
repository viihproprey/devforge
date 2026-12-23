# DevForge — Developer Toolbox

A developer toolbox in **one HTML file**: 10 everyday tools, vanilla JavaScript, zero dependencies, no build step, no tracking. Everything runs locally in your browser, so it works offline and your tokens/data never leave your machine.

**Live demo:** open [`index.html`](index.html) in any browser (or via GitHub Pages).

## Tools

| Tool | What it does |
|---|---|
| **JSON Formatter & Validator** | Pretty-print, minify, sort keys; validation errors report exact line and column |
| **JWT Decoder** | Decodes header/payload, shows `exp`/`iat` and expiry state. Clearly states the signature is *not* verified |
| **Base64 / URL Codec** | UTF-8-safe Base64 and percent-encoding, both directions |
| **UUID Generator** | Cryptographically random v4 UUIDs (`crypto.randomUUID()` with fallback), bulk generation |
| **Hash Generator** | SHA-1/256/384/512 via WebCrypto |
| **Regex Tester** | Live match highlighting plus capture-group breakdown |
| **Cron Explainer** | Plain-English explanation of 5-field cron expressions (ranges, steps, lists, day-of-week/month names, standard DOM/DOW OR semantics) plus the next 5 run times |
| **Timestamp Converter** | Unix seconds/milliseconds ↔ local/UTC/ISO dates, relative “time ago”, live clock |
| **Color Converter** | HEX ↔ RGB ↔ HSL with live swatch |
| **Diff Checker** | LCS-based line diff with added/removed highlighting and counts |

Every tool has sample input preloaded and copy-to-clipboard where it makes sense.

## Why one file?

Dev tools like these usually mean pasting a JWT or a production JSON payload into some random website. DevForge is the opposite: a single file you can audit in minutes, save locally, and use offline. The interesting parts of the implementation:

- JSON error positions are converted from byte offset to line/column
- Base64 handles full UTF-8 (emoji included) via `TextEncoder`/`TextDecoder`, not the naive `btoa(string)` that throws on non-Latin1
- Cron parsing implements ranges, steps, lists and the classic “both day fields restricted = OR” rule, then computes real next-run times
- Diff uses a dynamic-programming LCS table with backtracking

## Stack

HTML · CSS · Vanilla JavaScript · WebCrypto · Clipboard API

---

Built by [Vinicius Ribeiro Siqueira](https://github.com/viihproprey) — programmer, TypeScript/React/Electron & Python, English C1.
