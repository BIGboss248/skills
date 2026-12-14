---
name: docker-hardened-base-images
description: >-
  Start every Docker build from a Docker Hardened Image (dhi.io) instead of an
  upstream distro tag or `-slim`. Use when writing or editing a Dockerfile,
  choosing a base image, packaging an app into a container, or wiring image
  builds in CI.
---

# Docker Hardened Base Images

Every container starts from a hardened base. The decision happens at the first
`FROM` line, not at the end of a security review.

## Non-negotiables

- No `FROM node:22`, no `-slim`, no `-alpine` from Docker Hub for anything the
  DHI catalog publishes. A base image is a `dhi.io/<image>:<tag>` reference, or a
  mirror of one.
- Every stage is hardened. Build stages use the `-dev` tag; the stage you ship
  uses the runtime tag.
- When no DHI exists for the image, say so and pin the upstream image by digest.
  Never downgrade silently to `:latest` or a floating `-slim`.

## Variants

| Tag | User | Shell | Package manager | Use |
| :-- | :-- | :-- | :-- | :-- |
| `<ver>-<os>` runtime | nonroot (1000) | no | no | final stage, production |
| `<ver>-<os>-dev` | root | yes | yes | deps, build, compile |
| `...-fips`, `...-stig`, `...-fips-dev` | per variant | per variant | per variant | compliance builds only |

- Tags encode version, OS, and compliance: `22-alpine`, `22-alpine-dev`,
  `22-debian13`, `24-alpine3.24-fips-dev`.
- There is no `slim`. `node:22-slim` has no DHI twin; choose `22-debian13` or
  `22-alpine`.

## Registries

- **Community**: `dhi.io/<image>:<tag>`. Requires `docker login dhi.io` even for
  public images, so a CI build without that step fails on pull, not on the
  Dockerfile.
- **Select / Enterprise**: mirror the repository to your org and use
  `<org>/<image>:<tag>`, which authenticates with the normal registry login. Make
  the registry an `ARG` so a mirror can replace `dhi.io` without editing every
  `FROM`.

## Find the right image

1. Browse the catalog at <https://hub.docker.com/hardened-images/catalog>.
2. Confirm the tag exists before you write it. Definitions are public under
   `image/<name>/<os>/<config>.yaml` in
   <https://github.com/docker-hardened-images/catalog>, and the catalog's Images
   tab lists user, shell, and package manager per variant.
3. Pin the digest when the build must be reproducible.

## What breaks on a hardened runtime

| Upstream habit | What happens | Do instead |
| :-- | :-- | :-- |
| `RUN mkdir … && chown …` in the final stage | no shell | create the directory in the build stage and `COPY --chown=` it |
| `apk add` / `apt-get install` in the final stage | no package manager | install in the `-dev` stage, copy the artifact |
| `USER root` | cannot gain root back | never; the runtime is already nonroot |
| `CMD ["server.js"]` | tries to exec the file | `CMD ["node", "server.js"]` — no entrypoint and the default command is bare `node` |
| port below 1024 | nonroot cannot bind | 3000, 8080 |
| healthcheck via `curl` or `CMD-SHELL` | no shell, no curl | HTTP probe from the platform, or a probe binary in the image |
| `COPY` without `--chown` | files land root-owned, app cannot write | `--chown=node:node` |
| `corepack enable` assumed | may be absent | use the `npm`/`yarn`/`pnpm` the variant ships, and verify before relying on it |

## Verify, do not assume

```bash
docker login dhi.io
docker image inspect dhi.io/node:22-alpine \
  --format 'user={{.Config.User}} shell={{index .Config.Labels "com.docker.dhi.shell"}}'
docker run --rm dhi.io/node:22-alpine sh -c 'echo shell'   # must fail
docker build -f prod/Dockerfile -t app:local .
docker scout compare --to dhi.io/node:22-alpine app:local
```

- The runtime variant must report a nonroot user and no shell.
- `docker scout compare` prints the CVE and package-count delta against the old
  base. That delta is the point of the change; report it.

## Worked example

A multi-stage Next.js build on DHI, where the runtime-stage ownership is handled
in the build stage:
[Dockerfile.template](../../nextjs/nextjs-dev-setup/resources/templates/Dockerfile.template).

## Definition of Done

- [ ] No `FROM` line pulls from Docker Hub for a component DHI publishes.
- [ ] Build stages use `-dev`; the shipped stage uses runtime.
- [ ] No `RUN`, `USER root`, or package install in the final stage.
- [ ] The build needs only `docker login dhi.io`, or the org mirror, to pull.
- [ ] Any fallback is pinned by digest, with a one-line comment naming the date
      and the missing DHI image.
