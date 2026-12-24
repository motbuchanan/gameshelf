# Smithereens roadmap

Updated Dec 23 2026

## State
v0.2.0 (Dec 23 2026). Renamed from the working title Rage Room. Lives in the folder `rageroom/` in the Game Shelf repo (folder name kept so uploads replace). Not linked from the shelf index yet.

## Files (all flat, in rageroom/)
- index.html: the whole game (menus, physics glue, replay, sound)
- three.module.min.js: three.js r170, the 3D renderer (MIT)
- cannon-es.min.js: cannon-es, the physics engine (MIT)

## What shipped in v0.2.0
- New name: Smithereens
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
- Details on items are look-only (no physics) and vanish when their part shatters
- Records stay local for now (no cloud sync, so no shelf record keys to register)
- No own service worker; the shelf worker caches the folder as it is visited

## Open queue
- Shelf tile and precache entry once the game is approved
- Finish splitting the older long functions (breaking, replay) into single-job steps
- Cloud records and shelf achievements if wanted
- More rooms, more tools, things that fight back
- Ambient room tone and music toggle
