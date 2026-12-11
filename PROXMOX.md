# Hosting the calendar image on Proxmox

[Español](PROXMOX.es.md) | [Back to README](README.md)

This guide serves one image over HTTP with nginx inside a small Debian LXC container on Proxmox VE. Three variants are covered: no authentication, HTTP Basic and Bearer token. The app supports all three (Basic in settings, Bearer through a custom `Authorization` header).

## 1. Create the container

On the Proxmox host, download a Debian template (Node > local > CT Templates > Templates) and create an unprivileged CT (for example ID 200, 256 MB RAM, 2 GB disk, static IP or DHCP reservation). Or from the host shell:

```bash
pveam update
pveam available --section system | grep debian
```

Then create it from the web UI and start it. Open its console and install nginx:

```bash
apt update && apt install -y nginx openssl
rm -f /etc/nginx/sites-enabled/default
mkdir -p /var/www/calendar
```

Copy your image to `/var/www/calendar/calendar.png` (JPEG or PNG; the app limits downloads to 30 MiB), for example from your PC:

```bash
scp calendar.png root@CT_IP:/var/www/calendar/calendar.png
```

Replace the file to publish a new version; the app compares SHA-256 on each launch.

## 2. Variant A: no authentication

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

URL for the app: `http://CT_IP/calendar.png`. Anyone who can reach the CT can read the image.

## 3. Variant B: HTTP Basic

Generate the password file:

```bash
printf 'calendar:%s\n' "$(openssl passwd -apr1 'YOUR_PASSWORD')" > /etc/nginx/.htpasswd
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

In the app, enable HTTP Basic and enter user `calendar` and your password. Test:

```bash
curl -u calendar:YOUR_PASSWORD -I http://CT_IP/calendar.png
```

## 4. Variant C: Bearer token

Generate a token:

```bash
openssl rand -hex 32
```

`/etc/nginx/conf.d/calendar.conf` (replace `YOUR_TOKEN`):

```nginx
map $http_authorization $token_ok {
    default 0;
    "Bearer YOUR_TOKEN" 1;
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

In the app, leave Basic disabled and add a custom header: name `Authorization`, value `Bearer YOUR_TOKEN`. Test:

```bash
curl -I -H "Authorization: Bearer YOUR_TOKEN" http://CT_IP/calendar.png
```

## 5. Apply changes and use HTTPS

Validate and reload after every change:

```bash
nginx -t && systemctl reload nginx
```

Basic and Bearer send credentials in clear text over plain HTTP. Use HTTPS whenever the server is reachable from outside your LAN, for example by placing a reverse proxy with a valid certificate (Caddy, Nginx Proxy Manager, Traefik) in front of the CT and forwarding to `http://CT_IP:80`. The app only follows redirects within the same scheme, host and port, so do not redirect HTTP to HTTPS: enter the HTTPS URL directly. Do not expose the CT directly to the Internet without HTTPS and authentication.
