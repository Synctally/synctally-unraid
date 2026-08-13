# Synctally for Unraid

This repository contains the Unraid Community Applications template, icon and validation files for Synctally Beta 5.

The Synctally application is proprietary and closed source. Its source code is not stored here. The MIT licence in this repository applies only to this repository's template, icon and documentation.

## Current package

- Version: `v0.2.0-beta.5`
- Platforms: `linux/amd64`, `linux/arm64`
- Web UI: port `8095`
- Support: [report a bug](https://synctally.eu/report-a-bug?platform=unraid)
- Product details: [synctally.eu](https://synctally.eu)

## What Synctally does

- Follows Seerr requests into later Plex availability, viewing and device downloads.
- Separates confirmed transfers from later playback outcomes.
- Shows live sessions, stream quality, transcodes and server health.
- Supports one, selected or combined views across up to eight Plex profiles and eight Seerr connections.
- Builds newsletters, focused updates and per-recipient messages in Communications Studio.

The container runs non-root with a read-only root filesystem, dropped Linux capabilities and read-only Plex database and log mounts. Synctally state is kept under `/data`.

Beta 5 remains available until it is replaced by a later release. The Unraid template keeps the installed build active, so there is no forced update date.

## Repository boundary

This repository does not contain the Synctally application, application source, build system, private registry credentials or tester credentials. Reuse of this template does not grant a licence to copy or redistribute the Synctally application.
