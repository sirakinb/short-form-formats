# Clip cleanup (someone else's video)

**What it is:** a fast fix of a finished selfie video someone sends you (a client, a community member, a testimonial): louder, stumbles removed at the timestamps they list, jump cuts smoothed, colour graded, tool intros stripped. Keep their look; don't restyle it.

**Built with:** ffmpeg. A cut-list script that writes the filter with 8 ms audio fades on each seam and an optional punch-in on alternate segments is in [reel-formats/templates/quick-cleanup](https://github.com/sirakinb/reel-formats/tree/main/templates/quick-cleanup).

## Steps
1. **Transcribe** with word times, then re-transcribe each listed spot with a larger model (`medium.en`, `condition_on_previous_text=False`); it keeps the "um"s and restarts the small model hides.
2. **Find exact boundaries** from a 10 ms loudness envelope, not Whisper's times. Cut in dips at least 20 dB below speech.
3. **Look for jump cuts already in the source** (`select='gt(scene,0.08)'`). A "rough spot" the sender points at is often their own earlier cut.
4. **Cut and level:** two-pass `loudnorm` to I=-14, TP=-1.5, and `highpass=f=70` for phone audio.
5. **Smooth the jumps:** scale alternate segments up about 8% so each cut reads as a camera change.
6. **Verify every seam:** re-transcribe 8 s around each cut; no missing or doubled words. Don't use an `initial_prompt` for this; it makes Whisper hallucinate the prompt.
7. **Strip tool intros and outros** with `blackdetect`, and trim video and audio separately so lip sync stays exact.
8. **Grade:** try three grades on one still and compare face crops side by side. Send a before/after still with the video.

## Lessons
- Don't cut beyond the sender's list without asking. Name a repeated phrase you left in and ask about it.
- Send a 720p copy for phone review.
