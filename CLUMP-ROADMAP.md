# Clump roadmap

Updated: December 24, 2026

## State

- Version: v1.2 (Dec 24, 2026). On the Game Shelf, in the Old Video Games box.
- File: clump.html, one self-contained file with three.js packed inside. Lives in the gameshelf repo root.
- URL: motbuchanan.github.io/gameshelf/clump.html
- Shelf registrations (shelf v88): tile in `GAMES` and `ARCADE_H` in index.html, `clump.html` in the sw.js precache, `clump_games` in `GAME_KEYS` (gamenight.js) and in `NAMES` (achievements.js).

## What it is

A 3D roll-and-grow game. You are a dust bunny that starts tiny, sticks to anything smaller than itself, and grows. Every object is at its real-life size.

## Places (11)

- The House: Living room, Kitchen, Bedroom, Bathroom, each started at 4 cm, then The whole house (start 60 cm, every door open, the inside walls and the furniture roll up).
- Outside: Yard (start 2.2 m), Neighborhood (start 7 m), Town (start 30 m, ends past 110 m). Size carries from one to the next.
- More places: Office building, Grocery store, Classroom, each started at 4 cm. One room each for now.
- Unlocking: clear a room to open the next. Outside opens when the whole house is clear. More places open once the Living room is clear, in any order.

## Shipped

- v1.2, Dec 24 2026: five changes taken from the 2004 Katamari Damacy postmortem and from player comments on other roll-up games. The camera sits further back and higher (more so on an upright phone) so the clump covers about a third of the screen width, widens its lens when walls hold it close, and steps back in one visible move at each size milestone. A thing within a quarter of sticking size wobbles hard and says Almost. Pickups throw sparkles (more during a combo) and sound like what they are made of (soft, wood, paper, food, glass). The end card compares start and finish to everyday things. The first Lost Treasure found in a place unlocks its hat (11 hats), worn from the Book.
- v1.1, Dec 23 2026: the ramp plank tilts the right way (up to the table or bench) in all 7 rooms that have one, and the tail is a small gray tuft.
- v1.0, Dec 23 2026: ten new places built from one level builder and one furniture library. Explore (shuffled layout, no clock) and Race (fixed layout, clock, bronze, silver and gold medals, no lose screen) for every cleared room. 33 Lost Treasures, three per place. The Book: every kind of thing rolled up with its real size, treasures, 18 badges, 8 looks unlocked by badges. Pets and people walk about and hop out unharmed on the end card. Next button on the end card. Music in its own key, speed and bar order per place; birds outside. Play record written to `clump_games` for the shelf.
- v0.3, Dec 23 2026: the Living Room rebuilt at true scale, with the Game Shelf rules (Shelf link, full menu, Guide, walk-through, Map, tappable version badge).
- v0.2.1, Dec 22 2026: fix for getting stuck between things.
- v0.2, Dec 22 2026: first room with generated music, room sounds, effects, the exit door, end card, pause menu.

## Locked decisions

- True scale: every object's real longest side lives in one table (SIZE, in kit.js and kit2.js). Furniture measurements live in FURN (levels/make.js).
- Each indoor place starts the bunny small. The whole-House finale starts big. Outside, size carries from one area to the next.
- Arcade rolling, no physics engine. A thing sticks when its mean dimension is at most 0.8 of the clump's radius.
- Nothing can box the clump in: big loose things are shoved aside, and outside there are no fixed obstacles at all.
- Pets and people can be rolled up and always come out unharmed.
- No lose screen in any mode. No emoji. No reading needed to play.
- Everything is generated in code: shapes, textures, music, sounds. No image or audio files.
- Nothing plays sound before the first tap. Music and Sound are separate switches.
- Storage key: clump_v1. Shape: `{v:1, opts, tut, levels:{id:{cleared,best,things,time,medal}}, found, tre, ach, stats, look}`. Old saves load.
- Room ids: house-living, house-kitchen, house-bedroom, house-bathroom, house-all, out-yard, out-street, out-town, office, grocery, school.
- Needs WebGL2 (iPadOS 15 or later). Older devices get a plain message.

## Open queue

- Play test on the real iPad and phone: sizes in the ten new places, pacing outside (a test bot clears each outdoor area in about a minute), race medal times (set from the bot, not from a person).
- Office, Grocery store and Classroom are one room each. The plan calls for a chain of rooms per place.
- Each place plays the House tune in its own key, speed and bar order. A tune of its own per place is not written yet.
- Room sounds beyond the clock, hum and birds (fridge, dripping tap, traffic) are not built.
- Treasures under low furniture can only be reached while small; a clump that has outgrown the gap has to come back in Explore.

## Notes for the next build

- Source is split: game.js, audio.js, kit.js, kit2.js, levels/living.js (hand-built), levels/make.js (builder and furniture), levels/places.js (one spec per place), template.html, bundled by build.sh with esbuild.
- This file ships as CLUMP-ROADMAP.md so it can never overwrite the shelf repo's own ROADMAP.md.
- Proof for every change: test.py and test2.py (real taps), bot.py (a driving bot clears every place; `jam` mode must report 0 jams), reach.py (all 33 treasures reachable), the Breaker, the fit check, a separate reviewer who also checks scale.
