# tinyasr-fa — Live Side-by-Side Persian Speech Recognition Demo

Compare **our fine-tuned Persian `tinyasr-fa` (`fa-wi_ties_l20_d15`, Wave I-lite Orthogonal TIES Zapformer v10 INT4, 34.1 MiB, NO LM)** directly against **upstream Telegram `fa.tzf`** side-by-side in real time — **100% inside your browser via WebAssembly**, with zero server calls and zero audio leaving your device.

- **FLEURS-fa (`871` clips, `beam=1`):** `12.09% → 10.83%` WER (`−10.4%` rel; beats `en-fa.tzf 11.02%`) at `36.3× RTFx`
- **PartAI/PSRB (`344` clips, `beam=4`):** `25.01% → 19.00%` WER (`−24.0%` rel), `9.44% → 6.76%` CER (all-time best!)
- **Perle-ai Code-Switch (`300` clips, `beam=4`):** `32.35% → 29.47%` WER (`CS-WER: 27.78%`, `SUB: 1284 → 1078`)
- **16-Accents H1 (`137` clips, `beam=4`):** `40.61% → 34.31%` WER (`SUB: 3824 → 3141`, `INS: 542`)

🔗 **Live Demo:** https://armin-git.github.io/tinyasr-fa-demo/

## Features
- **Simultaneous Dual-Worker WebAssembly Execution:** Both models run in parallel on separate browser threads via `tinyasr.wasm` (866 KB).
- **Live Microphone & Audio File Upload:** Test with your own voice or upload `.wav` / `.mp3` / `.ogg` / `.flac` recordings.
- **Instant Repeat Loads:** Models are cached locally in the browser Cache API after the first visit.

## License
Powered by [`dkaraush/tinyasr`](https://github.com/dkaraush/tinyasr) under `GPL-3.0-or-later`.
