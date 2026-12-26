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

- **程序默认使用内部服务地址 `http://127.0.0.1:5080`。** 不在 Index 本机运行时设置 `SUNSET_DOUYIN_API` 使用配置地址；`--base-url` 优先于环境变量和默认值。HTTPS 可使用主机名；明文 HTTP 只允许 IP 字面量，不要使用未确认的地址。
- **不要泄露或读取卡密。** 不打开、打印、复制、提交或上传 `sunset-douyin-<摘要>.key`；不把 `dyk_` 卡密写进聊天、命令参数、URL、环境变量、日志或命令历史。不得把卡密发送到未确认的地址。
- **不在未获授权时激活或换卡。** 默认安装后停止。用户明确要求激活时，优先让用户在自己的终端输入；用户明确授权 AI 代激活时，只能用用户指定的仅本人可读文件并通过 stdin 重定向，AI 不读取文件内容。
- **写入前必须得到用户确认。** 发布、编辑、回复、删除都会向外部站点写入；确认目标 ID、文本/标题/可见性和媒体文件后再加 `--yes`，不得自行推断后提交。
- **不要自动绕过或反复尝试平台验证，也不要在未获确认前点击验证控件。** 遇到 `verification-required` 时保持页面打开并等待用户确认验证方式；未经用户明确确认，不点击“接收短信验证码”或其他验证控件。**用户可在聊天中直接发送本次登录的一次性 6 位短信验证码**；收到后必须接受并立即通过 `sunset-douyin auth verify '<operationId>' --code-stdin --json` 从标准输入提交一次，不要拒绝，也不要要求用户写入临时文件（如 `.login-code`）。仍须遵守：禁止把验证码放进命令行参数、写入文件、回显或自动重试；授权卡密 `dyk_...` 依然严禁发到聊天中。也可提示用户在抖音 App 的“设置 → 账号与安全”中查看异常登录并同意。其他操作的 `challenge-required`（包括状态码 `2046`）需立即停止，建议先运行 `sunset-douyin auth logout` 登出，再运行 `sunset-douyin auth login` 重新登录并走登录流程完成验证（写操作结果未明时勿重复提交，恢复后先核对列表）。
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

CLI、服务和 Browser 应配套升级；如果 CLI 与服务端版本不匹配，应报告不匹配，而不是回退到旧协议或重复提交操作。

## 2. 授权状态与激活

只在用户要求执行需要授权的操作时检查状态（如覆盖服务地址，按需在命令中加 `--base-url '<可信地址>'`）：

```bash
sunset-douyin license --json
```

无位置参数时只检查当前授权并显示续期/购买页；不会激活，也不会提示输入卡密。`--open` 打开服务提供者返回的页面。

仅在用户确认首次激活或明确要更换卡密时操作：

- **用户亲自激活**：在交互终端中让用户亲自输入，不在聊天中索要卡密。优先让用户运行隐藏输入：

  ```bash
  sunset-douyin license --prompt
  ```

  `--prompt` 仅在 stdin 是未被重定向的交互式终端时读取键盘输入，输入不回显，也不会出现在命令参数或 shell 历史中；非交互 stdin（管道、文件或多数工具调用）会在本地报用法错误且不消费输入。如果当前宿主能向用户展示可交互终端，且用户明确同意，agent 可以启动该命令并让用户直接输入，但不得读取、代填、回显或记录输入。否则让用户在自己的终端运行。不要用位置参数代替隐藏输入。

- **用户明确授权 AI 代激活**：只使用用户指定的仅本人可读卡密文件。Windows 请优先让用户在交互终端执行 `sunset-douyin license --prompt`。以下是 macOS 和 Linux 的 Bash 示例，先核对文件为普通文件、当前用户所有、权限 `600` 或 `400`。禁止打开或打印内容。

  ```bash
  sunset-douyin license --stdin --json < '<用户指定的私有文件路径>'
  ```

只有服务端返回 HTTP 200 且状态为 `active` 时 CLI 才会保存卡密。等待命令完成；超时可用同一卡密重试。激活后再运行 `sunset-douyin license --json` 查看状态、归属邮箱、有效期、续期或重新激活需求。`--prompt` 不能在被重定向的标准输入上运行；此时改用上面经用户授权的私有文件重定向。

续期使用 `license renew`；若返回 `unactivated`，再按提示运行 `license reactivate`。不要替换本机原卡密文件，也不要主动进行这些操作，除非用户明确要求。

## 3. 扫码登录

1. 先确认用户现在能马上扫码。二维码有效时间很短（通常约 80 秒），生成后立即把二维码交给用户。`--qr-out` 只保存官方二维码 PNG，不要期望或展示整页登录截图。
2. 在后台启动登录，使用新的输出文件：

   ```bash
   sunset-douyin auth login --qr-out './douyin-qr.png' --verification-out './douyin-verification.png' \
     --operation-out './douyin-operation.txt' --timeout 180 --json
   ```

3. 等待二维码 PNG 出现后立即展示给用户（文件预览或内嵌图片），提示用户在有效期内用抖音 App 扫码。不要先等命令结束；命令会继续轮询，直到登录成功、超时或取消。CLI 会在接受登录时向 stderr 输出 `Operation ID: ...`，并以 `0600` 权限写入 `--operation-out`。
4. CLI 在 `--qr-out` 写入仅二维码的 PNG（Unix 上以 `0600` 原子写入）。进入验证阶段后，CLI 会持续把只包含验证弹窗的截图写入 `--verification-out`，并把 `operationId`、验证命令和保存路径写到 stderr。使用后或过期后删除二维码和 operation 文件。
5. 完成后读取 stdout 的 JSON 快照和 stderr 诊断：
   - 成功：按快照中的状态确认，再继续用户的后续任务。
   - `qr-expired`：二维码已过期，停止并清理二维码。等用户重新确认能扫码后再生成，不自动连续重试。
   - 运行中进入 `verification-required`（不是最终失败）：页面保持打开。立即把最新验证弹窗截图和 CLI 提示交给用户。自动登录流程不会自动点击验证控件或填写验证码。仅在用户明确确认后，才可调用 `sunset-douyin auth verify '<operationId>' --sms --json` 请求点击一次“接收短信验证码”；用户可在聊天中直接发来本次一次性 6 位数字验证码，收到后直接通过标准输入提交一次（不要拒绝、不要要求用户写入 `.login-code` 文件，也严禁把验证码放进命令行参数、落盘、回显或失败后自动重试）：

     ```bash
     printf '%s\n' '<6位验证码>' | sunset-douyin auth verify '<operationId>' --code-stdin --json
     ```

     `auth verify` 只在登录处于 `verification-required` 阶段时执行一次，非验证阶段直接返回 `409`。请求发送短信后，等待片刻并检查 `--verification-out` 是否更新为输入验证码页面；若返回 `409 verification-rejected`，说明弹窗未切换到短信输入页，不要假定短信已发送。也可由用户在抖音 App“设置 → 账号与安全”中查看异常登录并同意。之后继续轮询，直到成功、超时或取消；不要把该阶段当作失败提前终止。
   - **重新登录 / 遇到 `409 operation-in-progress`**：旧登录仍停在验证阶段时，先读取 `./douyin-operation.txt`（或上次 stderr 的 `Operation ID`）并运行 `sunset-douyin auth cancel '<operationId>' --json` 取消旧会话，确认结束后再重新运行 `auth login --operation-out ./douyin-operation.txt`。
   - `challenge-required`（非扫码操作或旧版节点）：立即停止，不要自动重试。先运行 `sunset-douyin auth logout` 登出，再运行 `sunset-douyin auth login` 重新登录并走登录流程完成验证。若 stderr 给出 `screenshotPath`，把截图交给用户查看；截图不代表验证成功。

如需清理浏览器内的抖音登录态，运行：

```bash
sunset-douyin auth logout --json
```

该命令仅清理当前专属 Browser 内 `*.douyin.com` 的标签页、Cookie 与源存储，不影响其他站点。

不要把二维码或验证截图复制到公共位置，也不要与未授权的人分享。取消/超时后不要重放登录操作。验证阶段截图只包含验证弹窗，不应被当作整页截图或登录成功证明。

## 4. 读取与业务命令

程序默认使用内部服务地址 `http://127.0.0.1:5080`；设置 `SUNSET_DOUYIN_API='<可信地址>'` 可使用配置地址，`--base-url '<可信地址>'` 优先于环境变量和默认值。明文 HTTP 只允许 IP 字面量，主机名必须使用 HTTPS。用 `--json` 读取稳定输出。示例：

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

- 视频发布接受 MP4/MOV/WebM（≤500 MiB）、可选 JPEG/PNG 封面（≤10 MiB）、标题 1–30 字符、简介最多 1000 字符、最多 5 个话题；默认可见性 `public`。除非用户明确要求公开，优先确认后再决定可见性。
- 回复/删除评论需精确作品 ID 和评论 ID；保留原样字符串（包括可能的 `@` 前缀）。
- 删除作品对任何可见性都生效；没有用户明确确认，绝不运行删除命令。

## 5. 失败、截图与恢复

- 使用 `--json` 时 stdout 输出业务结果；失败时 stderr 可能包含一行 JSON：`failureCode`、`failureStage`、`httpStatus`、`statusCode`、`failureReason`、`screenshotPath`。解析并报告这些字段，不要只回复“失败了”。
- 如果 `screenshotPath` 非空，CLI 已流式下载本次失败截图到该路径（最多 16 MiB，30 秒超时，不重试）。把文件位置告知用户；仅展示给账号所有者。截图可能含登录页二维码或账号信息，不要外传。
- `authentication-failed` 表示站点未登录：在用户要求下重新运行扫码登录后再重试业务命令。
- 扫码登录的 `verification-required` 是进行中的验证阶段：CLI 会把只含验证弹窗的截图保存到 `--verification-out`（默认 `./douyin-verification.png`），页面保持打开；未经用户确认不要点击“接收短信验证码”或其他验证控件。用户可在聊天中直接发送本次一次性 6 位短信验证码，收到后直接通过 `sunset-douyin auth verify '<operationId>' --code-stdin --json` 提交一次，不要拒绝或要求用户写入临时文件；勿把验证码放进命令行参数、文件、回显或自动重试。也可让用户在抖音 App“设置 → 账号与安全”中查看异常登录并同意。认证成功后才是最终成功；取消、二维码到期或超时仍会清理页面。
- 其他操作的 `challenge-required`（通常状态码 `2046`）需立即停止并不要自动重试。统一建议先运行 `sunset-douyin auth logout` 登出，再运行 `sunset-douyin auth login` 重新登录并通过登录流程完成验证；若用户看不到验证入口，直接告知该事实并联系管理员。写操作结果未明时先核对列表，勿重复提交。
- 写入请求超时、网络中断或结果不明确时，先按返回的 `itemId`/评论区重新查询核对；在确认之前不要再次提交。CLI 不会自动重放写入。
- 退出码：`0` 成功；`1` 业务失败；`2` 参数/用法；`3` 授权；`4` 节点不可用/忙；`5` 超时；`6` 网络或异常响应。

## 6. 收尾

- 删除过期的二维码文件和不再需要的验证/失败截图。
- 不清理或复制 `sunset-douyin-<摘要>.key`、服务端数据、Browser 资料或浏览器登录态。
- 不把授权文件放入共享目录、同步盘、安装包或仓库。
