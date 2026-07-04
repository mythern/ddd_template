# API Testing Guide

Quick guide for testing the Fintech DDD API. For running the stack itself see
[`docker.md`](docker.md).

## Public Endpoints (No Authentication)

```bash
curl http://localhost:8028/           # Welcome / route index
curl http://localhost:8028/health     # Health check

# OpenAPI schema
curl http://localhost:8028/api/docs.json
curl http://localhost:8028/api/docs.jsonld
```

Swagger UI: http://localhost:8028/api/docs

## Protected Endpoints (JWT Required)

### Step 1: Create a User

```bash
make bash
bin/console app:create-user test@example.com password123
exit
```

### Step 2: Get JWT Token

```bash
curl -X POST http://localhost:8028/api/login_check \
  -H "Content-Type: application/json" \
  -d '{
    "username": "test@example.com",
    "password": "password123"
  }'
```

Response: `{ "token": "eyJ0eXAiOiJKV1Qi..." }`

### Step 3: Access Protected Endpoints

#### Create Account
```bash
curl -X POST http://localhost:8028/api/accounts \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "userId": "user-123",
    "currency": "USD"
  }'
```

#### Get Account Balance
```bash
curl http://localhost:8028/api/accounts/{account-id} \
  -H "Authorization: Bearer $TOKEN"
```

#### Deposit Money
```bash
curl -X PUT http://localhost:8028/api/accounts/{account-id}/deposit \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "amount": "100.00",
    "currency": "USD"
  }'
```

#### Withdraw Money
```bash
curl -X PUT http://localhost:8028/api/accounts/{account-id}/withdraw \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "amount": "50.00",
    "currency": "USD"
  }'
```

#### Get User Accounts
```bash
curl http://localhost:8028/api/users/{user-id}/accounts \
  -H "Authorization: Bearer $TOKEN"
```

## Inspecting the Event Store

```bash
make mysql

# All events (newest first)
SELECT * FROM event_store ORDER BY id DESC LIMIT 10;

# Events for one aggregate
SELECT * FROM event_store WHERE aggregate_id = 'your-account-id';

# Event type counts
SELECT event_type, COUNT(*) FROM event_store GROUP BY event_type;
```

## Common Issues

### 404 Not Found on /api
- `/api` requires authentication; use `/api/docs` for the public docs and
  concrete resources like `/api/accounts` with a JWT

### JWT token not found / not authorized
- Endpoint needs a token — check public-access rules in `config/packages/security.yaml`

### Currency mismatch
- Deposit/withdrawal currency must match the account currency (one currency per account)

### Insufficient funds
- Check the balance via `/api/accounts/{id}` before withdrawing

## Example: Complete Flow

Chains the calls with `jq` (token → account id → deposit) — request/response
bodies for each call are documented above.

```bash
# 1. Create user
make bash && bin/console app:create-user john@example.com secret123 && exit

# 2. Token → variable
TOKEN=$(curl -s -X POST http://localhost:8028/api/login_check \
  -H "Content-Type: application/json" \
  -d '{"username":"john@example.com","password":"secret123"}' | jq -r '.token')

# 3. Create account → capture id
ACCOUNT=$(curl -s -X POST http://localhost:8028/api/accounts \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"userId":"user-001","currency":"USD"}' | jq -r '.id')

# 4. Deposit into it
curl -X PUT http://localhost:8028/api/accounts/$ACCOUNT/deposit \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"amount":"500.00","currency":"USD"}'
```
</content>