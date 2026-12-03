# Clubarr Rust

Experimental third generation of Clubarr, built independently of Clubarr Next.

## Architecture

- Official Laravel Rust (beta), Axum and Tokio
- Vue 3, TypeScript, Inertia and Vite
- SQLite by default; PostgreSQL compatibility evaluated later
- Single self-hosted Docker container, persistent `/config`, amd64 and arm64 targets
- Modular media-server drivers and integration adapters
- Durable workflows with idempotent external operations

## Development roadmap

1. Bootstrap the official Laravel Rust Vue starter, pin dependencies, and establish CI.
2. Implement secure first-run setup, authentication, roles, sessions and 2FA.
3. Build member and admin workspaces.
4. Implement media-server drivers, invitations and access lifecycle.
5. Add durable workflows, audit logging, notifications and integrations.
6. Add migration tooling from Clubarr Next and validate Docker deployment.

## Engineering requirements

Keep credentials encrypted and redacted. Authorize every mutation on the server. Test invitation redemption, expiration, retries and restart recovery. Use separate config storage from Clubarr Next. Never treat external API operations as exactly-once without reconciliation.

## Bootstrap

The official framework is documented at https://laravel.com/blog/introducing-laravel-for-rust. Generate the starter in a separate directory using `laravel new clubarr-rust --rust` and select Vue if offered. Review the generated files before importing them into this repository.

## Status

Architecture planning only. No runnable application or Docker image yet.
