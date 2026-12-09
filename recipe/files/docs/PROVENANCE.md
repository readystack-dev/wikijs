# Provenance — Wiki.js (`3.8.0-CE-ubuntu24.04-r3`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/requarks/wiki
- Revision built: `3.8.0` (commit `165912b3069771141e678bd34e4dcba8673d3c52`)
- Source tree: `6962dede438f6a3fa15c762a79573386069c3ab913c368e0b0ee460b25c7a59f` over 1571 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-node`; base image `ubuntu:24.04`
- Built with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796826552` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/wikijs:3.8.0-CE-ubuntu24.04-r3` — index digest `sha256:5191ae8f81a8275ca400693ff3c1fe656818ff5faf4216413824b6c13cd40f4e` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:45a1f373bb06a586efd00b71d4dfeba95d1d4f11b6acc55aa53e90a1d523c8e5` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/wikijs:3.8.0-CE-ubuntu24.04-r3`

## Pinned inputs, and why

- 22 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 1, image digests 1, language runtimes and toolchains 1, dependency versions readystack sets 9, pins in the kit's dockerfiles 3, readystack's build engine 1, dependencies upstream chose 2, services the release checks run beside 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-wikijs-3.8.0-CE-ubuntu24.04-r3.trail.json`, published beside this archive and signed with the release key (`ReadyStack-wikijs-3.8.0-CE-ubuntu24.04-r3.trail.json.sigstore`), and readable at https://readystack.dev/products/wikijs/trail/3.8.0-CE-ubuntu24.04-r3.

