# Rage Room roadmap

Updated Dec 23 2026

## State
v0.1.0 (Dec 23 2026). First full build. Lives in its own folder `rageroom/` in the Game Shelf repo. Not linked from the shelf index yet.

## Files (all flat, in rageroom/)
- index.html: the whole game (menus, physics glue, replay, sound)
- three.module.min.js: three.js r170, the 3D renderer (MIT)
- cannon-es.min.js: cannon-es, the physics engine (MIT)

## What shipped in v0.1.0
- First person 3D room, walk and look, touch or keyboard and mouse
- Three rooms (Office, Kitchen, Parlor), 39, 73 and 50 breakable items
- Three tools (bat, sledgehammer, crowbar), grab and charged throw
- Real rigid body physics; items come apart into parts, parts shatter into pieces
- Replay of the last 100 seconds: slow motion, reverse, scrub, orbit or first person camera, best hit jump, save clip as video
- Modes: Free Smash, 60 Seconds, Total Wreck; best scores, 9 badges, saved on the device only
- Sound is synthesized, no audio files; nothing plays until you act
- Version badge taps to check for a newer build

## Locked decisions
- Real physics engine (cannon-es), not arcade rules
- Replay is recorded from the start: every moving piece, the camera, sounds and particles
- Records stay local for now (no cloud sync, so no shelf record keys to register)
- No own service worker; the shelf worker caches the folder as it is visited

## Open queue
- Shelf tile and precache entry once the game is approved
- Cloud records and shelf achievements if wanted
- More rooms, more tools, things that fight back (alarm clock, sprinkler)
- Ambient room tone and music toggle
