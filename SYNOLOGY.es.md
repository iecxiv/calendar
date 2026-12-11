# Alojar la imagen del calendario en Synology

[English](SYNOLOGY.md) | [Volver al README](README.md)

Esta guía sirve una imagen por HTTP con nginx en Container Manager (DSM 7.2+). Cubre tres variantes: sin autenticación, HTTP Basic y token Bearer. La app soporta las tres (Basic en ajustes, Bearer mediante un header `Authorization` personalizado).

## 1. Preparación común

Crea las carpetas (File Station, o por SSH como administrador):

```bash
mkdir -p /volume1/docker/calendar-server/{html,conf}
cd /volume1/docker/calendar-server
```

Copia tu imagen a `html/calendar.png` (JPEG o PNG; la app limita las descargas a 30 MiB). Sustituye el archivo para publicar una versión nueva; la app compara el SHA-256 en cada inicio.

Crea `docker-compose.yml`:

```yaml
services:
  calendar:
    image: nginx:stable-alpine
    container_name: calendar-server
    restart: unless-stopped
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro
      - ./conf/default.conf:/etc/nginx/conf.d/default.conf:ro
      - ./conf/.htpasswd:/etc/nginx/.htpasswd:ro
```

Crea el proyecto en Container Manager > Proyecto > Crear, apuntando a `/volume1/docker/calendar-server`. Crea un `conf/.htpasswd` vacío (`touch conf/.htpasswd`) aunque no uses Basic, o elimina esa línea de volúmenes.

## 2. Variante A: sin autenticación

`conf/default.conf`:

```nginx
server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;
    location = /calendar.png {
        add_header Cache-Control "no-cache";
    }
    location / {
        return 404;
    }
}
```

URL para la app: `http://IP_NAS:8080/calendar.png`. Cualquiera que alcance el puerto puede leer la imagen.

## 3. Variante B: HTTP Basic

Genera el archivo de contraseñas (nginx acepta el formato apr1):

```bash
printf 'calendar:%s\n' "$(openssl passwd -apr1 'TU_CONTRASEÑA')" > conf/.htpasswd
```

`conf/default.conf`:

```nginx
server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;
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
curl -u calendar:TU_CONTRASEÑA -I http://IP_NAS:8080/calendar.png
```

## 4. Variante C: token Bearer

Genera un token:

```bash
openssl rand -hex 32
```

`conf/default.conf` (sustituye `TU_TOKEN`):

```nginx
map $http_authorization $token_ok {
    default 0;
    "Bearer TU_TOKEN" 1;
}

server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;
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
curl -I -H "Authorization: Bearer TU_TOKEN" http://IP_NAS:8080/calendar.png
```

## 5. Aplicar cambios y usar HTTPS

Tras editar `default.conf`, reinicia el contenedor en Container Manager (o `docker restart calendar-server`).

Basic y Bearer envían las credenciales en claro por HTTP. Usa HTTPS siempre que el servidor sea accesible fuera de tu LAN: en DSM ve a Panel de control > Portal de inicio de sesión > Avanzado > Proxy inverso y crea una regla desde `HTTPS:443` con tu nombre de host hacia `HTTP:localhost:8080`, con un certificado Let's Encrypt (Panel de control > Seguridad > Certificado). La app solo sigue redirecciones con el mismo protocolo, servidor y puerto, así que no redirijas HTTP a HTTPS: introduce directamente la URL HTTPS.
