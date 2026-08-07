# 酷狗音乐 Windows 客户端的 Ubuntu 兼容化与 Debian 打包记录

> [!IMPORTANT]
> 这不是酷狗音乐的原生 Linux 移植，也不是酷狗官方 Linux 客户端。本项目没有获得酷狗官方授权、认可或背书。它是在 Ubuntu 上使用 Wine 运行酷狗官方 Windows 客户端的一套社区兼容配置、启动脚本和 Debian 打包方案。

本文记录从问题定位到生成 `kugou-music-wine_20.1.41-1_amd64.deb` 的完整过程，便于复现、审查和继续维护。

仓库发布时还应在根目录保留独立版 [`DISCLAIMER.md`](DISCLAIMER.md)，并从主 `README.md` 显著链接到它。

## 1. 最终结果

已验证环境：

- Ubuntu 22.04 amd64
- Wine 11.0，64 位 Wine 前缀
- 酷狗音乐 Windows 客户端 20.1.41 x64
- PulseAudio 蓝牙 A2DP 输出
- 中文界面和中文歌词正常显示
- 点击播放不再立即闪退
- 酷狗进程能够连接当前桌面用户的音频服务

截至 2026-08-07，酷狗官方下载页展示的电脑版版本为 20.1.41，版本发生变化后必须重新验证兼容性、文件结构、数字签名和哈希值：[酷狗官方下载站](https://download.kugou.com/)。

本次构建产物：

```text
kugou-music-wine_20.1.41-1_amd64.deb
SHA-256: 1654414f1d0bab9c52d8dc2a62e467b0eff3ec418370105ebe5cf923dbc66ebd
大小: 215609072 bytes，约 206 MiB
```

该 `.deb` **不包含**：

- 酷狗官方安装器；
- 解压后的 `KuGou.exe`、`kugou.dll` 等专有客户端文件；
- 任何用户的酷狗账号、Cookie、歌单、下载歌曲或缓存；
- 现有 Wine 前缀中的用户注册表和个人配置。

每个用户首次运行 `kugou-music-setup` 时，才会从酷狗官方下载固定版本的安装器并写入自己的用户目录。

## 2. “Ubuntu 化”的真实含义

Windows 程序和 Linux 程序不是同一种可执行格式：Windows 客户端通常是 PE 文件并调用 Win32、注册表、COM、Windows 字体和 Windows 音频接口；Ubuntu 原生程序通常是 ELF 文件并使用 Linux 系统调用、XDG 目录、PulseAudio/PipeWire/ALSA 等接口。

本项目没有酷狗源代码，因此不能把它重新编译成 Ubuntu 原生程序。这里所说的“Ubuntu 化”实际由四层组成：

1. 使用 Wine 提供 Win32 兼容层；
2. 从官方 Windows 安装器中提取 x64 客户端文件；
3. 为中文代码页、字体、音频和已知闪退点设置兼容参数；
4. 用 Linux 启动器、桌面入口和 `.deb` 包装成符合 Ubuntu 使用习惯的形式。

数据流如下：

```text
酷狗官方 HTTPS 下载地址
          │
          ▼
固定 SHA-256 + Authenticode 签名校验
          │
          ▼
提取 NSIS 中的 $PLUGINSDIR/KuGou.7z
          │
          ▼
用户目录中的 app/ + prefix/
          │
          ▼
Wine 11 ── PulseAudio/PipeWire ── 蓝牙 A2DP/声卡
```

Wine 是兼容层而不是完整虚拟机，仍然需要宿主 Ubuntu 提供图形、音频、USB、字体和动态链接库。

## 3. 目录与权限设计

系统级、可共享且不含个人数据的文件安装到：

```text
/opt/kugou-music-wine/
├── bin/
│   ├── kugou-music
│   ├── kugou-music-setup
│   └── kugou-doctor
├── fonts/
├── licenses/
├── runtime/wine/
└── tools/p7zip/
```

每个普通用户的客户端、Wine 前缀和配置保存到：

```text
${XDG_DATA_HOME:-$HOME/.local/share}/kugou-music-wine/
├── app/
├── prefix/
├── INSTALLATION
├── launcher.out
└── launcher.err
```

这样设计有三个原因：

- dpkg 只管理系统级运行环境，不把固定用户名写进包；
- 多个桌面用户可以分别登录酷狗，配置互不干扰；
- 卸载 `.deb` 时不会自动删除用户账号状态、缓存和可能下载的歌曲。

酷狗、Wine 和首次设置工具都必须以普通桌面用户运行。不要执行 `sudo wine`、`sudo kugou-music` 或 `sudo kugou-music-setup`，否则会产生 root 所有的 Wine 前缀，并可能启动 root PulseAudio，导致权限和蓝牙音频冲突。

## 4. 获取并验证官方安装器

固定版本使用的官方下载别名：

```text
https://download.kugou.com/dl/kugou_pc
```

下载示例：

```bash
curl --fail --location --retry 3 --connect-timeout 20 \
  --proto '=https' --proto-redir '=https' \
  --output KugouMusic-20.1.41-x64.exe \
  https://download.kugou.com/dl/kugou_pc
```

本次验证过的 20.1.41 安装器：

```text
SHA-256: 1264b900d3bdd14bfcf03b1d549cc9ec7b7a35c5d147c289cc6d8d51d41fdd49
预期签名者: Guangzhou KuGou Computer Technology Co., Ltd.
```

先验证固定哈希：

```bash
printf '%s  %s\n' \
  '1264b900d3bdd14bfcf03b1d549cc9ec7b7a35c5d147c289cc6d8d51d41fdd49' \
  'KugouMusic-20.1.41-x64.exe' | sha256sum --check
```

如果安装了 `osslsigncode`，继续验证 Authenticode：

```bash
osslsigncode verify \
  -CAfile /etc/ssl/certs/ca-certificates.crt \
  -TSA-CAfile /etc/ssl/certs/ca-certificates.crt \
  -in KugouMusic-20.1.41-x64.exe
```

还必须检查输出中的签名者名称，不应只看命令退出码。Authenticode 的作用之一是通过证书信任链确认发布者身份，原理可参阅 [Microsoft Authenticode 文档](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/authenticode)。

不要在版本升级后继续沿用旧哈希。如果官方别名下载到新文件，正确处理方式是停止安装、人工核验新版本和签名、重新测试，再发布新版脚本；不应增加 `--skip-check` 一类绕过选项。

## 5. 从 Windows 安装器提取客户端

官方安装器是 NSIS 安装包，内部还包含一层 `KuGou.7z`。由于完整 `7z` 需要对应的插件，单独复制 `7za` 不足以处理所有外层格式，打包时保留了完整的 p7zip 工具目录。

提取过程：

```bash
mkdir -p work/outer work/app

7z x -y -owork/outer \
  KugouMusic-20.1.41-x64.exe \
  '$PLUGINSDIR/KuGou.7z'

7z x -y -owork/app \
  'work/outer/$PLUGINSDIR/KuGou.7z'
```

当前 p7zip 对内层两个 Windows ARM64 文件可能报告 `Unsupported Method`：

```text
bridge_plugin_host_arm64.exe
dsp_bridge_arm64.dll
```

在 amd64 Ubuntu 上不需要这两个 ARM64 文件，但不能无条件忽略全部解压错误。脚本只允许上述两个精确错误，同时验证这些 x64 文件必须存在且大小不为零：

```text
KuGou.exe
kugou.dll
kgplayer.dll
dsp_bridge_x64.dll
bridge_plugin_host_x64.exe
```

官方安装器内部结构一旦变化，这一步应立即失败，而不是生成一个表面成功但无法启动的包。

## 6. 准备固定 Wine 运行环境

本次验证使用 Wine 11.0 和 64 位前缀：

```bash
export WINEPREFIX="$HOME/.local/share/kugou-music-wine/prefix"
export WINEARCH=win64
export WINEDEBUG=-all
export WINEDLLOVERRIDES='mscoree,mshtml='

/opt/kugou-music-wine/runtime/wine/bin/wineboot -i
```

`wineboot` 返回后，脚本仍会等待 `system.reg` 和 `drive_c/windows` 出现，防止前缀还没写完就开始修改注册表。

正式启动时使用的 Visual C++ 兼容覆盖为：

```bash
export WINEDLLOVERRIDES='mscoree,mshtml=;msvcp140,msvcp140_1,msvcp140_2,msvcp140_atomic_wait,msvcp140_codecvt_ids,vcruntime140,vcruntime140_1,vcruntime140_threads,ucrtbase=n,b'
```

不要把已经登录账号、包含缓存的个人 Wine 前缀塞入公开安装包。发布的包应创建全新前缀，或者仅提供创建前缀的脚本。

Wine 的源代码和发布信息应从 [WineHQ 官方代码库](https://gitlab.winehq.org/wine/wine/)或对应的官方源码发布目录获取。若二进制包内直接再分发 Wine，发布者必须自行核对 Wine LGPL 以及其所带组件的许可证、对应源码提供方式和通知义务；仅写一句“使用 Wine”并不自动完成合规。

## 7. 修复中文界面和歌词乱码

乱码不只是缺少字体。Windows 程序还会读取系统区域和 ANSI 代码页，因此需要同时处理 locale、代码页和字体替代。

### 7.1 中文 locale

宿主系统应提供 `zh_CN.UTF-8`：

```bash
locale -a | grep -Ei '^zh_CN\.(utf8|utf-8)$'
```

如果没有：

```bash
sudo locale-gen zh_CN.UTF-8
```

启动器设置：

```bash
export LANG=zh_CN.UTF-8
export LANGUAGE=zh_CN:en
export LC_ALL=zh_CN.UTF-8
```

### 7.2 Windows 中文代码页

在对应 Wine 前缀中写入简体中文区域和 GBK/CP936：

```bash
wine reg add 'HKCU\Control Panel\International' \
  /v Locale /t REG_SZ /d 00000804 /f
wine reg add 'HKCU\Control Panel\International' \
  /v LocaleName /t REG_SZ /d zh-CN /f
wine reg add 'HKLM\SYSTEM\CurrentControlSet\Control\Nls\CodePage' \
  /v ACP /t REG_SZ /d 936 /f
wine reg add 'HKLM\SYSTEM\CurrentControlSet\Control\Nls\CodePage' \
  /v OEMCP /t REG_SZ /d 936 /f
wine reg add 'HKLM\SYSTEM\CurrentControlSet\Control\Nls\Language' \
  /v Default /t REG_SZ /d 0804 /f
```

### 7.3 中文字体与字体替代

本包使用：

```text
NotoSansCJK-Regular.ttc
NotoSansCJK-Bold.ttc
DroidSansFallbackFull.ttf
```

字体复制到 Wine 的 `C:\Windows\Fonts` 后，还要在注册表中登记字体并设置替代关系。常见替代项包括：

```text
Microsoft YaHei
Microsoft YaHei UI
微软雅黑
SimSun / 宋体
SimHei / 黑体
KaiTi / 楷体
FangSong / 仿宋
```

这些名称统一替代为 `Noto Sans CJK SC`。发布字体二进制时必须同时保留各字体自己的许可证和版权声明，不能假设“免费字体”等于没有分发条件。

## 8. 修复点击播放后闪退

实际问题表现为：窗口可以打开和浏览，但点击播放时进程直接退出。该版本会尝试使用 Windows 系统媒体控制能力，而对应调用路径在当前 Wine 环境中不稳定。

兼容方案是在酷狗配置文件的 `[Player]` 节写入：

```ini
[Player]
SystemMediaControl=0
```

配置文件位置：

```text
prefix/drive_c/users/<Wine用户名>/AppData/Roaming/KuGou8/Kugou.ini
```

该文件使用 UTF-16 和 CRLF。不要用普通 UTF-8 文本直接覆盖，否则可能引入新的乱码或让酷狗忽略配置。正确流程是：

1. 用 `iconv -f UTF-16 -t UTF-8` 解码已有文件；
2. 只更新或插入 `SystemMediaControl=0`；
3. 统一为 CRLF；
4. 用 `iconv -f UTF-8 -t UTF-16` 编码后原位安装。

还写入以下兼容项，让客户端能够从当前程序目录加载其组件：

```bash
wine reg add 'HKCU\Software\Kugou\Debug' \
  /v CanLoadCurrentDirectory /t REG_DWORD /d 1 /f
```

这是针对 20.1.41 和当前 Wine 版本验证出的兼容设置，不应描述成对所有版本都成立的永久修复。

## 9. 修复“连接蓝牙但没有声音”

蓝牙显示“已连接”不代表应用一定连接到了正确用户的音频服务器。实际遇到的问题是其他系统服务反复以 root 身份启动 PulseAudio，与图形会话用户争抢蓝牙 A2DP transport。

启动器首先定位当前用户的运行时目录：

```bash
export XDG_RUNTIME_DIR="${XDG_RUNTIME_DIR:-/run/user/$(id -u)}"

if [[ -z "${PULSE_SERVER:-}" && -S "${XDG_RUNTIME_DIR}/pulse/native" ]]; then
  export PULSE_SERVER="unix:${XDG_RUNTIME_DIR}/pulse/native"
fi
```

检查默认输出和播放流：

```bash
pactl get-default-sink
pactl list short sinks
pactl list short sink-inputs
```

检查是否出现 root PulseAudio：

```bash
ps -eo user=,pid=,cmd= | awk '$1=="root" && $3 ~ /pulseaudio/ {print}'
```

在本次机器上，ToDesk 服务曾发生严重崩溃循环并反复触发 root PulseAudio。停止该服务后蓝牙 A2DP 恢复稳定，但这只是本机诊断结果，不代表 ToDesk 在所有机器上都会产生同样问题。应先检查日志和进程，再决定是否临时停止相关服务：

```bash
systemctl status todeskd.service
journalctl -u todeskd.service --since '-10 min'
```

如已确认就是该服务造成抢占，才临时执行：

```bash
sudo systemctl stop todeskd.service
```

重新连接蓝牙时必须在拥有图形会话和音频服务器的用户环境里操作。Ubuntu 22.04 使用 PulseAudio 时可以：

```bash
bluetoothctl disconnect <耳机MAC>
systemctl --user restart pulseaudio
bluetoothctl connect <耳机MAC>
```

使用 PipeWire 的系统应重启相应的用户服务，而不是照抄 PulseAudio 命令：

```bash
systemctl --user restart pipewire pipewire-pulse
```

不要永久硬编码 `pactl unload-module 8` 之类的模块编号；编号会随每次会话变化，应先用 `pactl list short modules` 确认对象。

## 10. Linux 启动器

启动器负责把 Ubuntu 用户环境映射到 Wine：

```bash
shared_root="${KUGOU_SHARED_ROOT:-/opt/kugou-music-wine}"
user_root="${KUGOU_USER_ROOT:-${XDG_DATA_HOME:-${HOME}/.local/share}/kugou-music-wine}"

export WINEPREFIX="${user_root}/prefix"
export WINEARCH=win64
export LANG=zh_CN.UTF-8
export LC_ALL=zh_CN.UTF-8

cd "${user_root}/app"
exec "${shared_root}/runtime/wine/bin/wine" \
  "${user_root}/app/KuGou.exe" "$@"
```

正式脚本还会：

- 拒绝 root 用户运行；
- 检查 Wine、`KuGou.exe` 和 `system.reg` 是否完整；
- 未完成首次设置时自动调用 `kugou-music-setup`；
- 在 GUI 启动但没有终端时打开 `x-terminal-emulator` 显示首次设置过程；
- 连接当前桌面用户的 PulseAudio/PipeWire-Pulse socket；
- 使用 `exec` 保留正确的退出状态和信号行为。

## 11. 为什么 `.deb` 安装阶段不下载酷狗

Debian 包维护脚本可能在没有控制终端的环境中运行，需要正确处理错误并保持幂等；相关要求可参阅 [Debian Policy：maintainer scripts](https://www.debian.org/doc/debian-policy/ch-maintainerscripts.html)。

因此本包把两件事拆开：

- `sudo apt install ./kugou-music-wine_20.1.41-1_amd64.deb`：安装共享运行时、字体、工具、启动器和桌面入口；
- 普通用户运行 `kugou-music-setup`：下载、验证并安装该用户的酷狗客户端。

这样可以避免 `postinst`：

- 依赖联网；
- 把文件写进执行 `sudo` 的某个用户主目录；
- 在无终端安装时弹出交互问题；
- 以 root 身份创建 Wine 前缀或运行 Windows 客户端。

`postinst` 和 `postrm` 只在可用时刷新桌面数据库，并允许刷新失败时安全退出。

## 12. Debian 包布局

构建目录：

```text
kugou-music-wine_20.1.41-1_amd64/
├── DEBIAN/
│   ├── control
│   ├── postinst
│   └── postrm
├── opt/kugou-music-wine/
│   ├── bin/
│   ├── fonts/
│   ├── licenses/
│   ├── runtime/wine/
│   └── tools/p7zip/
└── usr/
    ├── bin/
    │   ├── kugou-doctor -> /opt/kugou-music-wine/bin/kugou-doctor
    │   ├── kugou-music -> /opt/kugou-music-wine/bin/kugou-music
    │   └── kugou-music-setup -> /opt/kugou-music-wine/bin/kugou-music-setup
    └── share/
        ├── applications/kugou-music-wine.desktop
        └── doc/kugou-music-wine/
```

包名是 `kugou-music-wine`，架构为 `amd64`，Section 使用 `contrib/sound`。`Depends` 列出内置 Wine 在 Ubuntu 上仍需使用的宿主动态库；`Recommends` 包含签名验证、桌面数据库和一些 Wine 常用功能库。

维护脚本必须有 shebang、可执行但不可被所有人写入，并检查命令退出状态；Debian 对普通脚本的要求可参阅 [Debian Policy：scripts](https://www.debian.org/doc/debian-policy/ch-files.html#scripts)。

## 13. 构建 `.deb`

先检查包中没有专有客户端或个人数据：

```bash
find kugou-music-wine_20.1.41-1_amd64 -type f \
  \( -iname 'KuGou.exe' \
  -o -iname 'KugouMusic-*.exe' \
  -o -iname 'kugou.dll' \) -print
```

输出必须为空。

检查脚本语法和桌面文件：

```bash
bash -n \
  kugou-music-wine_20.1.41-1_amd64/opt/kugou-music-wine/bin/kugou-music \
  kugou-music-wine_20.1.41-1_amd64/opt/kugou-music-wine/bin/kugou-music-setup \
  kugou-music-wine_20.1.41-1_amd64/opt/kugou-music-wine/bin/kugou-doctor

sh -n \
  kugou-music-wine_20.1.41-1_amd64/DEBIAN/postinst \
  kugou-music-wine_20.1.41-1_amd64/DEBIAN/postrm

desktop-file-validate \
  kugou-music-wine_20.1.41-1_amd64/usr/share/applications/kugou-music-wine.desktop
```

统一目录权限并计算 `Installed-Size`：

```bash
find kugou-music-wine_20.1.41-1_amd64 -type d -exec chmod 0755 {} +
du -sk --exclude=DEBIAN kugou-music-wine_20.1.41-1_amd64
```

把结果写入 `DEBIAN/control` 的 `Installed-Size`，然后构建：

```bash
dpkg-deb --root-owner-group --build -Zzstd -z9 \
  kugou-music-wine_20.1.41-1_amd64 \
  kugou-music-wine_20.1.41-1_amd64.deb
```

当前 Ubuntu 22.04 的 `dpkg-deb` 压缩等级接口接受 0–9，因此使用 `-z9`，不要传入 zstd 原生命令的 19 级。

生成发布校验：

```bash
sha256sum kugou-music-wine_20.1.41-1_amd64.deb \
  > kugou-music-wine_20.1.41-1_amd64.deb.sha256
```

## 14. 成品验证

检查元数据和内容：

```bash
dpkg-deb --info kugou-music-wine_20.1.41-1_amd64.deb
dpkg-deb --contents kugou-music-wine_20.1.41-1_amd64.deb
ar t kugou-music-wine_20.1.41-1_amd64.deb
sha256sum --check kugou-music-wine_20.1.41-1_amd64.deb.sha256
```

模拟依赖解析，不实际安装：

```bash
apt-get -s install ./kugou-music-wine_20.1.41-1_amd64.deb
```

最终还应做一次隔离端到端测试：

1. 用 `dpkg-deb --extract` 解开成品，而不是直接使用构建目录；
2. 通过 `KUGOU_SHARED_ROOT` 指向解开的 `/opt/kugou-music-wine`；
3. 通过 `KUGOU_USER_ROOT` 指向临时用户目录；
4. 使用本地官方安装器运行 `kugou-music-setup --installer ... --no-launch`；
5. 验证 `KuGou.exe`、注册表、字体和 `Kugou.ini`；
6. 实际启动约数秒，确认出现该临时目录下的 `KuGou.exe` 进程；
7. 用该临时前缀的 `wineserver -k` 只关闭测试实例；
8. 确认正常使用的酷狗实例没有被影响。

本次端到端测试结果：

```text
官方安装器 SHA-256：通过
Authenticode 证书链和签名者：通过
提取客户端文件：111 个，约 291 MiB
Wine 前缀：创建成功
ACP 936：通过
LocaleName zh-CN：通过
中文字体替代：通过
SystemMediaControl=0：通过
实际启动：通过
测试前缀单独关闭：通过
```

## 15. 用户安装和使用

推荐使用 `apt` 安装本地包，因为它会自动处理依赖：

```bash
sha256sum --check kugou-music-wine_20.1.41-1_amd64.deb.sha256
sudo apt install ./kugou-music-wine_20.1.41-1_amd64.deb
```

如果直接使用 dpkg：

```bash
sudo dpkg -i kugou-music-wine_20.1.41-1_amd64.deb
sudo apt-get -f install
```

首次设置，以普通用户运行：

```bash
kugou-music-setup
```

离线使用已经从官方网站下载并验证的安装器：

```bash
kugou-music-setup \
  --installer ~/Downloads/KugouMusic-20.1.41-x64.exe
```

之后启动和诊断：

```bash
kugou-music
kugou-doctor
```

重新提取客户端并刷新兼容配置：

```bash
kugou-music-setup --force
```

卸载系统包：

```bash
sudo apt remove kugou-music-wine
```

卸载不会自动删除 `~/.local/share/kugou-music-wine`。其中可能含登录状态、缓存和下载内容，是否备份或删除应由对应用户自己决定。

## 16. GitHub 仓库建议

建议只把可审查的源码、脚本、文档和许可证提交到 Git：

```text
README.md
DISCLAIMER.md
LICENSE
docs/
  KUGOU_UBUNTU_PORTING_GUIDE.zh-CN.md
packaging/
scripts/
templates/
licenses/
.gitignore
```

建议 `.gitignore` 至少包含：

```gitignore
KugouMusic-*.exe
KuGou.exe
kugou.dll
*.deb
*.deb.sha256
*.tar.zst
prefix/
app/
drive_c/
dosdevices/
launcher.out
launcher.err
*.reg
*.log
```

当前 `.deb` 约 206 MiB，超过 GitHub 普通 Git 仓库单文件 100 MiB 的限制，不要直接 `git add`。GitHub 官方建议用 Releases 分发大型二进制；Release 的单个资产必须小于 2 GiB，因此当前 `.deb` 可以作为 Release asset 上传：[GitHub 大文件说明](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)、[GitHub Releases 说明](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)。

发布 Release 时建议同时上传：

```text
kugou-music-wine_20.1.41-1_amd64.deb
kugou-music-wine_20.1.41-1_amd64.deb.sha256
对应版本的源代码归档
第三方组件许可证与源码获取说明
Release Notes
```

发布前运行秘密信息扫描：

```bash
git status --short
git diff --cached --stat
git diff --cached
rg -n -i \
  '(password|passwd|token|secret|cookie|authorization|private[_-]?key)' .
```

还应检查 Git 历史，而不只是工作区；一旦账号数据或大文件进入 Git 历史，后续删除普通文件并不能从历史中移除它。

## 17. 发布前许可证清单

> [!CAUTION]
> 这一节是工程风险检查，不是法律意见。是否满足某个许可证、服务条款或所在地法律，应由发布者自行判断并在必要时咨询专业律师。

- **酷狗客户端**：不要把官方安装器、解压后的客户端或 DLL 放进仓库、源码归档或 `.deb`；让最终用户从官方渠道自行获取。
- **Wine**：保留 LGPL 文本、版权通知和构建来源；如果发布 Wine 二进制，核对对应源码和 LGPL 义务。
- **p7zip**：保留 GPL/LGPL 文本和 copyright 文件，核对所包含模块各自的许可证。
- **Noto CJK / Droid Sans Fallback**：保留字体许可证、版权和保留名称要求。
- **项目脚本**：仓库根目录应提供明确的开源许可证，例如 MIT；只对你拥有权利的脚本和文档声明该许可证。
- **第三方商标**：不要使用会让用户误认为这是酷狗官方项目的仓库名称、Logo、域名或措辞。
- **源码对应关系**：Release 中的二进制、构建脚本、锁定版本和许可证说明应能对应到同一个 tag。
- **用户隐私**：确认包内没有 `$HOME`、用户名、MAC 地址、PulseAudio cookie、浏览器 Cookie、酷狗登录状态、歌曲或日志。

## 18. 免责声明

> [!WARNING]
> 上传或发布前请保留本节。发布者应根据自己的项目名称、联系方式和实际分发内容进行调整。

### 18.1 非官方项目声明

本项目是由社区独立制作的兼容性工具和技术研究记录，与广州酷狗计算机科技有限公司及其关联公司不存在隶属、合作、赞助、授权、代理或背书关系。本项目不是酷狗音乐官方 Linux 客户端，也不代表酷狗官方观点。

“酷狗”“酷狗音乐”“KuGou”以及相关名称、商标、图标和产品标识归其各自权利人所有。在文档中提及这些名称仅用于说明兼容对象，不表示任何商标许可。

### 18.2 专有软件与用户授权

本项目不授予用户复制、修改、传播、公开提供或以其他方式使用酷狗音乐客户端的任何额外权利。酷狗客户端仍受其权利人的著作权、最终用户许可协议、隐私政策、服务条款和所在地法律约束。

用户应自行从酷狗官方渠道获取客户端，自行阅读并决定是否接受相关协议。本项目不得用于绕过付费机制、数字版权管理、访问控制、地域限制、账号限制或其他技术保护措施。

### 18.3 无担保与风险承担

本项目按“现状”和“可获得”状态提供，不作任何明示或默示保证，包括但不限于适销性、特定用途适用性、不侵权、持续可用、安全性、数据完整性或与未来版本兼容性的保证。

Windows 客户端、Wine、Ubuntu、音频栈和在线服务的更新都可能使本方案失效。使用者应在操作前备份重要数据，并自行承担安装、运行、升级、账号登录、数据丢失、隐私泄露、系统故障、服务中断或其他直接与间接损失的风险。在适用法律允许的最大范围内，项目维护者和贡献者不对使用或无法使用本项目造成的任何损害承担责任。

### 18.4 网络、账号与隐私

酷狗 Windows 客户端运行后会按照其自身逻辑访问酷狗或其他第三方网络服务。本项目不控制这些请求，也不能保证服务端行为、内容、安全性或隐私处理方式。用户在登录账号、启用同步、下载内容或提交个人信息前，应自行查阅酷狗官方隐私政策和服务条款。

维护者不得要求用户上传完整 Wine 前缀、Cookie、认证令牌、个人歌曲库或包含隐私的日志。提交问题时应先脱敏。

### 18.5 第三方组件

本项目使用或分发的 Wine、p7zip、字体和其他组件分别受各自许可证约束。项目自身许可证不覆盖这些第三方作品，也不改变其原有许可证。发布者和再分发者有责任保留所需通知、许可证文本并满足可能适用的对应源码提供义务。

### 18.6 法律意见声明与下架联系

本文和仓库内容仅用于技术说明，不构成法律意见。不同国家和地区对软件兼容、再分发、商标、网络服务和著作权的要求可能不同。如对发布行为存在疑问，应在发布前咨询具备相关资质的专业人士。

如果权利人认为仓库中的内容侵犯其合法权益，请通过仓库公开的 Issue、Security Advisory 或维护者邮箱联系，并提供具体文件、权利基础和处理请求。维护者应及时核查并在必要时限制分发或移除相关内容。

## 19. 维护新版本时必须重做的检查

当酷狗版本、Wine 版本或 Ubuntu 版本变化时，不要只替换版本号。至少重新执行：

1. 从官方页面确认版本和官方下载地址；
2. 保存新安装器大小、SHA-256、签名链和签名者；
3. 检查 NSIS 内部路径和 `KuGou.7z` 是否变化；
4. 重新列出并验证 x64 必需文件；
5. 用全新 Wine 前缀测试启动、登录、搜索、播放和退出；
6. 测试中文界面、中文歌词和非 ASCII 路径；
7. 分别测试扬声器、HDMI、蓝牙 A2DP；
8. 验证 `SystemMediaControl=0` 是否仍需要；
9. 检查新的网络行为、依赖和许可证；
10. 从最终 `.deb` 解包进行端到端测试；
11. 更新 changelog、版本号、Installed-Size、哈希和 Release Notes；
12. 确认包内仍没有专有客户端和个人数据。

## 20. 参考资料

- [酷狗官方下载站](https://download.kugou.com/)
- [WineHQ 官方代码库](https://gitlab.winehq.org/wine/wine/)
- [Microsoft：Authenticode Digital Signatures](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/authenticode)
- [Debian Policy：Package maintainer scripts](https://www.debian.org/doc/debian-policy/ch-maintainerscripts.html)
- [Debian Policy：Files and scripts](https://www.debian.org/doc/debian-policy/ch-files.html)
- [GitHub：About large files](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)
- [GitHub：About releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)

---

文档版本：1.0  
最后核对日期：2026-08-07  
适配对象：酷狗音乐 Windows 20.1.41 x64 / Wine 11.0 / Ubuntu 22.04 amd64
