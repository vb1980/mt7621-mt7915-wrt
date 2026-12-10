# mt7621-mt7915-wrt

适用于 **MT7621 + MT7975 + MT7905（MT7915 闭源驱动）** 硬件平台的 OpenWrt / ImmortalWrt / LEDE 多源固件源码仓库。

本仓库采用**多分支独立维护**模式，不同上游底座互不混用，便于各自同步上游更新与管理编译配置。

---

## 硬件与驱动说明

- **主控 SoC**：MediaTek MT7621（双核四线程 MIPS 1004Kc）
- **无线射频**：MT7905 + MT7975（Wi-Fi 6 双频方案，一般由 MT7905 搭配 MT7975 射频前端组成 2.4G/5G 并发架构，具体频段分配视具体板级 DTS 与 EEPROM 校准分区而定）
- **无线驱动**：MediaTek **MT7915 闭源驱动（Proprietary Wi-Fi Driver）**，支持硬件加速（HNAT / PPE）、组播转单播及官方闭源无线特性

---

## 分支结构与上游来源

| 分支名称 | 上游底座 | 维护者来源 | 特点与适用场景 |
| :--- | :--- | :--- | :--- |
| `main` | — | 本仓库文档 | 存放 `README.md`、硬件说明与公共文档，不包含固件源码 |
| `immortalwrt-18.06-padavanonly` | ImmortalWrt 18.06 | `padavanonly` | 经典 18.06 内核与软件源，内存占用较低，适合老机型求稳 |
| `lede-heleguo` | Lean LEDE | `heleguo` | 依托 Lean LEDE 插件生态，常用功能与插件齐全 |
| `immortalwrt-heleguo` | ImmortalWrt | `heleguo` | 较新 Linux 内核与原生 ImmortalWrt 架构，适合新特性与现代软件包 |

> **注意**：三个源码分支基于不同的内核与 feeds 体系，**切勿在不同源码分支之间直接执行 `git merge`**。
