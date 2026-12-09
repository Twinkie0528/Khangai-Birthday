# Parents intro: image brief for Nano Banana (Gemini) in Antigravity

## 1. What is being built (read first)

This brief adds two pictures to the same first-birthday web invitation (`site/index.html`). The
7 story pictures in `site/img/stages/` are already made with
`prompts/nano-banana-cord-story.md`, and these two must match them exactly.

**The opening animation**, shown when a guest taps "Урилга нээх" (Open invitation):
1. **Mum** walks in from the left and **Dad** from the right. They meet in the middle and look at
   each other lovingly.
2. Small hearts float up between them.
3. A big hand-drawn red heart draws itself around both of them.
4. From the heart's bottom point the twisted umbilical cord grows down the page. The rest of the
   invitation follows the cord.

Claude draws the hearts and the cord in code. **You only make the two people.** They are separate
images so they can move towards each other.

## 2. Your job (Antigravity agent)

1. Generate the 2 images below with Nano Banana. Use the global style plus each prompt.
2. Attach the reference images listed below.
3. Save each as PNG, 1024 × 1024, to `site/img/stages/` with the exact file name given.
4. Put the two images side by side, Mum on the left and Dad on the right. Check that:
   - they look like a couple facing each other;
   - they are the same size and scale;
   - they match the 7 stage pictures.
5. **Do not** edit `site/index.html`.

## 3. Reference images to attach

| Purpose | File |
|---|---|
| Drawing style: must match exactly | `site/img/stages/stage-4-newborn.png` and `site/img/stages/stage-7-birthday.png` |
| Likeness of both parents | `asset/IMG_0577.jpeg` |

Use the photos **only for likeness**: face shape, hairstyle and expression. Turn the people into
drawings; never paste the photo in.

## 4. Global style (prepend to both prompts)

```
Hand-drawn ink illustration in the exact style of the attached stage pictures: black fine-liner
pen outlines with slightly wobbly, confident lines, light cross-hatching for shading, flat cream
fill (#F1EBDD) and off-white highlights (#FBF8F1). The only colour accent is deep red (#8E1219),
used sparingly. No other colours, no gradients, no 3D render, no watercolor, no photo-realism.
Cute, warm storybook mood.
Full body, standing, feet visible, figure about 80% of the image height and centred.
Background: plain pure white (#FFFFFF), completely empty: no floor, no shadow, no frame, no border.
NO umbilical cord, NO hearts, NO text, letters, numbers or watermark anywhere.
Square 1:1, 1024x1024.
```

## 5. The 2 pictures

### Mum → `parent-mom.png`
```
The young mother from the attached photo, drawn full body and standing. Long straight dark hair
with a centre parting, a big warm smile, and gentle, loving eyes. She wears the loose white
gauze shirt from the photo with light trousers. She is turned three-quarters TO THE RIGHT, as if
walking towards someone on the right side of the frame. Her right arm reaches forward to the
right with an open hand, ready to hold someone's hand. She leans slightly forward, happy and in
love.
```

### Dad → `parent-dad.png`
```
The young father from the attached photo, drawn full body and standing. Short black hair, a
broad friendly face, and a calm gentle smile. He wears a plain white T-shirt (no logos) with dark
trousers. He is turned three-quarters TO THE LEFT, as if walking towards someone on the left side
of the frame. His left arm reaches forward to the left with an open hand, ready to hold
someone's hand. Strong, tall and gentle, slightly taller than the mother.
```

## 6. Checklist before you hand back

- [ ] 2 PNG files, 1024×1024, in `site/img/stages/`, named exactly `parent-mom.png` and
      `parent-dad.png`.
- [ ] Mum faces right and Dad faces left; their reaching hands point towards each other.
- [ ] Same scale: Dad slightly taller, both with feet near the bottom of the frame.
- [ ] Pure white empty background, no shadow or floor.
- [ ] No cord, no hearts, no text.
- [ ] Line style and colours match the 7 stage pictures.
