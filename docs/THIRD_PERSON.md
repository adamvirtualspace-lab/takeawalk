# Third person: plan

Planning notes for the next phase of Take a Walk, written on 2026-10-11 so that a new
session can start from here without the history of the earlier ones. Everything
marked **verified** was checked in the game or in its files; **inferred** is my
reading of disassembly and has not been tried.

## Goal

While on foot, the player can switch to a view from behind and sees a character
that stands where they stand, turns the way they turn, and plays an idle clip when
still and a walking clip when moving. First person stays as it is.

Done means: a key switches between first and third person; the character has no
visible sliding at walking speed; getting in and out of the truck still works; the
game exits cleanly; all of it with the game's developer mode off, as players have it.

Not in this phase: other players (Convoy), interactions, a character creator.

## Where the project stands

- Released: v0.18, first-person walking with collision, for ETS2 1.61.1.1.
  `README.md` describes what it does; `CHANGELOG.md` what changed.
- The walker is only a camera. `plugin/src/takeawalk.cpp` keeps a position, yaw and
  pitch, and writes them into the game's free camera every frame
  (`game_camera.cpp`).
- `plugin/src/game_driver.cpp` already finds the driver's figure in the player's
  truck and moves it: while on foot it puts the figure 10 km below the seat to
  hide it. This is the only place the plugin touches a model in the scene, and it is
  the starting point for this phase.
- `docs/RESEARCH.md` section 4b has the full findings; the summary below is enough
  to start.

## What is known

### How the game makes and animates the driver

All addresses are RVAs in `eurotrucks2.exe` 1.61.1.1.

| What | Where | Status |
|---|---|---|
| The player's vehicle keeps a driver record at +0x1DF0: truck model (+0), the figure's scene node (+8), clip handle (+0x10), last pose (+0x18) | found from the code at 0x5D74D0 | verified: the plugin reads the node from it |
| `0x9E0530(record)` runs every frame and poses the figure from the steering angle; called for the player from 0x5D9D4C | hooked by `game_driver.cpp` | verified |
| A scene node keeps its placement relative to its parent at +0x30, in the same 32-byte form as a camera placement; `0x4DEC30(node, placement)` sets it | used by `game_driver.cpp` | verified |
| `0x9DFEC0(record, vehicle model, name, right-hand drive)` builds the record: `0x9E0730` loads the model by path and makes the node (`0x15D89D0`), attaches it at the seat locator and gives it an animation controller (`0x657E60`, `0x657F40`, `0x15E1BE0`); `0x9E0920` loads the clip, whose path comes from `0x9DFD40`; `0x9DFE60` clears the record | disassembly | inferred |
| The pose is set with `0x15DD000`, `0x15DD6A0` and `0x15DD8B0` on the node and clip handle; `0x358B10(node, clip)` returns a float used to scale it, probably the clip's length | disassembly of 0x9E0530 | inferred, argument meanings not confirmed |
| Model paths are built from `/vehicle/driver/%s/driver%s.pmd` and `/asset/character/human/driver/%s/driver.pmd`, the clip from `/vehicle/driver/%s/driving.pma` | strings and their users | verified as strings |

So the game already has callable functions for every step: load a model by path,
attach it, load a clip, set the clip's time, move the node. What has **not** been
tried: calling them with a path of our own, and having a node that is not a child of
the truck.

### Characters and clips in the game files

Read with `tools/hashfs.py` and `tools/skeleton_info.py`. All **verified**.

| Character | Bones | Clips that fit |
|---|---|---|
| Truck driver, `/vehicle/driver/man` or `woman/driver.pmd` (the one the player's truck shows) | 72, named `root`, `driver_root`, `joint08`...; full body with legs and fingers, plus three steering wheel bones | Only `driving.pma` (47 frames, steering). No walking |
| Pedestrians, `/asset/character/human/casual`, `business`, `worker`, ...`/*_mov.pmd` | 60 at full detail (`hips`, `spine`, `lfupleg`, ...), fewer in the lower detail versions | `/asset/animation/man` and `/woman`: `meso_walking_01` (2.33 s), `meso_walking_02`, `meso_standing_idle_01..05`, sitting, leaning, phone, biking. **No run, jump or crouch** |
| Second driver, `/asset/character/human/driver/man` or `woman/driver.pmd` | 61: the pedestrian skeleton bone for bone, plus `seatbelt` | Its own car clips. Pedestrian clips would fit all but the last bone; whether the game accepts that is untested |

Models and clips carry a skeleton hash. Pedestrian models and their clips agree. The
truck driver's clip carries a different hash from `driver.pmg` and still plays, so the
game does not insist on equal hashes.

Men's and women's skeletons are different (different hashes), each with its own set
of clips.

## Choosing the character

| Option | Work | What you get |
|---|---|---|
| A. A pedestrian model with the game's clips | Least: no art, no conversion | Walk and idle, looks like a passer-by, no run/jump/crouch |
| B. The truck's own driver, walked around | A walk clip has to be made for its 72-bone skeleton in Blender and shipped | The same person who sits in the cab; one clip per thing it should do |
| C. Your own model (you have bought ones on Unreal skeletons) | Most: Blender, SCS Blender Tools and Conversion Tools, clips retargeted to it; a data part for the mod | Any look, and run/jump/crouch clips |

Recommendation: prove the mechanism first (below), then ship A as the first
third-person version, and treat C as the follow-up. B only makes sense if seeing the
same driver matters more than the look.

Things to settle before C:

- Whether the licence of the bought models allows shipping them inside a mod. For
  private use it does not matter.
- Where the clips come from. Converting SCS's own clips onto another skeleton and
  shipping the result is redistributing their work; use your own or freely licensed
  motion.
- The limits: a community guide gives 255 bones; the game's figures use four weights
  per vertex. A mannequin-style skeleton fits, a MetaHuman-style rig does not.

## Steps

Each step ends with something visible in the game, and a go/no-go.

| Step | What | How to tell it worked |
|---|---|---|
| 1. Puppet | While on foot, instead of hiding the driver's figure, put its node at the walker's position and heading (the truck is parked, so a placement relative to the seat can be worked out from the truck's and the walker's world placements). Still in the sitting pose | Pull the camera back by hand in code: a seated figure floats where the walker is and follows it. **Go/no-go for the whole phase** |
| 2. Camera | Third-person camera: behind and above the walker, orbiting with the mouse, pulled in when a wall is between it and the walker (the ray casts in `game_physics.cpp` already do this for movement). A key to switch views | The view switches and does not go through walls |
| 3. Own model | Call the game's loader with a pedestrian model path and attach the result where the puppet was. Needs the arguments of `0x9E0730` worked out, and a parent to attach to that is not the truck's seat, or the same trick as step 1 | A standing pedestrian model where the walker is. If the game will not load it this way, fall back to the puppet with a shipped clip (option B) |
| 4. Clips | Load an idle and a walk clip with `0x9E0920`, and drive their time ourselves: idle when still, walk when moving, playback speed matched to ground speed so the feet do not slide | Walks when moving, stands when still, no obvious sliding at 1.5 m/s |
| 5. Fit and finish | Running (the walk clip sped up looks wrong; decide: cap third person at walking speed, or accept it until option C), crouch and jump (no clips: hide them or leave the pose), the figure's shadow, hiding the figure in first person | Play for ten minutes without anything odd |
| 6. Own character (option C) | Model and clips through Blender into a data mod the plugin's release ships with | The character is yours and has run, crouch and jump |

Step 1 is small because the plugin already owns the node. The node is a child of the
truck, so its placement is relative to the seat: placement = inverse(seat's world
placement) combined with the walker's world placement. The truck's world placement
comes from telemetry; the seat's offset within the truck is the figure's original
local placement plus whatever lies between the truck's origin and the seat locator,
which may need measuring by trial (move the node by a known amount and look).

## Open questions and risks

- **A node outside the truck.** Everything known hangs the figure on the truck.
  Unknown: how to parent a node to the world, and whether a figure parented to the
  truck is still drawn when the truck is far away or out of view. If not, third
  person breaks beyond some distance, and step 3 has to find the world's root or the
  way pedestrians are placed (`mover` items on the map).
- **Calling the loader.** `0x9E0730` takes a resource manager, a name and a
  placement; getting the arguments wrong crashes the game. Do it inside a guarded
  call the way `game_physics.cpp` guards collision activation, and expect several
  tries.
- **Threads.** The driver update runs on the game's own thread; anything that
  touches the node should run inside that hook, as hiding does now.
- **Clip handles.** How a second clip on the same node is selected and blended is
  not known. One clip at a time is enough for a first version.
- **Game updates.** Every address above is for 1.61.1.1. New code should find its
  functions by signature like the rest of the plugin and switch itself off cleanly
  when a signature is missing.
- **Left and right-hand drive, men and women.** The record builder picks the model by
  the profile's driver and the truck. The puppet inherits whatever it picked; an own
  model needs a choice.

## Decisions needed from you

1. Which character for the first version: a pedestrian (recommended), the driver, or
   straight to your own model.
2. If a pedestrian: which one, or should it follow the profile's driver (man or
   woman)?
3. The key for switching views.
4. Whether third person may be limited to walking speed until there is a run clip.
5. For your own model later: which one, and its licence terms for redistribution.

## Working in this repo

- Build and install (game closed):
  `powershell -ExecutionPolicy Bypass -File plugin\build.ps1 -Install`.
  From Git Bash, send the output to a file, or the script's harmless "vswhere" line
  hides the compiler's messages.
- The game's log is `Documents\Euro Truck Simulator 2\game.log.txt`, rewritten at
  every start. The plugin's lines contain `[takeawalk]`.
- `tools/game_input.py` drives the game for a test: keys and mouse go to the game
  window only, and `grab` saves a picture of the game window including the plugin's
  panels. Start the game without arguments (any argument makes Steam ask for
  confirmation), press Esc to skip the intro and the notice, click "Continue Career"
  then "Drive", and close the game by posting `WM_CLOSE` to its window. Ask before
  starting the game unless a test was asked for.
- **Look at the picture, not only the log.** v0.17 was released broken because a
  test passed on log lines while the view was still inside the cab.
- **Test with developer mode off** (`uset g_developer "0"` in `config.cfg`), as
  players have it. The plugin switches it on only for the walk.
- Diagnostics live behind the `[debug]` settings in `takeawalk.ini` and stay in the
  code, switched off, rather than being deleted.
- `tools/exe_analysis.py` and `tools/sigscan.py` are for studying the exe (Python
  with capstone). Ask before downloading or installing anything.
- The repo owner commits and pushes; do not commit unless asked. Releases are built
  with `plugin\package.ps1` and published only on request.
