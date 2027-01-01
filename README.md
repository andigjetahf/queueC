# queueC — Redis 7 Message Broker & Cache (CT 148 — 192.168.200.48)

Instancë Redis 7 me **AOF persistence (`everysec`)**, **`maxmemory-policy noeviction`** (kritike për BullMQ), `requirepass` dhe komanda destruktive të çaktivizuara (`FLUSHALL`, `FLUSHDB`, `DEBUG`, `SHUTDOWN`).

## Konfigurimi & Ngritja

```bash
cp .env.example .env
# Plotesoni REDIS_PASSWORD
docker compose up -d
```

## Ndarja Logjike e DB-ve

- **DB 0**: BullMQ jobs (`clubC` worker) & cache i cilësimeve
- **DB 1**: Cache RBAC version-stamped (`routeC`)
- **DB 2**: Rate-limiting & blacklist/revokim JWT (`authC`, lexohet nga `backendC` & `clubC`)
