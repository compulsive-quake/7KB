# Vehicle Reflections (Shiny SSRR)

Why modded vehicles look flat/matte in 7DTD no matter how glossy their
Standard materials are (confirmed 2026-08-04 on AssettoCar-generated cars,
`_Glossiness 0.85` reading as clay):

## How 7DTD reflections work (V 3.1)

- **Screen-space reflections** are the third-party asset **Shiny Screen
  Space Raytraced Reflections** (`ScreenSpaceReflections.dll`,
  namespace `ShinyScreenSpaceRaytracedReflections`), driven by
  `OptionsGfxSSReflections` via `ReflectionManager.ApplyCameraOptions`
  (a `ShinySSRR` component on the player camera).
- Shiny SSRR is **opt-in per object**: only renderers registered through a
  `Reflections` component (on the object, `scope = IncludeChildren`) get
  reflections composed. Vanilla vehicle prefabs ship the component baked
  in; a mod's asset bundle **cannot** carry it (the type lives in the
  game's dll), so bundle-built vehicles silently get NO SSR at all.
- With `smoothnessSource = Material` the component reads each material's
  `_Glossiness` (and `_MetallicGlossMap`/`_BumpMap`), so Standard
  materials drive reflection strength exactly as expected once registered.
- Environment probes: `ReflectionManager` also maintains one realtime
  `ReflectionProbe` (400 m box, importance 10, custom cubemap, follows the
  player) — quality slider sets resolution 64–512, intensity ~0.55–0.68.
- Enum values (set via reflection): `Scope.IncludeChildren = 10` (NOT 1),
  `SmoothnessSource.Material = 1`.

## The fix in AssettoCarRuntime (v0.3.0)

`AssettoReflections.Ensure(ev)` adds the game's `Reflections` component to
`ev.emodel.GetModelTransform()` with scope/smoothness set via reflection
(`Type.GetType("ShinyScreenSpaceRaytracedReflections.Reflections,
ScreenSpaceReflections")`) — no compile-time reference, so the runtime
still loads on dedicated servers where the dll is absent. After setting
fields, call the component's `Refresh()` — AddComponent runs
OnEnable/Refresh before the fields are set.

**Hook placement gotcha:** `EntityVehicle.Update()` does NOT run for
parked vehicles, so a hook there never fires until someone drives. Sweep
from `AssettoHost.Update` instead (like AssettoPaint.Tick): every ~1 s,
iterate `world.Entities.list` and `Ensure` each of our vehicles. `Ensure`
must also retry while `emodel.GetModelTransform()` is still null — the
model streams in async after the entity exists.

Log tell: `[AssettoCar] SSR reflections hooked for entity <id>.`
