# tinyasr-fa — Live Side-by-Side Persian Speech Recognition Demo

Compare **our fine-tuned Persian `tinyasr-fa` (Wave B Zapformer v10 INT4, 34.2 MiB)** directly against **upstream Telegram `fa.tzf`** side-by-side in real time — **100% inside your browser via WebAssembly**, with zero server calls and zero audio leaving your device.

🔗 **Live Demo:** https://armin-git.github.io/tinyasr-fa-demo/

## Features
- **Simultaneous Dual-Worker WebAssembly Execution:** Both models run in parallel on separate browser threads via `tinyasr.wasm` (866 KB).
- **Live Microphone & Audio File Upload:** Test with your own voice or upload `.wav` / `.mp3` / `.ogg` / `.flac` recordings.
- **Instant Repeat Loads:** Models are cached locally in the browser Cache API after the first visit.

## License
Powered by [`dkaraush/tinyasr`](https://github.com/dkaraush/tinyasr) under `GPL-3.0-or-later`.
