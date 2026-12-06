# N100 软路由 / 家庭 All-in-One：从零搭建全流程手册

> 一台 N100 迷你主机（Proxmox VE 虚拟化）同时承担：Windows 桌面、全屋翻墙、全屋去广告、机身小屏、家庭服务容器。
>
> **这是一份可以照着从零复刻的教程**：上篇是通用全流程（买硬件 → 做 U 盘 → 装 PVE → 装 iStoreOS 旁路由 → 装 OpenClash → 切全屋流量 → 验收），下篇是我家这台机器的真实配置存档（IP、规则、定时任务、踩过的坑），照抄时把下篇的参数当标准答案对。
>
> **本文不记录任何密码、订阅链接、Token。** 凭据请单独在密码管理器中保管，不要提交到任何仓库。本仓库是公开教学版：内网 192.168 网段与我家真实值一致（家家都一样的私有网段，照抄即可），Tailscale 地址只保留前三段，其余配置全部真实。

---

![家庭网络拓扑图](docs/images/topology.svg)

## 先看成果：搭完之后家里是什么样

这是我家从 2025 年秋天跑到现在的真实一套，不是设想。搭完之后的效果就两句话：

- **全屋翻墙**：任何设备连上家里 WiFi 就能直接上 Google / YouTube / X，不用装 App、不用开开关、不用教家里人。电视盒子、游戏机这种装不了客户端的设备也一样。
- **全屋去广告**：所有设备的 DNS 先过一遍 AdGuard Home，网页和多数 App 的广告域名在解析阶段就被拦掉，手机、平板、电视一起干净。

实测数据（我家，成都联通千兆，2026-09-28 定版时测的）：

| 项目 | 结果 |
|---|---|
| 国内站点（百度 / 淘宝 / 抖音 / 小红书） | 0.05–0.16 秒，直连不绕路 |
| 国外站点（Google / YouTube / X） | 0.3–0.5 秒，出口香港节点 |
| 广告拦截 | doubleclick 等广告域名直接返回 0.0.0.0 |
| 成本 | 小主机二手 1150 元（带小屏款，纯功能机更便宜）+ 机场约 10 元/月（300G）+ 电费每月几块钱 |
| 维护 | 断电自恢复；OpenClash 每周自动重启一次防假死；其余时间基本不用管 |

适合照抄的人：家里两台以上设备要用网、受不了逐台装客户端、愿意花半天一次搭好。不适合的人：只有一台电脑要用——装个桌面客户端比这省事一百倍，别折腾。

一张真实运行截图，我家 N100 的小屏管理页（s1panel）——主机前那块小 LCD 显示的就是这个成都天气仪表盘，Web 后台能改主题和内容：

![我家 N100 小屏管理页真实截图](docs/images/s1panel-real.png)

## 先说清三件事（别抱错预期）

1. **不是插上就能用。** 这套东西的难点不在某一步有多难，而在环节多：装系统、建虚拟机、改网络，每一步都不复杂，但串起来第一次做要留**半天**时间（熟手约 2–3 小时）。中途断网是常态，家里有人等着用网就挑没人用网的时间动手。
2. **别人能不能照着配？能，前提是三样齐**：① 硬件同类（x86 小主机、双网口、能开虚拟化）；② 有一台能正常上网的电脑做 U 盘、查后台；③ 有一个机场订阅（分流的节点来源，本文不提供、也不教怎么买，只教怎么填进去）。
3. **可以让 AI Agent 帮你干大部分活**：把本仓库链接发给 Agent，它能照着阶段清单帮你查参数、写命令、核对结果。但有几件事 Agent 替不了，必须真人做：插拔 U 盘和网线、开机按 BIOS 热键、在路由器和系统里输密码、购买和粘贴自己的订阅、在 Tailscale 后台点批准。文末 §A 给了可以直接复制的 Agent 协作提示词和分工表。

## 全流程地图

![从零搭建路线图](docs/images/roadmap.svg)

| 阶段 | 做什么 | 谁做 | 预计耗时（首次） | 断网吗 |
|---|---|---|---|---|
| 0 | 规划 IP、抄参数表 | 人 | 15 分钟 | 否 |
| 1 | 买 / 备硬件与工具 | 人 | 采购另计 | 否 |
| 2 | 做 PVE 启动 U 盘 | 人（电脑上） | 20 分钟 | 否 |
| 3 | BIOS 设置 | 人 | 10 分钟 | 否 |
| 4 | 安装 Proxmox VE | 人 + Agent 陪跑 | 30 分钟 | 否（新机未接入） |
| 5 | PVE 装后设置、换源 | Agent 主导 | 20 分钟 | 否 |
| 6 | 建 iStoreOS 旁路由虚拟机 | Agent 主导 | 30–45 分钟 | 否 |
| 7 | 旁路由基础配置 | Agent 主导 | 15 分钟 | 否 |
| 8 | 装 OpenClash + 导订阅 + 分流规则 | 人贴订阅，余下 Agent | 30 分钟 | 否 |
| 9 | Docker + AdGuard Home 去广告 | Agent 主导 | 30 分钟 | 否 |
| 10 | 单台试点 → 主路由 DHCP 全屋切换 | 人操作路由器 | 20 分钟 | **切换瞬间断几秒，改错会全屋断网** |
| 11 | （可选）Windows 虚拟机 + 核显直通 | Agent 陪跑 | 1–2 小时 | 否 |
| 12 | （可选）Tailscale 远程 / exit node | 人点批准，余下 Agent | 30 分钟 | 否 |
| 13 | 验收 + 备份 | Agent 出清单，人实测 | 30 分钟 | 否 |

**安全节奏**：阶段 0–9 全部可以在不碰现有网络的情况下完成（新机先只接显示器和一根到主路由 LAN 口的网线）。真正影响全家人的只有阶段 10 那一下，而且随时可回退（§21）。

---
---

# 上篇：从零搭建全流程（通用教程）

## 0. 先规划：把这张表填完再动手

新手翻车十有八九是 IP 撞车或网关填错。先定网段，再装任何东西。本文全程用我家的网段当示例（`192.168.0.0/24`），你家主路由如果是别的网段（比如 `192.168.1.x`、`192.168.31.x`），把整张表等比例换掉即可，**相对关系不能变**：

| 角色 | 示例（照抄值） | 你的值 | 硬性要求 |
|---|---|---|---|
| 主路由 LAN | 192.168.0.1 | ＿＿＿ | 现有路由器，不改 |
| 光猫 | 192.168.1.1 | ＿＿＿ | 只拨号，别把设备接它 LAN 口上网 |
| PVE 宿主机管理 IP | 192.168.0.10 | ＿＿＿ | 静态、在主路由 DHCP 池之外或做保留 |
| 旁路由 iStoreOS | 192.168.0.2 | ＿＿＿ | 静态、同网段、全网唯一 |
| Windows VM（可选） | 192.168.0.120 | ＿＿＿ | DHCP 或静态均可 |
| AdGuard Home | 与 PVE 同 IP（.10） | ＿＿＿ | 跑在 PVE 宿主 Docker 上，所以共用 .10 |
| DHCP 地址池 | 主路由默认 | ＿＿＿ | 确认 .2 和 .10 没被池子随机发给别人（在主路由里给这两台做 IP 保留最稳） |

还要提前想好三个密码（PVE 的 root、iStoreOS 的 root、AdGuard 后台），各不相同、存进密码管理器。**不要用本文任何示例密码。**

## 1. 硬件准备

### 1.1 必备清单

| 物品 | 要求 | 说明 |
|---|---|---|
| x86 小主机 | **双网口起步**（四网口更舒服）、CPU 支持 VT-x（直通还要 VT-d）、内存 8GB 起步 / **16GB 推荐**、SSD 128GB 起步 / 512GB 舒服 | 本文主角：Intel N100 机型。N100 是 4 核低功耗（TDP 6W），跑旁路由 + 几个容器绰绰有余；还要兼跑 Windows 虚拟机就上 16GB |
| U 盘 | 8GB 以上，**会被清空** | 做 PVE 启动盘。有重要文件先备份 |
| 一台正常电脑 | Windows / Mac / Linux 均可 | 下载镜像、做启动盘、装好后开浏览器进后台 |
| 显示器 + 键盘 | 临时用，电视也行 | 只在装 PVE 和进 BIOS 时需要；装完拔掉，之后全靠网页后台 |
| 网线 | CAT5e 以上、**8 芯全通**（4 芯只能跑百兆） | 至少 2 根：主路由 LAN → 小主机；调试时电脑有线连接更稳 |
| 现有主路由 | 能改 DHCP 设置（网关、DNS 字段） | 运营商送的很多路由器改不了 DHCP 网关字段——**买小主机之前先登录你家路由器后台确认能改**，改不了就另买一台可设置的路由器当主路由（我家用 TP-Link XDR3020） |
| 机场订阅 | Clash 格式订阅链接 | 阶段 8 才用，自己准备，不外传 |

### 1.2 选购要点（N100 这类机器）

- 认准 **N100 / N95 / J4125** 这类低功耗平台，二手 J4125 双网口约三百多元、N100 约六百元起（社区教程口径，行情会变）；我家这台 ACEMAGIC S1 是闲鱼二手 1150 元包邮（带小屏款，贵在屏幕和外观，纯功能不需要为小屏加钱）。
- 网口数量比 CPU 更重要：**至少 2 个**。1 个网口也能做单臂旁路由（我家实际就是桥接单线跑法），但双网口容错和扩展都好得多。
- 内存看能不能换：我家这台开盖确认只有 **1 个物理内存槽**，升级只能换单条 32GB——买之前先查目标机型的拆机图，别默认能加条。
- 电费不用担心：N100 整机十几瓦，一个月几块钱，适合 24 小时开。
- 散热：被动散热机型放通风处；带风扇的注意别塞进弱电箱闷着。

### 1.3 软件下载清单（只下官方源）

| 软件 | 用途 | 官方入口 |
|---|---|---|
| Proxmox VE ISO（9.x，约 1.5GB） | 宿主机系统 | [Proxmox 官方下载页](https://www.proxmox.com/en/downloads/proxmox-virtual-environment/iso)；国内慢用 [清华 TUNA 镜像](https://mirrors.tuna.tsinghua.edu.cn/proxmox/iso/) |
| Ventoy | 做多系统启动 U 盘（推荐） | [Ventoy 官网下载页](https://www.ventoy.net/en/download.html) |
| Rufus | 备选写盘工具（Windows） | rufus.ie/downloads |
| balenaEtcher | 备选写盘工具（跨平台） | etcher.balena.io |
| iStoreOS 固件 x86_64 | 旁路由系统 | 官方固件服务器 `fw.koolcenter.com/iStoreOS/`（GitHub 仓库只有源码、没有 Releases，别在 GitHub 上白翻） |
| OpenClash | 分流插件 | [vernesong/OpenClash GitHub 仓库](https://github.com/vernesong/OpenClash/blob/master/README.md)（README 里有最新版下载与依赖清单） |
| AdGuard Home | 去广告 DNS | GitHub `AdguardTeam/AdGuardHome`，Docker 镜像 `adguard/adguardhome` |

所有镜像下载后**校验 SHA256** 再用（PVE 下载页和镜像站都给校验值），别从来历不明的网盘下系统镜像。

## 2. 接线：先接成「调试形态」

![接线示意图](docs/images/wiring.svg)

装机阶段不要一上来就接管全家网络，按这个形态接：

```text
显示器 ──HDMI──┐
键盘 ────USB───┤
U 盘 ────USB───┤  N100 小主机
主路由 LAN 口 ──网线── 网口1（nic0）
```

- 光猫、主路由、家里其他设备**一个都不要动**，现有网络照常跑。
- 小主机这时只是主路由下面一台普通设备，装坏了也不影响任何人。
- 等阶段 10 验收通过，这台机器才正式「上岗」；它不需要搬位置、不需要改接线（旁路由靠的是 DHCP 下发的网关地址，不是靠串在主干上）。

## 3. 制作 PVE 启动 U 盘

三选一，新手推荐 Ventoy（一劳永逸，换镜像只换文件）：

**方法 A：Ventoy（推荐）**
1. 电脑上打开 Ventoy 官网下载 Windows 版 zip，解压运行 `Ventoy2Disk.exe`。
2. 设备下拉选中你的 U 盘（**认准容量，别选成移动硬盘**），点「安装」，清空警告确认两次，等进度完成。
3. 把下载好的 `proxmox-ve_9.x-x.iso` **直接复制**进 U 盘的大分区，不解压、不刻录。

**方法 B：Rufus**
1. 打开 Rufus，设备选 U 盘，镜像选 PVE ISO。
2. 写入时如果问模式，选 **DD 镜像模式**（PVE 官方明确不支持 UNetbootin 这类工具，DD 最稳）。

**方法 C：balenaEtcher**
1. 打开 Etcher → Flash from file 选 ISO → Select target 选 U 盘 → Flash。它也能直接吃 `.img.gz`，后面给物理机装 iStoreOS 时同样适用。

Linux / macOS 老手也可以 `dd`：目标必须是整盘设备（如 `/dev/sdb`），写成分区会无法启动。

## 4. BIOS 设置（开机按热键进）

把 U 盘插到小主机上，开机连按启动 / BIOS 热键（常见 Del、F2、F12、F11、ESC，看品牌）。要改的就这几项：

1. **虚拟化 VT-x**：开启（Intel Virtualization Technology）。
2. **VT-d**：开启（后面核显 / 网口直通要用；没有直通需求可跳过，但顺手开了没坏处）。
3. **启动模式**：UEFI。
4. **Secure Boot**：PVE 8.1+ 安装器已支持，9.x 可保持开启；若启动不了安装器再回来关。
5. **来电自启**：`Restore AC Power Loss` 设为 `Power On`（停电恢复后全家网络自愈的关键，别漏）。
6. **启动顺序**：U 盘第一，或直接在启动菜单里选带 `UEFI: USB` 字样的那项。

装机黑屏 / 卡死时：启动菜单按 `e` 编辑，在 `linux` 行尾加 `nomodeset` 再启动。

## 5. 安装 Proxmox VE（图形向导五步）

U 盘启动后选第一项 **Install Proxmox VE (Graphical)**：

1. **EULA**：拉到底点 Agree。
2. **目标磁盘**：选小主机的 SSD（**会清空整盘**），文件系统新手选 **ext4**（ZFS 是多盘玩法，新手别碰）。
3. **地区时区**：Country 选 China，Time zone 选 Asia/Shanghai。
4. **管理员**：设 root 密码（至少 8 位，建议 12 位以上混合），**Email 必填**（填你真实邮箱，通知用）。
5. **网络（最容易错的一步，按 §0 的表填）**：
   - 管理网卡：选接主路由的那个网口（nic0）
   - Hostname：`pve`（或 `pve.home` 这类全称）
   - IP Address：`192.168.0.10/24`（你的规划值）
   - Gateway：`192.168.0.1`（主路由，**不是 .2，旁路由还没出生**）
   - DNS Server：`192.168.0.1` 或 `223.5.5.5`
6. 核对摘要 → Install。几分钟后提示成功，**拔掉 U 盘**再点 Reboot。

重启后，回到你的电脑，浏览器打开 `https://192.168.0.10:8006`：自签证书警告点「高级 → 继续」，登录选 `Linux PAM standard authentication`，用户名 `root` + 刚设的密码。看到节点界面 = 宿主机装成。

## 6. PVE 装后必做（换源、更新、习惯设置）

1. **关企业源、换无订阅源**：没买订阅时默认企业源更新会报 401。PVE 9 基于 Debian 13，仓库是 **deb822 格式**（`/etc/apt/sources.list.d/*.sources`），不是老教程的单行 `sources.list`——照老教程改会改错文件。把企业源注释 / 删除，Debian 与 PVE 源换成清华或中科大镜像的 no-subscription 源，然后在网页端「节点 → 更新」里刷新并升级一次。具体源地址以镜像站当天的 PVE 帮助页为准（这类地址偶尔会变，让 Agent 现查现填，别抄死字符串）。
2. **存储确认**：默认 `local-lvm` 存虚拟机磁盘、`local` 存 ISO / 镜像文件，后面导 iStoreOS 固件就放 `local` 对应的目录（`/var/lib/vz/template/iso/`）。
3. **时间**：确认节点时间与时区正确（Asia/Shanghai），NTP 已启用——时间不对，后面所有证书和订阅更新都会莫名其妙失败。
4. **记住一个纪律**：PVE 宿主机只管虚拟化，**别在宿主机上装乱七八糟的业务软件**；业务要么进虚拟机、要么进 Docker（§11）。宿主越干净，全家网络越稳。

## 7. 安装 iStoreOS 旁路由虚拟机（核心阶段）

### 7.1 下对固件包

iStoreOS 官方固件服务器 `fw.koolcenter.com/iStoreOS/` 下 x86 只看两个目录：

| 目录 | 包 | 用哪种 |
|---|---|---|
| `x86_64/` | `istoreos-25.12.5-*-x86-64-squashfs-combined.img.gz` | **PVE + SeaBIOS 用这个（本文路线）** |
| `x86_64_efi/` | `...-combined-efi.img.gz` | 虚拟机用 OVMF/UEFI 引导时才用 |

版本号以服务器当天最新稳定为准（本文写作时为 25.12.5 系列，与我家在跑的一致）。下错引导包是最常见的第一坑。

### 7.2 在 PVE 里建虚拟机（网页建机 + 命令导入磁盘）

先在 PVE 网页端建一台空虚拟机：

- 点「创建虚拟机」，VM ID 用 `101`（我家口径），名称 `istoreos`
- 操作系统：不使用任何介质（Do not use any media）
- BIOS：SeaBIOS（与 combined 非 efi 包对应）
- 磁盘：**删掉向导默认给的空硬盘**（等下导入固件盘，别留着误启动）
- CPU：2 核；内存：**1024–2048MB**（我家只给了 768MB，能跑但长期运行出过假死，新装直接给 1–2GB，见下篇 §17 的事故记录）
- 网络：网卡桥接到 `vmbr0`（即 nic0 所在的默认桥），模型 VirtIO
- 建完先别启动

再进 PVE 的 Shell（网页左侧节点 → Shell），把固件传上来导入（文件名换成你下载的实际版本）：

```bash
cd /var/lib/vz/template/iso/
# 固件可以先在电脑上下载好、通过 PVE 网页「local 存储 → ISO 镜像 → 上传」传上来，
# 或在 Shell 里 wget 官方固件服务器的直链，二选一即可
gunzip istoreos-25.12.5-*-x86-64-squashfs-combined.img.gz
qm importdisk 101 istoreos-25.12.5-*-x86-64-squashfs-combined.img local-lvm
qm set 101 --scsi0 local-lvm:vm-101-disk-0
qm set 101 --serial0 socket
qm set 101 --boot order=scsi0
qm set 101 --onboot 1
```

回到网页端打开 VM 101 的「硬件」，确认那块导入的磁盘已挂上（显示为 scsi0），磁盘太小的话在这里「调整大小」扩到 2–4GB 更宽裕。然后点「启动」，打开「控制台」。

### 7.3 首次配置：改 IP、网关、密码

iStoreOS 默认地址一般是 `192.168.100.1`、默认账号 `root` / `password`（以你下载版本的说明为准）。控制台里有两种改法，任选其一：

**方法 A：quickstart 向导**——控制台登录后输 `quickstart`，按菜单改 LAN 地址。

**方法 B：uci 命令（可脚本化，Agent 友好）**：

```bash
uci set network.lan.ipaddr='192.168.0.2'
uci set network.lan.netmask='255.255.255.0'
uci set network.lan.gateway='192.168.0.1'
uci set network.lan.dns='192.168.0.1'
uci commit network
/etc/init.d/network restart
```

改完 IP 后旧地址立刻失效，用新地址 `http://192.168.0.2` 在电脑浏览器打开后台。**第一件事改 root 密码**（系统 → 管理权），别让默认密码在局域网裸奔。

### 7.4 旁路由三件套（漏一件都不通）

1. **关 DHCP**：网络 → 接口 → LAN → DHCP 服务器 → 勾「忽略此接口」。全网只能有主路由一家发 DHCP，旁路由开了必乱套。
2. **网关和 DNS 指主路由**：就是 7.3 里 gateway / dns 两行。漏填的表现是「后台能进、但系统时间同步不了、软件源全红、插件装不上」。
3. **防火墙 LAN 区域开 IP 动态伪装（Masquerading）**：网络 → 防火墙 → 区域 → lan 勾上。单臂旁路由回程流量靠它找路，漏了会时通时断。（我家这台 iStoreOS 的旁路兼容模式即对应这层，装好后在 §10 试点时验证。）

到此旁路由本体完成，但还没接管任何流量——现在只是局域网里多了一台设备。

## 8. 安装 OpenClash 并导入订阅

### 8.1 先看有没有自带

iStoreOS 的 iStore 商店里通常能直接搜到 / 自带 OpenClash。登录后台看左侧「服务」菜单里有没有 OpenClash：有就跳过安装；没有按下面装。

### 8.2 手动安装（按官方 README 当天口径）

1. 去 [OpenClash GitHub 仓库](https://github.com/vernesong/OpenClash/blob/master/README.md) 的 Releases 下载与你包管理器对应的包：老固件 opkg 系选 `luci-app-openclash_*.ipk`，新固件 apk 系选 `*.apk`。**只从 GitHub 官方 Releases 拿包，不要网盘 / 论坛附件。**
2. 先装依赖再装插件。依赖清单按防火墙分两套（fw3/iptables 与 fw4/nftables），且版本间偶有变化——**以 README 当天的清单为准**，其中最关键的是 `dnsmasq-full`（靠它做 DNS 处理，安装顺序有讲究：先备好它的包再替换精简版 dnsmasq，别把路由器解析先搞死）。图形装法：LuCI「系统 → 软件包」更新列表后逐个装依赖，最后「上传软件包」传 OpenClash 本体；命令行装法 README 里有整段现成命令，Agent 照抄执行即可。
3. 装内核：进「服务 → OpenClash → 插件设置 → 版本更新」，先核对页面显示的**处理器架构**（x86 软路由选 amd64），选对应编译版本下载 Mihomo 内核。**选错架构是新手启动失败的头号原因。**
4. 内存 / 闪存提醒：内核加 Geo 数据库要占几十 MB，路由器内存建议 256MB 以上——虚拟机形态下这条自动满足（§7 给了 1–2GB）。

### 8.3 导入订阅（这一步只能真人提供订阅）

1. 在机场面板复制 **Clash 格式**订阅链接（不要选 V2Ray / SSR 格式，那种要走在线转换）。
2. OpenClash →「配置订阅」→ 添加：配置文件名随便起（建议机场名），订阅地址完整粘贴，User-Agent 保持默认 Clash，「在线订阅转换」**不要勾**。
3. 保存 → 回列表点「更新配置」→ 等它拉下配置 → 在「运行状态」页启动 OpenClash。
4. 打开面板 `http://192.168.0.2:9090` 能看到节点列表和连接 = 内核活了。

### 8.4 分流规则与策略组（照我家口径配）

订阅自带的规则能用，但要达到「国内直连不绕路、后台流量不偷跑」的体感，按下篇 §6 / §15 再调这几处（都在 OpenClash 面板和自定义规则里，可逆）：

- 主选择器默认指向「自动选择」（url-test，每 5 分钟测速选最快）
- 规则末尾顺序保证：`GEOSITE,cn → DIRECT`、`GEOIP,CN → DIRECT`、`MATCH → 代理`
- 「苹果服务」「微软服务」策略组切 DIRECT（系统更新 / 推送不耗代理流量）
- 测速域名强制 DIRECT（防测速一次烧掉几百 MB 流量）
- 自定义规则写在 `openclash_custom_rules.list` 里，更新订阅不丢

细节和完整规则清单见下篇，这里不重复。

## 9. （进阶）Docker + AdGuard Home 去广告

![DNS 去广告与分流链路图](docs/images/dns-flow.svg)

分流跑通之后再做这步，顺序别反。

1. **装 Docker**：我家是直接在 PVE 宿主机上装官方 docker-ce（宿主是 Debian 系，按 Docker 官方文档的 Debian 安装流程走，装完 `docker --version` 验证）。洁癖用户也可以另开一台 Debian 虚拟机跑 Docker，代价是多一层维护；两种都行，本文按我家口径写。
2. **跑 AdGuard Home**（compose 示例，版本建议锁定具体 tag 而非 latest）：

```yaml
services:
  adguardhome:
    image: adguard/adguardhome:latest
    container_name: adguardhome
    restart: unless-stopped
    network_mode: host
    volumes:
      - ./work:/opt/adguardhome/work
      - ./conf:/opt/adguardhome/conf
```

```bash
docker compose up -d
```

用 host 网络是为了让 AdGuard 看到每个设备的真实 IP（桥接模式下全挤成一个网关 IP，按设备看统计就废了），且 53 端口直接落在宿主机上。注意宿主机若有别的服务占了 53 端口要先腾出来。

3. **首次向导**：打开 `http://192.168.0.10:3000` 走完向导，管理口改成你习惯的端口，DNS 端口保持 53。
4. **关键设置**（原理见下篇 §8）：
   - 上游 DNS **只填 OpenClash**：`192.168.0.2:7874`
   - 把 fake-ip 网段 `198.18.0.0/15` 加入「允许的客户端 / 私有网络」相关设置，否则国外域名会被当 DNS 重绑定攻击丢弃
   - DNSSEC 关
   - 过滤规则订阅选一份主流广告列表即可，别贪多（列表越多误杀和延迟越高）
5. **单机先验**：把你电脑的 DNS 手动改成 `192.168.0.10`，测三件事（下篇 §8 有我家实测口径）：广告域名解析返回 0.0.0.0、国外域名返回 fake-ip 且能打开、国内域名返回真实 IP 且秒开。三件全过再进 §10。

## 10. 全屋切换：先试点一台，再改 DHCP（全程最关键的一步）

**先试点**：拿你自己的手机或电脑，把网关和 DNS 手动改成旁路由口径（网关 `192.168.0.2`、DNS `192.168.0.10`），用半天：国内 App 秒开、国外站点能开、广告明显变少、没有任何 App 转圈。试点不过就回下篇 §20 排查，**不要带着问题全屋切换**。

**再全切**：登录主路由后台 → DHCP 服务器设置，改三个字段（我家口径）：

| 字段 | 改成 |
|---|---|
| 网关 | 192.168.0.2 |
| 首选 DNS | 192.168.0.10 |
| 备用 DNS | 192.168.0.2 |

保存后让家里设备逐个重连 WiFi / 续租 DHCP。全屋生效的标志：任何一台设备不装任何软件就能上国外站点，查它的网关是 .2。

**出事别慌**：改完若全屋断网，把这三个字段改回原样（网关留空 / 默认、DNS `223.5.5.5`）保存、重连，立刻恢复成普通网络——这就是旁路由模式最大的好处：**总开关在主路由上，随时可退**。完整回退表见下篇 §21。

## 11. （可选）Windows 虚拟机 + 核显直通

想让小主机顺带当一台 Windows 电脑（接显示器用）再做这章，纯软路由不需要。

1. PVE 网页建 VM：Windows ISO + VirtIO 驱动 ISO 双挂载，CPU host 模式、内存按需（我家 10GB 上限），磁盘 SCSI + VirtIO。
2. 装系统时在选盘界面加载 VirtIO 存储驱动，装完第一时间装全套 VirtIO 驱动和 Guest Agent。
3. 核显直通是进阶玩法（IOMMU 分组、vfio、ROM 文件、重置问题），坑多且与机型强相关，照专题教程做：可参考 [PVE 安装与核显直通教程（PVE 9.2 实测）](https://www.lenshld.top/archives/pve-install-igpu-passthrough-guide) 和 [N100 PVE All-in-One 完整教程](https://blog.luopojunzi.com/p/PVE/) 里直通章节，我家这台的具体参数见下篇 §11。
4. 提醒：核显 / USB 直通会和宿主的其他功能抢资源（我家小屏 s1panel 就因此只能走固定设备直通），先想清取舍。

## 12. （可选）Tailscale：外出回家 + exit node

1. 在 PVE 宿主机（或旁路由）上装 Tailscale 并登录你的账号，各设备装客户端登录同一账号，就能用 100.x 地址在外访问家里后台（我家地址表见下篇 §3.3）。
2. **exit node（我家待办、尚未落地，先写清做法）**：把旁路由这台 OpenWrt 设为 exit node 后，手机在外只开 Tailscale 就能借家里宽带出口上网、并吃到家里的分流规则。大致步骤：在 OpenWrt 上安装 Tailscale 套件 → 给 `tailscale0` 建专用防火墙 zone（开 masquerading 与 MSS clamping）→ 按角色加 forwarding（去 lan 做 subnet router、去 wan 做 exit node）→ 在路由器上宣告 exit node / 局域网网段 → 去 Tailscale 管理后台**人工批准**该节点的 exit node 与网段路由。注意 OpenWrt 25.12 起包管理从 opkg 换成 apk，命令以你固件版本的官方 wiki 当天口径为准。
3. 红线：这一步只做叠加，不动 §10 的 DHCP 口径和分流规则；批准动作只能真人在后台点。

## 13. 验收清单（全过才算完工）

| # | 验收项 | 方法 | 期望 |
|---|---|---|---|
| 1 | PVE 后台 | 浏览器开 `https://192.168.0.10:8006` | 能登录，两台 VM 都是 running |
| 2 | 旁路由后台 | 开 `http://192.168.0.2` | 能登录，OpenClash 运行中 |
| 3 | 国内直连 | 开百度 / 淘宝，看 OpenClash 连接列表 | 命中 DIRECT，延迟低 |
| 4 | 国外代理 | 开 Google / YouTube | 能播，出口为机场节点地区 |
| 5 | IP 属地 | 小红书等看 IP 属地 | 显示国内（GEOIP,CN 直连生效） |
| 6 | 去广告 | 开 AdGuard 查询日志，访问广告域名 | 返回 0.0.0.0，日志有拦截记录 |
| 7 | 全屋生效 | 拿一台从没设置过的设备连 WiFi | 不装软件即可翻墙，网关为 .2 |
| 8 | 断电自愈 | 拔小主机电源再插回（挑没人用网时） | 整套自动恢复，无需手动 |
| 9 | 回退演练 | 按 §21 把 DHCP 改回再改回来 | 普通上网与全屋模式都能切 |
| 10 | 远程（可选） | 手机关 WiFi 用流量开 Tailscale | 能打开家里后台 |

## 13.5 你会看到的界面（截图对照说明）

先看两张真实的登录页长什么样（我家机器现拍，登录页不含任何私密数据）：

![PVE 登录页](docs/images/pve-login.png)

![AdGuard Home 登录页](docs/images/adguard-login.png)

对着这张表看你屏幕上的界面，能判断每一步对不对：

| 阶段 | 界面 | 长什么样算对 |
|---|---|---|
| 4 装 PVE | 浏览器 `https://<PVE-IP>:8006` 自签证书警告页 | 点「高级 → 继续」后出现 Proxmox 登录框，Realm 选 Linux PAM |
| 5 换源 | PVE 节点 →「更新」页 | 刷新后不报 401、能列出可升级包 |
| 7 建旁路由 | PVE 控制台黑底白字滚动完 | 出现 iStoreOS 登录提示；浏览器打开新 IP 出现 LuCI 后台（左侧有「服务」菜单） |
| 7.4 三件套 | LuCI「网络 → 接口 → LAN」页 | DHCP 区域显示已忽略此接口；静态地址页网关 / DNS 都填了主路由 |
| 8 OpenClash | 「服务 → OpenClash → 运行状态」页 | 主程序与守护程序都显示运行中；`http://<旁路由-IP>:9090` 面板能看到节点和实时连接 |
| 9 AdGuard | 首次打开 `:3000` 是向导页 | 向导走完转到正式后台，「查询日志」开始滚动出现家里设备的解析记录 |
| 10 全切 | 主路由 DHCP 设置页 | 网关 / 首选 DNS / 备用 DNS 三个字段与 §10 表格一致；保存后随机抽一台设备查网关为 .2 |
| 12 Tailscale | Tailscale 管理后台 Machines 页 | 旁路由节点出现，exit node / 网段路由的开关呈已批准状态 |

## 14. 备份（装完当天就做）

- PVE 网页端给 VM 101（旁路由）和 VM 100 各做一次备份，存到另一块盘 / 电脑上。
- 导出并存好这几个文件：OpenClash 运行配置与自定义规则、AdGuard 的 `conf` 目录、主路由 DHCP 原始设置截图。
- 把你最终版的 §0 参数表填好存进本仓库——下次重装时它就是你的标准答案。

---
---

# §A 让 AI Agent 帮你装：分工与提示词

## 分工表

| Agent 能独立做 | 必须真人做 |
|---|---|
| 查当天最新版固件 / 插件的官方下载地址与依赖清单 | 插拔 U 盘、网线；开机按 BIOS 热键 |
| 在 PVE Shell / SSH 里执行建机、导入磁盘、改 uci 配置 | 在任何登录框里输密码（Agent 不经手密码） |
| 写 OpenClash 自定义规则、Docker compose、定时任务 | 提供你自己的机场订阅链接 |
| 按 §13 验收清单逐项核对后台状态、读日志定位故障 | 在 Tailscale 后台点「批准」exit node / 网段 |
| 改配置前先备份、改完做重启复验 | 阶段 10 在主路由后台点保存（或你口述、Agent 远程操作时你盯着确认） |

## 提示词模板（复制、填空、发给你的 Agent）

```text
任务：照着这份手册帮我从零搭一台 N100 软路由：
https://github.com/wangjiespark316/n100-homelab-router
先通读上篇全流程和下篇实例参数，再开始动手。

我的参数：
- 主路由网关：192.168.0.1（网段 192.168.0.0/24）
- PVE 管理 IP：192.168.0.10，旁路由 IP：192.168.0.2
- 小主机型号 / 网口数：＜填＞；内存 / 硬盘：＜填＞
- 我现在所处阶段：＜阶段编号，没开始就写 0＞

纪律：
1. 一次只推进一个阶段，做完停下来按手册的验收项核对，报我结果，等我确认再继续。
2. 任何改动前先备份原配置；所有改动只做叠加，不动我现有的全屋网络，直到阶段 10 我明确说可以切换。
3. 密码、订阅链接我只在设备页面上自己输 / 贴，你不要让我发到聊天里，也不要把它们写进任何文件。
4. 每个命令先告诉我它在哪台设备上执行（电脑 / PVE Shell / 路由器 SSH），再让我贴回输出或你远程执行。
5. 报错就停在当步，把原文和你的判断给我，不要自己换方案连续试。
```

## 参考来源（本文整合过的公开教程）

- [PVE 安装与核显直通配置教程（2026，PVE 9.2 实测）](https://www.lenshld.top/archives/pve-install-igpu-passthrough-guide)：PVE 9.2 下载校验、U 盘制作（Rufus DD / dd）、BIOS、换 deb822 源
- [物理机安装 PVE 9.1 图文攻略（Ventoy 路线）](https://www.997wan.com/install-pve9-1-physical-machine/)：Ventoy 做盘、安装向导五步
- [iStoreOS 安装教程：PVE / ESXi / X86 三种安装方式（25.12.5）](https://www.997wan.com/istoreos-install-pve-esxi-x86/)：固件目录选择、PVE 导入与扩容、uci 改 IP
- [PVE 部署 iStoreOS 完整教程（博客园）](https://www.cnblogs.com/D-Simin/p/19896774)：qm importdisk 建机命令序列
- [Proxmox VE All-in-One 搭建教程（N100 实测）](https://blog.luopojunzi.com/p/PVE/)：N100 上 PVE + iStoreOS 全套、直通与 SR-IOV
- [OpenClash 官方 README](https://github.com/vernesong/OpenClash/blob/master/README.md)：插件安装、依赖清单（fw3 / fw4 两套）、内核下载
- AdGuard Home 官方仓库 `AdguardTeam/AdGuardHome` 与其 Docker 镜像页：compose 写法、首次向导、53 端口占用处理

> 教程类链接会随版本变化，动手前让 Agent 先打开核对当天版本再执行；与本文冲突时，以官方文档和你固件版本的说明为准。

---
---

# 下篇：我家这台的真实配置存档（2026-09-28 定版，增补至 2026-12-06）

> 以下是原手册全文。上篇教程里的「照抄值」全部出自这里；两边对不上时，以下篇为准。

> 一台 N100 迷你主机（Proxmox VE 虚拟化）同时承担：Windows 桌面、全屋翻墙、全屋去广告、机身小屏、家庭服务容器。
>
> **本文只记录架构、拓扑、配置口径和排查方法。不记录任何密码、订阅链接、Token、Bark Key。** 这是公开教学版：内网 192.168 网段与真实值一致，Tailscale 地址做了尾段遮挡。
>
> 整理基线：2026-09-28 合并版《家庭网络 All-in-One 说明》；增补至 2026-12-06 的已验证变更。
> 公开教学版说明：内网地址（192.168.0.x）是家家都一样的私有网段、与我家真实值一致，放心照抄；Tailscale 地址只保留前三段；密码、订阅、Token 一概不写。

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
   │  │  Tailscale 100.94.52.x                      │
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

外出经 Tailscale 访问时，把 `192.168.0.10` 换成 PVE 的 Tailscale IP `100.94.52.x` 即可。

### 3.3 Tailscale Tailnet

账号为户主的 Google 账号（具体邮箱不在本文展开）。

| 节点 | Tailscale IP | 说明 |
|---|---|---|
| pve（N100） | 100.94.52.x | PVE 宿主 |
| xiaojie（Mac） | 100.103.83.x | Mac → pve 为 P2P 直连，延迟约 3–4ms（2026-09-28 实测） |
| iphone182（iPhone） | 100.125.61.x | |
| windows（VM 100） | 100.107.240.x | 已开 SMB 共享 `WinFiles`（对应 `C:\Users\wangjie`），Mac Finder 用 `smb://100.107.240.x/WinFiles` 访问（2026-09-28 验证可用） |

另：另有一台自建 DERP 中继部署在云服务器上，目前**暂停**状态（公开版略去域名）。

---

## 4. Proxmox VE 宿主机

- 版本：**Proxmox VE 9.2.2**，节点名 `pve`
- 管理地址：192.168.0.10:8006，Tailscale 100.94.52.x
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

- VM 100，192.168.0.120，Tailscale 名 `windows`（100.107.240.x）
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

```mermaid
flowchart TD
    A[设备上不了网 / 不能翻墙] --> B{网关是 192.168.0.2 吗}
    B -- 不是 --> C[重连 WiFi / DHCP 续租<br/>Mac 查手动配置是否还在]
    B -- 是 --> D{PVE 里 VM101 在运行吗}
    D -- 不在 --> E[启动 VM101<br/>查 PVE 宿主状态]
    D -- 在 --> F{OpenClash 在运行吗}
    F -- 不在 --> G[启动 / 重启 OpenClash<br/>查节点是否可用]
    F -- 在 --> H{网线插在光猫口吗}
    H -- 是 --> I[改插主路由 LAN 口]
    H -- 不是 --> J[按 20.2 假死流程<br/>重启 OpenClash 验收]
```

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
