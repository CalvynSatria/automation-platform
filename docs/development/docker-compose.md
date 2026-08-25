# Docker Compose Development Environment

## Overview

The Automation Platform provides a Docker Compose environment for local development.

The environment consists of:

- Frontend
- API Gateway
- Plugin Registry
- PostgreSQL

All services communicate through the dedicated `automation-network` Docker network.

## Prerequisites

- Docker Engine
- Docker Compose

Verify the installation:

```bash
docker --version
docker compose version
