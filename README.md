# hp-800-g6-dm-95w — OpenCore EFI（i7-10700 / UHD 630）

适用于 **HP EliteDesk 800 G6 DM（95W 电源款）**、**Intel Core i7-10700（8C16T / 65W）**、纯核显
**UHD Graphics 630**、配 **BCM94360 系列无线网卡**的 OpenCore 配置，已在 **macOS 15 Sequoia** 下实机运行。

> ⚠️ 本仓库的 `config.plist` 已把 SMBIOS 三码（序列号 / MLB / ROM / UUID）替换为占位符，
> **下载后必须自己生成三码**，否则无法登录 iCloud / iMessage / App Store。生成方法见下方。

## 硬件与系统

| 项目 | 内容 |
| --- | --- |
| 机型 | HP EliteDesk 800 G6 DM（95W） |
| CPU | Intel Core i7-10700（8 核 16 线程，65W，2.9–4.8GHz） |
| 核显 | Intel UHD Graphics 630（`ig-platform-id 0x3E9B0000`） |
| 无线 | Broadcom BCM4360（BCM94360 组合卡） |
| 蓝牙 | Broadcom BCM20702（USB，走 XHCI 14 号内建口，**原生免驱**） |
| 有线 | Intel I219-LM（`IntelMausiEthernet`） |
| 声卡 | Realtek ALC，`alcid=11` |
| 存储 | NVMe / SATA 均可 |
| 系统 | macOS 15 Sequoia |
| 引导 | OpenCore **1.0.5**（官方二进制 + 官方驱动） |
| SMBIOS | `iMac20,1` |
| 启动参数 | `igfxonln=1 alcid=11 rtcfx_exclude=58-59,B0-B3,D0-DF` |
| SIP | `csr-active-config = ff0f0000`（全关，博通卡补丁需要） |
| 引导注册 | `LauncherOption = Full`（自动维护 BIOS 引导项） |

## 目录结构

```
EFI/
├── BOOT/
│   └── BOOTX64.EFI          # OpenCore 引导桩，BIOS 指这个路径即可启动
└── OC/
    ├── ACPI/                # SSDT-PLUG / AWAC / EC-USBX / RHUB
    ├── Drivers/             # OpenRuntime / OpenCanopy / ResetNvramEntry / HfsPlus
    ├── Kexts/               # 16 个 kext，见下
    ├── Resources/           # OpenCanopy 主题，共 10 套（见下方「主题」）
    └── config.plist         # 已通过 ocvalidate 1.0.5 校验，0 报错
```

## 主题（10 套）

`EFI/OC/Resources/Image/<厂商>/<主题>/`，切换只需改 `Misc → Boot → PickerVariant`：

| PickerVariant | 风格 | 来源 |
| --- | --- | --- |
| `chris1111\Fashion` | 当前默认，拟物化 | chris1111 |
| `chris1111\Flavours-OSX26` | 现代扁平，偏 macOS 26 观感 | chris1111 |
| `chris1111\Flavours-TahoeDisk` | 同上，磁盘图标为 Tahoe 风 | chris1111 |
| `chris1111\Simple-Grey-Icon` | 极简灰 | chris1111 |
| `Blackosx\BsxM1` | 深色，M1 风格 | blackosx |
| `Blackosx\BsxImacBlue` | iMac 蓝，含背景图 | blackosx |
| `Blackosx\BsxImacSilver` | iMac 银，含背景图 | blackosx |
| `Acidanthera\GoldenGate` | 官方新主题 | Acidanthera |
| `Acidanthera\Chardonnay` | 官方旧主题 | Acidanthera |
| `Acidanthera\Syrah` | 官方旧主题 | Acidanthera |

切换方法：改 `PickerVariant` 为表中字符串（plist 里反斜杠原样写一个 `\`），保存 → ocvalidate → 重启。
OpenCanopy 只加载当前选中的主题，**多放主题不会拖慢启动**，只占 ESP 空间（Image 目录约 27MB）。

> 新增的三套 Blackosx 主题均为 85 个图标的完整版本，覆盖 macOS 11+ 的新图标（AppleRecv、AppleTM 等），不会出现图标空白。

kext 加载顺序（不要随意调整）：

```
Lilu → VirtualSMC → SMCProcessor → SMCSuperIO → WhateverGreen → AppleALC
→ IntelMausiEthernet → RestrictEvents → RTCMemoryFixup → AMFIPass
→ IOSkywalkFamily → IO80211FamilyLegacy (+AirPortBrcmNIC) → USBToolBox
→ UTBMap → XHCI-unsupported
```

## 本次更新（相对旧版）

| 项目 | 旧版 | 现在 |
| --- | --- | --- |
| config 完整性 | 旧模板配新版 OC，ocvalidate 报 12 项错误 | 以官方 1.0.5 Sample 为骨架重建，**0 报错** |
| 二进制/驱动 | 混杂版本 | 官方 OpenCore 1.0.5 全套 |
| 启动参数 | `-amfipassbeta debug=0x100 keepsyms=1 igfxonln=1` | `igfxonln=1 alcid=11 rtcfx_exclude=...`（去调试刷屏、补音频、补 RTC 排除） |
| 菜单超时 | 默认 | 5 秒 |
| OC 日志 | `Target=3` | `Target=0` |
| `XhciPortLimit` | True | **False**（Big Sur 后失效，已有 UTBMap 正确映射） |
| `LapicKernelPanic` | — | False（桌面平台无需） |
| `SSDT-GPRW` | 加载但缺 `GPRW→XPRW` 重命名，空转 | 移除 |
| 冗余 kext | `UTBDefault`、`NVMeFix` 占位 | 删除条目与文件 |
| 音频 | `alcid` 与 `layout-id` 冲突 | 统一 `alcid=11` |
| 引导注册 | `Disabled` | **`Full`**，并加入 `EFI/BOOT/BOOTX64.EFI` |

## 安装步骤

1. 挂载 EFI 分区，把 ESP 上原有的 `\EFI\OC` 改名备份为 `OC.bak`
2. 把本仓库的 `EFI/OC` 与 `EFI/BOOT` 覆盖到 ESP 的 `\EFI\` 下
3. **生成三码**（见下），填进 `config.plist → PlatformInfo → Generic`
4. 用 ocvalidate 再校验一次（应 0 报错）
5. **Reset NVRAM**（OC 菜单里的 `Reset NVRAM`，或进系统后 `sudo nvram -c`）
6. 重启，确认 WiFi / 蓝牙 / 音频 / USB / 睡眠 / 关机

## 生成三码

任选其一，生成 `iMac20,1` 的序列号、MLB、SystemUUID，ROM 填网卡 MAC 地址（6 字节）：

- OpenCore Configurator → PlatformInfo → 一键生成
- OCAT（OpenCore Auxiliary Tools）→ SMBIOS 页
- GenSMBIOS（macOS/Linux 脚本）

填好后建议清一次 NVRAM 再验证 iCloud 登录。

## 已知限制

- **博通 WiFi 依赖降级补丁**：靠 `IOSkywalkFamily` 内核拦截 + `IO80211FamilyLegacy` 实现，因此 `csr-active-config` 必须保持全关（`ff0f0000`）。
  系统**大版本升级**（如 macOS 26）会使该方案失效，升级前请先备份当前可用 EFI。
- `SSDT-PMC` 未启用：400 系芯片组不需要。
- BIOS 需关闭 Secure Boot、关闭 Legacy/CSM；HP 的 Sure Start 若开启会回滚自定义引导项。
- 蓝牙与摄像头所在端口在内建口上，若改动 USB 映射需保持 `UsbConnector = 255`，否则影响 AirDrop / 接力。

## 校验

```
ocvalidate EFI/OC/config.plist
# Completed validating ... No issues found.
```
