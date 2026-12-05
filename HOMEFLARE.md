# Diffinery on Homeflare

A fork of [codician-team/diffinery](https://github.com/codician-team/diffinery)
whose deploy scripts also work against Homeflare. `main` is upstream's `main`
plus a few commits, each one droppable or fit to send upstream on its own:

- `CLOUDFLARE_API_BASE_URL` and `CLOUDFLARE_CONTAINER_REGISTRY` in the scripts,
  with Cloudflare's API and registry as the defaults.
- The Homeflare deploy described below, skipping the steps that need Cloudflare
  itself.
- `scripts/setup.sh` reading the `/login` page before matching it: `curl | grep -q`
  fails under `pipefail` when grep stops early.
- `CONTAINER_MAX_INSTANCE_TYPE` in `scripts/render-config.mjs`, for a machine smaller than Cloudflare's
  ([Container sizes](#container-sizes)).

Rebase onto upstream when it moves:

```sh
git remote add upstream https://github.com/codician-team/diffinery.git
git fetch upstream && git rebase upstream/main
```

## How it works

[Homeflare](https://github.com/jason-s13r/homeflare) runs Workers on your own machines (celld) behind a
Cloudflare-compatible API. These scripts deploy to it when `CLOUDFLARE_API_BASE_URL` points at that API,
which `homeflare-wrangler run` sets, along with `CLOUDFLARE_CONTAINER_REGISTRY` (Homeflare's registry) and a
`docker` command on your Podman.

On another API than Cloudflare's, `scripts/setup.sh` and `scripts/bootstrap.sh` skip what needs Cloudflare
itself:

| Skipped | What it means |
| --- | --- |
| Zone check | The hostname is a Homeflare custom domain, not a route in a Cloudflare zone. |
| R2 lifecycle rules | Logs, artifacts, archives and exports don't age out by themselves. |
| Email Sending setup and its event subscription | Onboard the sending domain in Cloudflare yourself (Homeflare relays email through it with `HOMEFLARE_EMAIL=cloudflare`). Bounces and complaints don't reach the suppression list. |
| Turnstile widget | Make one in the Cloudflare dashboard and pass its keys: `TURNSTILE_SITE_KEY` and `TURNSTILE_SECRET`. Without them open sign-up and anonymous security reports stay off. |
| Cloudflare Access | Email recovery and the `/auth/access` first sign-in stay off. Passkeys work. |

## Deploy

Put the settings in a file outside the repository (it holds the Turnstile secret), for example
`~/.config/homeflare/diffinery.env`, readable by you only:

```sh
CLOUDFLARE_ACCOUNT_ID=<Homeflare's account id>
DIFFINERY_DOMAIN=git.homeflare.example.com
MAIL_DOMAIN=example.com
BOOTSTRAP_ADMINS=you@example.com
TURNSTILE_SITE_KEY=0x4AAA...
TURNSTILE_SECRET=0x4AAA...
```

`MAIL_DOMAIN` is a domain onboarded to Email Sending in your Cloudflare account. Homeflare's account id is
in the Dashboard, or from `GET /client/v4/accounts`. Then, from the repository:

```sh
homeflare-wrangler --env-file ~/.config/homeflare/diffinery.env run scripts/setup.sh --yes
```

`homeflare-wrangler` reads the Homeflare API token from `~/.config/homeflare/wrangler.env` and sets
`CLOUDFLARE_API_BASE_URL` itself. Run it again to update.

### Container sizes

celld reserves each running container's whole instance type: a large runner (`standard-4`) books 12 GiB
and 4 vCPUs, so a few at once fill a home machine. celld starts a container only while the running ones'
reservations fit its container budget (`CELLD_CONTAINER_MEMORY_MB` in Homeflare's `homeflare.env`; 80% of
the machine's memory by default); past it, a job waits for one to finish. For more jobs at once, raise that
budget (reservations are caps, rarely all used), or make the containers smaller:

```sh
CONTAINER_MAX_INSTANCE_TYPE=standard-3   # in diffinery.env: no container above 2 vCPUs / 8 GiB
```

Every container class above it (large and medium runners, imports) then runs on it, with its vCPUs too:
`standard-2` is 1 vCPU and 6 GiB, so builds slow down. Unset, each class keeps `wrangler.jsonc`'s type.

## The first administrator

Without Access, the first account comes from open sign-up, which needs Turnstile and email. Deploy once with
`"SIGNUP": "open"` under `vars` in `apps/diffinery/wrangler.jsonc`, sign up at `https://<host>/signup` with an
address in `BOOTSTRAP_ADMINS`, add a passkey, then remove `SIGNUP` and deploy again.
