# Bilibili provider for Music Assistant

[![CI](https://github.com/MartinMC97/bili-music-assistant-provider/actions/workflows/ci.yml/badge.svg)](https://github.com/MartinMC97/bili-music-assistant-provider/actions/workflows/ci.yml)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

**English** | [简体中文](README.zh-CN.md)

An unofficial [Music Assistant](https://music-assistant.io) music provider that turns the audio
track of [Bilibili](https://www.bilibili.com) videos into playable tracks.

The provider is read-only and streaming-only: it never downloads media, never modifies your
Bilibili account and never bypasses memberships or paid content. It is intended for personal use;
please follow Bilibili's terms of service.

> Status: alpha. The provider targets the Music Assistant 2.10 stable line. It is not affiliated
> with or endorsed by Bilibili or the Music Assistant project.

## Features

- **Search** the Bilibili video index and get playable tracks. Titles are cleaned of noise tags,
  results are filtered by duration (60–900 seconds by default), de-duplicated and sorted by
  popularity.
- **Direct lookup** by a full `BV...` id or `av<id>`. A video that belongs to an UP collection
  also returns that collection in the playlist section. See
  [Search entry points](#search-entry-points).
- **DASH playback** — AAC 64/132/192 kbps, Hi-Res FLAC or Dolby, depending on the account's
  entitlements and the quality ceiling configured on the provider. Streams are handed to ffmpeg
  with the `Referer`, `Origin` and desktop `User-Agent` headers the CDN requires.
- **Sign-in options**: QR code (recommended), a manual `SESSDATA` cookie (plus `DedeUserID` for
  favorites), or anonymous. An expired credential degrades to anonymous instead of breaking the
  provider.
- **Favorite folders** as read-only playlists (login required, pagination handled), including
  Bilibili audio (`au`) entries. Non-playable entries such as bangumi/OGV are skipped.
- **Home rows and browsing**: music chart, new releases, regional music chart and favorites.
- **UP collections** (合集 / UGC season) exposed as playlists — see
  [UP collections as playlists](#up-collections-as-playlists).
- **Bilibili audio** (`au` tracks) plays through the dedicated audio API. That endpoint usually
  offers a single bitrate, so the DASH quality options do not apply to audio tracks.

## Search entry points

Everything is explicit: a query that is not one of the forms below is an ordinary keyword search.

| Query | Result |
|---|---|
| `晴天 周杰伦` | Keyword search of the Bilibili video index → single-part hits as tracks, multi-part hits as playlists (duration filter, de-duplication, sorted by play count; see below). |
| `BV1xx411c7mD` (a full 12-character BV id) | Single-part video: one track. Multi-part video: a playlist with one track per part (see below). If it belongs to an UP collection, the collection is returned next to it. |
| `av170001` | The same by numeric `aid`. |
| `https://www.bilibili.com/video/BV1xx411c7mD` | A pasted video URL, treated the same as the BV id. |
| `BSEASON:7817533` (also `bseason:`) | The UP collection with that id, as a playlist. |
| `https://space.bilibili.com/3546851714271831/lists/7817533?type=season` | The same, from a pasted collection link. The older `channel/collectiondetail?sid=<id>` link works too. |
| `UP:3546851714271831` (or the UP's space URL `https://space.bilibili.com/3546851714271831`) | Every collection of that UP, as playlists. |

Notes:

- A bare number is never read as a collection id, so it cannot collide with a song title.

### Multi-part videos

A multi-part video (多 P) that appears in search becomes a **playlist** named after the video:
its parts are numbered tracks with their own titles and durations, and **Play all** queues
every part in order. The parts remain ordinary tracks, so each one can be played on its own,
added to the queue or favorited.

- Direct lookup (`BV`/`av` id or a pasted video URL) already fetches the view payload.
  Keyword search inspects the cached view of each shortlisted hit to spot multi-part videos,
  so its first search costs one cached view per hit; repeat searches are fast.
- A Tracks-only search (or a direct lookup when only tracks are requested) keeps the
  first-part single track. The 60–900 s keyword duration filter still applies to the video's
  total duration, so very long compilations only show up via a direct BV/av/URL lookup.
- Favorite folders, UP collections, recommendations, browse and the UP artist page keep one
  first-part single track per video; they cannot nest a playlist. Open the playlist through
  search to choose another part.
- The UP artist page's Top tracks lists one first-part single per multi-part video seen for
  that UP in the current session, ordered by the video's play count (ties keep their
  first-seen order; unknown counts sort last; Bilibili blocks the UP upload listing).

## Requirements

| Component | Requirement |
|---|---|
| Music Assistant | 2.10.7 or newer. 2.11.0 is the current stable release (2026-12-16); 2.10.16 is the final 2.10 release. |
| `music-assistant-models` | 1.1.205 or newer (bundled with Music Assistant) |
| Development | Python 3.14 and Docker (the dev container provides Music Assistant and ffmpeg) |

Music Assistant 2.11 and newer install the provider from the **Marketplace** (community catalog);
it has been listed since 2026-12-05 as version `0.1.0`.
Music Assistant 2.10.x has no Marketplace: pull the image published for the current 2.10 release
or build it with the repository's Dockerfile.

The provider is not a PyPI package. Music Assistant only discovers providers that live in
`music_assistant/providers/<domain>/`; the Marketplace does that copy for you on 2.11, and the
Dockerfile does it for 2.10.

## Installation

A complete step-by-step guide is in **[docs/INSTALL.md](docs/INSTALL.md)** (currently Chinese
only). The short version:

### From the Marketplace (Music Assistant 2.11+)

Music Assistant 2.11 adds a **Marketplace** with a community catalog. **Bilibili** is listed
there as version `0.1.0` (admitted 2026-12-05); see
**[docs/MARKETPLACE.md](docs/MARKETPLACE.md)** for the listing and release process.

The community catalog is opt-in. Open **Settings → Marketplace**, enable the community catalog
and accept that its entries are checked against the rules but not tested or supported by the
Music Assistant team. **Bilibili** then appears with a **Community** badge (and an **Alpha**
stage badge); add it like any other music source. Music Assistant downloads the release from
GitHub, installs its requirements in a folder of its own and updates it when a new version is
published. Marketplace installs need Music Assistant 2.11 or newer.

### Music Assistant 2.10.x — use the published image or build it yourself

Music Assistant 2.10.16 (2026-12-10) fixes security issues in the JSON library it uses. An image
with that base and this provider is published on GHCR:

```yaml
services:
  music-assistant:
    image: ghcr.io/martinmc97/music-assistant:2.10.16-bili-b109357
```

- Public package, no registry login needed; multi-architecture (`linux/amd64`, `linux/arm64`).
- The tag is `<ma-version>-bili-<7-character commit>`; `latest` currently points to the same
  2.10.16 image.
- Images are built on demand by the manual `docker-publish.yml` workflow, not on every push.
- Older images (`2.10.15-bili-dec1137`, …) remain pullable; switch to the 2.10.16 image to get the
  security fix. Update with `docker compose pull music-assistant && docker compose up -d`.

#### Option A — build the image yourself

```bash
git clone https://github.com/MartinMC97/bili-music-assistant-provider.git bilibili-ma-provider
cd bilibili-ma-provider

# MA_VERSION selects the upstream base image; 2.10.16 is the current 2.10 release.
docker build -f docker/Dockerfile --build-arg MA_VERSION=2.10.16 \
  -t music-assistant:2.10.16-bili .
```

Then replace the `image:` of your existing service with `music-assistant:2.10.16-bili` and keep
the rest of the configuration. The Dockerfile copies the provider into Music Assistant's provider
directory, installs `segno==1.6.6`, and keeps the official entrypoint.

`docker/compose.build.yml` does the same thing in one step for a throw-away instance:

```bash
docker compose -f docker/compose.build.yml up -d
```

#### Option B — drop it into a running container (quick test)

```bash
./scripts/install_docker.sh music-assistant   # container name; defaults to "music-assistant"
```

This copies the provider into the container and restarts it. The copy is lost when the container
is re-created or the image is updated, so build the image for a persistent 2.10 installation.

#### Option C — bare metal / virtualenv

```bash
/path/to/ma-venv/bin/python scripts/install_venv.py
```

Run this with the Python interpreter of the Music Assistant environment. The script copies
`providers/bilibili` into that interpreter's `music_assistant/providers` directory and never
downloads anything. Music Assistant upgrades overwrite the package directory, so re-run the
script afterwards.

### After installing

On Music Assistant 2.10, restart it and open **Settings → Providers → Add Provider → Bilibili**.
On 2.11, add the provider from **Settings → Marketplace** and choose a sign-in method there. QR
login is recommended because it also grants access to your favorite folders; anonymous mode works
for search and playback.

Home Assistant OS does not provide a way to inject providers into the Music Assistant add-on, so
the add-on installation is not supported for 2.10 — see [docs/INSTALL.md](docs/INSTALL.md). The
2.11 add-on installs the provider from the Marketplace like any other server.

### Updating

- **Marketplace (2.11+):** Music Assistant updates installed community providers by itself
  (Settings → Marketplace → Installed).
- **2.10.x image:** `docker compose pull music-assistant && docker compose up -d`; build it again
  with the same command when you change code.

Provider updates do not touch the `/data` volume. Music Assistant migrates its own database at
start-up, so back up the data directory before upgrading Music Assistant itself.

## Configuration

All options live in the provider settings; credentials are collected by the setup flow.

| Option | Default | Description |
|---|---|---|
| Audio quality ceiling | `auto` | Best stream the account allows. FLAC and Dolby require a premium membership; AAC 192/132/64 kbps are also available. |
| Minimum duration | 60 s | Keyword-search results shorter than this are dropped. `0` disables the lower bound. |
| Maximum duration | 900 s | Keyword-search results longer than this are dropped (hour-long mixes, courses). `0` disables the upper bound. |
| Search result limit | 20 | Maximum number of tracks returned per search (1–50). |
| Probe CDN before playback | on | Sends a 1 KB range request to the preferred CDN host and falls back to a backup host when it fails. |
| Manual SESSDATA cookie | empty | Fallback sign-in when QR login is unavailable; `DedeUserID` is also required to read favorite folders. |

Sign-in methods:

| Method | What it enables |
|---|---|
| QR code | Full login: higher quality where entitled, favorite folders. Requires `segno`; the 2.10 image bundles it and the Marketplace installs it as a requirement. |
| Manual `SESSDATA` + `DedeUserID` | Same as QR login, without the optional dependency. |
| Anonymous | Search, charts and playback at anonymous quality; no favorite folders. |

## UP collections as playlists

A Bilibili "collection" (合集, `ugc_season`) is a curated group of videos made by an UP owner.
The provider maps it to a Music Assistant **playlist**. Collections are explicit-only — they never
show up in a keyword search unless you ask for one:

| Entry point | What happens |
|---|---|
| `BSEASON:7817533` | Opens the collection with that id. |
| `https://space.bilibili.com/3546851714271831/lists/7817533?type=season` | Paste a collection link (`channel/collectiondetail?sid=` links work too). |
| `UP:3546851714271831` (or the UP's space URL) | Lists all collections of that UP. |
| Search for `BV1FMsn6REhn` | If the video belongs to a collection, both the track and the collection are returned. |

Collections appear in the **Playlists** section of the search results. Their tracks are paginated
(100 per page), so a 169-video collection loads in two pages.

Known limitations:

- Collections only — "series" lists (`type=series`) and full UP upload lists are not supported.
- Collection tracks play as-is: the search duration filter is not applied, so long mixes work.
- Collections are not added to the Music Assistant library; open them from search or by id.
- A bare numeric id is not treated as a collection, to avoid colliding with track names.

## Known limitations

- No lyrics.
- Multi-part videos are playlists only in search (direct lookup, and keyword search when
  playlists are requested). Tracks-only search, favorite folders, UP collections,
  recommendations/browse and the UP artist page keep one first-part single track per video;
  open the playlist through search to choose another part.
- UP owners are exposed as artists, but Bilibili blocks the UP upload listing: the artist page
  lists one first-part single per multi-part video already fetched for that UP in the current
  session (not the loose parts) and makes them playable, without extra requests.
- No bangumi/OGV episodes; those entries are skipped in favorite folders.
- Only UP collections are exposed: "series" lists are not supported, and full UP upload lists are
  blocked by Bilibili's anti-abuse limits (in practice rarely reachable).
- Keyword search returns single-part tracks and multi-part playlists; playlists also come from
  explicit collection/UP queries, favorite folders and direct multi-part video lookups.
- Bilibili audio (`au`) tracks usually offer a single bitrate, so FLAC/Dolby options only apply
  to video DASH streams.
- Content availability and quality depend on region, account entitlements and Bilibili's
  anti-abuse limits. Playback URLs expire after a few hours, so a fresh one is resolved for
  every playback.
- The provider never writes to your Bilibili account: favorite folders stay read-only.

## Repository layout

```text
providers/bilibili/   # the provider itself (Music Assistant domain: bilibili)
tests/               # unit tests and recorded API fixtures
docker/              # isolated dev server and image build
scripts/             # development, installation and live E2E helpers
docs/                # contracts, installation guide, plans and dev log
artifacts/           # working notes and code reviews
```

## Local development

The dev container runs an isolated Music Assistant instance and mounts the source tree, so it
never touches an existing installation:

```bash
# Start the isolated server on http://localhost:18095 (data in .dev-data/)
docker compose -f docker/compose.dev.yml up -d

# Restart after source changes and follow the logs
./scripts/dev.sh
```

Create an admin account on first start at <http://localhost:18095>, then add the **Bilibili**
provider in Settings → Providers.

The dev compose mounts the provider into the Music Assistant package inside the container. The
mount path follows the image's Python version (`.../lib/python3.14/site-packages/music_assistant/`);
update it if you change the base image.

Run the same checks as upstream (tool versions are pinned in `pyproject.toml`):

```bash
docker exec -w /workspace bilibili-ma-dev /app/venv/bin/ruff check providers tests
docker exec -w /workspace bilibili-ma-dev /app/venv/bin/ruff format --check providers tests
docker exec -w /workspace bilibili-ma-dev /app/venv/bin/python -m mypy
docker exec -w /workspace bilibili-ma-dev /app/venv/bin/codespell providers tests scripts docs README.md README.zh-CN.md
docker exec -w /workspace bilibili-ma-dev /app/venv/bin/python scripts/check_provider_conventions.py
docker exec -w /workspace bilibili-ma-dev /app/venv/bin/python -m pytest -q
```

`.pre-commit-config.yaml` mirrors these checks locally (`pre-commit install`).

### Live end-to-end checks

These scripts hit the real Bilibili API and CDN (plus ffmpeg) and are not part of the unit suite:

```bash
docker exec -w /workspace bilibili-ma-dev /app/venv/bin/python scripts/e2e_stream.py
docker exec -w /workspace bilibili-ma-dev /app/venv/bin/python scripts/e2e_collections.py
docker exec -w /workspace bilibili-ma-dev /app/venv/bin/python scripts/e2e_audio.py
```

Unit tests mock the network. The live integration tests are opt-in:
`RUN_LIVE=1 python -m pytest -m live tests/integration/`.

## Credits

- [**HanversionOvO/BiliMusic**](https://github.com/HanversionOvO/BiliMusic) — reference for
  Bilibili endpoint behavior, WBI signing, QR login, DASH audio selection and title-cleaning
  ideas.
- [**music-assistant/server**](https://github.com/music-assistant/server) — the provider API,
  `StreamDetails` and the streaming playback model.
- **The public Bilibili web API** — video/audio endpoints and the playback protocol.

> BiliMusic currently has no `LICENSE` file. It was used as a reference for interface behavior
> and algorithms only; no source code was copied. If upstream adds a license, or you believe a
> part of this implementation is too close to theirs, please open an issue and we will adjust or
> rewrite it.

## License

[Apache-2.0](LICENSE); copyright and attribution details are in [NOTICE](NOTICE).

This is an **unofficial project** with no affiliation, authorization or endorsement from
Bilibili. The Apache-2.0 license grants rights to this code only, not to the Bilibili name, logo
or trademarks.

## Disclaimer

This project does not bundle any audio or video content. It is intended for learning, research
and personal use. Follow your local laws and the platform's terms of service, and do not use it
to infringe copyright or bypass platform restrictions.
