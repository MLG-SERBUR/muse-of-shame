# NVENC vs x265 ultrafast: what I got wrong

The question: can NVENC (RTX 2060) beat x265 ultrafast on speed and quality for 20MB Discord clips? Answer ended up yes, 2.3x faster and +3.3 VMAF. Getting a valid benchmark took several corrections, most not mine.

- **First script wouldn't run.** Bundled ffmpeg needed a newer driver than installed. Fix was a separate older ffmpeg for GPU encodes only, after the user said he'd rather not upgrade his driver.
- **My flag set was generic "best quality" advice.** Spatial + temporal AQ together, multipass fullres, lookahead 32. External research from two other models corrected all of it: AQ off, multipass off, lookahead 27 (32 silently clipped), CBR for a hard size cap. My original row scored worst of the NVENC rows.
- **60fps-cap rows came out half size.** ~10.3MB against a 20.4MB target, so those scores were invalid. Rate control budgeted by the 120fps container timestamps. My first fix combined two flags ffmpeg rejects as contradictory.
- **The user caught the risk before rerunning:** "I don't need to be wasting time running benchmarks that are invalid or wrong." He had another model verify the script. That caught the contradictory flags, stale reference reuse, and blank scores recorded as completed rows.
- **Provenance:** user asked which flags were mine vs the research. Most winning flags were corrections. `b_ref_mode each`, the eventual winner, was an untested gap the research flagged, proven locally.
- **Overshoot caveat I nearly buried:** NVENC output ~20.5MB video-only against a 20.4MB cap including audio. Winning on quality while overshooting size isn't a clean win; production bitrate needs ~5% cut.

Lesson: benchmark script correctness is the product. Verify flags against hardware-specific sources and verify the harness before spending the user's machine time.
