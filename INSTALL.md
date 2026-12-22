# 安装 Sunset Douyin CLI

支持 Linux arm64/x64（glibc 2.35+，不支持 musl/Alpine）。发布包从 [Releases](https://github.com/gitcore/douyin-cli/releases/latest) 获取。

> 给 AI：先运行 `uname -s` 和 `uname -m` 确认平台，只执行下文 Linux 章节。只安装，不激活、不登录、不读取卡密。

发布资产：

- `sunset-douyin-linux-arm64`、`sunset-douyin-linux-x64`：Linux 单文件程序
- `SHA256SUMS`：发布资产的校验和

把本文件连同对应平台的发布包（或下载地址）交给能操作终端的 AI，即可准备安装。AI 必须先确认平台并执行对应步骤；没有可信来源时先向用户确认，不要猜下载地址。

## 给 AI 的安装步骤

### 1. 确认平台

```bash
uname -s
uname -m
```

- `Linux` + `aarch64`/`arm64` 或 `x86_64`/`amd64`：执行下文 Linux 章节。要求 glibc 2.35+，不支持 musl/Alpine。
- 其他组合（包括 Windows 和其他架构）：停止并报告不支持。

### 2. Linux（glibc 2.35+）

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
test -d "$HOME/.local/bin" && test ! -L "$HOME/.local/bin"
test "$(stat -c %U "$HOME/.local/bin")" = "$(id -un)"
test $(( 0$(stat -c %a "$HOME/.local/bin") & 022 )) -eq 0
install -m 755 "$work/$asset" "$HOME/.local/bin/sunset-douyin"
"$HOME/.local/bin/sunset-douyin" --help
```

如果上述目录检查失败，不要改用 `sudo` 或放宽目录权限；请换一个当前用户拥有、组/其他用户不可写的目录，或让用户本人处理。目录也不应有扩展 ACL，否则 CLI 会拒绝保存授权。

3. `--help` 应正常退出并列出 `license`、`auth`、`guide`、`video`、`comment`。然后确认实际交互 shell 能找到命令：

```bash
command -v sunset-douyin
sunset-douyin --help
```

若新 shell 的 `PATH` 不包含 `$HOME/.local/bin`，仅在获得用户授权时，在该 shell 实际使用的配置文件中追加一次；不要覆盖文件、重复添加或创建同名命令。当前终端可先运行 `export PATH="$HOME/.local/bin:$PATH"` 验证。

4. 同一目录下原地覆盖更新二进制会保留已有授权文件；把程序移到其他目录或换一个安装目录后，需要用原卡密和原服务地址重新运行一次 `license`（已生效的授权不会重复创建实例）。

### 3. 安装完成后

**到此停止并报告**安装位置、PATH 改动和验证结果。任何一步失败都要停下说明原因。不要使用 `sudo` 或关闭系统保护。校验和只能检查文件完整性，仍需确认服务提供者来源。

## 用户另行要求激活时

AI 不主动查询已有授权或更换卡密。仅在用户确认首次激活或明确要求换卡后继续。程序默认使用内部服务地址 `http://127.0.0.1:5080`；不在 Index 本机运行时要设置 `SUNSET_DOUYIN_API='<地址>'` 使用配置地址，或在命令中使用 `--base-url '<地址>'`（显式参数优先）。明文 HTTP 只允许 IP 字面量，主机名必须使用 HTTPS。

**用户亲自激活**时，在交互终端运行下面的命令，由用户本人输入授权。`sunset-douyin license` 不带参数只检查当前授权与购买/续费页，不会激活，也不会提示输入卡密。位置参数可能留在 shell 历史中；不想留痕时使用 `sunset-douyin license --prompt`，输入不会回显，或使用 `sunset-douyin license --stdin` 并从受限输入提供一行卡密。`--prompt` 在 stdin 被重定向（例如管道、文件或多数非交互工具）时会在本地报用法错误，不读取输入也不发起请求。

```bash
sunset-douyin license '<key>'
sunset-douyin license --prompt
```

**用户明确授权 AI 代激活**时，若当前宿主能向用户展示可交互终端，AI 可在获得确认后运行 `sunset-douyin license --prompt [--json]`，由用户亲自在终端输入卡密；AI 不得读取、代填、回显或记录输入。宿主无法提供交互终端时，由用户指定仅本人可读的本地卡密文件。AI 只核对路径和文件属性，确认是当前用户所有的普通文件，权限为 `600` 或 `400`。将下方路径换成实际路径，让 shell 直接重定向到 CLI。禁止 AI 打开、打印、复制或上传卡密，禁止将卡密写入聊天、命令参数、环境变量或日志。

```bash
sunset-douyin license --stdin --json < "/用户指定的私有文件路径"
```

首次有效激活才会在服务端创建专属浏览器。请等待命令完成。只有服务端返回 HTTP 200 且状态为 `active`，CLI 才会保存卡密。超时后可用同一卡密和服务地址重试。多台机器使用同一授权会共用同一浏览器。需要登录抖音时，再由用户单独运行 `sunset-douyin auth login` 并亲自扫码。

激活后可运行 `sunset-douyin license` 查看归属邮箱、有效期或待激活天数、七天保留截止、是否可续期/需要重新激活，以及服务提供者配置的购买/续费页；`--open` 在安全校验后打开该页面。使用另一张未激活的卡密自助续期时运行 `sunset-douyin license renew '<renewal-key>'`（或 `--stdin`），本机原来的卡密不会被替换。已结束的授权续期后进入待激活态，运行 `sunset-douyin license reactivate` 用本机原卡密再次创建实例。卡密不会写入命令输出；不要把卡密贴到聊天、日志或公开终端记录中。

授权文件位于实际 `sunset-douyin` 可执行文件所在目录，文件名为 `sunset-douyin-<摘要>.key`，每个服务地址单独保存（Linux arm64/x64）。Linux 安装到 `~/.local/bin/`。该目录必须归当前用户所有，且组和其他用户不可写；文件权限为 `0600`。文件包含明文卡密，请勿分享、上传或放入同步目录。旧版本在 `~/.config/sunset-douyin/licenses/` 下的授权文件不会自动读取。移动程序且未带走授权文件，或升级到新的可执行文件目录后，请本人用原卡密和原服务地址运行 `sunset-douyin license '<key>'`（已生效的授权不会重复创建实例）；若本机仍保存原卡密而只是需要重建实例，可用 `sunset-douyin license reactivate`。

完整命令见 [CLI 参考](https://github.com/gitcore/douyin-cli/blob/main/docs/CLI.md)，给其他 agent 调用的规则见 [SKILL.md](https://github.com/gitcore/douyin-cli/blob/main/skills/sunset-douyin/SKILL.md)。
