# Blackburrow, one file

A first-person WebGL walker for EverQuest's Blackburrow in a single HTML file:
textured walls, floors and ceilings, placed objects, bind-posed skinned gnoll
spawns with nameplates, capsule collision and a minimap. No build step, no
dependencies, no ES modules — the whole engine (DEFLATE decoder, PFS archive
reader, WLD parser, BMP/DDS decoders, zone assembly, skinning, collision,
renderer, camera/input/HUD) lives in `blackburrow.html` (~76 KB).

Written from scratch by an agent session reverse-engineering the same `data/`
bytes as the root engine; no code is shared with `src/`. The zone assets are
**not** duplicated here — the page reads them from the repo's top-level `data/`.

## Vibe-coded in 19 prompts

This started as "read the handoff file in this directory" and ended as the
single-file engine above. Every prompt below is verbatim from the session
transcript. The session ran against a local model, so there are no API bills;
per-prompt token counts aren't metered either, hence Cost N/A throughout.

| # | Prompt | Cost |
|---|---|---|
| 1 | read the handoff file in this directory | N/A |
| 2 | i started this project using opencode (same model you're running) and it's a mess with weird wire frames that don't look right at all (a previous version with claude opus 5 worked great and had walls with textures), see if you can fix it to render proper walls, textures, etc. | N/A |
| 3 | do everything you can, i'm going to step away, so run fully autonomously and accomplish as much as you can | N/A |
| 4 | you can read anything from the original data directory that you need https://github.com/wesparish/eq-js-zoneloader/tree/main/data don't peek at the other files opus generated though, i want you to do your own work | N/A |
| 5 | also it's weird that the gnolls are "billboards" instead of 3d textured characters, don't the 3d data files have the characters shapes encoded somehow to go with the textures? | N/A |
| 6 | great, keep working through all of it | N/A |
| 7 | also, can you set it up to run locally from the static html file instead of requiring a web server? not sure why the opencode did that | N/A |
| 8 | the x-axis (left/right) is reversed) | N/A |
| 9 | actually, movement in general looks wrong, not sure what's off, but ws and ad seem todo the same reversed thing? | N/A |
| 10 | mouselook is totally fixed, but wasd is still broken - seems to move along the same axis (all keys), despite what direction i'm looking, w should move "forward", not move in the same direction regardless of my look | N/A |
| 11 | also, after initially loading, i'm falling through the world until i hit space bar to "reset" | N/A |
| 12 | wasd still only goes in a straight line, regardless of where i'm looking | N/A |
| 13 | still fall through the world on initial loading | N/A |
| 14 | ok the falling is fixed, but wasd still only goes one direction no matter where i'm looking, wasd all move in the same straight line forward and backwards from the staring direction you're facing | N/A |
| 15 | as a test, walk forward, then yaw left 90, then walk forward again | N/A |
| 16 | this looks great! https://github.com/wesparish/eq-js-zoneloader/tree/main lets add a new top-level folder here called ohmypi-qwen4-35B-A30 and put everything under this folder with a README.md similar to what's already in the project, i'll refactor the other work into a subdirectory separately, push a branch to the repo when you're done | N/A |
| 17 | you can reference the pre-existing data folder at the top level, lets not commit the same binary files twice | N/A |
| 18 | ignore the existing src and test top-level folders | N/A |
| 19 | can you add the "Vibe-coded in" section with a similar prompts table from our history? you can set Cost to N/A for every row | N/A |
| | **19 prompts** | **N/A** |

## Running

Serve the repo root and open the page under it (the page fetches `data/`, then
falls back to `../data/`):

```bash
python3 -m http.server 8090
# http://localhost:8090/ohmypi-qwen4-35B-A30/blackburrow.html
```

`file://` works too if you first embed the assets locally — `bbdata.js` is a
generated local artifact (base64 of the `data/` files), so it is not committed:

```bash
node gen_bbdata.mjs   # writes bbdata.js next to blackburrow.html
```

## Controls

| | |
|---|---|
| `W` `A` `S` `D` | move (view-relative) |
| mouse | look (click to capture, `esc` to release) |
| `shift` | run |
| `space` | jump, or ascend in noclip |
| `ctrl` / `C` | descend in noclip |
| `F` | toggle noclip |
| `R` | respawn |
| `N` / `O` | toggle NPC spawns / placed objects |
| `M` / `H` | toggle minimap / help |
| `[` `]` | minimap zoom |

The top-left line is a telemetry overlay: build stamp, grounded flag, height,
yaw and fall-rescue count. `window.BBDBG` and `window.__BBTEST` expose the
renderer, player state and options to the console.

## What's in the file

```
inflate + pfs.js      .s3d archive reader (CRC directory, chunked zlib)
wld.js                WLD fragment parser (old-format zones, 0x00015500)
textures.js           BMP and DDS (DXT1/3/5) decoders, magic-byte dispatch
zone.js               fragments -> merged, material-batched geometry
skeleton.js           character bind pose from the 0x10 bone tree + tracks
collision.js          capsule-vs-triangle collision, uniform grid
renderer.js           single-shader batched renderer
app                   boot, camera, input, physics, HUD, minimap, nameplates
```

Things worth knowing, all verified against the Blackburrow files:

- **EQ is Z-up**; the renderer maps `(x, y, z)eq -> (x, z, -y)gl`, a rotation
  about X that preserves winding. The HUD reports EQ coordinates.
- **Vertex colours are light contributions only**, added to a zone-wide ambient
  (`clamp(ambient + vertexColor)`), never multiplied — multiplying renders
  outdoor terrain pitch black.
- **NPC texture fields select whole material sets**, not pieces; substituting
  the piece index leaves every gnoll in the pale Splitpaw set.
- **Spawn Z is the model origin, not the feet** (~3.8 units above ground).
- **Collision uses zone geometry only** — decorative objects would snag
  constantly — and skips blended materials so you can wade into water.
- If you fall out of the world, a rescue snaps you back to the map sheet's
  floor instead of the void; the overlay counts rescues.

## Assets

`data/` (top level, shared with the root engine) contains EverQuest zone data,
which is the property of Daybreak Game Company / Darkpaw Games. It's included
so the demo runs without setup. The engine code is the original work; the game
assets are not, and are used for interoperability and preservation purposes.