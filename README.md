# wingo-cloud-keepalive

Automated GitHub Actions SSH keepalive and health verification workflow using encrypted GitHub Actions Secrets.

## Overview

- Runs on a 10-minute cron schedule (`4,14,24,34,44,54 * * * *`) and supports manual `workflow_dispatch` triggers with an optional `hold_seconds` input (default `240`, clamped to `0..270`).
- Connects over SSH using encrypted repository secrets, verifies and auto-recovers the target services and tunnel if inactive, holds the SSH session open to minimize idle gaps, and verifies the public health endpoint.

## Required Repository Secrets

Configure these encrypted secrets in GitHub Actions settings:

- `INSTABOX_SSH`: SSH target (`user@host`)
- `INSTABOX_PORT`: SSH port
- `ROUTER_HEALTH_URL`: Public HTTPS health check endpoint
