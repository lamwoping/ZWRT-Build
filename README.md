# ZWRT-Build

![Build Firmware](https://github.com/lamwoping/ZWRT-Build/actions/workflows/build-firmware.yml/badge.svg)

基于 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 的 **ZX279133 光猫自动编译仓库**，只编三台机器：
**F7005MV3、G7615AV5、SG350H**。

这里不含任何上游源码，只放「怎么编」和「编哪些插件」。每次构建时实时拉上游，打上本仓库的配置，产出可直接刷机的 ImmortalWrt 固件。

配置基线取自 [cheneylaw/ZWRT-Build](https://github.com/cheneylaw/ZWRT-Build)：插件清单、外部包来源、默认主题与 files/ 覆盖全部对齐，再用「加减号」做本地增删。

---

## 默认登录信息（刷完先看这里）

三台机型出厂的登录参数完全一致：

| 项目 | 值 |
|---|---|
| 管理地址 | **http://192.168.1.1/**（HTTP，端口 `80`；HTTPS 未启用，浏览器直接开就行） |
| 登录用户名 | **`root`** |
| 登录密码 | **`password`** —— 首次开机会由 `files/etc/uci-defaults/99-root-password` 自动写入，登录后请立刻修改 |
| SSH | `ssh root@192.168.1.1`（端口 `22`，只监听 LAN），同样用 `root` / `password` |
| 改密码 | LuCI「系统 → 管理权」设新密码，或 SSH/串口执行 `passwd` |

几点说明：

- 电脑要接在光猫的 **LAN 口**（或 G7615AV5 的无线），网卡设自动获取 DHCP 即可，网关就是 `192.168.1.1`。
- 密码是在**首次启动**时写入的（脚本只在 root 密码为空时生效），所以升级保留配置、或你后来自己改过密码，都不会被覆盖回 `password`。
- 本仓库 `files/` 里**没有**放 `etc/config/network` 和 `etc/shadow`，LAN 地址仍是上游默认的 `192.168.1.1`；若你以后往 `files/` 放 `etc/shadow`，会以你放的为准（Release 说明的「登录密码」一栏也会跟着变）。
- **G7615AV5 带无线**：WiFi 默认是 OpenWrt 通用初值（SSID `OpenWrt`、不加密），刷完请立刻进「网络 → 无线」改 SSID 并加 WPA2/WPA3 密码。F7005MV3 与 SG350H 没有无线，不需要这一步。
- `password` 只是出厂默认，**登录后第一时间改掉，再接入外网**。

---

## 仓库结构

```
ZWRT-Build/
├── .github/workflows/build-firmware.yml   # 唯一的构建流程（三台机型）
├── plugins.conf                            # 插件清单（共用）
├── plugins-<机型>.conf                     # 可选：单机型覆盖
├── packages.extra.conf                     # 上游没有、需从 GitHub 拉源码的包
├── feeds.extra.conf                        # 可选：额外 feed
├── files/                                  # 覆盖到固件根目录的文件（主题默认值等）
├── prebuilt/                               # 预编译包（pig = Prism-RS，含留档 apk）
└── README.md
```

| 文件 | 作用 | 不写会怎样 |
|---|---|---|
| `build-firmware.yml` | 编译、打包、发布、清理全流程 | 无法构建 |
| `plugins.conf` | 一行一个包名，`-` 前缀强制关闭 | 只编机型默认包 |
| `packages.extra.conf` | `包名 仓库地址 包目录` | 外部插件不可用 |
| `feeds.extra.conf` | 追加 `src-git` feed | 只用上游默认 feed |
| `files/` | 覆盖到固件根目录 | 用上游默认配置 |
| `prebuilt/<包名>/` | 带 `Makefile` 的预编译包直接进 `package/` | Prism-RS 不可用 |

---

## 工作方式

```
触发（定时 / 手动）
   │
   ├─ 汇总勾选的机型 → 矩阵
   ├─ 准备 /mnt 编译盘、装编译依赖（check_only 跳过）
   ├─ 检出本仓库到 cfg/            ← 拿 plugins.conf 等配置
   ├─ 克隆 fxfall/ZWRT 到 /mnt     ← 源码，checkout upstream_ref，记录 commit
   ├─ 拷入配置清单 + files/
   ├─ 恢复 dl + ccache 共享缓存（check_only 跳过）
   ├─ feeds update && install
   ├─ 追加外部插件（同一仓库只 clone 一次）
   ├─ 写 .config → 应用插件清单 → make defconfig（逐包校验，缺一个就报错退出）
   ├─ 写版本号（含编译时间戳）、改 openwrt_release 品牌行
   ├─ make download && make -j$(nproc)（ccache，失败回落 make -j1 V=s）
   ├─ 收集产物 → artifact → Release
   └─ 清理：每机型保留最近 5 次，共享缓存保留 1 份
```

关键点：**插件名写错不会白等一小时**。「应用插件清单」那步会对每个包 `grep` 校验，名字不存在或依赖不满足就立刻 `::error::` 退出。`check_only` 只跑上游 clone、feeds、外部插件、配置校验，约 2~5 分钟。

---

## 机型

| 默认 | input | Profile | 机型 |
|:---:|---|---|---|
| ✅ | `dev_zte_f7005mv3` | `zte_f7005mv3` | ZTE ZXHN F7005MV3 |
| ✅ | `dev_zte_g7615av5` | `zte_g7615av5` | ZTE ZXHN G7615AV5（已实机验收：LAN/5GHz/2.5G/Combo PON） |
| ✅ | `dev_star_sg350h` | `star_sg350h` | STAR SG350H（兼容 SG351 / SG350 v1.1） |

三台都是 `target/linux/zte` → 子目标 `zx279133`，产物在 `bin/targets/zte/zx279133/`。

### 加一台机型

上游加了新机型想编进来时，改三处，缺一处就「勾了不生效」：

1. `workflow_dispatch.inputs` 加一个布尔项，如 `dev_zte_xxx`
2. `prepare` 的 `env:` 加 `D4: ${{ inputs.dev_zte_xxx }}`
3. `prepare` 的 `run:` 加 `[ "$D4" = "true" ] && list="$list zte_xxx"`

`list` 里写的是 **Profile 名**，必须与 `target/linux/zte/image/**/*.mk` 里 `define Device/<名字>` 完全一致；写错会在「写入基础配置」那步 2 分钟内报「机型未生效」。

---

## 怎么触发

**手动**：Actions → 左侧 `Build Firmware` → `Run workflow`。

| 参数 | 默认 | 说明 |
|---|:---:|---|
| `dev_zte_f7005mv3` / `dev_zte_g7615av5` / `dev_star_sg350h` | ✅ | 要编哪几台，可多选，并行上限 4 |
| `release` | ✅ | 编完创建 Release；定时触发总是创建 |
| `check_only` | ⬜ | 只验证配置不编译，约 2~5 分钟 |
| `upstream_ref` | 留空 | 分支 / 标签 / commit；留空用 `vars.UPSTREAM_REF` 或 `master` |

一个机型都不勾会直接 `::error::` 退出（回落默认三台只对定时触发生效）。

**定时**：每天北京时间 09:07 与 21:07 各一次，编默认三台。改间隔只动 `schedule` 里的 cron；分钟故意写 `7`，整点是排队最狠的时刻。

---

## 固定上游版本

不填 `upstream_ref` 时，优先读仓库变量 `UPSTREAM_REF`（Settings → Secrets and variables → Actions → Variables），没有则跟随 `master`。

```
upstream_ref: '357a899b0bf5'   # 钉某个 commit
upstream_ref: ''               # 留空 = master（默认，推荐）
```

> 上游 `next` 分支已于 2026-12-31 删除（原 `next@0202a35`、`next@264fa5e7b4e9` 等提交现已不属于任何分支）。`upstream_ref` 填 `'next'` 会让构建在「克隆上游源码」阶段直接失败（`git checkout next` 与 `git fetch origin next` 都会失败），不要再填。

Release 说明里会写明本次实际编的上游短 commit，方便复现。

---

## 插件：怎么增、怎么减

基线就是 `plugins.conf` 里现有的内容（对齐 cheneylaw），要点：

- **仓库自带、默认未选中**：`luci-app-zte-iptv`、`luci-app-zte-oc`、`pig`（Prism-RS）、`luci-app-zmesh`、`luci-app-lumen`、`luci-app-ttyd`、`luci-app-zwrt-update`、EasyTier、`natmap` 等
- **主题**：Design（上游默认）、MaoFan、Lusion；Vantage 主题与它的实时仪表盘已按上游 `14062a7` 用 `-` 关掉，Bootstrap、argon、Carbon 等也已移除或被 `-` 关掉
- **WireGuard 菜单**：ZX279133/ZX279132 平台在 target 层 `select` 强制编入 WireGuard 三件套，`plugins.conf` 减不掉；`files/etc/uci-defaults/99-hide-wireguard` 在首次启动删掉 `luci-proto-wireguard` 的菜单 JSON，只隐藏「状态 → WireGuard」入口，内核模块与接口协议选项照旧
- **Prism-RS 默认不自启**：`pig` 包自带的 `99-prism-rs-defaults` 会把 `enabled` 写成 1 并注册 7 个 init 自启；`files/etc/uci-defaults/99-zwrt-prism-rs-off` 排在它后面执行，把 `prism_rs.config.enabled` 置 0 并 `disable` 掉 `prism-rs`/`prism-rs-core`/`prism-rs-health`/`prism-rs-core-health`/`prism-rs-banguard`/`prism-rs-speedtest`/`rs-selfproxy-detect`。插件和面板都在，需要时在 LuCI「服务 → Prism Rs」打开，或 `/etc/init.d/prism-rs enable && start`
- **Lumen 默认不自启**：`luci-app-lumen` 自带 `/etc/config/lumen`（`option enabled '1'`），安装段还会 `enable` + `start`，固件里默认会建 `/etc/rc.d/S96lumen` 并拉起 `lumend`；`files/etc/uci-defaults/99-zwrt-lumen-off` 首次启动把它置 0 并摘掉自启链接。插件和面板都在，需要时在 LuCI 打开，或 `/etc/init.d/lumen enable && /etc/init.d/lumen start`
- **SMB 共享**：用 `luci-app-ksmbd`（内核态，轻量）；samba4 留作备选，要用就把 `luci-app-samba4` 取消注释、把 ksmbd 那行关掉。ksmbd 的菜单在 luci feed 里挂在 `admin/services/ksmbd`（服务），`files/etc/uci-defaults/99-zwrt-ksmbd-menu-nas` 首次启动把节点改成 `admin/nas/ksmbd`，菜单落到「网络存储 → Network Shares」，不重装包、不改包内容
- **FTP**：用 `luci-app-vsftpd`（`vsftpd` 3.0.5，这个 feed 里是 **no TLS** 版，明文传密码，别对公网开），菜单在「网络存储 → Vsftpd」（Lua 插件，控制器里就写的 `admin/nas/vsftpd`）。vsftpd 的 init 没有 enabled 门控，装完就会监听 `0.0.0.0:21`，`files/etc/uci-defaults/99-zwrt-vsftpd-off` 首次启动摘掉自启链接，要用时 `enable && start`
- **默认已带、不用写**：LuCI 基础、`luci-app-zte-pon`/`zte-sqm`、`zte-core`、`npu-qos`、内核 kmod 等（清单头部有对照表）

**加**：在 `plugins.conf` 写包名（`#` 开头的先取消注释）。
**减**：写 `-包名`；被设备 `DEVICE_PACKAGES` 强行 select 的减不掉，只会给 `::warning::`。
**只给一台加**：建 `plugins-<Profile>.conf`，如 `plugins-zte_g7615av5.conf`，优先级高于 `plugins.conf`。目前 G7615AV5 专属的有 `luci-app-wifihistory`（无线连接历史）和 `luci-app-wifischedule`（定时开关 WiFi）——只有它带无线，另外两台不编这两个。

本仓库相对基线额外开了 `luci-app-filetransfer`（文件传输，官方 26.365.64553，源码随仓库放在 `prebuilt/luci-app-filetransfer/`），并把 `luci-app-nikki` 留成注释——要用就取消注释，来源已在 `packages.extra.conf`。

新插件不在主树/默认 feed 里时：单包写 `packages.extra.conf`（`包名 仓库地址 [子目录]`），整仓 feed 写 `feeds.extra.conf`（`src-git 名字 地址`）。写完先 `check_only`。

**预编译包（Prism-RS / `pig`）**：仓库根的 `prebuilt/<包名>/` 只要带 `Makefile` 和 `files/`，构建时会整目录拷进 `package/`（工作流「追加预编译包」步骤），不需要额外 feed。

- 现在 `prebuilt/` 里就装着 `pig`：`prebuilt/pig/files/` 是从 WZFX 官方 `Prism-RS-WZFX-2.0.0-r121.apk` 里解出来的完整根目录（`/usr/libexec/prism-rs` 一整套脚本、`/etc/init.d` 服务、`/www/luci-static/resources/view/prism_rs` 面板），`core/` 下是 Concord 核心（30.4 MB 可执行文件）与 mihomo 包装脚本
- 原始安装包 `prebuilt/Prism-RS-WZFX-2.0.0-r121.apk`（19.3 MB）只留档，不参与打包，方便日后核对或重新解包
- 整个 `prebuilt/` 约 60 MB，其中 50 MB 是这个包；它替代了原来的 `luci-app-prism`（旧版前端），`plugins.conf` 里已由 `pig` 顶替，固件里不会再出现旧 Prism
- **升级 Prism-RS**：用新的 `.apk` 替换留档 → 解包覆盖 `prebuilt/pig/files/` → 同步改 `prebuilt/pig/Makefile` 的 `PKG_VERSION` / `PKG_RELEASE`

---

## 产物

```
zwrt-<版本>-<时间戳>-zte-zx279133-<机型>-squashfs-sysupgrade.bin   系统内升级
zwrt-<版本>-<时间戳>-zte-zx279133-<机型>-initramfs.itb            U-Boot / 原厂工具刷入
```

- 时间戳为北京时间 `yymmdd-HHMM`，同一版本号同时写进文件名和 `/etc/openwrt_release`
- artifact 保留 30 天；Release 每机型保留最近 5 次；dl+ccache 共享缓存只留 1 份
- 每次 Release 附 `packages-<机型>.txt`（完整包清单，约 360 项）与 `config-<机型>.txt`（本次 .config）

---

## 刷机

1. 核对文件名里的机型与设备一致
2. 备份原厂固件与当前配置（`sysupgrade -b`）
3. `sysupgrade.bin` 系统内升级；`initramfs.itb` 用于 U-Boot / 救砖
4. 首次登录立刻改密码

管理地址 `192.168.1.1`、用户 `root`、密码 `password` 的具体说明见上面「默认登录信息」，登录后立刻改密码。刷机有风险，务必备份。

---

## 常见问题

**`::error::插件 'xxx' 在配置里不存在`** —— 包名拼错、feed 没装、或外部包 `PKG_NAME` 与写的名字不同（看日志里 `PKG_NAME=xxx`）。
**`::error::插件 'xxx' 存在但被关闭了`** —— 依赖不满足或与其它包冲突；第三方包对内核 7.3 敏感是常见原因。
**`::error::机型 xxx 未生效`** —— Profile 名与上游 `.mk` 不一致，或 `upstream_ref` 太旧。
**编译一小时才失败在 `target/linux/install`** —— 镜像超出分区槽位，减体积大的插件。
**Release 创建 403** —— Settings → Actions → General → Workflow permissions 改 `Read and write permissions`。
**缓存里是旧包** —— Actions → Caches 删掉最新的 `zwrt-shared-*`，下次自动重建。

---

## 致谢

源码与补丁 [fxfall/ZWRT](https://github.com/fxfall/ZWRT)；基线配置 [cheneylaw/ZWRT-Build](https://github.com/cheneylaw/ZWRT-Build)；上游 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) / [OpenWrt](https://github.com/openwrt/openwrt)；主题与工具版权归各自作者。

<sub>本仓库仅存放构建配置。固件按「原样」提供，不对设备损坏、数据丢失或法律风险负责。</sub>
