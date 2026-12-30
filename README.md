# Sutra

Shared Pi Durable and Codex harnesses and Nexus Gateway for Agneya and Dhoota.

Use Node 24, pnpm 12.23.0, Python 3.14 and uv. From the root run
`pnpm install --frozen-lockfile`, `pnpm typecheck` and
`uv sync --locked --package nexus-gateway`.
[LiteGateway](nexus-gateway/litegateway/README.md) has its own environment and lockfile.
See the [harness guide](harness/README.md) for tests and provider settings.
Keep credentials and sessions local to each deployment.
