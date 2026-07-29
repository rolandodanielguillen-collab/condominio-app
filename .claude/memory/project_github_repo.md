---
name: GitHub Repo URBIAcondo
description: Repo privado en GitHub con código sincronizado desde producción, Dockerfile listo para Easypanel
type: project
originSessionId: ef7fcf3a-1a36-40fa-bae7-6bf37605fce4
---
**Repo:** https://github.com/rolandodanielguillen-collab/urbiacondo (privado)
**Owner GitHub:** rolandodanielguillen-collab
**Branch default:** master
**Local:** C:\RepositorioSaaSFactory\condominio-app

**Estado (2026-05-02):**
- Git inicializado y conectado a GitHub via gh CLI (autenticado como rolandodanielguillen-collab)
- Código sincronizado desde VPS producción (barriopuertonorte.com) — 344 archivos
- Dockerfile + docker/ creados para deploy con Easypanel:
  - PHP 8.2-fpm + nginx + supervisord (single container)
  - Multi-stage build: node:20-alpine para Vite, php:8.2-fpm-alpine para app
  - Queue worker y scheduler corren en el mismo container via supervisord
  - entrypoint.sh maneja APP_KEY, storage perms, migrate --force on boot
- Deploy keys agregadas a GitHub:
  - "VPS Hostinger Deploy" — para VPS antiguo (45.162.171.226 puerto 925)
  - "Easypanel VPS Hostinger" — para VPS nuevo (72.62.8.131 puerto 22)

**Why:** Centralizar el código en GitHub para deploy automatizado vía Easypanel y eliminar el FTP manual.

**How to apply:** Push a master dispara rebuild en Easypanel cuando se conecte el servicio. Para cambios urgentes en prod actual (barriopuertonorte.com), seguir usando los helpers HTTP del CLAUDE.md hasta migrar a Easypanel.
