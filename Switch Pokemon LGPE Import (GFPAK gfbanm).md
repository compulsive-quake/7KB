# Switch Pokemon LGPE Import (GFPAK / gfbanm)

Part of the [7DTD Modding Knowledgebase](README.md). How the Pocket-Monsters
mod extracts Pokemon Let's Go (Switch) assets — used for the walk/run
locomotion clips that Pokemon X/Y (3DS) simply does not have (see
[3DS Pokemon Animation Import (SPICA to Unity)](3DS%20Pokemon%20Animation%20Import%20(SPICA%20to%20Unity).md)).

## XCI → romfs

- `tools\SwitchRomfsExtractor` (LibHac 0.19.0 NuGet, .NET console app) opens the
  XCI directly with the user's Ryujinx keys
  (`%APPDATA%\Ryujinx\system\prod.keys`), finds the largest Program NCA, and
  lists (`list`) or selectively extracts (`extract <outDir> <pathRegex>`) romfs
  files. No hactoolnet needed — the original LibHac/hactool GitHub repos are
  gone (DMCA), but the LibHac NuGet package remains.
- Gotcha: pass path regexes from PowerShell, not Git Bash — MSYS path
  conversion silently mangles patterns containing `/`, matching 0 files.
- LGPE layout: `bin/archive/pokemon/pmNNNN_FF.gfpak` (NNNN = national dex,
  FF = form: 00 normal, 01 female?, 51/52 Mega) — 209 paks; tables in
  `bin/pokemon/table/`; move VFX in `bin/battle/waza/{particle,model,camera,
  sequence}` keyed `ew###` (222 distinct moves in LGPE vs ~620 in XY).

## GFPAK container

`tools\LetsGoAnimExporter` parses it (ported from Switch Toolbox GFPAK.cs):
header `GFLXPACK`, i32 version, u32 pad, u32 fileCount, i32 folderCount, u64
fileInfoOffset, u64 hashArrayOffset, u64 folderArrayOffset. Folder entries:
u64 folderHash, u32 count, u32 pad, then per file {u64 nameHash, i32 fileIndex,
u32 pad}. File infos: u16 level, u16 compression (2 = LZ4 block; K4os
decodes), u32 decompSize, u32 compSize, u32 pad, u64 offset.

- **File names are FNV-1a-64 hashes with a NON-STANDARD offset basis
  `0xCBF29CE484222645`** (standard is `...325`; see pkNX FnvHash). Resolve names
  by parsing the `.gfbanmcfg` FlatBuffers configs in the same pak (they list
  `{Name, File}` per animation) and hashing `File`.
- gfb* files are bare FlatBuffers; classify by first int32 (root offset):
  0x04/0x14 gfbanm, 0x18 gfbanmcfg, 0x20 gfbmdl, else BNTX/BNSH magics.
- Generated FlatBuffers C# from Switch Toolbox needs the **v1.10.0** runtime
  sources (`StartObject`/public `Table` fields — v1.12+ breaks compile).

## Formats & conversion

- gfbmdl: bones with Name/Parent(index)/Scale/Rotation(euler)/Translation.
  **LGPE skeletons are bit-identical to the 3DS rigs** — same bone names, same
  units (inches), same axes; Bulbasaur `Waist` bind r=(0,-1.31358,1.5708)
  t=(0,19.786,-11.310) matches the GARC export. So LGPE clips go through the
  existing Unity retarget pipeline with NO coordinate changes: the exporter
  emits the same JSON schema as OhanaAnimationExporter (`letsgo.json` next to
  `battle.json`/`refresh.json`) and PocketMonsterAssetPipeline ingests it
  unchanged.
- gfbanm: per-bone track unions — Fixed/Dynamic/Framed8/Framed16 for vector
  (float3) and quat. Rotations are 48-bit packed quats (3×u16): low 3 bits =
  swizzle index + sign flag, then 3×15-bit signed components scaled by
  `1/(0x399E·√2)`; decode ported from Toolbox `PackedToQuat`. Bake per frame,
  slerp between keys, convert to euler ZYX (matches the pipeline's
  q = qZ·qY·qX composition).
- Clip naming: `fi01_wait01` (field idle), `fi20_walk01`, `fi21_run01` — every
  species has them (LGPE followers). `fi*` names don't collide with the 3DS
  `ba*/kw*` sets. Walk/run are 60 fps while most clips are 30 — the JSON now
  carries per-clip `frameRate` and the pipeline honors it (falls back to the
  file-level rate).

## Usage

```
LetsGoAnimExporter <pak> dump
LetsGoAnimExporter <pak> export <out.json> [--filter regex] [--pos-scale N]
```

E.g. `... pm0001_00.gfpak export resources/models/0001-Bulbasaur/animations/letsgo.json --filter "fi01_wait|fi20_walk|fi21_run"`, then rebuild the bundle
with `scripts\build-bundle.ps1`.

Related: [[3DS Pokemon Animation Import (SPICA to Unity)]], [[Asset Bundles]], [[Entities]]
