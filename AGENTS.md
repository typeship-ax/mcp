# Typeship: agent guide

Instructions for coding agents that call the Typeship API through this MCP server (API version 1.0.0, package version 0.27.0).

Resolve an OpenAPI or GraphQL Spec and keep every selected CLI, MCP,
and SDK Target current.

Every operation outside Packages requires a bearer credential: an organization
API key from the console, or an OAuth access token carrying the operation's
read, generate, or write capability and the organization selected during
consent. OAuth grants cannot switch organizations after consent. A browser
session is not a credential for this API. The exceptions are Packages:
createPackage works anonymously with the free plan's limits, and the
token it returns reads that one Package.

Examples use Parcel, a fictional delivery service. Replace its domains,
repository names, and resource identifiers with your own. The hosted
petstore Spec is a runnable sample.

## Before writing code
- `api.md` is the tool and schema reference; `api.json` is the machine-readable contract: every operation's inputs, outputs, errors, `safety` (`read`, `write`, or `destructive`), and an example. Look up exact names there instead of guessing.
- `README.md` covers installation and setup.
- Zero runtime dependencies; the program runs on Node.js 22+ and platform `fetch`.

## Authentication
- Bearer token: set the `TYPESHIP_TOKEN` environment variable.

## MCP server
- `README.md` shows how to connect an MCP client. The server supports MCP `2025-11-25` and `2026-07-28` and picks the version automatically; clients need no protocol flags.
- Clients start the server with `npx -y --package @typeship-ax/mcp typeship-mcp`. Set the auth environment variables in the client's configuration; `--read-only` removes write tools.
- Find an operation with `typeship_api_search` and read its arguments, an example and its safety with `typeship_api_details`. Then pass its name and `arguments` to `typeship_api_read` if it only reads data, or to `typeship_api_write` if it changes data. `typeship_api_read` refuses an operation that changes data. Destructive operations, and those marked `confirmation_required` in `api.json`, return `CONFIRMATION_REQUIRED` until repeated with `confirm: true`. Operation names are not directly callable tools in this mode.
- Tool arguments are checked against the schema before any request (unknown or mistyped arguments are one `isError` result with per-argument issues); pass `fields` (dotted paths) to keep only the result keys you need; errors carry `category` and `next_steps`, plus `code` when the API sent its own error code.

## Safety
- Read credentials from the environment or a secret store. Never hard-code them, print them, or put them in URLs or command arguments.
- Check an operation's `safety` and `confirmation_required` in `api.json` before calling it. Confirm with the user before running a `write` or `destructive` operation they did not ask for.
- For exploration or reporting, run the MCP server with `--read-only` so no tool can write.
- Keep results small: select only the fields you need with `fields` (MCP).

## Documentation
- The reference for this exact package: `api.md` (offline, always current with the code).
- Conceptual guides live on the docs site, and `https://typeship.dev/docs/llms.txt` lists its pages. For questions about how the API's concepts fit together (flows, ordering, environments), search the guides with the MCP `typeship_api_search` tool, then read only the pages you need. Relative links in the spec resolve against `https://typeship.dev/docs`.
