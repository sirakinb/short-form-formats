# Green-screen news

![Frames](../examples/green-screen-news/frames.jpg)

**What it is:** you cut out and standing in the lower half of the frame, with the real source pages behind and above you (a rules page, an FAQ, a filing), slowly pushing in on the highlighted line. Simple built graphics swap in between: a date card, a dial, a diagram, a checklist. Bold captions in white boxes with the active word in your accent colour. It's the TikTok tech and finance news look.

**Use it when:** one news item with official documents to show (markets, regulation, a launch date) and a selfie take.

**Built with:** Remotion. A working implementation (page zooms with highlighter marks, cutout tool, audio-based pause trimming, page capture) is in [reel-formats/templates/green-screen-news](https://github.com/sirakinb/reel-formats/tree/main/templates/green-screen-news).

## Steps
1. **Proxy the take** (iPhone HEVC crashes Remotion): `tools/proxy.sh raw/take.mov public/video/take.mp4`.
2. **Transcribe**, add punctuation if Whisper gave none, and trim pauses using the audio, never inside a word.
3. **Cutout:** segment yourself out and encode as VP9 with alpha (`cutout.webm`). In Remotion play it with `<Video>`, not `<OffthreadVideo>`, which drops the alpha.
4. **Capture the sources** at 2x and note the pixel position of each line you'll highlight.
5. **Scenes:** each starts on a word. Page zooms lift the highlighted line above your head (screen y about 380).
6. **Render**, add the open, end card and music, then loudness to -14 LUFS.

## Lessons
- Posting on the day of the event wins. Rewrite the open and caption for that day ("starts today"), and re-check the date against the official source first.
- Finance topics need "Not financial advice." in the caption.
- Keep the big working files out of git; a new cover can go over the finished render without rebuilding.
