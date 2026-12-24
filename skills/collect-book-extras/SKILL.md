---
name: collect-book-extras
description: Collect what makes a photo book better than its photos - where the pictures were taken, what the weather really was, the stories people still tell and who was there. Use when the photos are in and before the design, when the person wants more than a plain album.
---

# What the photos do not say

Everything here is optional. Offer it once, in one short message, and take what comes. "Just make it" is a full answer. A guide for this kind of book asks its own questions: those come first, and nothing is asked twice. For a farewell after a death, a memorial or a pet offer nothing from here; use it only when the person asks for it.

Ask for at most two things at a time, the story first: it changes a book the most.

## Stories
Ask for one minute of talking: "Tap the microphone in the chat and tell me what went wrong, or what you still laugh about." Spoken words are better than typed ones. After a death or a hard time do not ask for something funny; ask what must not be forgotten.
- Also good: old chat messages, a diary, a postcard, a menu, a ticket. Pasted, or photographed and added as photos.
- Keep the person's own words. Shorten, do not polish: "Grandpa locked the car key in the boot" is a caption, "an unforgettable adventure" is not.
- A recording you cannot hear: say so, and ask them to dictate it into the chat.
- A story that could hurt somebody else: ask before it goes on a page.

## Places
view_photos may give `at` for a photo: latitude and longitude, right to about a kilometre. Then you have the route already. `near` says how far the closest weather station is, such as "17 km from Hanksville": then the photo was not taken in Hanksville. Work out the name from `at` and the picture. Then always ask: write your route in one line with the days, "13 October Goblin Valley, right?", and wait for the answer before a name goes on a page.
No `at`? Ask for the route in one line: "Zion, then Bryce, two days each".
- Match days and places with the time of the photos, and read your match back in one line before you use it.
- Places give you a map with `stops`, chapter names and day titles.
- No home address and no school on a page. The town is enough.

## People
Ask for names with one line each: "Mia, my sister". For pages with faces read design_guide topic people. Never guess who somebody is.

## Weather
The person has nothing to do. As soon as you know day and place, call design_guide with topic extras and `weather`, one entry per stay:
```json
{"topic": "extras", "weather": [{"place": "Bangkok", "lat": 13.75, "lon": 100.5, "from": "2025-02-10", "to": "2025-02-12"}]}
```
You get what the nearest stations measured, already rounded. Never estimate weather, and do not look for a "typical" temperature.
- "The weather is not available now": go on without it and do not wait for it. Try once more before the book is finished.
- `no_data`: leave the weather out for that day, and do not write that it is missing. Do not take it from the day before.
- `measured` false: no station sent that day, the number is calculated. Write "about 27 degrees", never "we measured".
- Write "about" also when station_km is over 15 or station_height_m is far from the height of the place: a valley station is warmer than the summit.
- A missing rain_mm or sun_hours was not measured; that is not zero. Below 1 mm call the day dry.
- Say snow only when a photo shows it or the person tells it. The numbers do not know.
- Weather belongs where it was part of the day: the storm, the heat, the cold night. Not on every page.
- Station and distance are for you, not for the page.
- As soon as one number is printed, one small line on the last page: "Weather data: Meteostat". The licence asks for it.
