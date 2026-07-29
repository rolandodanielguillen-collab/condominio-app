---
name: Easypanel Deploy URBIAcondo - Completado
description: Deploy en Easypanel funcionando con landing + app + DB en VPS Hostinger 72.62.8.131
type: project
originSessionId: ef7fcf3a-1a36-40fa-bae7-6bf37605fce4
---
**Deploy completado 2026-05-02:**
- https://urbiacondo.com → urbiacondo-landing (HTML+Tailwind+nginx)
- https://www.urbiacondo.com → urbiacondo-landing
- https://app.urbiacondo.com → urbiacondo-app (Laravel 12, PHP 8.2-fpm + nginx + supervisord)
- MariaDB 11 service `urbiacondo_urbiacondo`, hostname interno `urbiacondo_urbiacondo`

**APP_KEY de producción nuevo VPS:** `base64:DD1GejlbkrrGoueY0QYRQwufsascXGZyswx2NPfIW4U=`
(NO cambiar — encripta sesiones/cookies/data en DB)

**Why:** Migración del VPS cPanel manual a Easypanel con auto-deploy desde GitHub.

**How to apply:**
- Cada `git push origin master` en repo urbiacondo o urbiacondo-landing dispara rebuild automático en Easypanel.
- Build de Laravel toma ~10-15 min (compila extensiones PHP en Alpine).
- Para reducir build time futuro: cambiar Dockerfile a `php:8.2-fpm-bookworm` (Debian, extensiones precompiladas en apt).

**Pendientes:**
1. Eliminar rutas helper sin auth (/admin/run-migrations, /admin/reset-user, etc) — el deploy automatizado vía git ya las hace innecesarias
2. Diseño profesional de landing (actualmente template básico Tailwind CDN)
3. Verificar funcionamiento de queue worker y scheduler en producción

**Completado (2026-05-02/03/05):**
- DB migrada desde VPS antiguo (480 lotes, 388 users, 64 migraciones, 2.5MB de uploads)
- Volumen persistente `storage-uploads` montado en /var/www/html/storage/app
- Uploads del VPS antiguo (invoices, etc) restaurados en el volumen
- SMTP configurado con Poste (servicio `urbiacondo_poste` en Easypanel, puerto 25 interno, sin SSL)
- Email noreply@urbiacondo.com funcionando (envío, recepción, respuesta)
- APP_DEBUG=false y APP_URL=https://app.urbiacondo.com corregidos

**Gotchas resueltos:**
1. **APP_KEY vacío:** Easypanel inyecta env vars como Docker ENV, sobrescribe el archivo .env. APP_KEY=`` (vacío) rompe Laravel. Solución: setear APP_KEY con valor real en el panel, no dejarlo vacío. Valor actual: `base64:DD1GejlbkrrGoueY0QYRQwufsascXGZyswx2NPfIW4U=`.
2. **Mixed content por TrustProxies:** Laravel detrás de Traefik no detecta HTTPS por defecto en Laravel 12. `@vite()` y `asset()` generaban URLs http:// que el browser bloqueaba. Solución: agregar `$middleware->trustProxies(at: '*', headers: ...)` en bootstrap/app.php.
3. **mysqldump --set-gtid-purged=OFF:** flag de MySQL no soportado por MariaDB. No usarlo en dumps desde MariaDB del VPS antiguo.
4. **docker ps --filter name=urbiacondo_urbiacondo:** matchea también app y landing. Usar regex `urbiacondo_urbiacondo\.` para identificar solo la DB.
