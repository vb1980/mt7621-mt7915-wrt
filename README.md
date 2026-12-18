# MT7621 + MT7915 (AX1800) 硬件配置与刷机指南

[![Platform](https://img.shields.io/badge/SoC-MT7621AT-blue.svg)](#)
[![Wi-Fi](https://img.shields.io/badge/Wi--Fi%206-MT7915%20(AX1800)-green.svg)](#)
[![Firmware](https://img.shields.io/badge/Firmware-OpenWrt%20%2F%20Padavan%20%2F%20SDK-orange.svg)](#)

本仓库整理了常见 **MT7621 + MT7915** 方案的 Wi-Fi 6 路由器硬件规格汇总，并预留了各机型的刷机教程区块，方便在 GitHub `README.md` 中直接查阅与维护。

---

## 硬件总览对比表

| 机型 | SoC 主控 | 无线方案 (Wi-Fi 6) | 内存 (RAM) | 闪存 (ROM) | 有线接口 | 刷机教程 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **JCG Q20/JCG Q10Pro** | MT7621 | MT7975DN+MT7905DAN | 256MB | 128MB (NAND) | 1 WAN + 2 LAN (千兆) | [查看教程](#jcg-q20jcg-q10pro-刷机教程) |
| **SIM AX1800T** | MT7621 | MT7975DN+MT7905DAN | 256MB | 128MB (NAND) | 1 WAN + 3 LAN (千兆) | [查看教程](#sim-ax1800t-刷机教程) |
| **Haier HAR-20S2U1** | MT7621 | MT7975DN+MT7905DAN | 256MB | 128MB (NAND) | 1 WAN + 3 LAN (千兆) | [查看教程](#haier-har-20s2u1-刷机教程) |
| **康佳 KOMI-A8** | MT7621 | MT7975DN+MT7905DAN | 256MB | 128MB (NAND) | 1 WAN + 3 LAN (千兆) | [查看教程](#康佳-komi-a8-刷机教程) |
| **迈普 MP-AX18** | MT7621 | MT7975DN+MT7905DAN | 256MB | 128MB (NAND) | 1 WAN + 3 LAN (千兆) | [查看教程](#迈普-mp-ax18-刷机教程) |
| **中天科技 RX6000** | MT7621 | MT7975DN+MT7905DAN | 256MB | 128MB (NAND) | 1 WAN + 3 LAN (千兆) | [查看教程](#中天科技-rx6000-刷机教程) |
| **360 T6GS / T6M / T6U** | MT7621 | MT7975DN+MT7905DAN | 256MB | 128MB (NAND) | 1 WAN + 3 LAN (千兆) | [查看教程](#360-t6gst6mt6u-刷机教程) |
| **富春江 G-AX1800（白色版）** | MT7621 | MT7975DN+MT7905DAN | 256MB | 128MB (NAND) | 1 WAN + 3 LAN (千兆) | [查看教程](#富春江-g-ax1800白色版-刷机教程) |
| **富春江 G-AX1800（黑色版）** | MT7621 | MT7975DN+MT7905DAN | 256MB | 128MB (NAND) | 1 WAN + 3 LAN (千兆) | [查看教程](#富春江-g-ax1800黑色版-刷机教程) |
| **皓邦迪 HBD-WRL18M4GD** | MT7621 | MT7975DN+MT7905DAN | 256MB | 128MB (NAND) | 1 WAN + 3 LAN (千兆) | [查看教程](#皓邦迪-hbd-wrl18m4gd-刷机教程) |
| **C-Life XG1**（中国移动 IoT 边缘路由） | MT7621 | MT7975DN+MT7905DAN | 256MB | 128MB / 256MB (NAND) | 1 WAN + 2 LAN (千兆) + USB | [查看教程](#c-life-xg1-刷机教程) |

> **说明**：以上硬件规格按当前仓库维护口径统一填写；若不同批次或子型号存在闪存类型、网口数量或射频差异，建议以实机 `dts` / `dmesg` 或拆机照片为准。

---

## 机型硬件详情

### 1. JCG Q20/JCG Q10Pro
- **平台定位**：经典的 MT7621 + MT7915 双频并发 Wi-Fi 6 机型。
- **已知规格**：MT7621 主控、MT7975DN+MT7905DAN、256MB 内存、128MB NAND 闪存、1 WAN + 2 LAN 千兆口。
- **维护提示**：刷机前注意区分原厂固件与已改分区（如部分魔改分区），避免直接盲刷不匹配的 Bootloader。

### 2. SIM AX1800T
- **平台定位**：MT7621 平台衍生机型，社区中常与同系运营商版本对比。
- **已知规格**：MT7621 主控、MT7975DN+MT7905DAN、256MB 内存、128MB NAND 闪存、1 WAN + 3 LAN 千兆口。
- **维护提示**：若涉及双系统/多启动变量（如 `firmware_select`），刷机前后务必记录环境变量与关键 MTD 分区。

### 3. Haier HAR-20S2U1
- **平台定位**：海尔 MT7621 机型，散热结构相对宽裕，社区有 OpenWrt 适配与备份恢复经验。
- **已知规格**：MT7621 主控、MT7975DN+MT7905DAN、256MB 内存、128MB NAND 闪存、1 WAN + 3 LAN 千兆口。
- **维护提示**：建议先完整导出原厂分区镜像（如救砖用备份），再进行底包或系统升级。

### 4. 康佳 KOMI-A8
- **平台定位**：同系 MT7621 + Wi-Fi 6 机型。
- **已知规格**：MT7621 主控、MT7975DN+MT7905DAN、256MB 内存、128MB NAND 闪存、1 WAN + 3 LAN 千兆口。
- **维护提示**：刷机前先确认分区布局与原厂备份方式，避免跨批次盲刷。

### 5. 迈普 MP-AX18
- **平台定位**：同系 MT7621 + Wi-Fi 6 机型，常见于企业/政企或集采衍生型号。
- **已知规格**：MT7621 主控、MT7975DN+MT7905DAN、256MB 内存、128MB NAND 闪存、1 WAN + 3 LAN 千兆口。
- **维护提示**：若原厂固件带校验或锁定控制台，优先记录 TTL 脚位与备份镜像。

### 6. 中天科技 RX6000
- **平台定位**：按当前仓库口径归入本表维护的 MT7621 + Wi-Fi 6 机型。
- **已知规格**：MT7621 主控、MT7975DN+MT7905DAN、256MB 内存、128MB NAND 闪存、1 WAN + 3 LAN 千兆口。
- **维护提示**：刷机前务必核对实际分区表与 Bootloader 兼容性。

### 7. 360 T6GS / T6M / T6U
- **平台定位**：同系 MT7621 + Wi-Fi 6 系列，同一系列下不同子型号仍需核对批次细节。
- **已知规格**：MT7621 主控、MT7975DN+MT7905DAN、256MB 内存、128MB NAND 闪存、1 WAN + 3 LAN 千兆口。
- **维护提示**：刷机前务必核对子型号后缀与对应固件包，防止混刷变砖。

### 8. 富春江 G-AX1800（白色版）
- **平台定位**：同系 MT7621 + Wi-Fi 6 机型，白色外壳，社区适配资料最完整的版本。
- **已知规格**：MT7621 主控、MT7975DN+MT7905DAN、256MB 内存、128MB NAND 闪存、1 WAN + 3 LAN 千兆口。
- **闪存类型**：NAND（标准 NAND，非 NMBM）。
- **Bootloader**：可刷入 pb-boot，TTL 可正常中断，刷机路径成熟。
- **维护提示**：网口顺序与黑色版/其他衍生版可能不同，刷前请以实机 `dts` 与 `dmesg` 核对；建议单独留存白色版原厂分区备份。

### 9. 富春江 G-AX1800（黑色版）
- **平台定位**：同系 MT7621 + Wi-Fi 6 机型，黑色外壳，硬件做工略有差异（天线为 IPEX 座子，TTL 排针已预焊）。
- **已知规格**：MT7621 主控、MT7975DN+MT7905DAN、256MB 内存、128MB NAND 闪存、1 WAN + 3 LAN 千兆口。
- **闪存类型**：NAND（部分批次存在 NAND-NMBM 差异，需实机确认）。
- **Bootloader**：TTL 有输出但**通常无法中断/输入**，不能靠按键进 U-Boot；但启动过程中会从 TFTP 拉取 `factory.bin`，可借此免拆刷入 pb-boot。
- **维护提示**：黑色版**不能套用白色版的 TTL 中断方案**，两者刷机路径不同，务必分开操作；刷前完整导出校准/ART 分区。

### 10. 皓邦迪 HBD-WRL18M4GD
- **平台定位**：同系 MT7621 + Wi-Fi 6 机型。
- **已知规格**：MT7621 主控、MT7975DN+MT7905DAN、256MB 内存、128MB NAND 闪存、1 WAN + 3 LAN 千兆口。
- **维护提示**：刷机前先核对原厂后台升级校验与分区表，并完整导出校准/ART 分区备份。

### 11. C-Life XG1（中国移动 IoT 边缘路由器）
- **平台定位**：中国移动 C-Life 出品的 Wi-Fi 6 IoT 边缘网关/路由器，外形似「面包」，主板覆有硕大散热片（兼作屏蔽罩），内置小喇叭、Zigbee 与蓝牙芯片，定位智能家居网关。
- **已知规格**：MT7621 主控、MT7975DN+MT7905DAN（AX1800）、256MB DDR3 内存、128MB / 256MB NAND 闪存（存在两种闪存批次，需实机确认）、1 WAN + 2 LAN 千兆口、板载 USB（可插 4G/5G 上网卡）。
- **特色能力**：Zigbee + 蓝牙双协议网关，支持 Mesh 组网；原厂固件基于 OpenWrt 二次开发并保留 LuCI 界面（登录后台改网页后缀即可访问），可直接开启 SSH。
- **Bootloader**：社区验证走小米 R3G 的 breed；但 ImmortalWrt / 新版 OpenWrt 因启动地址差异，R3G breed 默认无法直接引导，需在 breed 中把 `autoboot.command` 设为 `boot flash 0x180000`，或改刷定制 U-Boot。
- **维护提示**：LanWan 口序社区口径为 `llllw`，刷前以实机 `dts` / `dmesg` 核对；务必先完整备份 `Factory`/`ART` 与全片 NAND 再动手。

---


## 刷机教程

> ⚠️ **风险提示**：刷机存在变砖、丢失校准数据（ART/Factory 分区）或保修失效风险。操作前请务必断电保护、核对 MD5，并完整备份原厂分区。

### 通用刷机范式（MT7621 + MT7915 全系适用）

这类机型基本都遵循同一条链路，各机型差异只在**入口方式**和 **Bootloader 触发方式**：

```text
原厂后台升级过渡固件（Padavan / OpenWrt）
  -> 开启 Telnet / SSH
  -> 上传 pb-boot.img 到 /tmp
  -> mtd write 写入 Bootloader 分区
  -> 按住 RESET 上电进入 pb-boot / breed Web 页
  -> 刷入最终固件（OpenWrt / ImmortalWrt / 老毛子）
```

关键命令统一为（分区名以 `cat /proc/mtd` 实际输出为准）：

```sh
cd /tmp
# 若写入报只读，先解锁 MTD
insmod mtd-rw i_want_a_brick=1
mtd write /tmp/pb-boot.img Bootloader
# 部分固件分区名为 u-boot
```

### 通用注意事项

- **TTL 电平**：务必使用 3.3V USB-TTL（如 CH340），5V 可能损坏串口。
- **上电顺序**：MT7621 平台普遍存在「先给路由器上电、后插 USB-TTL」的要求，顺序错误会导致串口无输出。
- **分区名差异**：Bootloader 分区在不同固件中可能叫 `Bootloader`、`u-boot` 或 `uboot`，写入前一律以 `cat /proc/mtd` 实际输出为准。
- **过渡固件选择**：闪存有坏块的批次优先用 Padavan 过渡，而非 OpenWrt。

---

### JCG Q20/JCG Q10Pro 刷机教程

**路径 A：免拆（推荐，Q20 已验证）**

1. **刷入解锁分区过渡固件**：浏览器进入原厂后台 `192.168.2.1`，高级设置 -> 升级固件，**先取消勾选「保存配置」**，上传解锁分区固件并升级，等待重启。重启后后台地址变为 `192.168.5.1`，出现该画面即过渡成功。
2. **备份原厂分区**：SSH 登录（`root` / `password`），完整导出 `Factory`/`ART` 与全片 NAND，再做后续操作。
3. **刷入 pb-boot**：确认路由器已联网，`cd /tmp` 后 `wget` 下载 `pb-boot.img`，`ls` 确认文件存在，执行 `mtd write pb-boot.img Bootloader`，约等待 3 分钟。
4. **进入 pb-boot 刷最终固件**：断电 -> **按住 RESET 不放** -> 通电后数 **6 秒**松开 -> 浏览器访问 `192.168.1.1` 进入 pb-boot，选择固件点击「恢复固件」，进度条跑完自动重启，后台为 `192.168.6.1`。

**路径 B：Padavan 过渡（闪存有坏块时更稳）**

部分 Q20 闪存颗粒存在坏块，直接刷过渡 OpenWrt 可能变砖，建议改用 **Padavan 作为过渡固件**：原厂后台（`192.168.123.1`，账号密码均 `admin`）升级老毛子固件 -> 系统管理 -> 服务 -> 终端服务，启用 Telnet 与 SSH -> FTP 上传 `pb-boot.img` 到 `/tmp` -> `mtd_write write /tmp/pb-boot.img Bootloader` -> 按住 RESET 上电 **8 秒**松开，网线接 **LAN1** 进入 pb-boot / breed。

**救砖与回退**

- 被爱快（iKuai）删除固件、开机亮红灯的情况，可找卖家索要爱快固件重刷，但存在再次被删风险，更建议直接改刷集客 / 老毛子等其他系统。
- Bootloader 未损坏时，按住 RESET 上电进 pb-boot Web 页回刷即可；Bootloader 已损坏需编程器夹取 NAND。

> **Q10Pro 提示**：与 Q20 同为 AX1800H 方案，但 RESET 触发秒数、灯光与无线映射存在差异，首次操作建议全程接 TTL 观察输出，勿直接套用 Q20 的 6 秒参数。

---

## SIM AX1800T 刷机教程

> **刷机方式**：免拆 TFTP 拉取过渡固件 + pb-boot
> **原理**：原厂 u-boot 启动时会主动从 TFTP 拉取 `factory.bin`，无需拆机、无需中断 TTL。

### 前置准备

| 项目 | 要求 |
| :--- | :--- |
| 电脑静态 IP | `192.168.1.254`，掩码 `255.255.255.0` |
| TFTP 工具 | tftpd64（**需管理员权限运行**） |
| 刷机包 | `factory.bin`（由 `initramfs-kernel.bin` 重命名而来） |
| 过渡后引导 | 小米 `pb-boot.img` |
| SSH 工具 | MobaXterm Personal 23.0 |

### 刷机步骤

1. **设置静态 IP**：电脑有线网卡手动配置 IPv4 地址 `192.168.1.254`，子网掩码 `255.255.255.0`，网关留空。
2. **TFTP 拉取过渡固件**：电脑网线连接路由器 **LAN 口**，将 `factory.bin` 与 `tftpd64.exe` 放在同一目录下，以管理员权限启动 TFTP 服务（Server interfaces 选中 `192.168.1.254`，并放行防火墙）。路由器在**断电状态下上电**，TFTP 工具开始上传刷机包并写入闪存，电脑上会闪过一个很小的进度条，成功后路由器先闪红灯数十秒、再绿灯常亮。
3. **SSH 登录并放置 pb-boot**：打开 MobaXterm Personal 23.0，新建会话选择 SSH 连接路由器，通过左侧目录面板切换到 `/tmp` 目录，把小米 `pb-boot.img` 上传到该目录。
4. **写入 Bootloader**：依次执行以下两条命令：

   ```sh
   insmod mtd-rw i_want_a_brick=1
   mtd write /tmp/pb-boot.img u-boot

   ```

5. **进入 pb-boot**：断电，**按住复位键**重新上电，浏览器访问 `192.168.1.1`，即可进入熟悉的 pb-boot 界面，后续按常规方式刷入目标固件。

### 环境变量注意

进入过渡系统后先执行 `fw_printenv`，若输出中出现 `firmware_select=2`，需执行以下命令切回主 slot，否则重启可能回到原厂系统：

```sh
fw_setenv firmware_select 1

```

### 救砖与回退

- **pb-boot 已刷入**：断电 -> 按住 RESET 上电 -> 浏览器 `192.168.1.1` 进入 pb-boot Web 页，直接回刷固件。
- **过渡系统可进**：上传原厂 `UploadBrush-bin.img` 到 `/tmp` 后执行 `mtd -r write /tmp/UploadBrush-bin.img firmware`。
- **双系统 slot 异常**：重启后又回到 OpenWrt 时，执行 `fw_setenv firmware_select 2` 后重启。
- **TFTP 拉取失败**：检查电脑 IP、防火墙、`factory.bin` 是否与 `tftpd64.exe` 同目录、是否以管理员权限运行。
- **Bootloader 已损坏**：需拆机用编程器夹取 NAND 恢复，刷机前务必完整备份 `Factory`/`ART` 与全片 NAND。

---

## Haier HAR-20S2U1 刷机教程

> **刷机方式**：免拆 TFTP 拉取过渡固件 + pb-boot
> **原理**：原厂 u-boot 启动时会主动从 TFTP 拉取 `factory.bin`，无需拆机、无需中断 TTL。

### 前置准备

| 项目 | 要求 |
| :--- | :--- |
| 电脑静态 IP | `192.168.1.254`，掩码 `255.255.255.0` |
| TFTP 工具 | tftpd64（**需管理员权限运行**） |
| 刷机包 | `factory.bin`（由 `initramfs-kernel.bin` 重命名而来） |
| 过渡后引导 | 小米 `pb-boot.img` |
| SSH 工具 | MobaXterm Personal 23.0 |

### 刷机步骤

1. **设置静态 IP**：电脑有线网卡手动配置 IPv4 地址 `192.168.1.254`，子网掩码 `255.255.255.0`，网关留空。
2. **TFTP 拉取过渡固件**：电脑网线连接路由器 **LAN 口**，将 `factory.bin` 与 `tftpd64.exe` 放在同一目录下，以管理员权限启动 TFTP 服务（Server interfaces 选中 `192.168.1.254`，并放行防火墙）。路由器在**断电状态下上电**，TFTP 工具开始上传刷机包并写入闪存。
3. **SSH 登录并放置 pb-boot**：打开 MobaXterm Personal 23.0，新建会话选择 SSH 连接路由器，通过左侧目录面板切换到 `/tmp` 目录，把小米 `pb-boot.img` 上传到该目录。
4. **写入 Bootloader**：依次执行以下两条命令：

   ```sh
   insmod mtd-rw i_want_a_brick=1
   mtd write /tmp/pb-boot.img u-boot

   ```

5. **进入 pb-boot**：断电，**按住复位键**重新上电，浏览器访问 `192.168.1.1`，即可进入熟悉的 pb-boot 界面。理论上可刷所有小米 660X pb-boot 固件。

### 救砖与回退

- **pb-boot 已刷入**：断电 -> 按住 RESET 上电 -> 浏览器 `192.168.1.1` 进入 pb-boot Web 页，直接回刷固件。
- **回原厂**：海尔机型回原厂需用**自己备份的 `firmware.bin`**（而非通用的 `UploadBrush-bin.img`），上传至 `/tmp` 后执行：

  ```sh
  mtd -r write /tmp/firmware.bin firmware

  ```

- **TFTP 拉取失败**：检查电脑 IP、防火墙、`factory.bin` 是否与 `tftpd64.exe` 同目录、是否以管理员权限运行。
- **Bootloader 已损坏**：需拆机用编程器夹取 NAND 恢复，刷机前务必完整备份 `Factory`/`ART` 与全片 NAND。

---

### 康佳 KOMI-A8 刷机教程

> ⚠️ **待核实**：未检索到该路由器机型的一手资料。

1. **步骤 1**：拆机确认闪存型号与批次，核对分区布局，完整备份 `Factory`/`ART` 与全片 NAND，**避免跨批次盲刷**。
2. **步骤 2**：优先尝试原厂后台本地升级入口；若存在校验，接 TTL 从 failsafe / U-Boot 切入，走标准 pb-boot 链路。
3. **救砖与回退**：TTL 可中断时走 U-Boot TFTP；不可中断时需编程器。

---

### 迈普 MP-AX18 刷机教程

> **刷机方式**：TTL 进原厂 U-Boot → 更新 U-Boot（刷入 breed）→ breed 刷固件
> **原理**：原厂 U-Boot 支持 TTL（波特率 **115200**）中断进入启动菜单，借菜单里的「Load Boot Loader code then write to Flash via TFTP」分支，把小米 R3G 版 breed 写入 Bootloader 分区，再在 breed 中刷入固件。**无需拆机开 SSH，也无需 TFTP 拉取过渡固件，刷机难度简单。**

#### 前置准备

| 工具 / 文件 | 说明 |
| :--- | :--- |
| USB 转 TTL 模块 | CH340 / PL2303 均可，**3.3V 电平** |
| 杜邦线 + 电烙铁 | 焊 4P 排针到主板 TTL 焊盘（主板背面通常有 GND / RX / TX 丝印） |
| 串口终端 | PuTTY / SecureCRT，波特率 **115200** |
| TFTP 服务 | tftpd64 / TFTPD32，根目录放好待刷文件 |
| breed 文件 | `breed-mt7621-xiaomi-r3g.bin`（小米 R3G 通用版） |
| 网线 | 电脑直连路由器 LAN 口 |

**接线**：模块 `RX` 接路由器 `TX`，模块 `TX` 接路由器 `RX`，`GND` 接 `GND`，**3.3V 不接**。接反不会烧板，但会看不到跑码或乱码，对调即可。

#### 步骤一：连接 TTL 串口

1. 模块插电脑，设备管理器里记下串口号（如 `COM5`）。
2. 打开 PuTTY，连接类型选 **Serial**，填对应 COM 口，**Speed 填 115200**，点 Open。
3. 路由器通电，终端应开始滚动 U-Boot 启动日志。若满屏乱码，检查波特率或 TX/RX 是否接反。

#### 步骤二：进入 U-Boot 菜单

断电重上电，在启动倒计时阶段**按提示按键**进入菜单。MT7621 原厂 U-Boot 菜单通常长这样：

```text
Please choose the operation:
   1: Load system code to SDRAM via TFTP.
   2: Load system code then write to Flash via TFTP.
   3: Boot system code via Flash (default).
   4: Entr boot command line interface.
   7: Load Boot Loader code then write to Flash via Serial.
   9: Load Boot Loader code then write to Flash via TFTP.
```

> ⚠️ **按键说明**：实测按 **3 或 4** 可进入交互（具体以实机屏幕提示为准）。
> - 选 **4**（`Entr boot command line interface`）→ 直接进入 U-Boot 命令行，可手动敲命令刷写；
> - 选 **3** → 走 Flash 引导分支，部分固件版本会在此停下等待输入。
>
> **建议优先按 `4`**，进命令行后操作最可控；若按 4 无响应再试 3。

#### 步骤三：更新 U-Boot（刷入 breed）

进入 U-Boot 后选择 **更新 Bootloader** 分支（对应菜单项 **9**：`Load Boot Loader code then write to Flash via TFTP`）：

```text
You choosed 9
9: System Load Boot Loader then write to Flash via TFTP.
Warning!! Erase Boot Loader in Flash then burn new one. Are you sure?(Y/N)  Y
Input device IP  (192.168.1.1)  ==: 192.168.1.1
Input server IP  (192.168.1.100) ==: 192.168.1.100
Input Uboot filename (uboot.bin) ==: breed-mt7621-xiaomi-r3g.bin
```

三处输入说明：

| 提示项 | 填什么 |
| :--- | :--- |
| `Input device IP` | 路由器自身 IP，回车用默认即可 |
| `Input server IP` | 电脑 IP（需与 TFTP 服务器一致，如 `192.168.1.100`） |
| `Input Uboot filename` | TFTP 根目录下的 breed 文件名，**必须与磁盘文件名完全一致** |

看到 `Bytes transferred = xxxxx` 与 `Done!` 即写入成功，随后会自动引导进 breed：

```text
Boot and Recovery Environment for Embedded Devices
Version 1.1 (r1266)
Platform: MediaTek MT7621A ver 1, eco 3
Board: Xiaomi R3G
```

#### 步骤四：breed 刷入固件

1. 电脑网卡设为静态 IP `192.168.1.2`，掩码 `255.255.255.0`。
2. 路由器断电 → **按住 Reset 键** → 通电 → 等 5～10 秒松开。
3. 浏览器访问 `http://192.168.1.1`，进入 breed Web 控制台。
4. **固件备份**：先备份原厂固件与 EEPROM/ART 分区（务必保存 MAC 地址）。
5. **固件更新**：选择 OpenWrt / ImmortalWrt 的 `sysupgrade` 或 `factory` 镜像，上传刷入。
6. 等待自动重启，按固件默认地址登录后台（OpenWrt 通常为 `192.168.1.1`，账号 `root`）。

#### 救砖与回退

| 现象 | 处理方式 |
| :--- | :--- |
| breed 刷坏 / 无法启动 | 重新 TTL 进 U-Boot，按步骤三再刷一次 breed |
| U-Boot 也被写坏 | 编程器（CH341A）直写 Flash，或走串口 XMODEM 恢复 |
| 刷完固件网口异常 | 进 breed 重新写入备份的 EEPROM/ART 分区 |

#### 注意事项

- **先备份再动手**：原厂固件 + ART 分区是唯一的 MAC 与校准数据来源，丢了 WiFi 性能会异常。
- **breed 版本**：`breed-mt7621-xiaomi-r3g.bin` 为 MT7621 通用版，board 会显示为 `Xiaomi R3G`，属正常现象，不影响刷写。
- **网口口序**：借用 R3G breed 后 WAN/LAN 口序可能与原厂不一致，若 WAN 口不通，试接其他物理口。
- **V1 / V2 差异**：迈普官方存在 **MPAX18 V2** 版本，若闪存容量或分区表不同，刷入前请先在 U-Boot 命令行确认 Flash 型号与大小。
- 刷机全程**保持供电稳定**，写入 Bootloader 阶段断电极易变砖。

---

## 中天科技 RX6000 刷机教程

> **刷机方式**：拆机接 TTL 夹子 + 定制固件命令行写入 breed
> **原理**：TTL 输出为 OpenWrt 的 u-boot，可正常中断并进入定制固件命令行。基本流程与白色版富春江一致，差别在于：本机型写入的是 **breed**（`breed-mt7621-xiaomi-r3g.bin`）而非 pb-boot，且刷入后需用 **breedenter** 启动中断进入 breed Web 页。

### 前置准备

| 项目 | 要求 |
| :--- | :--- |
| 拆机 / 触点处理 | TTL 孔被胶堵住但丝印标注清晰，用 **TTL 夹子**直接夹住 GND / RX / TX 触点即可，无需拆焊 |
| TTL 工具 | USB-TTL（**3.3V 电平**，如 CH340），接线 RX↔TX、TX↔RX、GND↔GND |
| 串口终端 | PuTTY（波特率 `115200`） |
| 固件文件 | `mtd-rw.ko`、`breed-mt7621-xiaomi-r3g.bin` |
| HTTP 服务 | `hfs.exe`（HTTP File Server） |
| 中断工具 | `breedenter`（用于刷入 breed 后中断启动进入 breed） |

### 刷机步骤

1. **夹好 TTL 夹子并查看 COM 口**：TTL 孔虽被堵住但丝印标注清楚，用 TTL 夹子对准 **GND / RX / TX** 三个触点夹稳。插入 USB-TTL 板子到电脑，先在设备管理器中确认它占用的 **COM 口编号**。打开 PuTTY，选择 Serial，填好 COM 口与波特率 `115200`，**此时先不要点 Open**。

2. **组建最小局域网**：用网线连接电脑网口与路由器**任意 LAN 口**，电脑**不用连接外网**，全程有线局域网操作。

3. **上电并打开串口**：接好 TTL 线后给机器上电，再把 TTL 板子插到电脑，点击 PuTTY 的 **Open** 按钮，窗口中即可看到跑码输出。TTL 输出应为 **OpenWrt 的 u-boot**，跑码后可进入定制固件的命令行。

4. **（可选）确认分区锁状态**：在命令行中执行 `mtd unlock Bootloader` 时，会提示 `can not open Bootloader device`，说明 **Bootloader 分区被锁**——这是正常现象，问题不大，后续用 `mtd-rw.ko` 解锁即可。

5. **确认电脑 IP**：查看电脑"网络连接"，应已拿到 `192.168.10.x` 网段的 IP（本人这里为 `192.168.10.218`）。后续 `wget` 命令中的 `x` 即此数字。

6. **搭建 HTTP 服务**：打开 `hfs.exe`，把 `mtd-rw.ko` 和 `breed-mt7621-xiaomi-r3g.bin` 拖入 HFS 中。

7. **切换目录**：在 PuTTY 的定制固件命令行中输入：

   ```sh
   cd /tmp

   ```

8. **下载 mtd-rw.ko**：

   ```sh
   wget http://192.168.10.x/mtd-rw.ko

   ```

   （`x` 为路由器分配给电脑的 IP 末位，本人这里为 `192.168.10.218`）提示文件已下载到 tmp 目录。

9. **下载 breed**：

   ```sh
   wget http://192.168.10.x/breed-mt7621-xiaomi-r3g.bin

   ```

   同样提示文件已下载到 tmp 目录。

10. **加载 mtd-rw 解锁写权限**：

    ```sh
    insmod /tmp/mtd-rw.ko i_want_a_brick=1

    ```

    提示 `setting writeable flag`。

11. **解锁 Bootloader 分区**：

    ```sh
    mtd unlock Bootloader

    ```

    提示 `Unlocking... Bootloader`，已成功解锁 Bootloader 分区（此前 `can not open` 的锁定状态被解除）。

12. **写入 breed**：

    ```sh
    mtd write breed-mt7621-xiaomi-r3g.bin Bootloader

    ```

    提示 `Writing from breed-mt7621-xiaomi-r3g.bin to Bootloader ...`，breed 成功写入 Bootloader 分区。

13. **中断启动进入 breed**：路由器断电、重新上电，用 **breedenter** 启动中断，中断成功后打开浏览器输入 `192.168.1.1`，即可进入 breed 界面，后续在 breed 中刷入目标固件。

### 救砖与回退

- **breed 已写入**：上电时用 breedenter 中断进入 breed Web 页（`192.168.1.1`），可直接回刷固件或原厂镜像，还可用 breed 的固件恢复 / 上传 TFTP 功能救砖。
- **breedenter 中断失败**：确认 breed 已正确写入（TTL 重启输出应出现 breed 引导信息），再重试 breedenter；不同网卡可能需要 breedenter 指定网卡。
- **TTL 无输出**：检查夹子是否夹稳 GND/RX/TX、RX/TX 是否交叉接线、COM 口与波特率是否正确、是否误接 5V。
- **上电顺序**：建议**先给路由器上电、再插 TTL 板子到电脑**，顺序错误可能导致无跑码输出。
- **Bootloader 写坏**：需拆机用编程器夹取 NAND 恢复，刷机前务必完整备份 `Factory`/`ART` 与全片 NAND。

### 注意事项

- **与白色版富春江的区别**：流程几乎相同，但本机写入的是 **breed** 而非 pb-boot，刷入后用 **breedenter** 进 breed（而非 pb-boot 的按住 RESET 上电），Web 页同为 `192.168.1.1`。
- **分区被锁**：`mtd unlock Bootloader` 首次报 `can not open Bootloader device` 属正常，必须**先执行 `insmod mtd-rw.ko`** 再解锁、再写入。
- **TTL 电平**：务必使用 3.3V USB-TTL，5V 可能损坏串口；波特率固定 `115200`。
- **IP 变量**：步骤 8、9 中 `wget` 地址 `192.168.10.x` 的 `x` 须替换为路由器实际分配给电脑的 IP 末位（本例为 `218`）。

---

### 360 T6GS/T6M/T6U 刷机教程

**该机型限制较多，需拆机 + TTL，T6GS 流程已验证。**

**难点说明**：T6GS 原厂 Bootloader **取消了启动菜单**，无法通过 Bootloader 加载内存系统；原厂系统**屏蔽了 TTL console**；高版本固件**连 failsafe 也屏蔽**，因此必须先降级撕开入口。

1. **固件降级**：进入原厂 Web 后台 -> 升级 -> 手动选择固件，上传 `T6GS-4.1.0.2669-rel-upgrade.bin` 降级，刷完再重置一次。
2. **拆机接 TTL**：底部标签下隐藏一颗螺丝，拆下后撬开外壳（卡扣较多，易断）；主板**背面右上角**有 GND / RX / TX 触点，需焊接或用胶带固定杜邦线。接线：**USB-TTL 的 RX 接路由器 TX、TX 接 RX、GND 接 GND**，波特率 **115200**。
3. **⚠️ 上电顺序（MT7621 通病）**：**必须先给路由器通电，等几秒后再插 USB-TTL**，否则开不了机。
4. **进 failsafe 开 Telnet**：Putty 选串口，看到 `Press the [f] key and hit [enter] to enter failsafe mode` 后按 `f` + 回车，依次执行：

   ```sh
   mount_root
   sed -i 's/.*local debug=.*/local debug=1/' /etc/init.d/telnet
   passwd root
   ```

5. **搭 HTTP 服务传 u-boot**：拔掉 USB-TTL，网线连电脑重新通电正常启动；用 HFS 把 `u-boot-T6GS.bin` 拖入，复制形如 `http://192.168.2.x:8080/u-boot-T6GS.bin` 的链接。
6. **Telnet 登录并写入**：Putty 选 Telnet，`root` + 上一步设的密码进入 BusyBox，执行：

   ```sh
   cd /tmp
   wget http://192.168.2.x:8080/u-boot-T6GS.bin   # x 换成实际数字
   mtd write u-boot-T6GS.bin u-boot
   ```

   显示 `Writing from u-boot-T6GS.bin to u-boot ...` 即成功。
7. **进 U-Boot 刷固件**：断电 -> **按住复位键通电** -> 看到**绿灯闪 3~4 下**松手 -> 浏览器访问 `192.168.1.1` 进入 U-Boot，按页面提示刷入固件。

**注意事项**：U-Boot 刷完固件有概率不自动重启，需手动拔插电源；OpenWrt 首次启动较缓慢，请耐心等待。论坛有反馈刷完进不去 U-Boot 变砖的情况，**务必先完成第 1、2 步的完整备份再动手**。

> **T6M / T6U 提示**：与 T6GS 同系但子型号后缀不同，TTL 脚位、降级固件版本号、RESET 触发次数均需按实机核对，**不可直接套用 T6GS 的 `u-boot-T6GS.bin`**。

---

## 富春江 G-AX1800（白色版）刷机教程

> **刷机方式**：拆机接 TTL + 定制固件命令行写入 pb-boot
> **原理**：白色版 TTL **可正常输入与中断**，开机可进入 LEDE 安全模式登录定制固件命令行，在命令行内解锁 Bootloader 分区并写入 pb-boot。与黑色版的免拆 TFTP 路径**完全不同，不可混用**。

### 前置准备

| 项目 | 要求 |
| :--- | :--- |
| 拆机工具 | 电磨（撬壳/磨开外壳卡扣，也可用撬棒） |
| TTL 工具 | USB-TTL（**3.3V 电平**，如 CH340），接线 RX↔TX、TX↔RX、GND↔GND |
| 串口终端 | PuTTY（波特率 `115200`） |
| 固件文件 | `mtd-rw.ko`、`pb-boot.img` |
| HTTP 服务 | `hfs.exe`（HTTP File Server） |
| 登录凭据 | 机器背面的登录名 `admin` 与登录密码 |

### 刷机步骤

1. **拆机打通 TTL 三个空焊位**：拆开外壳（本人是用电磨磨开的），在主板上找到 TTL 触点，将 **GND / RX / TX 三个焊盘打通**（补焊或焊上排针）。

2. **接 TTL 线并查看 COM 口**：插入 USB-TTL 板子到电脑，先在设备管理器中确认它占用的 **COM 口编号**。打开 PuTTY，选择 Serial，填好 COM 口与波特率 `115200`，**此时先不要点 Open**。

3. **组建最小局域网**：用网线连接电脑网口与路由器**任意 LAN 口**，组成最小局域网，电脑**不用连接外网**，全程有线局域网操作。

4. **上电并打开串口**：接好 TTL 线后给机器上电，再把 TTL 板子插到电脑，点击 PuTTY 的 **Open** 按钮，窗口中即可看到跑码输出。

5. **进入 LEDE 安全模式登录定制固件**：跑一会码后，会提示按 `f` 进入 LEDE 安全模式，随后提示按 【1】【2】【3】【4】 登录定制固件。

6. **登录定制固件命令行**：按数字键 `1`，出现提示输入用户名，输入机器背后的登录名 `admin`；再提示输入密码时，快速输入机器背后的登录密码，即可进入定制固件的命令行。

7. **确认电脑 IP**：此时查看电脑"网络连接"，应已拿到 `192.168.10.x` 网段的 IP（本人这里为 `192.168.10.2`）。后续 `wget` 命令中的 `x` 即此数字。

8. **搭建 HTTP 服务**：打开 `hfs.exe`，把 `mtd-rw.ko` 和 `pb-boot.img` 拖入 HFS 中。

9. **切换目录**：在 PuTTY 的定制固件命令行中输入：

   ```sh
   cd /tmp

   ```

10. **下载 mtd-rw.ko**：

    ```sh
    wget http://192.168.10.x/mtd-rw.ko

    ```

    （`x` 为路由器分配给电脑的 IP 末位，本人这里为 `192.168.10.2`）提示文件已下载到 tmp 目录。

11. **下载 pb-boot.img**：

    ```sh
    wget http://192.168.10.x/pb-boot.img

    ```

    同样提示文件已下载到 tmp 目录。

12. **加载 mtd-rw 解锁写权限**：

    ```sh
    insmod /tmp/mtd-rw.ko i_want_a_brick=1

    ```

    提示 `setting writeable flag`。

13. **解锁 Bootloader 分区**：

    ```sh
    mtd unlock Bootloader

    ```

    提示 `Unlocking... Bootloader`，已成功解锁 Bootloader 分区。

14. **写入 pb-boot**：

    ```sh
    mtd write pb-boot.img Bootloader

    ```

    提示 `Writing from pb-boot to Bootloader ...`，pb-boot 成功写入 Bootloader 分区。

15. **重启验证**：路由器断电、重新上电，从 PuTTY 窗口中可看到 boot 已变为 **PandoraBox-Boot**，大功告成，接下来即可刷入其他固件。

### 救砖与回退

- **pb-boot 已写入**：断电上电后从 TTL 确认进入 PandoraBox-Boot，可经其恢复页回刷固件或原厂镜像。
- **TTL 无输出**：检查 RX/TX 是否交叉接线、GND 是否共地、COM 口与波特率是否正确、是否误接 5V。
- **上电顺序**：建议**先给路由器上电、再插 TTL 板子到电脑**，顺序错误可能导致无跑码输出。
- **Bootloader 写坏**：需拆机用编程器夹取 NAND 恢复，刷机前务必完整备份 `Factory`/`ART` 与全片 NAND。

### 注意事项

- **与黑色版区别**：白色版走 TTL 登录定制固件路径；黑色版 TTL 有输出但无法输入，须走免拆 TFTP 路径，两者**不可混用**。
- **TTL 电平**：务必使用 3.3V USB-TTL，5V 可能损坏串口；波特率固定 `115200`。
- **IP 变量**：步骤 10、11 中 `wget` 的地址 `192.168.10.x`，`x` 须替换为路由器实际分配给电脑的 IP 末位。

---

## 富春江 G-AX1800（黑色版）刷机教程

> **刷机方式**：免拆 TFTP 拉取过渡固件 + pb-boot
> ️ **重要**：黑色版 TTL **有输出但无法输入或中断**，按键（含 mesh 键）均无效，因此**不能套用白色版的 TTL 中断方案**，必须走本节的 TFTP 免拆路径。

### 前置准备

| 项目 | 要求 |
| :--- | :--- |
| 电脑静态 IP | `192.168.1.254`，掩码 `255.255.255.0` |
| TFTP 工具 | tftpd64（**需管理员权限运行**） |
| 刷机包 | `factory.bin`（由 `initramfs-kernel.bin` 重命名而来） |
| 过渡后引导 | 小米 `pb-boot.img` |
| SSH 工具 | MobaXterm Personal 23.0 |

### 刷机步骤

1. **组建最小局域网**：网线连接电脑网口与路由器**任意 LAN 口**，电脑无需连接外网，全程有线局域网操作。
2. **设置静态 IP**：电脑网口固定 IP `192.168.1.254`，子网掩码 `255.255.255.0`。
3. **TFTP 拉取过渡固件**：管理员权限打开 `tftpd64.exe`，Server interfaces 中选中 `192.168.1.254`，注意放行电脑防火墙（允许 `tftpd64.exe` 访问或直接关闭）；将 `factory.bin` 放入同目录，路由器在断电状态下上电启动，稍等片刻即可（接 TTL 可看到 TFTP 刷写进度）。
4. **SSH 登录并放置 pb-boot**：MobaXterm 新建 SSH 会话，IP 填路由器地址，用户名 `root`，进入 OpenWrt 终端后通过左侧目录面板切换到 `/tmp`，把小米 `pb-boot.img` 上传到该目录。
5. **写入 Bootloader**：依次执行以下两条命令：

   ```sh
   insmod mtd-rw i_want_a_brick=1
   mtd write /tmp/pb-boot.img u-boot

   ```

6. **进入 pb-boot**：断电，**按住复位键**重新上电，浏览器访问 `192.168.1.1`，即可进入熟悉的 pb-boot 界面，之后刷写目标固件即可。也可在命令行输入 `reboot`，重启后 TTL 可见启动已切换为 pb-boot。

### 救砖与回退

- **pb-boot 已刷入**：断电 -> 按住 RESET 上电 -> 浏览器 `192.168.1.1` 进入 pb-boot Web 页，直接回刷固件。
- **过渡系统可进**：上传原厂镜像到 `/tmp` 后执行 `mtd -r write /tmp/firmware.bin firmware`。
- **TFTP 拉取失败**：检查电脑 IP 是否为 `192.168.1.254`、防火墙是否放行、`factory.bin` 是否与 `tftpd64.exe` 同目录、是否以管理员权限运行；建议使用 1 米以上的网线，过短可能导致拉取失败。
- **Bootloader 已损坏**：需拆机用编程器夹取 NAND 恢复，刷机前务必完整备份 `Factory`/`ART` 与全片 NAND。

---

## 皓邦迪 HBD-WRL18M4GD 刷机教程

> **刷机方式**：免拆 TFTP 拉取过渡固件 + pb-boot
> ️ **待核实**：该机型未检索到独立的一手刷机资料，以下按同平台通用路径整理，操作前请先核对实机分区名与 TTL 输出。

### 前置准备

| 项目 | 要求 |
| :--- | :--- |
| 电脑静态 IP | `192.168.1.254`，掩码 `255.255.255.0` |
| TFTP 工具 | tftpd64（**需管理员权限运行**） |
| 刷机包 | `factory.bin`（由 `initramfs-kernel.bin` 重命名而来） |
| 过渡后引导 | 小米 `pb-boot.img` |
| SSH 工具 | MobaXterm Personal 23.0 |

### 刷机步骤

1. **设置静态 IP**：电脑有线网卡手动配置 IPv4 地址 `192.168.1.254`，子网掩码 `255.255.255.0`，网关留空。
2. **TFTP 拉取过渡固件**：电脑网线连接路由器 **LAN 口**，将 `factory.bin` 与 `tftpd64.exe` 放在同一目录下，以管理员权限启动 TFTP 服务（Server interfaces 选中 `192.168.1.254`，并放行防火墙）。路由器在**断电状态下上电**，观察 TFTP 是否开始上传。**若 TTL 输出中未出现 TFTP 拉取 `factory.bin` 的日志，说明该机型 u-boot 行为不同，请立即停止并改用 TTL 方案。**
3. **SSH 登录并放置 pb-boot**：打开 MobaXterm Personal 23.0，新建会话选择 SSH 连接路由器，通过左侧目录面板切换到 `/tmp` 目录，把小米 `pb-boot.img` 上传到该目录。
4. **写入 Bootloader**：依次执行以下两条命令：

   ```sh
   insmod mtd-rw i_want_a_brick=1
   mtd write /tmp/pb-boot.img u-boot

   ```

   > 分区名以 `cat /proc/mtd` 实际输出为准，部分固件中为 `Bootloader` 而非 `u-boot`。

5. **进入 pb-boot**：断电，**按住复位键**重新上电，浏览器访问 `192.168.1.1`，即可进入熟悉的 pb-boot 界面。

### 救砖与回退

- **pb-boot 已刷入**：断电 -> 按住 RESET 上电 -> 浏览器 `192.168.1.1` 进入 pb-boot Web 页，直接回刷固件。
- **过渡系统可进**：上传原厂镜像到 `/tmp` 后执行 `mtd -r write /tmp/firmware.bin firmware`。
- **TFTP 拉取失败**：检查电脑 IP、防火墙、`factory.bin` 是否与 `tftpd64.exe` 同目录、是否以管理员权限运行。
- **Bootloader 已损坏**：需拆机用编程器夹取 NAND 恢复，刷机前务必完整备份 `Factory`/`ART` 与全片 NAND。

---

## C-Life XG1 刷机教程
> **刷机方式**：原厂后台开 SSH → SSH 内写入 breed（小米 R3G）→ breed 刷 OpenWrt
> **原理**：原厂固件基于 OpenWrt 二次开发并保留了 LuCI，登录后通过内置的 mtk console 页与 ssh_open 页即可开启 SSH；在 SSH 内把 `breed-mt7621-xiaomi-r3g.bin` 写入 Bootloader 分区，再按住正面 IoT 按钮进入 breed 刷入固件。**全程免拆机、免 TTL。**

### 前置准备

| 项目 | 要求 |
| :--- | :--- |
| 原厂后台 | `http://192.168.10.1`，登录账号密码见**路由器底面标签** |
| SSH 工具 | MobaXterm / PuTTY，用户名 `root`、密码 `root` |
| Bootloader | `breed-mt7621-xiaomi-r3g.bin` |

### 步骤一：开启 SSH

1. **登录原厂后台**：浏览器访问 `http://192.168.10.1`，使用**路由器底面标注的用户名和密码**完成登录。
2. **设置 root 密码**：打开 <http://192.168.10.1/cgi-bin/luci/admin/mtk/console>，在命令行中输入以下命令，把 root 密码设为 `root`：

   ```sh
   echo -en "root\nroot\n" | passwd
   ```

3. **打开 SSH 开关**：浏览器访问 <http://192.168.10.1/cgi-bin/luci/pti/ssh_open> 开启 SSH 服务。
4. **SSH 登录**：此时即可用 SSH 工具连接 `192.168.10.1`，用户名 `root`、密码 `root`。

### 步骤二（可选）：关闭 LED 灯去除光污染

```sh
uci set hetsystem.led.status=0
uci commit hetsystem
```

### 步骤三：刷入 breed

1. 通过 SSH 把 `breed-mt7621-xiaomi-r3g.bin` 上传到路由器 `/tmp` 目录。
2. 执行以下命令写入 Bootloader，机器会自动重启：

   ```sh
   mtd -r write /tmp/breed-mt7621-xiaomi-r3g.bin Bootloader
   ```

3. 等待机器重启，**约 1 分钟后断开电源**。

### 步骤四：进入 breed 刷固件

1. **按住机身正面的圆形 IoT 按钮（gpio 18）不放**，同时给路由器通电。
2. 通电后即可进入 breed 刷机页面，按页面提示刷入固件即可。

### 救砖与回退

- **breed 已写入**：再次「按住正面 IoT 按钮 + 通电」即可进入 breed Web 页回刷固件或原厂镜像，breed 本身即救砖入口。
- **Bootloader 写坏**：需拆机用编程器夹取 NAND 恢复，刷机前务必完整备份 `Factory`/`ART` 与全片 NAND。

### 注意事项

- **免拆免 TTL**：本机型全流程通过原厂后台 + SSH 完成，与仓库内多数「TFTP 拉取 / 接 TTL」机型不同。
- **breed 触发方式特殊**：不是复位键，而是**机身正面圆形 IoT 按钮（gpio 18）**，需按住再通电才进 breed。
- **启动地址坑点（视固件而定）**：部分 ImmortalWrt / 新版 OpenWrt 与 R3G breed 启动地址不一致，若刷入 sysupgrade 后重启又回到 breed，可在 breed 环境变量中设置 `autoboot.command = boot flash 0x180000` 后再引导。
- **原厂 SSID 固定**：原厂 2.4G / 5G 默认 SSID 相同且不可改，属原厂固件限制，刷第三方固件后即可正常修改。
- **闪存批次**：存在 128MB 与 256MB 两种闪存版本，刷前以实机 `dmesg` / 分区表为准。

----

## 仓库目录

```text
.
├── README.md
├── assets/
│   └── routers/
├── tools/
│   ├── tftp/
│   ├── mtd-rw/
│   ├── serial/
│   ├── ssh/
│   └── hfs/
├── bootloaders/
│   ├── pb-boot/
│   ├── u-boot/
│   └── breed/
└── transition-firmwares/