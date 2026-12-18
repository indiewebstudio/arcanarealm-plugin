# ArcanaRealm plugin architecture

## Purpose and scope

The public repository packages ArcanaRealm for directory distribution. A separately maintained private repository hosts the tarot engine, card data, MCP tools, and optional MCP Apps UI. The integration boundary is HTTPS MCP at `https://mcp.arcanarealm.com/mcp`; there are no shared local dependencies, submodules, symlinks, or cross-repository imports.

## Public package

Use the portable Agent Plugins format with a root `plugin.json`; include a remote MCP configuration in the exact current format supported by the submission portal. Add OpenAI-specific listing metadata under `extensions.com.openai`. Keep the initial package free of hooks. Include a skill only if it adds useful tarot workflow guidance and passes current directory requirements.

The eventual package should contain validated metadata, branding assets whose rights are verified, example prompts, review cases, user installation information, and reproducible ZIP packaging. The submission ZIP must exclude Git metadata, development-only scripts, temporary files, private information, and all private server files.

## Private service boundary

The MCP service is stateless and unauthenticated for the initial product. It owns the tarot engine and approved tarot data. It exposes five read-only capabilities: `get_daily_card`, `draw_single_card`, `draw_three_cards`, `get_card_meaning`, and `list_tarot_cards`. Responses include structured content and a readable text fallback. Personal questions and conversation history are not sent to the server.

The backend selects cards using secure unbiased randomness, avoids duplicates within a spread, and calculates shared daily cards from the supplied local date and timezone. The UI may reveal or inspect a card already selected by the backend but never chooses or silently replaces a card.

## Technical direction

- Node.js LTS and strict TypeScript.
- Current stable official MCP TypeScript SDK. The official SDK repository now identifies v2 (`@modelcontextprotocol/server` and `@modelcontextprotocol/client`) as its stable line; avoid copying v1 examples that use `@modelcontextprotocol/sdk` without checking current docs.
- Streamable HTTP transport, Zod schemas compatible with the selected SDK generation, and standard MCP Apps UI.
- Docker deployment behind Nginx on the existing VPS, with the intended public endpoint `https://mcp.arcanarealm.com/mcp`.
- No database, Redis, authentication, user tracking, analytics, or external AI API unless a demonstrated requirement changes this decision.

## UI responsibilities

The UI is optional to the MCP tools and should improve visual interaction: daily card, single reading, three-card spread, card details, and card explorer. It should support reveal, orientation, spread positions, meanings, filtering, and explicit redraw. Keep text-only tool results useful if the host does not render UI. Prefer standard MCP Apps APIs and verify each host independently; ChatGPT UI support does not establish Claude compatibility.

## Privacy and safety

Treat readings as symbolic reflection and entertainment, not validated prediction. Do not frame readings as instructions for medical, legal, financial, gambling, or investment choices, or make definitive claims about death, illness, or pregnancy. Minimize request data and logs. Publish a privacy policy that accurately describes request handling, recipients, retention, and any operational metadata before submission.

## Known decisions and open items

- Plugin identity: `arcanarealm`; display name: `ArcanaRealm`; initial target version: `1.0.0`.
- Publisher identity: intended organization is Indie Web Studio, subject to completed OpenAI verification.
- Public repository: `https://github.com/indiewebstudio/arcanarealm-plugin`.
- Private repository URL and Git remote are not yet confirmed.
- Confirm exact current manifest and submission schema before creating package manifests.
- Confirm the current supported directory category in the submission UI; guidelines require a category matching the primary purpose but the reviewed page did not enumerate values.
- Confirm site privacy and terms URLs, content, and backend log disclosure.
- Confirm rights and provenance for card illustrations and card-meaning text before reuse.
- Obtain source access if the site’s existing card data/assets cannot be inspected and legally verified from public pages.
- Confirm OpenAI individual/business verification and project eligibility. Current review documentation says MCP submissions cannot use EU data residency and requires a publicly reachable production endpoint.
