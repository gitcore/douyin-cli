# Sunset Douyin CLI (`sunset-douyin`)

用自然语言让 AI 帮你分析自己作品的流量和观众、搜索视频和达人、查热门话题，或管理抖音作品和评论。你也可以直接在终端使用 `sunset-douyin`。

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

## 安装后由本人激活和登录

先将 `SUNSET_DOUYIN_API` 设为服务方提供的地址，或通过 `--base-url` 指定。首次使用时，在安装 CLI 的环境里打开交互式终端，亲自执行以下命令，按提示输入授权码。输入不会回显，请勿把授权码发给 AI。

```bash
sunset-douyin license --prompt
```

1. 查看本机授权状态

   ```bash
   sunset-douyin license --json
   ```

   这条命令只查询授权状态和购买或续费地址。未指定服务地址时，CLI 默认连接 `http://127.0.0.1:5080`。使用域名时请用 HTTPS。

2. 需要登录抖音时，运行以下命令并用抖音 App 扫码

   ```bash
   sunset-douyin auth login --qr-out ./douyin-qr.png --verification-out ./douyin-verification.png \
     --operation-out ./douyin-operation.txt --timeout 180 --json
   ```

   `--qr-out` 只保存官方二维码 PNG，`--operation-out` 会在接受登录时以 `0600` 原子写入 `operationId`（同时输出到 stderr）。若抖音要求身份验证，页面会保持打开并进入 `verification-required`；CLI 会在验证弹窗变化时更新 `--verification-out`（只包含验证弹窗的截图），并提示 `operationId` 和验证命令。自动登录流程不会自动点击验证控件或填写验证码。用户明确确认后，可请求发送短信；用户可在聊天中直接发来本次一次性 6 位短信验证码，并通过标准输入提交一次：

   ```bash
   # 用户确认后请求点击“接收短信验证码”
   sunset-douyin auth verify '<operationId>' --sms --json

   # 收到短信后通过标准输入提交 6 位验证码（不要写在命令行参数中）
   printf '%s\n' '<6-digit-code>' | sunset-douyin auth verify '<operationId>' --code-stdin --json

   # 如需中断旧登录并重新扫码（避免 409 operation-in-progress）
   sunset-douyin auth cancel '<operationId>' --json
   ```

   也可到抖音 App 的“设置 → 账号与安全”中查看异常登录并同意。认证成功后页面才会关闭；取消、二维码到期或超时仍会清理页面。

   如需清理当前专属 Browser 内抖音域名（`*.douyin.com`）的标签页、Cookie 和源存储（例如遇到 `challenge-required` 后重新登录前）：

   ```bash
   sunset-douyin auth logout --json
   ```

3. 授权和登录完成后，按下方常用命令使用；续期、重新激活和输入规则见 [INSTALL.md](INSTALL.md)。

## 常用命令

直接使用下列命令；如需使用其他服务地址，可设置 `SUNSET_DOUYIN_API='<地址>'` 或在命令中加 `--base-url '<地址>'`（显式参数优先）。明文 HTTP 只允许 IP 字面量，主机名必须使用 HTTPS。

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

写入操作结果不明时，先查看作品/评论列表，不要重复提交。若失败诊断提供截图，保存路径在 stderr 的 JSON `screenshotPath` 字段中。遇到 `challenge-required` 时，请先运行 `sunset-douyin auth logout` 登出，再运行 `sunset-douyin auth login` 重新登录并走登录流程完成验证。

完整命令参考见 [docs/CLI.md](docs/CLI.md)。

## Agent Skill

[skills/sunset-douyin/SKILL.md](skills/sunset-douyin/SKILL.md) 是通用 Agent Skills 格式的调用 skill，覆盖安装、授权、扫码登录、读取查询、发布/编辑/删除的确认边界、失败截图和禁止重放等规则。

支持 Agent Skills 的宿主（DSH、Claude Code、Codex 等）：把 `skills/sunset-douyin/` 放进该宿主的 skills 目录，或直接把 `SKILL.md` 提供给 agent。skill 会先按 `INSTALL.md` 安装，再通过 `sunset-douyin` 调用；没有安装 CLI 时不会凭空调用不存在的命令。

## 安全边界

- 不打印、复制、提交或上传 LicenseKey、NodeKey、Cookie、二维码内容和会话数据。授权 Key 文件为 `sunset-douyin-<摘要>.key`（macOS 和 Linux 权限为 `0600`，Windows 仅当前用户有权访问），由用户本人保存。
- 默认不安装到系统目录，不使用 `sudo`；授权文件必须由当前用户可写于可执行文件所在目录。
- 不自动点击“接收短信验证码”等验证控件，不绕过平台限制，不自动重放写入请求。经用户确认后可触发一次短信发送，用户可在聊天中提供本次一次性 6 位短信验证码并通过 `--code-stdin` 提交一次（不要写入文件、放进命令行参数或回显）。
- 只操作授权账号和用户明确指定的内容；发布、编辑、回复、删除前必须让用户确认目标、文案和可见性。
