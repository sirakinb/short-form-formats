# Posting checklist

- [ ] 1080x1920, 30 fps, H.264, audio at -14 LUFS (`tools/loudnorm.sh`).
- [ ] Only one video and one audio stream (`ffprobe`). Zoom and screen recordings can carry a data or chapter track that makes TikTok uploads fail; remux with `-map 0:v:0 -map 0:a:0 -dn -map_chapters -1 -map_metadata -1`.
- [ ] A 720p copy reviewed on your phone (`tools/phone_copy.sh`).
- [ ] A contact sheet checked (`tools/contact_sheet.py`): nothing in the top or bottom 240 px, no animation cut off early.
- [ ] Every claim matches the product's own site or docs.
- [ ] No banned phrases from `brand.json`.
- [ ] No real person's likeness without permission.
- [ ] Cover checked in the 3:4 crop.
- [ ] Caption: 2–5 sentences, ends on a question, 8–12 hashtags, your CTA.
- [ ] "Comment WORD" CTA only on Instagram or Facebook, with a comment-to-DM automation on that post (`shared/comment-to-dm.md`).
- [ ] Sponsored: on-screen #ad, sponsor approval, platform disclosure toggles (`shared/sponsored-posts.md`).
- [ ] AI-content label on for avatars, AI characters, AI video and AI drama episodes.
