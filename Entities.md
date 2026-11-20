# Entities

Part of the [7DTD Modding Knowledgebase](README.md). Covers custom entity classes (NPCs, animals, zombies) defined via `Config/entityclasses.xml`.

For drivable vehicles (motorcycles, cars, hover bikes, mounts) see [Vehicles](Vehicles.md) — vehicles are a specialised `EntityVehicle` subtree with their own `vehicles.xml` schema, attach/seat pipeline, and camera handling.

---

## Defining a Custom Entity

Entities extend existing vanilla entity types. All definitions are XPath patches to `entityclasses.xml`:

```xml
<configs>
    <append xpath="/entity_classes">
        <entity_class name="myCustomZombie" extends="zombieMale">
            <property name="Mesh" value="Assets/Prefabs/Entities/ZombieMale.prefab" />
            <property name="SizeExtentsOverride" value="0.5,1,0.5" />
            <property name="SizeExtentsOverrideScale" value="1.2" />
            <property class="AITask">
                <property name="task1" value="BreakBlock" />
                <property name="task2" value="DestroyArea" />
                <property name="task3" value="ApproachAndAttack" />
            </property>
            <drop event="Destroy" name="foodRottingFlesh" count="0,3" prob="0.5" />
            <drop event="Destroy" name="resourceBone" count="0,2" prob="0.5" />
        </entity_class>
    </append>
</configs>
```

---

## Key Properties

| Property | Notes |
|---|---|
| `extends` | Name of the vanilla entity class to inherit from |
| `SizeExtentsOverride` | Collision box size `"x,y,z"` |
| `SizeExtentsOverrideScale` | Scale multiplier applied on top of extents (1.0 = default) |
| `MaxHealth` | Hit points |
| `CanClimbLadders` | Enables `bInElevator` tracking AND ladder edges in A* paths — see [[Entity Ladder Climbing (IsElevator)]] |

Use `extends` to inherit all AI, animations, and properties from a vanilla entity — then only override what you change.

---

## AI Tasks

The `AITask` property class controls what actions the entity takes:

```xml
<property class="AITask">
    <property name="task1" value="BreakBlock" />
    <property name="task2" value="DestroyArea" />
    <property name="task3" value="Territorial" />
    <property name="task4" value="ApproachAndAttack" />
</property>
```

Common task values: `BreakBlock`, `DestroyArea`, `Territorial`, `ApproachAndAttack`, `Wander`, `Investigate`.

---

## Drops

```xml
<drop event="Destroy" name="itemName" count="min,max" prob="0.0-1.0" />
<drop event="Harvest" name="resourceLeather" count="1,3" prob="0.6" />
```

- `event="Destroy"` — drops when entity is killed
- `event="Harvest"` — drops when player harvests the corpse
- `prob` — probability 0.0–1.0

---

## Size Scaling Variants

To create differently-sized variants of the same entity (e.g. progression tiers):

```xml
<entity_class name="myZombieSmall"  extends="myCustomZombie">
    <property name="SizeExtentsOverrideScale" value="0.8" />
</entity_class>
<entity_class name="myZombieLarge"  extends="myCustomZombie">
    <property name="SizeExtentsOverrideScale" value="1.4" />
</entity_class>
```

---

## Visual Customization Properties

Additional properties for controlling entity appearance (used when modifying existing entities):

```xml
<append xpath="/entity_classes/entity_class[@name='zombieMale']">
    <!-- Custom map/compass icon -->
    <property name="entity_icon" value="ui_game_symbol_zicon" />

    <!-- Tint the entity's texture in a custom color (hex RGB, no #) -->
    <!-- param1 = comma-separated Unity material property names to tint -->
    <property name="XTintColor" value="FF00E8"
              param1="_Color,_TintColor,_EmissiveColor" />

    <!-- Replace one of the entity's textures at runtime -->
    <!-- param1 = material path inside a unity3d bundle -->
    <property name="ReplaceTexture" value="2"
              param1="#@modfolder(MyMod):Resources/bundle.unity3d?Materials/MyMaterial.mat" />
</append>
```

---

## Modifying Vanilla Entities

To change a property on an existing entity:

```xml
<configs>
    <set xpath="/entity_classes/entity_class[@name='playerMale']/effect_group/passive_effect[@name='BagSize']/@value">100</set>
</configs>
```

---

## Zombie targeting internals (V2.6) — making zombies attack a custom thing

How zombies decide what to chase (verified against V2.6 b14 vanilla
`entityclasses.xml` + decompiled AI tasks; the FPV mod's zombie-aggro proxy is a
worked example):

- In V2.6, `zombieTemplateMale` uses **pipe-delimited inline lists** in a single
  `AITask` / `AITarget` property (not the numbered `task1` form above):
  `ApproachAndAttackTarget class=EntityPlayer,0,EntityBandit,0,EntityEnemyAnimal,0,EntityAnimal`
  and `SetNearestEntityAsTarget class=EntityPlayer,0,0,EntityBandit,0,-10`.
- The `class=` tokens resolve via `EntityFactory.GetEntityType` and match by
  **C# type assignability** (`Type.IsAssignableFrom`). To be chase-able, your
  entity's C# class must derive from one of the listed types. `EntityAnimal`
  (abstract, no abstract members — subclassing is enough) is the lightest base
  zombies will chase/attack. Zombies only *proactively notice* players and
  bandits though (bandit see-dist is a mere 10 m), so for anything else drive
  acquisition yourself:
- **`entity.SetAttackTarget(target, ticks)`** (ticks at 20/s) force-aggros an
  `EntityAlive`. `EAIApproachAndAttackTarget.CanExecute` accepts whatever the
  current attack target is as long as its type matches the class list — no
  visibility/faction re-check. It also self-syncs to MP clients (sends
  `NetPackageSetAttackTarget`). Skip `IsSleeping` entities and don't steal
  targets that are alive unless you mean to.
- `EAISetNearestEntityAsTarget` explicitly ignores the vanilla robotic drone:
  `if (!(entityAlive is EntityDrone) && check(...))` — don't derive from
  `EntityDrone` if you want zombies to see the entity.

**Spawning a C#-driven entity (Chucky/FPV pattern):**

- `Class="Namespace.Type, AssemblyName"` in `entityclasses.xml` resolves via
  plain `Type.GetType`, which cannot see mod DLLs — install an
  `AppDomain.CurrentDomain.AssemblyResolve` shim in `InitMod` that returns
  `Assembly.GetExecutingAssembly()` when `args.Name` matches your assembly.
- `ModelType="Custom"` + `Mesh="#@modfolder:Resources/bundle.unity3d?Assets/X.prefab"`
  instantiates your bundle prefab directly — no zombie/SDCS rig needed.
- `PhysicsBody` may be omitted: `EModelBase` null-guards a missing layout
  (`physicsBody = null`). Vanilla hitboxes are just colliders with tag
  `E_BP_Body`/`E_BP_Head`/… on **layer 0 (Default)** under the entity's
  transform (see `physicsbodies.xml`); melee/bullet damage routing walks up
  from the hit collider to the `Entity` component, so a hand-made tagged
  `BoxCollider` child works as a hitbox.
- Spawn: `EntityClass.FromString(name)` (-1 if unregistered) →
  `EntityFactory.CreateEntity(classId, worldPos) as MyEntity` →
  `world.SpawnEntityInWorld(ent)`; remove with
  `world.RemoveEntity(id, EnumRemoveEntityReason.Despawned)`. Server-side only —
  gate on `!world.IsRemote()`.
- Override `IsSavedToFile() => false` on manager-driven ephemeral entities or a
  quit mid-flight bakes an orphan into the save. To pin an entity to a moving
  position, call `SetPosition(pos)` every frame and zero `motion` (+
  `fallDistance`) in `OnUpdateLive` so gravity never accumulates.
- Keep the model invisible with `emodel.SetVisible(false, _isKeepColliders: true)`
  — and override `VisiblityCheck(...)` to re-hide, because the engine re-shows
  models by camera distance every tick.
- **A proxy pinned to a manager-flown object trips that object's own Physics
  queries.** The proxy's hitbox permanently overlaps the object it shadows, so
  any `Physics.OverlapBox`/`BoxCastAll` the manager runs at the object's
  position returns it — in the FPV mod this froze takeoff (overlaps come back
  as distance-0 sweep hits that read as collisions) and instant-detonated the
  bomb the moment it armed (`OverlapBox` contact check). Filtering by
  `collider.GetComponentInParent<MyEntity>()` alone proved unreliable; make the
  filter hierarchy-robust: also test `collider.transform.IsChildOf(entity.transform)`
  and `IsChildOf(entity.PhysicsTransform)` (7DTD can detach the physics rig
  from the entity root, orphaning colliders from the `Entity` component), and
  skip `distance <= 0` hits in movement sweeps (see *Unity Sweep Casts &
  Resting Contact*). Implementation: `IsProxyCollider` in
  `FPV/src/FPVDroneManager.cs`.

**Moving a C#-driven entity (follow/approach AI without EAI tasks):**

Verified against 3.0 Assembly-CSharp while wiring Pocket Monsters' follow-the-
player behavior (`Pocket-Monsters/src/EntityPocketMonster.cs`):

- `moveHelper`, `navigator`, `lookHelper` (all public fields on `EntityAlive`)
  are only created server-side (`EntityAlive.Awake`, gated on
  `ConnectionManager.IsServer`); `hasAI` is set true there for every non-player
  `EntityAlive` automatically — no `AITask` XML needed. `updateTasks()` is only
  called when `hasAI && !world.IsRemote() && !IsClientControlled()`, so it is
  already the server-side hook.
- **`updateTasks()` is ALSO gated on `Health > 0 && !IsDead()`** (verified 3.0,
  Pocket Monsters faint-recall bug, 2026-08). Two traps for custom no-death
  entities that clamp health in a `DamageEntity` override instead of dying:
  (1) DoT buffs bypass `DamageEntity` entirely — zombie hand items proc injury
  buffs from the *attacker's* side (`onSelfAttackedOther`, fires regardless of
  what the target's `DamageEntity` returns), and bleeds drain via
  `HealthChangeOT` applied by `Stats.Tick`, so health can silently reach 0 and
  the entity loses its AI tick forever (stands frozen, no exception, no log).
  (2) `EntityAlive.IsDead()` is `bDead || RecordedDamage.Fatal` — not a pure
  health check. Any logic that MUST keep running (e.g. a recall/despawn timer)
  belongs in `OnUpdateLive` (always ticks, guard with `!isEntityRemote`), and
  while in the pseudo-dead state re-pin `Stats.Health.Value` to ≥ 1 each frame
  so the `Health <= 0` branch never engages.
- **If you override `updateTasks()` (to kill vanilla AI) the movement machinery
  stops being pumped** — vanilla `updateTasks` is what calls
  `navigator.UpdateNavigation(); moveHelper.UpdateMoveHelper();
  lookHelper.onUpdateLook();` and polls
  `PathFinderThread.Instance.GetPath(entityId)` →
  `navigator.SetPath(path, path.speed)`. Call those yourself in your override
  or `SetMoveTo`/`FindPath` silently do nothing.
- **`moveHelper`/`navigator` DO NOT WORK on custom-model entities**
  (`ModelType Custom` prefab with a plain `Animator`):
  `EntityMoveHelper.UpdateMoveHelper` dereferences `emodel.avatarController`
  unguarded (`avatarController.IsRootMotionForced()`), which is null without a
  vanilla `AvatarController` → per-tick NullReferenceException spam the moment
  the entity spawns (Pocket Monsters squirtle bug, July 2026). The same applies
  to anything that funnels into the move helper: `SetMoveTo`, navigator paths,
  `FindPath` consumption, `lookHelper.onUpdateLook`.
- What DOES work — drive the inputs `MoveEntityHeaded` reads. `updateTasks()`
  runs immediately before `MoveEntityHeaded(moveDirection, isMoveDirAbsolute)`
  in `EntityAlive.OnUpdateLive`, so per tick:
  `SetMoveForwardWithModifiers(speed, 1f, 0f, false)` (sets `speedModifier`;
  call FIRST — it resets `moveDirection` to relative-forward), then
  `MakeMotionMoveToward(dirX, dirZ, 0.02f, 1f)` with a normalized horizontal
  direction (for non-RootMotion entities it just sets `moveDirection` +
  `isMoveDirAbsolute = true`). Gravity/collision/step-up still come from the
  entity's character controller. Stop with `SetMoveForward(0f)` (zeroes
  `motion.x/z`). Turn with `RotateTo(entity, dYaw, dPitch)` — pure field math,
  safe on custom models; skip `SetLookPosition`/`lookHelper` (cosmetic head-look
  for vanilla rigs only).
- On vanilla-rig entities the moveHelper route works as vanilla EAI does:
  `moveHelper.SetMoveTo(pos, canBreakBlocks, speed)` re-issued every tick
  (expiry 10 ticks), A* via `entity.FindPath(pos, speed, canBreak, null)`
  (namespace `GamePath`; throttle with
  `PathFinderThread.Instance.IsCalculatingPath`; `GetPath()` can return null),
  and if you override `updateTasks()` you must pump
  `navigator.UpdateNavigation(); moveHelper.UpdateMoveHelper();` yourself.
- Speeds are the XML `MoveSpeed` scale: default **1f** if the property is
  absent (fast!); zombie-walk ≈ 0.13–0.55, run ≈ 0.85–1.1+. `GetMoveSpeed()` /
  `GetMoveSpeedAggro()` read `MoveSpeed` / `MoveSpeedAggro` ("walk, max").

**Adding a MOD entity class to zombie target lists (verified 3.0, Pocket
Monsters combat phase, 2026-08):**

- The `class=` tokens in `SetNearestEntityAsTarget` / `SetAsTargetIfHurt` /
  `ApproachAndAttackTarget` resolve through `EntityFactory.GetEntityType`,
  which is a switch of ~10 vanilla names with a `Type.GetType(name)` fallback —
  **mod-assembly types resolve to null**, and you cannot write
  `MyType, MyAssembly` in the list because commas are the list separator.
  Fix with a tiny Harmony postfix:
  ```csharp
  [HarmonyPatch(typeof(EntityFactory), nameof(EntityFactory.GetEntityType))]
  static class Patch { static void Postfix(string _className, ref Type __result) {
      if (__result == null && _className == "EntityMyThing") __result = typeof(EntityMyThing); } }
  ```
- Parser layouts (get these wrong and `StringParsers.ParseFloat` throws on a
  class name): `SetNearestEntityAsTarget` takes **(class, hearDist, seeDist)
  triplets** (0 = entity default, negative = no sense scaling);
  `ApproachAndAttackTarget` takes **(class, chaseTimeMax) pairs** and a bare
  trailing class ends the list — insert new pairs BEFORE a bare trailing
  entry like `EntityAnimal`. `SetAsTargetIfHurt` is a plain class list.
- The template's `AITask`/`AITarget` are single multiline pipe-separated
  property values — patch by `<set xpath="//entity_class[@name='zombieTemplateMale']/property[@name='AITarget']/@value">`
  with the entire new value.
- **No faction gating for non-player targets**: `EAITarget.check` only tests
  alive, `IsIgnoredByAI`, home distance, `CanSee`, and (players only) stealth.
  A modded target needs no `Faction` property to be attacked.
- Retaliation: damage a zombie with
  `new DamageSourceEntity(EnumDamageSource.External, EnumDamageTypes.Bashing, attackerEntityId)`
  and `SetAsTargetIfHurt` turns it on the attacker — provided the attacker's
  class is in that list too (same GetEntityType caveat).

---

## Damage / XP / Ragdoll C# API — signatures changed in 3.0.0

The 3.0 update changed several entity-combat method signatures. Code built
against 2.x still *loads* but throws `MissingMethodException` at the call site
the first time the containing method JITs — and because the exception aborts the
whole method, **no damage and no knockback are applied** (symptom: a mod that
"stopped hurting / ragdolling zombies" after updating). Rebuild against the live
3.0 `Assembly-CSharp.dll` and fix the calls:

| Method | 3.0.0 signature | Note |
|---|---|---|
| `EntityPlayer.AddKillXP` | `(EntityAlive killedEntity, ItemValue itemUsed, float xpModifier = 1f)` | Gained a required `ItemValue itemUsed` arg (was `(EntityAlive, float=1f)` in 2.x). Pass the attacking weapon's `ItemValue`. |
| `EModelBase.DoRagdoll` | `(RagdollMode _mode, float stunTime, EnumBodyPartHit bodyPart, Vector3 forceVec, Vector3 forceWorldPos, bool isRemote)` | Gained a leading `RagdollMode _mode` arg. `RagdollMode` is a **nested** enum in `EModelBase` (`Default`, `FullForce`) — reference it as `EModelBase.RagdollMode.Default`. |
| `EntityAlive.DamageEntity` | `(DamageSource, int strength, bool crit, float impulseScale = 1f)` | Unchanged through 3.0 (impulse arg optional). |
| `DamageSourceEntity` 7-arg ctor | `(EnumDamageSource, EnumDamageTypes, int id, Vector3 dir, string hitTransformName, Vector3 hitTransformPos, Vector2 uvHit)` | Unchanged. |

`DoRagdoll` still routes through `SetRagdollVelocity` (launches every ragdoll
bone's `Rigidbody.velocity` in m/s, clamping `y >= -10`) when `bodyPart ==
EnumBodyPartHit.None`; the new `_mode` only affects the network packet, so
`RagdollMode.Default` preserves the old behavior. (Airstrike 3.0.0 break, fixed
by adding the new args.)

**Verifying a signature fast:** `ilspycmd` (a dotnet global tool) decompiles the
live assembly without launching the game:
`ilspycmd -t EntityPlayer "<GameDir>\7DaysToDie_Data\Managed\Assembly-CSharp.dll"`.
PowerShell 7's `ReflectionOnlyLoadFrom`/`MetadataLoadContext` are unavailable, so
prefer `ilspycmd`.

### Blocking incoming damage — where to patch (3.0.0)

- **Player**: `EntityPlayerLocal` overrides `DamageEntity` (calls
  `base.DamageEntity` then shakes the camera). A Harmony prefix there
  (`__result = 0; return false`) blocks zombie hits, falls, explosions, and
  suffocation/drowning ticks — everything routed through the virtual
  `DamageEntity` chain. `EntityPlayer.DamageEntity` itself just gates on
  `GameStats.GetBool(EnumGameStats.IsPlayerDamageEnabled)` — flipping that stat
  is the vanilla dm-god-mode path, but it's MP-synced and toggles the god-mode
  indicator, so a scoped patch is cleaner for a per-toggle cheat. Note: health
  drains from *already-active* buffs (bleeding, infection) do NOT go through
  `DamageEntity` — block those at `EntityBuffs.AddBuff` instead. **Gotcha**:
  the debug-menu god mode (Q / `PlayerMoveController.toggleGodMode`) applies
  its invulnerability via `Buffs.AddBuff("god")` (the `god` buff carries
  `GeneralDamageResist +1` and the HUD icon; the `IsGodMode` flag alone only
  gives fly/no-collision). A blanket AddBuff blocker silently kills the Q
  toggle — exempt the `"god"` buff name.
- **Vehicle**: `EntityVehicle : EntityAlive` does NOT override `DamageEntity`.
  All three damage paths — attacks (`ProcessDamageResponseLocal`), accumulated
  collision wear (`ApplyAccumulatedDamage`), and hard-landing fall damage in the
  physics update — converge on the private `EntityVehicle.ApplyDamage(int)`.
  One prefix there (`return false`) makes vehicles invulnerable.
  (zPhone God app "No Vehicle Damage" / "No Player Damage" toggles.)

---

## Local Player Camera View (first ↔ third person, C#)

`EntityPlayerLocal` controls which view the local player is in. Useful when a
mod takes over the screen (e.g. a remote camera / drone feed) and needs the
player's body to look right to *other* cameras.

- `bFirstPersonView` (public bool) — current view state; read it to remember
  the player's choice before changing it.
- `SetFirstPersonView(bool firstPerson, bool lerpPosition)` — the canonical
  toggle. It swaps the visible model (`switchModelView` →
  `emodel.SwitchModelAndView`), moves/attaches the camera, sets the `.IsFPV`
  cvar, fires `MinEventTypes.onSelfChangedView`, and toggles
  `characterMatrixOverride`. Pass `lerpPosition: false` for an instant snap.
- `SwitchFirstPersonViewFromInput()` is the input wrapper; it refuses to switch
  when `vp_FPCamera.Locked3rdPerson`, when `AttachedToEntity != null` (in a
  vehicle/turret), or when `CameraRestrictionMode > 0`. Call
  `SetFirstPersonView` directly to bypass those guards.

**Headless first-person body gotcha:** in first person the player renders a
*headless* body model (the head is hidden so it doesn't clip the FP camera).
Any other camera (a second/render-texture camera looking back at the operator)
therefore sees a headless body. Fix: call `SetFirstPersonView(false, false)`
while that camera is active so the full third-person model (with head) renders,
and restore the saved `bFirstPersonView` afterwards. The model sits on layer 24
in *both* views (`SetModelLayer(24)` runs for FirstPerson and ThirdPerson
alike), so a camera that already renders your FP arms will also render the TP
body — no culling-mask change needed; only the visible mesh/head swaps.

`EnumEntityModelView` has just two values: `FirstPerson`, `ThirdPerson`.

Used by the FPV drone mod: when the drone feed activates it flips the operator
to third person so the drone sees a complete body, and restores first person
when control returns.

### Attaching a worn prop to a character's head bone (third-person)

To make a character *wear* something (goggles, a hat, a mask) that tracks head
movement, parent your prop under the head bone of the entity's model:

```csharp
// EntityAlive.emodel is a public EModelBase; GetHeadTransform() is public and
// returns the live head bone Transform of the CURRENT model.
Transform head = entityAlive.emodel?.GetHeadTransform();
if (head != null)
{
    var worn = Object.Instantiate(prefab);
    worn.transform.SetParent(head, false);
    worn.transform.localRotation = Quaternion.Euler(tunableEuler);
    worn.transform.localScale = Vector3.one;
    // NormalizeVisibleSize works off world renderer.bounds, so it corrects for
    // the bone's own lossyScale; set localScale=1 first, then normalize.
    worn.transform.localPosition = tunableLocalOffset;
    SetLayerRecursive(worn, head.gameObject.layer); // match the body's model layer
}
```

Gotchas learned wiring goggles onto the FPV operator:

- **The head bone only exists on the third-person model.** In first person the
  body is headless (see the gotcha above), so `GetHeadTransform()` is null/invalid
  until you've switched to third person — and the switch rebuilds the model a frame
  or two later. Don't attach once; re-check each frame and (re)attach when the
  transform becomes available.
- **A model rebuild destroys your prop.** Any `SetFirstPersonView` /
  `SwitchModelAndView` (view toggle, HoldType refresh) rebuilds `emodel` and
  destroys the old head bone — and your prop with it, since it's a child. Guard
  with `if (prop == null)` (Unity's overload reports destroyed objects as null) and
  respawn; also re-parent if `prop.transform.parent != currentHead`.
- **Layer = visibility.** Set the prop to the head bone's GameObject layer (the
  model layer, 24 — `SetModelLayer(24)` covers the whole bone hierarchy). That
  guarantees any camera that already renders the body (e.g. a drone/render-texture
  camera looking back at the operator) also renders the prop, with no culling-mask
  change.
- **The bone's local axes are rig-specific.** You can't predict the head bone's
  forward/up headless, so expose the local offset/rotation/scale as live-tunable
  knobs (the FPV mod drives them through its zPhone app + `fpv_settings.json`,
  same pattern as the held-transmitter placement) rather than hardcoding a pose.

`EModelBase` also exposes `GetModelTransform()` (model root) and
`GetHeadPosition()` (world head position) as public methods.

**Gotcha — restore order vs. `SetControllable`:** the player camera rig is bound
to controllability. If you `SetControllable(false)` while taking over the screen,
you must restore control **before** calling `SetFirstPersonView(true, …)`.
Re-applying the view while the player is still flagged non-controllable can fail
to take, leaving `cameraTransform` parked in its third-person pose. Anything that
reads `cameraTransform` for aiming (the Airstrike / RocketTurret laser pointers
build their beam *origin and direction* from it) then draws from the wrong basis
— the lasers look broken until the player toggles view manually. Order on
teardown: `SetControllable(true)` → restore HUD → `SetFirstPersonView(true,
false)`. (FPV drone bug: flying the drone broke both laser mods; fixed by this
reorder in `RestoreHudAndPlayerControl`.)

### Secondary RenderTexture cameras render too dark (PostProcessing v2)

7DTD renders in **linear** color space and the main camera relies on a
PostProcessing-Stack-v2 `PostProcessLayer` (tonemapping, color grading,
auto-exposure) to map linear output to the final on-screen image. A bare
secondary `Camera` (e.g. a drone/scope feed rendering to a `RenderTexture`)
skips all of it, so its feed looks noticeably **darker and flatter** than the
normal view — even in daylight. Copying `cullingMask`/`clearFlags`/`allowHDR`
is not enough.

Fix: clone the main camera's `PostProcessLayer` onto the secondary camera.
Reference `Unity.Postprocessing.Runtime.dll` (in `…/Managed`), then:

```csharp
using UnityEngine.Rendering.PostProcessing;
var src = Camera.main.GetComponent<PostProcessLayer>();
// PostProcessResources lives in a private field — reuse the main camera's.
var res = (PostProcessResources)typeof(PostProcessLayer)
    .GetField("m_Resources", BindingFlags.NonPublic | BindingFlags.Instance)
    .GetValue(src);
var layer = camGo.AddComponent<PostProcessLayer>();
layer.Init(res);
layer.volumeLayer = src.volumeLayer;          // else no volumes apply
layer.volumeTrigger = camGo.transform;         // sample volumes at the cam
layer.antialiasingMode = src.antialiasingMode;
```

The grading/tonemapping is a **global** volume, so any `volumeTrigger` picks it
up; using the camera's own transform also respects local post volumes it moves
through. (FPV drone feed darkness bug, fixed this way.)

### Anchoring first-person held-item visuals (lasers, beams, muzzle effects)

`EntityPlayerLocal` exposes public fields for the FP camera:

- `cameraTransform` (`Transform`) — the first-person camera transform. Its
  position and `right`/`up`/`forward` basis already include **view bob, weapon
  sway, and the exact pitch pivot**. The held FP item model is parented under
  this camera.
- `playerCamera` / `finalCamera` (`Camera`), `cameraContainerTransform`,
  `ModelTransform` (`Transform`), `vp_FPCamera` (property) are also public.

To make a visual *emit from the held item* (e.g. a laser starting at the
flashlight), build the start point from `cameraTransform`:

```csharp
Transform cam = localPlayer.cameraTransform; // null-check; cast holder as EntityPlayerLocal
Vector3 start = cam.position + cam.right * R + cam.up * U + cam.forward * F;
```

Do **not** derive it from `getHeadPosition()` + a basis built off
`GetLookVector()`: that uses the logical head bone, which is a *different pivot
with no view bob*, so the visual drifts vertically when pitching and jitters
when walking/running. (Airstrike designator laser bug, fixed this way.)
Remember to subtract `Origin.position` before handing the world point to a
`LineRenderer`/GameObject — see [Entity Positions](Entity Positions.md).

**Coordinate space:** `cameraTransform.position` is a Unity `Transform.position`
— already render-space (origin-relative). `getHeadPosition()` returns un-shifted
**world** coords. Don't mix them: to use the camera position in world-space math
(e.g. a `Voxel.Raycast`, which works in un-shifted world space), add
`Origin.position`; to feed it to a world-space `LineRenderer`, leave it as-is.

**Crosshair alignment:** to make a painted point / raycast land under the center
crosshair at every pitch, cast from `cameraTransform.position (+Origin.position)`
along `cameraTransform.forward` — *not* `getHeadPosition()`/`GetLookVector()`.
The head bone sits above/behind the camera pivot, so at steep pitch the parallax
pushes a near hit point visibly off the crosshair.

**Following the held-item model's own sway:** `cameraTransform` carries the
camera *view-bob*, but the FP weapon/item model has additional procedural sway
layered on top. To anchor a visual to the actual model (so it follows that extra
sway), use `EntityAlive.inventory.GetHoldingItemTransform()` (public, returns the
live held-item `Transform`; render-space, so `+Origin.position` like the camera).
Null during holster/draw — fall back to `cameraTransform`. A good pattern: base
the *position* on the model transform but keep the *offset basis* from
`cameraTransform` (right/up/forward) so screen-relative tuning stays intuitive.
Related: `ItemInventoryData.model` (`Transform`) and
`Inventory.lastdrawnHoldingItemTransform`.
