# Beta builds

Every push to the `uat` branch (the integration branch changes land on before
they're tagged and released on `main`) automatically builds and publishes a
**beta** track, so you can try upcoming changes on your own server ahead of a
real release. Beta builds pass the same test suite (pytest/ruff/mypy,
vitest/tsc/eslint) as a tagged release, but they're pre-release code — expect
rougher edges than a version tagged on `main`, and don't run them somewhere
that matters if something breaks.

There's no PyPI beta channel — `pip`/`pipx install collapsarr` always installs
the latest **stable** release. Beta is Docker-tag or manual-wheel only, as
described below.

## Docker

\`\`\`yaml
services:
  collapsarr:
    image: odxnsson/collapsarr:beta
    container_name: collapsarr
    ports:
      - "8282:8282"
    volumes:
      - ./config:/config
      - /path/to/media:/media
    environment:
      - PUID=1000
      - PGID=1000
    restart: unless-stopped
\`\`\`

- `odxnsson/collapsarr:beta` — rolling tag, always the most recent `uat` push.
- `odxnsson/collapsarr:beta-<short-sha>` — immutable tag for one specific
  build, e.g. `odxnsson/collapsarr:beta-e831dbe`. Use this if you want to pin
  to a build you've verified rather than floating with every `uat` push, or
  to roll back to a known-good beta after a bad one.

\`\`\`bash
docker compose pull && docker compose up -d
\`\`\`

## Bare-metal / pipx

Beta builds aren't published to PyPI, so `pipx install collapsarr` won't see
them. Instead, grab the wheel directly from a beta build's
[GitHub Pre-release](https://github.com/JovinJovinsson/Collapsarr/releases):

1. Open the [Releases page](https://github.com/JovinJovinsson/Collapsarr/releases)
   and find the entry tagged `beta-<short-sha>` marked **Pre-release** (these
   sort by recency; the most recent one is the latest `uat` push). It won't
   ever be marked "Latest" — that badge is reserved for real semver releases.
2. Download the `.whl` attached to that release.
3. Install it:

   \`\`\`bash
   pipx install ./collapsarr-*.whl
   # or, upgrading an existing install:
   pipx install --force ./collapsarr-*.whl
   \`\`\`

The version number will look like `0.1.0+beta.e831dbe` — the `+beta.<sha>`
suffix is a local version segment so it's never confused with a real PyPI
release, and tells you exactly which commit it was built from.

## Going back to stable

- **Docker:** switch the image tag back to `odxnsson/collapsarr:latest` (or a
  specific version tag) and `docker compose up -d` again.
- **Bare-metal:** `pipx install --force collapsarr` reinstalls the latest
  stable release from PyPI over the beta build.

See the main [README](https://github.com/JovinJovinsson/Collapsarr#readme) for
general install/configuration docs.