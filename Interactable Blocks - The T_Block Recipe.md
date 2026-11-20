# Interactable Blocks — The T_Block Recipe

**Read this BEFORE building any custom block the player can press (E) on or
shoot.** This bug has burned multiple mods (Elevator 2026-07, Pocket-Monsters
heal stations 2026-08): the block renders fine, you collide with it walking
into it, but there is no `(E)` prompt, pressing E does nothing, and bullets
pass through (or land with no block damage). Every one of those symptoms has
the same root cause: **the game never resolves your collider hit to a block.**

## The checklist (all of these, every time)

1. **A collider the ray can hit** — any enabled, non-trigger collider on a
   layer the interact masks include (Default/0 is fine).
2. **The collider's own transform tagged `T_Block`** — tags do NOT inherit;
   it must be on the GameObject carrying the Collider.
3. **Tag assigned AT RUNTIME, in-process — NEVER baked into a bundle prefab**
   (see the trap below; this is the step that keeps getting missed).
4. **The hit must resolve to the model root** the game registered:
   - collider on the model **root** → resolves for free
     (`RootTransformRefParent.FindRoot` returns the transform it was handed), or
   - collider on a **child** → add `RootTransformRefParent` on the child with
     `RootTransform` set **explicitly** to the model root (don't rely on its
     `Awake`; by then the clone is parented under the chunk and the walk
     overshoots).
5. **`HasBlockActivationCommands` override returning `true`** — the base
   `Block` returns `false` and the radial/E handling never fires without it.
6. **`Collide` block property** includes what the hitmasks check
   (`movement,melee,bullet,arrow,rocket` covers interaction + combat).

## THE TRAP: custom tags do not survive asset bundles

Unity serializes a GameObject's custom tag as an **index into the building
project's tag table** (`m_Tag = 20000 + index`, verifiable with UnityPy). The
game resolves that index against **its own** tag table at load, so `T_Block`
baked in a mod's Unity project loads as some unrelated tag in 7DTD. Result:
`Voxel.raycastNew` reads the wrong tag, skips
`GameUtils.FindMasterBlockForEntityModelBlock`, and reports a nondescript
transform hit — unfocusable, unactivatable, unshootable. Movement collision
still works (it ignores tags), which is exactly why the block "feels solid but
dead."

Confirmed 2026-08-06 on Pocket-Monsters: prefab YAML showed
`m_TagString: T_Block`, the built bundle showed `m_Tag = 20000`, and in-game
the interaction ray sailed through the machine onto the terrain behind it.

### Fix pattern A — runtime retag (prefab already has a root collider)

```csharp
public override void OnBlockEntityTransformAfterActivated(WorldBase _world,
    Vector3i _blockPos, BlockValue _blockValue, BlockEntityData _ebcd)
{
    base.OnBlockEntityTransformAfterActivated(_world, _blockPos, _blockValue, _ebcd);
    if (_ebcd != null && _ebcd.transform != null)
        _ebcd.transform.tag = "T_Block";   // in-process = the game's tag table
}
```

Reference: `Pocket-Monsters/src/BlockPocketMonsterHealStation.cs`.

### Fix pattern B — build the collider at runtime (Elevator style)

Create the collider GameObject in C# when the model activates, set
`tag = "T_Block"`, add `RootTransformRefParent` pointing at the model root.
Reference: `Elevator/src/ElevatorPanelModel.cs`. Use this when you need the
collider only on a sub-region of the model, and it also avoids the
custom-bounds side effect below.

## Side effects to know

- A **root** collider flips `BlockShapeModelEntity.isCustomBounds`: `GetBounds`
  becomes `rotation * colliderBounds + ModelOffset + (.5,0,.5)`, and the
  **default `ModelOffset` is `(0, 0.5, 0)`, not zero** — expect the selection
  bounds to sit ~0.5 up unless you set `ModelOffset` in blocks.xml. A child
  collider (pattern B) avoids this entirely.
- Mechanics reference (raycast tag switch, `checkChunk` reference-equality
  scan, chunk-neighborhood probing): [[Blocks]] § "ModelEntity blocks:
  colliding ≠ shootable".

## How to verify it worked

- Log the tag in `OnBlockEntityTransformAfterActivated` — if the baked tag was
  wrong you'll see what it resolved to.
- In-game: crosshair on the block shows your `GetActivationText`; shooting it
  produces block damage.
- In a built bundle: `UnityPy` → `GameObject.m_Tag` — any value ≥ 20000 means
  a baked custom tag that will NOT survive into the game.
