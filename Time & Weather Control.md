# Time & Weather Control

How to freeze/set the world clock and force weather from a mod (verified against 7DTD 3.0 decompile, July 2026; used by zPhone's God-app "Clear Noon" toggle).

## Freezing / advancing time

- The clock is advanced by `GameManager.updateTimeOfDay()`, which reads `GameStats.GetInt(EnumGameStats.TimeOfDayIncPerSec)`. **Setting it to 0 freezes time-of-day** (vanilla still calls `world.SetTime(world.worldTime)` every 100 ms to keep clients synced).
- Default value is derived in `GameModeAbstract.Init`: `TimeOfDayIncPerSec = 24000 / (DayNightLength_minutes * 60)`. Restore a frozen clock by recomputing this from `GamePrefs.GetInt(EnumGamePrefs.DayNightLength)` — don't cache the old value.
- **It is re-derived at every world start**, so a persistent freeze must be re-applied after world load (zPhone uses a once-per-second enforcer MonoBehaviour).
- Set an absolute time with `world.SetTime(day * 24000UL + hour * 1000UL)`. One game day = 24000 ticks, noon = 12000.

## Forcing weather

Static fields on `WeatherManager`; sentinel values mean "not forced":

| Field | Off value | Notes |
|---|---|---|
| `forceClouds` / `forceRain` / `forceSnowfall` / `forceWind` | `-1f` | 0..1 range |
| `forceTemperature` | `-100f` | °F. Rain falls as snow at ≤ 32 |

- `WeatherManager.BaseTemperature` is a public const = **70** (°F) — the "default forest" baseline temperature.
- After changing force fields set `WeatherManager.needToReUpdateWeatherSpectrums = true` and call `WeatherManager.Instance.CloudsFrameUpdateNow()` so the sky updates immediately.
- **`WeatherManager.Cleanup()` resets all force fields on world exit** — same re-apply caveat as the time freeze.

## Biome atmosphere tint ("smokey" wasteland air) — and forcing it clear

The hazy/smokey look of wasteland (and the tints of desert/snow) is **not
weather fog** — wasteland's `<Fog>` weather param is 0–5%, same as pine
forest. It comes from per-biome **color spectrums**: each biome loads an
`AtmosphereEffect` from `Textures/Environment/Spectrums/<m_SpectrumName>/`
(sky / ambient / sun / moon / fog / fogfade `.tga` strips) that tints the sky
and distance haze. `BiomeDefinition.m_SpectrumName` defaults to the biome
name; a top-level `<spectrum name="..."/>` in biomes.xml overrides it
(wasteland sets `wasteland`; pine_forest has none → default-ish air).
Blending across nearby biomes happens in
`BiomeAtmosphereEffects.getColorFromSpectrum` via `BiomeIntensity`.

**To force clear air everywhere**: set
`world.BiomeAtmosphereEffects.ForceDefault = true` — a built-in flag (the
world editor sets it, alongside `SkyManager.SetFogDebug(0f)`) that makes
`Update()` use `BiomeIntensity.Default` (pure "default" spectrum). Gotchas:

- `BiomeAtmosphereEffects.Init` resets `ForceDefault = false` on every world
  load — re-apply via a Harmony postfix on `Init` for persistence.
- `Update()` early-outs while the player stays on the same block; after
  turning the flag OFF, invalidate the (publicized) `playerPosition` field
  (e.g. `int.MinValue` vector) or the old air lingers until the player
  crosses a block boundary.
- Weather spectrums (Rainy/Stormy/BloodMoon) are separate
  (`WeatherManager.atmosphereSpectrum`) and still blend on top — rain still
  looks rainy.

Implementation: zPhone `GodClearAir.cs` ("Clear Air" God-app toggle).

## Blocking status effects (buffs) on the player

All status effects (bleeding, infection, broken limbs, stun, food/water debuffs) route through `EntityBuffs.AddBuff(string, ...)`. A Harmony prefix returning `false` when `__instance.parent is EntityPlayerLocal` blocks them at the source — removing after the fact via `RemoveBuff` does NOT undo the buff's `onAdded` triggers, so block in the prefix. Resolve the method with a reflection `TargetMethod()` (first `AddBuff` overload whose first param is `string`) because TFP has shipped several signature variants — see the pattern in "Harmony Patching". Implementations: zPhone `GodNoStatusChange.cs`, Scepters `BuffPatch.cs`.
