# Go Devcontainer Template

This repository contains a development container template pre-configured for Go development on Debian GNU/Linux 12 (bookworm).

## Overview

- Purpose: provide a ready-to-use development environment for Go projects with common tooling pre-installed.
- Location: workspace root is mounted at `/workspaces/golang-dev-container` inside the container.

## Included tools

The devcontainer includes the following pre-installed and available on the PATH:

- Git
- Go toolchain and common Go utilities

## Quick start

1. Open this folder in VS Code and choose "Reopen in Container" (requires the Remote - Containers extension).
2. The container will build and start with the environment ready.
3. The workspace is at `/workspaces/golang-dev-container` inside the container.

## Common commands

- Build: `go build ./...`
- Test: `go test ./...`
- Install: `go install ./...`
- Manage modules: `go mod tidy`


