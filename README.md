# tinyasr-fa — Live Side-by-Side Persian Speech Recognition Demo

Compare **our fine-tuned Persian `tinyasr-fa` (`fa-wl_ties_l16_b25`, Wave L Tiered TIES + blank-bias `-0.25`, Zapformer v10 INT4, 34.1 MiB)** directly against **upstream Telegram `fa.tzf`** side-by-side in real time — **100% inside your browser via WebAssembly**, with zero server calls and zero audio leaving your device.

- **FLEURS-fa (`871` clips, `beam=1`, NO LM):** `12.09% → 10.81%` WER (`4.01%` CER — all-time record!; beats `en-fa.tzf 11.02%`)
- **PartAI/PSRB (`344` clips, `beam=4`, `+bourse_v2`):** `25.01% → 18.71%` WER (`−25.2%` rel), `9.44% → 6.78%` CER, `DEL=205`
- **16-Accents H1 (`137` clips, `beam=4`, NO LM):** `40.61% → 34.25%` WER (`15.14%` CER, `DEL=1123`)
- **Blind Bourse 140 (`+bourse_v2+snap3`):** Clean **`8.53%` WER / `1.99%` CER**, Tel8k G.711 **`8.86%` WER / `2.08%` CER** (`Intent=100%`, `Unit=100%`)
- **Perle-ai Code-Switch (`300` clips, `beam=1`, NO LM):** `32.35% → 29.51%` WER (`CS-WER: 27.82%`)

🔗 **Live Demo:** https://armin-git.github.io/tinyasr-fa-demo/

## Features
- **Simultaneous Dual-Worker WebAssembly Execution:** Both models run in parallel on separate browser threads via `tinyasr.wasm` (866 KB).
- **Live Microphone & Audio File Upload:** Test with your own voice or upload `.wav` / `.mp3` / `.ogg` / `.flac` recordings.
- **Instant Repeat Loads:** Models are cached locally in the browser Cache API after the first visit.

## License
Powered by [`dkaraush/tinyasr`](https://github.com/dkaraush/tinyasr) under `GPL-3.0-or-later`.
