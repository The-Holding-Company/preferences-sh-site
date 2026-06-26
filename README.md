---
id: 57b6b404-dfbc-4bfa-9530-e769319166c0
slug: preferences-sh-landing-page
entity: holdingco
---

# preferences-sh-site

Static marketing + product site for [preferences.sh](https://preferences.sh),
the universal preferences manifest for the agentic web. Declares the schema,
publishing options, and consumption flow; positions preferences.sh as the
fourth leg of the User Agency Web alongside
[about-me.md](https://about-me.md), [username.md](https://username.md),
and [finger.md](https://finger.md).

## Layout

- `public/index.html` — the page
- `public/styles.css` — the styles (indigo palette, mirrors classify.md skeleton)
- `public/llms.txt` — agent-readable summary
- `public/robots.txt`, `public/sitemap.xml` — SEO
- `deploy/docker-compose.yml` — nginx + Traefik (`traefik_net`, letsencrypt resolver)
- `deploy/nginx.conf` — config (HTML/TOML no-cache, assets aggressive-cache, `/healthz`)

## Deploy

```bash
cd ~/Docker/preferences.sh
docker compose -f ~/github/The-Holding-Company/preferences-sh-site/deploy/docker-compose.yml up -d
```

Or symlink the deploy file into `~/Docker/preferences.sh/` for parity with
the other static-site stacks and `docker compose up -d` from there.

### DNS prerequisites

`preferences.sh` is a standalone TLD (not under `*.holdingco.com` or
`*.chrisbergeron.com`), so the existing wildcard cert does **not** cover it.

1. **Public DNS** — at Namecheap, point `preferences.sh` (and `www`) at the
   public IP that fronts Traefik.
2. **Cert** — Traefik's `letsencrypt` cert resolver will mint a cert on first
   request via HTTP-01. Confirm `acme.json` has an entry before announcing.
3. **LAN DNS** — add `/etc/dnsmasq.d/preferences-sh.conf` on the pi-hole
   (`gpserver`) mapping `preferences.sh` and `www.preferences.sh` to
   `192.168.42.108` so LAN clients reach Traefik directly.

## Editing

Both `public/index.html` and `public/styles.css` are bind-mounted read-only
into the container. Edits in the repo are picked up on the next request.

## Family

| Domain | Question it answers |
|---|---|
| [about-me.md](https://about-me.md) | Who are you? |
| [username.md](https://username.md) | Where are you? |
| [finger.md](https://finger.md) | Is this really you? |
| **preferences.sh** | **How do you want to be treated?** |
| [prioritizr.app](https://prioritizr.app) | Which agent acts? |
| [classify.md](https://classify.md) | What kind of thing is this? |

## Tracking

Linear: see the User Agency Web initiative
[a828ebe5](https://linear.app/holdingco11/initiative/a828ebe5).
