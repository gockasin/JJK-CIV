# Remotes

All four live in `ReplicatedStorage.Remotes`. They're RemoteEvents, not RemoteFunctions: the server answers with a separate event, so it never waits on a client.

| Remote | Direction | Payload | Server does |
|---|---|---|---|
| RequestLobby | client → server | — | Replies to that player only with LobbySnapshot. Rate-limited to once per 0.25 s. |
| LobbySnapshot | server → client | `revision, cards` | Sent to one player when they ask, and to **everyone** after any slot change. |
| SelectSlot | client → server | `requestId, slotId, intent, expectedSlotVersion` | Validates, reserves, spawns. See below. |
| SelectionResult | server → client | `requestId, resultCode, ownLife?` | Sent once per request (sent again if the request is replayed). |

## SelectSlot rules (in [[Main]])

1. `requestId` must be an integer from 1 to 2³¹−1, or the request is ignored.
2. **Replay cache:** if this player already has a result for this requestId, that result is sent again. Nothing new happens. If the request is still being processed, it's ignored. The last 16 results are kept per player.
3. `slotId` must be 1–5, `intent` must be `"Found"` or `"Join"`, and `expectedSlotVersion` must be an integer. Otherwise the answer is `BAD_REQUEST`.
4. A player can send at most one request per 0.5 s, or gets `RATE_LIMITED`. That answer isn't cached, so a retry with the same id can still go through.
5. `ClanService:reserve` does the rest of the checks without yielding.
6. The sender is always the `player` argument from OnServerEvent. Nothing from the client is trusted for age, head, position or inventory.

## Result codes

| Code | When | Message (Config.Messages) |
|---|---|---|
| OK | Spawned and committed | — |
| STALE_SLOT | Version changed, or the intent doesn't fit the slot (Found on an occupied slot, Join on an empty one) | This slot changed. Choose again. |
| HEAD_UNAVAILABLE | Head still loading, left, dead, or gone by the time the child loaded | That Clan Head isn't available right now. Choose again. |
| SPAWN_BLOCKED | Solid world geometry above the head, or the birth queue timed out | Couldn't reach the Clan Head. Try again. |
| ALREADY_ASSIGNED | Player already has a life | You already belong to a village. |
| LOAD_FAILED | LoadCharacterAsync failed or the rig never became ready | Couldn't load your character. Try again. |
| RATE_LIMITED | Too fast | One moment, then try again. |
| BAD_REQUEST | Bad types or values | Something went wrong. Choose again. |

`STALE` is used inside the server only. It means the player left or a newer life took over, so no result is sent.

## Adding a remote later

Put it in `ReplicatedStorage.Remotes`, document it in this table, validate every argument in the server handler, and resolve the sender from OnServerEvent. If a client might retry the request, use the same requestId plus replay-cache pattern.
