# Hosting the calendar image on Synology

[Español](SYNOLOGY.es.md) | [Back to README](README.md)

This guide serves one image over HTTP with nginx in Container Manager (DSM 7.2+). Three variants are covered: no authentication, HTTP Basic and Bearer token. The app supports all three (Basic in settings, Bearer through a custom `Authorization` header).

## 1. Common setup

Create the folders (File Station, or SSH as an administrator):

```bash
mkdir -p /volume1/docker/calendar-server/{html,conf}
cd /volume1/docker/calendar-server
```

Copy your image to `html/calendar.png` (JPEG or PNG; the app limits downloads to 30 MiB). Replace the file to publish a new version; the app compares SHA-256 on each launch.

Create `docker-compose.yml`:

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

Create the project in Container Manager > Project > Create, pointing to `/volume1/docker/calendar-server`. Create an empty `conf/.htpasswd` (`touch conf/.htpasswd`) even if you do not use Basic, or remove that volume line.

## 2. Variant A: no authentication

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

URL for the app: `http://NAS_IP:8080/calendar.png`. Anyone who can reach the port can read the image.

## 3. Variant B: HTTP Basic

Generate the password file (nginx accepts the apr1 format):

```bash
printf 'calendar:%s\n' "$(openssl passwd -apr1 'YOUR_PASSWORD')" > conf/.htpasswd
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

In the app, enable HTTP Basic and enter user `calendar` and your password. Test:

```bash
curl -u calendar:YOUR_PASSWORD -I http://NAS_IP:8080/calendar.png
```

## 4. Variant C: Bearer token

Generate a token:

```bash
openssl rand -hex 32
```

`conf/default.conf` (replace `YOUR_TOKEN`):

```nginx
map $http_authorization $token_ok {
    default 0;
    "Bearer YOUR_TOKEN" 1;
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

In the app, leave Basic disabled and add a custom header: name `Authorization`, value `Bearer YOUR_TOKEN`. Test:

```bash
curl -I -H "Authorization: Bearer YOUR_TOKEN" http://NAS_IP:8080/calendar.png
```

## 5. Apply changes and use HTTPS

After editing `default.conf`, restart the container in Container Manager (or `docker restart calendar-server`).

Basic and Bearer send credentials in clear text over plain HTTP. Use HTTPS whenever the server is reachable from outside your LAN: in DSM go to Control Panel > Login Portal > Advanced > Reverse Proxy and create a rule from `HTTPS:443` with your hostname to `HTTP:localhost:8080`, using a Let's Encrypt certificate (Control Panel > Security > Certificate). The app only follows redirects within the same scheme, host and port, so do not redirect HTTP to HTTPS: enter the HTTPS URL directly.
