# Community catalog listing

This provider is prepared for the
[community catalog](https://github.com/music-assistant/community-catalog) of Music Assistant
2.11. This page records how the listing works and what is needed to publish a release.

> Status: the repository is prepared, but the provider is **not listed yet**. The first release
> (`v0.1.0`) and the submission are made once Music Assistant 2.11 is released as stable.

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
| CI | `tests` on Music Assistant 2.10, `tests (MA 2.11 beta)` and the community catalog check job |
| First release | `v0.1.0`, a published (non-prerelease) GitHub release |

The catalog check runs on every pull request through
[`check-provider.yml`](https://github.com/music-assistant/community-catalog/blob/main/.github/workflows/check-provider.yml):

```yaml
catalog:
  name: Catalog checks
  uses: music-assistant/community-catalog/.github/workflows/check-provider.yml@main
  with:
    folder: providers/bilibili
    channel: beta
```

## Releasing a version

1. Merge the changes to `main`.
2. Publish a GitHub release (not a draft and not a pre-release) whose tag is the version, for
   example:

   ```bash
   git tag -a v0.1.0 -m "v0.1.0"
   git push origin v0.1.0
   gh release create v0.1.0 --title "v0.1.0" --generate-notes
   ```

   The provider release tags are not used by the image workflow: images are built from `main`
   and by `upstream-stable.yml`.
3. The registry checks the new release on the next nightly run and offers it on every channel it
   passes. A release that fails, or a version that stops loading later, is reported in one issue
   per provider on the registry repository, mentioning the manifest's code owners; the newest
   version that still passes stays `latest`.

The provider version and the release tag are not stored in `manifest.json`; the tag is the
version. `stage: alpha` shows the **Alpha** badge in the Marketplace.

## Submitting for admission (the step after the first release)

Do this once Music Assistant 2.11 is released as stable:

1. Open the [Submit a provider](https://github.com/music-assistant/community-catalog/issues/new?template=submit-provider.yml)
   form.
2. Fill in:
   - Repository: `MartinMC97/bili-music-assistant-provider`
   - Folder: `providers/bilibili`
   - Tag prefix: leave empty
   - Moving from the server: leave unchecked
   - Tick both confirmations and submit.
3. The automated checks appear as a comment on the issue. When every check passes, a registry
   maintainer reviews the provider against the rules and decides.
4. A merged "Admit bilibili" pull request adds the `provider.json`; the next nightly release
   pipeline adds the checked release to the indexes.

The submitter must own the repository or be a code owner in the manifest of its latest release.
After admission, releasing a new version only needs a new GitHub release.

## Maintenance notes

- Keep `segno` aligned with the server's own copy. The manifest uses `segno>=1.6.6` instead of an
  exact pin so a server that moves to a newer `segno` does not make the community dependency
  resolution clash.
- The `catalog` CI job runs the same checks as the registry on every pull request, so a broken
  release is caught before it is tagged.
- A provider whose tests fail on a channel is dropped from that channel's index. The tests on the
  `beta` line run in CI for that reason.
- While 2.11 is in beta the `catalog` CI job uses channel `beta`. Once 2.11 is released, switch it
  to channel `2.11` (the `channels.json` entry moves to the stable server image), or keep both
  channels in a matrix.
