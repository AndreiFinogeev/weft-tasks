# Screenshots for directory listings

Weft's in-chat cards (MCP Apps), rendered by the real card HTML inside an MCP
Apps host bridge in headless Chromium, with English demo data for a solo
founder. Each file names the prompt that brings the card up in a chat.

| File | What it shows | Prompt |
|---|---|---|
| `1-my-work-light.png` | The My work card: one overdue task, two finished items waiting for review (one with the step that accepting approves), a question with two options, the next task, Open board and Refresh | "What's on my plate in Weft today?" |
| `2-my-work-accepted-light.png` | The same card after pressing Accept on "Draft the launch post": the row reads Accepted and the card has refreshed | "What's on my plate in Weft today?", then Accept on "Draft the launch post" |
| `3-board-inline-light.png` | The board card inline: every column with its count and the first tasks, overdue and due-soon chips, Open full board | "Show my Weft board." |
| `4-board-full-screen-light.png` | The board full screen: all columns and tasks with priority, due date, project and AI-state chips; Move → and ← Back on each task | "Show my Weft board.", then Open full board |
| `5-my-work-dark.png` | The My work card in dark mode | "What's on my plate in Weft today?" |

## Regenerating

From the monorepo root (Chromium from Playwright's cache):

```bash
export CHROMIUM_PATH=~/.cache/ms-playwright/chromium-1255/chrome-linux64/chrome
pnpm --filter @weft/mcp-apps smoke /tmp/weft-shots        # my-work-*.png
pnpm --filter @weft/mcp-apps smoke:board /tmp/weft-shots  # board-*.png
```

The files here are `my-work-light-720.png`, `my-work-actions-accepted-light-720.png`,
`board-inline-light.png`, `board-full-light-1440.png` (bottom whitespace cropped,
scaled to 1920 px) and `my-work-dark-720.png`, reduced to a 256-colour palette.
The demo data lives in `packages/mcp-apps/scripts/smoke.mjs` and `smoke-board.mjs`.
