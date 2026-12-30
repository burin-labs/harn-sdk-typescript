# harn-sdk-typescript

TypeScript SDK for the Harn Agents API.

Generate strict clients and native handlers from Harn's validated tool contracts
with the [typed bindings guide](docs/CODEGEN.md).

The package name is `@burin-labs/harn`. This repo vendors the OpenAPI 3.1
contract and generated TypeScript protocol client from Harn v0.10.116.

## Install

`@burin-labs/harn` is not published on npm yet. Use a local checkout for SDK
development:

```sh
git clone https://github.com/burin-labs/harn-sdk-typescript.git
cd harn-sdk-typescript
pnpm install --frozen-lockfile
```

The [publishing guide](docs/PUBLISHING.md) covers the first public npm release,
and [CONTRIBUTING.md](CONTRIBUTING.md) covers setup, the checks to run, and
which files are generated.

## Quickstart

```ts
import { HarnClient, textPart } from "@burin-labs/harn";

const client = new HarnClient({
  baseUrl: "http://localhost:8080",
  apiKey: process.env.HARN_API_KEY,
});

const task = await client.submitTask({
  session_id: "session_123",
  input: {
    role: "user",
    parts: [textPart("Summarize the release blockers.")],
  },
});

for await (const event of client.streamTaskEvents(task.id)) {
  console.log(event.event, event.payload);
}
```

## Store caller-supplied assistant messages

Use the existing message resource endpoint to archive caller-supplied text:

```ts
const message = await client.appendSessionMessage("session_123", {
  message: {
    role: "assistant",
    parts: [textPart("[Caller-supplied report]\n4 tests passed, according to an imported report.")],
    metadata: {
      assistant_origin: { kind: "caller_supplied", source: "imported test report" },
    },
  },
});
```

The existing request type uses the server's default store-only behavior
(`run: false`). The client preserves the role, part order, and open metadata.
The source label is a caller assertion; it does not prove test execution,
model authorship, or authorization.

Storing a message resource does not adopt it into the runtime actor's model
history, start a task, or establish assistant prefill support. The standalone
API's message resources are process-local; do not rely on them surviving a
restart. Runtime history import and provider continuation need their own
supported interfaces. Use user-role task input as in the quickstart to request
execution. Servers can reject assistant-role execution or steering; the SDK
returns that error without rewriting the role or retrying as user input.

## Add Harn to an existing app

The generated protocol client exposes all 85 operations from Harn v0.10.116.
Import only the operation and response types needed by one route:

```ts
import {
  createHarnProtocolClient,
} from "@burin-labs/harn";
import { getProviderCatalog } from "@burin-labs/harn/protocol";

const harn = createHarnProtocolClient({
  baseUrl: process.env.HARN_BASE_URL,
  accessToken: process.env.HARN_ACCESS_TOKEN,
});

app.get("/models", async (_request, response) => {
  const result = await getProviderCatalog({
    client: harn,
  });
  response.status(result.response?.status ?? 200).json(result.data ?? result.error);
});
```

See [`examples/express-provider-catalog.ts`](examples/express-provider-catalog.ts)
for a runnable Express app. It is executed by the test suite with an injected
transport, so it does not need credentials or a live Harn server.

## What is included

- Typed resource aliases generated from `spec/openapi.yaml`.
- Release-generated functions and host-language types for all 85 protocol
  operations under `@burin-labs/harn/protocol`.
- Compatibility `HarnClient` wrappers for the original 72-operation surface.
- Local Harn runtime discovery helpers for health, version, capabilities, and
  local control-plane tools.
- Workspace UTF-8 file read/write helpers.
- API key, bearer token, browser OIDC, and OAuth2 device-flow auth helpers.
- SSE parsing for browser and Node `fetch` streams.
- WebSocket URL/connection helpers for task event streams.
- Polling and webhook helpers for approval-required task states, including
  outbound webhook signature verification.
- Session truncation and local permission-request response helpers.
- Tool definition helpers for agent-side handler code.
- Examples in `examples/` for quickstart, streaming, device auth, approvals,
  tool handling, and webhook receive.

## Authentication safety defaults

As of the 2026-05-23 security sweep:

- The bearer token is **host-pinned** to `baseUrl`. If a request URL ends up at
  a different host (for example because you passed an absolute URL or the
  custom `auth` provider received a redirected URL), the `Authorization` header
  is not attached. This prevents accidental cross-host bearer leaks.
- `baseUrl` must use `https://`. `http://` is allowed only for `localhost` /
  `127.0.0.1` for local development; any other plain-`http://` URL throws at
  construction.
- A `console.warn` fires when you override `baseUrl` while a token or `auth`
  provider is configured — bearer tokens issued for one host should not be
  reused against another by accident.
- `apiKey` and `apiKeyAuth` are deprecated aliases of `accessToken` /
  `bearerTokenAuth` (the Harn API has a single bearer scheme). They will
  continue to work; new code should prefer the explicit names.

## Webhooks

`parseApprovalWebhook` verifies outbound webhook deliveries from a Harn server
that signs them. Pass the endpoint signing secret, `X-Harn-Signature`, and an optional replay
tolerance:

```ts
const webhook = await parseApprovalWebhook(rawBody, {
  secret: process.env.HARN_WEBHOOK_SECRET,
  signature: request.headers.get("x-harn-signature"),
  toleranceSeconds: 300,
});
```

Signatures cover the timestamp and raw request body. Pass the exact body bytes
received from your HTTP framework, before JSON parsing.

## Development

```sh
pnpm install --frozen-lockfile
pnpm check:protocol
pnpm generate:types
pnpm typecheck
pnpm check:examples
pnpm check:tests
pnpm test
pnpm build
pnpm check:built-package
pnpm pack:dry-run
```

The release-generated protocol client lives in `src/generated/protocol/`.
Do not hand-edit it. Its manifest and operation coverage are checked by
`pnpm check:protocol`; see
[`docs/PROTOCOL_GENERATION.md`](docs/PROTOCOL_GENERATION.md). The compatibility
types in `src/generated/openapi.ts` are regenerated from the same pinned spec.

## Publishing

Release and npm setup instructions live in
[`docs/PUBLISHING.md`](docs/PUBLISHING.md).

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or
[MIT license](LICENSE-MIT), at your option.
