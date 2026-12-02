# arch-delugevpn (fork of binhex/arch-delugevpn)

Deluge app image on top of arch-int-vpn. This is the image the Synology NAS runs.

## Changes vs upstream (binhex/arch-delugevpn @ a8814f7)

- Dockerfile: `FROM ghcr.io/dazzxxx/arch-int-vpn:latest`; `image.source` label points at this fork.
- Workflows: binhex's release/manual workflows removed (they also built the
  `libtorrentv1` branch); replaced by `build.yml`, which builds `master` only.
- The VPN bug fixes live in arch-int-vpn (see its CLAUDE.md); nothing app-level changed.
- README.md: binhex's retirement warning replaced by a fork notice (credits
  binhex, links his archive announcement); `docker run` examples use
  `ghcr.io/dazzxxx/arch-delugevpn`.

## Deploying on the NAS

Image: `ghcr.io/dazzxxx/arch-delugevpn:latest`. Container settings (env vars,
ports, `/config`, `/data` volume mappings, NET_ADMIN, etc.) are unchanged from
binhex's image; switching is an image swap that keeps the same volume mappings.

## Image chain

All three are forks of binhex's repos (GPL-3; keep `LICENSE` and the
`org.opencontainers.image.authors="binhex"` label). binhex archived his VPN
images; his registry images are removed on 1 March 2027. This fork chain builds
everything into the owner's own registry so nothing depends on `ghcr.io/binhex`.

| Repo (github.com/DazzXXX/...) | Built FROM | Image |
|---|---|---|
| arch-base | `scratch` (downloads Arch bootstrap tarball) | `ghcr.io/dazzxxx/arch-base` |
| arch-int-vpn | `ghcr.io/dazzxxx/arch-base:latest` | `ghcr.io/dazzxxx/arch-int-vpn` |
| arch-delugevpn | `ghcr.io/dazzxxx/arch-int-vpn:latest` | `ghcr.io/dazzxxx/arch-delugevpn` |

Image names on ghcr must be lowercase (`dazzxxx`, not `DazzXXX`).
Only amd64 is built (target: Synology NAS, DSM, kernel 4.4, PIA over OpenVPN
with `STRICT_PORT_FORWARD=yes`). arm64 build paths are left in the scripts but unused.

Remotes in local clones: `origin` = the fork, `upstream` = binhex.

## Build (GitHub Actions)

`.github/workflows/build.yml` (identical in all three repos) replaces binhex's
workflows, which used his reusable templates and secrets and pushed to his
Docker Hub / Quay / GHCR. It:

- runs on `workflow_dispatch` (inputs: `tag`, blank = `YYYYMMDD01`; `latest`,
  default true) and on any tag push;
- builds `linux/amd64` only, with `provenance: false` (plain manifest, for
  Synology's older docker engine);
- pushes `ghcr.io/dazzxxx/<repo>:<tag>` and `:latest` using `GITHUB_TOKEN`;
- passes build args `APPNAME` (repo name minus `arch-`) and `RELEASETAG`
  (the tag; only recorded in `/etc/image-build-info`, any value works).

**Build order: arch-base -> arch-int-vpn -> arch-delugevpn.** Each build pulls
the previous image's `:latest`, so wait for one to finish before starting the
next. There is no automatic chaining (that would need a PAT secret).

Rebuild everything, e.g. to pick up new Arch packages / Deluge / OpenVPN:

```bash
gh workflow run build.yml -R DazzXXX/arch-base       # wait for success
gh workflow run build.yml -R DazzXXX/arch-int-vpn    # wait for success
gh workflow run build.yml -R DazzXXX/arch-delugevpn
gh run watch -R DazzXXX/<repo>                       # follow a run
```

Or push a tag: `git tag 2026120101 && git push origin 2026120101`.

One-time setup (already needed for the first build):
- Actions must be enabled on each fork (GitHub disables them on new forks).
- The ghcr packages should be **public** (package settings -> visibility), so the
  next build in the chain and the NAS can pull without credentials. If kept
  private, each downstream repo needs read access granted in the upstream
  package's settings, and the NAS needs a PAT with `read:packages`.
- Pushing workflow file changes needs a `gh` token with the `workflow` scope
  (`gh auth refresh -s workflow`).

## Known external build-time dependencies (not in the registry)

- `binhex/scripts` (GitHub, master, unpinned): `arch-base` install.sh downloads
  `refresh.sh`, which clones it to `/usr/local/bin/system`; `refresh.sh`,
  `upd.sh`, `github.sh` etc. come from there. Fetched at **build time only**.
  If binhex deletes or breaks that repo, builds fail: fork it and change the
  URL in `arch-base/build/common/root/install.sh` (and `refresh.sh`'s clone URL).
- Arch Linux mirrors (unpinned, so each rebuild gets current packages),
  Yelp/dumb-init releases, rofl0r/microsocks, crates.io (boringtun-cli), 7-zip.org.

## Rules for changes

- Keep patches minimal and reviewable; no behaviour changes beyond the documented ones.
- Run `shellcheck` on changed shell scripts (repo has `.shellcheckrc` in arch-int-vpn);
  compare against upstream's output, which already has warnings.
- Never write PIA credentials into any file, commit or log.
- Syncing with upstream (if binhex ever pushes again): `git fetch upstream &&
  git merge upstream/master`, then re-check the FROM lines and workflows.
