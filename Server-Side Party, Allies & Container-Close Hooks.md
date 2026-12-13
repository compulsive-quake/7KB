# Server-Side Party, Allies & Container-Close Hooks (3.0.x)

Verified against the 3.0.x dedicated server Assembly-CSharp (2026-12). Working example: `mods/upgrayedd-server` (AutoParty.cs, SortChest.cs).

## Forcing party membership from the server
- `ModEvents.PlayerSpawnedInWorld` fires on the server for every spawn (join, respawn after death). `GameManager.World.GetEntity(data.EntityId) as EntityPlayer`.
- Vanilla `Party.ServerHandleAutoJoinParty(player)` only ever uses party ID 1, so a disbanded party 1 means a new party each time. Instead, pick a party from `PartyManager.Current.partyList` with room, `party.AddPlayer(p)`, then broadcast `NetPackagePartyData.Setup(party, p.entityId, PartyActions.AutoJoin)`.
- Hard cap: `Party.AddPlayer` refuses at 8 members (`MemberList.Count == 8`, also `IsFull`).

## Forcing allies from the server
- Allies are keyed by `PersistentPlayerData.PrimaryId` (`persistentPlayers.GetPlayerDataFromEntityID(id)`); all known players: `persistentPlayers.Players.Keys`.
- Skip the invite handshake: send `NetPackageAllyResponse.Setup(a, b, AllyStatus.Allies, AllyEvent.None, AllyEvent.None)` to all, then `persistentPlayers.Allies.AllyUpdateResponse(...)` with the same arguments locally (that is what `AllyStore.ProcessAllyRequest` does).

## Reacting to a container being closed (server)
- Postfix `TEFeatureStorage.OnUnlockedServer(int playerId, ushort channel)`. On close, the client calls `te.SetModified()` (sends contents) and then `LockManager.UnlockRequestLocal()`, so the server already has the final contents when this runs.
- `LockManager.Instance.IsLockedServer(storageFeature)` tells you whether someone else has a container open. Don't write into one that is open: the client's save on close overwrites it.
- `ItemStackGrid.PlayerOwned` is true only for player-placed containers (set in `TEFeatureStorage.OnAdded`). Use it to keep out of POI loot containers.
- Every `ItemStack.count`/`Set` change on a grid slot fires `SlotChanged` → `SetModified` → one network packet. For bulk edits set `grid.suppressChanged = true` (in try/finally), then call `SetModified()` once per changed box.
- Container label: writable crates (`cnt*WritableCrate*`) carry `TEFeatureSignable`; read `comp.GetFeature<TEFeatureSignable>().signText.Text`.
- Range scan: `World.toChunkXZ(x)` → `world.GetChunkSync(cx, cz) as Chunk` → `chunk.GetTileEntities().list`.
