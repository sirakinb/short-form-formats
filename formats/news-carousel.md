# News and evergreen carousel

Three carousels that passed 1,000 plays each with a small account: a launch hook, a contrarian hook and a pain hook.

![Launch hook](../examples/news-carousel/winner-launch.jpg)
![Contrarian hook](../examples/news-carousel/winner-contrarian.jpg)
![Pain hook](../examples/news-carousel/winner-pain.jpg)

What the starter makes:

![Lab theme](../examples/news-carousel/template-lab-theme.jpg)
![Mono theme](../examples/news-carousel/template-mono-theme.jpg)

**What it is:** a 7–10 slide photo carousel at 1080x1350. Slide 1 hooks with a big launch or a contrarian line, the middle teaches something useful step by step, and your product shows up near the end as the tool that makes it work. For launch news, the slides wear the launching company's look, not yours.

**Use it when:** a major company in your niche launches something (news lane, within 24–48 h), or any week without news (evergreen lane: how-tos, "3 projects to fix X").

**Platform:** on TikTok, carousels beat our reels. On Instagram, reels did better.

**Built with:** Python, HTML and headless Chrome. **Starter:** `starters/carousel`.

## The two lanes
| Lane | Slide 1 | Middle | When |
|---|---|---|---|
| News | "[Company] just launched [thing]." with its logo | What it is (2 slides), then how to use it, step by step | Within 24–48 h |
| Evergreen | A how-to promise or a contrarian line | Setup steps or copy-paste instructions | 2–3 a week |

## Steps
1. **Confirm the facts** on the company's own page: name, date, who can use it, what it does. Never write a slide from memory.
2. **Write the slide list** in a data file (copy an example in `starters/carousel/data/`).
3. **Render:** `python3 gen.py data/<slug>.json` writes the slides, a contact sheet and a caption.
4. **Review the contact sheet.** Every screenshot must show what its slide says.
5. **Post** with a 2–5 sentence caption that ends on a question.

## Lessons
- Your product is the helper, not the hook. Our one product-led carousel got about a tenth of the plays of the hook-led ones.
- The carousel with copy-paste steps got the most saves and shares. Every carousel needs at least one slide someone would save.
- Real screenshots only, cropped to the part that proves the step.

## Daily news account variant

![Daily news template](../examples/news-carousel/daily-news-template.jpg)

For an account that posts a news carousel every day (we run one for a small media brand):
- **Slides:** a photo-title cover (real image in the top 840 px, condensed headline fitted to 2–4 lines), then receipts that prove the story (highlighted page or filing screenshots, verbatim quote cards, dated timelines, number rows), then an end card with the account's one-line promise and a follow button.
- **Pick stories with a score:** rate each 1–5 on the turn, who cares, the hero image, the receipts and the size. Build only at 19 of 25 or more, and keep 2 built backups ready.
- **Fact sheet first:** anything in quote marks is verbatim from a page you opened; live counts are a floor ("550+ likes"); rumours are labelled as rumours.
- **Mix:** about a quarter "internet reacts", a third receipts, and at least 1 post in 3 an evergreen gift pack (prompts or a guide) delivered by comment-to-DM on Instagram (`shared/comment-to-dm.md`). On TikTok, post the same slides minus the gift slide, with the prompts in the caption.
- **Caption:** 1–3 plain sentences ending on the best detail, then `Source:` (outlets and dates) and `Photos:` (a credit for every image), then 3–5 hashtags.
- Public figures' news and press photos are fine on a news account when credited; never generated or edited likenesses, and never private people.
