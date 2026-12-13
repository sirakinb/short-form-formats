# Call clips

![Frames](../examples/call-clips/frames.jpg)

**What it is:** vertical 1080x1920 clips of the host cut straight from a long call or livestream recording (Zoom speaker view). One idea per clip, 25–60 s, ending on the payoff. The speaker view is cropped 9:16 around the host's face, word-by-word captions sit in a pill with the spoken word in your accent colour, a topic card shows for the first 5 s, voice is at -16 LUFS, and there's no music. Guests are never in frame.

**Use it when:** you run a weekly call, webinar or live show and want a batch of clips from the parts where you spoke.

**Built with:** Python, faster-whisper and ffmpeg. A working template (prep, speaker detection, phrase-matched cuts, guest guard, topic card, cover) is in [reel-formats/templates/call-clips](https://github.com/sirakinb/reel-formats/tree/main/templates/call-clips).

## Steps
1. **Prep:** extract the audio, transcribe with word times, and save small thumbnails at 2 fps.
2. **Find your stretches:** label a few reference seconds per person and classify every thumbnail by nearest centroid. Cut only inside the host's stretches.
3. **Spans:** for each topic, write a start phrase and an end phrase and check the text before cutting. Drop any setup that leans on a guest.
4. **Cut:** splice only in real silence with short fades, trim long pauses, keep each span to its true acoustic end, and re-transcribe the result. Never clip a word.
5. **Guard:** check every kept range against guest runs and look at frames every 0.1 s near any overlap. If a guest shows for a few frames at a join, shift the video slightly instead of cutting words.
6. **Caption fixes:** rejoin version numbers Whisper splits ("4" ".8") with a no-break space so a caption chunk never splits a name from its number.
7. **Render:** topic card (no kicker tags), captions, voice to -16 LUFS, video and audio streams only.
8. **Cover:** a full 9:16 frame on a warm smile, face smaller and higher, headline below the face.
9. **Captions:** write them all for review before scheduling any.

## Lessons
- Zoom recordings carry a data and chapter track that made TikTok reject uploads. Remux every output with `-map 0:v:0 -map 0:a:0 -dn -map_chapters -1 -map_metadata -1`.
- A headline over the mouth looked bad; the headline under the face worked.
- Glasses can reflect the Zoom grid; check covers for guest reflections.
- When something has changed since the call (a newer model version), update the caption, not the clip.
