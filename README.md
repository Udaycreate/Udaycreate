# Uday Pratap Singh

Independent video creator and open-source developer based in New Delhi, India.  
I build practical, offline-first software to solve real editing problems — comparing repeated takes, planning rough cuts, keeping subtitles in sync, and checking audio quality with FFmpeg.

## Editing workflow

```text
Recordings & script
  → TakeSift (compare takes, flag changed words)
  → Selected takes (cut-list v2 JSON)
  → CueFold (retime subtitles & review notes, check QA)
  → SRT / WebVTT / FFmpeg / Resolve marker EDL

Rendered audio / video (single or folder batch)
  → MixLog (LUFS, true peak, clipping, near-silence, keep-list CSV, loudnorm plan)
  → LosslessCut / CueFold / FFmpeg pass-2 / Markdown table / CSV / SRT / WebVTT
```

## Open-source projects

### [TakeSift](https://github.com/Udaycreate/takesift) — `v0.4.0`
Match scripts to repeated takes across multiple recordings using timed captions (SRT/WebVTT). Flags changed numbers, negations, fillers, and false starts, supports safe batch relinking, export filename collision guards, and Resolve 21.2-verified FCPXML 1.9 `<media-rep>` export — all offline in the browser with zero dependencies. Includes an optional `faster-whisper` CLI companion (`tools/transcribe_local.py`) to generate matching local SRT/WebVTT sidecars from raw recordings.
- [Download latest `TakeSift.html`](https://github.com/Udaycreate/takesift/releases/latest/download/TakeSift.html) · [Try in your browser](https://udaycreate.github.io/takesift/#takesift)

### [CueFold](https://github.com/Udaycreate/cuefold) — `v0.3.1`
Retime video review notes and subtitles after cuts, TakeSift v2 multi-recording cut lists, and LosslessCut / FFmpeg keep-list CSVs. Includes WebVTT and SRT import/export, Resolve 21.2-verified marker EDL, and grapheme-aware subtitle readability QA checks (Hindi/Devanagari & English) as both an offline browser app and a zero-dependency Node.js CLI.
- [Download latest `CueFold.html`](https://github.com/Udaycreate/cuefold/releases/latest/download/CueFold.html) · [Try in your browser](https://udaycreate.github.io/takesift/#cuefold)

### [MixLog](https://github.com/Udaycreate/mixlog) — `v0.3.0`
Fast, model-free mixed-audio measurement and batch render QC CLI powered by FFmpeg and FFprobe with zero Python dependencies. Scans single files or recursive folders, profiles 100 ms RMS/peak levels, detects clipping and near-silence spans, measures EBU R128 loudness (`LUFS` / `LRA` / `dBTP`), generates LosslessCut/CueFold keep-list CSVs and safe two-pass FFmpeg `loudnorm` commands, records SHA-256 provenance, and exports JSON, CSV/Markdown comparison tables, SRT, WebVTT, Audacity labels, or CueFold `cuefold/1` marker JSON.
- [Source & usage](https://github.com/Udaycreate/mixlog) · [Release `v0.3.0`](https://github.com/Udaycreate/mixlog/releases/tag/v0.3.0)

All three tools run strictly on your device — no accounts, servers, or uploads required. Try the fictional multi-source walkthrough in the [interactive browser demo](https://udaycreate.github.io/takesift/#takesift), or inspect the [TakeSift v2 sample](https://raw.githubusercontent.com/Udaycreate/cuefold/main/example-takes-v2.json) and [LosslessCut CSV sample](https://raw.githubusercontent.com/Udaycreate/cuefold/main/example-keep.csv).

## Upstream contributions

- **[mifi/lossless-cut#3423](https://github.com/mifi/lossless-cut/pull/3423)** *(open, awaiting review)* — Shift merged-segment chapters past lossless keyframe pre-roll and account for leading video packet offsets (related to [issue #2646](https://github.com/mifi/lossless-cut/issues/2646)).

## Focus areas

Video editing automation · Subtitle processing · Recording & take selection · Audio QC · Offline creator tools · FFmpeg workflows · Creative production systems
