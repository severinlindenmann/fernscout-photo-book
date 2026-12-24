---
name: show-who-was-there
description: Make the pages of a photo book that show who was there - a round portrait, the name and one small line for every guest of a wedding, birthday, reunion or trip. Use when people matter more than places, and the person can tell you the names.
---

# Who was there

In ten years these are the pages people open first. They show a face, a name and how this person belongs. Nothing else.

Offer them in one sentence for a wedding, a round birthday, a reunion or a farewell. Do not add them unasked.

## 1. Collect the faces
Go through all photos. For each guest note the photo and where the face is: its middle as `focal`, from 0 to 1, and its width as a share of the photo's shorter side. A good portrait is sharp, from the front, eyes open, nobody else's face beside it. Look at it large with view_photos and `photo` before you decide.
- One circle per person. Unsure whether two faces are the same person? Ask.
- Staff, passers-by and people in the background stay out.
- Leave out a face narrower than an eighth of the shorter side; it cannot be cut large enough. Take another photo, or put the person in the line at the end.

## 2. Let the person name them
You do not know who anybody is, and you do not guess: not from a face, a file name, clothes or who stands next to whom.
Build the pages first with numbers instead of names, call show_book, and ask for one list in the chat: "1 Rosa, grandmother of the bride. 2 …". Say that a missing number is fine. Ask also who is missing.
- Take names exactly as written, with accents. Take the relation in the person's own words.
- No name: only the relation, if the person gave it. Neither: ask whether the circle stays without words or goes.
- Somebody who does not want to be in the book goes out, without a question.
- Before you go on, no number may be left on the pages.

## 3. Build the pages
- The couple, or the person the day was for, comes first and larger, in the middle of the first page.
- Then a calm grid: 4 in a row with circles of 32 mm, or 5 in a row with 25 mm for many guests. Up to 20 to 25 faces on a page, fewer on the first one. A short last row is centred.
- Name in bold right below, relation small below that. One heading, one style, the same on every such page.
- Two parties or two families: a page for each, not a mixed one.
- `zoom` = 0.5 divided by the face's share of the shorter side, between 1 and 4. The face then fills half the circle, so all heads look equally large. This matters more than anything else here.
- People without a good portrait stand in one line below the grid: "Also there: …". Nobody is forgotten because of a bad photo.

A page of 210 x 280 mm, 5 in a row. Columns start at 20, 54, 88, 122 and 156 mm, rows are 47 mm apart:
```json
{"kit": {"styles": {
  "face": {"type": "photo", "shape": "circle", "w": 25, "h": 25},
  "name": {"type": "text", "font": "sans", "style": "bold", "size": 10.5, "w": 34, "align": "center", "color": "#2b2a28"},
  "role": {"type": "text", "font": "sans", "size": 8.5, "w": 34, "align": "center", "color": "#6b655c"}}}}
```
```json
{"background": "#fbf7ef", "elements": [
  {"type": "text", "text": "Who was there", "x": 20, "y": 18, "w": 170, "size": 34, "font": "elegant", "align": "center", "color": "#2b2a28"},
  {"like": "face", "photo": "p014", "x": 24.5, "y": 50, "focal": [0.42, 0.31], "zoom": 2.6},
  {"like": "name", "text": "Rosa", "x": 20, "y": 77.5},
  {"like": "role", "text": "grandmother", "x": 20, "y": 83}]}
```
If you can run code, keep one list of people (photo, focal, share, name, relation) and let a small program place them. When a name changes you change the list, not the page.

## 4. Group photos beside them
Put every posed group once, the frame with the most open eyes, on the pages next to the guests and at least 90 mm wide, so that faces can be recognised.

## 5. Look
Look at every such page with check_pages and `spread`. Heads equally large? No forehead or chin cut? The right name under the right face, checked against the person's list? Then ask the person to read all names once more before they order. A wrong name is the one mistake here that cannot be laughed off.
