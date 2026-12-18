# Testing plan

The private service passes local TypeScript, build, unit-test, and HTTP/MCP smoke checks in the current workspace. Before submission, validate the public package schema and ZIP contents, connect the production MCP service in ChatGPT, scan tools, and run review prompts against expected behavior. Verify tool descriptions, schemas, annotations, text fallback, CSP, and UI rendering.

Manual host checks should cover desktop and mobile, light and dark themes, UI rendering and interaction, text-only fallback, explicit redraw, and error states. Test Claude separately before making any compatibility claim.

MCP Inspector, ChatGPT desktop/mobile UI, Claude compatibility, and production availability have not been verified.
