# Parents intro video: 8-second hand-drawn animation brief

For: an image-to-video model with **first + last frame** control (Veo 3.1 "Frames to video" in
Gemini / Flow; Kling 2.x start/end frame also works), plus Nano Banana for the two keyframes.

## 0. Context (give this to the agent, not to the video model)

The video is the opening of a first-birthday web invitation. It plays when a guest taps "Open
invitation". It ends on a red heart around the parents, with a twisted red umbilical cord growing
out of the heart's bottom point and leaving the frame at **bottom centre**. On the web page, the same
cord continues down the page. The last frame must therefore be calm, clean and exactly as specified.

## 1. Delivery spec

| | |
|---|---|
| Length | 8 s (7.5 s of action + 0.5 s hold on the final frame) |
| Format | 9:16 vertical, 1080 × 1920, 24 fps, MP4 (H.264) |
| Background | flat cream paper `#F3EEE8`, identical in every frame (the page behind it is that colour) |
| Audio | none (the page plays its own music) |
| Text | none, anywhere |
| Save as | `site/video/intro.mp4` and also `site/video/intro-last.png` (the final frame) |

## 2. Step A: make the two keyframes with Nano Banana

Attach `site/img/stages/parent-mom.png` and `site/img/stages/parent-dad.png` as character
references, and `site/img/stages/stage-4-newborn.png` as the style reference.

**First frame → `site/video/key-first.png`**
```
9:16 vertical, 1080x1920. Flat cream paper background (#F3EEE8), empty. Hand-drawn ink
illustration in the exact style of the references: black fine-liner outlines, light
cross-hatching, cream fills, deep red (#8E1219) as the only accent colour.
The mother from the reference stands at the far LEFT edge, half a step into the frame, walking
right. The father from the reference stands at the far RIGHT edge, walking left. Same clothes as
the references: her white rolled-sleeve shirt, cream trousers and red flats; his white T-shirt,
black jeans and white sneakers with red laces. Both full body, feet on the same invisible ground
line at 72% of the frame height, figures about 38% of the frame height. Wide empty space
between them. No plants yet. No text.
```

**Last frame → `site/video/key-last.png`**
```
Same canvas, style and characters as the attached first frame. The couple now stands side by side
in the centre, holding hands, smiling at each other, their shoulders gently touching, feet on
the same ground line. Around their feet and up the sides, a modest young garden has just begun:
small leafy sprouts, curling vines, a few clover leaves, two or three tiny wild strawberries,
and flower buds that are JUST opening. It is a beginning, not an overgrown garden. Plants are drawn
in ink with cream fills and fine hatching; only the berries and buds are deep red.
A large hand-drawn heart outline in deep red (#8E1219), drawn as a single thick slightly wobbly
brush-pen line, frames both of them. From the exact bottom point of the heart, a twisted
umbilical cord hangs straight down to the bottom edge of the frame at exactly x = 50%: a thick
deep-red rope with a thin pale-pink (#F3C4C1) stripe and a thin dark-red (#4F080C) stripe
spiralling around it. Lots of calm empty cream space above the heart. No text.
```

Check both keyframes side by side: same faces, clothes, line weight and ground line. Regenerate
if anything drifts.

## 3. Step B: the video prompt (with key-first.png as first frame, key-last.png as last frame)

```
STYLE: Traditional hand-drawn 2D animation, like a frame-by-frame studio animated feature drawn
on paper. Black ink fine-liner lines with a very subtle line boil, light cross-hatching, cream
fills, flat cream paper background (#F3EEE8), deep red (#8E1219) as the only accent. Animated
on twos (12 drawings per second) for the characters and on ones for small fast details. The
camera is LOCKED OFF: no camera move, no zoom, no parallax, no depth of field. Flat 2D only.

ACTION, 8 seconds:
0.0–3.5s: The mother walks in slowly from the left and the father from the right, towards
each other. Real walking physics: clear heel strike, weight shifting from foot to foot,
the body rising and falling with each step, arms swinging in opposition, and the mother's
long hair and the shirt fabric following through with slight delay. Feet plant firmly on one
ground line and never slide. They walk at a calm, shy, happy pace and look at each other.
With every footstep a tiny sprout pokes out of the ground where the foot just left: a seed
cracks, a curled shoot pushes up, and two small leaves unfold with a little springy overshoot
and settle.
3.5–6.0s: As they get closer the growth spreads and gently speeds up. Thin vines curl along
the ground and climb a little, clover leaves pop open, a few tiny wild strawberries swell and
turn deep red, and small buds form. Each plant grows with organic timing: a slow start, a quick
push, a soft overshoot, then a settle with a slight sway. Nothing appears instantly. The couple
meets in the centre, reaches out, and their hands join with a small natural squeeze. They turn
to stand side by side, shoulders touching, and smile at each other. Small breathing motion.
6.0–7.5s: A deep-red brush-pen line starts at the bottom between them and draws a large
heart around both of them in one continuous hand-drawn stroke, with a slight wobble like real
ink. As the heart closes, the nearest buds just begin to open: only a few petals part.
Then from the heart's bottom point a twisted red umbilical cord grows straight down and exits
the bottom edge of the frame at the exact centre.
7.5–8.0s: Hold. Everything settles; only a very slight leaf sway and the characters breathing.
The final frame matches the provided last frame exactly.

MOOD: tender, warm, hopeful; the beginning of a young family's life.
```

**Negative prompt / avoid**
```
3D render, CGI, glossy shading, gradients, photo-realism, watercolor bleed, lens flare, glow,
bokeh, sparkles everywhere, particle effects, petals flying across the screen, camera movement,
zoom, morphing or melting faces, changing outfits, extra or missing fingers, sliding feet,
floating characters, rubbery limbs, jitter, flicker, sudden pop-in of objects, overgrown jungle,
large open flowers, many colours, green leaves, text, letters, watermark, logo, borders.
```

## 4. Checklist before handing back

- [ ] 8 s, 9:16, 1080×1920, 24 fps, no audio, no text.
- [ ] Cream background is identical in every frame (no vignette, no grain shifts).
- [ ] Faces and clothes stay the same from first frame to last frame.
- [ ] Feet do not slide; the walk has weight.
- [ ] Plants grow continuously and stay modest: buds just opening at the end.
- [ ] Final frame: heart around the couple, cord leaving the bottom edge at exactly x = 50%.
- [ ] Files: `site/video/intro.mp4`, `site/video/intro-last.png`, plus the two keyframes.
