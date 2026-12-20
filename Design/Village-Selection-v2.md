# Choose your village — UI v2

Main menu → Play → Choose your village → Enter the world

![Minimal village picker](Village-Selection-v2.png)

## Claude implementation brief

Replace the earlier visual direction. Keep the existing five-slot rules and server messages in CLAUDE.md. Build only this screen. Back returns to the main menu without claiming a slot.

Use one reusable Roblox card with two layouts. All five cards stay in slot order. Example names and member counts come from the server in the live game.

| Element | Occupied | Empty |
|---|---|---|
| Title | Village name | New village |
| Subtitle | Clan Head: Ren | Unclaimed |
| Center | Current Clan Head’s in-game character | Small plus sign |
| Detail | 8 members | Clan Head |
| Button | Join · Age 0 | Found · Age 25 |

## Character preview

The gray squares in the concept reserve space for actual characters. Render the current Clan Head’s full in-game appearance, including their outfit, hair and visible accessories. Never use generated artwork, a stock avatar or the joining player’s profile picture.

Use a [Roblox ViewportFrame](https://create.roblox.com/docs/ui/viewport-frames) with a static camera and a display-only copy of the head’s character. Frame the whole figure facing forward with a little padding. If the character is unavailable locally, rebuild the preview from the same appearance data the game uses. Leave it blank while loading. Keep the join action available when only the preview fails.

Refresh on changes to the head or outfit. Discard outdated results and release old previews when the screen closes. An empty slot needs no character model.

## Layout

- Solid charcoal background #202124, cards #303236, primary white text and secondary #CCCCCC. Use Builder Sans. No scenery, crests, decorative borders, gradients or footer.
- Center the title above five equally sized cards. Keep Back in the upper left inside the safe area. At 1672 × 940, use roughly 38 px outside margins, 12 px gaps and 540 px card height. Align buttons at the bottom.
- Use light gray for Join and soft mint for Found, both with dark text. Give each card one activation target. Keep the age visible.
- On narrow screens use a scrolling list with a compact character preview on the left. Keep buttons at least 48 px high. A swipe or gamepad focus must never submit a choice.

## Behavior to verify

1. Show five neutral loading cards until the server responds. Never treat missing data as an empty slot.
2. On activation, lock duplicate input and show Joining… or Founding… until the server responds. If the slot changed, refresh and let the player choose again.
3. Joining spawns a child aged 0 directly on top of the selected head. Founding creates a 25-year-old head who can place the Barrier.
4. Test five empty slots, five occupied slots and a mixed lobby. Change one head’s outfit and confirm only that preview updates. Test two players claiming the same slot and verify the losing player stays in the picker.
