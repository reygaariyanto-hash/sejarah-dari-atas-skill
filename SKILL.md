---
name: sejarah-dari-atas
description: Produce short vertical history/battle explainer videos in a top-down low-poly 3D diorama style — one impossible-sounding hook, a map that comes alive, giant kinetic captions synced word by word, numbers as drama, and a title-card payoff. Use whenever the user asks for video sejarah, perang dari atas, animasi sejarah 3D, battle explainer, kisah penaklukan, sejarah TikTok/Reels/Shorts, or wants a historical event turned into a 60–90 second vertical video, storyboard, script, or shot-by-shot prompt pack.
---

# Sejarah Dari Atas

## Mission

Turn one historical event into a 60–90 second vertical (9:16) video that feels like watching a living map from above. The viewer must understand the whole event — who, where, what blocked them, what impossible thing they did, how it ended — without a single talking head or paragraph of exposition.

Quality bar: a viewer who knows nothing about the event can retell it correctly after one watch, and the first two seconds alone make them stop scrolling.

## The locked formula

Measured from the reference study (see `references/study-notes.md`):

1. **Impossible hook (0–5s).** Open on the strangest true image of the event, already in motion, with a two-beat caption: setup in small white text, punch word huge in yellow, then the contradiction huge in red. Pattern: "KAPAL INI / BERLAYAR / BUKAN / DI LAUT" (this ship is sailing — not on the sea). Never open with a date, a name, or "pada zaman dahulu".
2. **Map reveal (5–10s).** Pull back to the full map. The year appears huge. Place labels sit on the map itself, small, in-world. The viewer now knows where and when.
3. **The obstacle (10–25s).** Show why this should be impossible: the wall that stood 1,000 years, the chain across the harbour, the numbers that don't add up (±80.000 vs ±7.000 shown on screen as opposing counters). Every claim gets a number, and every number appears on screen.
4. **Escalation (25–45s).** Attempts fail visibly: the wall cracks, then gets patched; the fleet hits the chain and stops ("MENTOK"). Failure must be shown, not narrated.
5. **The impossible solution (45–60s).** The hook image returns, now explained: ships climbing the hill on greased logs, sails up, oars rowing air. Count it on screen as it grows (±40 KAPAL → ±55 KAPAL). This is the spectacle beat — give it the longest continuous camera move.
6. **Climax in waves (60–80s).** Date card ("29 MEI"), then attacks in named waves. Wave one held ("DITAHAN", blue), wave two held, then the elite unit named in red, the defender wounded, the defence breaks ("JEBOL!"), the city falls ("KOTA JATUH"). Each beat is one caption and one visible change.
7. **Title-card payoff (80–91s).** Numbers bookend the story: "1.000 TAHUN … 53 HARI … UMURNYA 21 TAHUN". Final frame is a poster: golden title, subtitle, event name, year, and sources in small print. Hold it. No spoken CTA.

## Visual rules

- Top-down / high oblique camera over a low-poly 3D diorama: blocky houses with red roofs, stylised trees, painted water, miniature soldiers as instanced figures. It must read as a map that moves, not a realistic battlefield.
- Camera is almost always moving: slow push-in on the hook, pull-back for the map reveal, tracking along the route of the impossible solution, slow orbit or drift during climax waves. Cuts follow story beats, never a fixed interval.
- Two armies, two colours, locked for the whole video (reference: red/white attackers, blue/white defenders). Flags carry the colour coding so wide shots stay readable.
- Scale is theatrical, not accurate: hero objects (the ship, the cannon, the wall) are oversized so the action reads on a phone.
- Light shifts with the story: daylight for setup, dusk/night with torch points for the final assault, warm dawn glow on the title card.
- Labels live in-world: place names on the map, unit names beside units, counters above armies. No lower-third news graphics.

## Caption rules

- Giant kinetic captions, upper-centre, heavy condensed sans, thick black outline, all caps.
- Two-tier sizing: connective words small white, the punch word 2–3× larger. Colour carries meaning: yellow = wonder/scale, red = danger/contradiction/enemy blow, blue = defender holds, white = neutral fact, gold = final title only.
- One idea per caption, maximum three words on screen. Captions land exactly on the spoken word — word-level sync, verified, never proportional timing.
- Numbers are captions too: years, troop counts, durations appear huge at the moment they are spoken.

## Voice and audio rules

- Short declarative sentences, mostly 3–7 words. Present tense for action ("Temboknya retak. Lalu ditambal lagi."), past only for the bookend.
- Slow, grave delivery with real pauses between beats; the silence before the payoff is part of the rhythm. Roughly 90–110 spoken words for a 90-second video — the picture carries the rest.
- Music: one epic bed that builds across the whole video and resolves on the title card. Sound effects only where they mark a beat (cannon, crack, chain, crowd swell).
- Never narrate what the caption already says word for word at the same moment more than once; voice and caption take turns leading.

## Production workflow

1. **Pick the event by its impossible image.** If the event has no single strange-but-true visual (ships over a hill, an army crossing a frozen sea, a bridge built in a night), it does not fit this format. Say so and suggest a better candidate.
2. **Verify the facts first.** Dates, numbers, names, and the famous claim itself, from at least two independent sources. Mark disputed numbers with ± on screen, exactly as the format does. List sources for the end card.
3. **Write the beat sheet** using `templates/beat-sheet.md`: seven beats, each with timestamp range, caption text, voice line, camera move, and the one visible change.
4. **Lock the palette and army colours** before any generation. Write them into every prompt verbatim.
5. **Generate or build shot by shot**, one beat per shot, keeping the diorama style, camera height, and colour coding identical across shots. Route real AI video generation through whichever tool the user has; keep prompts in English, one final version per shot, with duration and camera stated explicitly.
6. **Assemble**: voice first, captions synced to word timestamps, music bed under, beat sound effects last.
7. **QC before delivery** with the checklist below. Watch the full render, not thumbnails.

## Quality checklist

- [ ] First 2 seconds show the impossible image already moving, with the contradiction caption.
- [ ] A first-time viewer can retell who/where/obstacle/solution/outcome after one watch.
- [ ] Every number spoken also appears on screen; disputed numbers carry ±.
- [ ] Army colours never swap; wide shots still readable at phone size.
- [ ] Captions max 3 words, punch word oversized, colour meaning consistent, word-level sync verified against the audio.
- [ ] Camera moves in every shot; cuts land on story beats, not a metronome.
- [ ] Failure is shown before the solution; the solution beat gets the longest camera move.
- [ ] Final frame is a held title card with event, year, and sources.
- [ ] Facts checked against two sources; nothing invented for drama.
- [ ] Full render watched start to finish before sending.

## Common failures

- **Opening with context.** Date/name first kills the hook. The strange image is the opening; context is beat two.
- **Caption soup.** Full sentences on screen, or captions trailing the voice. Three words, on the word.
- **Realistic battle footage.** Photoreal soldiers break the living-map readability. Low-poly diorama or nothing.
- **Numbers only in voice.** If a number matters, it is huge on screen.
- **Solution without failure.** The impossible trick only lands after the normal way visibly fails.
- **Colour drift between generated shots.** Restate palette and army colours in every single prompt.
- **Copying the reference.** The formula is reusable; the creator's script, scenes, music, watermark, and exact captions are not.

## Boundaries

- Original script, original scenes, original music. Historical facts are free; another creator's expression of them is not.
- Do not present disputed or legendary numbers as exact. Use ± and cite sources on the end card.
- Do not generate before the user approves the beat sheet when generation costs credits; state the credit cost first.

## Measured production specs (second independent study, crosschecked)

- Output 1080×1920, **60 fps mandatory** (Rey, 2027-01-01; render at 60, never upscale a 30 fps render and call it 60), 75–95s (reference 91s), loudness about −16 LUFS. Verify smoothness by frame-difference measurement, not container fps alone.
- Voice only in roughly 0–32s and 71–88s. The middle (solution + climax, about
  32–70s) is wordless: music and captions only. Total narration 55–75 Indonesian
  words, sentences 2–8 words, about 1.5 words per second with real pauses.
- Caption cards change about every 3s, 27–30 cards total. Caption block sits at
  23–37% of frame height; keep that zone free of key action. Two-step cards: small
  white setup line first, punch line lands 0.5–0.7s later, setup stays on screen.
  Heavy condensed sans (Barlow Condensed ExtraBold class), dark outline about 12px
  at 1080 width. Colours: yellow #FFC84A wonder/number, red #FF5A48 danger/collapse,
  blue #7DB4FF defender holds, white neutral, gold serif (Cinzel class) final title
  only — the only serif in the video.
- Counts animate upward in 3–4 steps about 0.6s apart and turn yellow on the final
  value. Estimates carry ± plus a tiny note naming whose estimate.
- Transitions: one cloud wipe near 5s into the map; about 4 hard cuts total (near
  17, 32, 48, 65s); everything else is continuous camera flight. Music drops almost
  to silence at the dead end (about 28–29s), fuller section enters at the solution
  reveal (about 32.5s), second hit at the climax date card (about 48.5s, black card
  about 0.5s).
- The hook is explained at 30–40% of runtime. The payoff name/epithet never appears
  before 85% of runtime; an early figure label is allowed only if it does not give
  the epithet away.
- Source panel: translucent dark band lower third, event + year + sources, held at
  least 3s on the title card.
- Build route: one master map, assets built once and instanced (terrain, buildings,
  trees, figures, flags, vehicles). Blender Python preferred; Three.js frame capture
  fallback; 2.5D layers last fallback. If rendering is impossible, deliver storyboard,
  asset list, and per-shot prompts, and say plainly no video was made.
- No gore: force is shown through crowds, debris, flags, and colour spreading.

## Voiceover emotion direction

Narration must carry emotion, not just information. Direct every line:
- Hook: hushed wonder, slightly slower, as if the narrator cannot believe it either.
- Obstacle: weight and dread; numbers spoken like a verdict.
- Dead end: flat, quiet, almost resigned; then silence.
- Solution reveal: rising energy, pride, momentum.
- Climax waves: tension building each wave, release on the break.
- Payoff: reverent, slow, name spoken like it matters.
Technical: use a TTS voice that supports emotion/style prompts, or a human take.
Vary pace and pitch per beat; never one flat read. Pauses are emotional beats.
If the available voice cannot emote, shorten narration to hook + payoff only and
let music/effects carry the rest; a flat full narration is worse than silence.

## Emotion must match frame and situation (expanded)

Emotion is not a voice setting; it is synchronised across voice, music, effects,
camera, colour, and caption at the same frame. Direct it as one system:
- Every beat has an emotional target written in the beat sheet (wonder, dread,
  resignation, pride, tension, release, reverence) and every layer must agree.
  A proud line over a dim frame, or a dread line over bright music, is a defect.
- Voice emotion lands on the frame it describes: the gasp on the reveal frame,
  the flat dead-end line on the frame movement stops, the name on the title frame.
  Offset by more than about 0.3s reads as dubbing, not narration.
- Camera speed is emotion: slow push = dread/wonder, tracking at object speed =
  pride/momentum, held frame = resignation, pull-back = reverence.
- Colour grade is emotion: daylight setup, dim dead end, bright solution, torch
  night climax, golden payoff. Grade changes on beat frames, never gradually
  across a beat.
- Caption colour is emotion: yellow wonder, red danger, blue held, gold reverence.
  Caption punch lands with the voice stress and the effect hit, same frame.
- Effects are emotion: silence before the reveal, rumble under dread, crowd swell
  on release. Music layers enter/exit on beat frames.
- Crosscheck pass: mute the voice and watch; then close eyes and listen. Both
  alone must tell the same emotional arc. If they disagree, fix the layer that
  disagrees with the beat sheet target.

## Adapted from comparable public repos (studied 2027-01-01)

Studied for technique only; no code, text, or assets copied. Sources:
RanOutOfTokens/mapdive-shorts, pandeymynk/map-history-video-skill,
nobiurbhai/map-animation-shorts.

- **One-take option:** a single continuous camera that starts top-down on the map
  and dives into the scene without cuts is a valid variant of this format. Map
  drawings must let go while the camera still looks straight down; only then tilt,
  or flat map art overlaps the real scene.
- **Code-only pipeline:** Canvas 2D / Three.js in headless Chrome plus ffmpeg is a
  proven render route when AI video generation is unavailable or region-blocked.
  Preview in browser with sound before rendering; render only when approved.
- **Word timings from audio:** run Whisper locally for word timestamps; captions
  pop on the spoken word from measured timings, never guessed.
- **Synthesized sound design:** score and effects can be synthesized (Python
  numpy/scipy) through one shared reverb/hall so layers feel like one space.
  Generic noise whooshes and sine booms read cheap; design each effect.
- **No half-empty frames:** in a tall frame every beat must fill the frame;
  if half the frame is empty ground, the camera is too high or aimed wrong.
- **Check tools before creative work:** verify Node, Chrome, ffmpeg, Python and
  Whisper first so production never stops halfway for a missing tool.

## Lessons from Yi Sun-sin render (Rey verdict, 2027-01-01)

Rey judged the 57.6s Aby assembly: "Jelek di bagian subtitle sama ga ada voice overnya, gaya style subtitlenya jelek" (the subtitles are ugly, there is no voiceover, the subtitle style is ugly). Locked corrections:
- **Voiceover is mandatory, not optional.** A wordless middle is fine; a video with no narration at all is a defect, even if the local TTS route is blocked. If the generator side has no TTS, the editor side adds the voice. Never ship silent narration as a finished video.
- **Subtitle style must match the reference, not generic bold text.** Heavy condensed sans, very thick black outline, two-tier sizing with the punch word 2-3x the setup line, block inside the 23-37% zone. Flat single-size bold captions with thin outline read as cheap and were rejected.
- **Generate clean, caption in edit.** AI clips must come back with no baked text at all, so captions, counters, and title can be restyled without regenerating. Baked-in captions lock in a bad style.
