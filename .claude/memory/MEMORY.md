# Memory Index

- [Project: URBIAcondo](project_urbiacondo.md) — Laravel 12 SaaS condominio en producción, MySQL, migración a Easypanel en curso
- [VPS antiguo (cPanel) - SSH OK](project_vps_ssh.md) — root@45.162.171.226:925, alias `condominio-vps`, prod actual barriopuertonorte.com
- [GitHub Repo](project_github_repo.md) — github.com/rolandodanielguillen-collab/urbiacondo (privado), Dockerfile listo, sync desde prod
- [VPS nuevo Easypanel](project_easypanel_vps.md) — root@72.62.8.131:22, alias `urbiacondo-vps`, Ubuntu 24.04, Easypanel en :3000
- [Deploy Easypanel completado](project_easypanel_deploy_done.md) — urbiacondo.com (landing) + app.urbiacondo.com (Laravel) live, auto-deploy desde GitHub master
- [n8n Stack en Easypanel](project_n8n_stack.md) — n8n + evolution-api + CRM + DBs, Task Runner leak, CRM migrado a PHP API
- [n8n IPVS + OOM fix 2026-05](project_n8n_ipvs_fix.md) — Host-port 5678 bypasses IPVS, Code node = OOM root cause, CRM Dashboard eliminado
- [VPS Easypanel: recursos](project_easypanel_resources.md) — 2 CPUs / 8GB RAM, pgAdmin+phpMyAdmin apagados para liberar CPU
- [Feedback: n8n Code nodes](feedback_n8n_code_nodes.md) — Code nodes causan OOM via Task Runner leak, usar PHP APIs en su lugar
