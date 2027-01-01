# Sunset Douyin CLI (`sunset-douyin`)

[安装指南](../INSTALL.md) covers installation on Apple silicon Macs, Windows x64/ARM64 and Linux x64/arm64, checksum verification and optional activation.

## Choosing where to run

Version 1.0 runs on your computer by default. Local use is free and requires no License. With Microsoft Edge installed, run `sunset-douyin --edge auth login`, then `sunset-douyin --edge video list --json`. Include `--edge` on each Edge command. For Chrome or Chromium, register the executable once with `sunset-douyin browser install --chromium-path "<absolute-path>"`. The CLI keeps a separate profile. Use `browser status` to inspect the local runtime and `browser stop` to stop it.

Run `sunset-douyin mode` to inspect the current mode. Save a default with `sunset-douyin mode local` or `sunset-douyin mode remote`. Command flags take precedence over `SUNSET_DOUYIN_MODE` (local or remote), which overrides the saved choice.

## Cloud service and licensing

Cloud plans include a dedicated instance. To keep using the cloud after upgrading, keep your existing service URL and License file and run `sunset-douyin mode remote`. Setting `SUNSET_DOUYIN_API` alone selects an address, not a mode. An AI installer stops after installation without checking, activating or replacing a License. To activate, run `sunset-douyin --remote license --prompt [--json]` in an interactive terminal. The owner enters the Key with echo disabled. `--prompt` rejects redirected stdin before reading input or making a request. With explicit authorization, `license --stdin` reads one Key line from a private input source. No-argument `license` checks never prompt.

`sunset-douyin --remote license [--open] [--json]` (no positional argument) reads the saved Key for the selected service URL and calls `GET /api/douyin/license/check` with it. When no valid Key is saved, it makes the same request anonymously and prints the purchase page returned by the server. The output includes the License ID, state, owner email, expiry or pending days, seven-day retention cutoff, `canRenew`, `needsReactivation` and `purchaseUrl`. `--open` validates that URL (absolute HTTPS or a loopback HTTP purchase page, with no UserInfo or `dyk_` secret) and opens it with the platform URL handler; it fails loudly when the URL is missing or invalid. `sunset-douyin --remote license renew [<renewal-key>] [--stdin] [--json]` renews the saved License with another unactivated Key and never replaces the saved Key; `sunset-douyin --remote license reactivate [--json]` reuses the saved Key to activate a License whose prior instance ended. When renewal returns state `unactivated`, run `license reactivate`.

The first valid activation provisions the dedicated cloud instance. The CLI sends one `POST /api/douyin/license/activate` with `{}` and waits for the server to finish preparation. Only an HTTP 200 response with state `active` saves the Key for this service URL. If activation times out, check the License state before deciding whether to try again with the same Key and URL. Business commands send the saved Key directly in the `Authorization: LicenseKey <key>` header to the same service, including for polling, QR downloads, cancellation and uploads. The CLI does not follow redirects. Its license requests are validated against the response invariants and never echo a Key. Update the CLI and API together.

The CLI stores the Key as plaintext next to the `sunset-douyin` executable as `sunset-douyin-<service-hash>.key` on macOS, Windows and Linux. Install it in a private directory owned by the current user. Windows uses a protected, user-only file ACL. On macOS and Linux, the directory must not be writable by group or others and the file must have mode `0600`. The filename hash is the lowercase SHA-256 digest of the normalized service address. Keep the key file out of shared storage and logs. The former `~/.config/sunset-douyin/licenses/` files are not read automatically. Moving the executable away from its key file or upgrading into a different executable directory requires activating once with the same Key and service URL; activating an already active License does not create another instance.

Signing in to Douyin is a separate `auth login` operation. To clear the Douyin login state on the cloud instance (recommended before re-logging in after `challenge-required`), run `sunset-douyin auth logout [--json]`. A perpetual License does not guarantee a permanent Douyin session.

## Cloud sessions

Each License maps to one private cloud instance. Multiple machines may share the same reusable Key and account. Only one operation can run at a time. There is no client-side container selector. A page cursor must come from the retained result for the same account, instance, work and parent comment. If the binding or session expires, start at the first page. A timeout or unknown write outcome requires checking the site before deciding whether to submit again.

Run `sunset-douyin --help` to see all command groups (`mode`, `browser`, `license`, `auth`, `guide`, `daren`, `video`, `comment`). For group-specific options, use `sunset-douyin video --help` or `sunset-douyin help daren`.

## Global Options

Global flags are accepted either before or after command/subcommand names:

- `--local` runs on your computer. `--edge` selects local Microsoft Edge. Use `--sandbox-dir <absolute-path>` for a separate local profile.
- `--remote` runs on the cloud instance. Do not combine cloud options with `--local` or `--edge`.
- `--base-url <url>` selects cloud mode and overrides `SUNSET_DOUYIN_API`. Omit the option to keep the configured address. With neither setting, the CLI uses `http://127.0.0.1:5080`. An explicit empty or blank value such as `--base-url=` exits with code `2` before sending a request. Hostnames require HTTPS. Plain HTTP accepts only literal IP addresses.
- `--json`: Output JSON to `stdout` (stage transitions and QR save path still go to `stderr`)
- `-h`, `--help`: Show help

## 创作者中心 · 单作品分析

用 `video analytics` 查看已登录账号的作品数据。可从 `video list --json` 选取 `itemId`，已知 ID 时直接查。下文命令中的 `<item-id>` 为无前导零的 1–20 位正整数作品 ID 字符串；`<uid>`（及 `--author-id`）为 `daren search` 返回的原始 `userId` 字符串（1–128 字符，支持纯数字及字母数字/编码 ID）。处理 JSON 时请保留字符串，避免长 ID 丢失精度。

```bash
# 省略标签页时默认返回 overview
sunset-douyin video analytics '<item-id>' --json
sunset-douyin video analytics '<item-id>' overview --metric completion_rate --time-unit hour --trend-type add --json
sunset-douyin video analytics '<item-id>' traffic --json
sunset-douyin video analytics '<item-id>' audience --metric subscribe_rate --json
sunset-douyin video analytics '<item-id>' hotwords --json
```

| 标签页 | 可查看的数据 |
| --- | --- |
| `overview` | 流量、粉丝指标和单项指标趋势 |
| `traffic` | 内容吸引力、参与度、流量来源、搜索词和可用的留存、跳出、点赞曲线 |
| `audience` | 涨粉、脱粉、负反馈趋势，以及观众画像、兴趣和常搜词 |
| `hotwords` | 评论热词及排名。读取评论原文用 `comment list` |

只有 `overview` 和 `audience` 接受趋势选项。用 `--time-unit day`（默认）或 `hour` 选择粒度，用 `--trend-type total`（默认累计）或 `add`（新增）选择统计方式。每次用 `--metric` 指定一项指标。

- `overview` 默认查 `view_count`，长文默认查 `long_article_view_count`。其他可选值有 `like_count`、`comment_count`、`share_count`、`favorite_count`、`danmaku_count`、`completion_rate`、`bounce_rate_2s`、`avg_view_second`、`cover_click_rate`、`subscribe_count`、`unsubscribe_count`、`fan_view_proportion`、`show_count`、`image_click_rate`、`image_finish_ratio`、`long_article_avg_view_second`、`long_article_finish_ratio`。
- `audience` 默认查 `subscribe_count`，也可选 `subscribe_rate`、`unsubscribe_count`、`unsubscribe_rate`、`dislike_count`、`dislike_rate`。

可用数据取决于作品类型和发布时间。作品发布超过 90 天后，总览、流量和观众分析仅展示基础指标。请保留缺失值，避免把缺失的趋势或画像解读为零。

## 抖音指数 · 视频和达人

以下四条命令均为只读，可直接执行，无需先运行 `guide domains` 或 `guide dates`。已知 ID 时可跳过搜索。搜索词需为 1–200 个字符，不含控制字符。

### 视频搜索与指数详情

```bash
# 按作品 ID、标题或关键词搜索，示例筛选近 7 天的高完播率视频
sunset-douyin video search '城市漫步' --days 7 --label high-completion --duration 15-60 --json

# 从 data.items[] 中选取 itemId
sunset-douyin video index '<item-id>' --json
sunset-douyin video index '<item-id>' trend --start-date '<起始日期>' --end-date '<结束日期>' --json
sunset-douyin video index '<item-id>' performance --json
sunset-douyin video index '<item-id>' portrait --json
```

| `video search` 选项 | 取值 |
| --- | --- |
| `--category` | `0`（全部）或 1–10 位的正整数分类 ID |
| `--days` | `0`（不限）或近 `3`、`7`、`30` 天 |
| `--label` | `all`、`low-fans-hot`（低粉爆款）、`high-completion`（高完播率）、`high-fans-rise`（高涨粉率）、`high-like`（高点赞率） |
| `--duration` | `all` 或按秒筛选 `0-15`、`15-60`、`60-120`、`120-180`、`180+` |
| `--author-id` | 每次传一个达人用户 ID，可重复，最多 10 个 |

`video index` 默认返回全部分区（`all`）。可单独查指数趋势和解读（`trend`）、表现分析（`performance`）或人群画像（`portrait`）。默认使用各自最近可用的最多 7 天。自选日期前可先查看 `data.dateRanges` 中的可用范围。

### 达人搜索与详情

```bash
sunset-douyin daren search '旅行' --limit 10 --json

# 从 data.items[] 中选取 userId，抖音号 awemeId 不能用作 uid
sunset-douyin daren detail '<uid>' --json
sunset-douyin daren detail '<uid>' author --json
sunset-douyin daren detail '<uid>' works --start-date '<起始日期>' --end-date '<结束日期>' --json
sunset-douyin daren detail '<uid>' fans --json
```

`daren search` 默认最多返回 30 条，可用 `--limit` 指定 1–50 条。`daren detail` 默认查询全部分区（`all`）。`author` 包含核心指标、趋势和相似达人，`works` 包含作品平均指标和热门作品，`fans` 提供粉丝画像。当 `data.fans.offline` 为 `true` 时，平台已下线粉丝分析，`dimensions` 为空。

不加 `--json` 时，达人分时段指标的数值和数字字符串比例都会显示为百分比。比例缺失时只显示数量。

`video index` 和 `daren detail` 都支持自选日期。将两个日期占位符换为 `YYYY-MM-DD` 格式的日期。`--start-date` 和 `--end-date` 必须成对传入，包含首尾两天，起始日期不得晚于结束日期。达人详情的日期范围用于达人趋势和热门作品。

## 抖音指数 · 创作指南

每条 `sunset-douyin guide <module>` 命令只提交所选查询。各项准备工作由用户分别执行，缺少数据时命令直接报错。相关查询使用同一会话，空闲 1 分钟或页面创建满 3 分钟后，需重新查询所需的领域、日期和榜单。

1. 运行 `guide domains`，按官网顺序查看领域名称和标签 ID。将完整名称传给 `--domain`，省略时使用首项。实际名称和 ID 见 `data.filters.domain` 与 `data.filters.tag_id`。
2. 内容榜单和报表先运行 `guide dates`，查看最近可用的日报、周报、月报和最早周报日期。视频榜单和视频分析使用 `guide dates --scope video`。
3. 查询关键词相关视频或分析时，先运行 `guide keywords`，用同一领域、时段和日期下当前返回页中唯一匹配的关键词。刷新领域或内容日历后需重查榜单。分析前还需分别运行 `guide dates --scope keyword` 和 `guide dates --scope keyword-start --keyword '<同榜关键词>'`。后者查询该词的最早可用日期。

`guide domains --json` 在 `data.domains` 返回名称数组，在 `data.domainTags` 中按相同顺序返回 `tagName` 和字符串 `tagId`。如果列表缺失、重复或两组数据不一致，命令会报错。

各模块的 `--json` 输出均为 `{"module":"…","data":{…}}`，保留报表的空数组和缺失指标。

| 页面 | 命令模块 | 选项 |
| --- | --- | --- |
| 领域 | `domains` | 无 |
| 日期 | `dates` | 默认内容日历，可选 `--scope video`、`--scope keyword` 或 `--scope keyword-start --keyword <关键词>` |
| 创意洞察 | `keywords`, `topics`, `videos` | `--domain`、`--period`；周榜可给 `--date`，三个榜单均可用 `--page 1..5`（每页 10 行） |
| 热门关键词下钻 | `keyword-analysis`, `keyword-videos` | 选中排名行的 `--keyword`，配合同榜单的领域和时间 |
| 热门视频下钻 | `video-analysis` | 使用当前榜单返回的 `--rank 1..50`，携带同一领域、时段和排序 |
| 热门话题下钻 | `topic-analysis`, `topic-videos` | 使用同榜的话题名称 `--topic`、领域和时间 |
| 内容生产 | `production-trend` | `--domain`，可同时给 `--start-date`、`--date` |
| 内容消费 | `consume-trend`, `interaction-trend` | 同上 |
| 创作时长 | `duration` | `--domain` 与周报日期；返回各时长分档及页面提供的指标 |
| 画像 | `producer-portrait`, `consumer-portrait` | `--domain` 与月报日期；同一响应包含年龄、性别等画像维度 |

```bash
sunset-douyin guide domains
sunset-douyin guide dates --json
sunset-douyin guide keywords --domain 旅行 --period 3d --page 2

# 将下列变量替换为上一步返回的完整关键词
WORD='<同榜关键词>'
sunset-douyin guide keyword-videos --domain 旅行 --period 3d --keyword "$WORD" --json
sunset-douyin guide dates --scope keyword
sunset-douyin guide dates --scope keyword-start --keyword "$WORD"
sunset-douyin guide keyword-analysis --domain 旅行 --period 3d --keyword "$WORD" --json

sunset-douyin guide dates --scope video
sunset-douyin guide videos --domain 游戏 --sort like-count
sunset-douyin guide video-analysis --domain 游戏 --sort like-count --rank 3 --json
```

| 榜单 | `--sort` 可选值（按官网指标） |
| --- | --- |
| 关键词 | `index` 综合指数、`search-index` 搜索指数、`video-count` 视频量 |
| 话题 | `index` 话题指数、`post-count` 投稿量、`play-count` 播放量、`like-count` 点赞量 |
| 视频 | `index` 视频指数、`play-count` 播放量、`like-count` 点赞量、`comment-count` 评论量 |

三个分析命令在 `data.url` 返回与所选榜单记录匹配的官方报告链接。关键词和话题按完整名称匹配唯一记录。关键词榜按所选指标排序后分页。话题榜使用对应指标请求官网排名，相关视频最多返回同一话题中的前 10 项。

视频指数和评论量沿用官网原榜。官网的播放量、点赞量筛选会返回仍按指数排列的视频。对 `videos` 和 `video-analysis` 的 `play-count`、`like-count`，节点在官网返回的最多 50 条视频内按展示值降序排列，再分页或定位排名。展示值中的 `w` 表示万，`+` 表示下限，数值相同时沿用官网行序。结果保留原始显示单位，排名仅适用于这批样本。比如上例的 `--rank 3` 表示游戏领域本批视频中点赞展示值排第 3 的作品。指定周报日期时，榜单和下钻须使用同一个 `--date`。

| 命令 | 回执内容 |
| --- | --- |
| `keyword-analysis` | `data.keyword` 标识选中的关键词。`data.summary.series[]` 按官网图表顺序列出搜索指数、综合指数的可用序列，保留平均值（`average`）、同比（`yearOverYear`）和环比（`monthOverMonth`）的显示单位。缺少的百分比为 `null`，没有可用指标时 `data.summary` 为 `null`。 |
| `topic-analysis` | `data.topic_id` 是所选榜单行对应的公开话题 ID，可通过 `data.url` 打开话题报告。 |
| `video-analysis` | `data.video_id` 是所选排名对应的公开视频 ID 字符串，`data.title` 是该行标题。 |

`videos`、`video-analysis` 和 `keyword-analysis` 使用官网报表客户端。视频分析直接从对应排名记录取出作品 ID 和标题。热词分析使用先前榜单中唯一匹配的关键词。榜单时段决定入选词条，趋势图单独使用最新指数日期及其前 30 天，并以该词最早可用日期为起点下限。查询失败时直接返回错误，不切换到页面操作。每次查询的节点与服务端操作期限为 180 秒，CLI 轮询期限为 200 秒。

创意榜单 `--period` 使用 `1d`、`3d`、`week`。周报日期使用周日，月报日期使用月末，格式均为 `YYYY-MM-DD`。节点须上报 `guide.query`。Index 用现有鉴权处理 `POST /api/douyin/guide/query`，返回 HTTP 202 后使用 `GET /api/douyin/operations/{operationId}` 查询原操作。

## 操作失败时如何查看原因

先看终端里的错误码和处理提示。服务端有诊断信息时，CLI 会把失败阶段、HTTP 状态、平台数字码和固定原因中可用的部分写入 stderr。`--json` 保持原有 stdout 和退出码，另在 stderr 中写一行 JSON，字段为 `failureCode`、`failureStage`、`httpStatus`、`statusCode`、`failureReason`、`screenshotPath`。没有本地截图时路径为 `null`。

如果操作返回截图地址，CLI 会使用同一授权自动流式下载一次本次操作的 PNG，单文件上限 16 MiB，下载超时 30 秒且不重试。内容先写入仅本人可读写的同目录临时文件，顺序校验 PNG 结构后原子重命名为 `douyin-failure-<随机值>.png` 并显示绝对路径；任何失败都会删除临时文件。服务端按原授权和云端实例绑定控制访问，失败后最多保留 5 分钟。本地文件不会随之过期，请用完后自行删除。下载或保存失败不改变原业务错误和退出码，也不会重发业务请求。

评论操作可能只有错误码。遇到 `challenge-required` 时，先停止当前操作。确认登出对其他共用设备的影响后，可运行 `sunset-douyin auth logout`，再用 `sunset-douyin auth login` 扫码验证。

**若出现 `Write is unconfirmed`，请保留错误原因和可用的任务 ID。** 写入受理后，状态查询返回 404、等待被取消、超时、回执不匹配或 `outcome-unknown` 都可能使结果无法确认。请用 `video list`、`comment list` 或创作者中心核对实际结果。登出时请核对共享会话。CLI 不会自动补查列表或重发写入。

## Exit Codes

| Code | Constant | Meaning |
| --- | --- | --- |
| `0` | `Success` | Operation completed successfully (or `--help`) |
| `1` | `OperationFailed` | Business or operation failure (`state == "failed"`, `404`, `429`, canceled, `409 verification-not-active` or `409 verification-rejected`) |
| `2` | `UsageError` | Invalid arguments/flags, empty args, HTTP `400`/`422` or `409 idempotency-conflict` / `cursor-binding-required` |
| `3` | `AuthError` | Missing License or HTTP `401`/`403` |
| `4` | `NodeUnavailable` | Browser node unavailable or busy (other `409` responses, `503`) |
| `5` | `TimedOut` | Operation timed out (`state == "timed-out"`, `504`, or polling timeout) |
| `6` | `NetworkError` | Network failure, malformed JSON, invalid verification or cancellation receipt, or unexpected `500`/`502` |

## Usage Examples

Use the commands individually. Replace each placeholder with the actual ID. Confirm the target and content with the account owner before running any write command.

```bash
# Cloud only — check the saved License, owner email and purchase/renewal page
sunset-douyin --remote license --json

# Cloud only — for first activation or an explicitly authorized replacement
sunset-douyin --remote license --prompt

# 1. Start QR login and leave this command running
sunset-douyin auth login --qr-out ./douyin-qr.png --verification-out ./douyin-verification.png \
  --operation-out ./douyin-operation.txt --timeout 120
```

### Verify or cancel a QR login

`auth login` and its alias `auth qr-login` require distinct paths for all three output files. A path conflict exits with code `2` before login starts. The CLI reports the accepted operation ID on stderr and optionally saves it to `--operation-out` (mode `0600` on Unix). It checks the QR response type, PNG structure and size (64 bytes to 128 KiB) before saving the image.

At `verification-required`, the CLI saves the latest dialog to `--verification-out` (default `./douyin-verification.png`). If a verification screenshot expires, ignore any previous file. The CLI skips that version and keeps polling the original login. A QR image that returns HTTP `404` also leaves the original login polling active. `--timeout` controls the QR wait (30–180 seconds). Verification adds a 300-second grace period.

1. The account owner checks the latest dialog. Only after they confirm, request an SMS once using `sunset-douyin auth verify '<operationId>' --sms --json`. Never automatically repeat an SMS request. Preventing repeated clicks in the hosted browser requires a separate service update.
2. To submit the code, the owner can enter it in an interactive terminal or provide the six ASCII digits in the current chat to the agent, which passes them to `sunset-douyin auth verify '<operationId>' --code-stdin --json` through standard input. The agent must not echo the code or place it in command arguments or files. Alternatively, review and approve the login in the Douyin app under `设置 → 账号与安全`.
3. Wait for the original login command to report the outcome. To stop that login, run `sunset-douyin auth cancel '<operationId>' --json`. If the CLI cannot save the QR image or operation ID, it attempts cancellation once. If remote cancellation remains unconfirmed, the login may still be active.

`auth verify` and `auth cancel` require HTTP `202` and an `application/json` receipt for the same `operationId`. Verification checks the requested `action` and `accepted: true`. Cancellation checks `cancelRequested: true`. Exit `0` confirms acceptance of the requested action only. Invalid receipts exit `6`. Both `409 verification-not-active` (login no longer awaiting verification) and `409 verification-rejected` (action rejected) exit `1`.

Use `sunset-douyin auth logout --json` only when the account owner wants to clear the shared Douyin login. It affects all devices using that License. `POST /api/douyin/auth/logout` (`sunset-douyin auth logout [--json]`) clears `*.douyin.com` tabs, cookies, and origin storage (`local_storage`, `session_storage`, `indexeddb`, `cache_storage`) in the dedicated cloud instance without affecting other sites. The operation timeout is 60 seconds.

### Works and comments

```bash
# 2. List creator works (supports cursor pagination)
sunset-douyin video list
sunset-douyin video list --cursor "<next-cursor>" --json

# Publish a video for the creator only (requires --yes)
sunset-douyin video publish --video ./work.mp4 --title '新作品' \
  --description '作品简介' --cover ./cover.jpg --hashtag 日常 --visibility private --yes --json

# 3. Publish a top-level comment directly on any work ID
sunset-douyin comment publish '<item-id>' --text "欢迎在评论区交流！" --yes --json

# 4. List comments or replies on a work (no prior video list required)
sunset-douyin comment list '<item-id>' --json
sunset-douyin comment list --item-id '<item-id>' --parent '<comment-id>' --json

# 5. Choose the confirmed action for the selected comment
sunset-douyin comment reply '<item-id>' '<comment-id>' --text "感谢支持！" --yes --json
sunset-douyin comment delete --item-id '<item-id>' --comment-id '<comment-id>' --yes --json
```

### How remote commands run

QR login, video and creator analytics, guide queries, work management and comment operations use the cloud session associated with the selected License. Polling an operation and fetching its QR image only read that operation. Only `comment list` accepts a caller-supplied `--request-id`.

Queueing and execution share one deadline. `comment list` may report `received` while waiting. Other operations may stay at `dispatched`. A lost connection can leave a write unconfirmed. Do not resubmit automatically.

### Publish a video

`video publish --video <file>` requires `--yes`. It handles upload, processing, the optional cover, topics and submission together. It needs no prior work list or topic query. Visibility defaults to `public`. Use `--visibility private` for a real post visible only to the creator or `--visibility friends` for friends. Provide a title of 1–30 characters and up to five `--hashtag` values. The final caption must fit **1,000 UTF-16 code units**, counting the description, distinct topics, their `#` prefixes and separating spaces. Adding `--hashtag 春` after a non-space character takes three extra units (` #春`). An overlong caption is rejected before upload. Supply an MP4, MOV or WebM video up to 500 MiB and an optional JPEG or PNG cover up to 10 MiB.

Index stages the media for the Browser Node. The signed-in Chromium session uploads it with the creator site's uploader, resolves the topics and submits one creation request. The CLI returns `publishMode: "publish"`, a decimal `itemId` string and a status of `published` or `reviewing`. Keep the ID as a string. Check the matching work with `video list --json` to verify visibility and review status. If the receipt is missing, invalid or late, check the list before trying again. Do not resubmit automatically.

### Check and edit works

`video list` opens or reuses the signed-in creator management session (up to five minutes on the same Browser page) and returns works with cursor pagination. When `video list` returns `hasMore: true`, pass its exact `nextCursor` string to the next call (`--cursor "<next-cursor>"`). Follow `hasMore` to the last page even when the reported total differs from the visible count. A fresh first-page request replaces the previous pagination session. If the session expires, start again with `video list`.

If `video list` reports `authentication-failed`, run `sunset-douyin auth login` to sign in to Douyin, then retry. This failure exits with code 1 and writes the message to stderr, leaving stdout empty even with `--json`. Exit code 3 indicates an Index API credential or permission problem.

`video edit` is self-contained: given an `itemId`, the Browser automatically opens/reuses the creator management tab, queries item details and editability, validates topics and hashtag activities if requested, and submits the edit in one command. Missing, uneditable, review-locked, or activity-blocked works fail loudly.

```bash
sunset-douyin video edit "$ITEM_ID" --title '新标题' --yes --json
```

With `video edit`, supply a title, a description, both, or a separate topic change. It stops on review locks, unsupported activities, mentions or inconsistent topic references. Title-only edits retain the original caption, line breaks and ordered topic IDs. A supplied description replaces the caption and its inline topics. An explicit empty `--description=''` clears them. Visibility is absent from the edit form.

Use `--replace-hashtag '<old>=<new>'` on its own to replace one uniquely named linked hashtag. Quote the argument and use an optional leading `#` on either name. The browser automatically verifies each new topic name and hashtag activity list in the creator session, recalculates UTF-16 offsets, and sends a single same-origin form only after checking its ten fields and the requested work ID. Topic replacement requires an Index API that accepts `topicReplacement` and a Browser Node that advertises `video.edit.topics`.

`--add-hashtag` requests one to five distinct creator topics in the supplied order, preserving all existing linked topics. Each argument accepts one optional leading `#`. Run this edit separately from metadata edits and topic replacement. It requires Index and Browser Node support for topic additions. If all requested topics are already linked, `status: unchanged` confirms the current links without a new submission.

```bash
sunset-douyin video edit "$ITEM_ID" --add-hashtag 英语阅读 --yes --json
```

Browser Node logs a fixed reason when it blocks a native edit. For example, `blocked-caption` identifies a mismatch in the caption before submission. A `permitted-no-valid-receipt` result means the guard permitted the request and the browser could not confirm the outcome. Check the creator dashboard before retrying.

The publish upload HTTP request allows up to 20 minutes. Once Index accepts it, the CLI allows 21 minutes to poll the node operation. A terminal `reviewing` result means Douyin has accepted the submission for review. Edit can also return `submitted`. The CLI sends each write POST once. After Index returns an `operationId`, transient failures reading its status allow up to two consecutive retries of the GET for that same operation, within the original polling deadline. Ctrl+C stops local polling. Check the current work state before repeating a command after an interruption or timeout.

### Delete a video

`video delete '<item-id>' --yes --json` is self-contained: it automatically opens/reuses the management session, verifies the target is a video, and deletes it in one command. Deletion applies to **any visibility**, including public videos. Check the exact `itemId`, a decimal string of 1–20 digits with no leading zero, before passing `--yes`. The CLI rejects the retired `--private-only` flag before sending a request.

```bash
sunset-douyin video delete '<item-id>' --yes --json
```

The CLI polls the Index operation for up to 210 seconds. A successful receipt contains the requested `itemId` and `deletedAtUtc`. If the response is lost or invalid, check the creator dashboard and work list before taking further action. To verify absence via the CLI, follow every `nextCursor` until `hasMore` is false.

### Manage comments

All comment commands (`comment list`, `comment publish`, `comment reply`, `comment delete`) are self-contained and can be run directly without a prior `video list` or `comment list`:

- If the 5-minute creator management tab is not open yet, the Browser Node lazily opens and reuses it.
- If the target item metadata is not already cached in the active 5-minute tab, the Browser Node resolves it automatically on demand via the creator summarize endpoint.
- `comment list <item-id>` reads one page of top-level comments. For replies, pass `--parent` with a top-level ID; if that parent was not already cached, the Browser Node resolves it from the top-level comments first. Keep the item and parent unchanged when passing the page's `nextCursor` as `--cursor`.
- `comment publish` posts one top-level comment on the work. For `comment publish` and `comment reply`, give `--text` or `--content` a value. A following `--` option counts as a missing value and exits `2` before any request. To send text beginning with `--`, use `--text=--literal` or `--content=--literal`.
- `comment reply` and `comment delete` reuse cached comment ownership when already listed in the active 5-minute tab, or otherwise automatically resolve the target comment/reply from the work's comment pages and fail loudly (`comment-not-found`) if absent. Preserve IDs exactly, including any leading `@`.
- If an older (>30 day) work lacks `sec_item_id`, the operation fails loudly with `remote-rejected`. Pagination beyond page 1 fails with `pagination-session-expired` if the 5-minute management session has expired.

With an updated Index that supports `Idempotency-Key`, you can assign a nonzero UUID to one page request. Save it before submitting in case you lose the response.

```bash
REQUEST_ID=$(uuidgen)
sunset-douyin comment list "$ITEM_ID" --request-id "$REQUEST_ID" --json
```

To recover the original query, repeat only the second line with the saved UUID and the same work, parent and cursor. Index also checks the authorized identity and configured node. The CLI sends the UUID in the `Idempotency-Key` header on the initial POST. Index issues a separate `operationId` for polling. The CLI does not retry the POST automatically. Older Index versions may ignore the header.

Reuse works only while Index retains the operation. The defaults are five minutes after completion and at most 16 terminal snapshots across operations. After eviction, the same UUID can start another query. Recovering a saved result does not restore comment targets in a new Browser session. Run a fresh query to select a target again. Omit `--request-id` or generate a new UUID for each fresh query, page or parent.

Publish, reply and delete require `--yes`. The CLI returns the write receipt when the operation completes. If a receipt is missing or unclear, check the result separately before deciding whether to submit again.

A successful comment deletion returns `itemId`, `commentId`, and `deletedAtUtc`. Deletion requires the Index delete route and a browser node whose catalog advertises `comment.delete`.

## Codex Automation Polling + AI Reply Demo

Use an external automation to list comments, filter unseen non-author comments (`isAuthor == false`) and draft replies for review. Use the exact IDs from the list. Send the reply once after approval.

```bash
sunset-douyin comment list "$ITEM_ID" --json
# Follow nextCursor while hasMore is true.
# After confirming the target and reply text
sunset-douyin comment reply "$ITEM_ID" "$COMMENT_ID" --text "感谢支持！" --yes --json
```

If the write is unconfirmed, keep its operation ID and check the replies separately. Do not automatically post the reply again.
