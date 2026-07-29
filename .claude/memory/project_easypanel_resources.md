---
name: project-easypanel-resources
description: "Easypanel VPS resource constraints — 2 CPUs, 8GB RAM, services scaled down to stay stable"
metadata: 
  node_type: memory
  type: project
  originSessionId: 1c05c5fe-90a5-410d-9385-0f99d2e0c27b
---

## VPS Resource Status (as of 2026-05-25)

Server: 72.62.8.131 (urbiacondo-vps), 2 CPUs, 7.8GB RAM, no swap.

### Problem
With all 17 Docker Swarm services running, CPU usage exceeds 200% on 2 cores. Load average hit 17.3, causing timeouts and 502 errors across all services.

### Actions Taken
Scaled to 0 (not deleted — can re-enable anytime):
- `n8n_pgadmin` — was using 57% CPU idle
- `n8n_phpmyadmin` — for postgres access
- `n8n_mysql_phpmyadmin` — for mysql access
- `n8n_crm` — CRM dashboard

To re-enable: `docker service scale n8n_pgadmin=1 n8n_phpmyadmin=1 n8n_mysql_phpmyadmin=1`

### Top CPU consumers
| Service | Typical CPU | RAM |
|---------|------------|-----|
| n8n | 40-170% | 300MB-1.5GB |
| evolution-api | 50-60% | 300MB |
| poste (mail) | 50-55% | 100MB-1.2GB |
| mysql | <1% | 450-530MB |

**Why:** 2 CPUs is insufficient for this workload.
**How to apply:** Consider upgrading to 4+ CPU plan on Hostinger. In the meantime, keep pgAdmin/phpMyAdmin scaled to 0 and only enable when needed.

Related: [[project-n8n-stack]], [[project-easypanel-vps]]
