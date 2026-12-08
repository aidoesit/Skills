# Editor Rules

This file is the editing style. Change the words after the colon on any line in SETTINGS and the editor applies it. Everything below SETTINGS explains how to apply them. These rules override your defaults. If a setting is missing, use the value shown here.

## SETTINGS (edit these)

CAPTIONS: none (never add word-by-word subtitles)
KEY_TITLES: on
TITLE_FONT: Poppins ExtraBold Italic
TITLE_COLOUR: gold-yellow gradient (#FFE45C top to #F5A300 bottom)
TITLE_GLOW: soft warm glow
TITLE_SIZE: large
TITLE_MAX_WORDS: 3
TITLES_PER_MINUTE: 6
TITLE_ANIMATION: letters pop in one by one
TITLE_EMPHASIS: hand-drawn ellipse or underline on the most important titles
PAUSE_CUT_SECONDS: 0.4
PAUSE_LEFT_IN_SECONDS: 0.12
ZOOM_STRENGTH: medium
ZOOMS_PER_MINUTE: 8
MUSIC_LEVEL: low
SFX_LEVEL: quiet
VIDEO_FORMAT: 16:9, 1920x1080, 30 fps
LOUDNESS_TARGET: -14 LUFS
TRANSITIONS: hard cuts
OUTPUT_QUALITY: high (H.264, CRF 18, AAC 192k)

## WHAT THE WORDS MEAN

### Zoom strength
- subtle = scales to 1.04
- medium = scales to 1.08
- strong = scales to 1.15
Each zoom takes about 0.25 s to go in, holds for about 0.4 s, then takes about 0.35 s to ease back out. Use easing, never a linear move.

### Music level (how far under the voice)
- very low = 26 dB under the voice
- low = 22 dB under the voice
- medium = 18 dB under the voice
- loud = 14 dB under the voice
Music fades in over 1 s and out over 2 s. While the voice is speaking, keep the music at the chosen level. In longer gaps the music may rise a little (at most 4 dB) and then return smoothly.

### Sound effect level
- quiet = 16 dB under the voice
- medium = 12 dB under the voice
- loud = 8 dB under the voice

## CUTTING THE VOICE

- Remove any silence longer than PAUSE_CUT_SECONDS and leave only PAUSE_LEFT_IN_SECONDS. Never remove pauses that are shorter than this: they keep the voice natural.
- Never cut inside a word. Cut in the silence between words, and add a 15 to 25 ms audio crossfade at every join.
- If a sentence or phrase is repeated, keep the cleanest, most complete take and remove the others.
- Remove filler sounds and false starts. Keep natural breaths that are short.
- Do not change the pace or pitch of the voice.
- A dramatic pause that comes right before an important line may be kept up to 0.6 s.
- Never cut off the last word of a sentence. Leave 0.1 s after it.

## CHOOSING VISUALS

- Match every sentence to the clip or image that shows what is being said. Describe, then choose. Do not pick randomly.
- A clip that matches the first half of a sentence and a different clip for the second half is allowed, but never change visuals faster than once every 1.5 seconds.
- Change visuals on sentence or phrase boundaries only.
- Never show the same clip twice in a row. If a clip repeats later, use a different section of it.
- Use the best part of a clip: sharp, steady, well lit. Skip the first and last half-second of any clip.
- Fill the 16:9 frame without stretching or black bars. Crop around the subject when needed.
- Still images get a slow push-in or a slow pan, about 5 to 8% over the length of the shot. Alternate direction between shots.
- If the speaker's own footage exists, prefer it for the hook and for personal moments.
- Show the thing being said at the moment it is said. If a tool, screen or object is named, the visual should show it.

## KEY TITLES

Key titles are short, bold, animated phrases that appear on screen for a moment to name the idea being spoken. They are not captions: never show the full sentence and never subtitle the voice.

### What a title says
- 1 to TITLE_MAX_WORDS words, taken from or summarising the spoken line, such as a key skill, a number, a name, a turning point or a strong claim. Example of the right size and tone: "Self-Taught".
- Pick only the strongest moments. At most TITLES_PER_MINUTE per minute, at least 4 seconds between two titles.
- Appear on the first frame of the word they relate to, stay for the length of that phrase (minimum 1.2 s, maximum 2.5 s), then leave.

### How a title looks
- TITLE_FONT, very bold and slanted, in TITLE_COLOUR with a thin darker edge and a soft TITLE_GLOW plus a gentle drop shadow so it reads on any footage.
- Sizes: small = 6% of video height, medium = 9%, large = 12%, huge = 16%.
- Always legible: if the footage behind is bright, darken that area slightly. Never use a flat colour without a gradient, edge or shadow.
- Check that the font really loads. If it is not installed, download it from a free source. Never silently fall back to another font.

### Where a title goes
- Place it in empty or low-detail space beside or above the subject. Never cover a face, a hand doing the key action, or the main object.
- Stay inside the safe area: at least 6% from every edge. Slightly off-centre and tilted 2 to 4 degrees up looks better than dead centre.
- Alternate the side (left, right, centre) from one title to the next.
- If a title would have to cover the subject, move it, shrink it, or skip that title.

### How a title moves
- TITLE_ANIMATION: letters pop in one by one with a quick overshoot (scale 0.6 to 1.1 to 1.0, a little vertical rise, fade in over about 0.15 s), about 0.04 s between letters.
- While it is on screen it drifts a tiny amount (1 to 2% of its size) so it feels alive.
- It leaves with a quick fade and slight scale-down, or letters dropping out in reverse order. Never just cut off.
- TITLE_EMPHASIS: on the most important titles, a hand-drawn ellipse or underline is drawn around the word, as if with a marker, starting just after the letters land, drawn over about 0.35 s. Use it on no more than a third of titles.

### How to build them
- Draw each title as an image sequence with transparency (for example with Python imaging libraries) or another method that supports per-letter animation, gradient fill, glow and a drawn stroke. Do not use plain FFmpeg text filters if they cannot do this.
- Overlay the sequences on the finished picture at the exact start time with FFmpeg. Keep them frame-accurate and perfectly smooth at the video frame rate.
- Titles are part of the picture and must be sharp at final resolution.

## PUNCH-IN ZOOMS

- Choose emphasis words from: numbers, names, strong action verbs, key claims, surprising words, and the answer to a question.
- Start the zoom on the first frame of the word.
- At most ZOOMS_PER_MINUTE zooms per minute, and at least 3 seconds between two zooms.
- Alternate the zoom centre slightly (centre, a little left, a little right) so it feels alive. Keep the main subject in frame.
- No zoom on the first second of the video or on the last second.
- Zooms must be perfectly smooth. Avoid jitter. Render from a higher resolution source when needed so the zoom stays sharp.

## MUSIC

- Choose the track that fits the mood of the story and the pace of the voice. Prefer calm, steady tracks without vocals.
- Trim or loop to match the full length. Loop at a musical point and crossfade the loop.
- Duck the music a little more under the first few seconds of the voice so the opening is clear.
- The music must never compete with the voice. If any word feels masked, lower the music.

## SOUND EFFECTS

- Add effects only where something visible happens: a clip change, a zoom, a title appearing, a fast move, an object appearing.
- Use soft whooshes for cuts and moves, short ticks or pops for zooms and objects appearing, and a low hit only at the strongest moment.
- Never place an effect on top of a spoken word. Put it just before the word or in the gap after it.
- Never use the same effect twice in a row. Fewer is better: no more than about one effect every 2 seconds on average.
- A title may have a very soft pop or shimmer as it appears. Keep it quieter than the other effects.
- Quiet and non-distracting at all times. If you notice an effect, it is too loud.
- Keep effects clean: trim silence, apply 10 ms fades at both ends so they never click.

## AUDIO FINISH

- Final mix: voice, then music, then effects.
- Normalise the final video to LOUDNESS_TARGET with a true peak no higher than -1.5 dB.
- Voice should always be the loudest and clearest thing. Check the final file for clipping.

## FILES AND OUTPUT

- Work in a scratch folder. Never touch the original files.
- Final videos go into the output folder with a short readable name and a version number, for example `video_v1.mp4`. A new version after feedback never overwrites the previous one.
- Keep the plan file and the catalogue in the scratch folder so later changes are fast.

## SELF-CHECK BEFORE DELIVERING

1. Duration is what you expect after the cuts.
2. No cut-off words and no audio clicks.
3. Every zoom lands on its word and is smooth.
4. Music is under the voice. Effects are quiet.
5. Loudness and peaks are at the target.
6. No black frames, frozen frames or stretched images.
7. No subtitles. Key titles are legible, on the right word, inside the safe area, not covering a face, and animate in and out smoothly.
8. File plays in a normal player.

## FEEDBACK RULE

When notes are given, fix only what was mentioned and leave everything else unchanged. If the same type of correction is given twice, add it to this file as a new line so it is never needed again.
