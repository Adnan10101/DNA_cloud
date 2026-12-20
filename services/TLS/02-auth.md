# Putting an app behind authentik

A repeatable checklist for protecting any app with the authentik instance on the Linode (see `README.md` under authentik service). Users must log in with authentik before nginx forwards anything to the app.

### *Follow this guide to be able to expose apps with auth using Authentik*

---

```
Browser ─► nginx on Linode (<app>.dna-server.com)
              │ 1. auth_request ─► authentik embedded outpost (127.0.0.1:9000)
              │      not logged in → 302 to auth.dna-server.com, then back
              │      logged in     → 200 + X-authentik-* headers
              └─ 2. proxy_pass ─► the app (over WireGuard)
```

Worked example values (DNA Air): `air.dna-server.com`. Replace the placeholders for each new app.

| Placeholder | Meaning | DNA Air example |
|---|---|---|
| `APP_HOST` | public hostname | `air.dna-server.com` |
| `APP_UPSTREAM` | where the Linode reaches the app | `http://10.0.0.70:5005` |
| `AUTH_HOST` | authentik hostname | `auth.dna-server.com` |

---

## 0. Pick the method

| Method | Use when |
|---|---|
| **Forward auth (Proxy Provider)** | The app has no login of its own, or you want login enforced before any request reaches it. Recommended default. |
| **OIDC (OAuth2/OpenID Provider)** | The app handles login itself and supports OIDC. nginx does not use `auth_request` here. |

The rest of this document covers forward auth.

## 1. DNS and TLS

- Add a DNS record for `APP_HOST` pointing at the Linode (via Cloudflare).
- Make sure the Let's Encrypt certificate covers `APP_HOST` (wildcard or listed).

## 2. In authentik

1. **Groups** (Directory → Groups): create the groups you need, e.g. `dna-air-admins`. Add users to them.
2. **Provider** (Applications → Providers → Create → **Proxy Provider**):
   - Mode: **Forward auth (single application)**
   - External host: `https://APP_HOST` (ex: https://air.dna-server.com) (must exactly match the URL users visit)
3. **Application** (Applications → Applications → Create): name/slug for the app, provider = the one above.
4. **Outpost** (Applications → Outposts → edit **authentik Embedded Outpost**):
   - Add the new application to its selected applications
   - Configuration must contain `authentik_host: https://AUTH_HOST`
5. **Access control**: open the application → Policy / Group / User Bindings.
   - No bindings = every authenticated user can access the app.
   - Any binding = only those users/groups can. Bind every group that should have access (admins and normal users).
   - Use the **Check Access** tab to test a user.

Check the outpost endpoint on the Linode:

```bash
curl -i http://127.0.0.1:9000/outpost.goauthentik.io/ping      # expect 204
```

## 3. nginx server block

Create `/etc/nginx/sites-enabled/<app>`:

```nginx
server {
    listen 443 ssl;
    server_name APP_HOST;

    ssl_certificate     /etc/letsencrypt/live/dna-server.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/dna-server.com/privkey.pem;

    # authentik sends large headers/cookies
    proxy_buffers 8 16k;
    proxy_buffer_size 32k;

    # ---- anything not matched below requires an authentik login ----
    location / {
        proxy_pass <metal lb ip>;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        auth_request /outpost.goauthentik.io/auth/nginx;
        error_page 401 = @goauthentik_proxy_signin;
        auth_request_set $auth_cookie $upstream_http_set_cookie;
        add_header Set-Cookie $auth_cookie;

        auth_request_set $authentik_username $upstream_http_x_authentik_username;
        auth_request_set $authentik_groups   $upstream_http_x_authentik_groups;
        auth_request_set $authentik_email    $upstream_http_x_authentik_email;
        proxy_set_header X-authentik-username $authentik_username;
        proxy_set_header X-authentik-groups   $authentik_groups;
        proxy_set_header X-authentik-email    $authentik_email;
    }

    # ---- authentik outpost endpoints (must be on the app's own hostname) ----
    location /outpost.goauthentik.io {
        proxy_pass http://127.0.0.1:9000/outpost.goauthentik.io;
        proxy_set_header Host $host;
        proxy_set_header X-Original-URL $scheme://$http_host$request_uri;
        add_header Set-Cookie $auth_cookie;
        auth_request_set $auth_cookie $upstream_http_set_cookie;
        proxy_pass_request_body off;
        proxy_set_header Content-Length "";
    }

    location @goauthentik_proxy_signin {
        internal;
        add_header Set-Cookie $auth_cookie;
        return 302 /outpost.goauthentik.io/start?rd=$scheme://$http_host$request_uri;
    }
}
```

If the app uses websockets, add to `location /`:

```nginx
proxy_http_version 1.1;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection $connection_upgrade;
```

(`$connection_upgrade` is defined by the `map` described in `authentic readme.md`.)

Apply:

```bash
sudo nginx -t && sudo systemctl reload nginx
```


Only bypass endpoints whose own authentication you trust. A bypassed endpoint is effectively public.

## 4. Changes in the app

The app no longer needs its own login. nginx forwards the identity as headers:

| Header | Content |
|---|---|
| `X-authentik-username` | username |
| `X-authentik-email` | email |
| `X-authentik-groups` | group names separated by `\|` |

Example for FastAPI:

```python
from fastapi import Depends, HTTPException, Request

def require_user(request: Request):
    username = request.headers.get("x-authentik-username")
    if not username:
        raise HTTPException(status_code=401, detail="not logged in")
    groups = request.headers.get("x-authentik-groups", "")
    return {
        "username": username,
        "email": request.headers.get("x-authentik-email"),
        "groups": groups.split("|") if groups else [],
    }

def require_admin(user: dict = Depends(require_user)):
    if "dna-air-admins" not in user["groups"]:
        raise HTTPException(status_code=403, detail="admin only")
    return user
```

Remove any now-unused OIDC/session code (login/callback routes, `SessionMiddleware`, OIDC env vars, the OIDC library).

Logout URL for users: `https://APP_HOST/outpost.goauthentik.io/sign_out`.

## 6. Lock down the app

The app trusts `X-authentik-*` headers, so **nobody except the Linode may reach it directly**, or they could forge those headers and skip login.

- Bind the app to a private/WireGuard address only (not `0.0.0.0`).
- Firewall the app port to accept connections only from the Linode's WireGuard IP, e.g.:

```bash
sudo ufw allow from <linode-wg-ip> to any port 5005 proto tcp
sudo ufw deny 5005/tcp
```

(Adjust the port and make sure the allow rule comes before the deny rule. If the app runs in Docker, remember Docker bypasses `ufw`; use the `DOCKER-USER` chain or bind to the WireGuard IP.)

Check connectivity from the Linode:

```bash
ping <app-wg-ip>
curl -i APP_UPSTREAM/        # should reach the app (from the Linode only)
```

