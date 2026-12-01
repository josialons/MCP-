# MCP-SuperAssistant 0.7.3 — Auto Submit safety patch

Branch: audit/mcp-superassistant-0.7.3
Base: main
Reference extension: SuperAssistant_0.7.3_AUTOMATION_FIX_v5(3).zip (manifest version 0.7.3)

## Patch
- input-chips.ts: flushBeforeSubmit now returns an explicit boolean. Empty chip queue succeeds; adapter mismatch, unconfirmed insertion, or insertion exception returns false and restores queued chips.
- chatgpt.adapter.ts: submitForm aborts when pending chips were not confirmed inserted. It selects a visible, enabled native ChatGPT send button and clicks that button. It does not synthesize Enter.

## Checks performed
- Original extension ZIP CRC: passed; manifest version 0.7.3.
- Source ZIP CRC: passed.
- TypeScript transpile/syntax diagnostics on chatgpt.adapter.ts, input-chips.ts, automation.service.ts: 0 diagnostics.
- Python intermediary syntax compilation: passed.
- remove_output_schema recursive filtering: passed.
- SSE frame preservation and outputSchema filtering: passed.

## Not yet proven
- Full pnpm build/type-check not run: dependencies/node_modules are absent in the execution environment.
- No authenticated live ChatGPT browser session is available here, so real Chrome DOM submission and end-to-end MCP integration are not verified.
- The supplied intermediary's GET endpoint emits local heartbeat SSE rather than proxying upstream server-initiated events. It must not be described as a fully bidirectional SSE relay without a separate integration test.

This is a source patch candidate, not a 100/100 release certification. Keep main unchanged pending full build and live integration tests.
