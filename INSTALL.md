# 安装 Sunset Douyin CLI

从 [GitHub Releases](https://github.com/gitcore/douyin-cli/releases/latest) 选择与你的系统和芯片匹配的程序。无需安装 .NET。

| 设备 | 下载文件 |
| --- | --- |
| Apple 芯片 Mac | `sunset-douyin-macos-arm64` |
| Windows · Intel 或 AMD 64 位 | `sunset-douyin-windows-x64.exe` |
| Windows · ARM64 | `sunset-douyin-windows-arm64.exe` |
| Linux · x64 | `sunset-douyin-linux-x64` |
| Linux · arm64 | `sunset-douyin-linux-arm64` |

使用 Intel 芯片的 Mac？请[联系我们](https://github.com/gitcore/douyin-cli/issues/new?title=Intel%20Mac)

> 交给 AI 安装时，先确认平台和处理器，只执行对应章节。下载后校验 SHA256SUMS，安装到当前用户的专用目录并验证 --help。只安装，不激活、不登录、不读取卡密。校验失败或目录不安全时停止。

## macOS · Apple 芯片

在「关于本机」里查看芯片。请在原生终端运行下列命令。如在 Apple 芯片 Mac 上使用 Rosetta，请先切回原生终端。

```bash
(
  set -eu
  test "$(uname -sm)" = "Darwin arm64"
  asset=sunset-douyin-macos-arm64
  base=https://github.com/gitcore/douyin-cli/releases/latest/download
  work="$(mktemp -d)"
  cd "$work"
  curl -fL --retry 3 -o "$asset" "$base/$asset"
  curl -fL --retry 3 -o SHA256SUMS "$base/SHA256SUMS"
  grep -E "^[0-9a-f]{64}  ${asset}$" SHA256SUMS > mac.sha256
  shasum -a 256 -c mac.sha256
  bin="$HOME/.local/bin"
  umask 077
  mkdir -p "$bin"
  test ! -L "$bin"
  test "$(stat -f %u "$bin")" = "$(id -u)"
  test $(( 0$(stat -f %Lp "$bin") & 022 )) -eq 0
  test ! -L "$bin/sunset-douyin"
  install -m 755 "$asset" "$bin/sunset-douyin"
  "$bin/sunset-douyin" --help
)
```

当前终端如需补充命令路径，运行 `export PATH="$HOME/.local/bin:$PATH"`。如需永久生效，请确认后将其加入用户的 shell 配置。安装目录不能有扩展 ACL。macOS 版本使用本地签名，未经 Apple 公证，请核对来源和校验值，不要关闭系统保护。

## Windows · x64 和 ARM64

用普通用户打开 PowerShell。以下命令会选择本机架构，校验文件并安装到个人目录。无需管理员权限。Windows 版本未做代码签名，请确认下载来源。

```powershell
$ErrorActionPreference = 'Stop'
$arch = switch ([System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture.ToString()) {
    'X64'   { 'x64' }
    'Arm64' { 'arm64' }
    default { throw '请确认 Windows 系统架构' }
}
$asset = "sunset-douyin-windows-$arch.exe"
$base = 'https://github.com/gitcore/douyin-cli/releases/latest/download'
$dir = Join-Path $env:LOCALAPPDATA 'Sunset\DouyinCLI'
$exe = Join-Path $dir 'sunset-douyin.exe'
$null = New-Item -Type Directory -Path $dir -Force
if ((Get-Item $dir).Attributes -band [IO.FileAttributes]::ReparsePoint) { throw '请使用本机普通目录' }
if ((Test-Path $exe) -and ((Get-Item $exe).Attributes -band [IO.FileAttributes]::ReparsePoint)) { throw '命令路径指向链接' }
$tmp = Join-Path $dir ([IO.Path]::GetRandomFileName())
try {
    Invoke-WebRequest -UseBasicParsing "$base/$asset" -OutFile $tmp
    Invoke-WebRequest -UseBasicParsing "$base/SHA256SUMS" -OutFile "$tmp.sha256"
    $sums = Get-Content -LiteralPath "$tmp.sha256"
    $line = @($sums | Where-Object { $_ -match ('^[0-9a-f]{64}  ' + [regex]::Escape($asset) + '$') })
    if ($line.Count -ne 1 -or (Get-FileHash $tmp -Algorithm SHA256).Hash -ne $line[0].Substring(0,64)) {
        throw 'SHA256 校验失败'
    }
    Move-Item -LiteralPath $tmp -Destination $exe -Force
} finally {
    if (Test-Path $tmp) { Remove-Item -LiteralPath $tmp }
    if (Test-Path "$tmp.sha256") { Remove-Item -LiteralPath "$tmp.sha256" }
}
$env:Path = "$dir;$env:Path"
sunset-douyin --help
```

上述命令只修改当前 PowerShell 的 PATH。需要永久使用时，将 `%LOCALAPPDATA%\Sunset\DouyinCLI` 添加到用户环境变量 Path，重新打开 PowerShell 后执行 `Get-Command sunset-douyin`。不要把程序放进共享、同步或链接目录。

## Linux（glibc 2.35+）

1. 根据架构选择发布资产。下载、校验和后续安装应在同一个 shell 会话中执行，以保留 `work` 与 `asset` 变量。

```bash
set -euo pipefail
case "$(uname -m)" in
  aarch64|arm64) asset=sunset-douyin-linux-arm64 ;;
  x86_64|amd64) asset=sunset-douyin-linux-x64 ;;
  *) echo '仅支持 Linux arm64 和 x64。' >&2; exit 1 ;;
esac
work="$(mktemp -d)"
base='https://github.com/gitcore/douyin-cli/releases/latest/download'
curl -fL --retry 3 -o "$work/$asset" "$base/$asset"
curl -fL --retry 3 -o "$work/SHA256SUMS" "$base/SHA256SUMS"
(cd "$work" && sha256sum -c --ignore-missing SHA256SUMS)
```

输出中应看到本次下载的 `sunset-douyin-linux-*: OK`。校验和只能确认文件完整性，仍需确认下载来源是服务提供者指定的可信仓库。

2. 安装到当前用户的 `$HOME/.local/bin`。CLI 会在可执行文件所在目录保存 `sunset-douyin-<摘要>.key`，所以该目录必须由当前用户拥有，且组和其他用户不可写（通常为 `755` 或 `700`）：

```bash
install -d -m 755 "$HOME/.local/bin"
test -d "$HOME/.local/bin"
test ! -L "$HOME/.local/bin"
test ! -L "$HOME/.local/bin/sunset-douyin"
test "$(stat -c %U "$HOME/.local/bin")" = "$(id -un)"
test $(( 0$(stat -c %a "$HOME/.local/bin") & 022 )) -eq 0
install -m 755 "$work/$asset" "$HOME/.local/bin/sunset-douyin"
"$HOME/.local/bin/sunset-douyin" --help
```

如果上述目录检查失败，不要改用 `sudo` 或放宽目录权限；请换一个当前用户拥有、组/其他用户不可写的目录，或让用户本人处理。目录也不应有扩展 ACL，否则 CLI 会拒绝保存授权。

3. `--help` 应正常退出并列出 `mode`、`browser`、`license`、`auth`、`guide`、`daren`、`video`、`comment`。然后确认实际交互 shell 能找到命令：

```bash
command -v sunset-douyin
sunset-douyin --help
```

若新 shell 的 `PATH` 不包含 `$HOME/.local/bin`，仅在获得用户授权时，在该 shell 实际使用的配置文件中追加一次；不要覆盖文件、重复添加或创建同名命令。当前终端可先运行 `export PATH="$HOME/.local/bin:$PATH"` 验证。

4. 云服务用户在原目录更新程序会保留已有授权文件；把程序移到其他目录或换一个安装目录后，需要用原卡密和原服务地址重新运行一次 `sunset-douyin --remote license --prompt`（已生效的授权不会重复创建实例）。

## 安装完成后

**到此停止并报告**安装位置、PATH 改动和验证结果。任何一步失败都要停下说明原因。不要使用 `sudo` 或关闭系统保护。校验和只能检查文件完整性，仍需确认服务提供者来源。

## 免费版

1.0 默认在自己的电脑上运行，无需授权码。AI 仅在用户另行要求使用时继续以下步骤。

已安装 Microsoft Edge 时，每次调用都加 `--edge`。登录状态单独保存，日常使用的 Edge 配置保持不变。

```bash
sunset-douyin --edge auth login
sunset-douyin --edge video list --json
```

使用已安装的 Google Chrome 或 Chromium 时，把下面的占位符换成程序本身的绝对路径。首次登记后，登录和后续查询使用同一份独立配置。

```bash
sunset-douyin browser install --chromium-path "<程序绝对路径>"
sunset-douyin --local auth login
sunset-douyin --local video list --json
```

运行 `sunset-douyin browser status --json` 查看状态。用 `sunset-douyin browser stop` 停止本机实例。切换运行方式不会迁移抖音登录状态。

## 云服务

云服务按套餐收费。将 `SUNSET_DOUYIN_API` 设置为服务方提供的地址，再运行 `sunset-douyin mode remote` 保存默认模式。旧版用户沿用原服务地址和授权文件即可。只设置地址不会切换模式。

运行 `sunset-douyin mode` 查看当前模式，运行 `sunset-douyin mode local` 切回免费版。单次命令选项优先于环境变量 `SUNSET_DOUYIN_MODE=local|remote`，环境变量优先于已保存的设置。

### 用户另行要求激活时

AI 不主动查询已有授权或更换卡密。仅在用户确认首次激活或明确要求换卡后继续。默认连接本机 `http://127.0.0.1:5080`。使用远程服务时，请用服务方提供的可信地址设置 `SUNSET_DOUYIN_API`，或在命令中传入 `--base-url <地址>`。显式参数优先，空值会在发送请求前报错。沿用已有配置时请省略该选项。明文 HTTP 只允许 IP 字面量，主机名必须使用 HTTPS。

**用户亲自激活**时，在交互终端运行下面的命令，由用户本人输入授权。`sunset-douyin --remote license` 不带参数只检查当前授权与购买/续费页，不会激活，也不会提示输入卡密。位置参数可能留在 shell 历史中；不想留痕时使用 `sunset-douyin --remote license --prompt`，输入不会回显，或使用 `sunset-douyin --remote license --stdin` 并从受限输入提供一行卡密。`--prompt` 在 stdin 被重定向（例如管道、文件或多数非交互工具）时会在本地报用法错误，不读取输入也不发起请求。

```bash
sunset-douyin --remote license --prompt
```

**用户明确授权 AI 代激活**时，若当前宿主能向用户展示可交互终端，AI 可在获得确认后运行 `sunset-douyin --remote license --prompt [--json]`，由用户亲自在终端输入卡密；AI 不得读取、代填、回显或记录输入。Windows 请由用户在 PowerShell 中亲自执行 `sunset-douyin --remote license --prompt`。在 macOS 和 Linux 上，宿主无法提供交互终端时，由用户指定仅本人可读的本地卡密文件。AI 只核对路径和文件属性，确认是当前用户所有的普通文件，权限为 `600` 或 `400`。将下方路径换成实际路径，让 shell 直接重定向到 CLI。禁止 AI 打开、打印、复制或上传卡密，禁止将卡密写入聊天、命令参数、环境变量或日志。

```bash
sunset-douyin --remote license --stdin --json < "/用户指定的私有文件路径"
```

首次有效激活才会在服务端创建专属云端实例。请等待命令完成。只有服务端返回 HTTP 200 且状态为 `active`，CLI 才会保存卡密。若激活超时，请由用户核对授权状态后决定是否用原卡密和服务地址再次激活。多台机器使用同一授权会共用同一云端实例。需要登录抖音时，再由用户单独运行 `sunset-douyin --remote auth login` 并亲自扫码。

激活后可运行 `sunset-douyin --remote license` 查看归属邮箱、有效期或待激活天数、七天保留截止、是否可续期/需要重新激活，以及服务提供者配置的购买/续费页；`--open` 在安全校验后打开该页面。使用另一张未激活的卡密自助续期时运行 `sunset-douyin --remote license renew '<renewal-key>'`（或 `--stdin`），本机原来的卡密不会被替换。已结束的授权续期后进入待激活态，运行 `sunset-douyin --remote license reactivate` 用本机原卡密再次创建实例。卡密不会写入命令输出；不要把卡密贴到聊天、日志或公开终端记录中。

授权文件位于实际 `sunset-douyin` 可执行文件所在目录，文件名为 `sunset-douyin-<摘要>.key`，每个服务地址单独保存。安装目录须由当前用户拥有。macOS 和 Linux 的目录不得允许组或其他用户写入，文件权限为 `0600`。Windows 授权文件使用仅当前用户可访问的受保护 ACL。文件包含明文卡密，请勿分享、上传或放入同步目录。旧版本在 `~/.config/sunset-douyin/licenses/` 下的授权文件不会自动读取。移动程序且未带走授权文件，或升级到新的可执行文件目录后，请本人用原卡密和原服务地址运行 `sunset-douyin --remote license --prompt`（已生效的授权不会重复创建实例）；若本机仍保存原卡密而只是需要重建实例，可用 `sunset-douyin --remote license reactivate`。

完整命令见 [CLI 参考](https://github.com/gitcore/douyin-cli/blob/main/docs/CLI.md)，给其他 agent 调用的规则见 [SKILL.md](https://github.com/gitcore/douyin-cli/blob/main/skills/sunset-douyin/SKILL.md)。
