# Cartoon Video Skill — Complete Production Playbook

An original, free, production-ready workflow for making a short cartoon video:
from a one-line idea to a scene-by-scene storyboard, dialogue, image/video
prompts, voice direction, subtitles, sound, thumbnail and title — ready to
render in any AI image/video tool or animate by hand.

Written for human creators and for AI assistants helping them. Use only
original, generic characters, settings and music. Never copy characters, art
styles, dialogue, logos or songs from existing shows, films or games.

**Golden rule:** consistency beats beauty. One slightly simple character who
looks identical in every scene is worth more than ten gorgeous scenes where
the hero keeps changing face, clothes and colours.

---

## 1. When to use this skill

Use it when:

- A creator wants a 30-second or 60-second cartoon (Shorts / Reels / TikTok),
  or a 3-minute / 5-minute cartoon episode (YouTube).
- The idea exists but the story, scenes, dialogue or prompts do not.
- Character consistency across scenes matters (same hero, same outfit, same
  sidekick, same setting) — which is almost always.
- The video must teach one clear lesson or moral without feeling like a lecture.
- A series is planned: this playbook's character sheet + voice sheet become the
  series bible, reused in every episode.

Do **not** use it to imitate a named existing cartoon, character or studio
style. If the request names one, keep the *structure* (short, funny, moral)
and invent original characters instead.

---

## 2. Inputs checklist (collect before writing anything)

Fill every row. If an input is missing, invent a simple original default,
write it down, and keep going — never stall the production for a missing name.

| # | Input | What "good" looks like | Example |
|---|-------|------------------------|---------|
| 1 | Hero name | Short, easy to say and subtitle | Milo |
| 2 | Hero type/species | One clear silhouette | small round fox cub |
| 3 | Hero signature | One unforgettable visual item | teal scarf |
| 4 | Sidekick name + type | Contrasts with hero in size/shape | Pip, tiny blue bird |
| 5 | Sidekick personality | Opposite energy to hero | nervous, funny, fast-talking |
| 6 | Setting | ONE main place, one sentence | sunny forest clearing, wooden bridge over a stream |
| 7 | Genre | Comedy / adventure / mystery / slice-of-life / educational | comedy-adventure |
| 8 | Audience age | 2–4, 5–7, 8–12, or family/all ages | 5–7 |
| 9 | Problem (hook) | Visible, physical, happens in shot 1 | the bridge planks are broken |
| 10 | Lesson / moral | One sentence a child can repeat | asking for help is brave |
| 11 | Duration | 30s / 60s / 3min / 5min | 60s |
| 12 | Aspect ratio | 9:16 vertical (Shorts) or 16:9 (episode) | 9:16 |
| 13 | Art style | One style phrase, reused verbatim | 2D flat cartoon, thick clean outlines, soft pastel colours |
| 14 | Voice plan | Who speaks: hero, sidekick, narrator, or silent + captions | hero + sidekick dialogue |
| 15 | Ending | Moral line + end card / subscribe line | "Subscribe for more" |

---

## 3. Character consistency system (the most important section)

Character drift — face, outfit or colours changing between scenes — is the
#1 reason AI cartoons look amateur. This system prevents it.

### 3.1 Character sheet fields (fill once per character, never edit mid-video)

```text
NAME:            Milo
TYPE/SPECIES:    small round orange fox cub
AGE FEEL:        about 6 years old, chubby toddler proportions
HEAD:            big round head, short snout, cream muzzle, small black nose
EYES:            big round amber eyes, white highlight dot top-left
EARS/HAIR:       two triangle ears, dark brown tips
BODY:            short round body, cream belly patch, short arms and legs
OUTFIT (LOCKED): teal knitted scarf, no other clothes
COLOURS (LOCKED): orange fur #F2994A, cream #FFF3E0, teal scarf #1F8A8A
SIGNATURE:       teal scarf always on, tail tip cream
PERSONALITY:     brave, cheerful, a little too confident
VOICE:           bright young voice, medium pitch, cheerful, medium pace
```

Fields that must exist for every character: name, type, age feel, head/face,
eyes, ears/hair, body proportions, outfit, exact colours (hex if possible),
one signature item, personality, voice.

### 3.2 The locked description line

Compress the sheet into ONE line. This exact line is pasted — never retyped,
never paraphrased — into every single prompt:

> Milo, a small round orange fox cub with a cream belly and cream tail tip,
> big round amber eyes, triangle ears with dark brown tips, wearing a teal
> knitted scarf, chubby toddler proportions

Rules:

1. **Copy-paste, never retype.** Retyping introduces small word changes, and
   small word changes produce a different character.
2. **Outfit lock:** same clothes, same colours, same accessories in every
   scene. If the story needs a costume change, treat it as a new locked line
   and use it consistently from that scene on.
3. **Colour lock:** name colours the same way every time ("teal scarf", not
   sometimes "green scarf"). Hex codes help tools that accept them.
4. **Proportion lock:** "chubby toddler proportions, big head, short legs"
   in every prompt stops the character growing up between scenes.
5. **Style lock:** the art-style phrase is also pasted verbatim
   (e.g. "2D flat cartoon style, thick clean outlines, soft pastel colours,
   bright natural light").
6. **Setting lock:** one setting sentence, reused; only camera angle changes.
7. Only these may change per scene: action, expression, pose, camera,
   lighting mood (slightly), and which characters are present.
8. If your tool supports a reference/seed image, generate ONE hero portrait
   first, approve it, and use it as the reference for every scene.

### 3.3 Negative prompt (paste into every generation)

```text
different character, changed outfit, changed colours, extra limbs, extra
fingers, deformed hands, deformed face, blurry, low quality, realistic photo,
3D render (unless 3D is the chosen style), watermark, text, logo, scary,
dark horror mood, duplicated character, two heads
```

Add project-specific negatives as needed (e.g. "no rain, no night" for a
sunny daytime episode). Keep the negative prompt identical across scenes too.

---

## 4. Story structure by duration

Every cartoon uses the same five beats — **Hook → Want → Fail → Turn →
Payoff** — stretched or compressed to fit the duration. One action per scene.
If a scene does not move a beat forward, cut it.

| Duration | Scenes | Scene length | Structure |
|----------|--------|--------------|-----------|
| **30s** (Short) | 5–6 | ~5s | Hook 0–3s · Want · Fail · Turn · Payoff + moral · end card |
| **60s** (Short) | 9–10 | ~6s | Hook · Want · Fail · Try again · Fail funnier · Turn (idea) · Teamwork · Payoff · moral · end card |
| **3 min** | 24–30 | 6–7s | Hook · setup · 3 attempts (easy → harder → silliest) · low point · lesson discovered · plan · teamwork montage · payoff · moral · end card |
| **5 min** | 40–50 | 6–7s | Hook · setup · subplot gag · 3–4 attempts with rising stakes · low point · lesson · plan · big teamwork sequence · payoff · celebration · moral recap · end card / next-episode tease |

Beat definitions:

1. **Hook (first 0–3 seconds):** a problem, surprise or funny image in the
   very first shot. No logos, no slow intro, no "hello friends" before the
   problem. The viewer must understand *something is wrong/funny* instantly.
2. **Want:** the hero tries the quick, easy, solo way — confidently.
3. **Fail:** the easy way fails in a funny, harmless, visual way. Nobody is
   hurt, nobody is mocked. Repeat with escalation for longer videos
   (rule of three: fail, fail bigger, fail silliest).
4. **Turn:** the sidekick, a friend, or the lesson itself shows a better way.
   The idea should come from character, not from nowhere.
5. **Payoff:** it works. Celebration, then the moral said ONCE in one short
   line, then a friendly end card.

Pacing rules:

- New visual information every 3–7 seconds; a static talking shot longer
  than ~7 seconds loses children and Shorts viewers.
- Alternate wide shots (where are we?) with close-ups (how do they feel?).
- The funniest or most surprising frame should be reachable as a thumbnail.
- End on energy: celebration, gag, or a question — never fade out mid-mood.

---

## 5. Dialogue rules

- **Short lines:** 3–8 words per line for ages 2–7; up to 12 words for 8–12.
  One idea per line. If a line needs a comma and "because", split it.
- **Age-appropriate words:** simple everyday vocabulary; explain any new word
  visually in the same scene. No slang that will date the video, no sarcasm
  for young audiences (they take it literally).
- **Show, don't tell:** "The bridge is broken!" while pointing at it beats a
  speech about bridges. Dialogue reacts to the picture; it does not replace it.
- **One speaker at a time.** No overlapping lines; leave a beat of silence
  (under 1 second) at each scene change so edits and subtitles breathe.
- **Catchphrase:** give the hero or sidekick one repeatable line
  ("Together we can!") — used at the Turn and again at the Payoff.
- **Moral line:** exactly one short sentence at the end, spoken by the hero,
  worded so a child can repeat it: "Asking for help is brave."
- **Read it aloud.** If you stumble, a voice actor/AI voice will too. If a
  line takes longer than the scene, cut words, not speed.
- Never claim a real person voiced, tested or endorsed anything.

Example exchange (age 5–7):

```text
MILO:  Oh no! The bridge is broken!
PIP:   We are stuck! Stuck, stuck, stuck!
MILO:  Easy. Watch this jump!
PIP:   Milo… that is very far…
MILO:  (splash) Okay. Not easy.
PIP:   Wait! Together! We can fix it together!
```

---

## 6. Per-scene prompt formula

Build every image/video prompt in this exact order:

```text
[LOCKED CHARACTER LINE(S)] + [ACTION + EXPRESSION] + [SETTING LINE] +
[CAMERA] + [LIGHTING] + [STYLE LINE] + [CONSISTENCY REMINDER]
Negative: [NEGATIVE PROMPT]
```

Worked example:

```text
Milo, a small round orange fox cub with a cream belly and cream tail tip,
big round amber eyes, triangle ears with dark brown tips, wearing a teal
knitted scarf, chubby toddler proportions, and Pip, a tiny round blue bird
with a yellow cap and small orange beak, standing at the edge of a broken
wooden bridge, Milo pointing with a surprised open-mouth expression, Pip
flapping worriedly, in a sunny forest clearing with a wooden bridge over a
clear stream, wide shot, bright morning sunlight, soft shadows, 2D flat
cartoon style, thick clean outlines, soft pastel colours, same character
design as reference, vertical 9:16 composition.
Negative: different character, changed outfit, changed colours, extra limbs,
deformed hands, deformed face, blurry, watermark, text, logo, scary.
```

Prompt craft rules:

- **One action per prompt.** "Runs, jumps and swims" produces mush. Split.
- **Expression words are mandatory** every scene: surprised, determined,
  giggling, proud. Blank faces kill cartoons.
- **Hands/props:** name what each character holds, or say "empty hands".
  Unspecified hands invent objects.
- **Background discipline:** repeat the setting line; add "simple uncluttered
  background" if the tool over-decorates.
- **Aspect in words:** "vertical 9:16 composition, subject centred, headroom
  for subtitles at bottom" or "wide 16:9 composition".
- Generate 2–4 variants of the hero's first scene, pick the best, and use it
  as the reference/seed for all remaining scenes when the tool allows.

---

## 7. Camera moves table

| Shot / move | Use it for | Prompt words |
|-------------|------------|--------------|
| Wide / establishing | Opening, new place, teamwork | "wide shot, full bodies visible, setting clear" |
| Medium shot | Dialogue, most action | "medium shot, waist up, characters centred" |
| Close-up | Emotion, reaction, moral line | "close-up on face, big expressive eyes" |
| Extreme close-up | Tiny detail, funny gag | "extreme close-up, fills the frame" |
| Low angle | Hero feels brave/big | "low angle looking up, heroic pose" |
| High angle | Character feels small/stuck | "high angle looking down, small in frame" |
| Over-the-shoulder | Looking at the problem together | "over-the-shoulder shot toward the bridge" |
| Push-in / zoom in | Building surprise or determination | "slow push-in from medium to close-up" |
| Pull-back / zoom out | Reveal, payoff, celebration | "pull back to wide shot, everyone celebrating" |
| Pan left/right | Following a walk/run, showing distance | "smooth pan following the character" |
| Static + character moves | Cleanest AI animation, gags | "static camera, character moves within frame" |
| Handheld (gentle) | Energy, chase — use sparingly | "gentle handheld movement, playful energy" |

Default rhythm: wide → medium → close-up → medium → wide. Change shot size
every scene; never use the same framing three scenes in a row.

---

## 8. Voice direction

Write a voice sheet once; reuse for the whole series.

| Field | Hero example | Sidekick example |
|-------|--------------|------------------|
| Voice type | bright young voice | small squeaky comic voice |
| Pitch | medium | higher |
| Pace | medium, clear | faster, excited |
| Energy | cheerful, confident | nervous-funny, big reactions |
| Catchphrase | "Together we can!" | "Oh no, oh no, oh no!" |
| Never | shouting, sarcasm | crying for long, scary sounds |

- One voice per character for the entire series. Note the exact voice name/
  settings of your TTS or actor so episode 20 matches episode 1.
- Record/generate dialogue scene by scene, matching the scene timings.
- Leave under 1 second of silence at scene changes; trim long pauses inside
  lines (children lose the thread).
- Emotion tags per line help AI voices: `[excited]`, `[worried]`, `[proud]`.
- Music and effects sit **under** the voice, never competing with it
  (voice clearly loudest; music roughly 12–18 dB below dialogue).

---

## 9. Subtitle style

Subtitles are not decoration — most Shorts are first seen muted.

- **2–4 words at a time**, synced to the voice, exact spelling of the line.
- Large bold rounded sans-serif, white fill, thick black outline.
- **One key word highlighted in gold (#D4AF37)** per subtitle chunk — the
  emotional or lesson word ("brave", "together", "broken").
- Lower-middle of frame, clear of platform buttons, captions and the
  bottom/right UI zones. Keep faces unobstructed.
- Gentle pop-in animation; no flashing, no spinning, no karaoke chaos.
- Speaker change = new subtitle chunk. Sound-effect captions optional:
  `[splash!]`, `[giggling]`.
- Export a burned-in version for Shorts and, for episodes, also an `.srt`
  file so platforms can offer real captions.

---

## 10. Sound and music

- **Music:** one cheerful instrumental bed for the whole video (original or
  properly licensed — never a copied cartoon theme). Dip it under dialogue,
  lift it at the Payoff.
- **Natural sounds** sell the world: birds, stream water, footsteps, wood
  creaking. One or two per scene, matched to the visual.
- **Comic effects** sparingly: slide-whistle on a fall, soft "boing" on a
  bounce, pop on a surprise. One gag sound per fail is enough.
- **Silence is a tool:** cut music for half a second before the Turn idea or
  the moral line; the contrast makes viewers listen.
- Check loudness on a phone speaker: dialogue must be understandable at
  50% volume in a noisy room.

---

## 11. Thumbnail and title

**Thumbnail (episodes) / first frame (Shorts):**

- One big expressive face (surprised or laughing), one clear problem object,
  maximum 3 words of huge text ("BRIDGE BROKEN!"), high contrast, readable
  at postage-stamp size.
- Use the locked character design — thumbnail must match the video's hero.
- For Shorts, design scene 1 as the thumbnail: hook image + problem visible.

**Title formulas (pick one, keep under ~50 characters for Shorts):**

- `[Hero] and the [Problem]!` — "Milo and the Broken Bridge!"
- `Can [Hero] [Do the Thing]?` — "Can Milo Cross the Stream?"
- `[Lesson] — [Hero] Cartoon` — "Asking for Help Is Brave | Milo Cartoon"
- `Oh No! [Problem]!` — "Oh No! The Bridge Is Broken!"

Description: one sentence story + one sentence lesson + channel line.
Tags: character name, "cartoon for kids", lesson keyword, genre, duration
format (e.g. "short cartoon", "moral story"). No misleading titles — the
video must deliver exactly what the title promises.

---

## 12. Quality checklist (run before export, every time)

**Story**
- [ ] Hook/problem visible in the first 3 seconds
- [ ] Five beats present; every scene moves a beat forward
- [ ] Moral stated once, in one short line, at the end
- [ ] Ending has energy (celebration/gag/question) + end card

**Consistency**
- [ ] Locked character line pasted verbatim in every prompt
- [ ] Outfit, colours, proportions identical in every rendered scene
- [ ] Same setting, same style phrase, same negative prompt throughout
- [ ] Sidekick present where the script says; no duplicated characters

**Dialogue & voice**
- [ ] Lines 3–8 words (young audience), one speaker at a time
- [ ] Same voice per character as previous episodes
- [ ] Scene-change pauses under 1 second; no dead air inside lines

**Picture**
- [ ] Shot size changes every scene; faces expressive, not blank
- [ ] Hands/props correct; no extra limbs, no warped faces
- [ ] Correct aspect (9:16 or 16:9), subject clear of subtitle zone
- [ ] No text, logos, watermarks or copyrighted designs in frames

**Sound & subtitles**
- [ ] Dialogue loudest; music under voice; effects matched to visuals
- [ ] Subtitles on every spoken line: 2–4 words, white/black outline,
      gold (#D4AF37) key word, exact spelling
- [ ] Checked on a phone speaker and in muted autoplay

**Publish**
- [ ] Title delivers what the video shows; thumbnail readable small
- [ ] Description + tags include lesson keyword and character name
- [ ] End card: channel name + "Subscribe for more"

---

## 13. Common mistakes and fixes

| Mistake | Why it happens | Fix |
|---------|---------------|-----|
| Hero looks different each scene | Prompt paraphrased per scene | Paste the locked line verbatim; use a reference image |
| Outfit/colours drift | Colours named differently | Colour lock with exact names/hex in the sheet |
| Boring first 5 seconds | Intro before problem | Problem in shot 1; logo only on end card |
| Too much dialogue | Explaining instead of showing | 3–8 word lines; let the picture carry meaning |
| Mushy animation | 3 actions in one prompt | One action per scene/prompt |
| Blank faces | No expression words | Mandatory expression word every scene |
| Extra arms/fingers, warped hands | AI default | Negative prompt + "empty hands" or named prop |
| Background keeps changing | Setting not repeated | Setting lock line in every prompt |
| Moral feels like a lecture | Repeated/speechy moral | Say it once, short, after the fun payoff |
| Music drowns dialogue | Bed too loud | Music 12–18 dB under voice; phone-speaker check |
| Subtitles unreadable | Small, low, no outline | Big bold, thick outline, lower-middle, gold key word |
| Scary/unintended mood | "dark, dramatic" style words | Bright natural light, soft pastel, friendly mood words |
| Copyrighted look-alike | Naming an existing show/style | Original characters + generic style words only |
| Video feels slow at 3–5 min | One attempt stretched | Rule of three attempts + subplot gag + montage |

---

## 14. Example filled scene (copy this format)

```text
SCENE 4 — FAIL (0:18–0:24, ~6s)
Visual:    Milo leaps for the far bank, lands short in the shallow stream
           with a splash, teal scarf dripping. Pip flutters in circles above.
Dialogue:  MILO: "Okay… not easy."
           PIP:  "Wet fox! Wet fox!"
Camera:    Medium shot, static camera; splash toward camera for comedy.
Lighting:  Bright morning sunlight, sparkles on water.
Prompt:    Milo, a small round orange fox cub with a cream belly and cream
           tail tip, big round amber eyes, triangle ears with dark brown
           tips, wearing a teal knitted scarf, chubby toddler proportions,
           sitting in a shallow stream looking surprised and dripping wet,
           and Pip, a tiny round blue bird with a yellow cap and small
           orange beak, fluttering above him with a worried expression, in
           a sunny forest clearing with a wooden bridge over a clear
           stream, medium shot, bright morning sunlight, 2D flat cartoon
           style, thick clean outlines, soft pastel colours, same character
           design as reference, vertical 9:16 composition.
Negative:  different character, changed outfit, changed colours, extra
           limbs, deformed hands, deformed face, blurry, watermark, text,
           logo, scary, dark mood.
Voice:     Milo sheepish, slower; Pip fast and squeaky. Beat of silence
           after the splash before dialogue.
Subtitles: "Okay…" / "not EASY." (gold: EASY) · "Wet FOX!" / "Wet FOX!"
Sound:     Big friendly splash, music stops for half a second, birds return.
```

---

## 15. Output format (what a finished plan contains)

Deliver in this order:

1. Inputs summary (genre, audience, duration, aspect, lesson)
2. Character sheets + locked description lines + negative prompt
3. Five story beats mapped to scene numbers and timings
4. Numbered scene list — per scene: timing, visual, dialogue, camera,
   lighting, full prompt, negative prompt, voice note, subtitle chunks, sound
5. Voice sheet, subtitle style note, music/sound plan
6. Title options (3–5), thumbnail/first-frame description, description, tags
7. Quality checklist with any gaps flagged honestly

Free browser tool that generates this plan for you:
https://globalpickhub.github.io/cartoon-video-skill/
More creator templates: https://globalpickhub.github.io/template-store/
