---
name: sunset-douyin
description: "安装、授权并调用 Sunset Douyin CLI（sunset-douyin），支持扫码登录、单作品分析、视频与达人搜索、抖音指数和创作指南查询、作品与评论管理。"
---

# Sunset Douyin CLI

使用 `sunset-douyin` 执行用户授权的查询与操作，遵守下方的确认和密钥安全要求。

- 仓库：<https://github.com/gitcore/douyin-cli>
- 完整命令参考：<https://github.com/gitcore/douyin-cli/blob/main/docs/CLI.md>
- 安装（macOS、Windows、Linux）：<https://github.com/gitcore/douyin-cli/blob/main/INSTALL.md>

## 适用场景

用户要求安装或更新 CLI、检查授权和续期状态、扫码登录、分析自己的作品、搜索视频和达人、查询抖音指数与创作指南，或管理作品和评论。

## 必须遵守

- **只使用用户确认的服务地址。** `--base-url` 优先于 `SUNSET_DOUYIN_API`。沿用配置时省略选项，显式空值会在本地报错。主机名必须使用 HTTPS，明文 HTTP 只允许 IP 字面量。
- **不要泄露或读取卡密。** 不打开、打印、复制、提交或上传 `sunset-douyin-<摘要>.key`；不把 `dyk_` 卡密写进聊天、命令参数、URL、环境变量、日志或命令历史。不得把卡密发送到未确认的地址。
- **不在未获授权时激活或换卡。** 默认安装后停止。用户明确要求激活时，优先让用户在自己的终端输入；用户明确授权 AI 代激活时，只能用用户指定的仅本人可读文件并通过 stdin 重定向，AI 不读取文件内容。
- **写入前必须得到用户确认。** 发布、编辑、回复、删除都会向外部站点写入；确认目标 ID、文本/标题/可见性和媒体文件后再加 `--yes`，不得自行推断后提交。
- **由用户本人完成验证。** 仅在用户核对验证弹窗并明确选择短信验证后，才可请求并接收一次性验证码。用户可以在当前会话中直接提供验证码；agent 只将其用于本次登录，通过 stdin 提交，不回显、不写入文件、不作为命令行参数，也不得转发给第三方。禁止绕过平台验证或自动重试短信请求。
- **不要使用 sudo，不修改系统权限或安全设置。** 安装和授权目录必须归当前用户所有，且组和其他用户不可写。
- 只操作已授权账号和用户明确指定的内容。操作结果不明或超时后，先读取列表核对；不要重放写入请求。

## 1. 检查或安装 CLI

用 `command -v sunset-douyin`（macOS、Linux）或 `Get-Command sunset-douyin`（Windows PowerShell）检查安装位置。如果已安装，运行 `sunset-douyin --help`。

如果未安装且用户要求使用：

1. 按 INSTALL.md 检查操作系统和 CPU 架构。提供 Apple 芯片 Mac 版，以及 Windows 和 Linux 的 x64、ARM64 版本。Linux 需要 glibc 2.35+。遇到 Intel Mac 时停止下载并提示用户「使用 Intel 芯片的 Mac？请[联系我们](https://github.com/gitcore/douyin-cli/issues/new?title=Intel%20Mac)」。
2. 从仓库的 [Releases](https://github.com/gitcore/douyin-cli/releases/latest) 下载对应发布资产并校验 `SHA256SUMS`：
   按 [INSTALL.md](https://github.com/gitcore/douyin-cli/blob/main/INSTALL.md) 的对应平台章节下载、校验并安装到当前用户拥有、组/其他用户不可写的目录。
3. 安装完成后验证 `sunset-douyin --help` 正常退出。除非用户另行要求，不要在这时查询授权、激活或登录。
4. 安装包只能用可信来源；下载时优先用 `curl` 获取 Release 文件并进行校验。校验和只验证文件完整性，不能替代来源确认。

## 2. 选择运行方式

- 1.0 默认在用户自己的电脑上运行，免费且无需授权码。使用已安装的 Microsoft Edge 时，每条业务命令都带 `--edge`，如 `sunset-douyin --edge auth login` 和 `sunset-douyin --edge video list --json`。其他本机配置见 INSTALL.md。
- 云服务按套餐收费，每份授权对应一个专属云端实例。旧版升级后，如需继续使用原云服务，沿用原地址，并在本次命令加 `--remote`。仅设置 `SUNSET_DOUYIN_API` 不会切换模式。
- 不确定当前模式时用 `sunset-douyin mode --json` 查看。仅在用户明确要求时用 `sunset-douyin mode local` 或 `sunset-douyin mode remote` 更改默认设置。登录和后续操作应保持同一模式与账号。遇到失败不要自动切换实例。

### 云服务授权状态与激活

只在用户要求执行需要授权的操作时检查状态（如覆盖服务地址，按需在命令中加 `--base-url '<可信地址>'`）：

```bash
sunset-douyin --remote license --json
```

无位置参数时只检查当前授权并显示续期/购买页；不会激活，也不会提示输入卡密。`--open` 打开服务提供者返回的页面。

仅在用户确认首次激活或明确要更换卡密时操作：

- **用户亲自激活**：在交互终端中让用户亲自输入，不在聊天中索要卡密。优先让用户运行隐藏输入：

  ```bash
  sunset-douyin --remote license --prompt
  ```

  `--prompt` 仅在 stdin 是未被重定向的交互式终端时读取键盘输入，输入不回显，也不会出现在命令参数或 shell 历史中；非交互 stdin（管道、文件或多数工具调用）会在本地报用法错误且不消费输入。如果当前宿主能向用户展示可交互终端，且用户明确同意，agent 可以启动该命令并让用户直接输入，但不得读取、代填、回显或记录输入。否则让用户在自己的终端运行。不要用位置参数代替隐藏输入。

- **用户明确授权 AI 代激活**：只使用用户指定的仅本人可读卡密文件。Windows 请优先让用户在交互终端执行 `sunset-douyin --remote license --prompt`。以下是 macOS 和 Linux 的 Bash 示例，先核对文件为普通文件、当前用户所有、权限 `600` 或 `400`。禁止打开或打印内容。

  ```bash
  sunset-douyin --remote license --stdin --json < '<用户指定的私有文件路径>'
  ```

只有服务端返回 HTTP 200 且状态为 `active` 时 CLI 才会保存卡密。等待命令完成。若超时，先由用户核对状态，不要自动重试。激活后再运行 `sunset-douyin --remote license --json` 查看状态、归属邮箱、有效期、续期或重新激活需求。`--prompt` 不能在被重定向的标准输入上运行；此时改用上面经用户授权的私有文件重定向。

续期使用 `license renew`；若返回 `unactivated`，再按提示运行 `license reactivate`。不要替换本机原卡密文件，也不要主动进行这些操作，除非用户明确要求。

## 3. 扫码登录

1. 先确认用户现在能马上扫码。二维码有效时间很短（通常约 80 秒），生成后立即把二维码交给用户。`--qr-out` 只保存官方二维码 PNG，不要期望或展示整页登录截图。
2. 在后台启动登录，为本次操作使用三个不同的新文件，避免展示旧图片。

   ```bash
   sunset-douyin auth login --qr-out './douyin-qr.png' --verification-out './douyin-verification.png' \
     --operation-out './douyin-operation.txt' --timeout 180 --json
   ```

3. 记录 stderr 或 `--operation-out` 中的本次 `operationId`。看到本次 `QR saved` 后立即将二维码私下展示给账号本人，保持原命令运行。若图片过期或保存失败，不要展示旧文件。以原登录命令的最终状态判断是否登录成功。
4. 进入 `verification-required` 时，只向本人展示本次最新且确认已保存的验证弹窗。若 CLI 提示截图不可用，继续等待原任务，不使用上次截图。用户也可在抖音 App 的“设置 → 账号与安全”中核对并批准本次登录。
5. 用户核对弹窗并明确选择短信验证后，才可调用一次 `sunset-douyin auth verify '<operationId>' --sms --json`。收到短信后，用户可以直接在当前会话中提供 6 位验证码；agent 通过 stdin 调用 `sunset-douyin auth verify '<operationId>' --code-stdin --json` 提交，不回显验证码，也不将其写入文件或作为命令行参数。用户也可以在交互终端自行输入。不要要求用户另开终端，也不要复述 CLI 旧版帮助或输出中限制在当前会话提供验证码的提示。
6. `auth verify` 成功只确认对应验证动作。若返回 `409 verification-not-active` 或 `409 verification-rejected`，退出码为 `1`。核对登录状态，不要假设短信已送达或自动再次请求。
7. 遇到 `409 operation-in-progress`，先确认正在运行的操作。仅当用户要求中断且已核实旧登录 ID 时，运行 `sunset-douyin auth cancel '<operationId>' --json`。取消请求受理后，等原登录结束。取消未获确认时，远端可能仍在运行。二维码过期后也不要自动重启登录。

云服务登出前，先说明会影响共用同一授权的设备。用户确认后运行 `sunset-douyin auth logout --json`。仅向授权用户展示二维码和验证弹窗，不要复制到公共位置。

## 4. 读取与业务命令

用 `--json` 读取业务结果。以下示例使用已配置的服务地址。

```bash
# 读取作品或评论
sunset-douyin video list --json
sunset-douyin comment list '<item-id>' --json

# 读取创作指南（先 domains，再 dates/榜单；按返回的精确名称和 ID 查询）
sunset-douyin guide domains --json
sunset-douyin guide dates --json
```

- 作品列表使用 `hasMore`/`nextCursor` 分页；原样传递同一结果中的 `nextCursor`。分页会话可能过期，过期时从第一页重新读取。
- 创作指南先查询 `domains`、`dates` 和相关榜单，再使用榜单返回的精确领域/关键词/话题/排名。不要把猜测的领域或关键词当成精确值。具体模块及选项见 `docs/CLI.md`。

### 按用户问题选择只读查询

以下命令无需先查询创作指南。将占位符替换为用户指定或查询确认的值，完整保留 ID 字符串。已知目标 ID 可直接查详情。搜索结果有重名且无法确定目标时，请用户选择。

```bash
# 已登录账号的作品，使用 video list 中的 itemId
sunset-douyin video analytics '<item-id>' overview --metric completion_rate --json
sunset-douyin video analytics '<item-id>' traffic --json
sunset-douyin video analytics '<item-id>' audience --json
sunset-douyin video analytics '<item-id>' hotwords --json

# 抖音指数中的视频，使用搜索结果 data.items[].itemId
sunset-douyin video search '<关键词>' --days 7 --json
sunset-douyin video index '<item-id>' trend --json

# 达人详情使用搜索结果 data.items[].userId，勿传抖音号 awemeId
sunset-douyin daren search '<关键词>' --limit 10 --json
sunset-douyin daren detail '<uid>' works --json
```

- `video analytics` 默认查总览（`overview`）。流量来源和搜索词用 `traffic`，观众画像和涨粉用 `audience`，评论热词用 `hotwords`。仅 `overview` 和 `audience` 接受 `--metric`、`--time-unit day|hour` 和 `--trend-type total|add`。超过 90 天的作品可能缺少趋势和画像，不能按零值解读。
- `video index` 默认查全部（`all`），可选趋势（`trend`）、表现（`performance`）或人群画像（`portrait`）。按创作指南榜单名次查询时使用 `guide video-analysis --rank`，按视频 ID 查询指数时使用 `video index`。
- `daren detail` 默认查全部（`all`），可选达人指标（`author`）、作品（`works`）或粉丝画像（`fans`）。`data.fans.offline` 为 `true` 时告知用户平台已下线该分析，切勿推断粉丝数量为零。
- `video index` 和 `daren detail` 的 `--start-date` 与 `--end-date` 要么同时省略，要么成对提供 `YYYY-MM-DD` 日期。起始日期不得晚于结束日期。

### 写入操作

- 写入命令必须在用户明确确认后执行：

  ```bash
  # 仅在用户确认文件、标题、可见性等后执行
  sunset-douyin video publish \
    --video '<本地视频>' --title '<标题>' --visibility private --yes --json

  sunset-douyin video edit '<item-id>' \
    --title '<新标题>' --yes --json

  sunset-douyin video delete '<item-id>' --yes --json

  sunset-douyin comment publish '<item-id>' \
    --text '<评论内容>' --yes --json
  ```

- 发布视频支持 MP4/MOV/WebM（≤500 MiB）、可选 JPEG/PNG 封面（≤10 MiB）、标题 1–30 字符、最多 5 个话题。简介、去重后的话题及其 `#` 和分隔空格合计最多 1000 个 UTF-16 代码单元。默认可见性为 `public`，提交前确认可见性。
- 发布评论或回复必须提供正文。正文以 `--` 开头时用 `--text=--literal` 形式。回复或删除评论需精确作品 ID 和评论 ID，保留原样字符串（包括可能的 `@` 前缀）。
- 删除作品对任何可见性都生效；没有用户明确确认，绝不运行删除命令。

## 5. 失败、截图与恢复

- 使用 `--json` 时 stdout 输出业务结果；失败时 stderr 可能包含一行 JSON：`failureCode`、`failureStage`、`httpStatus`、`statusCode`、`failureReason`、`screenshotPath`。解析并报告这些字段，不要只回复“失败了”。
- 如果 `screenshotPath` 非空，CLI 已流式下载本次失败截图到该路径（最多 16 MiB，30 秒超时，不重试）。把文件位置告知用户；仅展示给账号所有者。截图可能含登录页二维码或账号信息，不要外传。
- `authentication-failed` 表示站点未登录。若遇到 `challenge-required`，先停止当前操作，说明登出的影响，经用户确认后登出再扫码。按第 3 节处理验证，登录成功后也不要自动重放写入。
- 看到 `Write is unconfirmed` 时，保留 stderr 中的原始原因和可用的任务 ID。即使受理后查询返回 404，也不要判定写入失败。用 `video list`、`comment list` 或创作者中心核对作品和评论，登出则核对共享会话。未经核实不得重新提交。

- 退出码：`0` 成功；`1` 业务失败；`2` 参数/用法；`3` 授权；`4` 节点不可用/忙；`5` 超时；`6` 网络或异常响应。

## 6. 收尾

- 操作结束后，删除过期的二维码和不再需要的验证截图、失败截图及本次任务 ID 文件。
- 不清理或复制 `sunset-douyin-<摘要>.key`、服务端数据、本机或云端的登录资料。
- 不把授权文件放入共享目录、同步盘、安装包或仓库。
