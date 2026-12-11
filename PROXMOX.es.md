# Alojar la imagen del calendario en Proxmox

[English](PROXMOX.md) | [Volver al README](README.md)

Esta guía sirve una imagen por HTTP con nginx dentro de un pequeño contenedor LXC Debian en Proxmox VE. Cubre tres variantes: sin autenticación, HTTP Basic y token Bearer. La app soporta las tres (Basic en ajustes, Bearer mediante un header `Authorization` personalizado).

## 1. Crear el contenedor

En el host Proxmox descarga una plantilla Debian (Nodo > local > Plantillas de CT > Templates) y crea un CT sin privilegios (por ejemplo ID 200, 256 MB de RAM, 2 GB de disco, IP estática o reserva DHCP). Desde la shell del host puedes listar plantillas con:

```bash
pveam update
pveam available --section system | grep debian
```

Crea el CT desde la interfaz web e inícialo. Abre su consola e instala nginx:

```bash
apt update && apt install -y nginx openssl
rm -f /etc/nginx/sites-enabled/default
mkdir -p /var/www/calendar
```

Copia tu imagen a `/var/www/calendar/calendar.png` (JPEG o PNG; la app limita las descargas a 30 MiB), por ejemplo desde tu PC:

```bash
scp calendar.png root@IP_CT:/var/www/calendar/calendar.png
```

Sustituye el archivo para publicar una versión nueva; la app compara el SHA-256 en cada inicio.

## 2. Variante A: sin autenticación

`/etc/nginx/conf.d/calendar.conf`:

```nginx
server {
    listen 80 default_server;
    server_name _;
    root /var/www/calendar;
    location = /calendar.png {
        add_header Cache-Control "no-cache";
    }
    location / {
        return 404;
    }
}
```

URL para la app: `http://IP_CT/calendar.png`. Cualquiera que alcance el CT puede leer la imagen.

## 3. Variante B: HTTP Basic

Genera el archivo de contraseñas:

```bash
printf 'calendar:%s\n' "$(openssl passwd -apr1 'TU_CONTRASEÑA')" > /etc/nginx/.htpasswd
chown root:www-data /etc/nginx/.htpasswd && chmod 640 /etc/nginx/.htpasswd
```

`/etc/nginx/conf.d/calendar.conf`:

```nginx
server {
    listen 80 default_server;
    server_name _;
    root /var/www/calendar;
    location = /calendar.png {
        auth_basic "Calendar";
        auth_basic_user_file /etc/nginx/.htpasswd;
        add_header Cache-Control "no-cache";
    }
    location / {
        return 404;
    }
}
```

En la app activa HTTP Basic e introduce el usuario `calendar` y tu contraseña. Prueba:

```bash
curl -u calendar:TU_CONTRASEÑA -I http://IP_CT/calendar.png
```

## 4. Variante C: token Bearer

Genera un token:

```bash
openssl rand -hex 32
```

`/etc/nginx/conf.d/calendar.conf` (sustituye `TU_TOKEN`):

```nginx
map $http_authorization $token_ok {
    default 0;
    "Bearer TU_TOKEN" 1;
}

server {
    listen 80 default_server;
    server_name _;
    root /var/www/calendar;
    location = /calendar.png {
        if ($token_ok = 0) {
            add_header WWW-Authenticate 'Bearer' always;
            return 401;
        }
        add_header Cache-Control "no-cache";
    }
    location / {
        return 404;
    }
}
```

En la app deja Basic desactivado y añade un header personalizado: nombre `Authorization`, valor `Bearer TU_TOKEN`. Prueba:

```bash
curl -I -H "Authorization: Bearer TU_TOKEN" http://IP_CT/calendar.png
```

## 5. Aplicar cambios y usar HTTPS

Valida y recarga tras cada cambio:

```bash
nginx -t && systemctl reload nginx
```

Basic y Bearer envían las credenciales en claro por HTTP. Usa HTTPS siempre que el servidor sea accesible fuera de tu LAN, por ejemplo poniendo delante del CT un proxy inverso con certificado válido (Caddy, Nginx Proxy Manager, Traefik) que reenvíe a `http://IP_CT:80`. La app solo sigue redirecciones con el mismo protocolo, servidor y puerto, así que no redirijas HTTP a HTTPS: introduce directamente la URL HTTPS. No expongas el CT a Internet sin HTTPS y autenticación.
