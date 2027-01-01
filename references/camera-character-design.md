# Camera, character, and design specification

Measured from the reference study. Every rule here exists because the reference does it
and it works on a phone screen. Apply all of it; do not cherry-pick.

## Camera system

The camera is a storyteller with exactly five moves. No other moves.

1. **Hero tracking (hook and solution).** Low oblique, roughly 30–45° down, positioned
   beside and slightly behind the hero object, moving at the object's speed so it stays
   large in frame while the ground streams past. Hero object fills one third to one half
   of frame width. The mechanism (log road, hauling crews, ropes) must be visible in the
   same frame as the hero — wonder plus explanation in one shot.
2. **Map pull-back (reveal and payoff).** One continuous rise and pull-back from hero
   scale to full-map scale. Never cut to the map; fly to it. The geography the story
   needs (peninsula, harbour, chain, hill) must all fit with margin. Year or title
   caption lands during this move.
3. **Obstacle push-in.** Slow push toward the wall/fortress/river that blocks progress,
   ending close enough that its texture (towers, cracks, palisade) reads. Counters and
   labels appear during the push.
4. **Held frame with internal change (failure and repair).** Camera nearly still,
   slight drift only. The change happens inside the frame: crack appears, rubble falls,
   crews patch, palisade rises. Holding the frame is what makes the change legible.
5. **Formation drift (climax).** Wide oblique over massed units, slow lateral drift or
   gentle orbit. Units move as colour blocks; individual figures are texture. Named
   individuals get a label and a highlight, never a close-up.

Rules across all moves:
- Camera never fully stops except the final title card hold.
- Cuts land on story beats and caption changes, never on a fixed interval.
- Screen direction is consistent: attackers advance one way (reference: left-to-right
  pressure toward the city), defenders face them. Never flip the axis mid-video.
- The impossible route is shown as one continuous path at least once in a single aerial
  wide, so the viewer can trace start to finish.
- Vertical framing: action sits in the middle 60% of frame height; top 20% is caption
  space; bottom 15% stays clear of critical action for platform UI.

## Character system

- **Massed soldiers** are miniature low-poly figures, no faces, no individual animation
  beyond bobbing/marching in place as a block. Identity comes from colour block,
  shield/flag colour, and formation shape.
- **Army colour lock:** attackers one dominant colour (reference red/white), defenders
  the opposing colour (reference blue/white). Flags, shields, sails accents, and
  caption colour for each side all match the lock. Restate the lock in every prompt.
- **Named individuals** are single figures, slightly larger, with a small in-world name
  label and a soft highlight/glow. They are markers on the map, not characters with
  expressions. Their fate is told by caption ("TERLUKA") and by their block breaking.
- **Hero objects** (ship, cannon, siege tower, bridge) are oversized 2–4× true scale
  relative to houses, modelled with readable silhouette: white triangular sails, red
  hull accents. Silhouette first, detail second.
- **Crews and labour** are shown doing the mechanism: hauling ropes, rowing, patching.
  The impossible thing must look like work, not magic.
- No modern elements, no text baked into generated imagery except labels added in edit.

## Environment and design system

- **Diorama terrain:** stylised landmass with painted texture, blob trees, saturated
  teal water with light streaks, dirt roads as darker ribbons. Geography is simplified
  to the shapes the story needs and exaggerated where the story turns (the hill is
  higher, the harbour narrower).
- **City:** instanced blocky houses, cream walls, red/orange pitched roofs, density
  highest inside the walls. One readable wall ring with towers and a gate; the wall is
  a character and gets its own beats.
- **Palette lock:** warm earth ground, teal water, red roofs, cream walls. Caption
  colours: yellow wonder, red danger, blue defender, white fact, gold title only.
  Vignette darkens frame edges in every shot.
- **Lighting arc:** bright daylight for hook/setup, late afternoon for escalation,
  dusk into night with warm torch point-lights for the climax, golden dawn for payoff.
  Light tells time; no clock captions needed beyond the date card.
- **Typography:** heavy condensed sans, all caps, thick black outline, slight drop
  shadow. Two tiers: small white connective line above, huge coloured punch word below.
  Place/unit labels are small white text on dark translucent chips, placed in-world.
  Title card: gold serif or engraved display face, subtitle beneath, sources small print
  at the bottom.
- **Counters:** opposing numbers appear simultaneously, colour-coded by side, with ±
  for disputed figures. Growing counts tick up on screen (±40 → ±55).

## Sound design

- One epic orchestral bed, building in layers per beat, resolving only on the title card.
- Beat effects: cannon boom, stone crack, chain rattle, wood creak and rope strain on
  the haul, splash on launch, crowd swell at the break. Effects mark beats; they never
  run continuously.
- Voice: grave, slow, short sentences, pauses of 0.5–1.5s between beats. Silence is
  placed before the solution reveal and before the final numbers.
- Mix: voice always on top; music ducks under voice; effects sit between. Mean loudness
  around −17 dB in the reference, peaks at 0 dB on beat effects.

## Crosscheck protocol (mandatory, every production)

Run these passes in order and fix findings before delivery. Never deliver on first pass.

1. **Fact pass:** every date, number, name, and famous claim against two independent
   sources. Disputed = ± on screen. Sources listed for the end card.
2. **Hook pass:** mute test — first 2 seconds, no audio, does the image plus caption
   create a question? If not, reshoot the opening.
3. **Retell pass:** show or simulate for a viewer who knows nothing; they must retell
   who/where/obstacle/failure/solution/outcome correctly.
4. **Camera pass:** every shot uses one of the five moves; axis never flips; route shown
   whole once; action inside middle 60% of frame.
5. **Colour pass:** army colours, palette, caption colour meanings identical in every
   shot; check first, middle, and last frames side by side.
6. **Caption pass:** max 3 words, two tiers, punch word oversized, word-level sync
   verified against audio timestamps, numbers on screen when spoken.
7. **Continuity pass:** objects enter/leave through visible action; wall damage persists
   between beats; counts only grow the way the story says; lighting arc monotonic.
8. **Originality pass:** no copied script lines, scenes, music, or watermark from any
   reference; formula reused, expression original.
9. **Full-watch pass:** watch the final render start to finish at phone size before
   sending. Thumbnails and contact sheets are not proof.

## Lesson from first test render (Hannibal 10s, 2027-01-01)

- Captions pasted at the very top edge (about 2–8% of frame height) read as an
  afterthought and collide with platform UI. The caption block belongs at 23–37%
  of frame height, punch word genuinely huge. Counters must be caption-sized, not
  footnote-sized; a tiny ±46.000 under the punch word is invisible at phone size.
- A close cinematic hero shot is not a map. If the first 40% never pulls back to
  geography, the format is broken even when individual frames look good.
- Detailed realistic figures drift away from peg-figure readability; keep figures
  miniature and colour-blocked even when the generator wants detail.
- Fact check the payoff numbers, not just the setup: "37 elephants arrived" is the
  kind of claim that sounds sourced and is not. Every number on the title card
  needs the same two-source check as the hook.

## Lesson from three-way test (Aby generate vs Claude render vs Ivy render, 2027-01-01)

- Sound effects are a real advantage, not decoration: wind, crunching snow, and
  rumble under the hook sell scale that visuals alone do not. Every beat gets one
  diegetic effect; a silent render feels unfinished next to one with effects.
- Voice quality is the weakest link in programmatic renders. A weird synthetic
  voice breaks immersion faster than blocky visuals. Prefer a good TTS voice or
  leave the middle wordless per formula rather than forcing narration.
- Caption placement in the 23–37% zone with thick outline beat top-edge captions
  in every comparison. This is now proven three ways, not just measured.
- Elephants/hero objects need rounded forms; pure boxes read as toys. Even simple
  spheres and tapered shapes raise perceived quality more than extra detail.
