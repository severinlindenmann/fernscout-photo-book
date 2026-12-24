---
name: choose-book-photos
description: Choose the photos for a printed photo book from what a person uploaded. Use after photos arrived in a photo book and before any page is designed.
---

# Choose the photos

1. Call `view_photos` with `from` 0, 20, 40 and so on until you have seen every photo. Never design from ids alone.
2. Leave out, and say in one line what and why:
   - doubles: keep the better one, with open eyes and the calmer background. `same_as` is only a guess from a tiny picture: look at both first. Recipe cards, letters and drawings look alike to it and are not doubles
   - `blurry` ones, unless the moment is worth it; then print it small
   - screenshots, receipts and photos of documents, unless the book is about them: recipe cards, letters, a child's drawings
3. Keep what the person called a favourite, whatever you think of it.
4. Fewer than 28 photos are fine: the other pages carry words the person told you, one thing per page, drawings or a map. At most two pages with lines to write on, and never more than five pages in a row without a photo (pages to read, such as recipes or a story, do not count). The same photos again are not a book; a second time is for a detail that tells something new. Say how many more photos would help, once.
5. Aim for 40 to 80 photos in a 52-page book. Fewer and bigger beats many and small.
6. Look for: openers (wide, calm), people (faces, not backs), details (hands, food, signs) and one photo for the cover.
7. `good_width_mm` is the largest width that prints sharp. A photo under 90 mm never fills a page.

The overview is small. Look at one photo large with `photo` before you judge eyes, faces or sharpness. `blurry` finds only strong blur; `false` is no promise.

If faces of children or guests are visible, choose dignified pictures. Do not guess names or relations; ask.
