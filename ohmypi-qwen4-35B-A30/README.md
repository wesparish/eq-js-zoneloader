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