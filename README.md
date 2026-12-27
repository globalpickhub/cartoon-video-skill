# Cartoon Video Skill

**Free storyboard, dialogue & scene-prompt generator for cartoon creators — right in your browser.**

▶️ **Use it live:** https://globalpickhub.github.io/cartoon-video-skill/

Built by [Global Pick Hub](https://github.com/globalpickhub) for creators making
cartoons for YouTube Shorts, Reels, TikTok and full episodes. This is the tool
we use ourselves — built to production quality, not a toy demo.

## What it does

Give it a hero, a sidekick, a setting, a problem and a lesson — plus genre,
audience age, duration (30s / 60s Shorts, 3 / 5 / 6–7 / 10 min episodes, 30–35 min compilations) and format (nursery rhyme song, moral/Islamic-friendly song-story, no-dialogue slapstick, animated story, vehicle learning song, Shorts cutdown), format (9:16 or 16:9)
and art style — and it builds a complete production plan:

- **Character sheet** — locked description lines (outfit, colours, proportions)
  pasted word-for-word into every prompt, so your hero looks identical in
  every scene. This solves the #1 AI-cartoon problem: character drift.
- **Negative prompt** — ready to paste into every generation (no extra limbs,
  no changed outfits, no watermarks, no scary mood).
- **Timed scene table** — scene count is automatic for your duration; every
  scene has timing, visual action, dialogue, camera note, a full
  ready-to-paste image/video prompt, negative prompt and sound cue.
- **Five-beat story** — Hook (problem in the first 3 seconds) → Want → Fail →
  Turn → Payoff, stretched correctly for Shorts and for 3–5 minute episodes,
  with genre-specific gags (comedy, adventure, mystery, educational,
  slice-of-life).
- **Voice direction** — pitch, pace, energy and catchphrases per character,
  plus dialogue-length rules matched to audience age (2–4, 5–7, 8–12, family).
- **Subtitle style** — 2–4 words at a time, white with thick black outline,
  one key word highlighted in gold (#D4AF37).
- **Title ideas, thumbnail guidance, description/tags and a quality
  checklist** — everything needed before you press render.
- **Character-lock block + reference protocol** — the exact locked identity
  text pasted into every image/video prompt, plus how to feed a hero reference
  image so Claude/the model recognizes the same character in every scene,
  with per-scene consistency checks and reject/regenerate rules.
- **Claude execution checklists** — scene-taking (shot, camera, mouth/lip-sync
  line, background, transition per scene), editing (beat cuts, animated
  gold-keyword subtitles, music under voice, SFX on every action, loudness,
  16:9 + 9:16 export) and voice (singing/talking direction, lip-sync timing,
  English/Bangla), plus a one-command prompt to paste into Claude.
- **Copy all** or **download the plan as a .txt file**. One-click example
  preset (Milo the fox cub & Pip the bird) shows a finished plan instantly.

## Demo video

`demo.mp4` in this repo is a 16:9 motion-graphics demo made with this
skill's own workflow (original character, animated subtitles, voiceover) —
see what a plan from this skill turns into.

## Format analysis

[ANALYSIS.md](ANALYSIS.md) breaks down what makes top kids' formats work —
nursery rhymes, moral songs, no-dialogue slapstick, long animated stories,
vehicle learning songs — and how this skill matches that quality bar with
100% original characters and songs. Honest note inside: a skill produces
scripts/storyboards/prompts; rendering needs image/video/voice tools.

## Use it in Claude

Download [SKILL.md](SKILL.md), attach it to a Claude project (or add it as a
Claude Skill named `cartoon-video`), attach your hero reference image, then
give ONE command, e.g. *"Make a 3-minute nursery rhyme with the PickHub Kids
hero about colors. Audience 2–4, English, 16:9. Follow the skill:
character-lock in every prompt, timed scene table, original lyrics, voice +
lip-sync lines, animated gold-keyword subtitles, music + SFX, edit and
export. Run the delivery checklist before giving me the video."*

Claude then runs the production itself: recognizes and locks the character
(same face, hair, outfit in every scene), takes the scenes, directs singing/
talking voice with mouth movement, edits with subtitles/music/SFX, and
self-checks before delivery. Honest limit: rendering and singing need
connected generation tools, and true AI video can be region-blocked — then
you get the complete production-ready package for an external video tool.
Full workflow: SKILL.md sections 24 and 26–31.

## SKILL.md — the full playbook

This repo also includes **[SKILL.md](SKILL.md)**, a complete professional
playbook a human creator or an AI assistant can follow end to end:

- Inputs checklist and character-consistency system (sheet fields, outfit /
  colour / proportion locks, negative prompts)
- Story structure by duration with scene counts and timings
- Dialogue rules by age, per-scene prompt formula, camera-moves table
- Voice direction, subtitle style, sound/music, thumbnail & title formulas
- Quality checklist, common-mistakes-and-fixes table, and a fully worked
  example scene
- **Claude execution workflow (sections 26–31):** character recognition
  bible with locked identity block + reference-image protocol, scene-taking
  templates for image/video generators, step-by-step editing, voice/lip-sync
  direction, one-command prompts, and a delivery checklist (same character?
  mouth moving? eye-catching background? motion + sound? subtitles?)

## Example

Input: hero **Milo** (small round orange fox cub, teal scarf), sidekick
**Pip** (tiny blue bird, yellow cap), setting *sunny forest clearing, wooden
bridge over a stream*, problem *the bridge planks are broken*, lesson
*asking for help is brave*, comedy, age 5–7, 60 seconds, 9:16.

Output: 10 timed scenes — hook at 0:00 with the broken bridge, Milo's failed
solo jump, Pip's "together!" idea, teamwork repair, payoff and moral — each
with dialogue, camera note and a copy-paste prompt repeating Milo's and Pip's
locked descriptions exactly. Press **Load example** in the tool to see it.

## How to use

1. Open the [live tool](https://globalpickhub.github.io/cartoon-video-skill/)
   (or open `index.html` locally — one file, no install, no account).
2. Fill in characters and story, or press **Load example** and edit.
3. Press **Generate full storyboard**, then **Copy all** or **Download .txt**.
4. Paste each scene prompt into your favourite image/video generator, keeping
   the locked character lines untouched. Generate dialogue with the voice
   notes, add gold-keyword subtitles, and run the quality checklist.

Everything runs locally in your browser — nothing is uploaded, nothing is
tracked.

## Want more templates?

Ready-made packs (10 cartoon storyboard templates, 3D product shot lists,
Shorts posting + subtitle pack) live in the Global Pick Hub Template Store:
**https://globalpickhub.github.io/template-store/**

## Contributing

Ideas and pull requests are welcome. If this saved you time, a ⭐ helps other
creators find it.

## License

MIT — free to use, modify and share. Original characters only: never copy
characters, styles or dialogue from existing shows.
