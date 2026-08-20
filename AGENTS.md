# AGENTS.md

## Cursor Cloud specific instructions

### What this repo is

This repository is a single **Home Assistant Community Add-on: UniFi Controller** (`unifi/`).
It is not a normal application with source code and a dev server. It packages
Ubiquiti's UniFi Controller as a Docker image built on `ghcr.io/hassio-addons/ubuntu-base`
using `s6-overlay` + `bashio`. There are **no unit/integration tests** and **no package
manager / lockfile** — the only "code" is the `Dockerfile`, add-on manifests
(`unifi/config.json`, `unifi/build.json`), and Bash/execline runtime scripts under
`unifi/rootfs/`.

The developer workflow is therefore: **run the lint suite** and **build the Docker image**.
Both mirror `.github/workflows/ci.yaml` (the source of truth for lint/build commands).

### Dev tooling (already installed in the base environment)

`shellcheck`, `yamllint`, `hadolint`, `prettier`, and `mdl` (Ruby markdownlint) plus Docker +
buildx are preinstalled. `prettier` lives in `~/.npm-global/bin` and `yamllint` in
`~/.local/bin`; both are added to `PATH` via `~/.bashrc`.

### Running lint (matches CI jobs in `.github/workflows/ci.yaml`)

Run from the repo root:

- Shellcheck: `SHELLCHECK_OPTS="-s bash" shellcheck -s bash unifi/rootfs/etc/cont-init.d/unifi.sh unifi/rootfs/etc/services.d/unifi/run`
- YAMLLint: `yamllint .`
- JSON: `shopt -s globstar; cat **/*.json | jq '.'`
- Prettier: `prettier --check "**/*.{json,js,md,yaml}"`
- MarkdownLint: `mdl .`

Gotcha: `mdl .` reports pre-existing `MD013` (line length) / `MD007` findings in
`README.md` and `unifi/DOCS.md`. Those files have not changed since 2021 and the pinned
CI action (`actionshub/markdownlint@2.0.2`) tolerates them; the local `mdl` (0.18.x) is
stricter. Do not "fix" these unless that is the actual task.

### Docker (needed to build/run the add-on)

Docker runs in docker-in-docker mode. The daemon is **not** started automatically — start it
once per session and use `sudo docker`:

```
sudo dockerd    # run in a persistent tmux session; leave it running
```

(`/etc/docker/daemon.json` is set to the `fuse-overlayfs` storage driver and iptables is
switched to `iptables-legacy` — required for DinD in this VM.)

### Building the add-on image — KNOWN BREAKAGE (time-decay, not an env bug)

The CI `build` step is:

```
sudo docker build \
  --build-arg BUILD_FROM=ghcr.io/hassio-addons/ubuntu-base/amd64:6.2.1 \
  --build-arg BUILD_ARCH=amd64 \
  -t local/unifi:dev ./unifi
```

This **currently fails** at the `apt-get install` step with e.g.
`E: Version '2.2.4-1ubuntu1.4' for 'gnupg2' was not found`. The `Dockerfile` pins exact
Ubuntu 18.04 (bionic, now EOL) package versions plus a MongoDB 3.4 EOL apt repo and an old
pinned UniFi `.deb`. The EOL bionic archive now only serves superseded versions (e.g.
`gnupg2=2.2.4-1ubuntu1.6`), so the exact pins no longer resolve. This is upstream time-decay
in repo content untouched since 2021, **not** a problem with the environment. Do not bump the
pins unless updating them is the explicit task.

### Exercising the running product without building from source

To see the actual UniFi Controller product, run this add-on's **published** image standalone
(mount `/data`, expose `8443`):

```
mkdir -p /tmp/unifi-data /tmp/unifi-backup
echo '{"log_level":"info"}' > /tmp/unifi-data/options.json
sudo docker run -d --name unifi-test \
  -v /tmp/unifi-data:/data -v /tmp/unifi-backup:/backup \
  -p 8443:8443 -p 8080:8080 ghcr.io/hassio-addons/unifi/amd64:edge
```

The web UI is at `https://localhost:8443` (self-signed cert; redirects to `/setup/`).
Startup takes ~15-60s; check readiness with `curl -sk https://localhost:8443/status`
(returns `{"meta":{"rc":"ok","up":true,...}}`). In the first-run wizard, use
**"Advanced Setup" -> "Skip"** to create a local admin without a Ubiquiti cloud account.
