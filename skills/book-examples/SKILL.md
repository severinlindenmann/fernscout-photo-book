---
name: book-examples
description: Six completely different photo books made from the same fifteen photos of one dry trip, with the thought behind each and the code of single pages. Use to see how far a design can go, never as templates.
---

# Same photos, six books

The picture shows a cover and a spread of each. All six use the same fifteen landscape photos. What changes is the thought.

1. **A Field Guide to One Dry Summer.** It is really a naturalist's plate book. Photos toned like old prints and cut to ovals, fine leader lines, dry humour in the labels. The trip had one flower, so the flower is Plate I.
2. **Nine Layers Down.** It is measured in layers of rock. The ground rises over the fold from page to page, each colour is taken from the stone, numbers stand in it like fossils. The cover has no photo.
3. **No Vacancy.** It is told by the motels. Night colours, neon drawn with four soft lines, photos in two colours, room keys as chapter marks.
4. **The Stones That Would Not Sit Still.** For a child. Two circles make eyes, and the landscape starts to talk. One spread has no photo at all.
5. **West.** A poster. One letter 150 mm high, one red, black and white photos on a hard grid. Almost no words.
6. **Dear all, we are not lost.** Letters home. Airmail stripes, photos as stamps with a drawn perforated edge, handwriting, postmarks as a motif.

**These are used up.** Do not make a seventh field guide because it worked here. Take the way of thinking: something true and odd in the photos became the form of the whole book. A football season, a kitchen, a first year or a farewell will lead you somewhere else.

## How single pages are made

Eyes as a motif, with the pupils as slots (book 4, left page, 200 x 200 mm). The drawn waves cut the photo, so no straight edge is left:
```json
{"motifs": {"eye": [{"type": "art", "svg": "<circle r='5' fill='#fff' stroke='#1c1a2e' stroke-width='.9'/><circle cx='{x}' cy='{y}' r='2.3' fill='#1c1a2e'/>", "x": 0, "y": 0}]}}
```
```json
{"background": "#1f4fd8", "elements": [
  {"type": "photo", "photo": "p006", "x": -3, "y": 20, "w": 206, "h": 130, "focal": [0.4, 0.5]},
  {"type": "art", "svg": "<path d='M-3 -3H203V34C170 26 140 44 104 32S40 26 -3 40Z' fill='#1f4fd8'/><path d='M-3 132C40 122 80 142 120 130S180 134 203 124V203H-3Z' fill='#1f4fd8'/>", "x": 0, "y": 0},
  {"type": "motif", "name": "eye", "x": 26, "y": 80, "scale": 1.2, "words": {"x": "1.8", "y": "1.4"}},
  {"type": "motif", "name": "eye", "x": 38, "y": 78, "scale": 1.3, "words": {"x": "1.8", "y": "1.4"}},
  {"type": "motif", "name": "eye", "x": 168, "y": 74, "scale": 1.3, "words": {"x": "-1.8", "y": "1"}},
  {"type": "motif", "name": "eye", "x": 181, "y": 74, "scale": 1.2, "words": {"x": "-1.8", "y": "1"}},
  {"type": "text", "text": "“You moved.”", "x": 16, "y": 142, "w": 100, "size": 34, "font": "comic", "color": "#ffc629", "rotate": -3},
  {"type": "text", "text": "“You moved first.”", "x": 74, "y": 160, "w": 112, "size": 34, "font": "comic", "color": "#ffffff", "rotate": 2, "h": 30}]}
```

Ground that rises over the fold and a photo with a torn outline (book 2, right page):
```json
{"background": "#dc9566", "elements": [
  {"type": "art", "svg": "<path d='M-3 30C36 24 54 36 100 30S156 24 203 31.5V206H-3Z' fill='#dc9566'/><path d='M-3 122.0C36 113.0 54 131.0 100 122.0S156 113.0 203 123.5V206H-3Z' fill='#c9704a'/><path d='M-3 141C49 136 41 146 100 141S169 136 203 145.75V206H-3Z' fill='#ad5138'/><path d='M-3 165C33 157 57 173 100 165S153 157 203 165.75V206H-3Z' fill='#8c3b30'/>", "x": 0, "y": 0},
  {"type": "photo", "photo": "p003", "x": 22, "y": 26, "w": 166, "h": 82, "clip": "M0 14C14 4 30 20 50 8S86 2 100 12V88C84 98 66 82 48 92S14 84 0 94Z"},
  {"type": "text", "text": "5", "x": 142, "y": 88, "w": 60, "size": 200, "font": "poster", "color": "#f0d9b5", "decor": true},
  {"type": "text", "text": "the loud one", "x": 20, "y": 160, "w": 110, "size": 34, "font": "poster", "color": "#f7ecd9", "caps": true, "tracking": 0.06},
  {"type": "text", "text": "Every red there is, stacked by somebody who could not decide.", "x": 20, "y": 177, "w": 104, "size": 10.5, "font": "sans", "color": "#f7ecd9", "leading": 1.4}]}
```

One letter as a picture (book 5, cover):
```json
{"background": "#e4002b", "elements": [
  {"type": "photo", "photo": "p008", "x": 66, "y": -3, "w": 137, "h": 137, "tone": ["#111111", "#ffffff"], "focal": [0.78, 0.5]},
  {"type": "text", "text": "W", "x": -8, "y": 72, "w": 220, "size": 440, "font": "sans", "color": "#ffffff", "style": "bold", "decor": true, "leading": 1},
  {"type": "text", "text": "est", "x": 151, "y": 137, "w": 45, "size": 46, "font": "sans", "color": "#ffffff", "style": "bold", "leading": 1},
  {"type": "text", "text": "Fifteen photo-\ngraphs in\nthree colours", "x": 154, "y": 160, "w": 38, "size": 11, "font": "sans", "color": "#ffffff", "leading": 1.35}]}
```
