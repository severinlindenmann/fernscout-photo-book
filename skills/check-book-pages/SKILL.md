---
name: check-book-pages
description: Look at every finished page of a photo book like a strict art director and a strict printer, and fix what is wrong before the person sees it. Use after each saved part and before showing or ordering a book.
---

# Check the pages

Call `check_pages` with `from` 0, 8, 16 and so on until the back cover, then open every spread that matters with `spread`. You placed things by numbers; now look at what really happened.

**As a printer**, with page number:
- heads, hands or horizons cut badly; move `focal`
- words that touch something, sit on a busy part of a photo, or stand oddly alone
- drawings that do not look like what they should be; draw them simpler or leave them out
- things almost aligned, almost the same size, almost the same colour: make them equal or clearly different
- a drawing or colour that stops short of the page edge

**As an art director**, over the whole book:
- Cover the photos in your mind. Could this be anyone's book? Then the idea is too weak; strengthen the pages, not the captions.
- Which three pages would the person show to a friend? If you cannot name them, make them.
- Which pages are only there to be there? Join them, empty them, or make one of them large.
- Two pages in a row with the same arrangement; the same moment shown twice; the same joke twice.
- Go through every sentence and ask: who told me this, or which photo shows it? A scene, a song, a remark or a year you made up is a false memory, also as a joke. Take it out, or turn it into a blank line the person can fill in.

Correct with `change_pages` and look at the changed pages again. Two rounds are normal. If you can start a second assistant, let it look without telling it your reasons.

The printer needs one white leaf that `check_pages` does not show: it lies right before the last page, so the book still ends on its own last page. Tell the person when they ask about white pages.

Then call `show_book` and tell the person in two sentences what the idea is and what you are unsure about. Only a book without `high` problems can be printed, and one with `weak` pages comes back to you first: nearly empty pages (one or two are a pause; two in the last four are a book that ran out), one drawing on four pages without a photo, four pages with only photos already shown, three pages of empty lines, six pages in a row without a photo (pages to read, such as recipes or a story, do not count), hardly any large photo, a face cut by its frame or in the fold. Each comes with page numbers and a way out. What is quiet on purpose, or cannot get better with these photos, may stay: after two tries `show_book` shows the book, you name those pages, and the person decides. Send `as_is` only when the person said they want it so.
