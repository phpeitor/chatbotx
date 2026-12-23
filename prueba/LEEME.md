# Omnichannel GEA: entorno de PRUEBA (ChatbotX Community 2.0.0)

Instalado el 2026-12-17. Imágenes **oficiales sin modificar**. Solo para evaluar, con **datos ficticios**.

## Cómo entrar (túnel desde MobaXterm)
El sistema escucha solo dentro del VPS (`127.0.0.1`), no en internet.

1. MobaXterm → **Tunneling** → **New SSH tunnel** → **Local port forwarding**.
2. Puerto local `3123` → servidor remoto `localhost`, puerto `3123`, por SSH a este VPS.
3. Abrir en el navegador de tu PC: <http://localhost:3123>
4. «Continuar con correo electrónico». El usuario y la clave están en `acceso.txt` (solo root puede leerlo).

Buzón de correos de prueba (invitaciones, avisos): túnel del puerto `8025` → <http://localhost:8025>.
Ningún correo sale a internet.

## Archivos
| Archivo | Qué es |
|---|---|
| `docker-compose.yml` | Servicios y límites de memoria |
| `nginx.conf` | Única entrada: web, chat en vivo (`/ws/`) y archivos (`/storage/`), español por defecto |
| `.env` | Claves generadas solo para esta prueba (permiso 600, no va a git) |
| `acceso.txt` | Usuario y clave del administrador (permiso 600) |
| `NOTAS-PRIVADAS.md` | Detalles de seguridad y pendientes del servidor (permiso 600, no va a git) |

## Diferencias con la plantilla oficial (`ChatbotXIO/chatbotx-docker-compose`)
- Sin puertos públicos: PostgreSQL, Redis, RustFS y Adminer no se publican; solo `127.0.0.1:3123` y `127.0.0.1:8025`.
- Claves propias en lugar de las de ejemplo; usuario demo con clave conocida reemplazado; registro libre cerrado (`AUTH_DISABLE_SIGNUP`).
- Corregido `S3_ENPOINT` → `S3_ENDPOINT` (el error de la plantilla rompía los adjuntos).
- Agregado nginx para enrutar el chat en vivo y los archivos, que la plantilla no trae.
- `HOSTNAME=0.0.0.0` y chequeo de salud con `node`, porque la imagen no trae `curl`.
- Versión fija `2.0.0` en vez de `latest`, límites de memoria, zona horaria `America/Lima`.

## Comandos (desde esta carpeta)
```bash
docker compose ps                 # estado
docker compose logs -f builder    # registros de la app (o worker, realtime)
docker compose restart builder    # reiniciar un servicio
docker compose stop               # apagar todo, conserva los datos
docker compose up -d              # volver a encender
```
Con `restart: unless-stopped` arranca solo si se reinicia el VPS.

## Borrar la prueba por completo
```bash
docker compose down -v   # -v borra también las bases y archivos de la prueba
```

## Pendiente
- Conectar WhatsApp: el webhook de Meta exige un subdominio con HTTPS válido.
- Roles por asesor: en Community todos son superadministradores (ver la conversación de evaluación).
- Repo privado propio en GitHub y Git: cuando se decida adoptar ChatbotX.

## Acceso público (desde 2026-12-17)
- URL: **https://omnichannel.metadatape.com** (certificado Let's Encrypt, renovación automática de certbot).
- Sitio nginx del host: `/etc/nginx/sites-available/omnichannel.metadatape.com` → proxy a `127.0.0.1:3123`.
- **Abierto sin clave:** solo lo que Meta necesita (el webhook de WhatsApp y la descarga de imágenes/PDF, solo lectura).
- **Todo lo demás** pide una clave previa de nginx (datos en `acceso.txt`, que no va a git), y luego el login de ChatbotX.
- `BETTER_AUTH_URL` y `NEXT_PUBLIC_BUILDER_URL` ahora apuntan al dominio público: el login por túnel `localhost:3123` ya no se usa.
- El nginx interno respeta `X-Forwarded-Proto` del host (https). Respaldos de la versión anterior en `respaldos/`.
- Para quitar lo público: borrar el enlace en `/etc/nginx/sites-enabled/`, `nginx -t && systemctl reload nginx`, y volver las dos URLs a `http://localhost:3123`.
- **Política de privacidad:** `/privacidad`, pública sin clave. Archivo: `/var/www/omnichannel-publico/privacidad.html`. El borrado que ofrece («BORRAR MIS DATOS») se hace a mano en ChatbotX.
- **Ojo al editar `nginx.conf`:** si el editor reemplaza el archivo (`sed -i`), el contenedor sigue con el viejo. Aplicar siempre con `docker compose up -d --force-recreate web`.
- **Correcciones 2026-12-20:** (1) `nginx.conf` quita la cabecera `Authorization` hacia el almacén (la clave previa daba 400 y las imágenes salían rotas en la bandeja); (2) `realtime` usa `http://builder:3000` (por la URL pública recibía 401).
- **Pendientes antes de producción:** ver `NOTAS-PRIVADAS.md` (no va a git).
- **Almacén (2026-12-20):** `S3_ENDPOINT` es ahora la dirección pública, porque con ella se firman los enlaces que abre el navegador (imágenes de la bandeja, importar contactos, biblioteca). Las reglas de acceso del almacén están en `NOTAS-PRIVADAS.md`.
- **Postgres (2026-12-22):** el ajuste automático lo dejó en 25 conexiones y ChatbotX abre más de 30: fallaban tareas con el error 53300. Subido con `ALTER SYSTEM` a `max_connections=100` y `work_mem=8MB` (queda en el volumen, en `postgresql.auto.conf`).

## Rediseño GEA (desde 2026-12-22)
- El servicio `builder` usa una **imagen propia**: `ghcr.io/phpeitor/chatbotx-builder:sha-<commit>`, con el rediseño del frontend. `worker`, `realtime` y `javascript-executor` siguen con las imágenes oficiales 2.0.0.
- La imagen **no se compila en el VPS** (Next.js pide más de 9 GB de RAM). La compila GitHub Actions (`.github/workflows/compilar-imagen.yml`) en cada cambio a `main` o a ramas `feature/**`, en unos 15 minutos.
- **Publicar una versión nueva:** cambiar la etiqueta `sha-…` en `docker-compose.yml` y aplicar con `docker compose pull builder && docker compose up -d builder`.
- **Volver a la oficial:** poner `ghcr.io/chatbotxio/chatbotx-builder:${VERSION:?}` en `builder` y `docker compose up -d builder`. Hay respaldos del compose en `respaldos/`.
- **Vista previa sin tocar el dominio:** `docker-compose.rediseno.yml` levanta una copia en el puerto 3124 (túnel SSH) con la misma base de datos. Se enciende solo para revisar una rama y luego se apaga.
