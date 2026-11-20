# 3DS Pokémon Data Tables (personal, learnsets, moves, text)

Where the gameplay data lives in the Pokémon X RomFS and how to parse it.
Learned in Pocket-Monsters (Aug 2026) while importing all 151 Gen 1 species;
implementation: `scripts/extract-gen1-data.py` (pure-Python GARC + LZ11 +
text-cipher readers, no external tools).

## GARC paths (Pokémon X)

| Data | GARC | Layout |
| --- | --- | --- |
| Personal (base stats/types) | `a/2/1/8` | 800 entries, 64 bytes each; entry index = national dex for 1–721. **NOT `a/1/9/5`** (that GARC holds a single 544000-byte LZ11 blob of something else). |
| Level-up learnsets | `a/2/1/4` | 799 entries; each is `(s16 moveId, s16 level)` pairs, terminated by `-1,-1`. |
| Move stats | `a/2/1/2` | 618 entries, 36 bytes each; entry index = move id. |
| English game text | `a/0/7/4` | 151 text files. File **13** = move names (618 lines), file **80** = species names (800 lines). Other languages sit in sibling GARCs `a/0/7/2..9` (4 = English). |

## Record layouts (verified against known values)

Personal entry: `[0]=HP [1]=ATK [2]=DEF [3]=SPE [4]=SPA [5]=SPD [6]=Type1 [7]=Type2`.
Type ids: Normal 0, Fighting 1, Flying 2, Poison 3, Ground 4, Rock 5, Bug 6,
Ghost 7, Steel 8, Fire 9, Water 10, Grass 11, Electric 12, Psychic 13, Ice 14,
Dragon 15, Dark 16, Fairy 17.

Move entry: `[0]=type [1]=quality [2]=category (0 status / 1 physical / 2 special)
[3]=power [4]=accuracy (101 = "--") [5]=pp  u16@16=effectId  [20]=targeting`.
Targeting values seen: 0 selected, 5 all-adjacent-foes, 7 self, 10 entire-field,
12 ally-side.

## Gen 6 text file cipher

Header: `u16 sections(=1), u16 lines, u32 totalLen, u32 initialKey(0), u32 sectionDataOffset(0x10)`.
Per line i: offset `u32 @ sdo+4+i*8` (relative to sdo), char count `u16 @ sdo+8+i*8`.
Decrypt: `key = (0x7C89 + 0x2983*i) & 0xFFFF`, each u16 char `c ^= key` then
`key = rotl16(key, 3)`. Char 0 terminates; `0x10 <argc> <args…>` are variable
escapes to strip; PUA `U+E08E`/`U+E08F` are the ♂/♀ glyphs (Nidoran).

## Gotchas

- Many GARC subfiles are LZ11-compressed (first byte 0x11) — decompress before
  signature checks.
- Species/move display names need sanitizing for mod ids: Pocket-Monsters maps
  Nidoran♀→`nidoranf`, Farfetch'd (U+2019 apostrophe!)→`farfetchd`,
  Mr. Mime→`mrmime`; the id must equal the Unity prefab name lowercased because
  portraits and icons key on `prefab.ToLowerInvariant()`.

Related: [[3DS Pokemon Animation Import (SPICA to Unity)]],
[[3DS Pokemon Menu Icons (BCLIM a-0-9-3)]]
