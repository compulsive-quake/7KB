# 7DTD 3.0.0 API Changes (Mod Migration)

Breaking C# API changes observed when migrating mods from 7DTD 2.x to **3.0.0**.
For later breaking changes (3.2→3.4.0, e.g. the `Inventory`→`Hand` held-item refactor)
see [7DTD 3.4.0 API Changes](7DTD%203.4.0%20API%20Changes.md).

A mod DLL compiled against 2.x loads under 3.0.0 but throws `MethodAccessException` /
`Method not found` at runtime for any removed overload. **Recompile against the 3.0.0
`Assembly-CSharp.dll` to surface these as compile errors**, then fix per below.

## Symptom: silent feature break, `Method not found` in log

A 2.x DLL that calls a now-removed overload fails only when that code path runs. If the
call is inside a try/catch (e.g. an input listener's `Update`), you'll just see a warning
like:

```
WRN [zPhone] Listener update error: Method not found: void .GUIWindowManager.Open(string,bool,bool,bool)
```

The 4-arg `Open` doesn't exist in source — the 2.x compiler **baked optional-parameter
defaults into the call site**, so a 2-arg source call (`Open("x", true)`) compiled to a
4-arg IL call. When 3.0.0 changes the optional params, the baked call no longer resolves.
Recompiling re-binds it to the current overload.

## `World` — `clrIdx` (cluster index) first parameter removed

3.0.0 dropped the leading `int _clrIdx` argument from many `World` block/tile methods
(continues the same cleanup as the `ExplosionServer` `clrIdx` removal). Block position now
goes through `BlockValueRef`, which has an **implicit conversion from `Vector3i`** (and a
`new BlockValueRef(Vector3i)` ctor).

| 2.x call | 3.0.0 call |
|---|---|
| `world.GetTileEntity(0, pos)` | `world.GetTileEntity(pos)` — `GetTileEntity(Vector3i)` or `(BlockValueRef)` |
| `world.SetBlockRPC(0, pos, bv)` | `world.SetBlockRPC(new BlockValueRef(pos), bv)` — `SetBlockRPC(BlockValueRef, BlockValue)` |

## `World.ChunkClusters` collection removed → `World.ChunkCache`

The indexed `world.ChunkClusters[i]` list is gone. There's now a single primary
`public ChunkCluster ChunkCache` field. Replace the iterate-all-clusters pattern:

```csharp
// 2.x
for (int i = 0; i < world.ChunkClusters.Count; i++) {
    var ebcd = world.ChunkClusters[i].GetBlockEntity(pos);
    ...
}
// 3.0.0
var ebcd = world.ChunkCache?.GetBlockEntity(pos);   // ChunkCluster.GetBlockEntity(Vector3i)
```

## `XUiController.RefreshBindings(bool)` → `RefreshBindings()`

The `bool` overload (force/release) was removed; only the no-arg `RefreshBindings()` remains.
Drop the argument at every call site.

## `GUIWindowManager.Open` overloads

Current overloads (no 4-arg form):

```
Open(string _windowName, bool _bModal)
Open(string _windowName, bool _bModal, bool _bIsNotEscClosable)
Open(GUIWindow _w, bool _bModal)
Open(GUIWindow _w, bool _bModal, bool _bIsNotEscClosable)
```

Source like `windowManager.Open("zPhoneHome", true)` is still correct — it binds to the
2-arg overload once recompiled.

## XUi: vanilla folder split — mods must move `Config/XUi/` → `Config/XUi_InGame/`

**This is the big one and easy to miss.** 2.x loaded a single `Data/Config/XUi/` folder.
3.0.0 split vanilla XUi into three folders: **`XUi_Common`**, **`XUi_InGame`**, **`XUi_Menu`**
(confirmed as metadata strings in `Assembly-CSharp.dll`; the old `Config/XUi/` is gone).

7DTD's modlet patch system applies a mod file by **mirroring the vanilla file's exact relative
path**. So a mod that shipped `Config/XUi/windows.xml` + `Config/XUi/xui.xml` patched the 2.x
vanilla `Config/XUi/*`. In 3.0.0 there is no `Config/XUi/` to mirror, so those mod files patch
**nothing** — and there's no error. `xui reload` even logs `Parsing all window groups completed`
because it parsed the (now-orphan) document; the window group still never reaches the in-game
`GUIWindowManager`. Net symptom: `Window "<name>" unknown!` at `Open()` time even though the
files look loaded.

Fix — relocate the mod's in-game UI files to mirror the new path:

```
Config/XUi/windows.xml  ->  Config/XUi_InGame/windows.xml
Config/XUi/xui.xml      ->  Config/XUi_InGame/xui.xml
```

(In-game HUD/gameplay windows → `XUi_InGame`; main-menu UI → `XUi_Menu`; shared styles/controls
→ `XUi_Common`.) Vanilla roots are unchanged: `XUi_InGame/windows.xml` root is `<windows>`,
`XUi_InGame/xui.xml` root is `<xui>` — so `xpath="/windows"` and `xpath="/xui"` appends still work.

### `<ruleset>` wrapper also removed from `xui.xml`

2.x wrapped window-group registration in `<xui><ruleset name="default">...`. **3.0.0 removed
the `<ruleset>` element** — `<window_group>` nodes are now direct children of the root `<xui>`.
Any modlet that registered a custom window group with:

```xml
<append xpath="/xui/ruleset[@name='default']">   <!-- 2.x: no longer matches anything -->
```

silently no-ops in 3.0.0 (the xpath matches nothing, no error), so the window group never
registers. Symptom at runtime — opening the window logs:

```
WRN GUIWindowManager.Open: Window "<name>" unknown!
```

Fix: append directly to `/xui`:

```xml
<append xpath="/xui">
    <window_group name="..." controller="...">
        <window name="..." />
    </window_group>
</append>
```

`windows.xml` is unchanged — window *definitions* still append to `/windows`. Note the split:
vanilla XUi now lives under `Data/Config/XUi_InGame/`, `XUi_Menu/`, `XUi_Common/` (the old
single `Data/Config/XUi/` folder is gone), but mods still ship their own `Config/XUi/` folder.

This is an XUi-only change → hot-reloadable (`xui reload`), no DLL rebuild or game restart.

## Localization: `Config/Localization.txt` → `Config/Localization.csv`

3.0.0 renamed the per-mod localization file. `Localization.LoadPatchDictionaries`
hardcodes `Localization.csv`; a mod still shipping `Localization.txt` gets **no error,
no log line** — item/entity tooltips just show raw keys (`vehicleFooPlaceable`).
Rename (or ship both for 2.x compat) and **restart** the game — mod localization is
only loaded at startup (`ModManager.LoadLocalizations` bails when `_isLoadingInGame`).
Column mapping is by header name, so old headers without 3.0.0's `KeepLoaded` column
still work. Details in [Localization](Localization.md).
## Block activation methods also lost `_cIdx` (and the `_interaction` string)

The `Block` activation surface dropped the cluster-index parameter in 3.0.0 (same
cleanup as the `World` methods above). Current signatures (reflection-verified,
Elevator mod 2026-07):

```csharp
bool  OnBlockActivated(WorldBase _world, Vector3i _blockPos, BlockValue _blockValue, EntityPlayerLocal _player)
bool  OnBlockActivated(string _commandName, WorldBase _world, Vector3i _blockPos, BlockValue _blockValue, EntityPlayerLocal _player)
bool  HasBlockActivationCommands(WorldBase _world, BlockValue _blockValue, Vector3i _blockPos, EntityAlive _entityFocusing)
BlockActivationCommand[] GetBlockActivationCommands(WorldBase _world, BlockValue _blockValue, Vector3i _blockPos, EntityAlive _entityFocusing)
string GetActivationText(WorldBase _world, BlockValue _blockValue, Vector3i _blockPos, EntityAlive _entityFocusing)
```

Note the old 2.x `OnBlockActivated(string _interaction, WorldBase, int _cIdx, ...)`
form (still visible in older mods like SentryLight) no longer overrides anything —
copying signatures from an un-migrated sibling mod produces methods that silently
never get called. Reflect on the current assembly instead.

## Block pickup: `TakeItemWithTimer` is static now (no `_cIdx`)

The 2.x instance call `TakeItemWithTimer(_cIdx, _blockPos, _blockValue, _player)` (still
present in un-migrated mods like 7nes/SentryLight) is gone. 3.0 form is **static**:

```csharp
Block.TakeItemWithTimer(Vector3i _blockPos, BlockValue _blockValue, EntityPlayerLocal _player,
    float _takeDelay, Func<Vector3i, EntityPlayerLocal, bool> _canTakeCallback = null)
```

It owns the whole pickup flow: denies if `damage > 0` (`ttRepairBeforePickup`), shows the
timer bar (`XUiC_Timer.OpenTimer`), re-validates on completion (block still same type, no
tile entity in use), gives `block.ToItemValue()` to the player (drops if inventory full),
then `SetBlockRPC(pos, Air)` — which also clears multiblock children, so it's safe for
`MultiBlockDim` blocks as long as you pass the **master** pos/value.

Full custom-block "pickup inside your land claim" recipe (vanilla `TEFeaturePickup`
gate; default `TakeDelay` is 2 s; tap-vs-hold radial dispatch is in
[Native Radial Menu (XUiC_Radial)](<Native Radial Menu (XUiC_Radial).md>)):

```csharp
// in GetBlockActivationCommands — command #2 makes hold-E open the radial wheel
bool canPickUp = _world.IsMyLandProtectedBlock(_blockPos,
    _world.GetGameManager().GetPersistentLocalPlayer());
new BlockActivationCommand("my_pickup", "hand", canPickUp)   // label: blockcommand_my_pickup

// in OnBlockActivated(string, ...) — after forwarding ischild → master
if (_commandName == "my_pickup") {
    _player.AimingGun = false;
    TakeItemWithTimer(_blockPos, _blockValue, _player, 2f);
    return true;
}
```

Reference: `Pocket-Monsters/src/BlockPocketMonsterHealStation.cs` (2026-08).

## Block lifecycle signatures (3.0, reflection-verified)

`OnBlockAdded` gained a trailing `PlatformUserIdentifierAbs`; the other two are
unchanged (verified against the 3.0 assembly, Elevator mod 2026-07):

```csharp
void OnBlockAdded(WorldBase _world, Chunk _chunk, Vector3i _blockPos, BlockValue _blockValue, PlatformUserIdentifierAbs _addedByPlayer)
void OnBlockRemoved(WorldBase _world, Chunk _chunk, Vector3i _blockPos, BlockValue _blockValue)
void OnBlockUnloaded(WorldBase _world, Vector3i _blockPos, BlockValue _blockValue)
```

Gotchas when overriding `OnBlockRemoved` to clean up per-block mod data:

- It fires for **every** air-set, including your own `SetBlocksRPC` batches. A mod
  that moves blocks (like the Elevator car) must guard with "is this position part
  of my own move?" or it deletes its data mid-move.
- Check `_blockValue.ischild` and only act on the master of a multiblock.
- Chunk unload is `OnBlockUnloaded`, not `OnBlockRemoved` — unload must NOT drop
  persistent data.

## `BlockPlacement.OnPlaceBlock` gained `EnumPlacement` + `PropTransform` params

Custom placement classes (e.g. subclasses of `BlockPlacementTowardsPlacer`) fail with
CS0115. Current signature (reflection-verified, MineCarts mod 2026-07):

```csharp
Result OnPlaceBlock(EnumPlacement _placement, EnumRotationMode _mode, int _localRot,
    WorldBase _world, BlockValue _bv, PropTransform _propTransform,
    HitInfoDetails _hitInfo, Vector3 _entityPos)
```

Both enums are nested in `BlockPlacement` (`BlockPlacement.EnumPlacement`,
`BlockPlacement.EnumRotationMode`). Add the two new params and pass them through to base.

## `Entity.Init` gained asset params

```csharp
// 2.x
void Init(int _entityClass)
// 3.0.0
void Init(int _entityClass, EntityInstanceAssets _assets, EModelInstanceAssets _eModelAssets)
```

Add the params and forward them to `base.Init`.

## Entity activation commands reworked (index-based → command-object-based)

2.x virtuals `GetActivationCommands(Vector3i, EntityAlive)` and
`bool OnEntityActivated(int _index, Vector3i _tePos, EntityAlive _entityFocusing)` are gone.
The 3.0.0 surface on `Entity` (reflection-verified, MineCarts mod 2026-07):

```csharp
// virtual — override these:
void InitLocalActivationCommands(Action<EntityActivationCommand> _addCallback)  // register commands once (call base to keep vanilla ones)
bool AllowActivationCommand(ReadOnlySpan<char> _commandName, EntityPlayerLocal _playerFocusing)  // per-command visibility gate
void OnEntityActivated(EntityActivationCommand _command, EntityPlayerLocal _playerFocusing)      // returns void now; dispatch on _command.commandId
void ReorderActivationCommands(List<EntityActivationCommand> _commands)
string GetActivationText()

// non-virtual plumbing (do NOT try to override):
EntityActivationCommand[] GetActivationCommands()
bool UpdateActivationCommands(EntityPlayerLocal _playerFocusing)
```

`EntityActivationCommand` fields: `string commandId, icon, eventName, commandText;
Color iconColor; bool enabled; float activateTime`. Ctor is
`(string _commandId, string _icon, string _eventName = null, string _customCommandText = null)`
— it sets `enabled = true`, `activateTime = -1` (instant) and localizes
`commandText` from `entitycommand_<id>`. Migration pattern: register each
command with an id in `InitLocalActivationCommands`, move the old "which commands does
this player see" branching into `AllowActivationCommand`, and switch on
`_command.commandId` in `OnEntityActivated`. The focusing entity is now typed
`EntityPlayerLocal` (was `EntityAlive`) and there's no `Vector3i _tePos`.

### `AllowActivationCommand` can't be overridden from a net48 mod project

Its first parameter is `ReadOnlySpan<char>`, and the game's `Managed/` ships no
`System.Memory.dll` (only `netstandard.dll`), so a net48-targeting csproj can't
express the override signature without dependency gymnastics. Practical
workaround (MineCarts 2026-07): register only the commands you want in
`InitLocalActivationCommands` (don't call base) and accept the base class's
gating — for vehicles, `EntityVehicle.AllowActivationCommand` handles the
standard ids (`drive` needs a free seat + unlocked, `storage` needs `bag != null`,
`take` needs `LocalPlayerIsOwner()` + no driver).

### Custom-spawned vehicles must `SetOwner` or "take" is permanently disabled

`EntityVehicle.AllowActivationCommand("take")` requires `LocalPlayerIsOwner()`.
Vanilla vehicle placement sets the owner; a mod that spawns a vehicle entity
itself (EntityFactory.CreateEntity → SpawnEntityInWorld) must also call
`ent.SetOwner(PlatformManager.InternalLocalUserIdentifier)` (`using Platform;`)
before/at spawn, or the pickup radial entry stays greyed out forever.

## Vehicle storage: tile-entity path removed → `Entity.bag` + `XUiC_BagStorageWindowGroup`

The entity-keyed `world.GetTileEntity(int _entityId)` overload is **gone** (only
`GetTileEntity(Vector3i)` / `(BlockValueRef)` remain), and with it the 2.x pattern of
opening an entity's auto-allocated `TileEntityLootContainer` in the "looting" window
(`XUiC_LootWindowGroup.SetTileEntityChest` is also gone — replaced by
`openContainer`/`OpenLooting(string, ITileEntityLootable)`). Entity cargo now lives in
`Entity.bag`, auto-created from `GetLootList()` (`Entity.InitializeBagFromLootList`),
and vehicle storage UI goes through `LockManager.Instance.LockRequestLocal(this,
new EntityLockContext("storage", bag), 0)` → `XUiC_BagStorageWindowGroup.Open(...)`
(MP-safe: the lock stops two players opening the same bag). Simplest migration for a
vehicle subclass: **delegate `storage`/`take` to `base.OnEntityActivated(_command,
_playerFocusing)`** instead of reimplementing — base take also resolves the refund item
via the `vehicleName + "Placeable"` item-name convention and enforces
empty-bag-before-pickup. Also renamed: `GUIWindowManager.CloseAllOpenWindows()` →
`CloseAllOpenModalWindows()`.

## `BlockChangeInfo` keyed on `BlockValueRef`; `bForceDensityChange` → `bForceDensity`

The `pos`/`clrIdx` fields are gone — position goes in `blockValueRef`. For density-only
edits use the dedicated ctor instead of an object initializer:

```csharp
// 2.x
new BlockChangeInfo { pos = p, bChangeDensity = true, bForceDensityChange = true, density = MarchingCubes.DensityAir }
// 3.0.0
new BlockChangeInfo(new BlockValueRef(p), MarchingCubes.DensityAir, _bForceDensityChange: true)
```

`World.GetDensity` likewise dropped `clrIdx`: `GetDensity(Vector3i)` / `(BlockValueRef)` / `(x,y,z)`.

## `Entity.Init` internals — where the model now comes from

`Init` runs `InitCommon()` (virtual) → `InitEModel(_eModelAssets)` (non-virtual, creates
`emodel` and the mesh) → `PhysicsInit()` (non-virtual). `RootTransform` / `ModelTransform`
are serialized fields wired in the entity wrapper prefab (e.g. `Prefab=NPC`), so they
already exist **before** `base.Init` — a subclass that synthesizes a missing `Physics`
child + Rigidbody (custom-mesh vehicles) can still do it at the top of its `Init`
override, before calling base. `PhysicsInit` only assigns `PhysicsTransform` when it's
null on entry, so a pre-set value survives.

## `EntityAlive.LateUpdate()` now exists (public, non-virtual)

A mod entity declaring its own Unity `LateUpdate()` message now hides the base one
(CS0108) — and Unity only calls the most-derived declaration, so the base's late-update
work silently stops running. Declare it `new` and chain:

```csharp
new void LateUpdate() { base.LateUpdate(); /* mod work */ }
```

## `GameManager.ShowTooltip` is static now

`GameManager.Instance.ShowTooltip(...)` → CS0176. Call it as
`GameManager.ShowTooltip(EntityPlayerLocal _player, string _text, bool _showImmediately, bool _pinTooltip, float _timeout)`.

## `Chunk.RemoveTileEntityAt` is generic

`chunk.RemoveTileEntityAt(world, localPos)` no longer infers —
use `chunk.RemoveTileEntityAt<TileEntity>(world, localPos)`.

## `ModEvents` handlers take typed ref-struct data

Every `ModEvents` event is a `ModEvent<TData>` whose handler signature is
`void Handler(ref ModEvents.S<Name>Data _data)`:

```csharp
ModEvents.GameStartDone.RegisterHandler(OnGameStartDone);
static void OnGameStartDone(ref ModEvents.SGameStartDoneData _data) { ... }
```

Also new and very useful: **`ModEvents.UnityUpdate`** fires every Unity frame —
per-frame input polling / timers from a plain static class, no MonoBehaviour or
Harmony patch needed. Guard on `GameManager.Instance?.World != null` since it also
fires in the main menu.

## Migration checklist

1. Point the csproj `Assembly-CSharp` reference at the 3.0.0 `7DaysToDie_Data\Managed\`.
2. `dotnet build` and fix every error (the ones above are the common ones).
3. DLL change → full deploy + game **restart** (not xui reload) to take effect.
4. Quick way to discover a new signature without a decompiler — reflect on the shipped DLL:
   `[Reflection.Assembly]::LoadFrom("...\Assembly-CSharp.dll").GetType("World").GetMethods() | ? Name -eq 'GetTileEntity'`
5. When you need the method *body* (e.g. how vanilla now gates/dispatches something),
   `ilspycmd` is installed as a dotnet global tool:
   `ilspycmd "<Managed>\Assembly-CSharp.dll" -t EntityVehicle -o <outdir>` — the shipped
   assembly is publicized (`[PublicizedFrom]`), so decompiled protected/private members
   are directly callable/overridable from mod code.
