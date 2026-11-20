# 3DS Pokemon Menu Icons (BCLIM a/0/9/3)

Part of the [7DTD Modding Knowledgebase](README.md). How to extract the 2D Pokemon
menu/pokedex sprites (40x30 box icons) from the Pokemon X ROM for use as 7DTD item
icons. Companion to [3DS Pokemon Move VFX Textures (CGFX TXOB)](3DS%20Pokemon%20Move%20VFX%20Textures%20(CGFX%20TXOB).md).

## Where the sprites live

- GARC: `romfs a/0/9/3` (945 entries, one LZ11-compressed BCLIM per sprite).
- Extracted romfs cache: `Pocket-Monsters/.extracted/pokemon-x/work/romfs` (regenerate
  with `scripts/extract-pokemon-x-animations.ps1`).
- Neighbors probed (July 2026): `a/0/9/0` = 1091 non-CLIM entries (not sprites),
  `a/0/9/4` = 579 BCLIMs = the 30x30 **item** sprites (berries, tools — not Pokemon),
  single-entry GARCs 1/2/5-9 are UI sheets.
- There is **no higher-resolution 2D Pokemon artwork in the X/Y ROM** — the in-game
  Pokedex renders the 3D models live. The 40x30 box icons are the best 2D sprites
  available; for crisper icons, render the imported Unity models to PNG instead.

## Entry order gotcha — entry index ≠ dex number

Forms (Megas etc.) are interleaved right after each species, same trap as the
model GARC `a/0/0/7`: Bulbasaur=1, Ivysaur=2, Venusaur=3, **Mega Venusaur=4,
Charmander=5**, ..., Charizard=7, MegaX=8, MegaY=9, **Squirtle=10**. Verify
visually when adding a species; don't do dex arithmetic.

## File format (this is NOT a standard raw BCLIM payload)

Each decompressed entry ends with a standard 0x28-byte BCLIM footer
(`CLIM` @ len-0x28, `imag` @ len-0x14: u16 width @+8, u16 height @+10,
u32 format @+12, u32 dataSize @+16 — e.g. 40x30, "format 7"). But the payload is
**palette-indexed**, not raw pixels; the footer format describes the palette
entries:

```
u16 flags        (2 observed)
u16 colorCount   (<= 16 -> 4bpp indices, else 8bpp)
u16 palette[colorCount]   RGBA5551, bit0=A, bits1-5=B, 6-10=G, 11-15=R  (B low, R high!)
then 4bpp (low nibble first) or 8bpp indices, 8x8 Morton-tiled,
at power-of-two stored dims (40x30 -> 64x32); crop top-left to width x height.
```

Two failure modes seen before getting this right: decoding as raw RGBA5551 gives
sparse noise (the palette bytes get scattered by the swizzle), and using SPICA's
RGBA5551 channel order (R low) gives blue Charmanders — this palette has **R in
the high bits**, opposite of SPICA's `DecodeRGBA5551`.

## Tooling

- `Pocket-Monsters/tools/PokemonXIconExporter` (net8, compiles SPICA sources in):
  `probe <garc>...` (entry counts/magics), `export <garc> <outdir> [idx...]`,
  `dump <garc> <outfile> <idx>` (hexdump footer).
- `Pocket-Monsters/scripts/make-pokeball-icons.ps1` — end-to-end: exports the
  starter sprites and composites 116x80 7DTD item icons (drawn pokeball + sprite)
  into `UIAtlases/ItemIconAtlas/pm_pokeball_<id>.png`.
