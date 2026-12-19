---
name: mcp-builder
description: Design and build high-quality MCP (Model Context Protocol) servers that let LLMs use external services through well-designed tools. Use when creating a custom connector/MCP server, wrapping an API for agent use, or evaluating an existing MCP server's tool design.
---

# MCP 伺服器開發

Source: anthropics/skills mcp-builder (Apache-2.0, 209,537 stars, updated 2026-12-19; checked 2026-12-19). Learned as a self-written method summary after safety scan; upstream npx codemod/inspector commands were NOT executed — only the method below.

## When to Use
Building an MCP server to integrate an external API/service (Python FastMCP or Node/TypeScript SDK), or judging whether an existing server's tools are well designed. Quality is measured by how well it lets an LLM accomplish real tasks, not by endpoint count alone.

## Phase 1 — Research and Plan
- **Coverage vs workflow tools:** comprehensive API coverage gives agents composability; specialized workflow tools are convenient for known tasks. When uncertain, prioritize coverage.
- **Naming:** clear, descriptive, consistently prefixed, action-oriented tool names (e.g. `github_create_issue`) so agents discover the right tool fast.
- **Context management:** concise descriptions, filter/pagination parameters, focused return data — tool results are context budget.
- **Actionable errors:** error messages suggest the fix and next step, not just the failure.
- **Docs first:** read the MCP specification (transport, tool/resource/prompt definitions) and the chosen SDK's current docs before coding; check SDK major version — v1/v2 samples do not mix. Recommended: TypeScript for SDK quality/typing, streamable HTTP (stateless JSON) for remote, stdio for local; Python/FastMCP when the service ecosystem is Python.
- **Plan tools from the API:** list endpoints, auth requirements, data models; implement most-common operations first.

## Phase 2 — Implement
- Shared infrastructure first: API client with auth, error helpers, response formatting, pagination.
- Per tool: input schema with constraints, descriptions, and examples (Zod/Pydantic); output schema + structured content where supported; concise description with parameter and return documentation.
- Annotate honestly: readOnlyHint, destructiveHint, idempotentHint, openWorldHint — clients and approval flows depend on these.
- Async I/O, actionable error handling, pagination support, return both text and structured data.

## Phase 3 — Review and Test
No duplicated code, consistent error handling, full type coverage, clear descriptions. Build/compile clean, run the server's self-check, and exercise tools through an inspector or test client before declaring done. Verify read tools are truly read-only and destructive tools say so.

## Phase 4 — Evaluate
Create ~10 evaluation questions that are independent, read-only, complex (multiple tool calls), realistic, verifiable with a single clear answer, and stable over time. Solve each yourself to verify the answer. If the LLM cannot complete them with the tools provided, the tool design — not the model — is the first suspect.

## Safety Notes
Credentials come from the environment/secure store, never hardcoded or requested in chat; scope tool permissions to least privilege; validate every tool argument as untrusted input; destructive or money-moving tools require explicit confirmation design, not just a hint flag.

## Verification
Server builds and starts; each tool has schema, description, honest annotations; errors are actionable; pagination works; evaluation questions pass with read-only operations; no secrets in code or logs.
