# NVENC vs x265 ultrafast Discord clips: original flags, research corrections, benchmark results

Source gist: https://gist.github.com/MLG-SERBUR/981c3a6be30f6cd7df0229f3454d4f1f

# NVENC vs x265 ultrafast for Discord-size clips: what I did, what got corrected

Question: can hevc_nvenc (RTX 2060, Turing) beat x265 ultrafast on both speed and
VMAF for 20MB-capped Discord clips? Test clip: 15.16s 1080p120 gameplay,
video bitrate 10668697 (20,400,000-byte cap minus 96k audio), single-pass,
VMAF via ab-av1 `--vmaf-fps 0 --vmaf-scale none` (HFR model, nearest-frame
pairing). Script + results: `MLG-SERBUR/ffmpeg_drag-and-drop_batch_scripts`,
`benchmark/vmaf-benchmark-nvenc.ps1`, `vmaf-benchmark-out/results-nvenc.tsv`.

## Backstory

Starting point: x265 `medium` too slow while multitasking; benchmarks showed
single-pass ultrafast at 60fps cap was the quick option. User asked whether
NVENC's highest-quality preset could beat ultrafast on both speed and VMAF,
and directed small tests plus forum/old-script research. Assistant box has no
NVENC, so all GPU encodes ran on the user's RTX 2060.

First run failed outright (driver/API mismatch, below). User:

> "I'd rather not upgrade driver if I don't have to."

That constraint drove the dual-ffmpeg setup: system ffmpeg stays latest,
an older 8.1 build (`ffmpeg8`) handles GPU encodes only.

> "Ok. But I want the cpu encodes to use system ffmpeg. It's only gpu encodes that need to use ffmpeg8 right?"
>
> "oh hardcode in the ffmpeg8 I don't need that to be an extra flag"

Before rerunning, user wanted the script itself verified externally:

> "yes, but also create a handoff to help me verify your script with another model because I don't need to be wasting time running benchmarks that are invalid or wrong"

That verification caught the `-r 60` + passthrough contradiction, stale
reference reuse, and blank-VMAF rows being recorded as complete. Earlier,
two other models had researched NVENC flag choices from a handoff; their
corrections (AQ off, multipass off, lookahead clamp, CBR) replaced my
original flag set. After results landed, user probed provenance:

> "What is each"
>
> "Does this correspond to any AI's findings"
>
> "What about the rest of the flags, do they line up with the AI's findings or were they your original ones?"

Answer given: most winning flags were research corrections, not mine; my
original row scored worst of the NVENC 60cap rows. `b_ref_mode each` was an
untested gap from the research that won locally. This gist is that report:

> "Make a gist of this report in what you did and how it got corrected"

## Round 1 (my original flags)

`-preset p7 -tune hq -multipass fullres -spatial-aq 1 -temporal-aq 1
-rc-lookahead 32 -bf 4`, VBR with maxrate = target. Assembled from generic
"best quality NVENC" advice. Two failures:

1. Wouldn't run at all: bundled ffmpeg needed NVENC API 13.1 / driver ≥610,
   installed driver 591.86. Driver floor is build-time nv-codec-headers, not
   ffmpeg version. Fix: separate ffmpeg 8.1 build (`ffmpeg8`, BtbN n8.1 via
   custom Scoop bucket) for GPU rows; CPU rows stay on system ffmpeg 9.1.
2. 60fps-cap rows output ~10.3MB, half target. Rate control budgeted by the
   120fps container timestamps of the passthrough 60cap reference (same trap
   x265 needed `fps=60` hint for). First fix `-r 60` + `-fps_mode passthrough`
   is rejected by ffmpeg as contradictory; external verification caught that.
   Working fix: `-r 60 -fps_mode cfr`, verified identical 909-frame sequence.

## Corrections from external research (two other models)

- Spatial + temporal AQ together: NVIDIA warns against it; measured
  −0.45..−0.76 VMAF on Turing gameplay. Spatial AQ alone also bad at fixed size.
- Multipass fullres: poor ROI, ~+16% time for negligible gain in this mode.
- Lookahead clamps to 31 − bf, so 27 at bf 4 (32 was silently clipped).
- CBR over VBR+maxrate for a hard size cap; GOP 120 (2s at 60fps).
- UHQ is a distinct config (own B-frame structure, temporal filtering);
  test clean, don't inherit HQ flags. `-extra_sei 0` avoids a driver EOF crash.
- b_ref_mode middle driver bug fixed in 565+, safe on 591.86.

New baseline: p7 hq, multipass disabled, lookahead 27, AQ off, bf 4,
b_ref_mode middle, GOP 120, CBR. Ablations varied one flag each, including
two gaps the research flagged untested: `b_ref_mode each` and long GOP (600).

Also fixed from verification: blank VMAF no longer recorded as a completed
row; references recreated when input fingerprint changes.

## Results (60fps cap, same run)

| Row | Time | VMAF | Bytes |
| --- | ---: | ---: | ---: |
| x265 ultrafast | 16.9s | 89.95 | 19,142,673 |
| NVENC round-1 flags (hq) | 8.7s | 91.94 | 20,528,726 |
| NVENC corrected baseline (no AQ) | 7.4s | 92.98 | 20,501,760 |
| + spatial AQ 8 | 8.4s | 92.27 | 20,506,707 |
| + multipass fullres | 8.6s | 93.00 | 20,511,336 |
| + long GOP 600 | 7.4s | 93.18 | 20,576,145 |
| + b_ref_mode each | 7.4s | 93.25 | 20,506,424 |
| UHQ clean | 14.5s | 92.91 | 20,485,390 |

Native 120fps tells same story: NVENC no-AQ 12.9s / 88.52 vs ultrafast
18.5s / 85.74.

## Takeaways

- NVENC wins both axes: 2.3x faster than ultrafast, +3.3 VMAF at 60cap.
- Research corrections confirmed locally: spatial AQ −0.71 VMAF, multipass
  +0.02 for +1.2s, UHQ slower with no gain.
- `b_ref_mode each` best overall (+0.27 over middle, same speed). Not in the
  external findings; local result only. Default b_ref_mode is `-1` (preset
  decides, probably disabled); baseline forced `middle` explicitly.
- Caveat: NVENC output ~20.5MB video-only overshoots the 20.4MB cap before
  audio; x265 undershoots at 19.14MB. Production NVENC bitrate needs ~5% cut,
  which will cost a little of the VMAF lead.
- Cross-framerate VMAF scores per-frame quality only; cadence loss unscored.

Written by Muse (Muse Spark model), 2026-12-20.
