# tinyasr-fa — Live Side-by-Side Persian Speech Recognition Demo

Compare **our fine-tuned Persian `tinyasr-fa` (`fa-wm_ties_lw20_l18_d00`, Wave M 3-Donor Tiered TIES `L1+L2+M1`, Zapformer v10 INT4, 34.1 MiB)** directly against **upstream Telegram `fa.tzf`** side-by-side in real time — **100% inside your browser via WebAssembly**, with zero server calls and zero audio leaving your device.

- **FLEURS-fa (`871` clips, `beam=1`, NO LM):** `12.09% → 10.63%` WER (**`3.90%` CER** — ALL-TIME RECORD, first sub-4%!; beats `en-fa.tzf 11.02%`) at `28.6× RTFx`
- **PartAI/PSRB (`344` clips, `beam=4`, `+bourse_v2`):** `25.01% → 18.69%` WER (`−25.3%` rel), `SUB=941`, `INS=174` at `28.7× RTFx`
- **16-Accents H1 (`137` clips, `beam=4`, NO LM):** `40.61% → 34.26%` WER (**`SUB=3013` all-time low!**) at `30.7× RTFx`
- **Blind Bourse 140 (`+bourse_v2+snap3`):** Clean **`8.40%` WER / `1.96%` CER (`Ticker EM=79.5%`)**, Tel8k G.711 **`8.60%` WER / `2.03%` CER (`Ticker EM=77.9%`)** (`Intent=100%`, `Unit=100%`)

🔗 **Live Demo:** https://armin-git.github.io/tinyasr-fa-demo/

## Features
- **Simultaneous Dual-Worker WebAssembly Execution:** Both models run in parallel on separate browser threads via `tinyasr.wasm` (866 KB).
- **Live Microphone & Audio File Upload:** Test with your own voice or upload `.wav` / `.mp3` / `.ogg` / `.flac` recordings.
- **Instant Repeat Loads:** Models are cached locally in the browser Cache API after the first visit.

## License
Powered by [`dkaraush/tinyasr`](https://github.com/dkaraush/tinyasr) under `GPL-3.0-or-later`.
