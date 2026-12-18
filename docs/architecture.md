# ArcanaRealm plugin architecture

## Purpose and scope

The public repository packages ArcanaRealm for directory distribution. A separately maintained private repository hosts the tarot engine, approved card data, MCP tools, and optional MCP Apps UI. The integration boundary is HTTPS MCP at `https://mcp.arcanarealm.com/mcp`; there are no shared local dependencies, submodules, symlinks, or cross-repository imports.

## Public package and exact format

Use the portable Agent Plugins format. Root `plugin.json` declares `https://agent-plugins.org/schemas/1.0.0/plugin.schema.json`; root `mcp.json` declares `https://agent-plugins.org/schemas/1.0.0/mcp.schema.json`. Do not use the Codex compatibility `.mcp.json` format. Public listing metadata belongs under `plugin.json` → `extensions.com.openai.interface`. The remote service is declared in `mcp.json` under one named `mcpServers` entry with `type: "streamable-http"`, the stable production HTTPS URL, and `extensions.com.openai.auth.type: "none"`.

Portable identity at the `plugin.json` root: `name`, `version`, `description`; schema-optional fields such as `author` and `repository` are included only when verified. The listing interface fields are:

| Field | Submission rule |
| --- | --- |
| `displayName` | Required, max 30 characters |
| `shortDescription` | Required, max 30 characters |
| `longDescription` | Required, max 4,000 characters |
| `developerName` | Required, max 80 characters; must match verified developer identity |
| `category` | Required supported category |
| `websiteURL`, `supportURL`, `privacyPolicyURL`, `termsOfServiceURL` | Required for remote MCP review; HTTPS |
| `defaultPrompt` | Optional, up to 3 prompts, max 128 characters each |
| `capabilities` | Optional in portable Agent Plugins format |
| logo/icon and light/dark colors | Optional metadata, but submitted assets must pass directory checks |

The supported category is **Entertainment**. It appears in the current submission validator's accepted category set and matches tarot reflection. This is now a selected category rather than an unresolved field.

Proposed listing values (developer identity remains to be chosen):

- Display name: `ArcanaRealm`
- Short description: `Tarot for reflection`
- Category: `Entertainment`
- Website: `https://arcanarealm.com/`
- Support: `https://arcanarealm.com/contact/`
- Privacy: `https://arcanarealm.com/privacy/` (linked by the website; page content and reachability still need verification)
- Terms: `https://arcanarealm.com/terms/` (linked by the website; page content and reachability still need verification)

If the directory publisher is **Indie Web Studio**, OpenAI business verification is required. Individual verification publishes the individual's name. The owner must choose which identity to verify before submission; do not write an unverified publisher identity into the final listing.

Keep the initial package free of lifecycle hooks and app references: current public-submission guidance excludes ZIP packages containing those. Include a skill only if it adds useful tarot workflow guidance and passes current directory requirements. A reproducible ZIP must exclude Git metadata, development-only scripts, temporary files, private information, and all private server files.

## Review package requirements

For remote MCP review, include the MCP server URL/auth settings in the ZIP and provide the listing URLs and tool information through the metadata/portal workflow. The current review requirements include:

- Verified developer or business identity and required policy attestations.
- Public production HTTPS MCP endpoint, domain verification, and successful current tool scan.
- Exactly five positive test cases and three negative test cases, release notes, and reviewer-accessible demo recording.
- Explicit `readOnlyHint`, `openWorldHint`, and `destructiveHint` values for every tool, with justifications matching actual behavior.
- Support, privacy policy, and terms pages reachable over HTTPS.

The schema locations for listing metadata and review/publication material are `extensions.com.openai.interface`, `extensions.com.openai.review`, and `extensions.com.openai.publication`. The exact review fields and imported test-case structure are documented in `docs/submission.md`.

## Private service boundary

The MCP service is stateless and unauthenticated for the initial product. It owns the tarot engine and owner-approved data/assets. It exposes five read-only capabilities: `get_daily_card`, `draw_single_card`, `draw_three_cards`, `get_card_meaning`, and `list_tarot_cards`. Responses include structured content and a readable text fallback. Personal questions and conversation history are not sent to the server.

The backend selects cards using secure unbiased randomness, avoids duplicates within a spread, and calculates shared daily cards. The UI may reveal or inspect a card already selected by the backend but never chooses or silently replaces a card.

## Technical direction

- Node.js LTS and strict TypeScript.
- Current stable official MCP TypeScript SDK v2; its current package names include `@modelcontextprotocol/server` and `@modelcontextprotocol/client`. Do not start from v1 examples using `@modelcontextprotocol/sdk` without checking migration/current docs.
- Streamable HTTP transport, Zod schemas compatible with selected SDK generation, and standard MCP Apps UI.
- Docker behind Nginx on the existing Hetzner VPS, intended public endpoint `https://mcp.arcanarealm.com/mcp`.
- No database, Redis, user tracking, analytics, or external AI API unless a demonstrated need changes this decision.

## Daily card date semantics

`date` is an optional calendar date in `YYYY-MM-DD`. If supplied, it alone identifies the shared daily card; `timezone` does not alter that date. `timezone` is an optional IANA timezone used only when `date` is omitted to determine today's local date. If both are omitted, use UTC. Reject invalid dates and timezone identifiers clearly.

## One shared UI resource

Use one HTML/UI bundle and one `ui://` resource referenced by applicable tools. The shared UI selects its view from tool identity and returned structured content (daily card, single reading, three-card spread, details, or explorer). It supports reveal, orientation, spread positions, meanings, filtering, and explicit redraw. Keep text-only tool results useful if a host does not render UI. Prefer standard MCP Apps APIs and verify each host independently; ChatGPT UI support does not establish Claude compatibility.

The website's public card pages reference image URLs under `https://arcanarealm.com/assets/cards/` (the Fool is `00-TheFool.webp`) and identify the deck as Rider–Waite–Smith. Owner-provided files were supplied in workspace `_temp/` and moved, without editing, into the private MCP repository; do not fetch web assets independently. The Fool WebP visually resembles the traditional Rider–Waite–Smith scan, but neither visual appearance nor the deck name establishes the exact source, restoration, or reuse rights. No rights statement was included in the manifest/readme. For the initial UI, prefer serving approved files from `mcp.arcanarealm.com` and declare only that exact origin in `_meta.ui.csp.resourceDomains`. If the UI instead loads images directly from the existing site, explicitly declare `https://arcanarealm.com` and verify the host review. Keep `connectDomains` empty unless the UI actually makes network requests.

## Cloudflare, Nginx, and request origin

- Set Nginx `real_ip_header CF-Connecting-IP` and `set_real_ip_from` only to Cloudflare's published IPv4/IPv6 ranges. Keep those ranges maintained. Restrict VPS firewall/origin ingress to Cloudflare ranges so clients cannot spoof `CF-Connecting-IP` by connecting directly. Rate-limit on normalized `$binary_remote_addr` after real-IP processing; never key all users by Cloudflare proxy addresses.
- For Streamable HTTP, reject a present `Origin` only when malformed or outside the explicit allowlist, with HTTP 403. Allow an absent Origin for server-to-server MCP requests. Independently validate Host against `mcp.arcanarealm.com`; emit CORS headers only for allowed browser origins when needed. This matches the MCP transport rule to reject an invalid supplied Origin while supporting clients that omit the header.
- The shared UI receives tool results and selects the corresponding view; it does not draw cards or silently replace a result.

## Privacy and responsible interpretation

Treat readings as symbolic reflection and entertainment, not validated prediction. Do not frame readings as instructions for medical, legal, financial, gambling, or investment choices, or make definitive claims about death, illness, or pregnancy. Minimize request data and logs. The website currently describes readings as browser-only and private; the plugin introduces server-side tool requests and may involve network/security metadata such as IP addresses. Its privacy policy must accurately disclose request data, logs, recipients, purposes, retention, and user controls before submission.

## Open owner decisions and inputs

- Choose the hosting VPS and confirm Cloudflare routing, firewall rules, and Nginx ownership. No VPS has been inspected or selected.
- Choose OpenAI publisher identity: Indie Web Studio business verification or individual verification/name.
- Owner-supplied card data/assets were moved from workspace `_temp/` into this private repository. The JSON set parses and contains a full deck; image provenance remains undocumented in the supplied files. Review rights before deploying or publishing images. Never place the deck or card files in the public repo.
- Verify exact privacy/terms page content and reachability, including whether server operational logs are covered.
- Confirm whether the public contact page suffices as the support URL and that its contact method is current.
- No MCP implementation, deployment, or host validation has taken place.
