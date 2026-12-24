---
name: draw-book-elements
description: Everything that can be placed on a page of a printed photo book, with snippets that work - photos in any outline and colour, 24 fonts, drawings in SVG, maps, styles and motifs. Read before designing pages or covers freely.
---

# What you can place

Millimetres from the top left corner of the page. Later elements lie on top. Every page has a `background` colour and up to 120 `elements`. Shapes that repeat (a strip of days, tiles, a grid) belong together in one `art` element. Colours are `#rrggbb`.

## Photos
```json
[{"type": "photo", "photo": "p001", "x": -3, "y": -3, "w": 216, "h": 150, "focal": [0.5, 0.3]},
 {"type": "photo", "photo": "p002", "x": 30, "y": 40, "w": 80, "h": 110, "clip": "M0 100V40C0 12 22 0 50 0S100 12 100 40V100Z"},
 {"type": "photo", "photo": "p003", "x": 120, "y": 60, "w": 60, "h": 60, "rotate": -4, "tone": ["#1b2a49", "#f3e9d2"]}]
```
- `clip` is any outline, drawn in a square of 100 by 100 and stretched over the frame: arch, leaf, ticket, torn edge, a letter, a mountain ridge. `shape` circle and `radius` are the short ways.
- `tone`: `mono`, or two colours for the dark and the light parts. Pale photos of different days become one family.
- `zoom` and `focal` cut a detail out of a photo: a hand, a sign, a wave. `opacity` 0.15 makes a photo the paper.
- A print on the table: a white `rect` with the same `rotate`, a little bigger, under the photo.

## Words
```json
[{"type": "text", "text": "17", "x": 60, "y": -20, "w": 200, "size": 300, "font": "fat", "color": "#e8c9a0", "decor": true},
 {"type": "text", "text": "kilometre 412", "x": 20, "y": 30, "w": 120, "size": 9, "font": "mono", "caps": true, "tracking": 0.2},
 {"type": "text", "text": "Grilled fish, twice", "x": 20, "y": 200, "w": 110, "size": 13, "font": "oldprint", "leader_to": 160},
 {"type": "text", "text": "CHF 24", "x": 150, "y": 200, "w": 40, "size": 13, "font": "oldprint", "align": "right"},
 {"type": "text", "text": "We never found the museum.", "x": 20, "y": 230, "w": 150, "h": 36, "size": 40, "font": "note", "valign": "bottom"}]
```
- Fonts for reading: `serif`, `sans`, `elegant`, `oldprint`, `typewriter`, `mono`, `narrow`. By hand: `hand`, `note`, `marker`, `tall`, `script`. For titles: `display`, `fat`, `poster`, `slab`, `deco`, `western`, `gothic`, `groovy`, `comic`, `wide`, `stencil`, `neon`, `pixel`.
- With `h` the text gets the largest size that fits its box, up to `size`. Use it whenever you are not sure.
- `decor` is for letters used as a picture. They may run off the page and lie under other words.
- `leader_to` draws dots from the last word to that x: menus, prices, lists. A price or number after the dots is a second text with `align` right, its box ending at the column edge, so no width has to be guessed. `outline` draws only the edge of the letters.

## Your own drawings
```json
[{"type": "art", "svg": "<path d='M-3 190C40 170 70 205 110 188S180 176 213 192V283H-3Z' fill='#2f5d62'/><path d='M-3 205C40 188 70 220 110 204S180 193 213 208V283H-3Z' fill='#16393d'/>"},
 {"type": "art", "x": 150, "y": 20, "scale": 1.5, "rotate": -12, "svg": "<circle r='14' fill='none' stroke='#b3432b' stroke-width='1'/><path d='M-9 0H9M0 -9V9' stroke='#b3432b' stroke-width='.6'/>"}]
```
- SVG shapes in millimetres: `path`, `circle`, `rect`, `polygon`, `g`, gradients, `pattern`, `clipPath`, `mask`. No `<svg>` around them, no filters, no `<use>`, no text inside.
- `x`, `y` move the drawing, `scale` and `rotate` turn it around its own 0, 0.
- Draw what belongs to this story: their boat, the ridge from the photo, the tiles of that kitchen, the pattern of a dress, a ticket, a road that runs on over the fold. A few confident shapes beat a detailed clip-art. Draw it simple, look at it, draw it again.
- Paper, wood, water, night: a full-page `rect` with a gradient or a `pattern` makes a ground.

## Maps
```json
[{"type": "map", "x": 20, "y": 60, "w": 170, "h": 150, "land": "#e6dcc3", "border": "#ffffff", "sea": "#c9dbe0", "countries": {"PT": "#f0c987"},
  "stops": [{"lat": 38.72, "lon": -9.14, "name": "Lisbon"}, {"lat": 41.15, "lon": -8.61, "name": "Porto"}], "route": "curve", "color": "#b3432b", "dash": [2, 1.5], "font": "typewriter", "size": 9}]
```
The map finds its own section around the stops, or takes `bounds` [west, south, east, north]; `countries` only colours them, so a map needs stops or bounds. Coasts and borders are right down to about 100 km; for one town draw your own plan and say it is a sketch. Use only places the person named or a photo shows.

## Fields and lines
```json
[{"type": "rect", "x": 20, "y": 20, "w": 100, "h": 50, "stroke": "#b3432b", "stroke_width": 1.2, "dash": [2, 1.4], "radius": 3},
 {"type": "rect", "x": 40, "y": 90, "w": 70, "h": 22, "color": "#f0c987", "rotate": -3},
 {"type": "line", "x1": 105, "y1": 0, "x2": 105, "y2": 280, "width": 2, "color": "#c9a24b", "dash": [8, 5]}]
```

## Kit: define once, use everywhere
```json
{"styles": {"note": {"type": "text", "font": "note", "size": 15, "color": "#3a2a1c", "w": 80}},
 "motifs": {"stamp": [
   {"type": "art", "svg": "<circle r='13' fill='none' stroke='{ink}' stroke-width='.9'/><circle r='10.5' fill='none' stroke='{ink}' stroke-width='.4'/>"},
   {"type": "text", "text": "{day}", "x": -10, "y": -5, "w": 20, "size": 15, "font": "stencil", "align": "center", "color": "{ink}"}]}}
```
Then on any page:
```json
[{"type": "motif", "name": "stamp", "x": 172, "y": 40, "scale": 1.4, "rotate": -9, "words": {"day": "12", "ink": "#b3432b"}},
 {"like": "note", "text": "The key was under the third pot.", "x": 24, "y": 180}]
```
A motif is a list of elements around its own 0, 0. The words in `{…}` are filled in. The kit stays with the book; send it once.

## Cover
`cover` has `front`, `back` and `spine` (`background`, `text`, `color`, `font`). What runs over the edge goes on round the board. A cover may have no photo at all.

## What a printer needs
- To the edge means 3 mm over it. Otherwise stay 5 mm inside.
- Words stay 8 mm from every edge and 15 mm from the fold (right side of even pages, left side of odd pages).
- A photo across two pages: the same photo on both, twice the page width plus 6 mm. Left page x -3, right page x -(page width + 3).
- Lines of 0.25 points or more. Text of 8 points or more, for reading 10 to 13.
The server checks all this and whether words can be read on what lies behind them.
