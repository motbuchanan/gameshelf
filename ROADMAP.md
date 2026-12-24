# Game Shelf: Roadmap

Repo: `motbuchanan/gameshelf` · Live: https://motbuchanan.github.io/gameshelf/
Last updated: 2026-12-24

This file is the single organizing record for the shelf: what each app is,
what state it's in, what's shipped, and what's next. Update it when a version
ships or a decision changes. Keep entries short. Status tags:

- **LIVE**: deployed and in use
- **ACTIVE**: being built right now
- **PARKED**: paused on purpose, will resume
- **IDEA**: captured, not started

---

## Shelf-wide

- [x] **Dec 24 2026 Clump v1.2 (shelf v88)**: camera sits further back and higher so the clump covers about a
  third of the screen, and steps back at size milestones; things that are nearly small enough wobble and say
  Almost; sparkles and sounds by material on pickup; a size comparison on the end card; 11 hats unlocked by
  treasures. CACHE gameshelf-v88.
- [x] **Dec 23 2026 Clump v1.1 (shelf v87)**: the ramp plank now tilts up to the table (it was drawn
  backwards in all 7 rooms that have one; the slope you roll on was already right), and the bunny's tail is a
  small gray tuft, not a white ball. CACHE gameshelf-v87 so installed devices pick up the new clump.html.
- [x] **Dec 23 2026 Clump joins the shelf (shelf v86)**: `clump.html` v1.0, a 3D roll-and-collect game
  (11 places: five House levels, Yard, Neighborhood, Town, Office, Grocery store, Classroom). Tile in the
  Old Video Games box (`GAMES` + `ARCADE_H`), `clump.html` in the sw.js precache, `clump_games` in
  `GAME_KEYS` and in achievements `NAMES`. Its own record lives in `CLUMP-ROADMAP.md`. CACHE gameshelf-v86.
- [x] **Dec 22 2026 Backups leave logins out (shelf v85)**: Create a backup, the daily
  auto-snapshot and restore now skip Firebase logins (`firebase:...`) and the private
  messenger (`tc....`), which share this address's storage. gamenight.js also cleans both
  saved snapshots the next time any shelf page opens. Backup files saved before this date may still
  hold a login: do not share them. Any new app here that stores something private must be
  added to `isPrivateKey` in gamenight.js AND `isPrivate` in backup.html. CACHE gameshelf-v85.

- [x] **Dec 21 2026 Arcade moves into this repo (shelf v84)**: the Arcade lives in the
  `arcade/` folder of this repo (flat files inside it), not its own repo. The present's
  code now opens `arcade/proof.html`; the proof page's back link points to `../`.
  Game files are never uploaded here; they are imported on the device. CACHE gameshelf-v84.

- [x] **Dec 21 2026 The present (shelf v83)**: a wrapped present sits on the Old Video
  Games shelf between the console and the box (TV and console slide left, box right;
  all four props now scale with the screen). Tap: it shakes, jingles, and a gift tag says
  DO NOT OPEN until your birthday, made out to this device's owner profile (no name is
  written in this file). Hold 5 s: parent number pad; the right code opens the Arcade
  (now `arcade/` in this repo, see v84). Code checked by SHA-256
  only; 3 wrong codes lock it for an hour (`shelf_giftlock`, `shelf_gifttries`).
  Planned: on reveal day it unwraps and opens the Arcade. CACHE gameshelf-v83.

- [x] **Dec 21 2026 Creature Home on the shelf (shelf v82)**: new tile after Creature Lab; creature-home.html in
  the sw.js precache list, CACHE gameshelf-v82. Creature Lab v0.9 adds a "Take care of it" link to it in its Menu.
- [x] **Dec 20 2026 Creature Lab on the shelf (shelf v81)**: new tile in the Old Video Games box after
  Creature Daycare; creature-lab.html added to the sw.js precache list, CACHE bumped to gameshelf-v81.

- [x] **Dec 16 2026 New game everywhere (shelf v80)**: standing rule, every game
  can start a new game mid-play without going back to the shelf. Added a
  New game button to Battleship, Yahtzee, Pig, Knucklebones, Liar's Dice,
  Scrabble, Bridge Builders and One Card Left!. It uses the shared
  "Keep playing / Yes, end this game" check in gamenight.js, then reloads the
  page onto a fresh player picker (no stale bot timers). Battleship's bar is
  rebuilt every turn, so New game, Rules, Stats and Sound now stay in it
  through placement and firing (Rules/Stats used to vanish too), and Play
  again no longer lands on a dead board (gameOver dropped the #score div;
  updateBar now skips it if missing). Salon Dash gets a menu button under
  Sound (works only mid-shift): pauses, Back to work or Start a new game
  (Day 1, best saved first). Liar's Dice remembers Computer difficulty.
  Pig, Knucklebones, Scrabble, Bridge: a friendly or tied game counts as over,
  so New game after the finish doesn't warn. Yahtzee got its missing ghost
  button style. No CACHE bump: precache list unchanged.
  Still to look at: Puff pause menu has no restart-room (Map/hub works);
  AstroMerge has no progress reset; Sorry! restart sits behind Menu, Quit to home.

- [x] **Dec 1 2026 break sweep fixes** (no CACHE bump: precache list unchanged):
  sw.js lets ?vc= version checks go straight to the network and answers
  SKIP_WAITING. Stick v0.6.1 (its sw.js deleted every other cache on the site,
  now only stick-*; Today card 3 crashed because the Beat menu skipped book
  beats). Daycare v0.5.1 (launch reload only from the title screen in the first
  6 s, onto a higher number). Coloring Book v0.12.1 (Shelf, New and Gallery
  save a coloring in progress first). Haunt Inc v4.11 (short landscape: the app
  scrolls and the dock with its tabs stays pinned). Each of these four now has
  the shared "Version check v1" block: tap the badge to check the live page.
  The Nov 13 "Version check v1" batch for the other shelf apps is NOT in the
  repo (checked Dec 1); it still needs uploading.

- [x] **Share the Shelf**: double-tap the version badge (`verBadge`) shows a QR
  to the shelf index + Add-to-Home-Screen hint. Wired natively into shelf
  **v59** and tested 2026-08-23. Styled to the shelf's gold/dark theme.
- [x] **Nazca in the Toys bin** (shelf **v62**, 2026-09-22): Mot's infinite-canvas
  drawing app wired into the OLD TOYS bin (now 11 toys), sitting after Color Lab.
  Its own copy of the app lives at `/nazca/` (copied from the site repo; self-contained,
  no leak-out links). Tile art = Mot-supplied sand-carved bird icon (base64 img in the
  toy `art` field). sw.js precache += `nazca/index.html`, `nazca/manifest.json`,
  `nazca/sw.js`, `nazca/icon-192.png`; CACHE + visible badge bumped 59/61 → **v62**.
- [x] **The Keep in the Old Video Games box** (shelf **v76**, 2026-11-03): Mot's living-valley
  walker added as a cartridge after Bloodstream so Garrett can wander it and help test.
  LINKED, not copied: href `https://motbuchanan.com/thekeep/?from=shelf` (same origin as the shelf; `from=shelf` makes The Keep v0.25.1+ show a "⌂ Shelf" back button), because
  The Keep is multi-file and ships new versions often in the site repo; it has no links out of
  itself. Sticker = `thekeep-sticker.png` (from the-keep-icon.png). No shelf records, so no
  GAME_KEYS or achievements entry. sw.js precache += the sticker only; CACHE + badge 75 to **v76**.
- [x] **v75 fits the screen** (shelf **v75**, 2026-10-25). Fit check (site tools/fitcheck.py:
  320, 360, 412px and 640x360 landscape) now runs on every build. Fixed: badge names in
  Achievements wrap instead of cutting off; the shelf home drawer decks (Gin Rummy and the
  rest) are full size; old-video-games and toys rows fit a small phone; Bot Lab paint
  buttons, Coloring Book header (v0.12), Critter Garden greeting (v0.8.2, wraps to two
  lines), Dollhouse header, Five Letters ENTER key (v1.2), Bag of Marbles buttons wrap
  (v1.5), SHARP header and keyboard, Star Stuff buttons (v6.3), Thumbstack board leaves
  room for NEXT (v1.9), Nazca top bar (v0.20). The shelf's Nazca cache is now named shelfnazca-v0.20 so it never
  collides with the site's own nazca/ copy (same motbuchanan.com origin). Thumbstack top bar wraps
  instead of pushing the player chip off screen. Upload after v74.
- [x] **v74 follow-ups** (shelf **v74**, 2026-10-25). Bloodstream title now scales to the
  screen (was cut off on phones). Yahtzee gets the official +100 Yahtzee bonus and joker
  rules. Solo games now record and count in Code Breaker, Farkle and Shut the Box, and
  every solo game is marked Solo in Stats, the Record Book and High Scores (solo plays
  count as plays, never as head-to-head wins). Buzz and RPS pulled: removed from the
  sw.js precache; delete buzz.html, rps.html, rock.png, paper.png, scissors.png from the
  repo. Runtime tag gamenight.js?v=14 (gamenight.js changed for solo stats).
- [ ] **Marble Explainer: back burner.** Works offline, has a Shelf link, but nothing on the
  shelf links to it yet. Revisit later (likely from the Marble Arcade menu). **PARKED**
- [ ] **Hex Empire: spin back up.** hexempire.html is in the repo and precached but unlinked
  (it was swapped out of the Old Video Games box for AstroMerge in July). Original build
  chat: claude.ai/chat/7386b769-53d1-4ed3-a2df-05357205ad5d. **NEXT**
- [x] **Break-sweep repair round** (shelf **v73**, 2026-10-25). The v71/v72 bundle
  (Bloodstream wiring, built Oct 18) never went live; live stayed at v70, so v73
  rebuilds it: Bloodstream is in GAMES + ARCADE_H (Old Video Games box) with inline
  SVG box art. Headline fixes: every root page plus measureup/ and stick/ now in the
  sw.js precache (offline claim in How-To is true), shelf sw.js deletes only old
  `gameshelf-*` caches, storage-blocked fallbacks, Rulebook em dashes cleared and
  phone Back returns to contents. Fonts are now local: the shelf links
  `/fonts/fonts.css` (motbuchanan.com shared font folder, v1.1), no Google Fonts;
  sw.js precaches the shared woff2 files. The site's `/fonts/` folder must be
  uploaded (site repo) before or with this shelf upload.
  Also: gamenight.js changed (picker scrolls in landscape, bigger picker links, in-memory
  records when storage is blocked, Computer/ties/draws no longer counted as wins, duplicate
  names refused, Restore pushes to the household, GAME_KEYS += puff_games, bloodstream_games),
  sfx.js gained win/err/flip, every page's runtime tag bumped to gamenight.js?v=13. About 90
  pages got their Break/Fix items from the Oct 24 break sweep; Word Search/Five Letters/
  Crossword word content cleaned for a young child.
- [ ] **Measure Up chat: keep the cache fix.** `measureup/sw.js` now deletes only its
  own old `measureup-*` caches (`k.startsWith('measureup-')&&k!==CACHE`, cache
  `measureup-v1-59`). Measure Up is being edited in another conversation: keep this
  filter when that chat ships its next sw.js, or it will wipe the shelf's offline copy again.
- [ ] **This roadmap**: keep `ROADMAP.md` current as the shelf's source of truth. **ACTIVE**
- [ ] Per-app version badges + shared deploy ritual audit across all apps. **IDEA**

---

## Apps

### Bloodstream: body-exploring trail game  **LIVE**
Path: `bloodstream.html` · Current: **v1.1** (2026-12-24) · shelf badge unchanged (Old Video Games box, ARCADE_H)
Oregon Trail / FTL-style single-file game built for the family's youngest player from his own Body Trail Builder answers
(ride: Bubble Pod; crew: Oxinator, Fighty, Patchlet; Blood Red palette). Nobody dies.
What is in it: 12 organs on a node map (Heart hub; Stomach, Bones, Cell Lab open at start; the rest
unlock by boss), 11 missions (Pizza Night and Apple Snack math, Running Race, Scraped Knee, Sneeze
Attack, Swimming, Brush Teeth, Bedtime, Stretch Out, Dizzy Spin, Eye Spy), 13 event cards, 5 bosses
in order each with its own fight (Sugar Monster falling blobs @Heart, Cold Virus splitting copies
@Lungs, Belly Bug darting target @Stomach, Cavity Crew tooth drillers @Teeth, Fever Dragon drag-and-
cool thermostat @Brain), Journal (3 crew bios, 12 organ facts, 8 germs, 12 vessels, 11 mysteries),
5-card story intro, travel tutorial (GO badges, arrow, Where-next buttons), math shop that scales
addition to division. Progress in `bloodstream_v1`; plays to `bloodstream_games` via GN.recordGame
(GAME_KEYS + achievements NAMES since the Oct 25 repair round).
- **v1.1 (Dec 24): Life Cycle phase 2.** Grown-Up body (age 40) playable: opens after both full teen
  bosses. Two new systems, both grown-up only: clogged vessels (`R.clog`, yellow blobs on the map; a
  clogged vessel costs 1 extra oxygen per plaque layer; Label Reader, Walk It Off and the stairs card
  scrub a layer; beating the Plaque Pack clears them and later trips start with 2 clogs, not 4) and
  stress (`R.stress` 0 to 5; at 3 a Tension Headache card can interrupt; Desk Day, walking, Bedtime
  and beating the Stress Squeeze lower it). 2 bosses (Plaque Pack at the Heart, Pressure Cooker at the
  Kidneys), 4 mini bosses (Back Knot, Heartburn Hound, Stress Squeeze, Sugar Monster Returns), 5 new
  missions (Desk Day, Label Reader math, Walk It Off, Water Break, Checkup), 10 event cards, 8
  mysteries. Quest lines in all three bodies: `QUESTS` (3 per body, 4 ordered steps each), progress in
  `S.quests`, moved by `questEvent(on,id)` from `markMissionDone()`, `onBossBeaten()` and `travel()`;
  Quest log from the map and the Menu; story lines appear on the map as a Quest update card; each
  finished quest pays 5 stars and a stamp. Stamp Book is now 45 (15 per body). Family first name
  removed from the title line and the Armor Fat card. v1.0 was never uploaded; v1.1 carries a v0.9
  save straight across.
- **v1.0 (Dec 24): Life Cycle phase 1.** Plan: bloodstream-plan.md (4 phases, one body per phase).
  Body engine: content tables live in `BODIES` (kid, teen ready; adult, elder shown as coming);
  `setBody(id)` points the engine at one. Save key still `bloodstream_v1`, now `sv:2` with one
  save per body under `P.bodies` (`S` = current body's save); a v0.9 save migrates into
  `P.bodies.kid` with nothing lost. Bodies open in order after 2 full bosses in the one before
  (`BOSSES_TO_UNLOCK_NEXT`). Teen body (age 14): burns 1 extra glucose every third trip, late
  sleep clock (Bedtime locked until the Sleep Thief is beaten), 12 missions (Growth Spurt, Sports
  Day, Big Breakfast math, Sweat Patrol, Voice Crack + reused ones), 2 bosses (Cramp Crab, Flu
  Fleet), 2 mini bosses (Pore Clogger, Sleep Thief; mini bosses do not end the trip or count
  toward opening the next body), 9 event cards, 8 mysteries, new germs. Teen fights reuse the
  five kid fight mechanics through `fight:` on the boss, with new rules and skins.
  Stamp Book: 24 stamps (12 kid, 12 teen), `P.stamps`. Menu button on every screen (quit a game,
  back to map, new trip, change body, stamps, shelf) built in the page; the old `confirm()` is gone
  because a player got stuck with no exit. Version badge is tappable and checks for a newer build.
  Kid body fix: Growing Pains card no longer blames bone growth (cause is not known); new mystery card.
  Rulings: no reproductive content; elder body will be wear and care only.
- [ ] Next: Phase 3 (v1.2) Elder body + Life Threads. Then guided tours, Then and Now cards, mastery.
- v0.6 (Oct 25): title fits 320px; plays recorded through gamenight.js.
- v0.5 (Oct 18): unique boss fights. v0.4: 12 organs, 5 bosses, 4 missions. v0.3: intro + tutorial +
  Fighty swat + Brain board + crew bios. v0.2: shelf wiring. v0.1: core loop.
- Nov 12 2026 full audit (BLOODSTREAM-AUDIT.md in Mot's files): 0 crashes, 0 overflow, 1 soft-lock
  (empty tank + 0 stars at the Heart has no exit), tired crew have no effect, Maps journal tab is
  filler, sneeze-speed fact is a myth, game ends after ~90 min with nothing to come back for.
- v0.9 (Nov 12): Night Shift. After 7pm (iPad clock) or when the title toggle says always: purple
  night palette, slower vein pulse, spooky germ skins (spiky, glowing eyes) in every swat and boss,
  5 night-only event cards (Bad Dream, Growing Pains, Night Sweats, Tooth Fairy Patrol, owl), 2
  night mysteries, bosses +2 HP, Bedtime +1 star. Title toggle: Night auto / always / off.
- v0.8 (Nov 12): audit Part B. Daily Body Report at the Heart: date-seeded scenario (19 stories,
  boss rematches included once beaten), one modifier (fast / long / double stars), bonus 3 stars,
  streak counter; title shows ready/done. High scores: every minigame keeps a best (shown on its
  mission row and in the briefing), bosses keep a best time (boss board), "NEW BEST" on the finish
  card, missions replayable with an Again button. Three crew from Garrett's questionnaire join on
  boss wins: Zap the Nerve Messenger (Sugar Monster) with Reflex Test at the Brain (tap numbered
  stations in order), Lock the Antibody (Belly Bug) with Wanted Poster at the Cell Lab (swat only
  the posted color), Snip the Enzyme (Cavity Crew) with Chop Shop at the Stomach (cut food chains
  to single bites). Crew cards in the Journal with bios. Old saves get their crew via syncUnlocks.
- v0.7 (Nov 12): audit Part A. Heart pumps +1 oxygen +1 water on every arrival (soft-lock gone);
  Go buttons disable when a trip is unaffordable and a Drift Home button appears away from the
  Heart; Journal locked during a minigame (reviewer Break: the loop kept running blind); Back on
  every math screen; subtraction never 0, empty answer ignored, third miss shows the answer;
  old-save field backfill; Scraped Knee forced after Pizza + Race; Convert off under 4 water;
  a 0-heart crew member gets a 60% timer in its game and the briefing says so; New Trip on the
  hub; 23 route cards replaced by 12 Vessel cards with facts (old saves migrate, visited organs
  grant their vessel); sneeze fact rewritten; Journal button 48px.
- [ ] Part C: second body on the same engine (Dog Body first) as a separate data block **IDEA**
- [ ] Part D: "From Dad" fact cards typed in by Mot **IDEA**

### Oops Lab: mistakes-are-fun contraption game  **LIVE**
Path: `oopslab.html` · Current: **v0.8** (2026-11-13) · shelf **v78**
v0.8: Daily Experiments (3 per day, seeded by date, streak calendar, Shiny Charm reward), Crew Missions (8 three-step chains, each unlocks a Lab Tale), Shiny cards (1 in 20, 1 in 5 with charm), 12 new badges (61 total), award popup moved above the controls.
v0.7: fixed sound spam after Kaboom / Hat Trick (cosmetic updates were re-running landing code every frame), knocked-over character now gets back up, first-time how-to card per contraption + "? How" button, GOAL arrow for the first 3 tries, update checker (auto-refresh on open, "Update now" bar during play). Fuzz-tested every contraption x yard x ammo: no stuck shots, no errors, no sound spam.
Single-file canvas game (arcade cabinet, ARCADE_H, sits after Bloodstream). Built to practice making
mistakes and handling the feelings without grading the player: the player coaches a crew character
through frustration (5 calm-down tools, all valid; each character has a hidden favorite) and collects
failures as cards. 8 characters (4 unlock by play, Perfectionator has a growth arc), 5 contraptions
(Catapult, Splash Cannon, Balloon Lift, Rocket, Seesaw), 5 ammo, 4 test yards, 70 Oops Book cards +
crew versions, combos, rare moments, 49 badges, 14 Lab Tales, Oops Museum, Buddy Mode, crew shout-outs.
Progress in localStorage `oopslab.v1`. Does NOT load gamenight.js and writes no `_games` record yet,
so it is not in Most Played or the shelf achievements (no GAME_KEYS / NAMES entry needed until it does).
- [ ] Next from the retention list: Invention Workshop (design your own card / crew member), Dad Duels, seasonal events **IDEA**
- [ ] Optional: record plays to `oopslab_games` (needs gamenight GAME_KEYS + achievements NAMES) **IDEA**
- [ ] Art pass for the other contraptions and the moon (v0.6 detail is Test Yard + catapult) **IDEA**

### Creature Home: take care of the creature he made  **ACTIVE**
Path: `creature-home.html` · Current: **v0.4** (2026-12-21) · shelf **v82** (Old Video Games box, right after Creature Lab)
The tamagotchi-style pet game. It reads his creatures straight from Creature Lab's save (`creature_lab_v1`), so the
creature looks exactly like he built it; its own save is `creature_home_v1` (one pet record per creature id, with a copy
of the creature so it survives being removed from the Lab). The drawing engine is COPIED from creature-lab.html at
build time (build_home.py + home-src.html in the working folder): any engine change in the Lab needs a Home rebuild.
v0.1 (Phase 1, the daily loop): five meters (Food, Fun, Splash, Rest, Love) that drain slowly in real time, even while
closed (up to 24 h counted, never below 10, nothing dies). Cook (kitchen, pick up to 3 of 16 ingredients incl.
marshmallow, stir 5 times, named dish), Splash (ocean, dips into the water), Paint (finger painting, the creature adds
its own strokes, last 8 saved under Menu > Paintings), Music (8 note pads), Sleep (refuses the dark unless the
night-light is on, if it dislikes The dark), Powers (all of its Lab powers incl. portal Teleport and Own gravity), Room
temperature. Its Lab loves and dislikes change reactions (Cooking, Water, Making art, Music, Snacks bonuses; Veggies,
Too hot/cold, Loud noises, Being rushed, Goodbyes, The dark complaints). Do-not-touch spots cost Love. Care gives XP:
it grows Baby > Young > Grown > Elder (120 / 320 / 650) and earns stars. Menu: choose creature, Creature Lab, Paintings,
Start over (confirm; keeps paintings), Sound, About, version check.
v0.2 (break-it review fixes): paint closes on creature switch, short paintings keep the canvas open, Back asks
before throwing a painting away, gallery holds 24, teleport cut short restores the creature, saves keep landing
while asleep, no free growth from sleep or power spam, bigger swatches and slider, side-by-side layout from 520 px.
v0.3 (Garrett's arms ruling: its arms are not fixed, they come out wherever it needs them): arm pieces slide around
the edge of the body toward what it wants and stretch to reach it, then flow back. Tap empty space and it reaches
there; it reaches for the pot when cooking and stirring, up for music notes, and out to hold up a finished painting.
Arm pairs are split into a right and left arm for this.
v0.4 (Garrett: the gravity play was missing): new Gravity button. Pick Floor / Left wall / Right wall / Ceiling, or
tap that surface on screen: it charges up 1.6 s, discharges, turns so that surface is its floor, and STAYS there (slide
it along its wall or ceiling; pet it and it reaches from there). Only its own gravity changes. Cook/Splash/Paint/Music
bring it back to the floor; Powers ask for the floor first. Works for any creature (does not need the Lab power). Lab v1.0 shares the engine change: gas now wells up from
the middle and spreads out to the edge (evaporating from the inside out), and a part can carry _flip.
- [ ] Next phases to rule on with Mot: what stars buy, events from its dislikes (thunder, spiders), story moments
  as it grows, picking up and carrying objects with its arms

### Creature Lab: build your own creature, then wake it up  **ACTIVE**
Path: `creature-lab.html` · Current: **v1.0** (2026-12-21) · shelf **v82** (Old Video Games box, ARCADE_H, sits after Creature Daycare)
Standalone creator, separate from the Daycare and the Creature Guide on purpose (he wants these creatures kept apart).
Everything is generic building blocks: 14 body shapes plus drag-to-reshape (12 handles, mirror toggle), 4 growth stages,
two-color body, patterns, a glowing core, glow. Made of: 14 materials plus Solid/Liquid/Gas sliders, Keeps shifting
(the mix drifts between all three), Floats, Drips, See-through, Shiny, and 8 trails. Parts: arms, ears, tops, wings,
tails, feet (drag to place, size, turn, pair, in front, front/back/both) and emoji stickers including a drawn marshmallow.
v0.4: every piece is made of the body by default (same see-through amount, middle-to-edge color, glow; gas flows
out the end and evaporates, liquid shines and drips, solid keeps its outline); per-piece "Made of body" switch turns it off.
v0.5-0.6: Own gravity power (his idea: it changes only its own gravity, different from floating). In Play it charges
up for 1.6 s (glow builds, sparks pull in, three rising tones; it is young so it has to charge), discharges in a flash
and ring, walks up the nearest side wall, flips and squishes onto the ceiling, then drops back down.
v0.7-0.8: Teleport (his description, Mot's flow): tap Teleport, pick a place, then tap where the portal opens.
Floor: a flat hole it sinks into. Ceiling: on the ceiling, it rises into it. Extreme left/right edge: on that side wall.
Anywhere else: an upright portal right there in the air (never on the back wall). The portal is a hole in reality with a
purple rim, showing the place it leads to. It comes out of the same kind of portal somewhere new in the new place
(side walls: the opposite wall). The new place lasts for Play only; Build goes back home. Cancel button while choosing.
Face: eyes, mouth, cheeks, size and height, and a Little bottom on the Back view. Spots: tickle, do-not-touch, favorite
pat, mystery, each with its own words. Story: name, birthday, where it lives (6 places), traits, powers, loves, dislikes,
learned skills with who taught them, free story; every list takes his own additions.
Play mode: tap, drag (trail follows), poke spots, temperature slider (cold pushes toward solid, heat toward gas, and it
complains if it dislikes Too hot/Too cold), use powers (teleport, laser, dash, invisible, grow, shrink, shield, jump,
and bursts), give it things it loves or dislikes. Sparks: 1 per 4 play actions, unlock the locked pieces (4 to start).
Menu: my creatures, New creature, Copy, Remove (confirm row, Bring back the last one), Creature card (one PNG: front and
back renders plus every setting in plain words; Send uses the share sheet, Save picture downloads, or screenshot it),
Creature code (copy/load a creature as text, numbers rounded to 3 places), Sound, About,
version check. Save: localStorage `creature_lab_v1` (guarded, banner if saving fails). No gamenight.js and no `_games`
record, so no GAME_KEYS / achievements NAMES entry needed. In the sw.js precache list: keep it in the repo root.
- [ ] Next: the tamagotchi-style pet game built on top of his finished creature **IDEA**

### Creature Daycare: run a daycare for his own creatures  **ACTIVE**
Path: `daycare.html` (+ `creature-guide.html` beside it) · Current: **v0.5** (2026-11-21) · shelf **v79** (Old Video Games box, ARCADE_H, sits after Oops Lab)
Multi-creature caregiving juggler. Each game day has a posted sign-in sheet plus one invite slot; 3 creatures at once
(4 from Day 4); tap a creature to help it, line up one NEXT; ignored needs go fussy then loud (loud spreads to
creatures standing close); stuck moments on any task (calm down, then find what helps); can't lose, each creature
goes home with 1 to 3 hearts. v0.4: he picks the pace on the sign-in sheet (Easy going, Busy, Super busy, saved),
a quiet-time bell calms everyone, and the room is an illustrated daycare. The roster is read from the Creature Guide's save (`garrett_creature_guide_v1`,
READ ONLY, never written by the daycare) and drawn with the Guide's own drawing code; stand-ins fill up to 16.
"Creature Maker" opens `creature-guide.html` in a frame; "Meet" shows a creature's Guide page.
Progress in localStorage `daycare_v1` (v2 schema). No gamenight.js and no `_games` record yet, so no GAME_KEYS /
achievements NAMES entry needed. `creature-guide.html` is in the sw.js precache list: it must stay in the repo root.
v0.5: creature-guide.html gained 12 drawn treats (marshmallow and other foods with no emoji); upload it together with daycare.html.
Full plan and ledger: `daycare-plan.md`.
- [ ] Phase 2: creature book, bond levels unlock story pages and learned skills; quirks hidden until he sees them **IDEA**
- [ ] Phase 3: wallet, build and upgrade, creature requests, fourth-creature spot as a purchase **IDEA**
- [ ] Phase 4: motion and polish **IDEA**

### Measure Up: build-a-band math game  **LIVE**
Path: `/measureup/` · Current: **v0.33** (2026-08-23)
Single-file HTML PWA. Build a band of 11 members + Elly the host; each member
teaches one math concept (addition through money) through jams, auditions,
proofs, gigs, a Band Room, and a shop. Built for Garrett first, wider K-5 second.

**Shipped this cycle (v0.17 → v0.33):**
- 11 members covering addition, subtraction, multiplication, fractions, clocks,
  days/months, measurement, division, negatives, skip counting, money
- Elly the guide (host, wrong-answer chime, intro tour, per-screen hints)
- Playable instruments for every member (Practice Room) + splash/intro
- Band Room with a real practice-stage (truss, risers, monitors, lights) and
  12 songs across many styles; Gain runs the stage lights
- Gear Shop (flair, voice packs, backdrops, sheet-music songs, show FX)
- Practice mode on every mini-game; proofs generalized to all members
- Gain's negative-numbers lesson; Doot's division games rebuilt (visible air-track)
- Money member (Register) with story problems
- Character art passes; navigation safety (labeled Back buttons + global Home)
- Completion tracking (✓ per game, progress on cards); toast + "undefined" bug fixes

**Next / backlog:**
- [ ] Character art: Slice (escape the plain circle), Gauge + Luna depth/beauty pass **IDEA**
- [ ] Real-art swap: drawn/generated band members as drop-in images; its own
  project. Breathing wrapper, stage, flair, rename all carry over. **IDEA**
- [ ] "Battle of the Bands": teaser exists in the hub footer, feature unbuilt **IDEA**
- [ ] Composition sandbox (free-play beat maker) **IDEA**
- [ ] Parent PIN view; sensory dials (confetti/animation intensity, quiet mode) **IDEA**
- [ ] Possible new concepts later: place value, comparing numbers, rounding/estimation **IDEA**
- Handoff doc: `MEASURE-UP-HANDOFF.md` (rewrite when starting a fresh chat)

---

### The rest of the shelf  **LIVE** (shelf build v59)
The shelf index (`index.html`, badge **v59**) links 53 games/apps. Measure Up is
the one with full history in this roadmap; the others are listed here so nothing
is lost. I don't have each app's internal version from its own file, so per-app
`Current:` and detailed backlogs stay blank until we open that app's file.

Original / featured builds (have their own dev history elsewhere):
- **AstroMerge Realms**: merge + space-strategy. Add its own block when worked on.
- **Bot Lab**: AI-creature life-sim sandbox.
- **Star Stuff**: (portal-candidate build).
- **Salon Dash**: time-management game (spun off the Meriki work).
- **Cozy Critter Garden**: merge/blast for a 96-yr-old Candy Crush player.
- **Knight School**: trainer-first chess variant (built for Garrett).
- **Measure Up**: see its full block above.

Classic game library (deployed, stable; bump individually only when revisited):
Marble Arcade, Blackjack, Solitaire, Memory, Gin Rummy, Old Maid, Chess,
One Card Left!, Scrabble, Bridge Builders, Sorry!, Trouble, Guess Who, Checkers,
Connect Four, Battleship, Royal Game of Ur, Backgammon, Mancala, Dominoes,
Yahtzee, Farkle, Go Fish, Reversi, Nine Men's Morris, Chinese Checkers, War,
Shut the Box, Snakes & Ladders, Ultimate TTT, Gomoku, Dots and Boxes, Hex,
Code Breaker, Snake, Paddle Duel, Brick Break, Blocks, Thumbstack, Star Defender,
Knucklebones, Pig, Craps, Liar's Dice, Minesweeper, Gem Match.

> To give any of these a real block (version, shipped, next), open that app's
> file in a session and we'll fill it in.

---

## How to keep this current
- When a version ships, bump its **Current** line and move done items out of Next.
- When a decision changes direction, edit the item in place (keep the history in
  a phrase, e.g. "was X, now Y").
- New app on the shelf → add a block under **Apps** with a status tag.
