---
name: n8n-ipvs-fix-2026-05
description: "n8n 502/OOM fix: host-port 5678 bypasses IPVS, CRM Dashboard workflow eliminated (was OOM root cause), CRM migrated to PHP API"
metadata: 
  node_type: memory
  type: project
  originSessionId: 4481ac8a-901b-48b5-8a89-187de9cf199a
---

On 2026-05-26, n8n was unreachable (502) and crash-looping due to three problems:

## Problem 1: Docker Swarm IPVS corruption
Traefik resolved `n8n_n8n` to a stale VIP that no longer existed. `docker service update --force` and `systemctl restart docker` both failed to permanently fix it.

**Permanent fix:** Published n8n port 5678 in host mode (`--publish-add published=5678,target=5678,mode=host`) and pointed Traefik to `http://172.18.0.1:5678/` (docker_gwbridge gateway = host). Completely bypasses overlay networking.

A cron job (`* * * * * /root/fix-n8n-traefik.sh`) ensures Easypanel doesn't overwrite the config back to the broken hostname.

## Problem 2: n8n OOM crash loop — Root cause: "CRM WhatsApp - API Dashboard" workflow
n8n crashed every ~2 min (exit 134 OOM). Root cause was the **JS Task Runner memory leak** in n8n 2.21.7 — any Code node execution accumulates memory that's never freed.

### Investigation steps that identified the cause:
1. Deactivated all CRM WhatsApp workflows → n8n stable at ~350 MB
2. Reactivated one by one → "CRM WhatsApp - API Dashboard" caused immediate OOM
3. The CRM dashboard HTML had `setInterval(loadData, 30000)` hitting the webhook every 30s
4. Each webhook call ran 5 MySQL queries + Code node in Task Runner → memory grew 300MB→2GB in 40 seconds

### Why the Code node was the killer:
- n8n 2.21.7 mandates the JS Task Runner (cannot be disabled via env vars)
- `N8N_RUNNERS_DISABLED=true`, `N8N_RUNNERS_ENABLED=false`, `N8N_RUNNERS_MODE=external` — NONE work
- Each Code node execution leaks memory in the runner process
- Even with optimized queries and limits, the runner still leaked

### What was tried and failed:
- Setting `active=0` in SQLite → n8n recovery mechanism re-activates workflows on startup
- Using the n8n REST API → n8n crashes before API responds (needs API key, key exists: `jasvir_temp`)
- Changing webhook path to `crm-dashboard-api-DISABLED` → worked but recovery still re-activated it
- Disabling only the Code node in UI → still leaked from MySQL execution data accumulation
- Optimizing queries (JOINs, LIMITs) → reduced data but runner still leaked

### Resolution:
User **deleted the workflow entirely** from n8n and replaced the CRM dashboard with a **direct PHP API** that queries MySQL without n8n as middleman. Much more efficient.

## Problem 3: n8n database was empty (0 bytes)
The volume at `/var/lib/docker/volumes/n8n_n8n_data/_data/database.sqlite` was wiped to 0 bytes during service updates. Had to restore from backup.

**n8n database location:** SQLite at `/var/lib/docker/volumes/n8n_n8n_data/_data/database.sqlite` (mounted to `/home/node/.n8n` in container). The `n8n_postgres` database only stores `n8n_vectors` (RAG), NOT the main n8n data.

**Backup location:** `/root/backups/n8n-2026-05-26/` (788 MB)

## Current n8n env vars:
- `NODE_OPTIONS=--max-old-space-size=3072`
- `N8N_PROXY_HOPS=1`
- `WEBHOOK_URL=https://n8n-n8n.vql0dv.easypanel.host`

## Current active workflows (stable at ~358 MB):
- PUERTO_NORTE
- RAG_Query
- RAG_Ingestion
- CRM WhatsApp - Receptor
- CRM WhatsApp - Resumen Alertas

## n8n API key (for future programmatic access):
- Key name: `jasvir_temp`
- User: rolandodanielguillen@gmail.com
- Scopes: full (workflow CRUD, execution, credentials, etc.)
- Stored in `user_api_keys` table

**Why:** Docker Swarm IPVS is broken on this VPS; n8n 2.21.7 Task Runner has unfixable memory leak for Code nodes.

**How to apply:** If n8n returns 502: (1) `docker service ps n8n_n8n` (2) `curl localhost:5678/healthz` (3) Run `/root/fix-n8n-traefik.sh` (4) If OOM, check for new Code-node workflows hitting the runner

Related: [[project-n8n-stack]], [[project-easypanel-vps]]
