# Uday Pratap Singh

Independent video creator and open-source developer based in New Delhi, India.  
I build practical, offline-first software to solve real editing problems — comparing repeated takes, planning rough cuts, keeping subtitles in sync, and automating FFmpeg workflows.

## Editing workflow

```text
Recordings & script
  → TakeSift (compare takes, flag changed words)
  → Selected takes (cut-list v2 JSON)
  → CueFold (retime subtitles & review notes, check QA)
  → SRT / WebVTT / FFmpeg / Resolve marker EDL (beta)
```

## Open-source projects

### [TakeSift](https://github.com/Udaycreate/takesift) — `v0.3.1`
Match scripts to repeated takes across multiple recordings using timed captions (SRT/WebVTT). Flags changed numbers, negations, fillers, and false starts, supports safe batch relinking and export filename collision guards, and runs offline in the browser with zero dependencies.
- [Download latest `TakeSift.html`](https://github.com/Udaycreate/takesift/releases/latest/download/TakeSift.html) · [Try in your browser](https://udaycreate.github.io/takesift/#takesift)

### [CueFold](https://github.com/Udaycreate/cuefold) — `v0.3.0`
Retime video review notes and subtitles after cuts, TakeSift v2 multi-recording cut lists, and LosslessCut / FFmpeg keep-list CSVs. Includes WebVTT and SRT import/export, review markers mode, and non-blocking subtitle readability QA checks as both an offline browser app and a zero-dependency Node.js CLI.
- [Download latest `CueFold.html`](https://github.com/Udaycreate/cuefold/releases/latest/download/CueFold.html) · [Try in your browser](https://udaycreate.github.io/takesift/#cuefold)

Both tools process files strictly on your device — no accounts, servers, or uploads required. Try the fictional multi-source walkthrough directly in the [interactive browser demo](https://udaycreate.github.io/takesift/#takesift), or inspect the [TakeSift v2 sample](https://raw.githubusercontent.com/Udaycreate/cuefold/main/example-takes-v2.json) and [LosslessCut CSV sample](https://raw.githubusercontent.com/Udaycreate/cuefold/main/example-keep.csv).

## Upstream contributions

- **[mifi/lossless-cut#3423](https://github.com/mifi/lossless-cut/pull/3423)** *(open, awaiting review)* — Shift merged-segment chapters past lossless keyframe pre-roll and account for leading video packet offsets (related to [issue #2646](https://github.com/mifi/lossless-cut/issues/2646)).

## Focus areas

Video editing automation · Subtitle processing · Recording & take selection · Offline creator tools · FFmpeg workflows · Creative production systems
