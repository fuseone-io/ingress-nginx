# ingress-nginx — maintenance fork (NGINX bumped)

Maintenance fork of [kubernetes/ingress-nginx](https://github.com/kubernetes/ingress-nginx),
kept alive after the upstream project was archived, to carry a **newer, patched
NGINX** on top of a known controller release during migration off this controller.

> This repository's `main` is the **maintained line**, not an upstream mirror.
> The original upstream tree is tracked via the `upstream` remote and its tags.

## Support policy

This fork is maintained for **one single purpose**: to keep **this one release
alive** — controller **v1.15.1** rebuilt on a patched **NGINX 1.30.9** — with
security patches, as a bridge while we migrate away from this controller.

- Only **`main`** and the latest **`v1.15.1-fuseone.N`** image are maintained (currently `v1.15.1-fuseone.2`).
- **Previous controller/NGINX versions are NOT supported.** We do not backport to,
  rebuild, or accept issues for any other version.
- No upstream-style guarantees. Provided **as-is, no warranty**. If you choose to
  use it, pin to our image digests and track `main` for patch bumps.
- This is a stopgap, not a destination — it exists only until the migration completes.

## What changed vs `controller-v1.15.1`

Minimal, generic delta on top of the upstream `controller-v1.15.1` tag:

| Change | From | To |
|---|---|---|
| `images/nginx/rootfs/build.sh` `NGINX_VERSION` | 1.27.1 | **1.30.9** (stable; carries the Nov/2026 HTTP/2 fixes and the Dec/2026 security release) |
| `images/nginx/TAG` | v2.2.9 | v1.30.9-fuseone.1 |
| `NGINX_BASE` | registry.k8s.io/…/nginx | ghcr.io/fuseone-io/ingress-nginx/nginx:v1.30.9-fuseone.1 |
| `images/nginx/rootfs/patches/` | 34 patches (`-1.27.1-`) | **33 patches rebased to 1.30.9** |
| `build.sh` `get_src` | no checksum verification | **sha256 verified for the NGINX core tarball** (fail closed) |

### Dropped patches (2)
- `19_*log_escape_non_ascii` — conflicts with an upstream log-bounds change in 1.30.x; cosmetic (log escaping). Left out for now; revisit if needed.
- `28_*CVE-2025-23419` — **already fixed upstream in 1.30.7** (fix landed in 1.27.4 / 1.26.3), so the backport is redundant.

The other 32 ingress patches were rebased onto 1.30.7 (git 3-way), then carried to 1.30.9 (applied with zero fuzz, regenerated without offsets), and verified to
apply cleanly in sequence; the NGINX base compiles with the full module set
(lua, geoip2, modsecurity, otel, brotli, njs, http/2, http/3, stream).

## Images (GHCR, public)

- `ghcr.io/fuseone-io/ingress-nginx/nginx:v1.30.9-fuseone.1` — patched NGINX base
- `ghcr.io/fuseone-io/ingress-nginx/controller:v1.15.1-fuseone.2` — controller (non-chroot)

### History

| Controller image | NGINX | Notes |
|---|---|---|
| `v1.15.1-fuseone.2` | 1.30.9 | Dec/2026 security release: CVE-2026-137663, CVE-2026-141128, CVE-2026-141132, CVE-2026-141133, CVE-2026-141135, CVE-2026-141138 (+ 1.30.8: CVE-2026-132779) |
| `v1.15.1-fuseone.1` | 1.30.7 | initial fork; unsupported |

## Rebasing patches to a new NGINX version (reproducible)

```sh
# A = vanilla <old>, patched = A + images/nginx/rootfs/patches/*, B = vanilla <new> (parent A)
git rebase --onto B A patched    # resolves offsets; stops only on real conflicts
# then regenerate images/nginx/rootfs/patches/*.patch from each commit (git show)
```

## Build

```sh
# 1) NGINX base
make -C images/nginx push REGISTRY=ghcr.io/fuseone-io/ingress-nginx
# 2) controller (compiles the Go binary, then image FROM NGINX_BASE)
make build
make image REGISTRY=ghcr.io/fuseone-io/ingress-nginx
docker push ghcr.io/fuseone-io/ingress-nginx/controller:$(cat TAG)
```

CI (`.github/workflows/fuseone-build.yml`) does both on push to `main` and pushes to GHCR.

## Upstream docs

Everything else (configuration, annotations, Helm chart) follows upstream:
<https://kubernetes.github.io/ingress-nginx/>. Upstream README preserved at
[`README.upstream.md`](README.upstream.md).
