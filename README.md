# safariplan

Africa safari content and public itineraries: destinations, plans and public pricing. safariplan is a local forwarding client for the hosted MCP service at concierge.iconic-expeditions.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search_content`** — Search Iconic Expeditions content across itineraries, activities, destinations, and posts. Required: `type`.
- **`search_wp_content`** — Alias of search_content, kept for backwards compatibility. Required: `type`.
- **`get_content`** — Fetch a single content item by type and id, walking the content chain (WordPress -> cache). Required: `type`, `id`.
- **`get_wp_content`** — Alias of get_content, kept for backwards compatibility. Required: `type`, `id`.
- **`list_destinations`** — List destinations from the database, optionally filtered by region or category.
- **`get_destination`** — Get full details for a single destination by slug or id. Required: `identifier`.
- **`get_itinerary`** — Get a full itinerary with all days and activities, sorted by day number and time slot. Required: `itinerary_id`.
- **`get_itinerary_dossier`** — Read an itinerary's planning dossier: its legs, month-by-month seasonality, cost model, booking order, field notes and open choices. Required: `itinerary_id`.
- **`price_itinerary`** — Price an itinerary's cost model against a selection: a comfort tier, any per-line choices, a trip length and a traveller count. Required: `itinerary_id`.
- **`get_pricing`** — List the paid concierge service tiers and their prices: itinerary verification, verification + full booking, and full guided service.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/safariplan mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "safariplan": {
      "command": "npx",
      "args": ["-y", "@reneturcios/safariplan", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/safariplan
docker run --rm ghcr.io/cloudcorprecords/safariplan search_content '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
safariplan search_content '{"type":"itinerary"}'
safariplan search_wp_content '{"type":"itinerary"}'
safariplan --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://concierge.iconic-expeditions.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so safariplan sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `safariplan error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 10 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
