---
name: VPS SSH Setup - Estado actual
description: Estado de la configuración SSH al VPS barriopuertonorte.com para deploy
type: project
originSessionId: b2b6f81f-80b0-4235-a2e8-4878078a8d60
---
Intentando conectar via SSH al VPS para gestionar el proyecto URBIAcondo.

**Why:** Necesitamos acceso SSH para deployar cambios directamente al servidor sin FTP.

**How to apply:** Retomar desde donde quedamos — falta subir authorized_keys a /root/.ssh/ y aplicar config SSH en el panel.

## Datos del VPS
- IP: 45.162.171.226
- Puerto SSH: 925
- Panel: Virtualmin
- Usuario admin dominio: barriopuertonorte.com
- Contraseña root: Cv1elf0Fcm5b
- Usuario deploy creado: deploy@barriopuertonorte.com / G3w3v01jj77m
- Home deploy: /home/barriopuertonorte.com/homes/deploy/

## Clave SSH generada (local)
- Privada: C:\Users\rolan\.ssh\vps_deploy
- Pública: C:\Users\rolan\.ssh\vps_deploy.pub
- Clave pública: ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIIre2fQtTetNIbwxpsl3s5zx8BnMCEV2IY4iLm1ynKKW deploy@condominio-app

## Estado
- authorized_keys subido en /home/barriopuertonorte.com/homes/deploy/.ssh/ con permisos 700/600 ✅
- Conexión como deploy FALLA — usuario tiene shell nologin (permisos "Email y FTP" solamente)
- Conexión como root FALLA — password auth puede no estar aplicada (falta click "Aplicar configuración" en panel SSH)

## Próximos pasos
1. En panel SSH → verificar "Permitir autenticación por contraseña = Si" → clic en Aplicar
2. O subir authorized_keys a /root/.ssh/authorized_keys via explorador de archivos
3. Una vez conectado como root: cambiar shell de deploy a /bin/bash con `usermod -s /bin/bash deploy`
4. Configurar GitHub en el VPS para deploy automatizado
