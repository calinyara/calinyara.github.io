---
layout: post
title:  "Hawksbill Linux：免 Root 的 Android ARM64 Debian 12 开发环境架构解析"
categories: Technology
tags: Android Linux PRoot ARM64 JNI Terminal zh
author: Calinyara
description:
---


> 本文深入剖析 Hawksbill Linux（`linux-env`）—— 一个面向 ARM64 Android 设备的免 Root GNU/Linux 开发工作站应用。文章从 Android 平台沙箱与 W^X 限制出发，逐层拆解其双模块 Gradle 架构、NDK PRoot 加载器与 POSIX PTY JNI 桥接、Debian Bookworm rootfs 生命周期管理、OpenSSH 守护服务、纯 Kotlin ELF64 动态库诊断以及自研 VT100/xterm-256color 终端模拟器的设计与实现。

---

## 目录

1. [项目定位与核心挑战](#1-项目定位与核心挑战)
2. [整体架构与模块划分](#2-整体架构与模块划分)
3. [NDK 原生构建与 PRoot 加载机制](#3-ndk-原生构建与-proot-加载机制)
4. [POSIX PTY JNI 桥接与进程启动](#4-posix-pty-jni-桥接与进程启动)
5. [Debian Bookworm ARM64 Rootfs 生命周期](#5-debian-bookworm-arm64-rootfs-生命周期)
6. [OpenSSH 自动配置与前台保活服务](#6-openssh-自动配置与前台保活服务)
7. [开发者工具链与终端模拟器实现](#7-开发者工具链与终端模拟器实现)
8. [当前进展与已知局限](#8-当前进展与已知局限)
9. [源码结构总览](#9-源码结构总览)
10. [下载与安装](#10-下载与安装)

---

## 1. 项目定位与核心挑战

**Hawksbill Linux**（Gradle 工程名 `HawksbillLinux`，`applicationId = "dev.hawksbill.linuxenv"`）旨在将一台普通的 **ARM64（`arm64-v8a`）Android 8.0+（API 26+，目标 `targetSdk 35`）** 手机或平板直接转化为本地 GNU/Linux 开发工作站，无需设备 Root 权限，也不依赖 QEMU 全系统模拟或 Docker 容器。

在标准 Android 应用沙箱中运行完整的 Debian 12（Bookworm）用户态环境，需要攻克四个核心平台限制：

| 平台限制 | 问题根源 | Hawksbill Linux 的解决机制 |
|----------|----------|----------------------------|
| **无 Root 与文件系统隔离** | 普通 App 无法调用内核态 `chroot`/`mount`，且不能获取真实 `uid=0` | 通过用户态 `PRoot`（基于 `ptrace` 系统调用拦截）重定向路径并启用 `-0`（`fake_id0`）伪装 Root，使 `apt`/`dpkg` 正常执行 |
| **Android 10+ W^X 限制** | `targetSdk 29+`（本项目为 `35`）下 SELinux 禁止从可写 `app_data_file` 目录直接 `execve()` | 将 PRoot 与加载器编译打包为 `libproot.so` 与 `libproot_loader.so`，借 `useLegacyPackaging = true` 解包到可执行 `nativeLibraryDir`，再通过 `PROOT_LOADER` 映射执行 guest 二进制 |
| **Bionic 与 glibc ABI 隔离** | Android 使用 `/system/bin/linker64` + Bionic，而 Debian ARM64 使用 `/lib/ld-linux-aarch64.so.1` + glibc | 严格隔离宿主与 guest 运行时环境，并提供纯 Kotlin `ElfInspector` 解析 ELF 头与 `DT_NEEDED` 依赖库诊断兼容问题 |
| **移动端交互与工具链体验** | 缺少原生伪终端控制与适配触屏/外接键盘的终端前端 | 实现 C JNI POSIX PTY 桥接与自研 `VT100/xterm-256color` Canvas 终端，同时支持 `sshd` 后台守护与扩展快捷键栏 |

---

## 2. 整体架构与模块划分

### 2.1 双模块工程与技术栈

项目基于 AGP `8.7.2`、Kotlin `2.0.21` 与 Jetpack Compose（Compose BOM `2024.11.00`）构建，原生部分使用 Android NDK `27.2.12479018` 与 CMake `3.22.1`，`settings.gradle.kts` 划分为两个职责清晰的模块：

- **`:core-linux`（Android Library）**：封装全部原生 C/ASM/JNI 层与 Linux 核心运行时逻辑，包括 `ProotCommandBuilder`、`NativePty`、`RootfsManager`、`AptPackageManager`、`ElfInspector`、`LinuxFileManager`、`SafStorageBridge`、`ProcessMonitor` 以及 `TerminalEmulator` 终端状态机。
- **`:app`（Android Application）**：提供手动依赖注入容器 `HawksbillApplication`、单 Activity Compose 导航外壳 `MainActivity`（6 个底部导航标签页）、状态编排 `MainViewModel`、持久化配置 `AppSettingsRepository`、前台服务 `LinuxEnvironmentService` 以及 `Home` / `Terminal` / `Files` / `Packages` / `Environment` / `Settings` 六大功能界面。

### 2.2 架构全景与 ABI 边界

```text
┌───────────────────────────────────────────────────────────────────────────┐
│                    Android Host Runtime (Bionic / linker64)                │
│                                                                           │
│  ┌──────────────────────────┐       ┌──────────────────────────────────┐  │
│  │ Jetpack Compose UI (:app)│──────►│ MainViewModel (StateFlow 编排)    │  │
│  │ Home/Terminal/Files/...  │       └────────────────┬─────────────────┘  │
│  └──────────────────────────┘                        │                    │
│                                                      ▼                    │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │ LinuxEnvironmentService (ForegroundService + WakeLock + sshd 守护)   │  │
│  │  ├─ TerminalSession (PTY 读写协程 + TerminalEmulator 状态机)         │  │
│  │  └─ Managers: RootfsManager / AptPackageManager / LinuxFileManager /│  │
│  │               SafStorageBridge / ProcessMonitor / ElfInspector      │  │
│  └──────────────────────────┬───────────────────────────┬──────────────┘  │
│                             │                           │                 │
│                             ▼                           ▼                 │
│                    ProotCommandBuilder           ProcessBuilder           │
│                             │                    (Daemon / Streaming)     │
│                             ▼                           │                 │
│                    NativePty (libpty_jni.so)            │                 │
│                    posix_openpt / fork / execve         │                 │
│                             └─────────────┬─────────────┘                 │
│                                           ▼                               │
│     nativeLibraryDir/libproot.so  (+ PROOT_LOADER=libproot_loader.so)     │
└───────────────────────────────────────────┼───────────────────────────────┘
                                            │ ptrace 系统调用拦截 & 路径翻译
┌───────────────────────────────────────────▼───────────────────────────────┐
│               Debian 12 (Bookworm) ARM64 Guest (glibc / ld-linux)         │
│                                                                           │
│   /bin/bash   /usr/sbin/sshd (:2222)   apt-get/dpkg   gcc/clang/python3   │
│   Rootfs: filesDir/rootfs    Shared: filesDir/shared -> /storage/shared   │
└───────────────────────────────────────────────────────────────────────────┘
```

### 2.3 沙箱存储布局

应用在 Android 私有目录与系统解包目录中维护以下运行时路径（由 `RootfsManager` 与 `AppSettingsRepository` 管理）：

| 路径 | 用途 |
|------|------|
| `filesDir/rootfs` | Debian Bookworm ARM64 根文件系统目录 |
| `filesDir/shared` | 宿主共享目录，通过 PRoot `-b` 绑定挂载至容器内 `/storage/shared` |
| `cacheDir/proot-tmp` | PRoot 运行期临时文件目录（`PROOT_TMP_DIR`） |
| `filesDir/rootfs-cache` | 存放 `SHA256SUMS`、`rootfs.tar.xz.part`（断点续传）与 `rootfs.tar.xz` |
| `filesDir/backups` | Rootfs 备份归档目录（`debian_arm64_<timestamp>.tar.gz`） |
| `filesDir/hawksbill_settings.json` | 序列化后的 `AppSettings` 配置文件 |
| `applicationInfo.nativeLibraryDir` | 安装时解包的原生可执行文件与共享库（`libpty_jni.so`、`libproot.so`、`libproot_loader.so`） |

---

## 3. NDK 原生构建与 PRoot 加载机制

### 3.1 CMake 构建目标与 W^X 合规策略

在 Android 10+（`targetSdk 35`）环境下，应用私有数据目录带有 `app_data_file` SELinux 上下文，直接在其下对解包出的可执行程序调用 `execve()` 会触发权限拒绝。为此，`core-linux/src/main/cpp/CMakeLists.txt` 配合 `:app` 与 `:core-linux` 中的 `useLegacyPackaging = true`，将所有可执行原生组件伪装为标准 `lib*.so` 打包进 APK 的 `lib/arm64-v8a/` 目录，使系统在安装阶段将其解包至具备可执行标签的 `nativeLibraryDir`。

`CMakeLists.txt` 构建以下核心产物：

1. **`libpty_jni.so`**：由 `pty_jni.c` 编译的 JNI 动态库，链接 Android `log` 库，负责向 Kotlin 层暴露 POSIX 伪终端与进程控制原语。
2. **`talloc` 静态库**：直接从 `third_party/talloc-2.4.2/talloc.c` 编译为 **`STATIC`** 库（配合 `talloc_compat/replace.h` 提供 NDK 兼容定义），并静态链接入 `libproot.so`（不生成独立的 `libtalloc.so`）。
3. **`libproot_loader.so`**：将 `third_party/proot/src/loader/loader.c` 与 `assembly.S` 编译为独立可执行加载器，通过 `set_target_properties` 显式设置 `PREFIX "lib"` 与 `SUFFIX ".so"`，链接参数为：
   ```text
   -static -nostdlib -Wl,--build-id=none,-Ttext=0x5400000000,--rosegment,-z,noexecstack
   ```
   固定代码段基址 `0x5400000000` 并去除标准库依赖，使其可在 PRoot `execve` 拦截期间安全映射至目标进程地址空间。
4. **`gen_loader_info.py`（构建期代码生成）**：CMake 在链接出 `libproot_loader.so` 后，调用 `gen_loader_info.py` 执行 `llvm-nm --defined-only`，解析 `_start` 与 `pokedata_workaround` 的符号地址偏移差，生成 `loader-info.c`（定义 `offset_to_pokedata_workaround`）供 PRoot 主体编译。
5. **`libproot.so`**：由 Termux PRoot 核心源码编译为独立 ARM64 PIE 可执行文件（`-fPIE -pie`），启用 `VERSION="5.4.0-hawksbill"`、`HAVE_PROCESS_VM`、`HAVE_SECCOMP_FILTER`（定义于 `proot_gen/build.h`），并集成 `fake_id0`、`link2symlink`、`fix_symlink_size`、`ashmem_memfd`、`sysvipc`、`port_switch`、`mountinfo`、`seccomp` 等 Android 兼容扩展。

---

## 4. POSIX PTY JNI 桥接与进程启动

### 4.1 `pty_jni.c` 伪终端实现

为让 `bash`、`vim`、`nano`、`top`、`htop` 等依赖 TTY 行规程与窗口尺寸感知的 CLI 工具正常工作，`core-linux/src/main/cpp/pty_jni.c` 在 `Java_dev_hawksbill_core_linux_pty_NativePty_createPtySession` 中实现了完整的 POSIX PTY 创建流程：

1. **打开与解锁主从设备**：依次调用 `posix_openpt(O_RDWR | O_NOCTTY | O_CLOEXEC)` → `grantpt(masterFd)` → `unlockpt(masterFd)` → `ptsname_r()` 获取从设备路径。
2. **设置初始终端尺寸**：通过 `ioctl(masterFd, TIOCSWINSZ, &ws)` 写入初始行列数（`ws_row`、`ws_col`）。
3. **派生子进程（`fork()`）**：
   - 清空子进程信号掩码，并将 `SIGINT`、`SIGQUIT`、`SIGTERM`、`SIGCHLD`、`SIGHUP`、`SIGPIPE` 恢复为 `SIG_DFL`；
   - 调用 `setsid()` 创建新会话，打开从设备并通过 `ioctl(slaveFd, TIOCSCTTY, 0)` 设为控制终端；
   - 配置 `termios`（输入 `ICRNL | IUTF8`、本地模式 `ICANON | ECHO | ECHOE | ECHOK | ISIG | IEXTEN`、输出 `OPOST | ONLCR`）；
   - `dup2` 重定向 `stdin`/`stdout`/`stderr` 到 `slaveFd`，关闭所有 `fd >= 3` 的继承描述符；
   - `chdir(cwd)` 切换工作目录后执行 `execve(cmd, argv, envp)`。

`NativePty.kt` 同时绑定了 `readFd`、`writeFd`、`setWindowSize`、`waitForProcess`（支持阻塞/非阻塞 `waitpid`）以及 `sendSignal`（支持对负 PID 进程组发信号）。

### 4.2 `ProotCommandBuilder` 启动模式与参数构造

`ProotCommandBuilder.kt` 统一负责组装 PRoot 命令行参数与隔离环境变量：

```text
<nativeLibraryDir>/libproot.so \
  --kill-on-exit \
  --link2symlink \
  -0 \
  -r <rootfsDir> \
  -b /dev -b /proc -b /sys -b /dev/urandom:/dev/random \
  -b <sharedDir>:/storage/shared \
  [extraBindMounts...] \
  -w <workingDir> \
  <guestCommand...>
```

`buildEnvironment()` 为子进程注入干净的执行环境，避免宿主环境变量污染：
- PRoot 运行时：`PROOT_LOADER=<nativeLibraryDir>/libproot_loader.so`、`PROOT_TMP_DIR=<cacheDir/proot-tmp>`，以及可选的 `PROOT_NO_SECCOMP=1`；
- Guest 用户态：`HOME=/root`、`USER=root`、`LOGNAME=root`、`SHELL`、`TERM=xterm-256color`、`COLORTERM=truecolor`、`LANG=C.UTF-8`、`LC_ALL=C.UTF-8`、`PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`、`TMPDIR=/tmp`；非交互命令附加 `DEBIAN_FRONTEND=noninteractive`，再合并用户自定义的 `extraEnv`。

基于同一套构造器，上层提供三种进程启动模式：
- **`spawnPtySession`**：通过 `NativePty.createPtySession` 启动带完整伪终端的交互式 Shell；
- **`startDaemonProcess`**：通过 `ProcessBuilder` 在后台拉起守护进程（如 `sshd`）；
- **`execStreaming`**：以协程挂起方式流式读取 `stdout`/`stderr`，服务于 `apt`、进程查询与信号管理等非交互命令。

---

## 5. Debian Bookworm ARM64 Rootfs 生命周期

`RootfsManager.kt` 与 `RootfsModels.kt` 管理 Debian 12（Bookworm）ARM64 rootfs 从拉取、校验、解包到配置与备份恢复的全流程：

### 5.1 镜像源与断点续传校验

`DebianMirror` 枚举内置四种软件与镜像源配置：
- `DEBIAN_OFFICIAL`（`deb.debian.org` + `images.linuxcontainers.org`）
- `TSINGHUA_TUNA`（`mirrors.tuna.tsinghua.edu.cn`）
- `USTC`（`mirrors.ustc.edu.cn`）
- `ALIYUN`（APT 使用 `mirrors.aliyun.com`，LXC rootfs 镜像回退至 `images.linuxcontainers.org`）

下载阶段自动抓取 LXC `debian/bookworm/arm64/default/` 目录页，用正则 `href="(\d{8}_\d{2}(?:%3A|:)\d{2}/)"` 匹配最新构建时间戳，先获取 `SHA256SUMS` 中 `rootfs.tar.xz` 的 64 位摘要；随后通过 HTTP `Range: bytes=<len>-` 断点续传至 `filesDir/rootfs-cache/rootfs.tar.xz.part`，下载完成后重命名并强制校验 SHA-256，校验失败立即删除归档并抛出 `SecurityException`。

### 5.2 解包、硬链接转换与悬空软链接修复

在 Android 应用数据分区解包 Linux rootfs 面临两个文件系统特有问题，项目在解压流程中逐一处理：

1. **路径穿越防护与硬链接降级**：使用 `XZInputStream` + `TarArchiveInputStream` 解压时对每个条目的 `canonicalPath` 校验目标前缀；由于 Android 应用数据分区禁止创建硬链接，代码将 tar 中的硬链接条目（`e.isLink`）暂存至 `deferredHardLinks`，待全部常规文件解压完毕后转换为相对路径软链接（`Os.symlink`），转换失败时退化为文件拷贝。
2. **悬空符号链接清理（提交 `545cf6b`）**：Debian LXC rootfs 自带部分指向未运行服务路径的悬空软链接（例如 `/etc/resolv.conf -> /run/systemd/resolve/stub-resolv.conf`），Java `File.exists()` 对此类悬空链接返回 `false` 且直接覆盖写入会抛出异常。`RootfsManager` 引入 `removeIfExistsOrSymlink()`，先调用 `android.system.Os.remove()` 再 `file.delete()` 清理悬空链接后重新写入配置文件，并将 `/tmp` 权限显式修正为 `0x3FF`（`01777` sticky bit）。

### 5.3 默认配置、工具链与备份恢复

- **系统初始化配置**：写入 `/etc/resolv.conf`（`8.8.8.8`、`1.1.1.1`、`223.5.5.5`）、`/etc/hosts`、`etc/apt/sources.list`、`/etc/profile.d/hawksbill.sh`、`/root/.bashrc`（设置 `PS1` 提示符与 `SHARED_DIR=/storage/shared`）。同时写入 `/usr/sbin/policy-rc.d`（`#!/bin/sh\nexit 101`），阻止 `apt`/`dpkg` 安装软件包时在 PRoot 容器内尝试启动/重启 systemd 服务而报错。
- **全量开发工具链**：首次初始化支持安装基础与开发套件，涵盖 `ca-certificates`、`locales`、`bash`、`zsh`、`coreutils`、`procps`、`htop`、`curl`、`wget`、`iproute2`、`iputils-ping`、`net-tools`、`openssh-client`、`openssh-server`、`git`、`vim`、`nano`、`build-essential`、`gcc`、`g++`、`clang`、`make`、`cmake`、`ninja-build`、`pkg-config`、`python3`、`python3-pip`、`nodejs`、`npm`。
- **备份与原子恢复**：`backupRootfs()` 排除 `proc/`、`sys/`、`dev/`，通过 `Os.lstat`/`Os.readlink` 保留软链接与权限打包为 `debian_arm64_<timestamp>.tar.gz`；`restoreRootfs()` 先解压至临时目录 `rootfs-restore-tmp`，校验完成后再原子替换现有 `rootfs`。

---

## 6. OpenSSH 自动配置与前台保活服务

### 6.1 OpenSSH 自动初始化（提交 `96fd359`）

`RootfsManager.ensureSshServerConfigured()` 在环境初始化及启动校验阶段检测 `usr/sbin/sshd` 与标记文件 `etc/hawksbill-ssh-configured`：
- 若未配置，则自动通过 `apt-get` 安装 `openssh-server`；
- 执行 `echo 'root:root' | chpasswd` 设置初始密码，创建 `/run/sshd`（`0755`）并运行 `ssh-keygen -A` 生成主机密钥；
- 更新 `/etc/ssh/sshd_config`（设置 `Port 2222`、`PermitRootLogin yes`、`PasswordAuthentication yes`）并调用 `/usr/sbin/sshd -t` 校验配置合法性。

### 6.2 `LinuxEnvironmentService` 守护与 LAN 连接展示

`LinuxEnvironmentService` 注册为 `specialUse` 类型的前台服务（通知渠道 `hawksbill_linux_env`），支持最长 4 小时的 `PARTIAL_WAKE_LOCK` 保活，通知栏展示 `• SSH :2222` 状态及 `Stop Linux` 快捷操作。当 UI 绑定服务且 rootfs 已安装时，服务自动调用 `startEnvironment()` 拉起 `/usr/sbin/sshd -D -e -p 2222` 守护进程，并在后台托管所有多标签 `TerminalSession`。

同时，`MainViewModel.refreshDeviceIps()` 枚举设备当前活跃的非回环 `Inet4Address`，在 `HomeScreen` 呈现设备局域网 IP 与可一键复制的 `ssh -p 2222 root@<ip>` 卡片。

---

## 7. 开发者工具链与终端模拟器实现

### 7.1 APT 包管理（`AptPackageManager`）

`AptPackageManager.kt` 面向 `PackagesScreen` 封装真实的 Debian 包管理命令：
- 所有传入包名均经过正则 `[a-zA-Z0-9.+_:-]+` 校验防止命令注入；
- 通过 `dpkg-query -W` 过滤 `ii` 状态获取已安装列表；
- 通过 `apt-cache search`（上限 150 条）与 `apt-cache show` 提供包检索与详情查看；
- 通过 `apt-get update` / `upgrade` / `install` / `remove` / `purge` / `autoremove` 流式输出安装日志，并支持通过 `dpkg -i "$1" || apt-get install -f -y` 安装本地 `.deb` 包。

### 7.2 纯 Kotlin ELF64 动态库诊断（`ElfInspector`）

为帮助开发者排查“二进制在 Debian 中无法运行或缺库”的问题，`ElfInspector.kt` 在纯 Kotlin 中解析 ELF32/ELF64 文件头与 Program Headers（`PT_LOAD`、`PT_DYNAMIC`、`PT_INTERP`），并通过虚拟地址到文件偏移的映射定位 `DT_STRTAB`，提取所有 `DT_NEEDED` 依赖项：
- **ABI 识别**：区分 `GNU_LINUX_GLIBC`（解释器含 `ld-linux-aarch64` / `ld-linux`）、`ANDROID_BIONIC`（含 `/system/bin/linker`）、`STATIC_ELF`、`OTHER_DYNAMIC_ELF` 以及 `SCRIPT_SHEBANG`（`#!` 脚本）；
- **缺失库检测**：在 rootfs 的 `lib/aarch64-linux-gnu`、`usr/lib/aarch64-linux-gnu`、`lib`、`usr/lib`、`usr/local/lib` 以及用户配置的 `LD_LIBRARY_PATH` 中检索缺失的 `.so`，直接在 `FilesScreen` 的检查弹窗中给出诊断结果。

### 7.3 文件安全浏览、SAF 桥接与进程监控

- **`LinuxFileManager`**：所有 guest 路径操作均经过 `normalizeGuestPath()` 与 `canonicalPath` 前缀校验，阻止 `..` 路径穿越逃逸出 `rootfsDir`；支持目录浏览、新建、复制、剪切移动、删除以及最大 64 KB 的文本预览。
- **`SafStorageBridge`**：借助 Android Storage Access Framework（`OpenDocument` / `CreateDocument`）实现外部文档与 `filesDir/shared`（容器内 `/storage/shared`）之间的导入导出，并过滤文件名中的 `/ \ \0` 字符。
- **`ProcessMonitor`**：优先在 PRoot 内执行 `/bin/ps -eo pid,ppid,stat,comm,args --no-headers` 解析进程树（过滤探测自身的 `ps`），失败时降级扫描宿主机 `/proc/<pid>/cmdline` 与 `/proc/<pid>/stat`；终止进程时支持 `NativePty.sendSignal`（`SIGTERM`/`SIGKILL`）或回退 guest `/bin/kill`。

### 7.4 自研 VT100/xterm-256color 终端模拟器

项目未引入外部终端视图库，而是从零实现了一套自研终端栈：
- **`TerminalEmulator.kt`（909 行）**：线程安全（`synchronized(lock)`）的 VT100/xterm-256color 状态机，支持主/备用屏幕缓冲区切换（`?1049h/l`）、可配置滚动历史（默认 4000 行）、滚动边距、DEC 制表字符集、16/256/24-bit TrueColor、粗体/斜体/下划线/反显/删除线、UTF-8 增量解码与 CJK 双宽字符占位（`width=2` + `width=0`）、`ESC[6n` 光标位置应答、应用光标键模式以及 Bracketed Paste（`\u001b[200~...\u001b[201~`）。
- **`TerminalCanvasView.kt` & `KeyEncoder.kt` & `TerminalColorPalette.kt`**：硬件加速 `Canvas` 渲染器，支持 Android 软键盘 IME（`BaseInputConnection`）、外接蓝牙键盘（`onKeyDown`）、长按滑动行级选区复制、单指触控滚动回溯、多标签页切换，以及覆盖 `ESC`、`TAB`、`CTRL`、`ALT`、方向键、`HOME`、`END`、`PGUP`、`PGDN` 与常用编程符号（`/`、`-`、`|`、`~`、`_`）的移动端扩展键栏。

---

## 8. 当前进展与已知局限

### 8.1 构建与测试现状

根据项目文档 `docs/TEST_CHECKLIST.md` 记录（基于静态代码与测试报告核对）：
- **宿主机 JVM 单元测试**：`TerminalEmulatorTest`（6 项）、`ElfInspectorTest`（3 项）、`LinuxFileManagerTest`（2 项）、`ProcessMonitorTest`（1 项）共 **12 项单元测试全部 PASSED**；NDK `arm64-v8a` 原生编译及 `llvm-readelf` 对 `libproot.so` / `libproot_loader.so`（入口 `0x5400000000`）的校验也已通过，工程中已产出现有 Debug APK（`app/build/outputs/apk/debug/app-debug.apk`）。
- **真机集成测试待验证**：`docs/TEST_CHECKLIST.md` 列出的 **15 项真机端到端测试**（首次 rootfs 初始化、`bash` 启动、文件读写、`apt update/install`、`gcc` 编译运行、Python/Node/Git、`vim`/`nano`/`top`、ELF 动态执行、SAF 导入导出、多标签、后台保活、备份恢复等）当前标记为 **`NOT RUN`**，主要受限于构建宿主机缺少可用的物理或模拟 ARM64 Android 设备；后续新增的 OpenSSH 自动配置与守护功能也尚待真机测试补充验证。

### 8.2 已知技术限制、实现细节差异与安全注意事项

1. **用户态 PRoot 平台内生限制**：
   - `ptrace` 系统调用拦截在编译大型项目等高频 syscall 场景存在一定性能开销；
   - 应用无 `CAP_SYS_ADMIN` / `CAP_NET_RAW` 能力，不支持内核态 `chroot`、`mount` 与 `dockerd`，`ping` 行为受设备内核 `net.ipv4.ping_group_range` 参数制约；
   - 系统级 Force Stop 或极端后台 OOM 查杀仍会终止整个应用 UID 进程组。
2. **默认 SSH 安全配置注意**：
   - 当前预配置的 OpenSSH 默认启用 `PermitRootLogin yes`、`PasswordAuthentication yes` 与固定初始密码 `root:root`（端口 `2222`），且服务绑定后若 rootfs 已就绪会自动监听设备网络接口。在公共或不受信局域网环境下使用前应及时修改密码或改用公钥认证。
3. **若干已识别的工程细节差异与待完善项**：
   - **文档与构建产物描述差异**：`README.md` 与 `docs/ARCHITECTURE.md` 提及打包 `libtalloc.so`，实际 `CMakeLists.txt` 已改为静态链接 `talloc` 至 `libproot.so`；
   - **已定义但未完全接入 UI 的字段/接口**：`AppSettings.keepScreenAwake`、`AppSettings.customSharedTreeUri`、`SafStorageBridge.persistTreePermission()` 与 `RootfsManager.hasPartialDownload()` 已实现但尚未接入设置或引导 UI（SAF 当前仅支持单文件导入导出）；
   - **UI 切换重建与按钮行为**：`MainActivity` 使用 `when (selectedTab)` 条件渲染标签页，切出再切回 `Terminal` 会重建 `TerminalCanvasView` 局部修饰键状态（后台 `TerminalSession` 与 PTY 进程保留不受影响）；`HomeScreen` 未运行状态下的“Start Linux”与“Open Terminal”均调用同一启动并跳转终端流程；
   - **进程监控 PID 视图一致性**：`ProcessMonitor` 的 `parsePsOutput()` 将 guest `ps` 返回的 PID 标记为 `isHostPid = true`，`killProcess()` 优先尝试宿主机 `NativePty.sendSignal` 再回退 guest `/bin/kill`，在容器内外 PID 视图不一致时存在潜在误发风险；
   - **网络明文配置**：`network_security_config.xml` 全局设置 `cleartextTrafficPermitted="false"`（约束 Android 侧 `OkHttpClient` 强制 HTTPS，而 PRoot 内部 `apt`/`curl` 直接走 Linux Socket）。

---

## 9. 源码结构总览

```text
hawksbill/
├── build.gradle.kts
├── settings.gradle.kts                  # :app + :core-linux 双模块配置
├── gradle/libs.versions.toml            # AGP 8.7.2, Kotlin 2.0.21, Compose BOM 2024.11.00
├── docs/
│   ├── ARCHITECTURE.md                  # Bionic vs glibc 边界、PRoot W^X 架构说明
│   ├── BUILD_AND_RUN.md                 # 构建、ADB 安装与首次启动说明
│   └── TEST_CHECKLIST.md                # 12 项单测结果与 15 项真机测试清单
├── third_party/
│   ├── proot/                           # Termux PRoot C/ASM 源码（含 loader 与扩展）
│   └── talloc-2.4.2/                    # Samba talloc 内存分配器 C 源码
├── core-linux/
│   ├── build.gradle.kts                 # NDK 27.2.12479018 + CMake 3.22.1 + useLegacyPackaging
│   └── src/
│       ├── main/cpp/
│       │   ├── CMakeLists.txt           # pty_jni、静态 talloc、libproot_loader.so、libproot.so
│       │   ├── pty_jni.c                # POSIX PTY、fork/execve、TIOCSWINSZ、信号与 I/O
│       │   ├── gen_loader_info.py       # llvm-nm 提取符号偏移生成 loader-info.c
│       │   ├── proot_gen/build.h        # PRoot 编译期宏定义
│       │   └── talloc_compat/replace.h  # Android NDK talloc 编译兼容头
│       ├── main/java/dev/hawksbill/core/linux/
│       │   ├── proot/ProotCommandBuilder.kt
│       │   ├── pty/NativePty.kt
│       │   ├── rootfs/{RootfsManager.kt, RootfsModels.kt}
│       │   ├── apt/AptPackageManager.kt
│       │   ├── elf/ElfInspector.kt
│       │   ├── files/{LinuxFileManager.kt, SafStorageBridge.kt}
│       │   ├── process/ProcessMonitor.kt
│       │   └── terminal/{TerminalEmulator.kt, TerminalSession.kt, KeyEncoder.kt, TerminalColorPalette.kt}
│       └── test/java/dev/hawksbill/core/linux/  # 4 个测试类，共 12 项 JVM 单元测试
└── app/
    ├── build.gradle.kts                 # minSdk 26, targetSdk 35, arm64-v8a, useLegacyPackaging
    └── src/main/
        ├── AndroidManifest.xml          # specialUse 前台服务、权限与 FileProvider
        ├── res/xml/network_security_config.xml
        └── java/dev/hawksbill/linuxenv/
            ├── HawksbillApplication.kt
            ├── MainActivity.kt
            ├── data/AppSettings.kt
            ├── service/LinuxEnvironmentService.kt
            └── ui/
                ├── MainViewModel.kt
                ├── screens/{HomeScreen.kt, FilesScreen.kt, PackagesScreen.kt, EnvironmentScreen.kt, SettingsScreen.kt}
                └── terminal/{TerminalScreen.kt, TerminalCanvasView.kt}
```

---

## 10. 下载与安装

### 10.1 APK 下载与校验信息

可直接下载预构建的 Debug APK（对应源码提交 `96fd359`）进行安装与测试：

- **下载链接**：[hawksbill-linux-arm64-debug.apk](/assets/res/hawksbill-linux-arm64-debug.apk)
- **目标 ABI 与系统要求**：`arm64-v8a`（Android 8.0+ / API 26+）
- **构建类型**：Debug APK（`dev.hawksbill.linuxenv`）
- **文件大小**：`19,903,836` 字节（约 `18.98 MiB` / `19.90 MB`）
- **SHA-256**：`080f97f90db84820a310c62ba330cacf3769aaa57c5730ebc2e490d3819ae03d`

下载后可通过以下命令校验文件完整性：

```sh
sha256sum hawksbill-linux-arm64-debug.apk
```

### 10.2 安装与使用提示

1. **安装应用**：在 Android 设备上直接安装 APK，或通过 ADB 执行 `adb install -r hawksbill-linux-arm64-debug.apk`。
2. **首次初始化**：首次启动需联网初始化 Debian Bookworm ARM64 rootfs（支持选择镜像源、断点续传与 SHA-256 校验）。
3. **OpenSSH 与安全建议**：应用默认配置 OpenSSH 服务并监听端口 **`2222`**（默认账号密码 **`root` / `root`**），建议仅在可信局域网中使用，并在首次登录后及时通过 `passwd` 修改密码或改用公钥认证。

---

## 总结

Hawksbill Linux 在不依赖 Root 权限与虚拟化硬件的前提下，通过 **NDK 打包可执行的 `libproot.so` / `libproot_loader.so` 绕过 Android W^X 限制**、**C JNI POSIX PTY 桥接真实终端语义**、**断点续传 + SHA-256 校验 + 链接修复机制管理 Debian Bookworm ARM64 rootfs**，并结合 **纯 Kotlin ELF64 ABI 诊断、OpenSSH 前台保活守护与自研 VT100/xterm-256color Compose 终端**，构建了一套自洽且工程化的移动端 GNU/Linux 开发环境。

---

## 参考

- 仓库内技术文档：`docs/ARCHITECTURE.md`、`docs/BUILD_AND_RUN.md`、`docs/TEST_CHECKLIST.md`
- PRoot / Termux User-space `chroot` & `ptrace` 机制（集成于 `third_party/proot/`）

<br>

<!-- Global site tag (gtag.js) - Google Analytics -->

<script async src="https://www.googletagmanager.com/gtag/js?id=UA-66555622-4"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'UA-66555622-4');
</script>


<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-27WH7FZ7KT"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-27WH7FZ7KT');
</script>
