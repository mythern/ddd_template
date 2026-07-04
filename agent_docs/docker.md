# Docker Setup Guide

The Makefile is the entry point — `make setup` creates `.env` from `.env.dist`,
starts containers, installs deps, and runs migrations. `make help` lists all
targets; this doc covers what isn't obvious from there.

## Quick Start

```bash
make setup          # Linux / WSL
make setup-macos    # macOS (auto-detects Intel vs Apple Silicon)
```

## Available Services

| Service  | Port  | URL                        | Description                   |
|----------|-------|----------------------------|-------------------------------|
| Nginx    | 8028  | http://localhost:8028      | Web server                    |
| MySQL    | 3327  | localhost:3327             | Database                      |
| Redis    | 6379  | localhost:6379             | Cache/sessions                |
| Adminer  | 8080  | http://localhost:8080      | Database management           |
| Mailpit  | 8025  | http://localhost:8025      | Email testing                 |
| Xdebug   | 9003  | localhost:9003             | Debugging                     |

## Environment (`.env`)

Docker Compose substitutes variables from `.env` (created from `.env.dist`).
Overrides go there directly — Compose does not read `.env.local`:

```bash
NGINX_PORT=8029          # if a port is taken
MYSQL_PORT=3328
XDEBUG_MODE=develop,debug # off to disable

# macOS manual override (skip if using `make setup-macos`):
#   Intel          MYSQL_PLATFORM=linux/amd64  MOUNT_OPTIONS=:cached
#   Apple Silicon  MYSQL_PLATFORM=linux/arm64  MOUNT_OPTIONS=:delegated
```

## Useful Commands

### Container Management
```bash
make up            # Start all services
make down          # Stop all services
make restart       # Restart all services
make ps            # Show status
make logs          # Follow logs (SERVICE=php for one service)
make bash          # Enter PHP container
make clean         # Remove containers + volumes (WARNING: deletes data!)
```

### Working with Database
```bash
make mysql         # MySQL CLI as fintech_user
make mysql-root    # MySQL CLI as root
make migrate       # Run migrations
make db-reset      # Drop + create + migrate (WARNING: deletes data!)
make fixtures      # Load demo users & accounts
make db-backup     # Dump to backup_<timestamp>.sql
make db-restore    # Restore from backup.sql
```

Connect from a GUI client (TablePlus / DBeaver / etc.):

| Host      | Port | User         | Password     | Database   |
|-----------|------|--------------|--------------|------------|
| localhost | 3327 | fintech_user | fintech_pass | fintech_db |

Or via Adminer (http://localhost:8080) — Server `mysql`, same credentials.

### Domain Console Commands
```bash
# Create user
docker compose exec php bin/console app:create-user user@example.com password

# Account operations
docker compose exec php bin/console app:deposit-money <account-id> 100.00 USD
docker compose exec php bin/console app:withdraw-money <account-id> 50.00 USD
docker compose exec php bin/console app:get-account-balance <account-id>
docker compose exec php bin/console app:transfer-money <from-id> <to-id> 50.00 USD

# Rebuild projections
docker compose exec php bin/console app:rebuild-account-projections
```

## Production

```bash
make prod-up       # compose.yaml + compose.prod.yaml (no Xdebug/dev tools)
```

## Xdebug

Set `XDEBUG_MODE=develop,debug` in `.env`, then `docker compose restart php`.
IDE config: server name `fintech`, host `localhost` port `8028`, Xdebug port
`9003`, path mapping project root → `/var/www/html`.

## Troubleshooting

### Ports Already in Use
```bash
# Change ports in .env, then restart
NGINX_PORT=8029
MYSQL_PORT=3328
```

### Slow Performance on macOS
```bash
# Make sure you're using compose.macos.yaml
docker compose -f compose.yaml -f compose.macos.yaml up -d

# Check that vendor is in named volume
docker compose exec php ls -la /var/www/html/vendor
```

### Clean Everything and Start Fresh
```bash
make clean          # down -v (removes volumes)
make setup          # fresh containers, deps, migrations
```

For API testing (JWT flow, endpoints, event store) see [`api_testing.md`](api_testing.md).
</content>