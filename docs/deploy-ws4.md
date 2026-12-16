# Running PLI on ws4

ws4 is MayetSoft's shared production server (MayetCo-fr/infrastructure, `servers/ws4/`). PLI runs there at `pli.pm`, its own domain for the site and the mail, behind the shared Caddy, and is deployed from the `prod` branch by ws4's deploy script. The server-side steps (clone, `/etc/deploy/pli.conf`, Caddy site) are in that repository's runbook, `docs/runbooks/deploiement-ws4.md`. This page is what PLI itself needs.

## The stack

`docker-compose.yml` plus `compose.ws4.yaml`, chosen by `COMPOSE_FILE` in `.env`:

- **`pli`**, the web app, joins the external `edge` network as `pli-app`; Caddy proxies `pli.pm` to `pli-app:8000`; `www.pli.pm` and the earlier `pli.mayetsoft.fr` redirect to it.
- **`pli-scheduler`** runs the minute tick (open, close, reveal) on the stack's own network.
- **`pli-data`**, one SQLite volume shared by both.

## `.env`

From `.env.example`, with:

| Variable | Value |
|---|---|
| `PLI_HOST` | `pli.pm` |
| `PLI_PEPPER` | `python3 -c "import secrets; print(secrets.token_hex(32))"`, once, kept nowhere else |
| `PLI_COHORT_ID` | the default community's id, created below |
| `PLI_SMTP_*` | Scaleway Transactional Email (TEM), message retention disabled (HANDOFF §4, §7): host `smtp.tem.scaleway.com`, port 587; user = the Scaleway Project ID of the TEM domain, password = an IAM API secret key allowed to send with TEM |
| `PLI_MAIL_FROM` | an address at `pli.pm`, the domain verified in TEM |
| `PLI_MAIL_WEBHOOK_TOKEN` | `python3 -c "import secrets; print(secrets.token_hex(32))"` |
| `PLI_COMPANY_*` | the legal identity shown on `/legal/*` |
| `COMPOSE_FILE` | `docker-compose.yml:compose.ws4.yaml` (uncomment) |

`PLI_BUILD_COMMIT` is written by the deploy script.

## After the first deploy

The default community at `/` exists once it is created, inside the running container:

```sh
cd /opt/pli
sudo docker compose exec pli python -m pli.cli create-cohort --id <PLI_COHORT_ID> --label "<label>" --domains <domain> --min-cohort 100
```

Until then `/` shows the landing page, which is also what the deploy script's health check reads (`/about`).

## Invariants on ws4

- **No backup of `pli-data`.** ws4's backup to the NAS must exclude this volume by name (`pli_pli-data`). If the file is lost mid-round, the round is void.
- **No access log.** The shared Caddy logs no requests unless a site's block asks for it; `pli.caddy` must never gain a `log` directive.
- **Mail never goes through Mailcow or a server's own Postfix.**
