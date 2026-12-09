# Umbilical-cord story: image brief for Nano Banana (Gemini) in Antigravity

## 1. What is being built (read first)

A one-page, phone-width web invitation for a baby boy's **first birthday** (Mongolian text, live at
`site/index.html`). The page looks like a hand-made scrapbook: cream paper (`#F3EEE8`), deep red ink
(`#8E1219`), black pen doodles (bows, sparkles, a party hat, a two-tier cake).

A **twisted umbilical cord** is drawn down the page as the guest scrolls. It is a thick burgundy line
with a thin pale-pink stripe and a thin dark-red stripe spiralling around it. Today a small heart
rides on the tip of the cord.

**Goal:** replace that heart with **7 illustrations**. Together they tell the baby's story from egg
cell to his first birthday. Each image is attached to the moving tip of the cord, so the cord must
always enter the picture the same way (see "Cord rule").

## 2. Your job (Antigravity agent)

1. Generate the 7 images below with Nano Banana. Use the **global style** text plus the stage prompt
   for every image.
2. Attach the **reference images** listed in each prompt.
3. Save each image as PNG, 1024 × 1024, to `site/img/stages/` with the exact file name given.
4. Lay all 7 images side by side and check that they look like **one set**: same pen, same line
   weight, same cream and red, same cord.
5. Regenerate any image that breaks a rule in section 4.
6. **Do not** edit `site/index.html`. Claude will cut out the backgrounds and wire the images into
   the page.

## 3. Reference images to attach

| Purpose | File |
|---|---|
| Drawing style (cake, hat, bows, cord on the page) | `.playwright-mcp/k1.png` and `.playwright-mcp/c7.png` |
| The baby's likeness: laughing newborn | `asset/IMG_0575.jpeg` |
| Likeness: newborn, calm | `asset/IMG_0579.jpeg` |
| Likeness: about 10 months, chubby, pouting | `asset/944728506_1721557209543869_1273923314865780296_n.jpg` |
| Likeness: with parents | `asset/IMG_0577.jpeg` |

Use the photos **only for likeness** (face shape, hair, cheeks, expression). Turn them into
drawings; never paste the photo in. Do not copy clothing logos or characters from the photos.

## 4. Global style (prepend to every prompt)

```
Hand-drawn ink illustration in the exact style of the attached reference: black fine-liner pen
outlines with slightly wobbly, confident hand-drawn lines, light cross-hatching for shading,
flat cream fill (#F1EBDD) and off-white highlights (#FBF8F1). The only colour accent is deep red
(#8E1219 / #A8161F), used for the umbilical cord, ribbons and party items. No other colours, no
gradients, no 3D render, no watercolor, no photo-realism. Cute, gentle, storybook mood, like a
doodle in a scrapbook invitation.
Composition: one subject, centred, filling about 65% of the frame, with generous empty margin.
Background: plain pure white (#FFFFFF), completely empty: no floor, no shadow, no texture,
no frame, no border.
NO text, letters, numbers, signatures or watermarks anywhere in the image.
Square 1:1, 1024x1024.
```

### Cord rule (every image)

```
A short piece of umbilical cord enters the image from the exact top-centre edge (x = 50%, y = 0)
and runs down into the subject. The cord is drawn in the same pen style: a thick deep-red
(#8E1219) rope about 3% of the image width, with a thin pale-pink (#F3C4C1) stripe and a thin
dark-red (#4F080C) stripe spiralling around it, like a twisted cord. It must reach the top edge
cleanly so it can join the cord drawn on the web page.
```

## 5. The 7 stages

The likeness photos matter from stage 4 onward. Stages 1–3 are symbolic and must stay cute and
gentle, never medical or anatomical.

### Stage 1: egg cell → `stage-1-egg.png`
Page section: the top of the page, before the story starts.
```
A single round egg cell drawn as a soft glowing circle with a delicate double outline and tiny
dotted texture inside, a few small four-point sparkles around it. The cord comes down from the
top edge and ends in a tiny red ribbon bow tied to the top of the circle. Simple, magical, cute.
```

### Stage 2: tiny bean → `stage-2-bean.png`
Page section: the opening greeting ("Сайн уу? Намайг ... Хангай гэдэг").
```
A tiny curled-up baby "bean", like a smiling jelly bean with a big round head, closed happy eyes
and a little smile, very simplified and cute (not anatomical). The cord comes from the top edge
and connects to its tummy. Two small sparkles nearby.
```

### Stage 3: inside mum's tummy → `stage-3-womb.png`
Page section: the newborn photo ("Би төрөөд удаагүй байхдаа ийм жоохон байсан").
```
A sleeping unborn baby curled up peacefully, sucking a thumb, inside a large hand-drawn
heart-shaped outline (the heart is the mother's tummy, drawn as a simple red pen line, not
filled). The cord comes from the top edge, passes through the top of the heart and connects to
the baby's tummy. Gentle, cosy, sweet.
```

### Stage 4: newborn → `stage-4-newborn.png`
Page section: same newborn section, right after stage 3. Attach `IMG_0575.jpeg` and `IMG_0579.jpeg`.
```
A newborn baby boy with the likeness of the attached photos (very round face, chubby cheeks,
a little soft black hair), lying on his back wearing a plain white long-sleeve bodysuit with tiny
doodled ball prints, laughing with an open mouth. The cord comes from the top edge down to his
tummy, where it is tied in a small red bow.
```

### Stage 5: crawling → `stage-5-crawl.png`
Page section: the "Анх удаа ..." list (first smile, first tooth, first crawl ...).
Attach `IMG_0579.jpeg` and `944728506_...jpg`.
```
The same baby boy at about 7 months, crawling forward toward the viewer with a determined
cheerful face, one tiny tooth visible, chubby arms and legs. Same likeness. He wears a plain
white T-shirt and soft grey pants (no logos). The cord comes down from the top edge and he
grips the end of it in one little fist as if pulling himself along.
```

### Stage 6: big boy sitting → `stage-6-sit.png`
Page section: "Одоо хар даа, ийм том залуу болчихоод байна". Attach `944728506_...jpg`.
```
The same boy at about 11 months, sitting up very proudly with a serious little pout (the
expression in the attached photo), very chubby cheeks and arms, short black hair with a soft
fringe. Plain white T-shirt, no logos. He holds the cord from the top edge with both hands in
front of his chest like a treasure.
```

### Stage 7: first birthday (finale) → `stage-7-birthday.png`
Page section: the very bottom of the page. This image replaces the small bow in the footer; the
cord ends here. Attach `IMG_0575.jpeg` and `944728506_...jpg`.
```
The same boy on his first birthday, standing on his own for the first time, wobbly but proud,
big happy smile. He wears a red party hat with white polka dots and a little star on top (same
hat as the reference). He holds the end of the cord high in one raised hand like a balloon
string; the cord runs up from his hand to the top edge. A few sparkles and two small red ribbon
bows float around him. Joyful finale.
```

## 6. Checklist before you hand back

- [ ] 7 PNG files, 1024×1024, in `site/img/stages/`, named exactly as above.
- [ ] White, empty background; no shadow or floor under the subject.
- [ ] No text, numbers or watermark in any image.
- [ ] The cord touches the top-centre edge in every image, with the same thickness and stripes.
- [ ] Only black, cream and red; same pen weight across the set.
- [ ] Stages 4–7 clearly show the same boy, and he grows older from image to image.
- [ ] No logos or cartoon characters copied from the photos.
