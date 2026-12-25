# Smash roadmap

Updated Dec 24 2026

## State
v0.3.1 (Dec 24 2026). Named Smash (was Rage Room, then Smithereens). Lives in the folder `rageroom/` in the Game Shelf repo (folder name kept so uploads replace). On the shelf since Dec 24 2026 (Old Video Games box, shelf v88).

## Files (all flat, in rageroom/)
- index.html: the whole game (menus, physics glue, replay, sound)
- three.module.min.js: three.js r170, the 3D renderer (MIT)
- cannon-es.min.js: cannon-es, the physics engine (MIT)

## What shipped in v0.3.1 (Dec 24 2026)
- Joined the Game Shelf: each round with at least one break is saved under `smash_games` so the shelf can count plays

## What shipped in v0.3.0 (Dec 24 2026)
Six changes taken from looking at other destruction games and libraries:
- Break where it is hit: small pieces at the impact, big ones farther away, plus a hanging dust puff
- Damage before the break: cracks on the face that was hit, sparks from electronics, and furniture loses one part at a time (a chair leg, a drawer) before it gives
- Rage meter: smashing fills it; when full, one huge slam (RAGE button or G)
- Slow motion switch during play (SLOW button or T); the round clock keeps real time
- Inside colors on broken faces: pale raw wood, white ceramic, red melon flesh
- Old rubble sinks into the floor instead of popping away

## What shipped in v0.2.1
- Final name: Smash

## What shipped in v0.2.0 (Dec 23 2026)
- Full screen button on the menu and pause screens; turns the game sideways where the device allows it
- Detail pass: wood grain, keyboards with keys, drawer handles, bottle labels, mug handles, plate rims, flowers, gnome faces, chair cushions, printer paper, gloved hand on the tool
- Room dressing: exit door, caution sign, ceiling beams, hanging lights, sprinkler pipes, vents, baseboards, floor mat, corner shading
- New items: potted plant, book stack, wall clock (43, 75 and 54 items per room now)
- Code formatted into readable lines; the per-frame loop is split into small single-job steps

## What shipped in v0.1.0
- First person 3D room, walk and look, touch or keyboard and mouse
- Three rooms (Office, Kitchen, Parlor), three tools, grab and charged throw
- Real rigid body physics; items come apart into parts, parts shatter into pieces
- Replay of the last 100 seconds: slow motion, reverse, scrub, orbit or first person camera, best hit jump, save clip as video
- Modes: Free Smash, 60 Seconds, Total Wreck; best scores and 9 badges saved on the device only
- Sound is synthesized, no audio files; nothing plays until you act
- Version badge taps to check for a newer build

## Locked decisions
- Real physics engine (cannon-es), not arcade rules
- Replay is recorded from the start: every moving piece, the camera, sounds and particles
- Pieces are boxes cut at the hit point, not true mesh fracture (cheap enough for phones)
- Details on items are look-only (no physics) and vanish when their part shatters
- Best scores and badges stay on the device (`rageroom.v1`); plays go to `smash_games`, which is registered in the shelf's GAME_KEYS and achievements NAMES
- No own service worker; the shelf worker precaches the three game files

## Open queue
- Finish splitting the older long functions (breaking, replay) into single-job steps
- Cloud records and shelf achievements if wanted
- More rooms, more tools, things that fight back
- Ambient room tone and music toggle
