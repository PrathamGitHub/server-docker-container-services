# Remark42 Service Guide

This folder runs Remark42 as a standalone Docker Compose service behind an external nginx reverse proxy.

## Current Deployment Topology

- Public URL: `https://comment.beservices.in`
- Reverse proxy: external nginx
- nginx upstream target: `http://<host-ip>:8083`
- Docker mapping: host `8083` -> container `8080`
- App data: `./var` mounted to `/srv/var`

## Files In This Folder

- `docker-compose.yml`: runtime service definition
- `.env`: service environment variables
- `var/`: persistent data (DB, images, avatars, backups)

## Quick Start / Restart

Run from this folder:

```bash
docker compose pull
docker compose up -d
```

Check status and logs:

```bash
docker compose ps
docker compose logs -f remark
```

Health checks:

```bash
curl -I http://127.0.0.1:8083/web/
curl http://127.0.0.1:8083/api/v1/ping
```

Note: `/` returns `404` by design in Remark42. Use `/web/` and `/api/v1/ping` to test availability.

## Environment Variables You Actually Need

Required:

- `REMARK_URL`: public URL of this service (must be HTTPS if SSL terminates at nginx)
- `SECRET`: random long string for JWT signing

Configured in this setup:

- `AUTH_ANON=true`: enables Anonymous sign-in option
- `AUTH_EMAIL_ENABLE=true`: enables Email sign-in option
- `ADMIN_PASSWD`: enables admin basic auth endpoint features
- `ADMIN_SHARED_ID`: comma-separated list of user IDs with full Admin UI permissions

Optional OAuth providers (enable one or more for social login):

- `AUTH_GITHUB_CID` + `AUTH_GITHUB_CSEC`
- `AUTH_GOOGLE_CID` + `AUTH_GOOGLE_CSEC`
- plus any others supported by Remark42

Email provider prerequisites:

- `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`
- Usually use `SMTP_STARTTLS=true` with port `587`
- `AUTH_EMAIL_FROM` should be a valid sender mailbox

## How To Get Access To Admin UI

Admin UI controls are shown only for users listed in `ADMIN_SHARED_ID`.

### Step 1: Sign in

- Open your comment widget page.
- Click **Sign In**.
- Use Anonymous (enabled now) or an OAuth provider (if configured).

### Step 2: Discover your Remark42 user ID

- After login, click your username in the comment UI.
- Remark42 expands user details and shows your full ID.
- Example ID format:
  - `anonymous_john_doe`
  - `github_<hash>`

### Step 3: Add your ID to `.env`

Set `ADMIN_SHARED_ID` in `.env`.

Single admin:

```env
ADMIN_SHARED_ID=anonymous_john_doe
```

Multiple admins:

```env
ADMIN_SHARED_ID=anonymous_john_doe,github_ef0f706a79cc24b17bbbb374cd234a691a034128
```

### Step 4: Restart service

```bash
docker compose up -d --force-recreate
```

### Step 5: Verify

- Refresh your site page (hard refresh recommended).
- Admin controls should appear in the comments UI.

If admin controls still do not appear:

- Confirm your exact ID in `ADMIN_SHARED_ID` (no extra spaces)
- Confirm container received env var:

```bash
docker exec remark42 env | grep ADMIN_SHARED_ID
```

- Check startup logs for admin/auth lines:

```bash
docker compose logs --tail=100 remark
```

## Reverse Proxy (nginx) Essentials

Your nginx block for `comment.beservices.in` should proxy to host port `8083` and pass forward headers.

Typical minimum headers:

- `Host $host`
- `X-Real-IP $remote_addr`
- `X-Forwarded-For $proxy_add_x_forwarded_for`
- `X-Forwarded-Proto https`

## Common Issues

1. Sign-in dropdown has no options
- Cause: no auth provider configured
- Fix: set `AUTH_ANON=true` and/or add OAuth provider credentials

2. Service is up but browser shows unreachable
- Cause: wrong host-to-container port mapping
- Fix: keep `8083:8080`

3. Getting `404` on service root
- Cause: expected for `/`
- Fix: test `/web/` instead

4. Admin controls missing after successful login
- Cause: user ID not present in `ADMIN_SHARED_ID`
- Fix: add exact ID and recreate container

## Operations and Maintenance

Backup data volume:

```bash
tar -czf remark42-var-$(date +%F).tgz var/
```

View API config snapshot:

```bash
curl -s http://127.0.0.1:8083/api/v1/config | jq .
```

## Security Notes

- Rotate `SECRET` if it has ever been shared.
- Use a strong `ADMIN_PASSWD` and avoid reusing passwords.
- Prefer OAuth providers for identity trust, even if Anonymous remains enabled.
- Limit server firewall exposure so only nginx/public edge paths are reachable as intended.
