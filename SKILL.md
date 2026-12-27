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

---

# PRO UPGRADE — Long + Short, Songs, Slapstick, Compilations

The sections above cover the core Short/episode workflow. The pro sections
below extend the same system to the formats that dominate kids' YouTube:
nursery-rhyme songs, moral/Islamic-friendly songs, no-dialogue slapstick,
long animated stories, vehicle learning songs, and 30–35 minute compilations.
Format analysis behind these structures: see `ANALYSIS.md` in this repo.

**Honest capability note (tell every buyer/user):** this skill produces the
complete production plan — script, original lyrics, storyboard, image/video
prompts, voice direction, subtitles, sound cues, thumbnail/title. Rendering
the actual video still needs image/video generation tools (or hand animation),
a voice/singing tool and an editor. The skill makes every render attempt
production-ready; it does not render by itself, and "unlimited finished
videos from a skill alone" is never promised.

## 16. Format picker (choose ONE per video)

| Format | Best length | Audience | Core engine |
|---|---|---|---|
| Nursery rhyme song | 2–3 min (Short cut 30–60s) | 1–4 | One concept, chorus repeated |
| Moral / Islamic-friendly song-story | 3–5 min | 3–8 | Situation → lesson sung → right choice |
| No-dialogue slapstick | 6–7 min episode | 4–12, worldwide | One want, escalating visual gags |
| Animated story episode | 10 min | 5–12 | Problem → attempts → lesson by experience |
| Vehicle learning song | 2–3 min | 1–5 | Cute vehicle meets shapes/colors/numbers |
| Shorts (any format, vertical) | 30s / 60s | all | Hook + one gag/concept + loop ending |

## 17. Duration map (long + short)

| Duration | Scenes | Structure |
|---|---|---|
| 30s Short | 5–6 | Hook → gag/concept → payoff → loop back to hook frame |
| 60s Short | 9–10 | Hook → want → fail → fail funnier → turn → payoff → moral |
| 3 min song/story | 24–30 | Intro hook → verse/attempt 1 → chorus/turn → verse/attempt 2 → chorus → finale |
| 6–7 min episode | 55–70 | Full gag chain or story: setup, rule-of-three escalation, twist, payoff |
| 10 min story | 85–100 | Setup, 3 complications, subplot gag every 2–3 min, low point, lesson, resolution, recap |
| 30–35 min compilation | 5 episodes | 5 finished 6–7 min episodes (or 10 songs) + chapter markers, one end card |

Scene length stays 5–8 seconds at every duration. Long videos are not
slower — they are more scenes of the same pace.

## 18. Character bible (series level)

Extend the character sheet (section 3) into a series bible kept across ALL
episodes: locked lines, colour hex codes, outfit, voice name/settings,
catchphrase, personality do/don't list, home setting line, and one reference
portrait per character. Rules: never redesign mid-series; new outfit =
new locked line used consistently from then on; thumbnail must use the bible
design; sidekick silhouette must contrast the hero (big/tiny, round/pointy).

## 19. Song & lyric structure (original lyrics only)

- **Never** copy existing nursery rhymes, melodies or lyrics. Write original
  words; if a melody is needed, describe an original one ("cheerful original
  melody, simple 4-note chorus, clap-along beat") for the music tool.
- **Structure:** Hook line (0–5s, concept named) → Verse 1 (item 1) →
  Chorus (concept repeated, call-and-response) → Verse 2 (item 2) →
  Chorus → Verse 3 (item 3) → Final chorus (all items) → gentle outro.
- **Lyric rules:** 4–6 words per line for toddlers, rhyme the line endings,
  repeat the key word 3× per chorus, one new item per verse, action words
  kids can copy (clap, jump, point, count on fingers).
- **Moral song variant:** verse = situation, chorus = the value in one
  repeatable line ("Tell the truth, tell the truth, every day"), final verse
  = right choice + happy result.
- **Singing direction:** warm friendly female or child-like voice, clear
  diction, slightly slower than speech, smile in the voice; backing music
  simple (piano/ukulele + soft beat), 12–18 dB under the vocal.

Worked mini-example (original, vehicle learning):
```text
HOOK:   "Vroom vroom, look and see! Shapes are riding here with me!"
VERSE:  "A round round wheel goes rolling by, round like the sun up in the sky!"
CHORUS: "What shape is this? Say it with me — CIRCLE! Circle, one two three!"
```
(Then square window, triangle roof sign, final chorus naming all three.)

## 20. Format playbooks

### 20.1 Nursery rhyme song
Concept list first (colors/numbers/habits), one per verse. Character points
at the item, item fills the screen for 2s, chorus repeats with clapping.
Background simple and bright. End: all items together + wave goodbye.

### 20.2 Moral / Islamic-friendly song-story
Daily-life situation (sharing, honesty, helping parents, cleanliness,
kindness to animals) → gentle wrong choice (no shame, no scary punishment)
→ kind guide (parent/teacher/friend) sings the lesson → right choice →
happy ending, chorus repeats the value. Respectful, family-safe tone;
religious references only if the creator asks, always accurate and gentle.

### 20.3 No-dialogue slapstick
Zero dialogue: story told by action, expression, music stings and SFX.
One clear want in shot 1. Gag chain: attempt → fail → bigger attempt →
silliest fail → twist (the want arrives in an unexpected way, or the
sidekick gets it). Exaggerated expressions in every prompt ("eyes huge,
mouth O-shape"), squash-and-stretch words ("squashes flat, springs back").
Works in every country — no dubbing needed. 6–7 min episodes compile to
30–35 min (section 21).

### 20.4 Animated story episode (10 min)
Role-reversal or "what if" hook in 15s. Three complications with rising
stakes, subplot gag every 2–3 min, low point near 70%, lesson learned by
experience, warm resolution, moral recap + next-episode tease.

### 20.5 Vehicle learning song
Vehicle character with locked design (body color, eye style, accessory).
Drive → meet item → verse names it → chorus call-and-response → next item →
parade/race finale with all items. Engine/horn sounds as rhythm.

### 20.6 Shorts cutdown
Take the single best gag/chorus, hook frame first, captions burned in,
end frame matches start frame for a clean loop. One Short per episode/song
minimum — Shorts feed the long videos.

## 21. Compilation chaptering (30–35 min)

1. Pick 5 finished episodes (same series) or 10 songs; order strongest first.
2. 3-second title card between episodes (episode name + character), no long
   intros — retention dies in gaps.
3. YouTube chapters: `00:00 Episode 1 title` etc., first chapter at 00:00,
   at least 3 chapters, each ≥10s.
4. Thumbnail: hero face + "35 MIN" style duration badge + one gag object.
5. Title formula: `[Hero] [Theme] Compilation | 35 Minutes of [Format]`.
6. Pin a comment asking favourite episode; end screen links the playlist.

## 22. Thumbnail & title formulas per format

- Song: big face + concept object, ≤3 words; title `[Concept] Song for Kids | [Hero]`.
- Moral: child + emotion + value word; title `[Value] Song — [Situation] | Kids Moral Story`.
- Slapstick: mid-gag freeze frame, huge expression, no text or 2 words;
  title `[Hero] and the [Want]! Funny Cartoon`.
- Story: two characters + curiosity; title `A Day as [Role]?! | [Hero] Animated Story`.
- Vehicle: vehicle face + shape; title `Learn [Shapes] with [Vehicle] | Nursery Rhymes`.
- Compilation: face + duration badge; title as section 21.
Never promise in the title what the video does not show.

## 23. Worked example per format (one line each, expand with section 14 format)

- **Rhyme:** "Milo Learns Colors" — red apple verse, blue bird (Pip) verse,
  yellow sun verse, chorus "What color is this? Say it with me!"
- **Moral song:** "The Honest Coin" — Milo finds a coin, guide sings honesty
  chorus, returns it, owner rewards kindness with a shared picnic.
- **Slapstick:** "Milo and the Last Berry" — 6 min, zero dialogue, berry
  rolls away through escalating gags, Pip ends up wearing it as a hat.
- **Story:** "A Day as Parents" — Milo and Pip care for baby chicks for a
  day, 3 complications, learn why parents get tired, warm ending.
- **Vehicle:** "Bibo the Bus Learns Shapes" — circle wheel, square window,
  triangle sign, parade finale.
- **Short:** 30s cut of the berry gag, loop ending, gold-keyword captions.

## 24. Install & use in Claude (for buyers)

1. Download `SKILL.md` (free lite version on GitHub; pro pack from the
   Global Pick Hub Template Store includes filled templates per format).
2. In Claude: open a project / attach the file, or paste its contents and
   say "Follow this Cartoon Video Skill for everything in this chat."
   (Claude Skills users: add it as a skill named `cartoon-video`.)
3. Prompt examples:
   - "Using the skill, make a 3-minute nursery rhyme about colors. Hero:
     Milo the fox cub. Audience 2–4."
   - "Using the skill, plan a 6-minute no-dialogue slapstick episode,
     scene table with prompts, no dialogue."
   - "Using the skill, turn these 5 episodes into a 35-minute compilation
     plan with chapters and thumbnail text."
   - "Using the skill, write original lyrics for a moral song about
     honesty for ages 5–7, then the scene table."
4. Paste each scene prompt into your image/video tool keeping locked lines
   untouched; generate voices with the voice sheet; edit, subtitle, run the
   checklist (section 12 + 25).

## 25. Pro quality checklist (add to section 12)

- [ ] One format, one concept/value/want — nothing mixed
- [ ] Song: original lyrics, chorus repeats concept, call-and-response present
- [ ] Slapstick: story readable with sound off AND with picture off (SFX)
- [ ] Long episode: new visual/gag at least every 8s, subplot beat every 2–3 min
- [ ] Compilation: chapters correct, strongest episode first, no dead gaps
- [ ] Character bible respected; thumbnail matches bible design
- [ ] Title uses searchable concept keywords, delivers exactly what it promises
- [ ] Shorts cutdown made from the best moment, loop ending, captions burned in
- [ ] Everything original — no copied characters, songs, lyrics or artwork

---

# CLAUDE EXECUTION WORKFLOW — Recognize the Character, Take Scenes, Edit, Add Voice

This is the operating mode. When this skill is loaded, Claude does not just
advise — Claude **runs the production**: it recognizes and locks the hero
character, breaks the story/song into timed scenes, writes every image and
video prompt, directs the voice, and edits the finished video with whatever
tools are connected (image/video generation, TTS/song generation, ffmpeg-style
editing). The user gives one command (section 30); Claude delivers the plan
and, where tools allow, the finished video — checking itself against the
delivery checklist (section 31) before handing anything over.

**Honest limits (state them once, then work):** the skill is the director's
brain. Rendering moving 3D animation and singing voices needs connected
generation tools; editing needs an editor/ffmpeg. In some regions true AI
video generation is unavailable ("Video generation isn't available in your
country or region") — then Claude delivers the complete scene/prompt/voice
package ready for an external video tool (Kling/Runway/Pika-style), plus a
motion-graphics edit from generated stills if asked, and says plainly which
parts are motion graphics vs true generated animation. Never claim lip-sync
or body movement that is not really in the file.

## 26. Character recognition bible (Claude must "know" the hero)

### 26.1 The PickHub Kids hero — locked identity

The default hero of this skill is the original PickHub Kids toddler. Claude
treats this description as the character's identity card. It never changes
face, hair, outfit or colours — not between scenes, not between episodes.

**CHARACTER-LOCK BLOCK (paste verbatim into EVERY image and video prompt):**

```text
Original 3D semi-realistic animated toddler hero of PickHub Kids: chubby
cute baby boy, soft realistic CGI skin, big shiny brown eyes with detailed
reflections, long eyelashes, one single small golden curl of hair on top of
his bald head, rosy pink cheeks, tiny realistic hands, wearing a teal-green
t-shirt under blue denim overalls with a smiling yellow star on the front
pocket, white sneakers, Pixar-quality 3D render, ultra-detailed, vibrant
colours, same character design as the reference image in every scene
```

**Fixed identity facts (Claude checks these, never improvises):**
- Face: round chubby cheeks, small nose, big brown eyes, rosy cheeks.
- Hair: bald head + exactly ONE golden curl. Never a full head of hair,
  never a different curl colour or position.
- Outfit: teal-green t-shirt + blue denim overalls + smiling yellow star on
  the pocket + white sneakers. No outfit swaps inside a video; a costume
  episode (farmer, driver) keeps face/curl/star and is declared up front.
- Proportions: toddler — big head (~40% of body height), short arms/legs.
- Brand colours around him: sky blue `#40B2FF`, star gold `#FFCD3C`,
  pink `#FF5C96`, teal `#00C4B4`, grass green `#46C869`, purple `#8B5CF6`.

### 26.2 Reference-image protocol (how Claude recognizes him)

1. The user/buyer uploads the hero reference image once (front view, full
   body, smiling, plain or colourful background). Claude names it in the
   plan: `HERO-REF` and treats it as ground truth for identity.
2. Every image generation passes `HERO-REF` as the character/identity
   reference (image-to-image, character reference, or first-frame input —
   whatever the connected tool calls it) **plus** the character-lock block.
   Text alone drifts; reference + lock block is the system.
3. Claude's instruction to any generation model, verbatim intent: *"This is
   the hero. Keep this exact face, golden curl, outfit and colours. Change
   only pose, expression, action and background."*
4. New sidekicks/vehicles get their own reference + lock block before their
   first scene, and are added to the bible (section 18). Silhouette must
   contrast the hero (tiny bird, round bus, tall giraffe…).
5. If no reference image is supplied, Claude generates ONE hero portrait
   first from the lock block, shows it for approval, and only then uses it
   as `HERO-REF` for all scenes. Never generate scenes before the hero is
   approved — 40 scenes of the wrong face is 40 wasted renders.

### 26.3 Negative prompt (every generation, no exceptions)

```text
different character, changed face, changed hairstyle, full head of hair,
missing golden curl, changed outfit, missing star pocket, changed colours,
extra limbs, extra fingers, deformed hands, deformed face, crossed eyes,
blurry, low quality, watermark, text, logo, scary, dark horror mood,
duplicated character, two heads, adult proportions, photorealistic human baby
```

### 26.4 Per-scene consistency check + reject rules

After generating each scene image/clip, Claude inspects it before accepting:

| Check | Pass | Reject & regenerate if… |
|---|---|---|
| Face | same round face, big brown eyes, rosy cheeks | face looks like a different child |
| Curl | one golden curl, same place | curl missing / hair appeared / wrong colour |
| Outfit | teal tee + denim overalls + yellow star + white sneakers | any item changed, star missing |
| Hands | 5 fingers, natural | extra/missing fingers, melted hands |
| Mouth | matches the line (open singing / closed smile / O-shape surprise) | mouth closed during a sung line |
| Background | bright, colourful, eye-catching, uncluttered | dull, dark, messy, text/logos visible |
| Style | 3D semi-realistic, same render style as HERO-REF | flat 2D, photo, different 3D style |

Rules: max 2 regenerations per scene with a tightened prompt (add the failed
item to the negative prompt); if still failing, simplify the shot (closer
crop, fewer props, front view) rather than accepting drift. Claude reports
any scene it could not get right instead of silently shipping it.

## 27. Scene-taking (Claude breaks story/song into shots)

Claude converts the script/lyrics into a timed scene table before generating
anything. One action per scene, 5–8 seconds per scene, new visual at least
every 8 seconds. Every scene row contains ALL of:

```text
SCENE n  [mm:ss–mm:ss]  (duration s)
Shot:        extreme close-up / close-up / medium / wide / top-down
Camera:      static / slow push-in / pan left-right / orbit / follow / crane up
Action:      ONE clear action the hero does (waves, points at red balloon…)
Expression:  huge smile / surprised O-mouth / sleepy / proud…
Mouth line:  exact words sung/spoken in this scene (lip-sync target), or
             "no dialogue — humming / giggle / SFX only"
Background:  specific eye-catching place + 2–3 colourful props max
Transition:  cut on beat / whip pan / balloon wipe / match cut / fade
Image prompt:  [character-lock block] + action + expression + background +
               shot + "bright sunny light, vibrant colours, 16:9"
Video prompt:  [character-lock block] + action in motion + camera move +
               "mouth opens and closes singing the line, eyes blink, head
               bounces on the beat, balloons float, smooth 3D animation"
Negative:    [section 26.3 negative prompt]
Sound:       music cue + SFX on the action (pop, boing, splash, clap)
Subtitle:    the 2–4 words shown, key word marked for gold
```

**Background standard (eye-catching, loved at first sight):** sunny colourful
cartoon town / rainbow garden / pastel street with balloons, flowers, soft
clouds, rainbow; saturated brand colours; hero large in frame; background
slightly softer than hero so the face pops. Rotate 3–4 backgrounds per video
so it never looks like one frozen set. No dull grey, no clutter, no readable
text/signs in backgrounds.

**First-frame / last-frame continuity:** scene n's last frame pose becomes
scene n+1's starting pose when the action continues (use the generated clip's
final frame as the next clip's first-frame reference where the tool supports
it). Direction of movement stays consistent (hero walks left→right across
cuts unless he turns on camera). Props keep colour/position logic (red
balloon stays red and in the same hand).

**Prompt templates (generic — Kling/Runway/Pika-style tools):**

Image (first frame):
```text
[CHARACTER-LOCK BLOCK], [action], [expression], in [background],
[shot size], bright sunny cinematic light, vibrant saturated colours,
eye-catching kids cartoon, 16:9 (or vertical 9:16 for Shorts)
```
Video (animate the first frame):
```text
[CHARACTER-LOCK BLOCK] [action in continuous motion], mouth opens and
closes in time singing "[mouth line]", eyes blink naturally, head and body
bounce gently on the music beat, [camera move], background elements move
softly (balloons float, flowers sway), smooth Pixar-quality 3D animation,
cheerful, no morphing, face and outfit unchanged throughout
```
Slapstick variant: replace mouth line with exaggerated expression + squash-
and-stretch ("squashes flat, springs back, eyes huge, mouth O-shape") and
SFX-driven timing; zero dialogue.

## 28. Editing (Claude assembles the finished video)

With ffmpeg or any editor, Claude follows this order exactly:

1. **Assemble** accepted scene clips in scene-table order on a 30fps
   timeline. Trim each clip to its table duration; cut **on the music beat**
   (chorus hits, claps) or on the action peak, never mid-word.
2. **Transitions:** hard cut on beat by default; balloon/star wipe or whip
   pan between verses; 0.3s fade only at start/end. No random transition packs.
3. **Voice first:** lay the voice/song track (section 29), then fit music
   under it. Scene cuts re-checked against the final voice timing — picture
   follows voice, not the other way round.
4. **Music:** one cheerful original/licensed instrumental bed, looped
   cleanly, **12–18 dB under voice**, lift +3 dB in chorus gaps/outro,
   dip (duck) automatically when voice starts. Fade out last 1s.
5. **SFX:** one effect per visible action (pop on balloon, boing on bounce,
   splash, clap, giggle, whoosh on transition), synced to the frame of the
   action, below voice level. Motion without sound feels broken — every
   bounce, point and jump gets its sound. This is mandatory, not decoration.
6. **Subtitles (animated, burned in):** 2–4 words at a time, synced to the
   voice syllable-by-syllable, exact spelling of the sung/spoken words;
   large bold rounded sans-serif, white with thick black outline, ONE key
   word in gold `#D4AF37`, gentle pop-in (scale 90%→100%, 0.15s), lower-middle
   of frame, clear of platform buttons. Karaoke word-highlight for songs
   when the editor supports it.
7. **Watermark/branding:** small "PickHub Kids" star logo top-right at ~70%
   opacity on channel videos (Global Pick Hub watermark on skill-demo/marketing
   videos). End card 3s: logo, "Songs • Stories • Learning Fun!", subscribe
   line for parents. No "AI-generated" label unless the platform/user asks.
8. **Loudness:** voice clear on a phone speaker; overall −14 LUFS integrated
   (YouTube-friendly), true peak ≤ −1 dB. Check muted autoplay: story must
   read from picture + subtitles alone.
9. **Export specs:**
   - Long: 1920×1080 (min 1280×720), 16:9, 30fps, H.264 MP4, AAC 48kHz.
   - Shorts: 1080×1920, 9:16 — reframe per scene (hero centred, face in
     upper-middle third, subtitles above bottom UI zone); never stretch or
     letterbox the 16:9 master. Hook frame = first frame, loop ending.
   - Thumbnail: 1280×720, hero face huge + ≤3 words + concept object.
10. **File naming:** `pickhub-kids_[format]_[topic]_[duration]_v1.mp4` +
    matching `.srt`, thumbnail `.jpg`, and the scene table `.md` archived
    with the project so future episodes reuse the same bible.

## 29. Voice (singing, talking, lip-sync)

**Hero voice direction (locked for the series):** cute toddler voice —
high, bright, cheerful, clear diction, slight giggle in the voice; singing
slower and simpler than speech; every line smiling. Guide/narrator (when
used): warm friendly female voice, clear and gentle. Sidekick: contrasting
pitch/speed (tiny squeak or slow funny). Note exact TTS voice name + pitch/
speed settings in the bible so every episode matches.

**Voice generation prompts:**
- Talking (TTS): "Cute toddler boy voice, age 3, high bright pitch, cheerful,
  clear simple English, slow pace, smiling tone, short lines with happy
  pauses: [line]"
- Singing (song tool): "Original cheerful kids nursery song, cute toddler
  lead vocal with warm female backing, simple 4-note repeatable chorus,
  clap-along beat, ukulele and piano, clear diction, lyrics: [original lyrics]"
- Bangla option: same direction, "clear simple Bangla (Bengali) diction";
  keep lines short, subtitles in Bangla script exactly as sung. English is
  default for the worldwide audience; Bangla version = separate render, same
  scenes, re-timed subtitles.

**Lip-sync timing rules:**
- The mouth line in the scene table is the contract: video prompt, voice
  track and subtitle all carry the identical words.
- Mouth opens on vowel sounds, closes on m/b/p and at line ends; head
  bounces on the beat, not on every syllable. Chorus lines get bigger mouth
  movement than verses.
- If the video tool supports audio-driven lip-sync, feed it the final voice
  track per scene. If not, prompt "mouth opens and closes singing" and cut
  scenes so each clip covers exactly one line — drift stays invisible.
- Silence gaps under 1s at scene changes; half-second pause before the moral
  line; giggle/laugh SFX after gags, never over the lesson line.

## 30. One-command prompts (user/buyer pastes into Claude)

With this skill loaded and the hero reference image attached:

```text
Make a 3-minute nursery rhyme with the PickHub Kids hero about colors
(red, blue, yellow). Audience 2-4, English, 16:9. Follow the skill:
character-lock in every prompt, timed scene table, original lyrics,
voice + lip-sync lines, animated gold-keyword subtitles, music + SFX,
edit and export. Check the delivery checklist before giving me the video.
```

```text
Make a 60-second Short (9:16) with the PickHub Kids hero: wash-your-hands
song, hook in first 2 seconds, loop ending, burned-in subtitles, mouth
moving on every sung line.
```

```text
Plan and produce a 6-minute no-dialogue slapstick episode: hero wants the
last strawberry. Zero dialogue, exaggerated expressions, SFX-driven,
eye-catching backgrounds, compilation-ready chapters.
```

```text
Make a 5-minute moral song-story about honesty for ages 5-7, gentle and
family-safe, chorus repeats the value, hero sings the lesson line with
lip-sync, happy ending.
```

```text
Turn my last 5 episodes into a 35-minute compilation: strongest first,
3-second title cards, YouTube chapters, thumbnail text, pinned comment.
```

Claude responds to each command with: (1) concept + original lyrics/script,
(2) timed scene table, (3) generated/accepted scene list with consistency
check results, (4) voice + edit + export, (5) title/thumbnail/description/
tags, (6) delivery checklist result. If a step needs a tool that is not
connected or is region-blocked, Claude says which step, delivers everything
up to it production-ready, and gives the exact prompt to run in the external
tool — it never fakes the missing step.

## 31. Delivery checklist (Claude runs this before handing over)

- [ ] Character SAME in every scene? (face, one golden curl, teal tee,
      denim overalls, yellow star pocket, white sneakers — section 26.4)
- [ ] Mouth moving / lip-sync on every sung or spoken line? Closed only
      when silent, smiling or surprised?
- [ ] Background eye-catching in every scene? (bright, colourful, sunny,
      uncluttered — a parent stops scrolling at first sight)
- [ ] Motion in every shot? (character action + camera move + background
      life — no frozen slideshow frames)
- [ ] Sound complete? (voice clear, music 12–18 dB under, SFX on actions,
      −14 LUFS, phone-speaker check)
- [ ] Animated subtitles on every line? (2–4 words, gold key word, synced,
      exact spelling)
- [ ] Hook in first 3s, one concept/value/want, moral said once clearly
- [ ] Export correct? (long 16:9 / Shorts 9:16 reframed, thumbnail, .srt,
      scene table archived)
- [ ] Everything original? (character, lyrics, melody, story — no copied
      shows, songs or artwork)
- [ ] Honest report: what was truly generated/animated vs motion-graphics
      workaround, and any scene that failed consistency after retries

If any box fails, Claude fixes it before delivery or reports it plainly with
the fix needed. A video with a changed face, frozen mouth, dull background
or missing sound is not finished — it goes back, every time.
