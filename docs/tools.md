# ArcanaRealm MCP tool contract

This is the public-facing contract for the remote service. All tools are read-only and have no external side effects. They must return structured data and a concise text fallback. The server must not accept personal questions or conversation history.

## Shared card fields

Card outputs use stable `id` and `slug`, `name`, `number`, `arcana` (`major` or `minor`), `suit` (`cups`, `wands`, `swords`, `pentacles`, or null), `orientation` (`upright` or `reversed` where applicable), `keywords`, and a verified `image_url` when licensed image data is available. Meaning text is owned/approved ArcanaRealm material or another verified source. UI cards are selected by the backend.

## Tools

| Tool | Input | Result |
| --- | --- | --- |
| `get_daily_card` | None | One fresh upright card from the backend; the shared UI best-effort caches the first card per local day in that browser profile |
| `draw_single_card` | None | One secure-random upright card |
| `draw_three_cards` | `spread`: `three-card`, `past-present-future`, or `love-reading` | Three distinct upright cards in the selected spread's positions |
| `get_card_meaning` | `card_id`, `orientation` enum | Selected card's traditional symbolic meaning and keywords |
| `list_tarot_cards` | `arcana?`, `suit?`, `limit?`, `offset?` | Stable, filtered page of cards and pagination metadata |

### `get_daily_card`

Each call asks the backend for a fresh upright card. The UI stores the first result for the browser's local day when storage is available and reuses it in that browser profile. MCP provides no dependable user identity across devices, and the service does not collect one, so this is not cross-device persistence. A text-only host sees the card returned by the current call.

### `draw_three_cards`

Supported `spread` values and positions:

- `three-card`: Situation, Action, Outcome
- `past-present-future`: Past, Present, Future
- `love-reading`: You, Them, Connection

All three cards are distinct. These position labels are prompts for symbolic reflection, not factual predictions.

## Annotations

Every tool publishes `readOnlyHint: true`, `destructiveHint: false`, and `openWorldHint: false`. Each tool reads the local card library and returns a draw or lookup; it does not mutate data or contact outside services. Random draws are not idempotent; deterministic lookups are.

## Pending source-data alignment

Interactive draws are upright-only. Reversed meanings are available only as educational reference content in `get_card_meaning`.

## UI resource

All five tools reference one shared `ui://arcanarealm/tarot.html` resource. The HTML bundle chooses its view from returned structured content and only displays backend-selected cards. It does not silently redraw. A text response remains usable when a host does not render MCP Apps.
