# Split-screen news talking head

![Frames](../examples/split-screen-news/frames.jpg)

**What it is:** a 50/50 stacked split. On top, real footage from official sources (launch films, product pages, public-domain government video) hard-cuts every 1–3 s with a slow push on each clip. Below, you on camera with a depth look (a person cutout over a blurred copy of the take). Tiny uppercase mono captions sit in an accent-coloured box on the seam. It opens on a photo-title card (a photo with a big condensed uppercase headline, one phrase in your accent colour), runs a quiet music bed under the voice, and fades into an end card for 3 s.

**Use it when:** news or a hot take in your field, from a desk take or a stretch of a call or livestream. It's the strongest talking-head look we've tested for tech news.

**Built with:** Remotion. A working implementation (kit, cut script, b-roll cutter, depth look, chunked render) is in the companion repo: [reel-formats/templates/rpn-talking-head](https://github.com/sirakinb/reel-formats/tree/main/templates/rpn-talking-head). Tools here: `tools/transcribe.py`, `tools/cuts.py`, `tools/loudnorm.sh`.

## Steps
1. **Pick the take.** From a call, use only stretches where your own camera is on screen. Guests are never in frame.
2. **Transcribe** with word times, then cut. Snap each range end to the first real pause after the planned end, trim pauses inside a range to about 0.15 s of air, and check every range end by waveform: Whisper ends words early, and stop consonants leave a silent gap mid-word.
3. **Depth look:** cut yourself out (Apple Vision person segmentation on a Mac, or any matting model) and lay the cutout over a blurred copy of the take.
4. **B-roll:** download official films, cut them at shot boundaries to 1080x960 so no stranger's face shows, and capture real pages at 2x.
5. **Beats:** each starts on a spoken word. Hold no graphic longer than about 2.5 s, and never let a beat outlast its clip (a 1 s clip on a 4 s beat freezes).
6. **Open:** frame 0 is the cover: photo top half, condensed uppercase headline, one accent phrase (`shared/covers.md`).
7. **Render** in chunks, mix the music bed under the voice, add the end card, then `tools/loudnorm.sh`.
8. **Check:** re-transcribe 6 s around every cut and the last line; look at a contact sheet; check the end-card fade doesn't dip through black.

## Lessons
- Plain sans text over footage looked cheap. The condensed photo-title open and small mono seam captions are what made it work.
- A single graphic held for 9 s was called boring. Split long stretches: meter → logo → footage → page.
- Only swooshes on layout changes; no other sound effects.
- Phone selfie takes stay unmirrored. Flip only webcam takes that the call app mirrored.
