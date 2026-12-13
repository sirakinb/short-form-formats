# AI drama series

![Frames](../examples/ai-drama-series/frames.jpg)

**What it is:** an original vertical drama told in episodes, made entirely with AI. A fixed cast comes from character sheets, every shot starts as a storyboard frame from an image model, and each 45 s part is rendered as one image-to-video pass with the dialogue built in. Each character has a fixed voice. Every episode opens cold on its most dramatic moment with the hook line in capitals, carries burned-in subtitles, and ends on a cliffhanger plus "FOLLOW FOR EPISODE N". The series gets its own look, separate from your brand look.

**Use it when:** you want a second track next to your educational content, a story with a lesson inside it and a cast people come back for.

**Built with:** an image model for character sheets, plates and storyboard frames (we used Nano Banana 3), a reference-to-video model that takes images plus line audio (we used HappyWan on fal), ElevenLabs for voices, and ffmpeg (or Remotion) for the cut, subtitles and end card. Budget about $1–2 and 40–60 minutes per 45 s part.

## Steps
1. **Plan the season** before the next episode, so every episode ends on a hook. We moved from three 45 s parts per episode to two (1:30) once we saw where viewers left.
2. **Shot list:** 10–12 shots per 45 s part, one action each, the hook by 4 s, a close-up to end each part. List the location, who's in shot and the exact line.
3. **Cast and plates:** one character sheet per look, one plate per location (plus a night plate). Write the outfit into every prompt so the model doesn't fall back on an old sheet.
4. **Voices first:** record every line, one fixed voice per character, and check each against a transcript. Pad very short lines to about 2.6 s.
5. **Storyboard** one 9:16 frame per shot, passing the sheets of everyone in shot plus the plate. Redo frames with the wrong person, clothes, lighting or stray extras.
6. **Render** one pass per part at 720p with audio on; do a dry run first. If your provider times out, render each part in two halves and join them at a hard cut.
7. **Check every part:** transcribe and match every line word for word, run scene detection (real shot changes land about 0.5 s after the shot list says), and watch for a face on the wrong character, invented speech, dissolves and daylight in night shots.
8. **Fix, don't redo:** mute invented speech and fill with room tone; re-render only the broken shots as a short insert (leave the wrong character's sheet out of the references).
9. **Cut:** cold open with speech by about 2 s and the hook in capitals over the chest, a one-line premise, a small series and episode title at about 7 s, subtitles for every line, cuts only on real shot changes, 0.3 s sound crossfades, and the follow end card.
10. **Post** in the evening with the AI-generated label on. Caption: the hook line, a blank line, "Series name, Season 1 Episode N", a blank line, and one series hashtag only.

## Lessons
- Most views came from a muted feed (96% on one episode), and 40% of viewers left at 3–10 s, before the first line. Open on the hook and speech; burn in subtitles; never open on a slow establishing shot or a long "previously on".
- Keep it original: your own names, places and dialogue, and never another show's name in prompts, captions or covers.
- If a real person plays a character, get consent for face and voice for that series only, and keep them out of public examples.
- Fixed voices and wardrobe that fits the scene keep the cast recognisable from episode to episode.
