# Wiki.js 3.8.0 — ReadyStack release `3.8.0-CE-ubuntu24.04-r3`

Generated 2026-12-09 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/wikijs:3.8.0-CE-ubuntu24.04-r3` (linux/amd64). Index digest `sha256:5191ae8f81a8275ca400693ff3c1fe656818ff5faf4216413824b6c13cd40f4e` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:45a1f373bb06a586efd00b71d4dfeba95d1d4f11b6acc55aa53e90a1d523c8e5` [`TARGET_DIGEST.txt`].
- **Upstream:** Wiki.js 3.8.0 built from source at `3.8.0` of https://github.com/requarks/wiki — upstream notes: https://github.com/requarks/wiki/releases/tag/3.8.0 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `wiki`.
- **Build:** `source-rebuild-node`, built offline with `--network=none`.
- **Supersedes:** ReadyStack release `3.8.0-CE-ubuntu24.04-r2`.

## What changed in this release

- Upstream version unchanged (3.8.0); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `fast-uri` at least `4.1.4` (shipped: `4.1.4`)
  - `undici` at least `7.30.1` (shipped: `7.30.1`)
  - `minimatch` at least `11.0.7` (shipped: `11.0.7`)
  - `ws` at least `8.23.0` (shipped: `8.23.0`)
  - `@intlify/shared` at least `11.4.22` (shipped: `11.4.22`)
- Wiki.js 3.8.0 is unchanged from the release this supersedes (3.8.0-CE-ubuntu24.04-r2); this release rebuilds it. Changes: libc6 moves from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.13 (CVE-2026-136270); libc-bin moves from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.13 (UBUNTU-CVE-2026-100290, UBUNTU-CVE-2026-115819, UBUNTU-CVE-2026-121758, UBUNTU-CVE-2026-124024, ...); libexpat1 moves from 2.6.1-2ubuntu0.8 to 2.6.1-2ubuntu0.9 (CVE-2026-139881, CVE-2026-141595, CVE-2026-141596, UBUNTU-CVE-2026-139881, ...). Settings, ports and data volumes are those of 3.8.0-CE-ubuntu24.04-r2: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-09)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `wiki` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/wikijs:3.8.0-CE-ubuntu24.04-r3` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:45a1f373bb06a586efd00b71d4dfeba95d1d4f11b6acc55aa53e90a1d523c8e5`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 3 of 3 use cases passed (18 authored, 3 kept in the suite; 15 not exercised, see below) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /_api/sites/current` (200), `GET /_api/locales` (200), `GET /_api/system/flags` (200); the suite checks nothing else.
- 15 further authored checks were not exercised and are not counted above: 15 needed credentials the build's check does not have (listed under Not exercised in `docs/validation/FAILED_TESTS.md`).

## Known issues

- **high** (ReadyStack package): CVE-2026-123158 in openssh-client 1:9.6p1-3ubuntu13.20 is on CISA's Known Exploited Vulnerabilities list — CVE-2026-123158 (https://alpinelinux.org/posts/2026-11-05-openssh-password-authentication-bypass/) [`RSD-wikijs-59cb467de4`] (carried from `3.2.0-CE-ubuntu24.04-r1`, recorded there as `RSD-wikijs-f15aba2d58`)
- **low** (ReadyStack package): The image refuses to start without ADMIN_PASS, although Wiki.js uses it only on the first start against an empty database [`RSD-wikijs-38ad5643eb`] (carried from `3.0.0-beta.685-CE-ubuntu24.04-r1`, recorded there as `RSD-wikijs-9d0079c960`)
- **low** (ReadyStack package): Docker Hub README: The README's Source changes (AGPL) line for this release still names only the version stamps and the lockfile version fields and omits the four dependency overrides in backend/package.json (the r1… [`RSD-wikijs-3b8c6c3200`] (carried from `3.6.1-CE-ubuntu24.04-r2`, recorded there as `RSD-wikijs-3104d4b5f3`)

## Defects fixed

- 15 problems found before release and fixed before it shipped (15 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/wikijs:3.8.0-CE-ubuntu24.04-r3
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

