---
name: Project URBIAcondo
description: Laravel 12 SaaS para gestión de condominios, en producción en barriopuertonorte.com, sin conexión SSH directa desde local
type: project
originSessionId: 82825f6b-2403-4756-ac3e-9b342b3977da
---
App en producción: **https://barriopuertonorte.com** (URBIAcondo)
Ruta local: `C:\RepositorioSaaSFactory\condominio-app`

**Stack:** Laravel 12 (PHP 8.2+), MySQL (`sistema_adminis`), Blade + Alpine.js + Tailwind CSS 3, Vite 7, sin Docker.

**Roles:** Admin, Council, Owner, Operator, Security (Guard), Voter

**Módulos activos:** Facturas, Pagos, Reservas, Amenidades, Asambleas, Multas, Tickets, Visitantes, Votaciones, Documentos, Gastos, Proveedores, Solicitudes de Pago, Presupuesto Premium, Ejecución Presupuestaria, Cierre Administrativo, Fondo de Reserva, Importación CSV, Panel Guardia, Botón Pánico

**Deploy:** Via FTP/cPanel. NO hay SSH directo desde local todavía. Los cambios se suben manualmente por FTP.

**Helpers de mantenimiento sin SSH (rutas en web.php SIN middleware auth):**
- `/admin/run-migrations` — ejecuta `php artisan migrate --force`
- `/admin/clear-cache` — limpia todas las cachés
- `/admin/db-check-nullable` — verifica columna `annual_budget_item_id`
- `/admin/reset-user?email=X&pass=Y` — resetea passwords
- `/admin/force-repair-users` — agrega columnas faltantes

**Why:** La falta de SSH obliga a usar helpers HTTP para operaciones de DB y artisan. Estas rutas no tienen middleware auth — riesgo de seguridad pendiente de resolver.

**How to apply:** Para corregir errores de DB/migraciones, primero subir los archivos PHP por FTP, luego visitar la URL helper correspondiente desde el browser.

**Bug activo (2026-03-18):** `annual_budget_item_id` NOT NULL en tabla `expenses`. Fix: subir código actualizado y visitar `/admin/run-migrations` en producción.

---

## Próximo paso: Migración a Multi-Tenant (iniciado 2026-04-24)

**Decisión de arquitectura:** Row-level multi-tenancy con `stancl/tenancy` en modo single-database.
**Resolución de tenant:** Por subdominio (ej: `barrio1.urbiacondo.com`) — requiere dominio nuevo + servidor nuevo.

**Pendiente antes de implementar:**
- Comprar dominio nuevo (para la plataforma SaaS multi-tenant)
- Crear servidor nuevo (VPS limpio para el proyecto multi-tenant)
- Configurar wildcard DNS en el nuevo dominio

**Plan de implementación en 4 fases:**
1. Instalar `stancl/tenancy`, crear modelo `Tenant`, migración base
2. Agregar `tenant_id` a las 38 tablas + Global Scopes en modelos
3. Middleware de resolución de tenant por subdominio
4. Adaptar 18 controladores y vistas

**Alcance:** 38 modelos, 18 controladores Admin, 38 migraciones ALTER, middleware nuevo.
**Estimado:** 40-60 horas de desarrollo.
