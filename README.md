# N100 软路由 / 家庭 All-in-One 配置手册

> 一台 N100 迷你主机（Proxmox VE 虚拟化）同时承担：Windows 桌面、全屋翻墙、全屋去广告、机身小屏、家庭服务容器。
>
> **本文只记录架构、拓扑、配置口径和排查方法。不记录任何密码、订阅链接、Token、Bark Key。** 凭据请单独在密码管理器 / 私密交接文档中保管，不要提交到本仓库。
>
> 整理基线：2026-09-28 合并版《家庭网络 All-in-One 说明》；增补至 2026-12-06 的已验证变更。
> 仓库默认 **Private**，因为本文包含内网拓扑、内网 IP 和 Tailscale IP。

---

## 目录

- [1. 最终拓扑](#1-最终拓扑)
- [2. 硬件](#2-硬件)
- [3. 地址总表](#3-地址总表)
- [4. Proxmox VE 宿主机](#4-proxmox-ve-宿主机)
- [5. 软路由：OpenWrt / iStoreOS 旁路由](#5-软路由openwrt--istoreos-旁路由)
- [6. OpenClash 分流配置](#6-openclash-分流配置)
- [7. 全屋翻墙是怎么生效的](#7-全屋翻墙是怎么生效的)
- [8. DNS / AdGuard Home 去广告链路](#8-dns--adguard-home-去广告链路)
- [9. 主路由 DHCP 口径](#9-主路由-dhcp-口径)
- [10. Docker 服务（跑在 PVE 宿主机上）](#10-docker-服务跑在-pve-宿主机上)
- [11. Windows 虚拟机](#11-windows-虚拟机)
- [12. Home Assistant](#12-home-assistant)
- [13. 机身小屏 s1panel](#13-机身小屏-s1panel)
- [14. Tailscale 远程访问](#14-tailscale-远程访问)
- [15. 机场流量防偷跑与精细分流](#15-机场流量防偷跑与精细分流)
- [16. 台湾 VPS 绕行 + Claude 拦截网（2026-11 新增叠加）](#16-台湾-vps-绕行--claude-拦截网2026-11-新增叠加)
- [17. 自愈与定时任务](#17-自愈与定时任务)
- [18. 开机 / 断电自启](#18-开机--断电自启)
- [19. 更换机场 / 订阅](#19-更换机场--订阅)
- [20. 常见排查](#20-常见排查)
- [21. 回退方法](#21-回退方法)
- [22. 关键文件位置](#22-关键文件位置)
- [23. 红线](#23-红线)
- [24. 待办 / 未完成](#24-待办--未完成)
- [25. 变更记录摘要](#25-变更记录摘要)

---

## 1. 最终拓扑

```text
联通千兆入户
    │
    ▼
┌──────────────┐  光猫（拨号）        管理 192.168.1.1
│    光 猫      │  上联路径 MTU 1480
└──────┬───────┘
       │ 10 米网线（光猫 LAN → 路由器 WAN）
       ▼
┌──────────────┐  TP-Link XDR3020    LAN 网关 192.168.0.1
│  主路由器     │  WAN 192.168.1.2
│              │  WiFi: xiaojie / xiaojie_5G
│              │  DHCP 下发: 网关=192.168.0.2
│              │            DNS=192.168.0.10 / 192.168.0.2
└──┬───────┬───┘
   │WiFi   │ LAN（nic0，管理 + 虚拟机网络）
   │       ▼
   │  ┌─────────────────────────────────────────────┐
   │  │  N100 迷你主机 ACEMAGIC S1                   │
   │  │  Proxmox VE 9.2.2，节点名 pve                 │
   │  │  管理 192.168.0.10:8006                      │
   │  │  Tailscale 100.94.52.49                      │
   │  │                                             │
   │  │  • VM 100 Windows 11        192.168.0.120   │── HDMI ──▶ 物理显示器
   │  │    核显直通                                  │
   │  │  • VM 101 OpenWrt / iStoreOS 192.168.0.2    │
   │  │    OpenClash (mihomo): 国外走代理、国内直连   │
   │  │  • VM 102 HAOS               (已停，仅备份)   │
   │  │  • Docker (宿主机直跑)                       │
   │  │    AdGuard Home / Kuma / Vaultwarden / HA 等 │
   │  │  • s1panel                  :8686           │
   │  │    机身正面 LCD 小屏 + 侧边 RGB 灯条          │
   │  └──────────────────┬──────────────────────────┘
   │                     │ nic1（第二网口，桥接）
   │                     ▼
   │                  有线设备（网关 .2 即可翻墙）
   │
   └── WiFi: 手机 / 平板 / Apple TV 等全部设备
             （连上即自动翻墙 + 去广告，无需逐台设置）
```

判断口诀：**设备拿到的网关是 `192.168.0.2` 就能翻墙；拿到 `192.168.1.1`（光猫）就不能。**

---

## 2. 硬件

| 项目 | 规格 |
|---|---|
| 主机 | 阿迈奇 ACEMAGIC S1（闲鱼二手购入） |
| CPU | Intel N100，4 核 4 线程，TDP 6W |
| 内存 | 16GB DDR4 SO-DIMM，单条金士顿系 KINSOTIN DDR4-2666 16G |
| 内存槽 | **机内可见面只有 1 个物理槽 DIMM1**（DMI 报的第二槽无物理槽位）。升级只能换单条 32GB DDR4 SO-DIMM，不能加条（2026-11-15 开盖确认） |
| 硬盘 | 512GB M.2 SSD，SATA 协议，KOWIN 512G SATA M.2；另有一个空闲 M.2 NGFF 槽可加第二块 SSD |
| 网口 | 2 个千兆有线网口：nic0（管理 + 虚拟机网络）、nic1（桥接） |
| 前置 | LCD 小屏 + 侧边 RGB 灯条（s1panel 控制） |
| 接口 | 4 个 USB-A（无 Type-C）；内置风扇（低噪） |
| BIOS | 已设来电自启 `Restore AC Power Loss = Power On` |

实测内存快照（2026-11-15）：整机可用约 15Gi（核显占约 1G），used 12Gi、available 约 3.0Gi、Swap 8G 曾用约 1.0G，说明有过压力尖峰。大头是 Windows VM 的 10G 配置上限，其余服务都很小。

千兆要求：网线须 **8 芯全通**（4 芯只能跑百兆），CAT5e 及以上。

---

## 3. 地址总表

### 3.1 内网

| 设备 / 服务 | 地址 | 说明 |
|---|---|---|
| 光猫 | 192.168.1.1 | 拨号，管理口 |
| 主路由 TP-Link XDR3020 | 192.168.0.1，WAN 192.168.1.2 | WiFi、DHCP、全屋开关 |
| 旁路由 OpenWrt / iStoreOS | **192.168.0.2** | 全屋默认网关 |
| N100 / PVE 宿主 | **192.168.0.10** | 管理 + Docker + AdGuard |
| Windows 11 VM | 192.168.0.120 | 核显直通、HDMI 出显示器 |
| Mac（家里 WiFi xiaojie_5G） | 手动：192.168.0.103 | 见 §14.2，配置只存于该网络名下 |
| 其他 WiFi / LAN 设备 | DHCP | 网关自动拿到 .2 |

> Mac 地址注记：2026-09-28 实测曾为 DHCP 的 .101；2026-11-23 起定格为手动 .103（见 §14.2）。两条都是同一台 Mac，不矛盾，是时间先后。

### 3.2 管理入口

| 服务 | 地址 | 用途 |
|---|---|---|
| Proxmox VE | `https://192.168.0.10:8006` | 虚拟机管理（自签证书 → 高级 → 继续） |
| OpenWrt / iStoreOS | `http://192.168.0.2` | 旁路由、OpenClash 状态 |
| OpenClash 面板 | `http://192.168.0.2:9090` | 节点 / 代理状态（7890 为带认证的代理口，见 §20） |
| AdGuard Home | `http://192.168.0.10`（DNS 53） | 去广告查询、统计 |
| Uptime Kuma | `http://192.168.0.10:3001` | 本地监控，版本 v1.23.17 |
| Vaultwarden | `http://192.168.0.10:8200` | 密码库 |
| s1panel | `http://192.168.0.10:8686` | 小屏 / 灯条样式 |

外出经 Tailscale 访问时，把 `192.168.0.10` 换成 PVE 的 Tailscale IP `100.94.52.49` 即可。

### 3.3 Tailscale Tailnet

账号为户主的 Google 账号（具体邮箱不在本文展开）。

| 节点 | Tailscale IP | 说明 |
|---|---|---|
| pve（N100） | 100.94.52.49 | PVE 宿主 |
| xiaojie（Mac） | 100.103.83.110 | Mac → pve 为 P2P 直连，延迟约 3–4ms（2026-09-28 实测） |
| iphone182（iPhone） | 100.125.61.64 | |
| windows（VM 100） | 100.107.240.77 | 已开 SMB 共享 `WinFiles`（对应 `C:\Users\wangjie`），Mac Finder 用 `smb://100.107.240.77/WinFiles` 访问（2026-09-28 验证可用） |

另：自建 DERP `derp.vertexlab.tech` 部署在阿里云成都服务器，目前**暂停**状态。

---

## 4. Proxmox VE 宿主机

- 版本：**Proxmox VE 9.2.2**，节点名 `pve`
- 管理地址：192.168.0.10:8006，Tailscale 100.94.52.49
- 网络配置：`/etc/network/interfaces`（桥包含 nic0、nic1）
- 虚拟机清单：

| VMID | 名称 | 配置 | 状态 | 说明 |
|---|---|---|---|---|
| 100 | Windows 11 | 10240MB / 4 核，气球下限 6144MB（2026-11-28 热改，上限 10G 不变） | running，onboot=1 | 核显直通，见 §11 |
| 101 | OpenWrt / iStoreOS | 768MB | running，onboot=1 | 旁路由，见 §5。内存偏小是它长期运行易假死的原因之一 |
| 102 | Home Assistant OS | 2048MB | **stopped** | 只是回滚备份，删它只回收约 32G 磁盘、不回收内存。实际在用的 HA 是 Docker 容器，见 §12 |

- 镜像 ISO：`/var/lib/vz/template/iso/`
- 核显 GOP ROM：`/usr/share/kvm/12-n100-q10.rom`

---

## 5. 软路由：OpenWrt / iStoreOS 旁路由

这是用户问的「软路由怎么配置」的核心。它**不是主路由、不是拨号路由**，是旁路由（旁路网关）模式：

| 项目 | 配置 |
|---|---|
| 系统 | OpenWrt / **iStoreOS 25.12.5**（2026-11-15 故障排查时确认的版本） |
| 运行方式 | PVE 里的 VM 101，不是物理机直装 |
| 分配资源 | 768MB 内存 |
| 内网 IP | **192.168.0.2 / 24**，与主路由同网段 |
| 上游网关 | 192.168.0.1（主路由） |
| 角色 | 全屋默认网关 + OpenClash 分流 + 备用 DNS 兜底 |
| 自启 | PVE onboot=1，宿主开机自动启动 |
| 代理内核 | OpenClash + mihomo 内核，fake-ip 模式 |

### 旁路由生效原理（缺一不可）

1. 主路由 DHCP 把**默认网关下发成 192.168.0.2**（不是主路由自己的 .1）——这是旁路由模式成立的前提，配置在主路由上，不在 OpenWrt 里。
2. 主路由 DHCP 把**首选 DNS 下发成 192.168.0.10**（AdGuard），备用 DNS .2。
3. 所有设备流量先到 .2，OpenClash 按规则分流后：国内直连回主路由出宽带，国外送机场节点。
4. OpenWrt 本身不拨号、不做 NAT 主出口、不发 WiFi。光猫拨号、主路由管 WiFi/DHCP 分工不变。

### 重装 / 新建同款旁路由的最小步骤

1. PVE 新建 VM：iStoreOS / OpenWrt 镜像，内存 ≥768MB（条件允许给 1–2GB 更稳），网卡桥接到与主路由同网段的桥（本机为 nic0 所在桥），设 onboot=1。
2. 首次进控制台 / LuCI 把 LAN 口设为静态 `192.168.0.2/24`，网关和 DNS 上游指向 `192.168.0.1`，关闭该 VM 的 DHCP 服务（全网 DHCP 只由主路由一家发，避免冲突）。
3. 装 OpenClash（mihomo 内核），导入订阅生成运行配置，开启 fake-ip，策略组按 §6 口径核对。
4. 主路由侧改 DHCP：网关 `.2`、首选 DNS `.10`、备用 DNS `.2`，保存后让设备重连 / 续租。
5. 验收三件套：国内站直连且快、国外站走代理、广告域名被拦（见 §8 的实测口径）。
6. 补上 §17 的三条 cron（自愈、Tailscale 路由看守、周一重启）和 §15/§16 的自定义规则（从备份恢复，不要凭记忆手敲）。

> 红线：以上全是**叠加式**搭法。不要把旁路由改成主路由模式，不要动光猫拨号，不要让 OpenWrt 接管 DHCP。

---

## 6. OpenClash 分流配置

- 运行配置：OpenWrt 内 `/etc/openclash/config/vertexlab.yaml`
- 模式：fake-ip
- 主选择器：`🔰 选择节点`，默认 = `♻️ 自动选择`

### 策略组

| 策略组 | 类型 / 口径 |
|---|---|
| `♻️ 自动选择` | url-test，每 5 分钟测速，自动选最快付费节点，容差 80ms |
| `🩹 故障转移` | fallback，节点挂了自动切下一个 |
| `苹果服务` | 已切 **DIRECT 并持久保存**（防后台流量偷跑代理，见 §15） |
| `微软服务` | 已切 **DIRECT 并持久保存**（同上） |
| 其余业务组 | 按订阅模板生成，以运行配置为准 |

### 规则口径（顺序和兜底最重要）

```text
私有地址            → DIRECT
GEOSITE,cn          → DIRECT
GEOIP,CN            → DIRECT
MATCH               → 代理（漏网之鱼）
```

- 规则末尾的 `GEOIP,CN 直连` 是关键：即使 App 直接连 IP、没有域名，只要目标是中国 IP 也一律直连。这条修复了小红书评论 IP 属地误显示新加坡的问题。
- **免费节点已全部剔除**，不会被自动选中。
- GeoData 每 24h 自动更新。

### 实测（2026-09-28）

- 国内出口：成都联通；百度 / 淘宝 / 抖音 / 小红书 0.05–0.16s
- 国外出口：香港节点（机场 iKUUU）；Google / YouTube / X 0.3–0.5s

### 机场口径

- 在用机场 iKUUU 微片套餐：约 10 元/月、300G/月，最多 5 设备。晚高峰偶尔不稳。
- 网关统一出网在机场侧只计一台设备。**订阅勿外传**；若怀疑泄露，去机场面板重置订阅地址 / 改密码，不要先怀疑自家设备（判断口诀见 §15.4）。

---

## 7. 全屋翻墙是怎么生效的

1. 设备连上家里 WiFi / 插上主路由或 N100 桥接口的网线 → DHCP 拿到网关 .2、DNS .10/.2。
2. 流量先过旁路由，OpenClash 按规则分流：国外走代理、国内直连。
3. 手机、电脑、平板**不需要装梯子、不需要手动开关**。

| 网线来源 | 插电脑后的网关 | 能否翻墙 |
|---|---|---|
| 主路由器 LAN 口 | 192.168.0.2 | ✅ 能 |
| N100 桥接口（含 nic1） | 192.168.0.2 | ✅ 能 |
| 主路由 WiFi（xiaojie / xiaojie_5G） | 192.168.0.2 | ✅ 能 |
| 光猫 LAN 口直连 | 192.168.1.1 | ❌ 不能（绕过了旁路由） |

---

## 8. DNS / AdGuard Home 去广告链路

```text
设备
  → AdGuard Home（192.168.0.10:53，广告域名直接返回 0.0.0.0）  ← 第一道 DNS
  → OpenClash（192.168.0.2:7874）
  → 国外代理 / 国内直连
```

配置要点：

- AdGuard **上游仅指向 OpenClash**（192.168.0.2:7874）。
- fake-ip 网段 `198.18.0.0/15` 已加入 AdGuard 私有网络段，否则国外域名会被当 DNS-rebind 丢弃。
- DNSSEC 关闭。
- 兜底：DHCP 备用 DNS = 192.168.0.2。AdGuard 故障时设备自动切回旁路由，仅失去去广告，上网与翻墙不受影响。
- AdGuard 数据目录：`/var/lib/docker/volumes/adguard_conf`、`adguard_work`

实测口径：

- `doubleclick` → 0.0.0.0（拦截 ✅）
- `google` → fake-ip 且 HTTPS 200（翻墙 ✅）
- `baidu` → 真实 IP 且 HTTPS 200（直连 ✅）

能力边界：DNS 类广告（网页、多数 App 横幅）可拦；盒马、墨迹天气等**开屏广告**是 App 预缓存 / 同域下发，DNS 拦不住，需手机端 GKD 类工具；YouTube 贴片需 Premium / ReVanced。

### 路径 MTU

光猫上联路径 MTU 为 **1480**（不是 1500）：`ping -D -s 1472` 不通、`-s 1452` 通。属正常，PMTUD 会让 TCP 自动适配（MSS 1440），日常不受影响，**无需修改**。

---

## 9. 主路由 DHCP 口径

主路由 TP-Link XDR3020（192.168.0.1）上唯一关键页：DHCP 服务器设置。

| 字段 | 正常值（全屋翻墙 + 去广告） |
|---|---|
| 网关 | **192.168.0.2** |
| 首选 DNS | **192.168.0.10** |
| 备用 DNS | **192.168.0.2** |

改这三个字段就是全屋总开关，回退方法见 §21。改完必须让设备重连网络 / 续租 DHCP 才生效。

---

## 10. Docker 服务（跑在 PVE 宿主机上）

注意：Docker **直跑在 PVE 宿主机上**，不在任何虚拟机里。

- Docker 版本：官方 docker-ce **29.8.2**（2026-10-09 由 Debian docker.io 26.1.5 升级而来；containerd 2.3.6 / runc 1.5.1 / buildx 0.38.0 / compose 5.6.0）
- 全部容器设为自动恢复（restart policy），断电来电自动回来。

| 容器 | 用途 | 端口 / 备注 |
|---|---|---|
| adguardhome | AdGuard Home 去广告 | 53 / Web 见 §3.2，内存约 126MiB |
| uptime-kuma | Uptime Kuma 监控 | :3001，v1.23.17，约 126MiB；iPhone 告警走 Bark（Key 不入本文） |
| vaultwarden | 密码库 | :8200，约 10MiB |
| frpc | frp 客户端（内网穿透） | 约 11MiB，服务端信息不在本文 |
| socks5 | SOCKS5 代理 | 约 15MiB |
| homeassistant | Home Assistant（实际在用） | 约 470MiB，见 §12，**不可停** |
| pansou / pansou-portal | 网盘搜索相关 | 72MiB / 63MiB |

容器合计约 0.9G（2026-11-15 快照）。

另有云端监控：九个 vertexlab.tech 站点由 UptimeRobot 在云端监控，与本地 Kuma 并行。

---

## 11. Windows 虚拟机

- VM 100，192.168.0.120，Tailscale 名 `windows`（100.107.240.77）
- 分配：4 核 / 10240MB，气球下限 6144MB（2026-11-28 由 2G 抬到 6G，热生效未重启；起因是该机曾反复掉线，排查结论为主机侧 Defender 扫描时 CPU 冲高，内存不是瓶颈）
- **核显直通**：HDMI 直出物理显示器 = 原生 Windows 桌面。核显开机有重置计划任务，画面稍等约 30 秒。
- 与 s1panel 的取舍：s1panel 需独占 USB，与「USB 控制器全部直通 Windows」不可两全，当前为**固定设备直通**。
- SMB 共享 `WinFiles` ↔ `C:\Users\wangjie`，Mac 经 Tailscale 访问（见 §3.3）。
- 豆包工作 App、UU 远程设为开机自启。

---

## 12. Home Assistant

- 实际在用的是 **Docker 容器版** homeassistant（约 470MiB），**不可停**。
- 用途：经 BLE Monitor 采小米温湿度计 3 Pro（MJWSD07MMC）的温度 / 湿度 / CO₂；曾分析夜间 CO₂ 升过 2000。
- VM 102 的 HAOS 是另一套安装，仅作回滚备份，常态 stopped。

---

## 13. 机身小屏 s1panel

- 服务：宿主机本机进程（**非容器**），`http://192.168.0.10:8686`
- 程序：`/opt/acemagic-s1/`；服务文件：`/etc/systemd/system/s1panel.service`；开机自启
- 切换主题：网页 Configuration → Theme 下拉，选即自动切换（服务自动重载、物理小屏随即换）：
  - **a simple demo**（默认，3 屏轮播：CPU 环形仪表 / 数据图表 / 大日期时间）
  - **Minimal Clock**（星期 + 超大时间 + 秒 + 日期）
  - **Neon Dashboard**（青 / 橙 / 紫三环形 + 内存，深蓝背景）
- 设开机默认主题：改 `/opt/acemagic-s1/s1panel/config.json` 顶层 `"theme"` 后重启服务。
- 侧边 RGB 灯条：在 LED 设置里调 theme（模式）/ intensity（亮度）/ speed（速度）。
- 图标已改为本地加载（`s1panel/icons/`），断网也正常显示。
- 排查：PVE Shell `systemctl status s1panel`，必要时 `systemctl restart s1panel`；检查 LCD / CH340 的 USB 是否松动。

---

## 14. Tailscale 远程访问

### 14.1 外出使用

- 手机装 Tailscale 并登录 → 任何网络下用 100.x 地址访问家里 PVE / 服务。
- Mac 外出：另开本地代理客户端即可翻墙；**回家先退出本地代理**（本地 7890 与旁路由口冲突 / 互斥的旧口径，回家走全屋分流）。

### 14.2 Mac 在家里的网络口径（重要，易踩坑）

- 家里 WiFi `xiaojie_5G` 名下单独存了一份**手动**配置（按网络单独保存，外出连其他 WiFi 仍是默认 DHCP）：

```text
配置 IPv4: 手动
IP 地址:   192.168.0.103
子网掩码:  255.255.255.0
路由器:    192.168.0.2
DNS:       192.168.0.2
```

- 为什么要手动：家里 DHCP 有时会下发网关 .1（主路由直出、无翻墙），手动写死 .2 最稳。2026-11-23「忽略此网络」重连后就踩过一次，已按上表恢复并截图核对。
- 分路测试纪律：需要对照测试时只用**单 IP 临时主机路由**，不要再改默认网关。

### 14.3 路由看守

旁路由上有 `ts-route-watch.sh` 每 2 分钟跑一次（见 §17），看守 Tailscale 相关路由。

---

## 15. 机场流量防偷跑与精细分流

背景：2026-09-28 出现「半小时没主动用、机场却消耗 6.5GB」。排查结论：**不是订阅泄露，是自家设备后台流量（系统更新 / 遥测 / 云盘 / 推送）在走代理。** 以下三项已落地。

### 15.1 流量「抓现行」监控 traffic-watch

- 部署在 PVE 宿主：脚本 `/root/traffic-watch.py`，systemd 服务 `traffic-watch.service`（崩溃自动重启、开机自启）。
- 每 3 秒采样核心连接，按「设备 + 域名」统计：60 秒下载超 **20MB 记 WARN、超 60MB 记 ALERT**；每 5 分钟输出各设备流量 TOP。
- 日志：`/var/log/traffic-watch.log`
- 查状态：PVE Shell 执行 `systemctl status traffic-watch`、`tail -f /var/log/traffic-watch.log`

### 15.2 苹果 / 微软后台默认直连

OpenClash 策略组「苹果服务」「微软服务」已切 DIRECT 并持久保存。效果：系统更新、推送、云盘后台及下载 CDN 不再耗代理流量、国内更快。回退：面板把对应组点回「节点选择」（如国际版 OneDrive / 外区服务打不开时）。

### 15.3 美区 App Store 精细分流

目标：美区账号登录 / 购买 / 点「获取」走代理，安装包下载 CDN 走国内直连。写在 OpenClash 自定义规则（持久、更新订阅不丢）：

- 文件：`/etc/openclash/custom/openclash_custom_rules.list`，开关 `enable_custom_clash_rules=1`
- 备份：`openclash_custom_rules.list.bak-usapp`
- 规则（置于 `GEOSITE,apple` 之前）：

```yaml
- DOMAIN-SUFFIX,itunes.apple.com,节点选择   # 购买/元数据（含 buy.itunes）
- DOMAIN-SUFFIX,apps.apple.com,节点选择     # App Store API（含 amp-api）
- DOMAIN-SUFFIX,idmsa.apple.com,节点选择    # Apple ID 登录认证
- DOMAIN-SUFFIX,gsa.apple.com,节点选择
- DOMAIN,gsas.apple.com,节点选择
- DOMAIN-SUFFIX,appleid.apple.com,节点选择
```

下载 CDN（`*.mzstatic.com`、`*.phobos.apple.com`、`swcdn/mesu.apple.com`）不匹配上述后缀，继续命中 `GEOSITE,apple → 苹果服务(DIRECT)` 直连。实测（2026-09-28）：idmsa / buy.itunes 命中规则、出口香港节点；mzstatic 解析到金山国内 CDN、swcdn 解析到阿里云昆仑 / 联通真实 IP，均直连。回退：面板关闭「自定义规则」开关，或删这 6 条后重启 OpenClash。

### 15.4 测速强制直连

背景：iPhone 跑香港节点测速，半小时烧 1.72GB。规则（同一自定义规则文件，备份 `.bak-speedtest`，位于最终 MATCH 之前）：

```yaml
- DOMAIN-KEYWORD,speedtest,DIRECT
- DOMAIN-SUFFIX,fast.com,DIRECT
- DOMAIN-SUFFIX,ookla.com,DIRECT
- DOMAIN-SUFFIX,ookla.net,DIRECT
- DOMAIN-KEYWORD,nperf,DIRECT
- DOMAIN,speed.cloudflare.com,DIRECT
- DOMAIN-SUFFIX,speakeasy.net,DIRECT
```

实测均命中 DIRECT。限制：测速 App 若直接用 IP 连国外服务器（不走域名），关键字规则拦不住；日常测宽带手动选国内服务器最稳。

### 15.5 日常防再发

- 留意照片备份（iCloud / Google Photos）、云盘同步、系统大版本更新、Steam、4K 视频（YouTube / Netflix / Disney+ 半小时可达数 GB）。
- 机场面板开流量提醒；订阅勿外传。
- 判断口诀：**机场有大额扣费、但核心 /connections 里找不到对应内网设备的连接 → 才是订阅泄露**；能在自家设备找到来源即非泄露。

---

## 16. 台湾 VPS 绕行 + Claude 拦截网（2026-11 新增叠加）

这两项是 §23 红线的一次性**叠加例外**：不碰订阅原有规则，随时可删恢复。

### 16.1 台湾 VPS nft 层绕行

- 背景：家里直连台湾 VPS（Claude 专用出口，IP 见私密记录，本文记为 `TW_VPS_IP`）的 Reality 握手被 OpenClash 嗅探搅坏——嗅探器把握手里的伪装域名当成真实目的地改写，连接落到国内 CDN、握手失败；走主路由 .1 则一次成功。
- 修法（不在 yaml 里，在防火墙层）：文件 `/etc/openclash/custom/openclash_custom_firewall_rules.sh`，给该 IP 加两条 `nft insert ... return`，分别位于 `inet fw4` 的 `openclash` 与 `openclash_mangle` 两链**链首**，TCP+UDP 覆盖，带幂等判断。流量在进 OpenClash 内核 / 嗅探器之前整段绕过。
- 持久性：OpenClash 重启后由 init 流程自动重建在位（重启日志有 `Start Add Custom Firewall Rules`），周一 定时重启也冲不掉。验收要点：计数器有命中、直连复测 200、内核日志里不再出现该 IP 的嗅探记录。

### 16.2 Claude 拦截网

- 目的：兜底「忘开 Mac 本地 Claude 专线就直接打开 Claude」的手滑，宁可打不开、绝不漏到家里机场 IP。
- 做法：OpenClash 覆写追加三条规则置顶：`claude.ai`、`anthropic.com`、`claude.com` → **REJECT**。
- 原理：Mac 本地专线开时流量已封装去台湾 VPS（且有 §16.1 绕行），规则不触发；专线关时明文域名到旁路由被直接掐断。
- 验收两状态：专线关 → claude.ai 打不开；专线开 → 正常走台湾。

---

## 17. 自愈与定时任务

旁路由 `/etc/crontabs/root` 现有三行（2026-11-15 定格，前两行原有、第三行新增）：

```cron
*/2 * * * * /usr/bin/ts-route-watch.sh
*/2 * * * * /usr/local/bin/openclash-heal.sh
0 4 * * 1 /etc/init.d/openclash restart
```

| 任务 | 周期 | 说明 |
|---|---|---|
| `ts-route-watch.sh` | 每 2 分钟 | Tailscale 路由看守 |
| `openclash-heal.sh` | 每 2 分钟 | OpenClash 自愈：只查进程存活，**查不出假死**（进程在、DNS 在、但不转发的半死状态）。告警走 Bark，标题带 `[openclash-heal]` 前缀、正文带脚本路径 / 时间 / 异常与动作，每次写 `logread` 留痕；备份 `.bak-bark-20261115-183315` |
| OpenClash 定时重启 | **每周一 04:00** | 防长期运行假死的兜底，2026-11-15 事故后新增 |

宿主机侧另有 `traffic-watch.service`（见 §15.1）。

---

## 18. 开机 / 断电自启

- PVE 宿主开机后，Windows（VM100）、OpenWrt（VM101）自动启动（onboot=1）。
- Docker 全部容器自动恢复；s1panel、traffic-watch 开机自启。
- 断电来电后整套自动恢复，正常情况下无需任何手动操作。N100 BIOS 来电自启已开。
- 启动顺序建议：光猫、主路由先就绪 → 再开 N100（旁路由依赖上游网络）。

---

## 19. 更换机场 / 订阅

- OpenClash 运行配置：`/etc/openclash/config/vertexlab.yaml`
- 可复用模板（Mac 本地归档 `n100-deploy/openclash-template/`）：`build.py`、`deploy.sh`、`README.md`
- 换订阅 / 换机场：按模板 README 重跑 `build.py` → `deploy.sh`，自动选点逻辑无需重做。
- 回滚：用对应 `.bak-tpl-<时间戳>` 备份覆盖运行配置后 `/etc/init.d/openclash restart`。

---

## 20. 常见排查

### 20.1 设备不能翻墙

1. 确认设备网关是 `192.168.0.2`：重连 WiFi，或电脑执行 DHCP 续租。Mac 另查 §14.2 的手动配置是否还在。
2. PVE（192.168.0.10:8006）里确认 OpenWrt（VM101）处于运行状态。
3. `http://192.168.0.2` 里确认 OpenClash 已启动、节点可用。
4. 确认网线没有误插到光猫口（网关会变成 192.168.1.1）。

### 20.2 OpenClash 假死（2026-11-15 事故定性）

症状：进程在、fake-IP DNS 在答、7890 在听，但任何流量都不转发，代理测 Google / 百度均失败；而 OpenWrt 本机出网、上游、磁盘（overlay 约 23%）都正常。

处理：SSH 进 iStoreOS 执行：

```sh
/etc/init.d/openclash restart
```

重启后日志出现局域网设备经香港节点成功连接、用户实测 YouTube 可播才算恢复。

注意：旁路由 7890 开了代理认证，裸 curl 测会先 000（假死时）/ 407（正常时），**不代表通道状态，验收以真实设备为准**。自愈脚本查不出这种假死，所以才加了周一 04:00 定时重启。

### 20.3 物理显示器没有 Windows 画面

确认 HDMI 插在 N100 的 HDMI 口、信号源选对；PVE 里确认 VM100 在运行；核显重置约等 30 秒。

### 20.4 小屏不亮 / 灯条不亮

见 §13 排查。

### 20.5 Windows VM 反复掉线

先分清掉的是哪一层：N100 宿主 / 主路由 / OpenWrt 在线 ≠ VM 内 Windows 在线。2026-12 一次排查结论：宿主与网络连续在线、无内存耗尽 / panic，异常在 VM 内 CPU 冲高（Defender 扫描嫌疑）。处置口径：只读查扫描触发源，不关 Defender；内存侧已把气球下限抬到 6G（见 §11）。

---

## 21. 回退方法

全部在主路由 `http://192.168.0.1` → DHCP 服务器设置里改，保存后设备重连生效：

| 目标 | 网关 | 首选 DNS | 备用 DNS |
|---|---|---|---|
| 正常（翻墙 + 去广告） | 192.168.0.2 | 192.168.0.10 | 192.168.0.2 |
| 关代理、保留普通上网 | 留空 / 默认 | 223.5.5.5 | — |
| 只关去广告、保留翻墙 | 192.168.0.2 | 192.168.0.2 | 192.168.0.1 |
| 纯直连验证（排障用） | 192.168.0.1 | 223.5.5.5 | 119.29.29.29 |

---

## 22. 关键文件位置

### N100 / PVE 宿主

| 内容 | 位置 |
|---|---|
| 网络配置（桥含 nic0 nic1） | `/etc/network/interfaces` |
| s1panel 程序 | `/opt/acemagic-s1/` |
| s1panel 服务 | `/etc/systemd/system/s1panel.service` |
| traffic-watch 脚本 / 日志 | `/root/traffic-watch.py` / `/var/log/traffic-watch.log` |
| AdGuard 数据 | `/var/lib/docker/volumes/adguard_conf`、`adguard_work` |
| 镜像 ISO | `/var/lib/vz/template/iso/` |
| 核显 GOP ROM | `/usr/share/kvm/12-n100-q10.rom` |

### OpenWrt 旁路由

| 内容 | 位置 |
|---|---|
| OpenClash 运行配置 | `/etc/openclash/config/vertexlab.yaml` |
| 自定义规则 | `/etc/openclash/custom/openclash_custom_rules.list` |
| 自定义防火墙规则 | `/etc/openclash/custom/openclash_custom_firewall_rules.sh` |
| 定时任务 | `/etc/crontabs/root` |
| 自愈脚本 | `/usr/local/bin/openclash-heal.sh` |
| Tailscale 路由看守 | `/usr/bin/ts-route-watch.sh` |

### Mac 本地归档 `n100-deploy/`

- `openclash-template/`：配置生成器（build.py / deploy.sh / README.md）
- `openwrt-bypass/`：配置生成器、Clash 配置
- `s1panel-themes/`：两个新主题、图标、参考 config、iconify 补丁
- `s1panel-patches/`：下拉切换功能的后端 / 前端最终补丁源码
- `passthru/`：核显直通资料

---

## 23. 红线

1. **家庭网络的任何改动只能是叠加式的**：全屋翻墙分流规则和全屋去广告配置一律不动。新增规则走自定义规则 / 自定义防火墙文件，留备份、可删恢复。
2. 密码、密钥、订阅链接、Bark Key 等敏感信息**不进本文、不进本仓库**，只记非敏感架构；要找某一项只定位那一项，不整份外传。
3. HA 容器在用（采温湿度 / CO₂），不可停。
4. 涉及银行验证、身份认证类的操作不在旁路链路上折腾，另行处理。

---

## 24. 待办 / 未完成

- **OpenWrt 设为 Tailscale exit node**：让离家在外的手机只开 Tailscale 就走家里分流上网。方案先手动切换、顺手后再上 iPhone 自动化。红线同 §23：只叠加，不动全屋分流与去广告。截至本文整理时**尚未落地**。
- 家里 DHCP 为何有时下发网关 .1 待查清（当前靠 Mac 手动配置绕过，见 §14.2）。
- 内存升级（单条 32GB）为可选升级，未执行；执行前先确认 Emby 等新增服务的内存预算。

---

## 25. 变更记录摘要

| 日期 | 变更 |
|---|---|
| 2026-09-28 | 全套定版：拓扑、DHCP 口径、AdGuard 链路、traffic-watch、苹果/微软直连、美区 App Store 精细分流、测速直连规则；Mac SMB 访问 Windows VM 验证可用 |
| 2026-10-09 | Docker 由 docker.io 26.1.5 升官方 docker-ce 29.8.2 |
| 2026-11-15 | OpenClash 假死事故 → 重启恢复；新增周一 04:00 定时重启；开盖确认内存单槽；自愈脚本 Bark 告警格式修正 |
| 2026-11-22/23 | 台湾 VPS nft 绕行 + Claude 三域名 REJECT 拦截网上线，重启后复验保持生效；Mac 手动网络口径定格 .103 |
| 2026-11-28 | Windows VM 气球内存下限 2G → 6G（热改） |

---

*本文由户主的个人助理根据其家庭网络说明文档与历次已验证的变更记录整理。所有「实测」字样均指记录中有真实设备 / 公网复验结果的条目；未验证的计划只写在 §24。*
