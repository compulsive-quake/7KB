# 3DS Pokémon Move VFX Textures (CGFX TXOB)

Part of the [7DTD Modding Knowledgebase](README.md). How to pull the battle
move particle textures (`etxp_*`) out of the Pokémon X ROM and ship them in a
7DTD asset bundle. Learned in Pocket-Monsters (July 2026) while fixing magenta
placeholder particles on move VFX. Companion to
[3DS Pokemon Animation Import (SPICA to Unity)](3DS%20Pokemon%20Animation%20Import%20%28SPICA%20to%20Unity%29.md)
and [Runtime Procedural VFX](Runtime%20Procedural%20VFX.md).

## Where the effects live

- `a/0/3/3` in the Pokémon X RomFS is the main battle-move VFX GARC: 1,779
  uncompressed CGFX files keyed by `ew###` (### = move id). Supporting CGFX in
  `a/1/0/2`, `a/1/3/5`, `a/1/4/4`, `a/2/4/7`.
- `scripts\extract-pokemon-x-vfx.ps1 -Extract -ArchivePath "a\0\3\3"` extracts
  them to `.extracted\pokemon-x\vfx\...` and regenerates
  `..\zphone\webapp\public\data\pokemon-x-vfx-catalog.json` (move id → CGFX
  entries + texture names). Note the extract folder name starts with a dot
  (`.extracted_pokemon-x_work_romfs_a_0_3_3`) — plain `ls` hides it.

## SPICA cannot parse these CGFX — walk the TXOB dict manually

`SPICA.Formats.CtrGfx.Gfx.Open()` throws (`Stream length must be
non-negative...`) on every Pokémon X effect CGFX: its full-scene deserializer
chokes on the embedded emitter structures. The textures themselves are plain
TXOB objects, so `tools\PokemonXVfxTextureExporter` (Pocket-Monsters repo)
parses just those and reuses SPICA's `TextureConverter.DecodeBitmap` for the
PICA pixel formats. Layout (all pointers are **self-relative** to the pointer
field's own position):

- Header: `CGFX` magic, u16 header length at +0x06 (= DATA section offset).
- `DATA` + u32 size, then 16 dict slots of `{s32 count, s32 offset}`;
  **slot 1 is textures** (slot 0 models).
- `DICT`: magic, u32 size, s32 entry count, 16-byte root node, then one
  16-byte node per entry — name ptr at +0x08, object ptr at +0x0C.
- TXOB: u32 type at +0x00 (`0x20000011` = image texture; skip others, e.g.
  `0x20000004` texture references also say "TXOB"), name ptr +0x0C,
  height +0x18, width +0x1C, PICA format +0x34, image-data ptr +0x38.
  Image data struct: height/width, u32 data length +0x08, buffer ptr +0x0C
  (points into the IMAG section).

Usage: `PokemonXVfxTextureExporter.exe <out-dir> <file.cgfx>...` → one
`<textureName>.png` each (first writer wins) + `textures.json` name→sources map.

## Texture facts

- Nearly all `etxp_*` textures are **grayscale masks** (L8/LA8/L4/A4) meant to
  be *tinted by particle vertex color* — additive blending. Only a few are
  truly colored (e.g. `etxp_leaf01/02` leaf sprites, ETC1/RGBA) and want
  alpha-blend instead.
- Sizes are small (16×16 – 256×128); the whole starter-move set (49 textures)
  is ~300 KB of PNG.

## Shipping them in the 7DTD bundle (Pocket-Monsters pattern)

- `UnityProject/Assets/PocketMonsters/` is gitignored/regenerated — committed
  source of truth is `resources\vfx\{Textures,Shaders}`; `build-bundle.ps1`
  copies it to `Assets/PocketMonsters/Vfx` before the headless build.
- Ship **custom .shader files** (`PocketMonsters/ParticleAdditive`,
  `.../ParticleBlend`) in the bundle instead of using built-in particle
  shaders — the game build may have stripped those, which also renders magenta.
- `SetupVfxMaterials()` in `PocketMonsterAssetPipeline.cs` makes one
  `vfx_<textureName>.mat` per texture; `BuildBundle()` adds them to
  `assetNames` (materials pull textures + shaders in as dependencies).
- Runtime: `DataLoader.LoadAsset<Material>("#@modfolder(PocketMonsters):Resources/pocketmonsters.unity3d?Assets/PocketMonsters/Vfx/Materials/vfx_etxp_fire01.mat")`,
  then assign `ParticleSystemRenderer.sharedMaterial`. A runtime-created
  `ParticleSystem` with no material is exactly what renders as magenta boxes.
  Compiling against `DataLoader` needs a reference to `Unity.Addressables.dll`
  from the game's Managed folder (an overload uses `AssetReference`).
- Cache loaded materials in a static dict but **re-check `!= null` before
  reuse** — `Resources.UnloadUnusedAssets()` can destroy them (see
  [Runtime Procedural VFX](Runtime%20Procedural%20VFX.md)); reload on fake-null.

## Visual index of useful etxp_* masks (checked July 2026)

Viewed the PNGs directly; names are not always what you'd guess:

- `etxp_shock01` — radial spike burst (rays only). `etxp_shock02` — starburst
  **with a ring hole in the middle**; best single texture for a "pokemon exits
  ball" flash. `etxp_shock03` — soft blobby gear/ring.
- `etxp_circle01` — thin faint ring (shockwave). `etxp_circle11` — quarter
  radial gradient (corner-mirrored glow, awkward for particles).
- `etxp_ball01/02` — literal pokeball sprites, **not** soft glows.
- `etxp_line01` — vertical streak; use with `ParticleSystemRenderMode.Stretch`
  for radial sparks. `etxp_ring12` — squiggle, not a ring.

Pokeball release burst recipe (`SpawnOpenBurst` in
`src/ItemActionThrowPokeball.cs`, Pocket-Monsters): layered one-particle
billboards — shock02 white 0.5→3.2 m over 0.5 s spinning +40°/s, shock01 cyan
counter-spinning −70°/s, circle01 ring 0.2→1.8 m, plus a 45-particle stretched
line01 spark burst. Grow via `sizeOverLifetime` curve (startSize = final size,
curve starts at from/to ratio); fade alpha in over the first 12 % so the pop
isn't a hard cut.
