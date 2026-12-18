# ArcanaRealm MCP tool contract

This is the public-facing contract for the remote service. All tools are read-only and have no external side effects. They must return structured data and a concise text fallback. The server must not accept personal questions or conversation history.

## Shared card fields

Card outputs use stable `id` and `slug`, `name`, `number`, `arcana` (`major` or `minor`), `suit` (`cups`, `wands`, `swords`, `pentacles`, or null), `orientation` (`upright` or `reversed` where applicable), `keywords`, and a verified `image_url` when licensed image data is available. Meaning text is owned/approved ArcanaRealm material or another verified source. UI cards are selected by the backend.

## Tools

| Tool | Input | Result |
| --- | --- | --- |
| `get_daily_card` | `date?: YYYY-MM-DD`, `timezone?: IANA timezone` | One card for a date/local-day; shared-vs-per-visitor behavior is pending owner decision |
| `draw_single_card` | Whether `include_reversed` remains is pending | One secure-random card; supplied data specifies upright-only interactive draws |
| `draw_three_cards` | `spread_type` enum; whether `include_reversed` remains is pending | Three distinct cards in named spread positions |
| `get_card_meaning` | `card_id`, `orientation` enum | Selected card's traditional symbolic meaning and keywords |
| `list_tarot_cards` | `arcana?`, `suit?`, `limit?`, `offset?` | Stable, filtered page of cards and pagination metadata |

### `get_daily_card`

The initial proposal is an optional calendar date `date` in `YYYY-MM-DD` plus an optional IANA timezone. If date is supplied, it identifies the card and timezone does not alter it; if date is omitted, timezone resolves today's local date (UTC by default). However, the supplied `daily-card.json` says `daily_per_visitor` and redraw on next local day. The final API and behavior must follow the owner's choice between the two contracts. Reject impossible dates and invalid timezone identifiers with a safe, specific error.

### `draw_three_cards`

The currently proposed `spread_type` values and positions:

- `past_present_future`: Past, Present, Future
- `situation_challenge_advice`: Situation, Challenge, Advice
- `mind_body_spirit`: Mind, Body, Spirit
- `option_a_option_b_reflection`: Option A, Option B, Reflection

All three cards are distinct. These position labels are prompts for symbolic reflection, not factual predictions. The supplied spread data uses Situation / Action / Outcome for its generic three-card spread; mapping that data to an initial offered spread is part of the pending contract decision.

## Annotations

Each tool must publish explicit MCP annotations. Planned values for every tool: `readOnlyHint: true`, `destructiveHint: false`, `openWorldHint: false`. Each is justified because the tool only reads the local, bundled card library and returns a draw or lookup; it does not mutate data, contact outside services, or make an irreversible change. `idempotentHint` should reflect the actual call: deterministic lookups are idempotent; random draws are not.

## Pending source-data alignment

The staged `data/README.md` specifies upright-only interactive readings and says reversed meanings are educational card-detail content. The initial plugin brief specified reversed draws. The staged daily spread specifies `daily_per_visitor`, while the initial brief specified one shared deterministic card. The owner is choosing which product contract to use; this document intentionally does not resolve that mismatch.

## UI resource

Applicable tools reference one shared `ui://arcanarealm/tarot.html` resource. The HTML bundle chooses the view from the calling tool/result, and only displays returned cards. Redraw calls a tool only after explicit user action. A text response remains usable when a host does not render MCP Apps.
