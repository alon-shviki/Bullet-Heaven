# Architecture

## State machine
`GameState` is a **private enum inside Game.razor** (~line 325):
`MainMenu | Playing | PausedLevelUp | GameOver | Codex | Leaderboard`

- The RAF tick still fires in every state but skips entity updates unless `Playing`.
- Level-up sets `PausedLevelUp`; picking an upgrade returns to `Playing`.

## UI conventions
- Menus/overlays are Blazor HTML positioned over the canvas — never drawn on canvas.
- UI state changes go through `_state = GameState.X; StateHasChanged();`.
- Gameplay HUD (health bar, score, FPS) is drawn on canvas in `Game.Render.cs`.

## Client↔Portal
- Client calls `/api/scores` and `/api/leaderboard` with `HttpClient`; BH's nginx proxies them to the portal auth server (see `.claude/rules/backend.md`).
- JWT arrives from the portal via URL hash (`#portal_token=…`), stored in `localStorage` via JS interop; attached as `Authorization: Bearer` header.
