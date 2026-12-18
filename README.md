# ArcanaRealm

ArcanaRealm is a planned ChatGPT plugin for tarot readings and symbolic reflection. The distributable package will connect to the separately hosted ArcanaRealm MCP service at `https://mcp.arcanarealm.com/mcp`.

This repository is public and contains only plugin package files and public documentation. It must not contain the MCP implementation, tarot database, private configuration, credentials, or deployment secrets.

## Planned capabilities

- Daily card
- Single-card reading
- Three-card spreads
- Traditional card meanings
- Tarot card browsing

The experience is intended for reflection and entertainment. It does not provide factual predictions or professional medical, legal, or financial advice.

## Status

Architecture and submission requirements are being documented. The package is not installable or ready for submission yet.

## Repositories

- Public plugin package: <https://github.com/indiewebstudio/arcanarealm-plugin>
- Private MCP service: repository location to be confirmed

The repositories remain independent and communicate only through the public MCP protocol.

## Repository layout

- `plugin.json` and `mcp.json` will define the portable package and remote server connection.
- `assets/` will contain only approved public branding assets, never tarot data or card images.
- `skills/` is optional and will be added only if a useful, policy-compliant skill is justified.
- `docs/` records the architecture, tool contract, submission requirements, and testing plan.
- `scripts/` will contain package validation and ZIP generation helpers; those development scripts will be excluded from the submission ZIP.

Source card data and card images are staged outside both repositories in the workspace-level `_temp/` directory and, after review, belong only in the private MCP repository.
