# Parables for Builders: series bible

Everything a fresh production session needs. Read this first, then `AGENTS.md` at the repo root.

## The series
- Instagram and Facebook Reels for Donte (@talentsandtitles). Scripture stories (Bible and Book of Mormon) told in **15-22 seconds** (hard cap 25 s) for people building something.
- Planning, review and scheduling happen in a separate Cowork chat; Donte relays between the two. The production session's job ends at a public video link plus a caption draft.
- **Look (from No. 8, Oct 28 2026; Donte: "this is a great direction"):** cinematic and premium, not flat. Deep navy sky `#0f1f3a` with falling light beams, vignette and film grain; objects drawn as real materials (metallic brass that catches a moving glint, chainmail rings, polished stone, leather, wood, steel, glass, water) with shading and soft shadows; a slow camera push in every shot. Gold `#c9a24a` / `#e3bb5c` for labels and highlights, cream text `#f4ecd8`, muted red `#d9735a` for loss/warning strikes. Fonts: Lora (serif) and Inter. Header "Parable No. N" and @talentsandtitles in the top safe zone. Ends on the textured cream page `#f3ead7` with the turn, the highlighted punchline, the reference and a boxed "Comment [WORD] if..." line (Growth rules 4). Built with HyperFrames in `hf/` (see "HyperFrames engine" below); the old flat line-art engine (`base.py`, `epNN_*.py`) is retired for new episodes.
- **Drawing styles (from Nov 18 2026; Donte picked them):** each episode's story section is drawn in ONE style from the library in `styles/` (see `styles/README.md`): `ink_wash`, `stained_glass`, `paper_cutout` or `claymation`. Rotate them in that order across the week's four episodes, continuing from the last style named in the episode log; pick another of the four only when the story clearly fits it better, and say why. Never `ukiyo_e`. The header, hook card, captions and cream ending keep the series look; only the story drawing changes style. Use the library page as the reference implementation and port its technique into the episode file. Write the style next to the title in the episode log, e.g. "Noah (ink_wash)"; the first styled episode starts at `ink_wash`.
- Apply the reference-reel lessons: something on screen fills up as the story goes (a count, three beat marks, the stones or jars counted out); a visible change at least every 1-1.5 s; the old object turns into the modern one on the turn (five stones -> "5 tools you've already proven").
- **Banned (looks cheap):** flat thin line drawings on an empty background, glowing orbs, lens flares, neon gradients, floating particles, emoji or sparkle icons, stock people, more than two typefaces, captions in Instagram's bottom 300 px, static frames.
- **Objects and symbols only, no drawn people.** Short Inter caps labels (FUNDS, THE PLAN, NO TOOLS, "5 FULL · NO JARS LEFT") are part of the visual language.
- **Episode shape:** the hook (first spoken line, present tense, says what the story is about and why it's strange: Kallaway's rule, the same idea shown three ways in the first second: the spoken line, the big hook card text and the visual), the story in two beats, the turn (one line for a builder today, shown on the cream page), then the comment prompt (see Growth rules 4). The hook card text must say the same thing as the first spoken line.
- **Growth rules (Dec 6 2026, from the account audit; these override anything older in this file).** Numbers through Dec 4: every reel stalls at 87-192 views, average watch is about 8 s on 31-41 s videos, 56% swipe away in the first 3 s, and 20 parables got 0 comments.
  1. **Length:** 45-60 spoken words, 15-22 s. Hard cap 25 s; over 60 words, cut before voicing. Two story beats, not three. The turn and question are one short line each.
  2. **Hook (first sentence):** one sentence, under about 15 words, that states the strange outcome or the stakes, so a builder feels it about themselves. Lead with the paradox, not the source: no "Proverbs says", "Jesus compares", "Alma hands"; no "thee/thou" or KJV wording in the first 3 seconds. Spoken openings so far, by 3-second skip rate. Best: No. 13 "Before the flood, Noah gets a blueprint, down to the cubit." (41%); No. 19 "Three servants are trusted with their lord's money, and the one who plays it safe loses it." (43%). Worst: No. 12 "Proverbs sends the lazy man to an ant to learn." (74%); No. 16 "Jesus compares the kingdom of heaven to the least of all seeds." (67%); No. 14 "A manager on his way out gets praised by the master he is shortchanging." (63%). Rewrite the worst ones like: "An ant with no boss outworks you." / "The smallest seed in the field becomes the tree."
  3. **At most one short KJV quote per episode**, and only after second 5. Paraphrase everything else in plain modern words.
  4. **End on a one-word comment prompt, not "Send this to...".** Spoken and on the cream page: "Comment [WORD] if [this is you]." Pick a word from the story (ROCK, OIL, STONES, WALL). The caption ends with the same line. The prompt replaces the boxed "Send this to..." line.
  5. **Loop:** the last frame should cut cleanly back to the first (same object or colour), so replays read as one video.
- **Timing follows the voice.** Every drawing beat lands on the word it illustrates; the cream page wipes up as the punchline starts; caption words appear as they are spoken.

## Rules
- Weekly runs publish to `main` and schedule in Metricool without waiting for Donte's reply (his decision, Nov 18 2026), but only episodes that pass every step-d check and whose details were verified with `verse.py`; anything else is held back and listed in the report. Reading Metricool is always fine. Never message anyone on his behalf.
- Do not touch the website's pages, components, config or dependencies. Only add files under `reels-engine/` and `public/reels/`.
- On `main`, commit only the reel files in `public/reels/` and `reels-engine/`; never other site files. Donte reviews after the fact and can pull or edit any post in Metricool before its slot.
- Check every scripture detail against the text before it goes on screen or into a script: `python verse.py "2 Kings 4:1-7"`.
- The voiced wording is the source of truth. Donte may reword lines; keep `narration/epNN_*.txt` in step.
- Never print, request or look for the ElevenLabs API key; the environment adds it to requests to api.elevenlabs.io.
- Develop on the `claude/` working branch you are given; `main` gets only approved reels and `reels-engine/` updates.
- `src/app/globals.css` has `@source not "../../reels-engine";` so Tailwind does not scan this folder. Keep it; without it the site's CSS picks up stray class names from these files.

## Voice
- **ElevenLabs Instant Voice Clone of Donte, voice ID `RZj1s99qJKmkDAEw69aI`.** The clone is the voice for the whole series, including episodes 1-3.
- Model `eleven_multilingual_v2`, text-to-speech "with timestamps". The account is on the Starter tier: `mp3_44100_128` works, 192 kbps does not.
- **Pace:** run `tts.py` with speed `0.92` (default 1.0 reads too fast, about 200 words a minute; 0.92 gives about 165). Mark dramatic pauses in the narration with `<break time="0.8s" />`, e.g. before a one-word answer and before the punchline; `tts.py` keeps them out of the word timings. A new take changes the whole read, not just the edited line.
- Do not create or edit voices through the API.

## How to make an episode
1. Pick the next story from the backlog; check the references with `verse.py`; write the narration (45-60 words, hook first; see Growth rules) to `narration/epNN_name.txt`. Donte approves the script in the Cowork chat.
2. Clone narration with word timestamps:
   `python tts.py RZj1s99qJKmkDAEw69aI narration/epNN_name.txt work/epNN.wav work/epNN.stt.json 0.92`
3. Write `hf/epNN_name.html` modelled on `hf/ep08_david_stones.html` (see "HyperFrames engine").
4. `python hf/build.py epNN_name work/epNN.wav work/epNN.stt.json out/parable-NN-name.mp4`. Check frames, send it for review.
5. After approval: put it at `public/reels/parable-NN-name.mp4` on `main` (merge the working branch, or a worktree from `origin/main`), push, and wait for the Vercel status on the commit to read "Deployment has completed". The link is `https://talentsandtitles.vercel.app/reels/parable-NN-name.mp4`. This environment cannot open vercel.app itself; check the status with `curl https://api.github.com/repos/donte7284/talentsandtitles-site/commits/<sha>/status`.

## HyperFrames engine (`hf/`)
- **Setup once per container:** `bash hf/setup.sh` (npm install of the pinned HyperFrames CLI, GSAP and the Lora/Inter fonts; finds a headless Chrome: the environment's Playwright Chromium, else the one inside the `@sparticuz/chromium` npm package; writes its path to `hf/.chrome`). Needs ffmpeg.
- **Shared look:** `hf/template.html` (layers, shared materials: brass, stone, leather, wood, steel, clay, glass, water, barley, rock), `hf/kit.css`, `hf/kit.js` (atmosphere, hook card, word-by-word captions, cream ending, camera, `K.at`, `K.show`, `K.hide`, `K.draw`). Change these only to change every episode.
- **An episode** is one file `hf/epNN_slug.html` with four parts after marker comments: `@config` (JSON: `no`, `hook_html`, `turn_at`, `turn_html`, `turn_size`, `turn_hl`, `question_at`, `question`, `ref`, `send` (holds the "Comment [WORD] if..." line now), optional `theme` colour overrides), `@css`, `@html` (the objects, start hidden with `opacity:0` in `@css`), `@js` (`K.run(function(tl, K){ ... })`).
- **Cue every beat to the voice** with `K.at("spoken words")` (first word's start; `{from: t}` for a later occurrence, `K.end(...)` for a word's end). Never hard-code seconds for story beats. `K.show(tl, sel, t, {y:40})` / `K.hide(...)` move objects relative to where they sit.
- **Determinism:** no `Math.random`, no `Date`, no network; GSAP staggers must not use `from:"random"`. Lay out generated objects with fixed formulas.
- **Captions** come from the word timings automatically: one phrase at a time at y 1330, the spoken word in gold, gone when the cream page starts (`turn_at`). Labels sit at y 470; objects live between y 560 and 1300.
- **Before rendering, look:** `python hf/build.py epNN_slug work/epNN.wav work/epNN.stt.json x.mp4 --snap 1,4,8,12,...` writes a contact sheet. For layout work before a voice exists, `python hf/fake_stt.py narration/epNN_slug.txt work/epNN_fake.wav work/epNN_fake.stt.json` gives silent audio and estimated timings (never ship a fake-timed render).
- **Render:** `python hf/build.py epNN_slug work/epNN.wav work/epNN.stt.json out/parable-NN-slug.mp4` (lints first and stops on errors; cleans the voice to -14 LUFS like `episode.py`).

## Weekly run
Follow this exactly when Donte asks for the weekly run. It needs no other context.

**a. Find this run's slots.** Read this file. In Metricool (brand 6944613, timezone America/Los_Angeles) call getScheduledPosts from today to 60 days ahead and find the last scheduled parable post (text contains `#ParablesForBuilders` or a "(Book C:V)" reference). The next four open Mon/Wed/Fri/Sun 10:00 AM Pacific slots after it are this run's slots. If no parable post is scheduled, start from the first slot after now. Skip any slot that already holds a post.

**a2. Check last week's numbers first.** Call getAnalyticsDataByMetrics (brand 6944613) for the last 21 days with `IGRE01, IGRE03, IGRE23, IGRE07, IGRE21, IGRE24, IGRE30` (date, caption, views, comments, shares, average watch time, 3-second skip rate). Add one line per newly measured episode to the "Numbers" table below. In the report, name the best and worst hook by skip rate and what you're copying or avoiding this week. Rewrite the next hooks to follow the best one's pattern.

**b. Write four narrations.** Narrations open with the hook (see Episode shape). Take the next four stories from the backlog in order, keeping about one in four from the Book of Mormon (if the next four have none, swap the fourth for the next Book of Mormon story). Number them on from the episode log. Write each narration in the series format (the hook per Growth rules 2, two beats, the turn, "Comment [WORD] if...") at 45-60 words (count them; cut anything over 60), into `narration/epNN_slug.txt`. Check every detail with `python verse.py "<reference>"`. Nothing goes in that the text doesn't support: no invented numbers, names, dialogue or order of events. Quote KJV wording where you quote.

**c. Voice, build, render.** Run `bash hf/setup.sh` once. For each: `python tts.py RZj1s99qJKmkDAEw69aI narration/epNN_slug.txt work/epNN.wav work/epNN.stt.json 0.92`. Write `hf/epNN_slug.html` in the series look (real materials, depth and light, short caps labels, objects and symbols only, no people), with the hook card matching the first spoken line and every beat cued with `K.at(...)`. Render with `python hf/build.py epNN_slug work/epNN.wav work/epNN.stt.json out/parable-NN-slug.mp4`.

**d. Check frames.** Pull about twelve frames from each video (`ffmpeg ... select=...,tile=6x2`, or `build.py --snap`) and look at them: the hook card is up in the first second and says what the voice says; fonts are Lora and Inter (not a fallback); every beat shows the thing being said; no empty or static stretch longer than about 2 s; captions fit inside the frame above the bottom 300 px and never overlap a label or object; the reference is right; the cream page covers the navy completely at the end; the video is 25 s or shorter (re-cut the narration if not); the cream page shows the "Comment [WORD]" line. Fix and re-render anything wrong.

**e. Save the work.** Copy the four videos to `public/reels/parable-NN-slug.mp4`, then commit them with the narrations and episode scripts to the `claude/` working branch and push it. Not `main`. This keeps everything if the session resets.

**f. Ask, then stop.** In the session, post: the four videos (send the files), each narration, each Instagram caption and Facebook caption, and the proposed slot for each. Ask Donte to approve. Stop and wait.

**g. Only after Donte replies in that session approving it:**
1. Merge the working branch into `main` (only `public/reels/` and `reels-engine/` change) and push. Wait until the Vercel status on the merge commit reads "Deployment has completed" (`curl https://api.github.com/repos/donte7284/talentsandtitles-site/commits/<sha>/status`).
2. For each episode create two Metricool posts with createScheduledPost, `blogId` 6944613, at its slot (`publicationDate` {dateTime "YYYY-MM-DDT10:00:00", timezone "America/Los_Angeles"}), `autoPublish` true, `media` [the public link `https://talentsandtitles.vercel.app/reels/parable-NN-slug.mp4`]:
   - Instagram: providers [{network: instagram}], `instagramData` {type: "REEL", showReelOnFeed: true, isAiGenerated: true}, text = caption + blank line + the 5 hashtags.
   - Facebook: providers [{network: facebook}], `facebookData` {type: "REEL"}, text = the same caption with no hashtags.
3. Read them back with getScheduledPosts and check date, time, network, type, AI flag, text and media for each.
4. Move the four stories from the backlog to the episode log (with file names and slots), commit and push.
5. Report: links, slots, anything that went wrong.

Only an approval of the posted batch counts; a change request means revise, re-post, and ask again.

**h. No approval wait on weekly runs.** Since Nov 18 2026 the Saturday scheduled task does step g itself after step d passes, then ends with a short report for Donte (each episode's title, style, slot, link and caption; anything held back and why; "To change or pull one, edit it in Metricool before its slot"). Steps f and g's approval wording apply only when Donte runs an episode by hand and asks to review it first.

## Episode log
| No. | Title | Reference on screen | Public file | Length | Metricool (IG + FB) |
|---|---|---|---|---|---|
| 1 | The widow's oil | 2 KINGS 4 : 1–7 | `public/reels/parable-01-widows-oil.mp4` | 35.8 s | Mon 12 Oct 2026, 10:00 PT |
| 2 | The unfinished tower | LUKE 14 : 28–30 | `public/reels/parable-02-tower.mp4` | 25.2 s | Wed 14 Oct 2026, 10:00 PT |
| 3 | Nephi's ship | 1 NEPHI 17 : 8–18 | `public/reels/parable-03-nephis-ship.mp4` | 28.4 s | Fri 16 Oct 2026, 10:00 PT |
| 4 | Joseph's grain | GENESIS 41 : 47–57 | `public/reels/parable-04-joseph-grain.mp4` | 29.8 s | Wed 21 Oct 2026, 10:00 PT |
| 5 | The wise and foolish builders | MATTHEW 7 : 24–27 | `public/reels/parable-05-wise-builders.mp4` | 28.8 s | Fri 23 Oct 2026, 10:00 PT |
| 6 | Gideon's 300 | JUDGES 7 : 2–8 | `public/reels/parable-06-gideon-300.mp4` | 27.9 s | Sun 25 Oct 2026, 10:00 PT |
| 7 | Nephi's broken bow | 1 NEPHI 16 : 18–32 | `public/reels/parable-07-nephi-bow.mp4` | 34.7 s | Mon 26 Oct 2026, 10:00 PT |
| 8 | David's five stones | 1 SAMUEL 17 : 38–50 | `public/reels/parable-08-david-stones.mp4` | 34.0 s | Fri 30 Oct 2026, 10:00 PT |
| 9 | Ruth gleaning | RUTH 2 : 2–17 | `public/reels/parable-09-ruth-gleaning.mp4` | 34.6 s | Sun 1 Nov 2026, 10:00 PT |
| 10 | Manna | EXODUS 16 : 14–20 | `public/reels/parable-10-manna.mp4` | 37.4 s | Mon 2 Nov 2026, 10:00 PT |
| 11 | The brother of Jared's stones | ETHER 3 : 1–6 | `public/reels/parable-11-jared-stones.mp4` | 33.1 s | Wed 4 Nov 2026, 10:00 PT |
| 12 | The ant (ink_wash) | PROVERBS 6 : 6–8 | `public/reels/parable-12-ant.mp4` | 30.9 s | Fri 20 Nov 2026, 10:00 PT |
| 13 | Noah (stained_glass) | GENESIS 6 : 13–22 | `public/reels/parable-13-noah.mp4` | 37.6 s | Sun 22 Nov 2026, 10:00 PT |
| 14 | The unjust steward (paper_cutout) | LUKE 16 : 1–9 | `public/reels/parable-14-unjust-steward.mp4` | 35.0 s | Mon 23 Nov 2026, 10:00 PT |
| 15 | Captain Moroni's fortifications (claymation) | ALMA 48 : 8–9 · 49 : 1–9 | `public/reels/parable-15-moroni-forts.mp4` | 35.4 s | Wed 25 Nov 2026, 10:00 PT |
| 16 | The mustard seed (ink_wash) | MATTHEW 13 : 31–32 | `public/reels/parable-16-mustard-seed.mp4` | 30.8 s | Fri 27 Nov 2026, 10:00 PT |
| 17 | The ten virgins (stained_glass) | MATTHEW 25 : 1–13 | `public/reels/parable-17-ten-virgins.mp4` | 33.2 s | Sun 29 Nov 2026, 10:00 PT |
| 18 | Small and simple things (paper_cutout) | ALMA 37 : 1–8 | `public/reels/parable-18-small-simple.mp4` | 35.2 s | Mon 30 Nov 2026, 10:00 PT |
| 19 | The talents (claymation) | MATTHEW 25 : 14–29 | `public/reels/parable-19-talents.mp4` | 36.8 s | Wed 2 Dec 2026, 10:00 PT |
| 20 | Nehemiah's wall (ink_wash) | NEHEMIAH 4 : 6–21 | `public/reels/parable-20-nehemiah-wall.mp4` | 32.6 s | Fri 4 Dec 2026, 10:00 PT |
| 21 | Jethro's advice (stained_glass) | EXODUS 18 : 13–24 | `public/reels/parable-21-jethro.mp4` | 41.0 s | Sun 6 Dec 2026, 10:00 PT |
| 22 | Don't run faster than your strength (paper_cutout) | MOSIAH 4 : 26–27 | `public/reels/parable-22-run-faster.mp4` | 37.5 s | Mon 7 Dec 2026, 10:00 PT |
| 23 | The lost coin (claymation) | LUKE 15 : 8–10 | `public/reels/parable-23-lost-coin.mp4` | 37.5 s | Wed 9 Dec 2026, 10:00 PT |
| 24 | Whoever watches the wind (ink_wash) | ECCLESIASTES 11 : 4–6 | `public/reels/parable-24-wind-sow.mp4` | 34.0 s | Fri 11 Dec 2026, 10:00 PT |
| 25 | Field before house (stained_glass) | PROVERBS 24 : 27 | `public/reels/parable-25-field-house.mp4` | 31.2 s | Sun 13 Dec 2026, 10:00 PT |
| 26 | The seed experiment (paper_cutout) | ALMA 32 : 28–41 | `public/reels/parable-26-seed-experiment.mp4` | 37.5 s | Mon 14 Dec 2026, 10:00 PT |
| 27 | Air in the barges (claymation) | ETHER 2 : 17–20 | `public/reels/parable-27-barge-air.mp4` | 32.9 s | Wed 16 Dec 2026, 10:00 PT |
| 28 | Line upon line (ink_wash) | 2 NEPHI 28 : 30 | `public/reels/parable-28-line-upon-line.mp4` | 22.7 s | Fri 18 Dec 2026, 10:00 PT |
| 29 | Bezaleel's skill (stained_glass) | EXODUS 35 : 30–35 | `public/reels/parable-29-bezaleel.mp4` | 24.6 s | Sun 20 Dec 2026, 10:00 PT |
| 30 | Nephi's temple (paper_cutout) | 2 NEPHI 5 : 15–17 | `public/reels/parable-30-nephi-temple.mp4` | 24.2 s | Mon 21 Dec 2026, 10:00 PT |
| 31 | Faithful in the least (claymation) | LUKE 16 : 10–12 | `public/reels/parable-31-faithful-least.mp4` | 20.6 s | Wed 23 Dec 2026, 10:00 PT |
| 32 | The borrowed axe head (ink_wash) | 2 KINGS 6 : 1–7 | `public/reels/parable-32-axe-head.mp4` | 20.4 s | Fri 25 Dec 2026, 10:00 PT |
| 33 | The day of small things (stained_glass) | ZECHARIAH 4 : 9–10 | `public/reels/parable-33-small-things.mp4` | 22.2 s | Sun 27 Dec 2026, 10:00 PT |
| 34 | The field of the slothful (paper_cutout) | PROVERBS 24 : 30–34 | `public/reels/parable-34-slothful-field.mp4` | 23.4 s | Mon 28 Dec 2026, 10:00 PT |
| 35 | Ammon the servant (claymation) | ALMA 17 : 25–32 | `public/reels/parable-35-ammon-servant.mp4` | 24.9 s | Wed 30 Dec 2026, 10:00 PT |
| 36 | Know the state of thy flocks (ink_wash) | PROVERBS 27 : 23–27 | `public/reels/parable-36-goats-field.mp4` | 21.6 s | Fri 1 Jan 2027, 10:00 PT |
| 37 | Diligent in his business (stained_glass) | PROVERBS 22 : 29 | `public/reels/parable-37-before-kings.mp4` | 24.2 s | Sun 3 Jan 2027, 10:00 PT |
| 38 | Launch into the deep (paper_cutout) | LUKE 5 : 4–7 | `public/reels/parable-38-nets-deep.mp4` | 23.0 s | Mon 4 Jan 2027, 10:00 PT |
| 39 | The Jaredite toolmakers (claymation) | ETHER 10 : 23–26 | `public/reels/parable-39-toolmakers.mp4` | 23.4 s | Wed 6 Jan 2027, 10:00 PT |
| 40 | In all labour there is profit (ink_wash) | PROVERBS 14 : 23 | `public/reels/parable-40-talk-dig.mp4` | 24.7 s | Fri 8 Jan 2027, 10:00 PT |
| 41 | The wise builder of the house (stained_glass) | PROVERBS 14 : 1 | `public/reels/parable-41-own-hands.mp4` | 20.5 s | Sun 10 Jan 2027, 10:00 PT |
| 42 | A multitude of counsellors (paper_cutout) | PROVERBS 15 : 22 | `public/reels/parable-42-counsellors.mp4` | 23.5 s | Mon 11 Jan 2027, 10:00 PT |
| 43 | King Benjamin's own hands (claymation) | MOSIAH 2 : 12–14 | `public/reels/parable-43-king-hands.mp4` | 22.2 s | Wed 13 Jan 2027, 10:00 PT |

Notes:
- No. 1 originally said Elisha "asks just one question"; 2 Kings 4:2 has him ask "What shall I do for thee? tell me, what hast thou in the house?" Changed to "The prophet asks her: what do you have in your house?" before it posted: re-voiced at speed 0.92 with pauses before "Nothing" and the punchline, `public/reels/parable-01-widows-oil.mp4` replaced, and both Oct 12 Metricool posts updated to the new video (media link `...parable-01-widows-oil.mp4?v=2`).
- No. 3 follows the text's order: ore question (17:9), tools made (17:16), "Our brother is a fool" (17:17).
- No. 4-7 come from the weekly run on branch `claude/busy-bardeen-rabemw` (Oct 17). An earlier run of the same four stories on `claude/busy-bardeen-aioc2z` (Oct 10) was not used. The Oct 18 slot had passed, so they went out Wed/Fri/Sun/Mon Oct 21-26.
- No. 8-11 are the first episodes on the HyperFrames engine, built on `claude/hyperframes-engine` (Oct 28). The narrations run 91-105 spoken words, above the usual 75-95, so the videos are 33-37 s. Nothing was scheduled when the run started, and the Wed Oct 28 slot had passed, so they went out Fri/Sun/Mon/Wed Oct 30-Nov 4.
- No. 12-15 are the first styled episodes (weekly run on `claude/stoic-rubin-gjs0lp`, Nov 18), in rotation order ink_wash, stained_glass, paper_cutout, claymation. Nothing was scheduled; the Wed Nov 18 slot had passed, so they go out Fri/Sun/Mon/Wed Nov 20-25. Donte approved the batch in the session. No. 14 rendered at 119 MB and was re-encoded (x264 crf 23) to 15 MB. Light story backgrounds (ink wash, paper, clay) need a dark band behind the captions. Don't use template ids (glass, wood, stone...) for episode elements.
- No. 16-19 are the Nov 21 scheduled weekly run (branch `claude/stoic-rubin-ffg6b9`), published without Donte's review under his Nov 18 decision; rotation ink_wash, stained_glass, paper_cutout, claymation. The last parable was Wed Nov 25, so they go out Fri/Sun/Mon/Wed Nov 27-Dec 2. No. 18 uses Alma 37:1-8 (Alma hands Helaman the records; 37:6 is the line) and rendered at 103 MB, re-encoded (crf 23) to 15.6 MB. Metricool returned "not found" for some media links in the first minute after the Vercel deploy; a retry a minute later worked.
- No. 20-23 are the Nov 28 scheduled weekly run (branch `claude/stoic-rubin-xzs2b3`), published without Donte's review; rotation ink_wash, stained_glass, paper_cutout, claymation. The last parable was Wed Dec 2, so they go out Fri/Sun/Mon/Wed Dec 4-9. No. 22 uses Mosiah 4:26-27 (4:26 gives what is to be done in wisdom and order). No. 21 runs 41 s (104 spoken words). No. 22 rendered at 128 MB and No. 20 at 28 MB; both re-encoded (crf 23).
- No. 24-27 are the Dec 5 scheduled weekly run (branch `claude/stoic-rubin-j10vmo`), published without Donte's review; rotation ink_wash, stained_glass, paper_cutout, claymation. The last parable was Wed Dec 9, so they go out Fri/Sun/Mon/Wed Dec 11-16. The next four in the backlog held two Book of Mormon stories (No. 26, 27); taken in order. No. 26 rendered at 132 MB and was re-encoded (crf 23) to 16.6 MB. Metricool again returned "not found" for the first media link right after the Vercel deploy; a retry a minute later worked.
- No. 28-31 are the Dec 12 scheduled weekly run (branch `claude/stoic-rubin-a2hzpp`), the first under the growth rules (55-59 spoken words, 20.6-24.6 s, outcome-first hooks, "Comment [WORD] if..." ending), published without Donte's review; rotation ink_wash, stained_glass, paper_cutout, claymation. The last parable was Wed Dec 16, so they go out Fri/Sun/Mon/Wed Dec 18-23. The next four in the backlog held two Book of Mormon stories (No. 28, 30); taken in order. `hf/build.py` now takes `send_at` in `@config` (spoken words that start the send line; "Comment" for the new ending, with `question` "" and `question_at` "Comment"). No. 31 was re-voiced with a pause after "Jesus puts it plainly." so the KJV quote starts after second 5. No. 30 rendered at 77 MB and was re-encoded (crf 23) to 9.6 MB. Don't give episode elements ids `ln0`, `ln1`...: the kit uses them for caption lines. The loop rule (5) isn't met yet: every episode still opens on navy and ends on cream.
- No. 32-35 are the Dec 19 scheduled weekly run (branch `claude/stoic-rubin-e6oqyp`), published without Donte's review; rotation ink_wash, stained_glass, paper_cutout, claymation. The last parable was Wed Dec 23, so they go out Fri/Sun/Mon/Wed Dec 25-30. The next four in the backlog had no Book of Mormon story, so the fourth (Know the state of thy flocks) was swapped for Ammon the servant. No. 33 first voiced at 25.7 s; "Just a foundation." was cut and it was re-voiced (21.3 s). No. 35 rendered at 25.07 s (trailing silence) and was trimmed to 24.9 s. No. 34 rendered at 22.8 MB and was re-encoded (crf 23) to 4.2 MB. Hooks follow No. 27's pattern (the strange outcome first, no source name).
- No. 36-39 are the Dec 26 scheduled weekly run (branch `claude/stoic-rubin-mcin2x`), published without Donte's review; rotation ink_wash, stained_glass, paper_cutout, claymation. The last parable was Wed Dec 30, so they go out Fri/Sun/Mon/Wed Jan 1-6. The next four in the backlog held one Book of Mormon story (No. 39); taken in order. 56-60 spoken words. Hooks open on an object and an event, after No. 32. No. 37 says "obscure men" for the KJV's "mean men" (Proverbs 22:29). To clear the hook card before a scene change, tween `#hook` to opacity 0 in the episode's `@js`.
- No. 40-43 are the Jan 2 scheduled weekly run (branch `claude/stoic-rubin-rrqj5x`), published without Donte's review; rotation ink_wash, stained_glass, paper_cutout, claymation. The last parable was Wed Jan 6, so they go out Fri/Sun/Mon/Wed Jan 8-13. The next four in the backlog held one Book of Mormon story (No. 43); taken in order. 55-59 spoken words. Hooks show one thing going wrong, after No. 32. No. 43 first voiced at 26.6 s; "And he tells them: you saw it yourselves." became "And they all saw it." and it was re-voiced (22.2 s). No. 41 uses glass hand symbols (gold builds, red pulls down).

## Numbers
Added by each weekly run (step a2). Skip = % who swiped away in the first 3 s; watch = average seconds watched.

| No. | Posted | Length | Views | Watch | Skip | Comments | Shares |
|---|---|---|---|---|---|---|---|
| 12 | Nov 20 | 30.9 s | 192 | 6.7 s | 74% | 0 | 0 |
| 13 | Nov 22 | 37.6 s | 167 | 10.8 s | 41% | 0 | 0 |
| 14 | Nov 23 | 35.0 s | 87 | 5.1 s | 63% | 0 | 0 |
| 15 | Nov 25 | 35.4 s | 144 | 9.0 s | 54% | 0 | 0 |
| 16 | Nov 27 | 30.8 s | 137 | 5.3 s | 67% | 0 | 3 |
| 17 | Nov 29 | 33.2 s | 157 | 8.3 s | 52% | 0 | 1 |
| 18 | Nov 30 | 35.2 s | 102 | 8.8 s | 58% | 0 | 0 |
| 19 | Dec 2 | 36.8 s | 182 | 13.1 s | 43% | 0 | 2 |
| 20 | Dec 4 | 32.6 s | 140 | 7.6 s | 56% | 0 | 0 |
| 21 | Dec 6 | 41.0 s | 280 | 9.2 s | 47% | 0 | 0 |
| 22 | Dec 7 | 37.5 s | 105 | 8.3 s | 65% | 0 | 2 |
| 23 | Dec 9 | 37.5 s | 186 | 10.4 s | 41% | 0 | 0 |
| 24 | Dec 11 | 34.0 s | 6 | 15.6 s | n/a | 0 | 0 |
| 25 | Dec 13 | 31.2 s | 406 | 6.5 s | 61% | 0 | 0 |
| 26 | Dec 14 | 37.5 s | 24 | 6.9 s | 64% | 0 | 0 |
| 27 | Dec 16 | 32.9 s | 47 | 4.2 s | 57% | 0 | 0 |
| 28 | Dec 18 | 22.7 s | 99 | 5.6 s | 57% | 0 | 0 |
| 29 | Dec 20 | 24.6 s | 46 | 4.0 s | 49% | 0 | 0 |
| 30 | Dec 21 | 24.2 s | 64 | 6.2 s | 62% | 0 | 13 |
| 31 | Dec 23 | 20.6 s | 63 | 5.6 s | 65% | 0 | 0 |
| 32 | Dec 25 | 20.4 s | 138 | 7.0 s | 46% | 0 | 0 |
| 33 | Dec 27 | 22.2 s | 36 | 4.2 s | 78% | 0 | 0 |
| 34 | Dec 28 | 23.4 s | 48 | 4.7 s | 62% | 0 | 0 |
| 35 | Dec 30 | 24.9 s | 14 | 4.7 s | 62% | 0 | 0 |
| 36 | Jan 1 | 21.6 s | 5 | 11.4 s | 33% | 0 | 0 |

No. 24-27 (Dec 11-16) were made before the growth rules; they are the "before" batch to compare No. 28 onward against.
No. 24 shows only 6 views and no skip rate (Metricool, Dec 19); likely a delivery or data problem, so leave it out of comparisons. No. 28 was re-read in the Dec 26 run. No. 32 had one day of data then; re-read it next week. Dec 26 reading of No. 28-32: the hook that shows one concrete thing going wrong (No. 32, "One swing, and a tool that isn't his sinks in the river.") skips least at 45%; the abstract principle (No. 31, "The small job decides whether you ever get the big one.") skips most at 65%. Open on an object and an event, not a rule.
Jan 2 reading: No. 32 was re-read (46%, still the best hook with real views). Worst is No. 33 at 78% ("The same hands that lay the first stone are promised the last one."): a promise stated in the abstract, with nothing going wrong. No. 35 (14 views) and No. 36 (5 views, one day old) are too small to judge; re-read both next week. Views since Dec 27 are low (5-48 a reel).

## Story backlog
Roughly one Book of Mormon story in every four. References checked against `scripture/`.

| Story | Reference | The builder's turn (draft angle) |
|---|---|---|
| Iron sharpeneth iron | Proverbs 27:17 | "Iron sharpeneth iron; so a man sharpeneth the countenance of his friend." Keep people around who sharpen you. |
| Isaac digs again | Genesis 26:15-22 | The Philistines had stopped his father's wells with earth. Isaac digs them again; herdmen strive over two new wells, so he digs another, and they strive not. Rehoboth: "now the LORD hath made room for us." Dig the next well instead of fighting over the last one. |
| **The title of liberty** (BoM) | Alma 46:11-13 | Moroni rends his coat, writes on a piece of it what they are defending, and fastens it on the end of a pole. Write down what you're building for and put it where people can see it. |
| One more year for the fig tree | Luke 13:6-9 | Three years, no fruit: "cut it down." The dresser asks for this year also, "till I shall dig about it, and dung it." Give it one more season of real work, with a deadline. |
| Two are better than one | Ecclesiastes 4:9-12 | "If they fall, the one will lift up his fellow"; "a threefold cord is not quickly broken." Don't build alone. |
| The bag with holes | Haggai 1:5-8 | "He that earneth wages earneth wages to put it into a bag with holes." "Consider your ways. Go up to the mountain, and bring wood, and build the house." Find the leak, then build what matters. |
| Go again seven times | 1 Kings 18:41-45 | The servant looks toward the sea and there is nothing. Elijah: "Go again seven times." At the seventh, a little cloud like a man's hand, then a great rain. Check again. |
| **Nephi works the timbers** (BoM) | 1 Nephi 18:1-4 | The Lord shows him "from time to time" how to work the timbers; he goes into the mount oft. When it's finished, his brethren see that it is good. You get the next step, not the whole plan. |
| Around the wall | Joshua 6:3-20 | Once a day for six days, seven times on the seventh, then the shout and the wall falls down flat. Keep going round before anything moves. |
Add new ideas at the bottom; mark a story done by moving it to the episode log.

**Keep the backlog stocked (every weekly run):** before writing narrations, if fewer than eight stories would remain after this run's four, add new ones to the bottom until at least eight remain: stories that fit the series (a concrete action a builder can learn from), every reference checked with `verse.py`, about one in four from the Book of Mormon, no story already in the episode log. Name the added stories in the report.

## Captions
- 1-3 lines, include the scripture reference, e.g. `(Luke 14:28–30)`. End on the spoken comment prompt, e.g. `Comment ROCK if you're building on something solid.`
- Instagram: at most 5 hashtags. In use: `#ParablesForBuilders #Bible` (or `#BookOfMormon`) `#faith #faithandwork #christianentrepreneur`.
- Facebook: the same text with no hashtags.
- No "link in bio".

## Metricool
- Brand **6944613** ("talentsandtitles"), timezone America/Los_Angeles, Instagram `talentsandtitles` and the Facebook page.
- Posting slots: **Monday, Wednesday, Friday, Sunday at 10:00 AM Pacific.** Each episode is two posts: an Instagram Reel (shown on feed, marked AI-generated) and a Facebook Reel.
- Metricool keeps its own copy of the video, so old files in `public/reels/` can be deleted later.
