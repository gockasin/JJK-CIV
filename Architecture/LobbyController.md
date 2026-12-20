# Client and LobbyController

- `StarterPlayer.StarterPlayerScripts.Client` · LocalScript · the client entry point. It only calls `LobbyController.start()`.
- `StarterPlayer.StarterPlayerScripts.LobbyController` · ModuleScript · the **Choose your village** screen.
- Sources: `Source/StarterPlayer/StarterPlayerScripts/`

## Startup order

1. Build the UI (`VillageSelection` ScreenGui, `ResetOnSpawn = false`, device safe insets).
2. Lay it out, and lay it out again whenever the screen size changes.
3. Point the camera at the map (Scriptable).
4. **Connect listeners first** (LobbySnapshot, SelectionResult), **then** fire RequestLobby.

Since this is a StarterPlayerScripts LocalScript, it runs once per player and doesn't restart on respawn.

## UI pieces

| Piece | Notes |
|---|---|
| Card × 5 | `VillageCard1–5`: VillageName, Head, Portrait (avatar headshot) or "+", Footer, Action button. Each button is connected once. |
| Status line | Loading text, error messages, "Checking your selection…" |
| LifeHud | Small label at top-left after spawning: *Village 03 · Clan Head · Age 25* |

Layout: five equal columns (190–320 px wide) when they fit, otherwise a sideways-scrolling strip.

## Card states

| Slot | Name / line | Button |
|---|---|---|
| Unknown (no snapshot yet) | … | Loading… (disabled) |
| Empty | New village · Unclaimed · + · Clan Head | Found · Age 25 (green) |
| Active | Village 0N · Clan Head: name · N members | Join · Age 0 (grey) |
| Loading | same | Clan Head arriving… (disabled) |
| Unavailable | same | Waiting for Clan Head (disabled) |
| Your pending request | same | Founding… / Joining… (disabled, all other cards locked) |

## Request handling

- Clicking makes a new requestId and stores `pending = {requestId, slotId, intent, version}`. The intent comes from the slot's current status. Found never turns into Join.
- No answer after 6 s: sends the **same** requestId again (up to 2 times), so the server's replay cache answers instead of acting twice. Then it gives up, shows "The server didn't answer", and refreshes.
- Results that don't match the pending requestId are ignored. Older snapshot revisions are ignored.
- On failure: shows the message from `Config.Messages`, unlocks the cards and fires RequestLobby to refresh.
- On OK: shows the LifeHud, fades the lobby out, and points the camera at the character.

## Colors

Copied from the ChatGPT mockup (plain dark grey, green Found, grey Join). The gold/ink art direction in `Village-Selection.md` hasn't been applied.
