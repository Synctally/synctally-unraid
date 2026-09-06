# Synctally for Unraid

This repository contains the Unraid Community Applications template, icon and validation files for Synctally Beta 6. The application download is served by Synctally's Cloudflare registry.

The Synctally application is proprietary and closed source. Its source code is not stored here. The MIT licence in this repository applies only to this repository's template, icon and documentation.

## Current package

- Version: `v0.2.0-beta.6`
- Platforms: `linux/amd64`, `linux/arm64`
- Web UI: port `8095`
- Support: [report a bug](https://synctally.eu/report-a-bug?platform=unraid)
- Product details: [synctally.eu](https://synctally.eu)

## What Synctally does

- Connects Plex, Jellyfin and mapped Seerr connections, using the evidence each source provides.
- Follows Seerr requests into later availability, viewing and device downloads.
- Separates confirmed transfers from later playback outcomes.
- Shows live sessions, stream quality, transcodes and server health.
- Supports one, selected or combined views across up to eight Plex profiles and eight Seerr connections.
- Builds newsletters, focused updates and per-recipient messages in Communications Studio.

The container runs non-root with a read-only root filesystem and dropped Linux capabilities. Optional Plex database and log mounts remain read-only. Synctally state is kept under `/data`.

App versions do not expire. Fresh public installations enable anonymous first-start reporting and daily release/version checks; installation association remains a separate opt-in. Existing saved privacy choices are preserved.

## Install or upgrade

Use the [website download guide](https://synctally.eu/download) for a fresh installation. No website account or registry login is required. Choose a unique container name, port and data directory on your local cache or pool, writable by Unraid's `nobody:users` (99:100). Jellyfin-only installations do not need Plex file mounts; remove unused optional Plex path entries.

For an existing installation, **keep your existing container configuration and data path**. Stop Synctally, privately back up the complete data directory (including hidden files) and its matching installation secret, then change only Repository to:

```
registry.synctally.eu/synctally/unraid@sha256:746c890e9af0c648ddc7d61cbe7f9b0332512f5cdbf40a25021a61d4671c6835
```

Apply and sign in at your existing address. Keep your name, ports, mounts, saved settings and secret configuration. Do not install a fresh template over populated data or delete the data directory. Check your connections and history after upgrading.

The [complete installation and upgrade instructions](https://synctally.eu/downloads/synctally-beta6-docker-readme.txt) explain inherited Beta 5 reporting overrides and rollback using the stopped backup. Do not run an older image against the migrated database.

## Repository boundary

This repository does not contain the Synctally application, application source, build system, private registry credentials or tester credentials. Reuse of this template does not grant a licence to copy or redistribute the Synctally application.
