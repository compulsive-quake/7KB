# Prefab Runtime API (enumerate, load, place)

C# API surface for enumerating, loading and pasting prefabs at runtime. Verified against
`Assembly-CSharp.dll` of the current 3.0 build (2026-08) via ilspycmd. Assembly is publicized,
so `[PublicizedFrom]` members are directly callable.

**Game install gotcha**: on this machine the game is at
`C:\Program Files (x86)\Steam\steamapps\common\7 Days To Die` (there is NO D: drive; older notes/
prompts referencing `D:\SteamLibrary\...` are stale).

## Enumeration — PathAbstractions

```csharp
public static readonly PathAbstractions.SearchDefinition PrefabsSearchPaths;
// configured as: new SearchDefinition(false /*IsFolder*/, ".tts", true /*RemoveExtension*/, true /*Recursive*/,
//   UserDataPath "LocalPrefabs", Mods "Prefabs", GameData "Data/Prefabs")

List<AbstractedLocation> GetAvailablePathsList(Regex _nameMatch = null,
    bool _ignoreDuplicateNames = false, EAbstractedLocationType? _onlyLocationType = null);
AbstractedLocation GetLocation(string _name, EAbstractedLocationType? _onlyLocationType = null,
    UserDataStorageType? _userDataHint = null);
```

`AbstractedLocation` (readonly struct): `Type`, `Name`, `Folder`, `RelativePath`,
`FileNameNoExtension`, `Extension`, `IsFolder`, `ContainingMod`;
`FullPath => Folder + "/" + FileNameNoExtension + Extension`, `FullPathNoExtension`, `Exists()`.
Already filtered to `.tts` by the SearchDefinition — no extra filtering needed.
`RelativePath` holds the subfolder (e.g. `POIs`).

## Thumbnails

Every prefab folder ships `<name>.jpg` (280x210, 4:3) next to the `.tts` (POIs: 1105/1105 have one;
Parts 598/606). Vanilla loader (`XUiC_PrefabList.updatePreview`):

```csharp
string path = location.FullPathNoExtension + ".jpg";
if (SdFile.Exists(path)) {
    var tex = new Texture2D(1, 1, TextureFormat.RGB24, mipChain: false);
    tex.LoadImage(SdFile.ReadAllBytes(path));
    myXUiV_Texture.Texture = tex;   // XUiV_Texture.Texture setter (UnityEngine.Texture)
}
```
Destroy the old Texture2D when swapping (vanilla does). `XUiC_TextureButton` does NOT exist.

## Loading — Prefab

```csharp
public Prefab(); public Prefab(Vector3i _size); public Prefab(Prefab _other, bool _sharedData = false);
public bool Load(PathAbstractions.AbstractedLocation _location, bool _applyMapping = true,
    bool _fixChildBlocks = true, bool _allowMissingBlocks = false, bool _skipLoadingBlockData = false);
public bool Load(string _prefabName, ...same args);  // resolves via PrefabsSearchPaths.GetLocation
// fields: Vector3i size; int yOffset; int rotationToFaceNorth (default 2); AbstractedLocation location;
//         bool bCopyAirBlocks; string PrefabName => location.FileNameNoExtension;
public void RotateY(bool _bLeft, int _rotCount);
```
`_skipLoadingBlockData:true` loads only size/xml — cheap for listing sizes.

## Placing into a live world

```csharp
public void CopyIntoLocal(ChunkCluster _cluster, Vector3i _destinationPos,
    bool _bOverwriteExistingBlocks, bool _bSetChunkToRegenerate, FastTags<TagGroup.Global> _questTags);
public void CopyIntoRPC(GameManager _gm, Vector3i _destinationPos, bool _pasteAirBlocks = false); // MP-safe, uses SetBlocksRPC/SetWaterRPC
public void SnapTerrainToArea(ChunkCluster _cluster, Vector3i _destinationPos);
public void CopyEntitiesIntoWorld(World _world, Vector3i _destinationPos, ICollection<int> _entityIds, bool _bSpawnEnemies);
```
Canonical path is `PrefabInstance.CopyIntoWorld(World, bool _copyEntities, bool _bOverwriteExistingBlocks, FastTags<TagGroup.Global>)`:
rotates prefab to `rotation`, then `prefab.CopyIntoLocal(_world.ChunkCache, boundingBoxPosition, overwrite, _bSetChunkToRegenerate:true, tags)`,
then optionally `CopyEntitiesIntoWorld`. Destination Y should be `groundY + prefab.yOffset` (yOffset is negative for buried floors).
`_bSetChunkToRegenerate:true` handles mesh/light regen; no separate stability call in vanilla paths.
Registering with the decorator: `GameManager.Instance.GetDynamicPrefabDecorator()
.CreateNewPrefabAndActivate(AbstractedLocation _location, Vector3i _position, Prefab _bad, bool _bSetActive = true)`
(builds `new PrefabInstance(GetNextId(), _location, _position, rotation:0, _bad, 0)`, adds selection box).
Undo: `PrefabInstance.CleanFromWorld(World, bool _bRemoveEntities)` (uses BlockTools.ClearRPC).
Note: `ConsoleCmdPrefab` is prefab-editor-only in 3.0 (guards on `GameManager.Instance.IsEditMode()`).

## Terrain height / chunk checks — World

```csharp
byte  GetHeight(int worldX, int worldZ);          // heightmap height
byte  GetTerrainHeight(int worldX, int worldZ);
float GetHeightAt(float worldX, float worldZ);
IChunk GetChunkSync(int chunkX, int chunkZ);      // + (long key), (Vector2i), (x,y,z) overloads
IChunk GetChunkFromWorldPos(Vector3i);            // + (int x,int z), (int x,int y,int z), out-param variants
bool  IsChunkAreaLoaded(Vector3 _position);  bool IsChunkAreaLoaded(int _blockPosX, int _, int _blockPosZ);
```

## Worked example — PrefabPlacer mod (2026-08)

`C:\Users\Richard\WebstormProjects\7days\PrefabPlacer` implements the full chain and is the
reference for the previously-missing **"custom ItemAction opens a custom XUi window"** pattern
(`src/ItemActions.cs`: `ExecuteAction` → guard `_bReleased` → `player.PlayerUI.windowManager.Open("prefabBrowser", true)`).
Facts confirmed in-build there:

- Vanilla 3.0 still ships the `<pager>` and `<textfield>` **templates in
  `Data/Config/XUi_Common/templates.xml`** (there is no `controls.xml` anymore) — a mod window in
  `Config/XUi_InGame/windows.xml` can use `<textfield name="searchInput" search_field="true"
  close_group_on_tab="true" clear_button="true"/>` and `<pager name="pager" contents_parent="<windowName>"/>`
  directly, wired in C# via `XUiC_TextInput.OnChangeHandler` and `XUiC_Paging.OnPageChanged` +
  `SetLastPageByElementsAndPageLength(count, perPage)`.
- Browser lists all ~1800 prefabs cheaply by deferring `Prefab.Load(..., _skipLoadingBlockData:true)`
  to the visible page's tiles only (6 header loads per page flip — no startup stall).
- Ghost preview box: unit-cube face mesh + `MeshTopology.Lines` wire mesh on
  `Hidden/Internal-Colored` (SrcAlpha blend, ZWrite 0, wire ZTest Always, per-vertex Color32
  green/red) scaled to the rotated prefab size; reposition every frame with
  `worldPos - Origin.position` (`src/GhostBoxRenderer.cs`).
- Ground snap: `y = World.GetTerrainHeight(x,z) + 1 + prefab.yOffset` using the **median of 5
  footprint samples** (center + inset corners) reads well on uneven terrain.

## SelectionBox quick ref

`SelectionBoxManager.Instance` (static field). See [[Selection Boxes (SelectionBoxManager)]] for details.
`CreateCategory(string _name, Color _colSelected, Color _colUnselected, Color _colFaceSelected, bool _bCollider, string _tag, int _layer = 0)`;
`SelectionCategory.AddBox(string _name, Vector3i _pos, Vector3i _size, bool _bDrawDirection = false, bool _bAlwaysDrawDirection = false)`;
`SelectionBox.SetPositionAndSize(Vector3i _pos, Vector3i _size)`, `SetAllFacesColor(Color, bool useAlphaMultiplier = true)`, `SetVisible(bool)`, `SetCaption(string)`.

## Textured ghost preview of a whole prefab (real shapes + paint)

The Elevator's per-cell proxy recipe (see [[Moving Blocks at Runtime (SetBlocksRPC)]])
scales to a whole prefab: batch every **exposed** non-air, non-child block into shared
`VoxelMesh` buffers per 16x16 XZ section via `bv.Block.shape.renderFull(sectionOrigin,
bv, drawPos, null, new LightingAround(15,0,0), prefab.GetTexture(x,y,z), meshes,
MeshPurpose.World)`, then per non-empty mesh `VoxelMesh.CreateMeshFilter(i, 0, go,
"Item", false, out mf, out mr)` + `vm.CopyToMesh(mf, mr, 0)` — real shapes, rotations,
textures AND per-face paint (Prefab exposes the tts paint via `GetTexture(x,y,z)` →
`TextureFullArray`). PrefabPlacer `src/PrefabTexturedPreview.cs` (2026-08). Notes:
- drawPos = block min corner relative to the section GameObject (verts = drawPos + 0..1).
- renderFull's first arg is NOT the block pos — it's the chunk/section **origin**,
  constant for every block in the section (vanilla `MeshGenerator.GenerateMesh` passes
  the chunk world origin). The shape adds it to drawPos (`uvPos = drawPos + chunkPos`)
  for paint sub-tiles and texture-variation seeds; passing the per-block pos doubles the
  frequency of those seeds.
- **`VoxelMesh.CreateMeshFilter` zeroes `localPosition` of the GameObject you pass it.**
  Set the section offset (x0, 0, z0) AFTER calling it, or every section collapses onto
  the root origin and the preview renders scrambled (halves stacked/offset wrong).
- Skip `shape.IsTerrain()` (renders nothing on this path) and `BlockShapeModelEntity`
  (doors/furniture are GameObject prefabs — would need CreateMesh clones per block).
- Global-UV faces are world-projected by the chunk shader — a MOVING preview shows
  textures "swimming", but they're pixel-correct whenever the mesh is stationary at its
  candidate spot, so no AnchorGlobalUvs pass is needed for a placement ghost.
- Rotating the preview: Prefab.RotateY(false) maps (x,z)→(z, sizeX−x) per step = Unity
  +90° yaw + min-corner offset ((0,0,w) r1, (w,0,d) r2, (d,0,0) r3 in unrotated dims).
- Destroy `mf.sharedMesh` of every child before destroying the root or the runtime
  meshes leak.
- **Whole pipeline minus GameObjects is worker-thread safe**: `Prefab.Load`,
  the block/texture reads, and `renderFull` into `VoxelMesh` buffers (the chunk
  mesher runs on background threads by design — `ThreadDataInit` is per-thread).
  Only `CreateMeshFilter`/`CopyToMesh`/GameObject creation must stay on the main
  thread. PrefabPlacer runs load+meshing in `Task.Run`, pumps a volatile
  done/total counter from `ModEvents.UnityUpdate`, and finalizes on the main
  thread — no frame hitch even for 100k-block POIs.
- Vanilla `XUiC_ProgressWindow` ("progress" window) exists **only in the menu
  XUi set** (`Data/Config/XUi_Menu/windows.xml`) — you cannot open it from the
  in-game UI. Ship your own small progress window in the mod's in-game XUi and
  drive a fill bar by resizing a sliced sprite (`XUiV_Sprite.Size`), like
  PrefabPlacer's `prefabLoadProgress` group / `XUiC_LoadProgress`.
