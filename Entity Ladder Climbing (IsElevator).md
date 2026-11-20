# Entity Ladder Climbing (IsElevator)

How 7DTD ladders/ropes work for entities, and what a custom-model AI entity
(no vanilla AvatarController, root motion off) must add to climb them.
Verified against 3.0-era decompiled sources while giving Pocket-Monsters
followers ladder support (2026-08).

## What "climbable" means

- A block is climbable when `Block.IsElevator(rotation)` returns true —
  `BlockLadder` overrides it (with a per-rotation table). Ladders, ropes,
  vines: anything using that class/flag. There is no separate "rope" system.
- `EntityAlive.CalcIfInElevator()` runs every tick and sets `bInElevator`
  when the block at the entity's feet column (or one above) is climbable —
  **but only if `bCanClimbLadders` is true**, otherwise it's forced false.

## The `CanClimbLadders` entity-class property does two things

`<property name="CanClimbLadders" value="true"/>` (parsed via
`EntityClass.PropCanClimbLadders` into `EntityAlive.bCanClimbLadders`):

1. Enables `bInElevator` tracking (above).
2. Opts the entity's A* requests into ladder edges: `ASPPathFinder` does
   `path.enabledTags |= 16` when `pathInfo.entity.bCanClimbLadders`. The
   shared voxel grid already encodes ladder links (`AstarVoxelGrid` checks
   `IsElevator` when building connections); the tag decides who may use them.

## What vanilla physics gives you while `bInElevator`

In `EntityAlive.MoveEntityHeaded` / `DefaultMoveEntity`:

- Gravity is **skipped** (`if (!bInElevator) motion.y -= world.Gravity`).
- Horizontal `motion.x/z` clamped to ±0.15/tick (non-root-motion entities).
- `fallDistance` reset to 0.
- `SetMoveForward(0)` zeroes `motion.y` while `bInElevator` → a parked
  entity "hangs" on the ladder.

## What vanilla does NOT give you: the vertical travel

Zombies rise on the **root motion of their climb animation clip**: the
avatar controller sets `isClimbing` when `IsInElevator() || Climbing`, and
`MoveEntityHeaded`'s RootMotion branch feeds `accumulatedRootMotion` into
`motion`. `EntityMoveHelper.UpdateMoveHelper` only decides *when* to climb
(`isClimb = inElevator && bCanClimbLadders && horizDistSq < 0.33² && dy >
0.1`) and passes it to `SetMoveForwardWithModifiers(..., _climb: true)` →
`Climbing = true` (movement tags + step sounds). `moveDirection.y` is never
set for AI; nothing in physics pushes the entity up.

**So a custom-model entity (plain Animator, applyRootMotion=false) must set
`motion.y` itself each tick while climbing** — e.g. ±0.09/tick ≈ 1.8 m/s at
the 20Hz sim rate. Gravity being off while `bInElevator` means the value
sticks (only decayed by the ×0.98 damping).

## Waypoint handling on ladders

`ASPPathNavigate.pathFollow` tightens the waypoint arrive gate to **0.2m
vertical** while `IsInElevator()` (normally ~2m). If you walk A* waypoints
with your own code, mirror this: with a loose vertical gate the near-vertical
ladder waypoints all "arrive" while the body is still at the bottom, the
active waypoint jumps past the lip, and there's no rise left to climb toward.
Consuming rungs one waypoint at a time also makes the top exit a normal walk
step over the lip (character controller step offset handles it).

Other gotchas for self-driven movement:

- Obstruction spherecasts/voxel probes read the ladder shaft as a wall —
  bypass them while the climb owns movement.
- Stuck detectors measuring horizontal progress must count vertical progress
  too, or a working climb reads as wedged.
- Descent works the same way (negative `motion.y`); an entity that walks
  into a ladder column while airborne stops falling (gravity off) and will
  float unless something drives it down.

See [[Entities]] for entity-class basics and Pocket-Monsters
`EntityPocketMonster.TryClimbLadder` for a working implementation.
