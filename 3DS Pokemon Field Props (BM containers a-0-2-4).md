# 3DS Pokemon Field Props (BM containers, a/0/2/4)

How to pull XY *map/building prop* models (not pokemon) out of the Pokemon X
ROM, established while extracting the Pokemon Center healing machine
(2026-08). Tooling: `tools/PokemonXPropExporter` in the Pocket-Monsters mod.

## Where things live (Pokemon X romfs)

| GARC | Contents |
| --- | --- |
| `a/0/2/4` | Building/field-object models, one **BM container** per entry. Entry 9 = `room01_bm_display` — the Pokemon Center healing machine / display case. Entries 20/21 = pokecen exterior + door. |
| `a/0/1/3` | Map/area files, one **AD container** per entry (~330 KB-3 MB). Entry 61 (and dupes 141/142) = the Pokemon Center *interior*, which carries the room textures. Exterior town maps reference `pokecen_door`/`pokecen01`. |
| `sound/*.aac` | Plain AAC files with readable names — **no BCSAR parsing needed**. `me_xy_kaifuku.aac` is the heal jingle (2.18 s); `me_*` = fanfares, `bgm_xy_pokecen.aac` = Pokemon Center theme. ffmpeg converts directly. |

Entries are LZ11-compressed inside the GARC (0x11 first byte) — raw `grep`
over the GARC only finds string *fragments*; decompress first
(`scripts/scan-garc.ps1 -GarcPath <garc> -Pattern <regex> [-DumpDir d]`
scans every entry decompressed).

## BM / AD container format

Both are the same trivial layout: `u16 magic ("BM"/"AD"), u16 sectionCount,
u32 offsets[sectionCount+1]` then sections. Keep only sections whose first
bytes are `BCH` (AD containers interleave non-BCH payloads and duplicate
offsets). Each BCH opens directly with SPICA `H3D.Open`; `H3D.Merge`
combines them into one scene.

## The healing machine specifically (`a/0/2/4` entry 9)

- Section 0 = model `room01_bm_display`: 15 meshes, 17 bones, 14 materials,
  **0 textures**.
- Bones: `mb_01..mb_06` = the six pokeball tray slots (arc, ~0.24 m apart at
  game scale), `mb_ligt01..06` = slot lights, `polySurface1-4` = panels.
- Materials `pokec_ray01..06` = vertical beam meshes (texture `room01_ray`);
  `room01_pokecen_dummy1..6` = billboard quads textured with a literal
  "Dummy" placeholder (`room01_pokeicon_dummy`) that the game texture-swaps
  to party icons at runtime — hide them for standalone use.
- Sections 1-4 are named animation BCHs (`_wait`, `_heal` x2, `_cake`) and
  are **material animations only** (UV scroll on rays/screen +
  `Constant0` RGBA blinks on the dummies). No skeletal animation exists —
  drive ball placement/shake procedurally.
- The `_cake` variant is the same display case dressed as a bakery
  (`room01_disp02` texture is literally cakes) — ignore.

**Textures are in the room's map file, not the prop.** Resolve by loading a
donor container (a/0/1/3 entry 61 for room01) and merging only the textures
the prop's materials reference. `PokemonXPropExporter export <garc> <entry>
<outDir> <Name> <texGarc> <texEntry>` does exactly this and emits DAE +
`images/*.png` + `materials.json` (material→texture bindings) + animation
JSONs.

## Unity import (Pocket-Monsters `SetupProps` pipeline)

- `resources/props/<name>/<Name>.dae` → `Assets/PocketMonsters/Prefabs/<Name>.prefab`;
  import scale **0.0254** (same 3DS units as the pokemon rigs — the machine
  comes out 1.40 × 1.89 × 0.94 m, believable).
- Props are grounded/centered in the prefab (ROM props carry their in-room
  offset — the pokecen display floats at counter height).
- A root `BoxCollider` sized to bounds + **tag `T_Block`** makes the
  ModelEntity block walkable-against AND shootable (see Blocks.md,
  "colliding ≠ shootable"). The tag must exist in the UnityProject
  TagManager.
- SPICA DAE material names arrive in Unity with a `_mat` suffix; strip it
  before matching against `materials.json`.

## Standalone-block lessons (2026-08, first in-game iteration)

- **Interior props are single-sided** — invisible from behind once placed as
  a block. The pipeline appends winding-flipped triangles (+flipped normals,
  duplicated vertices/boneWeights) and saves the meshes as assets
  (`MakePropMeshesDoubleSided`); meshes edited in memory are lost from the
  bundle unless persisted via `AssetDatabase.CreateAsset`.
- **Hide parts via materials, not renderers.** ROM props pack several
  logical parts into shared renderers/submeshes, so `renderer.enabled`
  can't hide the cake without killing the body. Hidden-at-rest parts
  (pokeicon dummies, `disp02` bakery content, the `pokec_ray` beams) ship
  as alpha-0 Fade materials; the heal sequence animates the ray materials'
  `_Color`/`_EmissionColor` at runtime.
- **The prop is only the floating screen/tray unit** — the room mesh
  provides the cabinet in-game. The pipeline adds a measured cream
  counter + back tower (`AddHealStationCabinet`): counter top = slot-joint
  min Y minus ball radius (the `mb_0N` joints are ball *resting*
  positions); footprints measured from the "Comb" material renderers.
  Primitive meshes must also be persisted as assets (built-in meshes don't
  ship in bundles).
- **Visual iteration without launching the game**:
  `PocketMonsterPropPreviewHeadless.Run` (Unity batchmode WITHOUT
  -nographics) renders each prop prefab from 4 yaws to
  `resources/prop-previews/`. Don't put preview output under
  `resources/props/` — every subfolder there is treated as a prop.

## Deploy gotcha (bit us 2026-08)

`ModRoot/Resources` (bundle output) and `ModRoot/resources` (ROM + model
sources) are the **same folder** on Windows. A blanket
`Copy-Item Resources` in deploy.ps1 shipped the whole thing — including
`Pokemon X.3ds` — into the game's Mods folder. Deploy scripts must copy
the built bundle files explicitly, never the folder.
