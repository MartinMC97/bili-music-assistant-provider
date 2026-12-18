# 用于 Music Assistant 的 Bilibili Provider

[![CI](https://github.com/MartinMC97/bili-music-assistant-provider/actions/workflows/ci.yml/badge.svg)](https://github.com/MartinMC97/bili-music-assistant-provider/actions/workflows/ci.yml)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

[English](README.md) | **简体中文**

把 B 站视频的音轨接入 [Music Assistant](https://music-assistant.io) 的非官方音乐 provider。

本项目只做只读、流式播放：不下载媒体、不修改你的 B 站账号，也不绕过会员/付费内容。请仅用于个人用途，并遵守 B 站服务条款。

> 状态：alpha。provider 面向 Music Assistant 2.10 稳定版；与 Bilibili、Music Assistant 官方均无隶属或背书关系。

## 功能

- **搜索** B 站视频并映射为可播放曲目：清洗标题噪声词、按时长过滤（默认 60–900 秒）、去重并按播放量排序。
- **直达** 完整的 `BV...` 或 `av<数字>`：直接返回该视频的单条曲目；如果视频属于某个 UP 合集，搜索结果里会同时给出合集。见 [搜索入口](#搜索入口)。
- **DASH 播放**：AAC 64/132/192 kbps、Hi-Res FLAC 或 Dolby，取决于账号权益和 provider 里设置的音质上限。交给 ffmpeg 的流会带上 CDN 要求的 `Referer`、`Origin` 和桌面版 `User-Agent`。
- **登录方式**：扫码（推荐）、手填 `SESSDATA` cookie（读收藏夹还需要 `DedeUserID`），或匿名使用。凭据过期会自动降级为匿名，不会让 provider 失效。
- **收藏夹**（需要登录）作为只读播放列表同步（已处理分页），其中的 B 站音频（`au`）条目也会映射为可播放曲目；番剧/OGV 等不可播放条目会跳过。
- **首页推荐与浏览**：音乐榜单、新歌、分区音乐榜、收藏夹。
- **UP 合集**（合集 / UGC season）映射为播放列表，见下方 [UP 合集作为播放列表](#up-合集作为播放列表)。
- **B 站音频**（`au` 曲目）走音频专用接口；该接口通常只有单一码率，所以 DASH 音质选项对音频曲目不生效。

## 搜索入口

所有入口都是显式的：不属于下面形式的查询一律按普通关键词搜索处理。

| 查询 | 结果 |
|---|---|
| `晴天 周杰伦` | 关键词搜索 B 站视频索引 → 单 P 命中为曲目，多 P 命中为播放列表（按时长过滤、去重、按播放量排序；见下方「多 P 视频」）。 |
| `BV1xx411c7mD`（完整 12 位 BV 号） | 单 P 视频：单条曲目；多 P 视频：一个播放列表，每个 P 一条曲目（见下方「多 P 视频」）。如果它属于某个 UP 合集，结果里会同时给出合集。 |
| `av170001` | 同上，用数字 `aid`。 |
| `https://www.bilibili.com/video/BV1xx411c7mD` | 粘贴的视频链接，与 BV 号同等处理。 |
| `BSEASON:7817533`（小写 `bseason:` 也行） | 该 id 的 UP 合集，作为播放列表。 |
| `https://space.bilibili.com/3546851714271831/lists/7817533?type=season` | 同上，直接粘合集链接；旧版 `channel/collectiondetail?sid=<id>` 链接也支持。 |
| `UP:3546851714271831`（或该 UP 的空间链接 `https://space.bilibili.com/3546851714271831`） | 该 UP 的全部合集，作为播放列表。 |

说明：

- 纯数字不会被当成合集 id，避免和歌名混淆。

### 多 P 视频

多 P 视频只要出现在搜索里，就会变成一个以视频标题命名的**播放列表**：每个 P 是带编号、标题和时长的曲目，按原顺序排列，`Play all` 会依次播放全部 P。分 P 仍然是普通曲目，可以单独播放、加入队列或收藏。

- 直接查 BV/av 号或粘视频链接时本来就会调 `view`；关键词搜索会对候选命中逐条检查已缓存的 `view` 来判断是否多 P，所以首次搜索每个候选多一次已缓存的 `view` 请求，重复搜索很快。
- 只筛 Tracks 的搜索（或直接查找时只请求曲目）仍保持首 P 单集。关键词搜索的 60–900 秒时长过滤仍按视频总时长生效，所以超长合集只有直接搜 BV/av/链接才会出现。
- 收藏夹、UP 合集、推荐、浏览和 UP 艺人页里，一个视频仍只保留一条首 P 单集 Track（这些地方不能嵌套播放列表）；要选其它 P 请从搜索打开的播放列表里选。
- UP 艺人页的 Top tracks 每个多 P 视频只列一条首 P 单集（只列本次会话里已获取到的该 UP 视频），按视频播放量降序排列（同播放量保持首次出现顺序，未知播放量排后），不列散落的分 P（B 站拦截 UP 投稿列表）。

## 环境要求

| 组件 | 要求 |
|---|---|
| Music Assistant | 2.10.7 及以上。2.11.0 是当前 stable 版本（2026-12-16 发布）；2.10.16 是 2.10 的最终版本。 |
| `music-assistant-models` | 1.1.205 及以上（随 Music Assistant 一起安装） |
| 开发环境 | Python 3.14 和 Docker（dev 容器内自带 Music Assistant 与 ffmpeg） |

Music Assistant 2.11 及以上从 **Marketplace**（community catalog）安装本 provider；自 2026-12-05 起已上架，当前版本 `0.1.0`。2.10.x 没有 Marketplace，可以直接拉取当前 2.10 版本对应的镜像，或用仓库里的 Dockerfile 自己构建。

本 provider 不是 PyPI 包，MA 只会扫描 `music_assistant/providers/<domain>/` 下的目录；2.11 由 Marketplace 代劳，2.10 由 Dockerfile 完成。

## 安装

完整的分步说明见 **[docs/INSTALL.md](docs/INSTALL.md)**（中文）。简要版如下。

### 从 Marketplace 安装（Music Assistant 2.11+）

Music Assistant 2.11 新增了 **Marketplace**（应用市场），其中包含 community catalog（社区目录）。**Bilibili** 已上架，当前版本 `0.1.0`（2026-12-05 通过审核）；上架与发布流程见 **[docs/MARKETPLACE.md](docs/MARKETPLACE.md)**。

社区目录默认关闭。打开 **设置 → Marketplace**，启用社区目录，并确认「条目会按规则检查，但官方不测试、不提供支持、风险自担」。之后 **Bilibili** 会以 **Community** 徽章（以及 **Alpha** 阶段徽章）出现，像普通音乐源一样添加即可。Marketplace 安装需要 Music Assistant 2.11 及以上；2.10 没有 Marketplace，请用下面的方式。

### Music Assistant 2.10.x：使用预构建镜像或自己构建

Music Assistant 2.10.16（2026-12-10 发布）修复了 JSON 库的安全问题。对应基础镜像 + 本 provider 的镜像已发布到 GHCR：

```yaml
services:
  music-assistant:
    image: ghcr.io/martinmc97/music-assistant:2.10.16-bili-b109357
```

- 公开包，不需要登录；多架构（`linux/amd64`、`linux/arm64`）。
- 标签格式 `<ma-version>-bili-<7 位 commit>`；`latest` 当前也指向这个 2.10.16 镜像。
- 镜像只在手动触发 `docker-publish.yml` 时构建，不随 push 自动发布。
- 旧镜像（`2.10.15-bili-dec1137` 等）仍可拉取；要拿到安全修复请换到 2.10.16 镜像。升级：`docker compose pull music-assistant && docker compose up -d`。

#### 方式 A：自己构建镜像

```bash
git clone https://github.com/MartinMC97/bili-music-assistant-provider.git bilibili-ma-provider
cd bilibili-ma-provider

# MA_VERSION 决定上游基础镜像；2.10.16 是当前 2.10 版本
docker build -f docker/Dockerfile --build-arg MA_VERSION=2.10.16 \
  -t music-assistant:2.10.16-bili .
```

然后把 compose 里的 `image:` 换成 `music-assistant:2.10.16-bili`，其它配置保持不变。Dockerfile 会把 provider 复制进 MA 的 provider 目录、安装 `segno==1.6.6`，并保留官方 ENTRYPOINT。

只想临时起一个带 provider 的实例时，也可以一步完成：

```bash
docker compose -f docker/compose.build.yml up -d
```

#### 方式 B：塞进运行中的容器（快速试玩）

```bash
./scripts/install_docker.sh music-assistant   # 容器名，默认 music-assistant
```

脚本会把 provider 复制进容器并重启。容器重建或镜像更新后这份拷贝会丢失，长期使用请构建镜像。

#### 方式 C：裸机 / venv

```bash
/path/to/ma-venv/bin/python scripts/install_venv.py
```

用 MA 所在 Python 环境解释器运行。脚本只把 `providers/bilibili` 复制到该解释器的 `music_assistant/providers` 目录，不下载任何东西。MA 升级/重装会覆盖包目录，升级后需要重新运行一次。

### 安装完成之后

2.10 下重启 Music Assistant，打开 **Settings → Providers → Add Provider → Bilibili**；2.11 下从 **Settings → Marketplace** 添加，然后选择登录方式。推荐扫码登录，这样也能读取收藏夹；匿名模式可以搜索和播放。

Home Assistant OS 的 2.10 Add-on 没有注入 provider 的入口，因此不支持；2.11 的 Add-on 可以像普通 server 一样从 Marketplace 安装，详见 [docs/INSTALL.md](docs/INSTALL.md)。

### 更新

- **Marketplace（2.11+）：** MA 会自动更新已安装的社区 provider（设置 → Marketplace → Installed）。
- **2.10.x 镜像：** `docker compose pull music-assistant && docker compose up -d`；改代码时重新执行构建命令。

provider 更新不影响 `/data`。MA 启动时会自动迁移自己的数据库；升级 MA 本身之前建议先备份数据目录。

## 配置项

所有选项都在 provider 设置里，账号凭据由 setup flow 收集。

| 选项 | 默认值 | 说明 |
|---|---|---|
| 音质上限 | `auto` | 使用账号允许的最好音质。FLAC 和 Dolby 需要大会员；也可以固定 AAC 192/132/64 kbps。 |
| 最短时长 | 60 秒 | 关键词搜索结果中短于该值的曲目会被丢弃，`0` 表示不设下限。 |
| 最长时长 | 900 秒 | 关键词搜索结果中长于该值的曲目会被丢弃（长混音、课程等），`0` 表示不设上限。 |
| 搜索结果上限 | 20 | 每次搜索最多返回的曲目数（1–50）。 |
| 播放前探测 CDN | 开 | 向首选 CDN 域名发一个 1 KB 的 Range 请求，失败时改用备用地址。 |
| 手填 SESSDATA | 空 | 扫码不可用时的兜底登录；读收藏夹还需要 `DedeUserID`。 |

登录方式：

| 方式 | 能做什么 |
|---|---|
| 扫码 | 完整登录：可用账号权益内的更高音质、读取收藏夹。依赖 `segno`；2.10 镜像内置，Marketplace 会自动安装。 |
| 手填 `SESSDATA` + `DedeUserID` | 与扫码相同的权限，不依赖可选包。 |
| 匿名 | 可搜索、看榜单和播放，但只有匿名音质，且没有收藏夹。 |

## UP 合集作为播放列表

B 站的「合集」（`ugc_season`）是 UP 主整理的一组视频，这里映射成 MA 的**播放列表**。合集必须显式指定：普通关键词搜索不会混入合集。

| 入口 | 说明 |
|---|---|
| `BSEASON:7817533` | 用合集 id 直接打开该合集。 |
| `https://space.bilibili.com/3546851714271831/lists/7817533?type=season` | 直接粘合集链接（`channel/collectiondetail?sid=` 也支持）。 |
| `UP:3546851714271831`（或该 UP 的空间链接） | 列出这个 UP 的全部合集。 |
| 搜 `BV1FMsn6REhn` | 如果该视频属于某个合集，结果里会同时出现视频和它所在的合集。 |

合集出现在搜索结果的「播放列表」分区，曲目按页加载（每页 100 条），一个 169 集的合集两页即可加载完。已知限制：

- 只做合集，不做「系列」（`type=series`）和 UP 全量投稿；
- 合集内容按原样播放，不套用搜索页的 60–900 秒时长过滤，长混音也能播；
- 合集不会自动进 MA 曲库（provider playlist 机制），通过搜索/ID 打开即可播放；
- 合集 id 是数字，**纯数字单独搜索不会被当成合集**，避免和歌名混淆。

## 已知限制

- 不支持歌词。
- 多 P 视频只在搜索里变成播放列表（直接查 BV/av/链接，以及请求了播放列表的关键词搜索）；只筛 Tracks、收藏夹、UP 合集、推荐/浏览和 UP 艺人页仍是一个视频一条首 P 单集，需要从搜索打开的播放列表里选其它 P。
- UP 主作为艺人展示，但 B 站拦截 UP 全量投稿列表：艺人页只列本次会话里已获取到的该 UP 视频的首 P 单集（不列散落分 P），可直接播放，不额外发请求。
- 不支持番剧/OGV，收藏夹里的这类条目会被跳过。
- 只开放 UP 合集：「系列」列表不支持；UP 全量投稿列表被 B 站风控拦得很严（实测很少能成功）。
- 关键词搜索返回单 P 曲目和多 P 播放列表；播放列表还来自显式合集/UP 查询、收藏夹以及直接查找多 P 视频。
- B 站音频（`au`）通常只有单一码率，FLAC/Dolby 选项只对视频 DASH 流生效。
- 内容可用性和音质取决于地区、账号权益以及 B 站的风控；播放地址几小时后过期，每次播放都会重新解析。
- provider 不会写入你的 B 站账号，收藏夹保持只读。

## 目录

```text
providers/bilibili/   # provider 源码（MA domain = bilibili）
tests/               # 单元测试 + 录制 fixture
docker/              # 独立 dev 服务器 + 可构建镜像
scripts/             # 开发、安装与真实 E2E 脚本
docs/                # 契约、安装指南、计划与开发日志
artifacts/           # 分工笔记与代码评审
```

## 本地开发

dev 容器跑一个独立的 MA 实例，并把源码目录挂进去，不会碰你现有的安装：

```bash
# 起独立 MA（http://localhost:18095，数据在 .dev-data/）
docker compose -f docker/compose.dev.yml up -d

# 改完代码后重启并看日志
./scripts/dev.sh
```

首次启动后访问 <http://localhost:18095> 创建管理员账号，然后在 Settings → Providers 里添加 **Bilibili**。

dev compose 会把 provider 挂进容器里的 MA 包目录，挂载路径跟着镜像的 Python 版本走（`.../lib/python3.14/site-packages/music_assistant/`）；换基础镜像时要同步修改。

在容器里跑与上游一致的检查（工具版本在 `pyproject.toml` 里锁定）：

```bash
docker exec -w /workspace bilibili-ma-dev /app/venv/bin/ruff check providers tests
docker exec -w /workspace bilibili-ma-dev /app/venv/bin/ruff format --check providers tests
docker exec -w /workspace bilibili-ma-dev /app/venv/bin/python -m mypy
docker exec -w /workspace bilibili-ma-dev /app/venv/bin/codespell providers tests scripts docs README.md README.zh-CN.md
docker exec -w /workspace bilibili-ma-dev /app/venv/bin/python scripts/check_provider_conventions.py
docker exec -w /workspace bilibili-ma-dev /app/venv/bin/python -m pytest -q
```

`.pre-commit-config.yaml` 提供等价的本地钩子（`pre-commit install`）。

### 真实播放端到端检查

以下脚本会访问真实 B 站 API/CDN 并调用 ffmpeg，不属于单元测试：

```bash
docker exec -w /workspace bilibili-ma-dev /app/venv/bin/python scripts/e2e_stream.py
docker exec -w /workspace bilibili-ma-dev /app/venv/bin/python scripts/e2e_collections.py
docker exec -w /workspace bilibili-ma-dev /app/venv/bin/python scripts/e2e_audio.py
```

单元测试不联网；联网集成测试需要显式开启：`RUN_LIVE=1 python -m pytest -m live tests/integration/`。

## 参考与致谢

- [**HanversionOvO/BiliMusic**](https://github.com/HanversionOvO/BiliMusic)：B 站接口行为、WBI 签名、扫码登录流程、DASH 音轨选择与标题清洗思路的参考。
- [**music-assistant/server**](https://github.com/music-assistant/server)：provider API、`StreamDetails` 与流式播放模型。
- **Bilibili 公开 Web API**：视频/音频接口路径与播放协议。

> BiliMusic 仓库当前没有 `LICENSE` 文件。这里仅作接口行为与算法思路参考，未包含其源代码；如果上游后续补充许可证，或你认为某段实现与它过于接近，请开 issue，我们会调整或重写。

## License

[Apache-2.0](LICENSE)。版权与归属见 [NOTICE](NOTICE)。

本项目为**非官方项目**，与 Bilibili 无隶属、授权或背书关系；Apache-2.0 只授予代码版权许可，不授予 Bilibili 名称、logo 或商标的使用权。

## 免责声明

本项目不内置任何音视频资源。仅用于学习、研究与个人使用；请遵守当地法律与平台条款，不要用于侵权或规避平台限制。
