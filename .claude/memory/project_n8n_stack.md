---
name: project-n8n-stack
description: "n8n automation stack on Easypanel VPS — services, URLs, IPVS workaround, CRM migrated to PHP API"
metadata: 
  node_type: memory
  type: project
  originSessionId: 4481ac8a-901b-48b5-8a89-187de9cf199a
---

## n8n Stack on Easypanel VPS (urbiacondo-vps)

The VPS (2 CPUs, 8GB RAM) hosts an n8n automation stack managed via Easypanel as Docker Swarm services under the `n8n_` prefix.

### Services
| Service | Image | URL | Status (2026-05-26) |
|---------|-------|-----|---------------------|
| n8n | n8nio/n8n:latest (v2.21.7) | https://n8n-n8n.vql0dv.easypanel.host | Running (~358 MB) |
| evolution-api | evoapicloud/evolution-api:v2.3.7 | https://n8n-evolution-api.vql0dv.easypanel.host | Running |
| CRM | easypanel/n8n/crm (nginx) | https://n8n-crm.vql0dv.easypanel.host | Running (HTML dashboard) |
| postgres | pgvector/pgvector:pg17 | internal only | Running (only n8n_vectors table) |
| mysql | mysql:9 | internal only | Running (CRM WhatsApp data) |
| redis | redis:7 | internal only | Running |
| pgadmin | dpage/pgadmin4 | — | Scaled to 0 |
| phpmyadmin (x2) | phpmyadmin | — | Scaled to 0 |

### MySQL credentials (n8n_mysql)
- User: check Easypanel env vars
- DB: CRM WhatsApp tables (contactos, mensajes, grupos, mensajes_grupo)

### PostgreSQL credentials (n8n_postgres)
- User: postgres / Password: 18570b2eeca16e7f259d
- DB: n8n (only n8n_vectors table for RAG)
- n8n main data is SQLite, NOT postgres

### Active n8n Workflows (2026-05-26)
- PUERTO_NORTE
- RAG_Query
- RAG_Ingestion
- CRM WhatsApp - Receptor
- CRM WhatsApp - Resumen Alertas

### Deleted workflow: "CRM WhatsApp - API Dashboard"
Eliminated on 2026-05-26. Was the root cause of OOM crashes — its Code node leaked memory via the JS Task Runner. Replaced with a direct PHP API endpoint that queries MySQL without n8n.

### CRM Dashboard
The HTML at `n8n_crm:/usr/share/nginx/html/index.html` was updated to remove `setInterval(loadData, 30000)`. Now loads data only on page entry and manual refresh. API URL changed from n8n webhook to PHP endpoint.

### Critical: n8n Task Runner memory leak (v2.21.7)
Any workflow with a Code node will leak memory in the JS Task Runner. The runner is mandatory and cannot be disabled. Avoid Code nodes in workflows that run frequently. Use MySQL JSON functions or PHP APIs instead.

### IPVS workaround
n8n port 5678 published in host mode, Traefik points to `http://172.18.0.1:5678/`. Cron (`* * * * * /root/fix-n8n-traefik.sh`) prevents Easypanel from reverting config.

### Backup
`/root/backups/n8n-2026-05-26/` (788 MB) — n8n_data, MySQL, Postgres, Evolution API, Traefik config, Poste

Related: [[n8n-ipvs-fix-2026-05]], [[project-easypanel-vps]]
