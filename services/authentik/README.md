# Authentik setup on the Linode (Docker Compose)

authentik runs on the Linode with Docker Compose, behind nginx. It is the single login system for all apps. The apps themselves live on separate servers reached over WireGuard.

```
Internet ─► Cloudflare ─► Linode
                           ├─ nginx :443
                           │    ├─ auth.dna-server.com ─► authentik   127.0.0.1:9000
                           │    └─ <app>.dna-server.com ─► (auth_request to authentik) ─► app over WireGuard
                           └─ authentik (docker compose, localhost only)
```

Setting up login for an individual app is in `README-app-auth.md`.

Hostname used below: `auth.dna-server.com` (replace with yours).

---

## 1. Check the Linode is big enough

```bash
free -h && nproc && docker compose version
```


## 2. Download the compose file

```bash
sudo mkdir -p /opt/authentik && sudo chown $USER /opt/authentik && cd /opt/authentik
wget https://docs.goauthentik.io/compose.yml
```

The file pins a specific authentik version, so each upgrade means downloading a newer file.

## 3. Generate the secrets

```bash
echo "PG_PASS=$(openssl rand -base64 36 | tr -d '\n')" >> .env
echo "AUTHENTIK_SECRET_KEY=$(openssl rand -base64 60 | tr -d '\n')" >> .env
chmod 600 .env
```

- **Back up the secret key somewhere safe now.** The database is unusable without it.


## 4. Do not expose it to the internet by accident

Docker publishes ports directly through the firewall, bypassing `ufw`, so a default `9000:9000` mapping is open to everyone.

Open `compose.yml` and check the `ports:` section of the server. If it uses `COMPOSE_PORT_HTTP` / `COMPOSE_PORT_HTTPS`, bind them to localhost:

```bash
echo "COMPOSE_PORT_HTTP=127.0.0.1:9000" >> .env
echo "COMPOSE_PORT_HTTPS=127.0.0.1:9443" >> .env
```

If the ports are hardcoded, edit them directly to `"127.0.0.1:9000:9000"` and `"127.0.0.1:9443:9443"`.

After starting (next step), verify:

```bash
ss -tlnp | grep -E "9000|9443"     # must show 127.0.0.1, not 0.0.0.0
```

**Docker socket:** the compose file mounts `/var/run/docker.sock` into the worker, which authentik uses to deploy and manage outposts automatically. On an internet-facing host, anything that compromises the worker would control Docker and therefore the machine. If you are not using Docker-managed outposts (the embedded outpost does not need it), delete that mount line.

## 5. Start it

```bash
docker compose config > /dev/null && echo ok      # checks .env is picked up
docker compose pull
docker compose up -d
docker compose ps
docker compose logs -f server
```


## 6. First setup, through an SSH tunnel

From your laptop:

```bash
ssh -L 9000:127.0.0.1:9000 <username>@<linode ip>
```

Open `http://localhost:9000/if/flow/initial-setup/` (the trailing slash matters) and set the `akadmin` password. Then:

1. Create your own admin user.
2. Turn on MFA for it.
3. Create the group `dna-air-admins` (Directory → Groups) and add admins to it.
4. Create your normal users (Directory → Users) and set their passwords.

## 7. nginx on the Linode

TLS certificates are in `/etc/letsencrypt/live/dna-server.com/`. Make sure the certificate covers every hostname you serve (wildcard or listed individually).

### 7.1 Websocket map (once)

In the `http {}` block of `/etc/nginx/nginx.conf`:

```nginx
map $http_upgrade $connection_upgrade { default upgrade; '' close; }
```

### 7.2 `/etc/nginx/sites-enabled/authentik`

```nginx
server {
    listen 443 ssl;
    server_name auth.dna-server.com;

    ssl_certificate     /etc/letsencrypt/live/dna-server.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/dna-server.com/privkey.pem;

    # keep the admin UI off the public internet
    location /if/admin/ { return 404; }

    location / {
        proxy_pass http://127.0.0.1:9000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
    }
}
```

### 7.3 Catch-all: `/etc/nginx/sites-enabled/00-default`

Without this, a request for a hostname that has no server block falls through to the first server on 443, which is authentik.

```nginx
server {
    listen 443 ssl default_server;
    server_name _;
    ssl_certificate     /etc/letsencrypt/live/dna-server.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/dna-server.com/privkey.pem;
    return 444;
}
```

Only one `default_server` per port is allowed. Check with `grep -r default_server /etc/nginx/` and remove the stock `sites-enabled/default` if it conflicts.

### 7.4 Apply and check

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Open `https://auth.dna-server.com/` in a browser. Confirm the TLS setup with:

```bash
curl -sI https://auth.dna-server.com/ | head
```

## 8. Reaching the admin UI

`/if/admin/` returns 404 publicly. Use the SSH tunnel from section 6 and open `http://localhost:9000/if/admin/`. To temporarily allow it publicly, comment out the `location /if/admin/` line and reload nginx, then restore it afterwards.

## 9. Operations

### Backups

Back up three things and copy them off the Linode:

1. The database: `docker compose exec -T postgresql pg_dump -U authentik authentik > backup.sql` (confirm the service name with `docker compose ps`)
2. `.env` (it holds `AUTHENTIK_SECRET_KEY`; the database is useless without it)
3. `compose.yml`, plus any volumes it defines (e.g. media/templates)

Schedule the dump (cron or a systemd timer), and practice a restore on a scratch machine before you need it.

