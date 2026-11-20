# Map Fog & Reveal (fog-of-war)

Part of the [7DTD Modding Knowledgebase](README.md). Covers how the in-game map
(opened with **M**) stores fog-of-war and how to reveal it. Verified against the
Steam client build present in July 2026 (Uncover mod).

---

## How the fog works

The map fog is **not** a hide flag. The map is drawn per-player from a chunk
color database; a chunk that has a stored 16×16 color strip is drawn, a chunk
that has none is fog. There is no way to "re-hide" a known chunk short of
clearing the database.

- Per-player DB: `player.ChunkObserver.mapDatabase` (`IMapChunkDatabase`).
  Implementations: `MapChunkDatabase` (Fixed) / `MapChunkDatabaseByRegion`
  (Region) — chosen by `LaunchPrefs.MapChunkDatabase`. Region variant stores
  `ushort[256]` per chunk (16×16), 32×32 chunks per region file `r.X.Y.7rm`
  (gzip). `GameManager.fowDatabaseForLocalPlayer` also points at the local
  player's DB.
- Renderer: `XUiC_MapArea` reads `mapDatabase.GetMapColors(chunkKey)` for each
  chunk and uses `mapDatabase.Contains(neighborKey)` to draw fog edges. So fog =
  absence of that chunk in the DB.
- Colors come from `Chunk.GetMapColors()` (top-block colors of a decorated
  chunk). A chunk must be **generated + decorated** to have colors, so you can't
  reveal ungenerated terrain without generating it.
- Populate path: on load, the server-side observer queues map pieces
  (`ChunkManager` → `GetMapChunkPackagesToSend`) and sends `NetPackageMapChunks`,
  whose `ProcessPackage` calls `mapDatabase.Add(chunks, mapPieces)` on the
  client. In single-player the integrated host does the same in-process.

---

## Who actually clears fog (and who doesn't)

The **only** vanilla writer of the per-player fog DB is `EntityPlayer.Update`:
when the player's `chunkPosAddedEntityTo` changes it calls
`ChunkObserver.mapDatabase.Add(chunkPos, world)`, and that default `Add(Vector3i,
World)` overload reveals a **9×9 chunk area** (`num = editor ? 7 : 4`, loop
`-num..num`) around the player's *own* position. That's why the map fills in as
you walk.

> **`visitmap full` does NOT reveal the player's map fog.** `ConsoleCmdVisitMap`
> runs a `MapVisitor` and its callback only calls `chunk.GetMapColors()`, which
> *caches colors on the Chunk object* for the separate world-tile renderer
> (`MapRendering.MapRenderer`) and runs optional density checks. It never calls
> `mapDatabase.Add`, so the M-map fog is untouched. It's a dev pregen/tile tool,
> not a fog-reveal. There is no built-in "reveal entire map" command — the only
> `mapDatabase.Add` callers are `EntityPlayer.Update` (9×9 around the player) and
> `NetPackageMapChunks` (client receiving from server).

## Revealing the whole map (correct recipe)

Combine `MapVisitor` (to load/generate + decorate every chunk, so real colors
exist) with an explicit `mapDatabase.Add` per chunk — the step visitmap omits:

```csharp
EntityPlayerLocal player = GameManager.Instance.World.GetPrimaryPlayer();
IMapChunkDatabase db = player.ChunkObserver.mapDatabase;   // == fowDatabaseForLocalPlayer
GameManager.Instance.World.GetWorldExtent(out Vector3i min, out Vector3i max);

var visitor = new MapVisitor(min, max);   // force-loads a ChunkObserver over the rect
visitor.OnVisitChunk += (c, done, total, t) =>
    db.Add(c.X, c.Z, c.GetMapColors());   // <-- the crucial fog write
visitor.Start();                          // coroutine; visitor.Stop() to abort
```

`MapVisitor.visitCo` only fires `OnVisitChunk` once a chunk is loaded AND
`!NeedsDecoration`, so `GetMapColors()` returns real terrain colors.
`IMapChunkDatabase.Add(int cx, int cz, ushort[])` just stores the 256-color strip
into region data (does not need the chunk to stay loaded), which is what
`XUiC_MapArea` reads. Genuinely **slow and CPU/disk heavy** on large maps (every
chunk gets generated) — log progress and warn the user; re-open the map (M) to
see the result. This is Uncover's `uncover` command.

### Pausing / resuming a reveal (MapVisitor can't — clone it)

`MapVisitor.visitCo` always walks its full rect; there is no way to start it
mid-way. Its walk is deterministic though, so a resumable clone is easy
(see `UncoverVisitor` in the Uncover mod):

- It steps a single `ChunkManager.ChunkObserver` (`AddChunkObserver(pos,
  false, viewDim: 8, -1)`) across the world in **17×17-chunk tiles**
  (stride `viewDim*2+1`), X fastest then Z. Tile centers start at
  `min(chunkMin+8, chunkMax)` per axis and advance by 17 while
  `center-8 <= chunkMax`; per-chunk visits clamp to the world chunk rect.
- A **linear tile index** over that grid is a perfect resume cursor: persist
  "next tile" and reconstruct everything else analytically (chunks covered by
  skipped tiles = sum of clamped 17×17 intersections). Redoing a partially
  finished tile on resume is cheap — its chunks are already generated on disk.
- Persist the cursor per save: `GameIO.GetSaveGameDir()` (parameterless) is
  the current save folder; a JSON dropped there dies with the save. Store the
  world extent too and refuse to resume if it changed.
- **Checkpoint ordering matters**: the fog DB only hits disk via
  `IMapChunkDatabase.SaveAsync`. On a host, `GameManager.SaveLocalPlayerData()`
  (public) is the vanilla wrapper that schedules it. Flush the DB *before*
  writing the cursor file so a hard kill can only lose re-visitable work,
  never leave fog holes behind a too-far-ahead cursor.
- `ModEvents.WorldShuttingDown` fires at the **top** of the shutdown path,
  *before* the game's own `SaveLocalPlayerData()`/`SaveWorld()` — the right
  hook to stop the visitor and write the cursor on quit-to-menu; the game's
  own save then flushes the fog DB. Handler signature:
  `void H(ref ModEvents.SWorldShuttingDownData d)` via
  `ModEvents.WorldShuttingDown.RegisterHandler(H)`.

Related UI facts (verified July 2026 build):

- `XUiC_MessageBoxWindowGroup.ShowCustom(xui, title, text, icon, setup, ...)`
  gives fully custom dialogs: in `setup`, `box.buttons[0].DefaultConfirm(key,
  cb)` / `buttons[1].Set(key, null, cb)` / `buttons[2].DefaultCancel("xuiCancel",
  cb)` (captions are Localization keys; buttons close the box on press). Do
  NOT put a destructive action on `DefaultCancel` — it binds the Esc/Cancel
  hotkey. `MessageButton.Set` takes an InControl `PlayerAction`, so the mod
  csproj needs a reference to `InControl.dll` even to pass `null`. Captions
  are Localization keys — remember 3.0.0 mods need `Config/Localization.csv`,
  not `.txt` (raw ALL-CAPS keys on buttons = the `.txt` silently ignored;
  see [[Localization]]).
- Vanilla pause/play icon sprites: `ui_game_symbol_twitch_pause` /
  `ui_game_symbol_twitch_play` (plain UIAtlas, no `atlas=` attribute needed).

### Save Data Limit hangs a full reveal (AppHang, not a crash)

A finite **Save Data Limit** (`EnumGamePrefs.SaveDataLimit`, MB; read via
`SaveDataLimit.GetLimitFromPref()`, -1 = disabled) caps the region save dir's
total bytes. A full reveal generates every chunk (~20KB/chunk on disk → a 6k
map ≈ 3GB), so it inevitably blows the cap. Verified failure chain
(2026-07-27, 301 MB cap, 6k map, hang at ~74%):

1. `RegionFileManager.MakeRoomForChunk` **culls (deletes) oldest unprotected
   chunks from disk** to stay under `maxBytes` — the reveal's own freshly
   generated terrain gets deleted behind it (and would regenerate later,
   resetting unprotected player edits in the wild).
2. When it can't free enough it throws
   `Failed to clear as much space as requested` from `DoSaveChunks` (spams the
   log). Unsaved chunks can't unload → in-memory chunk count grows unbounded
   (log `Chunks:` 6.6k → 12.7k in minutes), heap/RSS climb with it.
3. Each save cycle re-sorts all `chunksInSaveDir` under `saveLock`; the main
   thread eventually blocks on it forever → Windows logs **AppHangB1** for
   `7DaysToDie.exe`. No Unity crash dump — it's a hang, not an exception.

Mitigation: check `SaveDataLimit.GetLimitFromPref()` before starting any
whole-map generation and refuse with a pointer to `sg SaveDataLimit -1`
(the pref change propagates live via `RegionFileManager.OnGamePrefChanged`).
See the guard in Uncover's `UncoverProcess.TryBegin`.

---

## Spawn freeze after a full reveal (fog DB load holds its lock)

Once the fog DB is fully populated, clicking Spawn freezes the game for many
seconds (~9s on a 6k map / 169 region files). Log tell: right after
`PlayerSpawnedInWorld` there is a silent gap ending in
`ChunkManager mesh regeneration thread resumed after N.Ns blocked` (the VML
queue backs up because the main thread is stalled).

Cause (verified against the July 2026 build, `MapChunkDatabaseByRegion`):

- `IMapChunkDatabase.TryCreateOrLoad` schedules `LoadAsync` via
  `ThreadManager.AddSingleTask` when the player's chunk observer is created at
  spawn — background thread, so far so good.
- But `Load(rootDirectory)` holds `m_regionsLock` for the **entire** load, and
  parses each `r.X.Y.7rm` with 262,144 individual `ReadUInt16` calls through a
  `GZipStream` plus a LINQ `SequenceEqual(EMPTY_CHUNK_DATA)` per chunk —
  ~50ms+ per region on Mono.
- The main thread blocks on that same lock on its first frame after spawn:
  vanilla `EntityPlayer.Update` → `mapDatabase.Add(chunkPos, world)` (the 9×9
  reveal) takes it, as does any `GetMapColors`/`Contains` (map, minimap).

On a normal save only a few region files exist so nobody notices; a full
reveal makes every region exist and turns the load into a multi-second lock
hold = main-thread freeze.

Fix (see `MapDbLoadPatch` in the Uncover mod): Harmony-prefix-replace `Load` to
bulk-decompress each region into a reusable 512KB buffer and convert chunks
with `Buffer.BlockCopy` instead of per-ushort reads. Load drops to well under a
second, which makes it fine to keep vanilla's locking. File format: 4-byte raw
version header, then gzip of 32×32 chunks × 256 little-endian ushorts; an
all-zero 512-byte chunk slice means unexplored (slot stays null = fog). Set
`m_dirty = false` / `m_lastRegionPath` on the rebuilt `RegionData` or the next
save rewrites every region. `Save` also holds the lock across all regions but
skips clean ones cheaply, so it's only slow right after the reveal itself.

> **⚠ The whole Load MUST stay inside `m_regionsLock` — the lock is the only
> thing stopping `Save` from deleting the map.** `Save(rootDirectory)` ends by
> DELETING every on-disk `r.X.Y.7rm` whose region is not in `m_regions` (orphan
> cleanup). Load and Save run on separate ThreadManager tasks; vanilla's
> whole-load lock is their only mutual exclusion. An early version of
> `MapDbLoadPatch` released the lock between regions to keep the main thread
> responsive — a periodic player-data save then interleaved with a half-done
> load, saw ~50 of 144 regions, and deleted the other ~90 files, erasing a
> fully-uncovered map (2026-07-30; log tell: `Failed to delete region … being
> used by another process` followed by a wall of `FileNotFoundException` from
> the loader). Speed up the parsing, never the locking.

The original ~9s freeze turned out to be TWO stacked causes: the lock hold
above, plus the HUD minimap's first full-window redraw writing ~1M texels
through `GetRawTextureData<Color32>()` (~5s by itself) — see
[Texture2D Pixel Writes (GetRawTextureData vs SetPixels32)](Texture2D%20Pixel%20Writes%20(GetRawTextureData%20vs%20SetPixels32).md).

---

## Multiplayer: revealing a remote client's map (dedicated server)

Verified against the decompiled Nov 2026 Steam build (Uncover 0.3.1 Map Uncover
Kit; **not yet tested in-game on a dedicated server**).

- **Two fog DBs per remote player.** The server creates one at login
  (`GameManager` ~L3409: `TryCreateOrLoad(..., GameIO.GetPlayerDataDir(),
  cInfo.InternalId.CombinedString)`, saved in `SavePlayerData`). The client
  keeps its own local one (`GameIO.GetPlayerDataLocalDir()` +
  `persistentLocalPlayer.PrimaryId.CombinedString`), and it **only saves on
  disconnect/shutdown**. `GameManager.SaveLocalPlayerData()` writes to
  `GetPlayerDataDir`, which is the wrong dir on a client. Flush a client's DB
  with `ThreadManager.AddSingleTask(db.SaveAsync, new
  IMapChunkDatabase.DirectoryPlayerId(GameIO.GetPlayerDataLocalDir(), id))`.
- **Vanilla streaming is map-view driven, not push.** The client's open map
  sends `NetPackageMapPosition` (map center). The server's
  `GetMapChunkPackagesToSend` then sends the 17×17 chunks around it that are in
  the server's DB and not yet sent (`m_chunksSent`). Writing only to the server
  DB therefore shows up only as the player pans the map, and never on the minimap.
- **Push it yourself with vanilla `NetPackageMapChunks`.**
  `Setup(entityId, List<int> dbKeys, List<ushort[]> pieces)` copies both lists.
  The key is `IMapChunkDatabase.ToChunkDBKey(cx, cz)`, the count is a `ushort`,
  and `Compress => true`. Its client-side `ProcessPackage` does
  `mapDatabase.Add(chunks, pieces)` (sets network-data-available, so an open
  `XUiC_MapArea` refreshes). Uncover sends ~128 chunks per package via
  `clientInfo.SendPackage(...)`.
- **A client can't generate chunks**: only server-side observers load chunks.
  So the server runs the `UncoverVisitor` walk and, per chunk, adds
  `GetMapColors()` to the player's server DB (persistence and re-send source)
  and to the push batch. A dedicated server can run the walk fine
  (`AddChunkObserver(..., -1)` + coroutine).
- Re-sending a finished map: iterate the world chunk rect and send
  `serverDb.GetMapColors(WorldChunkCache.MakeChunkKey(cx,cz))` in paced batches.
  No generation is needed.

See `UncoverRemoteJobs` / `UncoverClient` / `ItemActionUncoverMapKit` in the
Uncover mod. For mod-defined NetPackages, see
[Networking - Connecting and Chat](Networking%20-%20Connecting%20and%20Chat.md#custom-netpackages-from-a-mod).

---

## Console command from a mod DLL (no Harmony needed)

`SdtdConsole.RegisterCommands` calls
`ReflectionHelpers.FindTypesImplementingBase(typeof(IConsoleCommand), …)` across
**all loaded assemblies**, so a mod just needs a public, parameterless-ctor class
extending `ConsoleCmdAbstract`; it auto-registers. No Harmony, no `IModApi`
wiring required for the command itself.

- **A client's console forwards non-`IsExecuteOnClient` commands to the
  server.** `Execute` runs there with `_senderInfo.RemoteClientInfo` set (null
  for the local/host console). Branch on it, or a client's command acts on the
  *host's* `GetPrimaryPlayer()`. `DefaultPermissionLevel` defaults to 0
  (admin-only on servers), so player-facing features need an item or UI rather
  than a command.
- Command is invoked in the F1 console **without** a leading slash: `uncover`,
  not `/uncover` (the slash form is chat commands).
- **`ConsoleCmdAbstract`'s overridable methods are `public`, not `protected`, in
  the shipped (publicized) `Assembly-CSharp`.** The DLL tags them
  `[PublicizedFrom(EAccessModifier.Protected)]` — decompilers show the original
  `protected`, but the actual metadata is `public`. Declaring
  `protected override string[] getCommands()` fails with **CS0507 "cannot change
  access modifiers"**. Use `public override` for `getCommands` / `getDescription`
  / `getHelp`.

---

## Adding a button to the in-game map (M) header

The map is the `mapArea` window in `Config/XUi_InGame/windows.xml` (controller
`XUiC_MapArea`). Its header rect (`rect[@name='header']`) holds the vanilla
`switchStaticMap` icon button (`ui_game_symbol_electric_switch`, pos `690,-21`)
and the `cbxStaticMapType` combobox (pos `460,-6`, only visible in static-map
mode). To add your own button next to it, `insertAfter` the `switchStaticMap`
button and nudge the combobox left (`set .../combobox[@name='cbxStaticMapType']/@pos`)
so nothing overlaps in static mode.

**Creative/debug gate (verified against the July 2026 Steam build).** The vanilla
`switchStaticMap` button is shown only for a host in creative or debug mode:

```csharp
switchStaticMap.IsVisible =
    SingletonMonoBehaviour<ConnectionManager>.Instance.IsServer
    && (GameManager.Instance.IsEditMode()
        || GamePrefs.GetBool(EnumGamePrefs.DebugMenuEnabled));
```

Reuse the exact same condition to match "creative and/or debug mode". (On a
dedicated-server client `IsServer` is false; a client can't force-generate chunks
to reveal fog anyway, so hiding it there is also correct.)

**Closing the map from a controller.** The map is hosted inside the
`windowpaging` pager (the `map` window_group is shown via a `XUiC_WindowSelector`).
`XUiC_MapArea.OnOpen` calls `windowManager.Open("windowpaging")` and `OnClose`
calls `windowManager.Close("windowpaging")`. So to close the whole map from your
own button handler: `xui.playerUI.windowManager.Close("windowpaging")`
(`windowManager` is `GUIWindowManager`).

**Two-icon toggle button (start ⇄ cancel).** Put two overlaid `<button>`s at the
same `pos` inside a wrapper `<rect controller="Mod.MyController, Mod">` and have
the controller toggle `child.ViewComponent.IsVisible` so exactly one shows — no
runtime sprite/tooltip mutation needed. Gate the group's own visibility per-button
(don't rely on the parent rect's `IsVisible` cascading). Refresh in
`OnOpen()` (force) and cheaply each `Update(float)` so a state change from
elsewhere (e.g. the console `uncover stop`) keeps the icon in sync. Wire presses in
`Init()` with a `_wired` guard (Init can run twice). See `XUiC_UncoverMapButton`
in the Uncover mod. Controller-name resolution for mod DLLs still needs the
`AppDomain.AssemblyResolve` handler in `InitMod` — see
[XUi - Controllers (C#)](XUi%20-%20Controllers%20(C%23).md).
