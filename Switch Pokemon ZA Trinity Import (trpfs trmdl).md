# Switch Pokemon Z-A Trinity Import (trpfs / trmdl)

How to open Pokemon Legends Z-A's archives and parse its models, established
2026-08-06 while extracting the Pokemon Center healing booth for the
Pocket-Monsters 7DTD mod. Tooling: `tools/ZaTrinityDumper` in that repo.

## NSP → romfs

`tools/SwitchRomfsExtractor` now handles **NSP** as well as XCI: NSPs are
PFS0 (`LibHac PartitionFileSystem.Initialize`), and the title key ships in
an embedded `.tik` — parse with `LibHac.Tools.Es.Ticket`, then
`keySet.ExternalKeySet.Add(new RightsId(...), new LibHac.Spl.AccessKey(titleKey))`
before opening NCAs. Same largest-Program-NCA selection as XCI.

Z-A romfs is tiny: `arc/data.trpfs` (3.3 GB ONEPACK) + `arc/data.trpfd`
(descriptor) + Wwise audio (`audio/wwise/bin/Switch/*.bnk`, `Stream.pck`).
The heal jingle will be in `ME.bnk`/`Stream.pck` (see "Extracting WEM
Audio" note — carve RIFF, decode with vgmstream).

## Trinity archives — use pkNX (it has native ZA support)

Clone `github.com/kwsch/pkNX` (shallow, into `.tools/pkNX`; targets
net10.0). `pkNX.Structures.FlatBuffers.ZA.Trinity.TrinityFileSystemManager`
opens trpfs+trpfd directly. Key facts:

- ~9,900 packs, `GetPackPath(i)` returns REAL readable pack paths (slashes
  stripped in the name, e.g. `arc/fieldmodelt1t1_bt1_b_pokemon_center...trpak`).
- Inner files are FNV1a-64-hashed. Full readable file paths are recoverable
  from world scene files (`worldik_scene*`/`worldik_obj_template*` packs
  embed plain `field/model/.../x.trmdl` strings). Then
  `manager.GetPackedFile(FnvHash.HashFnv1a_64(path))` fetches any file by
  path directly.
- Compression per file: none/Zlib/LZ4/Oodle. Oodle needs
  `oo2core_8_win64.dll` next to the exe (present in several installed Steam
  games, e.g. COD MW2 — copy locally, never commit).

`ZaTrinityDumper` modes: `packs` (list), `extract <regex>` (dump packs),
`getfile <path;path...>` (fetch by full path), `probe-model` (parse check).

## Model formats — PLA schemas still fit

**Z-A trmdl/trmsh/trmbf/trskl parse cleanly with pkNX's PLA-era FlatBuffers
schemas** (`pkNX.Structures.FlatBuffers.Arceus.Mesh/MeshBufferTable/Skeleton`,
generated from `FlatBuffers/Arceus/Schemas/Poke/Model/*.fbs`). Parse with
`X.Serializer.Parse(byte[])` — needs `using FlatSharp;` for the overload.
- `.trmdl` = tiny manifest listing trmsh/trskl/trmtr names.
- `.trmsh` = shapes → submeshes (IndexCount/Offset + material name),
  vertex `InputLayoutElement`s, bbox; names its `.trmbf`.
- `.trmbf` = raw index/vertex byte buffers, parallel to shapes.
- `.trskl` = TransformNode tree (Transform/Joint/Locator) + bone matrices.
- `.trmtr` = materials; texture names in plain text (`*_alb/_nrm/_mtl/_ao/
  _emv/_pck.bntx`). BNTX decode is NOT in pkNX — use Switch Toolbox code.

## Pokemon Center booth assets (the reason this note exists)

- Machine (glass-dome ball bed): `field/model/t1/t1_b/t1_b_pokemon_center/
  t1_b_pokemon_center_machine.*` — skeleton has `ball01..ball06` + `shelf`
  slot nodes; meshes: base/cover/chamber/glass1-3/shelf(+line). ~1.4 m wide,
  1.38 m tall, counter-top scale.
- Counter + interior: same folder, `_komono.*` (includes
  `t1_b_pokemon_center_counter_lod0_shape`, ~3.7 m) and `_in.*` (walls).
  Exterior/holo sign: `_out`, `_holo*`.
- Attendant ("nurse"): Z-A NPCs are modular — base body (`ik_charamodel_pcp`
  etc.) + dress `df_drs0004_00_pclady_f` ("PC lady") + matching `df_face*`/
  `df_hrs*` parts. Posing needs tranm animation parsing (no PLA schema in
  pkNX — TBD).
- Heal machine effect data: `ik_effectdatafieldpokecen pokecen_machine.trtml`.

## Mesh + texture decode (working, 2026-08-06)

- `ZaTrinityDumper export-obj` decodes trmsh/trmbf into OBJ: per-shape
  vertex stride from `VertexLayout[0].Size[0]`, POSITION = RGB_32_FLOAT,
  NORMAL = RGBA_16_FLOAT (C# `BitConverter.ToHalf`), TEXCOORD0 =
  RG_32_FLOAT; indices UINT16; submeshes carry `AppliedMaterial`. **Do NOT
  flip V** — Trinity texcoords are already OBJ-convention (v=0 bottom); the
  original `1-v` flip sent diffuse islands into black texture filler (the
  machine dome rendered black, the counter "mis-textured"; fixed
  2026-08-06 in the dumper and by rewriting the extracted OBJs' vt lines).
  Also writes `<name>.nodes.json` (accumulated node
  translations — the machine's `ball01..06` slots).
- `ZaTrinityDumper export-png`: own minimal BNTX reader (`BntxDecoder.cs`)
  — scan for `BRTI`, fields at fixed offsets (format @+0x1C, w/h @+0x24/28,
  blockHeightLog2 @+0x34, data-ptr table @+0x70), Tegra X1 GOB deswizzle,
  then NuGet **BCnEncoder.Net** for BC1-7 + ImageSharp PNG. All 19
  pokecenter textures decoded on the first try (BC7/BC1 mix).
- Composition: `scripts/compose-za-booth.py` merges counter (from _komono,
  canopy rail faces above y=2.0 stripped — its posts live in another room
  model) + machine into `resources/props/pokecenterbooth/` (OBJ +
  materials.json + slots.json + jingle). Z-A booth counters are L-shaped
  with a service pass-through gap — that gap is authentic.
- Unity: SetupProps accepts .obj (scale 1.0 — our exporters emit meters;
  DAE/FBX stay 0.0254 ROM units). **Unity's OBJ importer mirrors X**;
  slots.json locators auto-flip by comparing mesh vs slot center signs.
- **`_emi` materials are additive overlays, not diffuse**: the machine's
  `t1_b_pokemon_center_mat_machine_emi` re-covers the dome/chamber/shelf
  surfaces with hugely tiled UVs (u spans ~100) and binds the mostly-black
  `shelf_emv` dot-matrix texture. Rendered opaque Standard it paints the
  whole dome glossy black (first shipped build). The pipeline's glow-strip
  branch (Legacy Particles/Additive, 0.5-grey tint) now matches `_emi`
  alongside `line`/`_light` so black renders invisible and only the light
  dots glow.

## Wwise heal jingle

`ME.bnk` has only 16 embedded WEMs (DIDX/DATA carve → vgmstream-cli →
wav). Identified the heal fanfare **without listening** by ranking chroma
(pitch-class) cosine similarity against XY's `me_xy_kaifuku` (melody is
franchise-constant): top-3 were 774746048 / 138645578 / 642452673; onset
rhythm (fast even run + resolve) picked **642452673** (4.0 s). Runners-up
kept in `resources/za-jingle-candidates/` — if the in-game jingle sounds
wrong, copy a candidate over
`resources/props/pokecenterbooth/pm_za_heal_jingle.wav` and rebuild.

## Status (2026-08-06 end of day)

2026-08-06 (later): the old XY `pm_healstation` block was deleted (block def,
localization, icon, `resources/props/healstation/`, cabinet code in the asset
pipeline); `pm_pokecenter_booth` is the only heal block and always plays the
Z-A jingle. Its item icon is now Unity-rendered with a transparent background
(`PocketMonsterPropIconRenderer` → `UIAtlases/ItemIconAtlas/pm_pokecenter_booth.png`,
difference matting like the portraits).

In-game: `pm_pokecenter_booth` block ("Pokemon Healing Machine", 1x2x1) =
**machine only**. First in-game test showed the counter pieces mis-textured
and laid out as a broken U, so the user cut scope to just the machine
(which rendered perfectly: dome, screen, dispenser, cart). Balls drop into
the six-slot bed (scale auto-fits slot spacing), Z-A jingle, same heal
flow as pm_healstation. Multi-block dims changed 5,2,3 → 1,2,1: old placed
instances must be broken and re-placed after redeploy.

SHELVED (user call): the PC-lady attendant. Extraction state + open
questions live in the mod's task #9 description — key unsolved bits:
embedded-file→name mapping inside trmdt motion packs (subfile hashes are
full-path FNV1a-64 but the charamotion path convention is unknown; one
real path string seen: `ik_chara/savm_cc_vr/tr0034_00_pclady_f/...ccdatam`),
and the full df female body rig location (dress .trskl packs are 304-byte
attachment stubs; no df base-body pack exists).
