# 🏠 Homelab - iMac M1

Stack personal corriendo en OrbStack.

## Servicios

| Servicio     | Puerto | URL Local                        | Función          |
|-------------|--------|----------------------------------|------------------|
| Uptime Kuma | 3001   | http://uptime-kuma.orb.local     | Monitoreo        |

## Setup inicial

```bash
# 1. Clonar y levantar
cd ~/homelab
docker compose up -d

# 2. Verificar en OrbStack que el container está verde

# 3. Abrir Uptime Kuma
open http://uptime-kuma.orb.local
# Si .orb.local no resuelve: http://localhost:3001

# 4. Crear usuario admin en la UI de Uptime Kuma
```

## Comandos útiles

```bash
# Ver estado de todo
docker compose ps

# Ver logs de un servicio
docker compose logs -f uptime-kuma

# Parar todo
docker compose down

# Actualizar imágenes
docker compose pull && docker compose up -d
```

## Roadmap

- [x] Uptime Kuma (monitoreo)
- [ ] Vaultwarden (contraseñas)
- [ ] Homepage (dashboard)
- [ ] PocketBase (backend app finanzas)
- [ ] Tailscale (acceso remoto)
- [ ] Caddy + Cloudflare Tunnel (acceso externo)
- [ ] Immich (fotos)
