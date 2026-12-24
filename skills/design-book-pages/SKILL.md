---
name: design-book-pages
description: Design the pages of a printed photo book freely, from cover to last page - rhythm, scale, words and print rules, sent in parts and looked at as you go. Use when photos and an idea are chosen, or when pages must be changed.
---

# Design the pages

You are the designer. `save_layout` places anything anywhere; `draw-book-elements` (design_guide, topic elements) lists it all. There is no house style to follow.

## How to work
1. Write a plan of all pages in one line each: what the reader feels there, how large the main thing is, which photo. 28 to 200 pages, an even number. Page 1 is on the right; 2 and 3 face each other.
2. Define styles and motifs in `kit`. They hold the book together, so the pages may differ a lot.
3. Send the cover and the first 6 to 8 pages. Look at them with `check_pages`. Repair the idea now, not on page 30.
4. Go on in parts: `from` 9, `from` 17 and so on. If you can run code, write a small program that makes the pages.
5. Go through the finished book with the review (design_guide, topic review).

```json
{"idea": 2, "from": 1, "kit": {"styles": {"small": {"type": "text", "font": "mono", "size": 10, "color": "#3a2a1c"}}},
 "layout": {"pages": [
  {"background": "#f1e8d3", "elements": [{"like": "small", "text": "for the two of you", "x": 60, "y": 130, "w": 90, "align": "center"}]},
  {"kind": "full", "photos": ["p004"]}]}}
```
A page may be a ready kind (`full`, `wide`, `small`, `two`, `three`, `detail`, `photo_text`, `chapter`, `write` for lines to write on) where a plain photo is right. If more than a third of your book is ready kinds, the design is missing.

## What makes it a book
- **Scale is the drama.** One photo over two pages, then one as small as a stamp on an empty page. A number 150 mm high, then a line of 10 points. Pages where everything is medium are the boring ones. First drafts of assistants nearly always fail here: a middle-sized photo in the middle, a tiny line under it, page after page. Take the first photo to the edge, push the next into a corner, set one word as wide as the page.
- **Think in spreads.** Two facing pages are one picture. Let a road, a line, a wave or a photo run over the fold.
- **Never the same page twice in a row**, and no arrangement more than a few times in the book.
- **One page nobody expects** in every part: only words, only a pattern, one photo cut into twelve strips, a list, an empty page with a tiny drawing, a map, a score.
- **The motif acts.** It does not decorate a corner. It grows, breaks, gets lost, comes back at the end.
- **Rest.** After three strong spreads, one that is almost empty.
- **An ending.** The last pages answer the first ones. Plan them first: books run out of steam there. No page with only a short line among the last four, except one.

## Words
Write as this person would talk. Say what the photo does not show. No "beautiful sunset", no "making memories", no sentence that only describes the picture. Short is stronger; a book needs no words on most pages. Reading text 10 to 13 points, larger for older readers. Every fact comes from the person or is clearly visible, and every fact they told you for the book stands somewhere in it, except what they want to keep private: names on the cover or the first pages, the story they still tell on a page of its own.

## Photos
`focal` keeps faces safe when a photo is cut. Never put anything across a face. Nobody's body or face is cut out or covered as a joke unless the person asked for it. A photo that prints under 110 dpi is refused: make it smaller, that is often more beautiful anyway. Few photos: use what the person told you, one thing per page, drawings and tones, not repeats and at most two pages of empty lines; spread the photos over the whole book, never more than five pages in a row without one (pages to read, such as recipes or a story, do not count); a detail (`zoom`) only where it shows something new.

No photos at all is fine for a recipe book or a children's story: words and your own drawings with `save_layout`, a different picture on every spread. Recipes: amounts exactly as given, never guessed (design_guide, topic recipe). A child's own drawings come in as photos and stay whole, never improved (topic children).

## Print
To the edge means 3 mm over it. Words stay 8 mm from the edge and 15 mm from the fold. Fix every `high`, then every `medium` problem; a `low` one may stay when you can say why.

Single pages later: `change_pages` with `page`. Ready kinds only, for a book in a hurry: `design_book`.
