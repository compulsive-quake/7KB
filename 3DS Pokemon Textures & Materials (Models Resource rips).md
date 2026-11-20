# 3DS Pokémon Textures & Materials (Models Resource rips)

How texturing works on The Models Resource Pokémon X/Y FBX rips, and why name
heuristics can't assign their textures. Learned in Pocket-Monsters (July 2026)
after Bulbasaur rendered with the body texture on his eyes ("weird white eyes",
face showing the open-mouth interior).

## Material names are generic — the DAE holds the real binding

- The FBX materials are named `Material #10`, `Material #34`, … (numbering is
  global across the rip set, not per-model), so you cannot match textures to
  materials by name. Bulbasaur: 10=BodyA1, 11=Eye1, 12=BodyB1, 13=Iris1;
  Charmander: 34=Eye1, 35=Body1, 36=FireCoreA1, 37=FireStenA1;
  Squirtle: 60=Body1, 61=Eye1.
- Every rip folder also ships `*_ColladaMax.DAE` (and sometimes
  `*_OpenCollada.DAE`) of the same model, and the DAE carries the authoritative
  `material → texture` binding: `<material id>` → `<instance_effect url>` →
  effect's `<init_from>`. ColladaMax embeds the PNG filename directly;
  OpenCollada goes through an `<image id>` indirection (ids end in `_png`,
  material ids end in `-material`).
- `PocketMonsterAssetPipeline.AssignLooseTextures` parses the DAE
  (`LoadDaeMaterialTextures`) and uses that mapping first; the old name-scoring
  heuristic is only a fallback. Before the fix, every texture ending in "1"
  tied at score 5 and everything got the alphabetically-first texture (BodyA1).

## UV layout: one UV set, textures stacked by whole V units

All submeshes share one UV channel; the mesh selects its texture *region* by
V offset in whole units and relies on **Repeat wrap** (Unity's default):
Bulbasaur BodyA V∈[0,1], BodyB V∈[1,2], Iris V∈[2,2.9], Eye V∈[2.77,2.98].
Each material's island stays inside a single unit interval, so plain Repeat
works — do not clamp, and no V-flip is needed (the FBX UVs already match the
PNGs as shipped).

## Texture set conventions (`pm<dex>_00_*`)

- `<base>1` = diffuse, `<base>2` = shadow/lighting variant, `<base>Nor` =
  normal map (pairs by trimming trailing digits: `BodyA1` → `BodyANor`),
  `<base>1Id` = ID/mask map. `images_shiny/` has the shiny palette.
- **`Nor` maps are NOT tangent-space** — they're multicolored per UV island
  (object-space or similar encoding). Wired into Unity's `_BumpMap` they bend
  lighting differently per island and draw hard seam lines across the body
  (chest/back seams, July 2026). The pipeline no longer applies them.
- These are matte toon-shaded models: leave Standard defaults and the sun +
  sky reflections wash the colors out (orange Charmander reads cream). The
  pipeline sets metallic 0, smoothness 0.1, and disables specular highlights
  and glossy reflections on every body material.
- `Eye1` is a 4×2 **expression atlas** (open / blink / angry / sad …). The mesh
  UVs point at the neutral cell; the ROM animates expressions via material
  UV-offset animations (not exported — eyes stay neutral in Unity).
- `Eye1` has **no alpha**; the pupil is a separate `Iris` mesh drawn over the
  sclera, and `Iris1` is RGBA. The iris material must alpha-blend (Standard
  Fade mode, transparent queue) or pupils render as opaque squares. The
  pipeline enables Fade automatically for any diffuse whose source PNG has an
  alpha channel (`TextureImporter.DoesSourceTextureHaveAlpha`).
## Fire / effect meshes need the TailFire shader (fixed July 2026)

- Charmander's tail flame is two submeshes: `FireCore` (inner) and `FireSten`
  (outer). Their textures are combiner inputs, not diffuse maps: `FireStenA1`
  is grayscale scrolling flame noise, `FireStenAMask` a vertical fade gradient,
  `FireCoreA1/A2` silhouette shapes. Rendered with a Standard material the
  flame is an opaque **black bulb**.
- Fix: `resources\vfx\Shaders\PocketMonstersTailFire.shader`
  (`PocketMonsters/TailFire`) — unlit additive, two `_Time`-scrolled samples of
  the noise texture multiplied by the mask, lerping base→hot colors. The
  pipeline (`CreateFireMaterial`) routes any DAE-mapped diffuse whose name
  contains `firecore`/`firesten` to it; core materials get hotter colors,
  higher `_BaseGlow` (0.65) and no mask so they read as the solid bright
  center. Extend `FireEffectTokens` when future imports ship other effect
  meshes (Charizard, Ponyta, Magmar…).

Related: [[3DS Pokemon Animation Import (SPICA to Unity)]], [[Asset Bundles]]

## Rip-set heterogeneity across all 151 Kanto species (Aug 2026)

Bulk source: `https://www.models-resource.com/3ds/pokemonxy/` — asset pages
`/3ds/pokemonxy/asset/<id>/`, zip at the page's `data-file` href. The Gen 1
section has 149 of 151; **Gastly has no rip anywhere** (exported from the ROM
with `tools/PokemonXModelExporter` instead — SPICA GFPackage→H3D→generic DAE +
PNG textures), and Hypno's only rip is the Sun/Moon page (`pm0097_00_fi.dae`
style). Four zip layout generations:

1. `Pokemon XY/<Name>/` + FBX + `images/`(+`images_shiny/`) — the classic RTB
   layout the pipeline was built for. Some use capitalized `Images/`/`Images_Shiny/`.
2. `Pokemon XY/<Name>/` but textures in `Textures/`/`Shiny/` subfolders.
3. `<Name>/` root with a **rigged DAE only, no FBX** (Onix, Haunter, Jynx, ~30
   more) — textures loose at root or in `Textures\`. Bone names still match the
   ROM skeleton, so retargeting works.
4. `NNN. <Name>/` with obj+mtl+**rigged dae** (Clefairy, Zubat, Golbat,
   Poliwag, Snorlax) — different ripper; textures like `Body1_0.png`; the DAE
   carries a `<controller>` and ROM-matching joint names.

`PocketMonsterAssetPipeline.SetupOne` now falls back to the **shortest .dae**
as the model when a folder has no FBX (Unity imports Collada natively).

**DAE-only rips are in 3DS units but declare `<unit meter="1"/>`** (layouts 3
and 4, plus the ROM-exported Gastly DAE with no `<unit>` at all). The FBX rips
declare `meter="0.0254"` so Unity's file scale fixes them automatically; the
DAE ones imported ~40x too large (126 m Chansey, 494 m Onix) — giant in-game,
and their portraits came out fully transparent because the portrait camera's
fixed 100 m far plane clipped everything (found 2026-09-01: 34 species had
plain-pokeball item icons). `SetupOne` now sets `useFileScale=false,
globalScale=0.0254` on a DAE fallback whose header lacks a real unit
conversion (`DaeDeclaresUnscaledUnits`); `ResolvePositionScale` derives the
animation position scale from the imported rig, so the retargeted clips follow.
The portrait renderer also sizes its clip planes from the framing distance and
warns when a subject is over 15 m tall. Quick check for this class of bug:
`grep "idle pose sanity check" UnityProject/Logs/headless.log` — heights
should be single-digit metres.

**Three DAE rips bake a uniform scale into the rig** instead of leaving raw
3DS units: Onix (Armature node 0.0254), Haunter (0.3461), Tauros (0.3444) —
same factor on the root `<node>` matrix, every skin's `<bind_shape_matrix>`,
and the 3x3 block of the inverse bind matrices (translation columns stay in
3DS units). Unity keeps the node scale on the hierarchy, so the mesh ends up
scaled twice while the retargeted clips (ROM units vs the rig's world bind
pose) drive the bones once — Onix rendered as pebbles along a 12 m spine,
Haunter/Tauros squashed/stretched (sanity check shows posed height ≫ rest
height, e.g. `Tauros 4.37 m vs rest 1.21 m`). `SetupOne` now runs
`NormalizeDaeArmatureScale` on the staged DAE copy under
`Assets/PocketMonsters/Source/` (never on `resources/models`): divides the
scale out of the root node and bind shape, multiplies it into the inverse
bind 3x3s — skinning is unchanged, rig is plain 3DS units like every other
rip. Verified numerically (numpy) before shipping.
Staging normalizer: `.extracted/models-resource/` + the staging logic in the
import session — folds every variant into `resources/models/NNNN-Prefab/` with
`images/` + `images_shiny/`. `FireEffectTokens` gained `firegeom` (Gastly's gas
aura texture family).
