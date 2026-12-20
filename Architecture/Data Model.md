# Data model

All of this lives in memory on the server, inside [[ClanService]]. Nothing is saved to DataStores yet; villages last as long as the server does.

## Slot (5 per server)

| Field | Meaning |
|---|---|
| `slotId` | 1–5. Never moves, whatever happens. |
| `version` | Goes up whenever ownership or availability changes. Never resets, even when the slot is reused. Clients send it back with SelectSlot, so a choice made from an old view is rejected. |
| `status` | `Empty` · `Loading` (founder spawning) · `Active` (head in the world) · `Unavailable` (head left, members remain) |
| `headUserId`, `headName` | The Clan Head. Always keyed by UserId, never by name. |
| `villageId` | New GUID on every founding, even when a slot is reused. |
| `members` | Set of UserIds: the head plus every child, including children still spawning. |

Member count changes do **not** bump `version`. That way two children can join the same head from the same snapshot.

### Status changes

```text
Empty ──Found──► Loading ──commit──► Active ──head leaves, members remain──► Unavailable
  ▲                │                    │                                       │
  └── load fails ──┘                    └──── head leaves, nobody left ─────────┤
  ▲                                                                             │
  └──────────────────────────── last member leaves ─────────────────────────────┘
```

## Life (one per player who has chosen)

| Field | Meaning |
|---|---|
| `lifeId` | New GUID for each life. Every async step checks it, so a late callback can't affect a newer life. |
| `userId`, `slotId` | Who it is and which village. |
| `role` | `Head` or `Child`. Jobs (`job`, unused for now) are a separate field and never decide leadership. |
| `age` | 25 for a founder, 0 for a child. Aging isn't built yet. |
| `spawnState` | `Pending` while the character loads, `Alive` once placed. |

## Revision

`ClanService.revision` goes up on every change. It's sent with each LobbySnapshot, and clients ignore any snapshot older than the one they already have.

## What clients see

- Everyone gets a **Card** per slot: slotId, version, status, villageName, head id and name, and the number of members who are Alive. See [[Config and Types]].
- Only the owner gets their **OwnLife**: lifeId, slotId, role, age and villageName.
