# ADB Termux 工具集

通过 ADB 在 Android 手机的 Termux 环境中执行命令。提供两套工具、三种 shell（bash / PowerShell / cmd），覆盖一次性命令执行和交互式终端两种使用场景。

> [!IMPORTANT]
> **启动前请先在 Android 手机上运行 Termux。**
> 如果 Termux 没有运行，脚本可能无法正常启动，并可能导致包括连接超时在内的各种问题。

## 工具一览

| 工具 | 用途 | 脚本 |
| --- | --- | --- |
| `adb-termux` | 一次性执行一条命令并返回结果，适合脚本自动化和批量操作 | `adb-termux.sh` / `adb-termux.ps1` / `adb-termux.bat` |
| `termux-ssh` | 交互式 SSH 终端，支持 tab 补全、方向键、nano/vim、job control | `termux-ssh.sh` / `termux-ssh.ps1` / `termux-ssh.bat` |

`bin/` 目录（如果存在）是与根目录相同的可部署副本，已被 `.gitignore` 忽略。

## 前置条件

- Android 手机已开启 USB 调试，并通过 ADB 连接、授权（`adb devices` 中设备状态为 `device`）
- 手机已安装 Termux，**启动脚本前先打开并运行 Termux**
- 电脑已安装 Android Platform Tools（`adb`）
- 使用 `termux-ssh` 时，Termux 内需要已安装并配置 sshd（OpenSSH）

## 使用说明

### `adb-termux` — 一次性命令执行

```bash
# bash (Git-Bash / WSL / 原生 Linux)
./adb-termux.sh "pip list"
./adb-termux.sh "python -c 'print(1+1)'"

# PowerShell（参数用不用引号都可以）
.\adb-termux.ps1 "pip list"
.\adb-termux.ps1 python -c 'print(1+1)'

# cmd（命令用引号）
adb-termux.bat "pip list"
```

### `termux-ssh` — 交互式 SSH 终端

```bash
# 交互模式
./termux-ssh.sh

# 带命令（执行后退出）
./termux-ssh.sh python --version
./termux-ssh.sh "pip list | grep numpy"
```

PowerShell 和 cmd 版用法相同，分别使用 `.\termux-ssh.ps1` 和 `termux-ssh.bat`。所有额外参数会透明传递给 `ssh`。

### 首次配置 SSH 密钥登录

bash 版优先使用 `$TERMUX_SSH_KEY`，pwsh 版使用 `$env:TERMUX_SSH_KEY`；默认密钥是 `~/.ssh/id_ed25519_termux`。若专用密钥不存在，会回退到 `~/.ssh/id_ed25519`，并继续支持 ssh-agent 或密码认证。

```bash
# 1. 生成专用密钥（可选，也可用已有密钥）
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_termux

# 2. 把公钥推到手机
adb push ~/.ssh/id_ed25519_termux.pub /sdcard/Download/

# 3. 安装到 Termux
./adb-termux.sh "mkdir -p ~/.ssh && cat /sdcard/Download/id_ed25519_termux.pub >> ~/.ssh/authorized_keys && chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys"
```

### 首次配置 Termux SSH 环境

Termux 默认的 sshd 登录后可能找不到 `python` 等命令，可以一次性修复：

```bash
# 写入 shell profile
./adb-termux.sh "cat > ~/.profile << 'EOF'
export PREFIX=/data/data/com.termux/files/usr
export HOME=/data/data/com.termux/files/home
export PATH=\$PREFIX/bin:\$PREFIX/bin/applets:\$PATH
export LD_LIBRARY_PATH=\$PREFIX/lib
export TERM=xterm-256color
export LANG=en_US.UTF-8
if [ -n \"\$BASH\" ] && [ -f ~/.bashrc ]; then . ~/.bashrc; fi
EOF
cp ~/.profile ~/.bashrc"

# 设置登录 shell（用 whoami 动态获取用户名）
./adb-termux.sh "echo \"\$(whoami):x:\$(id -u):\$(id -g):Termux:\$HOME:/data/data/com.termux/files/usr/bin/bash\" >> /data/data/com.termux/files/usr/etc/passwd"

# 重启 sshd
./adb-termux.sh "pkill sshd; sshd -p 8022"
```

## 快速对照

| 需求 | 工具 | 命令示例 |
| --- | --- | --- |
| 拿一条结果 | `adb-termux` | `./adb-termux.sh "pip list"` |
| 进入交互终端 | `termux-ssh` | `./termux-ssh.sh` |
| 远程执行后退 | `termux-ssh` | `./termux-ssh.sh python -c '1+1'` |
| 脚本自动化 | `adb-termux` | `./adb-termux.sh "pgrep -f minecraft"` |
| Git Bash / WSL / Linux | `.sh` / `.ps1` | `./adb-termux.sh "pip list"` / `pwsh ./adb-termux.ps1 "pip list"` |
| PowerShell | `.ps1` | `.\adb-termux.ps1 pip list` |
| CMD | `.bat` | `adb-termux.bat "pip list"` |

## 常见问题

- **启动前请确认手机上的 Termux 正在运行**，否则可能出现包括连接超时在内的各种问题。
- 如果脚本提示 ADB 未连接或未授权，先执行 `adb kill-server && adb start-server && adb devices`，确认设备状态为 `device`；若显示 `unauthorized` 或 `offline`，请在手机上重新授权或重新插拔 USB。
- 更多故障排查、工作原理、平台适配和开发踩坑记录见 [docs/TECHNICAL.md](docs/TECHNICAL.md)。

---

> 代码由 AI 生成。
