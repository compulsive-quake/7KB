# Localization

Part of the [7DTD Modding Knowledgebase](README.md). Covers adding translated text strings to a mod.

---

## File Location

- **3.0.0+:** `Config/Localization.csv` — the game renamed the file; `Localization.txt` is **silently ignored** (decompiled `Localization.LoadPatchDictionaries` hardcodes `_folder + "/Localization.csv"`; `ModManager.LoadLocalizations` passes `mod.Path + "/Config"`). Symptom: raw keys like `vehicleFooPlaceable` shown in tooltips, no error anywhere. Ship both names if a mod must work on 2.x and 3.0 (found 2026-07-15 — the Supra mod's `.txt` is also dead on 3.0.0 for this reason; FPV likewise, fixed 2026-07-28). Quick audit: the `[MODS] Loading localization from mod:` lines in `Player.log` list **exactly** the mods shipping a `.csv` — any mod folder missing from that list is running with no localization at all.
- **Pre-3.0:** `Config/Localization.txt`.

> **Gotcha:** Put mod localization under `Config/`, not at the mod root. A root-level file may be copied by deployment but will not be picked up by the game. Check `Player.log` for `[MODS] Loading localization from mod: YourMod`; if that line is missing, the game did not load the mod's localization file.

> **Line breaks:** write a literal backslash-n (`\n`) inside the field, which is what vanilla does (`Melee Damage +150%\nRanged Damage 0`). Do not use a quoted multi-line CSV field. Text shown in the main menu (connect dialogs, message boxes) needs `x` in the `UsedInMainMenu` column.

Patch CSVs are merged **by header column name** (case-insensitive), so a mod file without the newer vanilla columns (e.g. `KeepLoaded`, added in 3.0.0) still maps `english` correctly.

---

## Format

```
Key,File,Type,UsedInMainMenu,NoTranslate,english,Context / Alternate Text,german,spanish,french,italian,japanese,koreana,polish,brazilian,russian,turkish,schinese,tchinese
myKey,blocks,Block,,,My English Text,,Mein Text,...
myWindowTitle,windows,XUi,,,My Window Title
myButtonLabel,windows,XUi,,,Click Me
```

| Column | Notes |
|---|---|
| `Key` | Unique identifier — used in XML as `{myKey}` or `text_key="myKey"` |
| `File` | Category: `blocks`, `windows`, `items`, etc. |
| `Type` | `Block`, `Item`, `XUi`, etc. |
| `UsedInMainMenu` | Usually blank |
| `NoTranslate` | Usually blank |
| `english` | The English string |
| `Context / Alternate Text` | Optional — notes for translators, not shown in-game |
| `german`, `spanish`, etc. | Optional translated strings; game falls back to `english` if blank |

---

## Using Keys in XML

In window/UI XML, reference a key as a binding:
```xml
<label text="{myWindowTitle}" />
<button text="{myButtonLabel}" />
```

Or via `text_key` attribute:
```xml
<label text_key="myWindowTitle" />
```

In block definitions:
```xml
<!-- Block display name automatically uses block name as key -->
<block name="MyBlock">
    <!-- Localization key = "MyBlock" for display name -->
    <!-- Localization key = "MyBlock_desc" for description, if defined -->
</block>
```

---

## Inline Item Links

In localization string values, wrap an item name in `<<| |>>` to generate a clickable in-game link to the item's info:

```
xuiCraftingTip,windows,XUi,,,Use <<|resourceWood|>> to build this item.
```

The game renders this as a styled hyperlink to the `resourceWood` item page.

---

## Prefab / POI Display Names

`Prefab.LocalizedName` is nothing more than `Localization.Get(PrefabName)` where
`PrefabName` is the prefab's filename without extension (verified by decompiling
`Prefab`, 3.0 build, 2026-08). Consequences:

- You do **not** need to `Prefab.Load(...)` (even header-only) to get a POI's
  player-facing name — call `Localization.Get(fileNameNoExtension)` directly.
  `Localization.Get` returns the key itself when no entry exists, so compare
  against the name to detect "no localized name".
- Gotcha that bit PrefabPlacer's browser search (fixed 2026-08-07): building a
  search haystack at catalog time from filename+tags and appending the localized
  name later, when tile meta lazy-loads, makes search results depend on what has
  scrolled into view — queries matched only the display name miss until the
  entry is shown once. Resolve display names eagerly at catalog build instead;
  it's a dictionary lookup, no file I/O.

---

## Tips

- Keys are case-sensitive
- If a key is missing, the raw key string is displayed (useful for debugging)
- The CSV must use commas; don't use quotes around values unless the value contains a comma
- The `Context / Alternate Text` column is for translator notes — it is not shown in-game
- Prefer the full vanilla CSV header and row width, especially for UI/radial keys. Shortened localization files can appear to work for some keys but fail for others.

## Radial Menu Block Commands

Block radial-menu entries created with `BlockActivationCommand` are localized by key:

```text
blockcommand_{commandName}
```

For example, `new BlockActivationCommand("my_action", "tool", true)` needs:

```csv
Key,File,Type,UsedInMainMenu,NoTranslate,english,Context / Alternate Text,german,spanish,french,italian,japanese,koreana,polish,brazilian,russian,turkish,schinese,tchinese
blockcommand_my_action,UI,Radial blockcommand,,,My Action,,My Action,My Action,My Action,My Action,My Action,My Action,My Action,My Action,My Action,My Action,My Action,My Action
```

If the key is missing or not loaded, the radial menu displays the raw key, such as `blockcommand_my_action`. If a `blockcommand_` entry causes localization/XUi errors, check the CSV header and number of columns first; the known failure mode was caused by an incomplete localization row shape, not by `blockcommand_` keys themselves.
