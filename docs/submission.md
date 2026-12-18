# Submission requirements and package format

This document records the current official requirements for a remote MCP plugin. It is an architecture and submission plan, not a claim that the plugin is ready. Recheck the live docs and dashboard before final upload because allowed fields and requirements can change.

## Portable package schemas

Use the portable Agent Plugins format, not a legacy OpenAI plugin manifest or Codex-only `.mcp.json`:

- Root `plugin.json`: `$schema` is `https://agent-plugins.org/schemas/1.0.0/plugin.schema.json`.
- Root `mcp.json`: `$schema` is `https://agent-plugins.org/schemas/1.0.0/mcp.schema.json`.
- Portable package paths: `plugin.json`, `mcp.json`, optional `skills/`, and `assets/` at package root.
- Keep portable identity at the root of `plugin.json` (`name`, `version`, `description`). Put OpenAI listing metadata in `extensions.com.openai.interface`; review metadata in `extensions.com.openai.review`; publication metadata in `extensions.com.openai.publication`.
- Declare exactly one hosted MCP server in `mcp.json` for this plugin. Use a named key under `mcpServers`, `type: "streamable-http"`, `url: "https://mcp.arcanarealm.com/mcp"`, and `extensions.com.openai.auth.type: "none"`.

The resulting MCP configuration has this shape:

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/mcp.schema.json",
  "mcpServers": {
    "arcanarealm": {
      "type": "streamable-http",
      "url": "https://mcp.arcanarealm.com/mcp",
      "extensions": {
        "com.openai": {
          "auth": { "type": "none" }
        }
      }
    }
  }
}
```

The root `plugin.json` shape is:

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/plugin.schema.json",
  "name": "arcanarealm",
  "version": "1.0.0",
  "description": "Tarot readings and card meanings for symbolic reflection.",
  "extensions": {
    "com.openai": {
      "interface": {
        "displayName": "ArcanaRealm",
        "shortDescription": "Tarot for reflection",
        "longDescription": "Draft listing copy to be finalized after the service and privacy disclosures are ready.",
        "developerName": "DECIDE_VERIFIED_PUBLISHER",
        "category": "Entertainment",
        "capabilities": ["Draw tarot cards", "Explore card meanings"],
        "websiteURL": "https://arcanarealm.com/",
        "supportURL": "https://arcanarealm.com/contact/",
        "privacyPolicyURL": "https://arcanarealm.com/privacy/",
        "termsOfServiceURL": "https://arcanarealm.com/terms/",
        "defaultPrompt": [
          "Draw one tarot card for reflection.",
          "Give me a three-card past, present, and future spread."
        ]
      },
      "review": {
        "commerce": false,
        "commerce_description": "ArcanaRealm does not sell products or process payments.",
        "test_cases": {
          "positive": [],
          "negative": []
        }
      },
      "publication": {
        "release_notes": "Initial release."
      }
    }
  }
}
```

This is a schema map/example, not a validated final manifest. Replace the publisher placeholder only after the owner chooses and verifies an identity. Replace the draft long description with accurate, completed-product copy. The current review process requires exactly five positive and three negative test cases for a remote MCP plugin; the empty arrays above are deliberately incomplete and must not be submitted. Add the reviewer-accessible demo recording URL in `extensions.com.openai.review.demo_recording_url` when a complete recording exists. Keep lifecycle hooks and `apps` references out of a public submission package.

## Field requirements

| Field | Requirement |
| --- | --- |
| `name` | Required stable package ID; use `arcanarealm` |
| `version` | Use semantic versioning; start at `1.0.0` |
| `description` | Root package summary; keep accurate |
| `interface.displayName` | Required; max 30 characters |
| `interface.shortDescription` | Required; max 30 characters |
| `interface.longDescription` | Required; max 4,000 characters |
| `interface.developerName` | Required; max 80 characters and must match verified developer identity |
| `interface.category` | Required. Supported values: `Productivity`, `Creativity`, `Developer Tools`, `Business & Operations`, `Data & Analytics`, `Communication`, `Education & Research`, `Security`, `Finance`, `Healthcare`, `Travel`, `Entertainment`, `Other`. Use `Entertainment`. |
| `interface.websiteURL` | Required for MCP review; HTTPS |
| `interface.supportURL` | Required for MCP review; HTTPS |
| `interface.privacyPolicyURL` | Required for MCP review; HTTPS |
| `interface.termsOfServiceURL` | Required for MCP review; HTTPS |
| `interface.defaultPrompt` | Optional; up to 3 unique one-line prompts, max 128 characters each |
| `interface.capabilities` | Optional for Agent Plugins; max 20 values and 120 characters per value |
| `mcpServers.<name>.type` | `streamable-http` |
| `mcpServers.<name>.url` | Public production HTTPS endpoint, not local or test |
| `mcpServers.<name>.extensions.com.openai.auth.type` | `none` for the unauthenticated service |

Category is a supported enum, not a free-form label. Current docs and validator list `Entertainment`; this is the selected category for ArcanaRealm.

## Review and publication metadata

For a remote MCP submission, provide:

- Exactly five positive test cases and exactly three negative test cases in `extensions.com.openai.review.test_cases` (or the equivalent dashboard form). Positive cases should cover all five tools, useful UI/fallback behavior, and meaningful errors. Negative cases should test unsupported or invalid requests without asking the server to perform unsupported actions.
- A reviewer-accessible `demo_recording_url` showing the main user flows and tools across supported platforms.
- `commerce: false` and a brief accurate `commerce_description`.
- `publication.release_notes` for the initial release.
- Public website, support, privacy, and terms URLs.
- Production MCP URL and `auth.type: "none"` in the package; complete the dashboard domain-verification challenge at `/.well-known/openai-apps-challenge` on the MCP host or eligible parent host.
- A successful current tool scan. Every tool must publish explicit `readOnlyHint`, `openWorldHint`, and `destructiveHint` values. Include accurate submission justifications for each; all five planned ArcanaRealm tools are read-only, non-destructive, and do not access the open world.
- Verified publisher identity, required policy attestations, valid logo/icon assets, listing copy, and three or fewer starter prompts.

OpenAI-specific settings are nested under `plugin.json` → `extensions.com.openai`. For portable Agent Plugins, OpenAI uses that object instead of merging it with `.codex-plugin/plugin.json`. Listing metadata belongs in `interface`; review test cases and demo recording belong in `review`; release notes and country targeting belong in `publication`.

## Publisher identity

The Git author identity does not set the publisher identity in the public directory. The directory uses the verified OpenAI developer identity selected in the portal:

- To publish as **Indie Web Studio**, complete business verification for that business and select it as the publisher.
- To publish as an individual, complete individual verification; the directory shows the individual's verified name.

Do not set `developerName` to Indie Web Studio until business verification is complete. The owner must choose which directory identity to use before submission.

## Confirmed URLs and remaining checks

The website footer links to About, Privacy, Terms, and Contact; the public contact page is `https://arcanarealm.com/contact/`. Privacy and terms link destinations resolve by site navigation to `https://arcanarealm.com/privacy/` and `https://arcanarealm.com/terms/`. The web reader could not retrieve the privacy and terms page bodies, so their live reachability and contents are not yet verified.

The privacy policy must describe this plugin's actual server-side behavior, including tool inputs (date/timezone, card filters and identifiers), any IP/security metadata processed at Cloudflare/Nginx, recipients/processors, purposes, retention, and user controls. The site currently describes readings as running entirely in the browser and questions/cards not being sent to it; revise or supplement that disclosure before launching a server-backed plugin if required.

Before final upload, recheck all fields in the current submission portal. The portal may add validation beyond ZIP upload. A ZIP validation pass is not equivalent to review approval or publication.
