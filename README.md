# Sunset Douyin CLI (`sunset-douyin`)

用自然语言让 AI 帮你分析自己作品的流量和观众、搜索视频和达人、查热门话题，或管理抖音作品和评论。你也可以直接在终端使用 `sunset-douyin`。

**1.0 正式版**提供两种使用方式。免费版在自己的电脑上运行，无需授权码。云服务按套餐付费，每份授权提供一个专属云端实例，方便多台设备或服务器上的 AI 助手共用登录状态。

> 从旧版升级后想继续用云服务？保留原服务地址和授权文件，运行 `sunset-douyin mode remote`。1.0 默认在自己的电脑上运行，单独设置 `SUNSET_DOUYIN_API` 只会指定服务地址。

## 用 AI 安装

打开能在目标设备上运行终端命令的 AI 助手，例如 DSH、Codex 或 Claude Code。**复制下面整段发给它即可。安装时不需要授权码。**

```text
请按这份指南帮我在当前环境安装 Sunset Douyin CLI。
https://raw.githubusercontent.com/gitcore/douyin-cli/main/INSTALL.md

先检查系统和芯片架构。如果已安装，运行 sunset-douyin --help 验证后告诉我路径，不要覆盖。
从 gitcore/douyin-cli 最新 Release 下载对应程序，核对 SHA256SUMS 后安装到当前用户目录。
平台不支持或校验失败时请停止。不要使用管理员权限，永久修改 PATH 前先问我。
安装后运行 sunset-douyin --help，告诉我安装路径和验证结果。
只安装，不激活、不登录，不读取或索取授权码。
```

使用 Intel 芯片的 Mac？请[联系我们](https://github.com/gitcore/douyin-cli/issues/new?title=Intel%20Mac)

## 手动安装

从 [最新 Release](https://github.com/gitcore/douyin-cli/releases/latest) 下载对应的程序和 `SHA256SUMS`，按[安装指南](INSTALL.md)校验并安装。无需安装 .NET。

| 资产 | 平台 | 说明 |
| --- | --- | --- |
| `sunset-douyin-macos-arm64` | macOS · Apple 芯片 | 单文件 |
| `sunset-douyin-windows-x64.exe` | Windows x64 | Intel / AMD 64 位 |
| `sunset-douyin-windows-arm64.exe` | Windows ARM64 | ARM 64 位 |
| `sunset-douyin-linux-arm64` | Linux arm64 | 单文件，需要 glibc 2.35+ |
| `sunset-douyin-linux-x64` | Linux x64 | 单文件，需要 glibc 2.35+ |
| `SHA256SUMS` | 全部 | 发布资产的 SHA-256 |

## 免费使用

电脑上已安装 Microsoft Edge 时，运行第一条命令，用抖音 App 扫码。登录成功后再运行第二条，查看自己的作品。

```bash
sunset-douyin --edge auth login
sunset-douyin --edge video list --json
```

CLI 为 Edge 单独保存登录状态，不影响日常使用。后续命令也带上 `--edge`，例如 `sunset-douyin --edge guide domains --json`。使用 Chrome 或 Chromium 的配置方法见[安装指南](INSTALL.md#免费版)。

## 使用云服务

将环境变量 `SUNSET_DOUYIN_API` 设为服务方提供的地址。运行第一条命令保存选择，首次激活时再在交互式终端运行第二条，由本人输入授权码。输入不会回显，请勿把授权码发给 AI。

```bash
sunset-douyin mode remote
sunset-douyin license --prompt
```

1. 查看云服务授权状态

   ```bash
   sunset-douyin license --json
   ```

   这条命令只查询授权状态和购买或续费地址。未指定服务地址时，CLI 默认连接 `http://127.0.0.1:5080`。使用域名时请用 HTTPS。

2. 需要登录抖音时，运行以下命令并用抖音 App 扫码

   ```bash
   sunset-douyin auth login --qr-out ./douyin-qr.png --verification-out ./douyin-verification.png \
     --operation-out ./douyin-operation.txt --timeout 180 --json
   ```

   三个输出路径必须不同。CLI 将二维码、最新验证弹窗和登录任务 ID 分别保存到指定文件。请保持原登录命令运行。若出现 `verification-required`，可在抖音 App 的“设置 → 账号与安全”中核对并批准本次登录，或按以下步骤使用短信验证。

   本人核对最新验证弹窗并确认请求短信后，在另一个终端或由正在操作这次登录的 AI 助手运行下方命令。将 `<operationId>` 换成本次登录显示的任务 ID。

   ```bash
   sunset-douyin auth verify '<operationId>' --sms --json
   ```

   收到短信后，可由本人在交互终端输入 6 位验证码，也可在当前会话中把验证码交给正在操作这次登录的 AI 助手；助手通过标准输入调用下方命令提交。验证码只用于本次一次性验证，不写入文件或作为命令行参数。

   ```bash
   sunset-douyin auth verify '<operationId>' --code-stdin --json
   ```

   登录结果以原登录命令的最终状态为准。不要自动重发短信。

   如需中止本次登录，运行 `sunset-douyin auth cancel '<operationId>' --json`。如需清除抖音登录状态，运行 `sunset-douyin auth logout --json`。登出会影响共用该授权的设备。

3. 授权和登录完成后，按下方常用命令使用；续期、重新激活和输入规则见 [INSTALL.md](INSTALL.md)。

## 常用命令

下列示例使用当前模式。通过 Edge 运行时，在 `sunset-douyin` 后加 `--edge`。需要临时使用云服务时加 `--remote`，或用 `--base-url` 指定服务地址。运行 `sunset-douyin mode local` 可将默认模式切回免费版。

```bash
# 从自己的作品列表中选取 itemId，查看流量来源和搜索词
sunset-douyin video list --json
sunset-douyin video analytics '<item-id>' traffic --json

# 在抖音指数搜索视频，用结果中的 itemId 查指数趋势
sunset-douyin video search '城市漫步' --days 7 --json
sunset-douyin video index '<item-id>' trend --json

# 搜索达人，用结果中的 userId 查看热门作品
sunset-douyin daren search '旅行' --limit 10 --json
sunset-douyin daren detail '<user-id>' works --json

# 查询创作指南
sunset-douyin guide domains --json

# 读取作品评论
sunset-douyin comment list '<item-id>' --json

# 发布、编辑、删除需要 --yes，必须先获得用户明确确认
sunset-douyin video publish --video ./work.mp4 --title '新作品' --visibility private --yes --json
```

把尖括号占位符替换为对应的 ID，保留完整数字串。已知 ID 时可直接查询。视频和达人搜索、详情查询都无需先运行 `guide domains`。

若收到 `Write is unconfirmed`，请保留已返回的任务 ID，先用 `video list`、`comment list` 或创作者中心核对实际结果，切勿自动重发。若失败诊断包含截图，可从 stderr 的 JSON 字段 `screenshotPath` 查看本地路径。遇到 `challenge-required` 时，请确认登出影响后重新扫码验证。

完整命令参考见 [docs/CLI.md](docs/CLI.md)。

## Agent Skill

[skills/sunset-douyin/SKILL.md](skills/sunset-douyin/SKILL.md) 是通用 Agent Skills 格式的调用 skill，覆盖安装、授权、扫码登录、读取查询、发布/编辑/删除的确认边界、失败截图和禁止重放等规则。

支持 Agent Skills 的宿主（DSH、Claude Code、Codex 等）：把 `skills/sunset-douyin/` 放进该宿主的 skills 目录，或直接把 `SKILL.md` 提供给 agent。skill 会先按 `INSTALL.md` 安装，再通过 `sunset-douyin` 调用；没有安装 CLI 时不会凭空调用不存在的命令。

## 安全边界

- 不打印、复制、提交或上传 LicenseKey、NodeKey、Cookie、二维码内容和会话数据。授权 Key 文件为 `sunset-douyin-<摘要>.key`（macOS 和 Linux 权限为 `0600`，Windows 仅当前用户有权访问），由用户本人保存。
- 默认不安装到系统目录，不使用 `sudo`；授权文件必须由当前用户可写于可执行文件所在目录。
- 验证由本人确认和完成。不要绕过平台限制或自动重试验证、发布、编辑、回复和删除。
- 只操作授权账号和用户明确指定的内容；发布、编辑、回复、删除前必须让用户确认目标、文案和可见性。
