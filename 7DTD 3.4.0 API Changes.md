# 7DTD 3.4.0 API Changes (Mod Migration)

Breaking C# API changes observed updating mods to **V 3.4.0 (b10)** (Steam DLL dated
2026-11-08; previous installed version was 3.2.0, so some changes may have landed in 3.3).
Same migration drill as [7DTD 3.0.0 API Changes](7DTD%203.0.0%20API%20Changes.md):
recompile against the current `Assembly-CSharp.dll` to turn silent runtime
`Method not found` breaks into compile errors.

Version check without launching the game — the decompiled `Constants` class holds
`cVersionMajor = 3; cVersionMinor = 40; cVersionBuild = 10` → displayed as
"V 3.4.0 (b10)" (minor is two digits: 3.2.0 was stored as `cVersionMinor = 20`).

## Held-item logic moved out of `Inventory` into new `Hand` class

`Inventory` is now a thin `sealed class Inventory : InventoryBase` delegating all
held-item work to `entity.Hand` (exposed as `Inventory.Hand`). Reflection/decompile
verified (FPV mod, 2026-11-18):

**Removed from `Inventory`:**

| 3.0–3.2 call | 3.4.0 replacement |
|---|---|
| `inventory.ForceHoldingItemUpdate()` | `inventory.ReconcileHeldItem()` (→ `Hand.Reconcile()`) |
| `inventory.ShowHeldItem(...)` | gone; `EntityAlive.ShowHoldingItem(bool)` still exists |

**Still present (now delegating to `Hand`):** `SetHoldingItemIdx(int)` /
`SetHoldingItemIdxNoHolsterTime(int)` (→ `Hand.SelectSlot(idx, applyHolsterTime)`),
`holdingItemStack`/`holdingItemItemValue`/`holdingItemData` (→ `Hand.Stack`/`.ItemValue`/`.Held`),
`GetHoldingItemTransform()` (→ `Hand.ModelTransform`), `IsHoldingItemActionRunning()`,
`DecHoldingItem(int)`.

### `Hand.Reconcile()` semantics (vs old `ForceHoldingItemUpdate`)

Old `ForceHoldingItemUpdate` unconditionally destroyed + recreated the held-item
model. `Reconcile()` is smarter and is vanilla's own "make held item consistent"
entry point (called from `Hand.CompleteTransition` after holster/draw):

- no-op while a holster/draw switch is in progress (`isSwitching`);
- `Unequip()` first if the held `ItemInventoryData` changed or `held.NeedsRebuild`;
- always `held.Rebuild()`, then `Equip(held)` if nothing is equipped;
- otherwise **re-seats the model** (`equipped.SeatModel()`) when
  `model.parent != entity.emodel.avatarController.GetRightHandTransform()`.

That re-seat covers the "held-item transform parked on the body after a
third-person camera pass" case the FPV camera-restore watchdog used
`ForceHoldingItemUpdate` for — `ReconcileHeldItem()` is a drop-in there.

## Migration checklist

1. `dotnet build` against the 3.4.0 `Assembly-CSharp.dll`; fix CS1061s per the table above.
2. DLL change → full deploy + game restart.
3. New signatures: reflect on the shipped DLL or `ilspycmd ... -t <Type>` (assembly is
   still publicized via `[PublicizedFrom]`) — see the 3.0.0 note's checklist for exact commands.
