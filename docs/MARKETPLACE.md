# Community catalog listing

This provider is prepared for the
[community catalog](https://github.com/music-assistant/community-catalog) of Music Assistant
2.11. This page records how the listing works, what is needed to publish a release, and the state
of the submission.

> Status (2026-12-18): **listed.** Version `0.1.0` was admitted on 2026-12-05
> ([issue #116](https://github.com/music-assistant/community-catalog/issues/116),
> [PR #117](https://github.com/music-assistant/community-catalog/pull/117)) and is offered on
> the `2.11`, `beta` and `nightly` channels. Music Assistant 2.11.0 reached stable on
> 2026-12-16, so the listing is now available to 2.11 stable servers.

## How the Marketplace works

- Music Assistant 2.11 adds a **Marketplace** and a core `community_catalog` controller. The
  community catalog is opt-in: an administrator enables it in the Marketplace and accepts that
  its entries are checked against the rules, but not tested or supported by the Music Assistant
  team.
- The list of third-party providers lives in the separate
  [community-catalog](https://github.com/music-assistant/community-catalog) registry, not in the
  server repository. The registry generates one index per channel and publishes it at
  `https://catalog.music-assistant.io/v1/<channel>.json`. A server reads the index of its own
  channel: `nightly`, `beta`, and one per stable minor version.
- Installing a provider means: download the GitHub release archive of the commit the registry
  lists, verify its content hash, unpack the provider folder, resolve and install the
  `manifest.requirements` (wheels only, linux amd64 and arm64) into a folder of the server's own,
  and register the provider with `ProviderTier.COMMUNITY`. Music Assistant keeps installed
  versions updated, can roll back a version that fails to load, and stops loading a provider the
  registry blocks or withdraws.
- Every release is checked automatically on each channel: the manifest, the requirements and
  loading the provider in the server image of that channel. An AI reading compares the release
  against the [community catalog rules](https://github.com/music-assistant/.github/blob/main/COMMUNITY_CATALOG_RULES.md).
  A registry maintainer decides once, at admission, what the provider does.

More details:

- [Building a provider](https://developers.music-assistant.io/providers/building-a-provider/)
- [What a provider needs](https://github.com/music-assistant/community-catalog/blob/main/MAINTAINING.md#what-a-provider-needs)
- [Community catalog rules](https://github.com/music-assistant/.github/blob/main/COMMUNITY_CATALOG_RULES.md)

## What this repository provides

| Item | Value |
|---|---|
| Provider folder | `providers/bilibili` (domain `bilibili`, last path part is the domain) |
| Manifest | `type: music`, `stage: alpha`, `requirements: ["segno>=1.6.6"]`, `support_url`, `provides: ["artist", "track", "playlist"]` |
| License | Apache-2.0; the repository is public and not archived |
| Icon | `icon.svg` (270 bytes), accepted by the registry icon rules |
| CI | `tests` on Music Assistant 2.10.16, `tests (MA 2.11)` and the community catalog check job |
| First release | `v0.1.0`, a published (non-prerelease) GitHub release |

The catalog check runs on every pull request through
[`check-provider.yml`](https://github.com/music-assistant/community-catalog/blob/main/.github/workflows/check-provider.yml):

```yaml
catalog:
  name: Catalog checks
  uses: music-assistant/community-catalog/.github/workflows/check-provider.yml@main
  with:
    folder: providers/bilibili
    channel: 2.11
```

The `2.11` channel of the registry currently runs the beta server image. It moves to
`ghcr.io/music-assistant/server:2.11` when Music Assistant 2.11 is released.

## Admission record

| Requirement | State |
|---|---|
| Public repository with an open source licence GitHub recognises | ✅ Apache-2.0, public, not archived |
| Valid `manifest.json` (≤ 16 KiB, ≤ 10 codeowners, ≤ 50 requirements) | ✅ accepted by the 2.11 models and the catalog check |
| Free `domain` (`bilibili`) | ✅ not in `reserved_domains.json`, not in the registry's `providers/` |
| Provider folder `providers/bilibili` | ✅ last path part is the domain |
| Requirements available as wheels for linux amd64 and arm64 | ✅ `segno>=1.6.6` is a `py3-none-any` wheel; the 2.11 server ships 1.6.6 |
| `icon.svg` at most 5 KB and only drawing | ✅ 270 bytes |
| Published GitHub release (not a draft or pre-release) | ✅ [`v0.1.0`](https://github.com/MartinMC97/bili-music-assistant-provider/releases/tag/v0.1.0), commit [`5911b60`](https://github.com/MartinMC97/bili-music-assistant-provider/tree/5911b60c489d5b434d0d55e09bf13b4e4370e096) |
| Submitter owns the repository or is a code owner | ✅ `@MartinMC97` |
| Rules: no download/export, no bypass, no data sent elsewhere | ✅ streaming only, only `bilibili.com` hosts, no file writes, no telemetry |
| Checks on `2.11`, `beta` and `nightly` | ✅ passed 2026-12-06 |
| Reading of the release against the rules | ✅ passed (`0.1.0`, read in full) |
| Registry entry and published index | ✅ `providers/bilibili`, `latest: 0.1.0`, status `listed` |

## Releasing a version

1. Merge the changes to `main`.
2. Publish a GitHub release (not a draft and not a pre-release) whose tag is the version, for
   example:

   ```bash
   git tag -a v0.1.0 -m "v0.1.0"
   git push origin v0.1.0
   gh release create v0.1.0 --title "v0.1.0" --generate-notes
   ```

   The release tag does not build an image: the image workflows were removed when 2.10 reached
   its final release.
3. The registry checks the new release on the next nightly run and offers it on every channel it
   passes. A release that fails, or a version that stops loading later, is reported in one issue
   per provider on the registry repository, mentioning the manifest's code owners; the newest
   version that still passes stays `latest`.

The provider version and the release tag are not stored in `manifest.json`; the tag is the
version. `stage: alpha` shows the **Alpha** badge in the Marketplace.

## How it was admitted (for reference)

1. The [Submit a provider](https://github.com/music-assistant/community-catalog/issues/new?template=submit-provider.yml)
   form was filled in with repository `MartinMC97/bili-music-assistant-provider`, folder
   `providers/bilibili`, no tag prefix and no "moving from the server" box
   ([issue #116](https://github.com/music-assistant/community-catalog/issues/116)).
2. The automated checks ran on the `2.11`, `beta` and `nightly` channels and all passed; Claude
   read the release against the rules and passed it.
3. A registry maintainer merged the "Admit bilibili" pull request
   ([#117](https://github.com/music-assistant/community-catalog/pull/117)), which added
   `providers/bilibili/provider.json`; the release pipeline then recorded `0.1.0`.

After admission, releasing a new version only needs a new GitHub release; no form again.

Things that do need the form
[Report or change a provider](https://github.com/music-assistant/community-catalog/issues/new?template=report-provider.yml):
changing the repository, the provider folder or the tag prefix, withdrawing the provider, or
being listed again after a block.

## Maintenance notes

- Keep `segno` aligned with the server's own copy. The manifest uses `segno>=1.6.6` instead of an
  exact pin so a server that moves to a newer `segno` does not make the community dependency
  resolution clash.
- The `catalog` CI job runs the same checks as the registry on every pull request, so a broken
  release is caught before it is tagged.
- A provider whose tests fail on a channel is dropped from that channel's index. The tests on the
  2.11 line run in CI for that reason.
- Distribution: Music Assistant 2.10.x uses the self-built Docker image (`docker/Dockerfile`);
  2.11.x and newer install from the Marketplace. The image build workflows are removed, so a
  release no longer triggers a container build.
