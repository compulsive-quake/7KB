# 3DS Pokémon Animation Import (SPICA → Unity)

How to convert Pokémon X/Y (3DS) skeletal animations from the ROM into Unity
AnimationClips that play correctly on The Models Resource FBX rips. Learned in
Pocket-Monsters (July 2026) after Bulbasaur's bulb spun on a bogus axis and his
vines stayed straight.

## Pipeline recap (Pocket-Monsters repo)

- ROM: `Z:\Roms\Nintendo 3DS\Pokemon X (USA) (En,Ja,Fr,De,Es,It,Ko).3ds`.
  Scripts expect a local copy at `resources\Pokemon X.3ds` (gitignored) —
  `scripts\extract-pokemon-x-animations.ps1` does `Join-Path $root $RomPath`,
  so an absolute `-RomPath` on another drive breaks; copy the ROM in instead.
- `.tools\` (Ohana3DS, 3dstool, plus a `git clone https://github.com/gdkchan/SPICA`)
  and `.extracted\` are gitignored and regenerable: run
  `scripts\install-ohana3ds-tools.ps1`, clone SPICA to `.tools\SPICA`, then
  `scripts\extract-pokemon-x-animations.ps1` (needs the exporter's csproj which
  compiles SPICA sources directly).
- `tools\OhanaAnimationExporter` (SPICA-based) reads `*_model.pc` + `.pb`/`.pk`
  motion containers → JSON (per-bone Euler XYZ radians + translations, and the
  full skeleton bind pose). `scripts\export-pokemon-x-unity-animations.ps1`
  runs it for every `resources\models\NNNN-*` folder.

## GARC a/0/0/7 layout — slots must be named from the data (fixed July 2026)

The Pokémon model GARC is uniform **8-entry blocks per FORM**: main model
(PC), material (PF), 3 textures (PT), battle anims (PB), refresh anims (PK),
LOD model (PC, no pm string). But female and Mega form blocks are interleaved
right after their base form (Venusaur = 3 blocks: base, female `pm0003_01`,
Mega `pm0003_51`; Charizard = 3; Butterfree female, …), so **block index ≠
dex number**. The old `slot = (entry-4)/8 + 1` arithmetic silently gave
Charmander (block 5, entry 44) *Mega-Venusaur's* animations — he played a
quadruped idle and lay face-down with his head detached. Symptom signature:
exported clip names carry the wrong internal id (`pm0003_01_ba10_wait…` in a
pm0004 folder), skeleton root bone is another species' Japanese name
(`fushigibana` = Venusaur; Charmander is `hitokage`, Squirtle `zenigame`),
and `ResolvePositionScale` lands far from 0.0254. The extractor now reads the
`pm(\d{4})_(\d{2})` string out of each block's main model and names slots
from it — first block per dex → `slot_NNNN` (base form), later same-dex
blocks → `slot_NNNN_altK`. When importing new Pokémon, always sanity-check
the exported JSON's clip-name prefix matches the folder's dex number.
- `UnityProject\Assets\Editor\PocketMonsterAssetPipeline.cs` turns the JSON
  into `.anim` curves on the imported FBX rig.

## The coordinate math (verified numerically, exact match)

Ground truth from SPICA `H3DBone.Transform`: bone local transform is
`S * Rx * Ry * Rz * T` with **row vectors** (System.Numerics), i.e. X applied
first. In Unity (column-vector) quaternion terms:

```
q_src = AngleAxis(z°, forward) * AngleAxis(y°, up) * AngleAxis(x°, right)   // X innermost!
```

Composing `AngleAxis(x)*AngleAxis(y)*AngleAxis(z)` (Z first) is the classic
mistake — bones with multi-axis bind rotations (Bulbasaur `Feeler` bind is
(−π, 1.566, −π), gimbal territory) then rotate around a completely wrong axis.

Unity's FBX importer mirrors the **X axis** on these rips (RH→LH):

```
q_unity = (q_src.x, −q_src.y, −q_src.z, q_src.w)
t_unity = (−t.x, t.y, t.z) * fileScale        // fileScale = 0.0254 (inches→m)
```

With that mapping the FBX bind pose equals the ROM bind pose exactly for all
rips checked so far (Bulbasaur, Charmander, Squirtle — the Models Resource
rips are ROM-faithful). The July 2026 "Charmander is re-posed 180°" scare was
actually the wrong-species GARC slot bug above: his skeleton was being
compared against Mega Venusaur's. Keep the retarget below anyway — it is a
no-op for matching rigs and protects against genuinely re-posed rips.

## Bind-pose retargeting (fixed July 2026)

`PocketMonsterAssetPipeline` computes, per bone, the bind delta
`D(b) = romBindWorld(b)⁻¹ × fbxBindWorld(b)` (both root-relative; ROM bind
world built by walking the exported JSON skeleton with the mapping above,
FBX bind world read from the imported rig's rest transforms). Each frame's
local TRS is then written as:

```
unityLocal = D(parent)⁻¹ × romLocal × D(bone)
```

For a bone whose FBX parent isn't a ROM bone (root bones under wrapper
nodes), `D(node)` degenerates to `fbxBindWorld(node)`. When the rig matches
the ROM bind pose every delta is identity and this reduces to the old direct
write, so matching rigs (Bulbasaur) are bit-identical. The mesh deforms
exactly as the ROM intended relative to the pose it was actually skinned in,
so this works for any future rip regardless of its export pose.

The build also samples each idle clip on a throwaway clone
(`ValidateIdlePose`, BakeMesh bounds) and warns if the posed height collapses
below 55% of rest **while the footprint grows** — the signature of a
fallen-over model. (Height alone false-positives on Bulbasaur, whose idle
tucks 3.8 m of extended vines down to 2.1 m.)

## Gotchas

- **Translations are animated, not just rotations.** Vine/feeler root bones
  (`LFeelerC01`/`RFeelerC01`) are `IsWorldSpace` bones that SPICA converts to
  local space with large per-frame translations. Dropping translation curves
  leaves the vines frozen straight in rip pose ("antennas").
- **Scale is animated too, and it's how the vines hide.** Bind scale is
  (1,1,1) on every bone, but idle clips animate every feeler joint to
  scaleX 0.1 — compounding down the 10-bone chain, which tucks the vines
  into the body — and `ba20_buturi01` ramps scaleX from ~0.09 up to ~1.6 as
  the vine whips out. Write `localScale.x/y/z` curves as-is (scale is
  unaffected by the X-mirror and by fileScale) or the vines stay frozen
  straight at full extension. Fixed in Pocket-Monsters July 2026
  (`AddBoneCurves` in `PocketMonsterAssetPipeline.cs`).
- GF1 motions never set the H3D looping flag, so the exported `looping` field
  is always false. Decide looping by clip name (`wait`/`sleep`/`drowse` loop;
  attacks like `ba20_buturi01` play once). The asset pipeline adds an
  exit-time transition from each one-shot state back to the idle wait state.
- Sample curves with SPICA's `H3DFloatKeyFrameGroup.GetFrameValue` (Hermite),
  not hand-rolled linear interpolation.
- Clip name roles: `ba10_wait*` idle, `ba20_buturi` physical attack,
  `ba21_tokusyu` special attack, `ba30_damage*` hurt, `ba41_down` faint,
  `kw*` refresh/amie animations.
- No locomotion clips exist anywhere in X/Y (verified July 2026 across all
  722 catalog entries): the only suffixes are `ba01_land*`, `ba10_wait*`,
  `ba20_buturi*`, `ba21_tokusyu*`, `ba30_damageS01`, `ba41_down01`, and
  `kw01/10/11/20/21/30-36/50/60_*`. Gen 6 has no following Pokemon, so no
  walk/run cycles were shipped. `kw33_move*` is an in-place Amie movement
  emote (hop/shuffle), not a walk cycle — closest built-in stand-in for
  locomotion. Real per-species walk/run cycles first appear in Let's Go
  (Switch, GFBANM format — same skeleton lineage but a separate import
  pipeline) if faithful walking is ever needed.
- ValidateBindPose now logs a one-line summary per model ("FBX rig differs
  from ROM bind pose on N bone(s) … retargeting") instead of per-bone
  warnings — mismatches are expected and handled. Check
  `UnityProject\Logs\headless.log` for the `idle pose sanity check` lines
  after adding a new model; a "height collapsed … footprint grew" warning
  means the retarget failed for that rig.

Related: [[Asset Bundles]], [[Rotation System]], [[Coordinate System]]
