# Config and Types

Both live in `ReplicatedStorage.Shared`, so the server and the client can both require them.

## Config (`Shared.Config`)

The single home for numbers and player-facing text. **Put new tuning values here, not inside services.** The Milestone 2 test economy (wood and stone costs) also belongs here.

| Value | Now | Used by |
|---|---|---|
| SlotCount | 5 | everywhere |
| FounderAge / ChildAge | 25 / 0 | ClanService, lobby buttons |
| SelectCooldown / LobbyRequestCooldown | 0.5 s / 0.25 s | Main rate limits |
| RequestCacheSize | 16 | Main replay cache |
| MaxRequestId | 2³¹−1 | Main validation |
| CharacterReadyTimeout | 10 s | CharacterService |
| BirthQueueTimeout / BirthGap | 20 s / 0.25 s | CharacterService birth queue |
| ClientRetryAfter / ClientMaxRetries | 6 s / 2 | LobbyController |
| Messages | one per result code | LobbyController |
| `villageName(slotId)` | "Village 03" | placeholder until names are designed |

## Types (`Shared.Types`)

Shared Luau types, exported for `--!strict` modules: `Intent`, `SlotStatus`, `Role`, `ResultCode`, `Card`, `OwnLife`. ClanService also exports its own server-only `Life` type. See [[Data Model]].
