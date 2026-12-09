# Deploying CDKG

How to stand up the app, the ingestion panel and the Ladybug Explorer on a
server of your own. Everything runs in Docker on one machine, deployed by
[Kamal](https://kamal-deploy.org) from GitHub Actions on every code push to
`main`. How the system works is in `CLAUDE.md`; this file covers only setup.

## 1. A server

- Linux, reachable over SSH with a key, with Docker installed and usable by the
  SSH user. Kamal installs nothing else on it: it runs its own proxy
  (kamal-proxy) for HTTPS.
- About 2 GB of memory or more, and 10 GB of free disk.
- Ports 80 and 443 open to the internet.

A small x86 VPS (about €5 a month at Hetzner and similar) works as is.

Oracle Cloud's Always Free ARM machine also works, but needs two changes:
`builder.arch: arm64` in `config/deploy.yml`, and a build on an ARM runner
(`runs-on: ubuntu-24.04-arm` for the deploy job in
`.github/workflows/deploy.yml`), because emulating ARM on GitHub's x86
runners is very slow. Ladybug and BAML both publish ARM Linux wheels; check
that the Explorer image (`ghcr.io/ladybugdb/explorer`) has an ARM build before
relying on it.

## 2. A container registry

A Docker Hub account (a free one is fine). Kamal pushes the built image to
`<username>/cdkg` and the server pulls it from there. Use an access token as
the password.

## 3. DNS

Point two names at the server's address:

- the app's domain (for example `cdkg.example.org`), and
- `explorer.` under it (`explorer.cdkg.example.org`), unless you set
  `EXPLORER_DOMAIN` to something else.

kamal-proxy gets a Let's Encrypt certificate for each name on first deploy, so
both must resolve to the server itself. With Cloudflare, use "DNS only" (grey
cloud); proxying through Cloudflare works afterwards only in "Full (strict)"
mode.

## 4. The GitHub App

The ingestion service publishes each new talk to this repository, on the
branch `ingest/auto` behind one pull request, "Automated transcript ingestion".
It authenticates as a GitHub App:

- Install the App on this repository only, with **Contents** and **Pull
  requests** set to read and write.
- Protect `main` (Settings → Branches), so the App can only reach it through
  its pull request.

`GITHUB_REPO` in `config/deploy.yml` names the repository the service clones
and publishes to; it must be the one the App is installed on.

## 5. Repository secrets

Settings → Secrets and variables → Actions → New repository secret.

| Secret                                               | What it is                                                                                    |
|------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| `SERVER_IP`                                          | the server's address                                                                          |
| `SSH_USER`, `SSH_PORT`                               | SSH login (for example `root`, `22`)                                                          |
| `SSH_PRIVATE_KEY`                                    | a private key whose public half is in the server's `authorized_keys`                          |
| `CDKG_DOMAIN`                                        | the app's domain, without `https://`                                                          |
| `KAMAL_REGISTRY_USERNAME`, `KAMAL_REGISTRY_PASSWORD` | the Docker Hub account and token                                                              |
| `GOOGLE_API_KEY`                                     | Gemini. Use a paid key: a free one allows 20 requests a day per model                         |
| `CDKG_GITHUB_APP_ID`, `CDKG_GITHUB_APP_PRIVATE_KEY`  | the App's ID and private key (the PEM as is, or base64 on one line)                           |
| `ADMIN_USER`, `ADMIN_PASSWORD`                       | HTTP login for the ingestion panel. Never leave the password empty: empty turns the login off |
| `HEYSUMMIT_API_TOKEN`                                | optional: refreshes the conference programme from HeySummit                                   |
| `SUPADATA_API_KEY`                                   | optional: fetches captions when YouTube refuses them to the server                            |

Anyone with write access to the repository can run a workflow that reads these,
including the SSH key. Give write access accordingly.

## 6. First deploy

Push to `main` (or run the Deploy workflow by hand from the Actions tab). The
workflow runs the test suite, builds the image, and deploys. On first boot:

- the app builds the graph from the committed data (no LLM calls; a few
  minutes);
- the ingestion container clones `GITHUB_REPO` into its volume.

Then:

- the app is at `https://<CDKG_DOMAIN>`;
- the panel is at `https://<CDKG_DOMAIN>/ingestion`.

`kamal deploy` never starts accessories, so the Explorer needs one command, run
once from a machine with this repository,
[Kamal](https://kamal-deploy.org/docs/installation/) and a root `.env` filled
from `.env.example`:

```bash
set -a; source .env; set +a
kamal accessory boot explorer
```

It is then at `https://explorer.<CDKG_DOMAIN>`. After changing its block in
`config/deploy.yml`, run `kamal accessory reboot explorer`.

## 7. Check it

- The app's caption under the title shows the talk count and when the graph
  was built.
- In the panel, Advanced → "Publish to GitHub" says whether publishing is
  configured, and "Test Gemini" whether the key works.
- "Refresh channel" fills the sheet from YouTube.

Pushes that change only data (`Transcripts/**` and the three JSON files under
`src/kuzu/`, which is what the bot's pull request carries) skip the deploy, so
merging talks never restarts the service.
