# tinyasr-fa — Live Side-by-Side Persian Speech Recognition Demo

Compare **our fine-tuned Persian `tinyasr-fa` (`fa-wh2_ties_l08_d00`, Wave H Orthogonal TIES Zapformer v10 INT4, 34.1 MiB)** directly against **upstream Telegram `fa.tzf`** side-by-side in real time — **100% inside your browser via WebAssembly**, with zero server calls and zero audio leaving your device.

- **PartAI/PSRB (`344` clips, no LM):** `25.01% → 18.88%` WER (`−24.5%` rel), `9.44% → 6.80%` CER (`DEL: 361 → 211`)
- **16-Accents H1 (`137` clips, no LM):** `40.61% → 34.28%` WER (`SUB: 3824 → 3150`, `DEL: 1308 → 1002`)

🔗 **Live Demo:** https://armin-git.github.io/tinyasr-fa-demo/

## Features
- **Simultaneous Dual-Worker WebAssembly Execution:** Both models run in parallel on separate browser threads via `tinyasr.wasm` (866 KB).
- **Live Microphone & Audio File Upload:** Test with your own voice or upload `.wav` / `.mp3` / `.ogg` / `.flac` recordings.
- **Instant Repeat Loads:** Models are cached locally in the browser Cache API after the first visit.

## License
Powered by [`dkaraush/tinyasr`](https://github.com/dkaraush/tinyasr) under `GPL-3.0-or-later`.
