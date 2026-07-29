---
name: Easypanel VPS - URBIAcondo
description: VPS nuevo en Hostinger con Easypanel para deploy del proyecto URBIAcondo
type: project
originSessionId: ef7fcf3a-1a36-40fa-bae7-6bf37605fce4
---
**VPS nuevo (Hostinger):**
- IP: 72.62.8.131
- Puerto SSH: 22
- Usuario: root
- OS: Ubuntu 24.04.4 LTS
- Hostname: srv1479678
- Panel: Easypanel (en puerto 3000)
- Clave SSH local: ~/.ssh/urbiacondo_vps
- Alias SSH local: `ssh urbiacondo-vps`

**Servicios Docker existentes en el VPS (proyecto n8n previo):**
- n8n + n8n_mysql (MySQL 9) + n8n_postgres (pgvector pg17) + n8n_redis
- n8n_evolution-api + n8n_phpmyadmin + n8n_pgadmin
- traefik (reverse proxy gestionado por Easypanel)
- puppeteer_service

**SSH GitHub configurado en VPS:** /root/.ssh/github_urbiacondo (deploy key agregada al repo como "Easypanel VPS Hostinger")

**Why:** Migrar URBIAcondo desde el VPS antiguo (cPanel manual) a Easypanel para automatizar deploys vía GitHub.

**How to apply:** Para acceder al panel ir a http://72.62.8.131:3000 (o dominio si está configurado). El deploy se hace creando un servicio "App" tipo GitHub apuntando al repo, build desde Dockerfile.
