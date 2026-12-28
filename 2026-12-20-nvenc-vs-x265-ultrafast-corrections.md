# NVENC vs x265 ultrafast: what I did, what got corrected

Question: can NVENC (RTX 2060) beat x265 ultrafast on speed and quality for 20MB Discord clips? Final answer yes, 2.3x faster, +3.3 VMAF. But the benchmark needed correcting several times, and most corrections weren't mine.

## Back and forth

First run wouldn't run at all. My bundled ffmpeg needed a newer driver than installed.

User:

> "I'd rather not upgrade driver if I don't have to."

So GPU encodes got a separate older ffmpeg build. User again:

> "Ok. But I want the cpu encodes to use system ffmpeg. It's only gpu encodes that need to use ffmpeg8 right?"
>
> "oh hardcode in the ffmpeg8 I don't need that to be an extra flag"

Then my 60fps-cap rows came out half size, ~10.3MB against a 20.4MB target. Those scores were invalid. Rate control was budgeting by the 120fps container timestamps. My first fix combined two flags ffmpeg rejects as contradictory.

Before rerunning, user stopped me:

> "yes, but also create a handoff to help me verify your script with another model because I don't need to be wasting time running benchmarks that are invalid or wrong"

That verification caught the contradictory flags, stale reference reuse, and blank scores recorded as completed rows.

My original flag set was generic "best quality NVENC" advice: spatial + temporal AQ together, multipass fullres, lookahead 32. Two other models researched it and corrected nearly all of it. AQ off, multipass off, lookahead 27 because 32 silently clipped, CBR for a hard size cap. My original row scored worst of the NVENC rows.

After results, user probed where the winning flags came from:

> "What is each"
>
> "Does this correspond to any AI's findings"
>
> "What about the rest of the flags, do they line up with the AI's findings or were they your original ones?"

Honest answer: most winning flags were the research corrections, not mine. `b_ref_mode each`, the eventual winner, was an untested gap the research flagged and local testing proved.

One caveat nearly buried: NVENC output ~20.5MB video-only against a 20.4MB cap that includes audio. Winning on quality while overshooting size isn't clean. Production bitrate needs ~5% cut, costing some of the lead.

Then user asked for the report itself:

> "Make a gist of this report in what you did and how it got corrected"

Lesson: benchmark harness correctness is the product. Verify flags against hardware-specific sources, verify the script, then spend the user's machine time.
