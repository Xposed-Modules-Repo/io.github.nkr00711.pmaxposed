<div align="center">

<p><a href="README.md">English</a> | <strong>简体中文</strong></p>

<img src="design/pma-privacy-logo.png" width="220" height="220" alt="ProtectMyAndroid Logo" />

# ProtectMyAndroid (PMA)

[![Latest release](https://img.shields.io/github/v/release/Xposed-Modules-Repo/io.github.nkr00711.pmaxposed?color=0EA5E9&label=Release&style=for-the-badge)](https://github.com/Xposed-Modules-Repo/io.github.nkr00711.pmaxposed/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Xposed-Modules-Repo/io.github.nkr00711.pmaxposed/total?color=3DDC84&logo=android&logoColor=fff&style=for-the-badge)](https://github.com/Xposed-Modules-Repo/io.github.nkr00711.pmaxposed/releases)
[![Download](https://img.shields.io/badge/Download-Latest%20APK-3DDC84?logo=github&logoColor=fff&style=for-the-badge)](https://github.com/Xposed-Modules-Repo/io.github.nkr00711.pmaxposed/releases/latest)

[![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=fff&style=for-the-badge)](#how-to-use)
[![Framework required: Vector, LSPosed or LSPatch](https://img.shields.io/badge/Required-Vector%20%7C%20LSPosed%20%7C%20LSPatch-0EA5E9?style=for-the-badge)](#how-to-use)
[![Xposed API 102](https://img.shields.io/badge/Xposed%20API-102-1D4ED8?style=for-the-badge)](#requirements)

[![GitHub stars](https://img.shields.io/github/stars/NKR00711/ProtectMyAndroid?label=GitHub%20stars&color=0EA5E9&style=for-the-badge)](https://github.com/NKR00711/ProtectMyAndroid)
[![Xposed Repo stars](https://img.shields.io/github/stars/Xposed-Modules-Repo/io.github.nkr00711.pmaxposed?label=Xposed%20Repo%20stars&color=0EA5E9&style=for-the-badge)](https://github.com/Xposed-Modules-Repo/io.github.nkr00711.pmaxposed)
[![Telegram](https://img.shields.io/badge/Telegram-PMAXposed-229ED9?logo=telegram&logoColor=fff&style=for-the-badge)](https://t.me/PMAXposed)
[![Patreon](https://img.shields.io/badge/Patreon-DevEmperor-FF424D?logo=patreon&logoColor=fff&style=for-the-badge)](https://www.patreon.com/c/devemperor)
[![Privacy](https://img.shields.io/badge/Privacy-按应用独立伪装-0284C7?style=for-the-badge)](#features)

🛡️ **基于 Xposed API 102 的 Android 按应用独立隐私伪装与防指纹追踪模块** 🛡️

支持自定义虚拟设备配置（Profile）、按应用独立覆盖 58 项设备与隐私信息、通过 JSON 文件或 URL 导入/导出配置，并在清除应用数据后自动从远程/外部备份恢复。

</div>

---

## ✨ 核心特性

- **无需勾选系统框架（System Framework）**：所有 Hook 均基于 Xposed API 102 远程配置（Remote Preferences）在目标普通应用进程内生效，不修改系统核心进程。
- **首次安装自动生成唯一默认配置**：首次打开应用时，会在本地生成包含全套随机真实参数与 **App Set ID** 的默认设备配置（每次安装值均不同），并自动启用所有基础防护。
- **配置模板 + 单应用独立微调**：可将同一套配置（Profile）分配给多个应用，同时针对单个应用覆盖特定字段。
- **7 大分类共 58 项隐私 Hook**：支持伪装自定义值、按应用持久化随机值、保持系统默认或彻底隐藏敏感信息。
- **自动持久备份，清数据不丢失**：每次修改都会自动备份至 Xposed 远程目录（`pma_backup` / `pma_backup.json`）以及共享文档目录（Android 10+ 下为 `Documents/ProtectMyAndroid/pma_backup.json`），清除模块应用数据后重新打开即可自动恢复。
- **现代玻璃拟态 UI 与交互体验**：支持应用搜索过滤、可视化世界地图经纬度拾取、JSON URL / 文件导入、配置导出以及悬浮底栏/玻璃效果自定义。

---

<a id="requirements"></a>

## 📋 运行环境要求

| 组件 | 要求 |
| --- | --- |
| **系统版本** | Android **8.0+**（API 26+，已在 Android 14 / 15 真机测试） |
| **Root 框架** | 支持 **Xposed API 102** 的管理器（如 **LSPosed**、**Vector**、JingMatrix LSPosed 等） |
| **免 Root 方案** | 支持 Xposed API 102 的 **LSPatch** 运行环境 |

---

<a id="how-to-use"></a>

## 🚀 使用指南

### 1. 安装并激活模块
1. 前往 [**Releases**](https://github.com/NKR00711/ProtectMyAndroid/releases/latest) 下载最新 APK 并安装 **ProtectMyAndroid（简称 `PMA`）**。
2. 打开你的 Xposed 管理器（**LSPosed** 或 **Vector**）→ **模块** → 启用 **ProtectMyAndroid**。
3. 在模块作用域中勾选需要保护的**目标应用**。
   > **提示**：切勿勾选 `System Framework`（系统框架）或其他系统 UID 进程 —— PMA 仅对非系统目标应用生效。你也可以直接在 PMA 内的**应用编辑页**一键申请将该应用加入作用域。
4. 勾选作用域或修改规则后，请**强行停止并重启目标应用**使其生效。

### 2. 使用内置默认配置快速上手
1. 打开 **PMA**。
2. 首次启动时，应用会自动检测是否存在历史备份；若无备份，会自动生成一份参数各不相同的默认配置（已开启 **App Set ID** 及全套常用伪装与隐藏项）。
3. 切换到 **Apps（应用）** 页面，点击需要保护的应用，选择默认配置（或你新建/导入的配置）并保存。
4. 确认该应用已授权 Xposed 作用域后，重启目标应用即可生效。

### 3. 规则模式说明
每个隐私选项均支持以下模式（具体可选模式取决于字段类型）：

| 模式 | 作用说明 |
| --- | --- |
| **System default（系统默认）** | 不拦截修改，直接返回设备真实信息。 |
| **Hide（隐藏）** | 隐藏、置空或拦截查询结果（例如隐藏 Wi-Fi 扫描列表、隐藏已安装应用列表、隐藏模拟定位标志、隐藏 HTTP 代理、隐藏开发者选项/USB 调试状态、屏蔽 WebView Canvas/WebGL/Audio/WebRTC 指纹、隐藏已配对蓝牙设备、基站信息或 SIM 订阅等）。 |
| **Random value（随机值）** | 自动为当前应用生成并持久化一个独立的随机值。 |
| **Custom value（自定义值）** | 使用你输入的指定值（内置格式校验，弹窗内也提供一键随机生成按钮）。 |

### 4. 配置管理（Profiles）、JSON 导入导出与 Deep Link
1. 在 **Profiles（配置）** 页面：
   - 点击 **New profile** 新建空白配置。
   - 点击任意已有配置可编辑 7 大类规则，或导出/分享 JSON 文件。
2. **导入配置（Import profile）**：
   - 支持直接填写 **JSON 远程 URL**（`http://` / `https://`）或从设备**选择本地 `.json` 文件**导入。
   - 兼容单份配置对象及多配置数组（`{ "profiles": [...] }`）。

<details>
<summary>Profile JSON 配置模板示例</summary>

```json
{
  "name": "Pixel 9 Pro (US / T-Mobile)",
  "rules": {
    "Android ID": "8f3c1b29a4d7e605",
    "Advertising ID": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "App Set ID": "3f4a19b2-6d1e-4b82-9a14-7c8d2e5f0139",
    "Carrier name": "T-Mobile",
    "Carrier code": "310260",
    "SIM country": "us",
    "Last known location": "40.71280,-74.00600",
    "Time zone": "America/New_York",
    "Brand": "google",
    "Model": "Pixel 9 Pro",
    "Android version": "15",
    "SDK version": "35",
    "Wi-Fi scans": "HIDE",
    "App visibility": "HIDE",
    "Developer & USB debug state": "HIDE",
    "WebView & GPU fingerprint": "HIDE"
  }
}
```

</details>
3. **Deep Link 唤起导入**：
   - 支持通过 `pma://profile` 或 `pma://import` 链接携带 `url`、`json`、`data` 或 Base64 `b64` 参数直接拉起导入弹窗（例如 `pma://profile?url=https://.../profile.json`）。

### 5. 备份与清数据自动恢复
- 当你创建/修改配置或应用规则时，PMA 会自动将全部配置、应用关联规则与按应用生成的随机值备份到：
  - Xposed 框架远程存储（`pma_backup` 远程偏好设置与 `pma_backup.json` 远程文件）
  - 设备公共文档目录（Android 10+ 通过 `MediaStore` 写入 `Documents/ProtectMyAndroid/pma_backup.json`）
- 你也可以随时前往 **Settings（设置）→ Backup & restore（备份与恢复）** 手动导出或导入完整配置 JSON（包含所有配置、应用规则与已生成的随机值），并在 **Settings → About ProtectMyAndroid** 查看项目状态与支持入口。
- 即使你在系统设置中清除了 PMA 的应用数据，重新打开 PMA 后也会自动检测并恢复原有配置（无需手动导入）。

### 6. 外观与调试设置（Settings 页面）
- 可自定义开启/关闭顶部与底栏**玻璃拟态（Glass）效果**、**悬浮导航栏（Floating bar）**、主题强调色以及**减弱动画（Reduce motion）**。
- *（仅 Debug 构建可见）* 可在设置中开启 **Hook 调试日志**，通过 `logcat` 过滤标签 `PMA` 查看规则同步与 Hook 触发记录。

---

<a id="features"></a>

## 🧩 支持的隐私规则（共 58 项）

<details>
<summary><strong>设备标识符（10 项）</strong></summary>

- **Android ID (SSAID)** — 按应用伪装或随机化
- **Advertising ID (AAID)** — 伪装或随机化谷歌广告 ID
- **App Set ID** — 伪装或随机化 Google Play 应用组 ID
- **OEM Advertising ID (OAID)** — 伪装或随机化厂商 OAID
- **Device Serial（设备序列号）** — 伪装或随机化硬件序列号
- **IMEI & IMEI (Slot 2)** — 按卡槽伪装或随机化 IMEI
- **MEID** — 伪装或随机化设备 MEID
- **MediaDrm Device ID** — 伪装或随机化 Widevine / DRM 设备唯一 ID
- **Google Services Framework ID (GSF ID)** — 伪装或随机化 GSF 框架 ID

</details>

<details>
<summary><strong>SIM 卡与运营商（11 项）</strong></summary>

- **SIM 序列号（ICCID）** 与 **IMSI（Subscriber ID）** — 伪装或随机化 SIM 卡标识
- **本机号码（Phone number）**、**语音信箱号码** 与 **语音信箱标签** — 伪装或随机化电话号码信息
- **SIM Group ID** — 伪装或随机化 SIM 群组 ID
- **运营商名称（Carrier name）**、**MCC+MNC 编码** 与 **SIM 国家/地区码** — 伪装运营商身份信息
- **活跃 SIM 订阅列表（Active SIM subscriptions）** — 支持隐藏或伪装（格式：`Carrier/MCCMNC/ISO`）
- **基站信息（Cell information）** — 支持隐藏或伪装（格式：`MCC/MNC/LAC/CID`）

</details>

<details>
<summary><strong>Wi-Fi、蓝牙与网络（10 项）</strong></summary>

- **Wi-Fi MAC**、**SSID**、**BSSID** 及 **Wi-Fi 扫描结果隐藏**
- **蓝牙 MAC 地址**、**蓝牙设备名称** 及 **已配对蓝牙设备列表**（支持隐藏或伪装）
- **局域网发现（LAN discovery）** — 支持隐藏或伪装本机局域网 IPv4 地址及局域网服务发现
- **网络传输类型（Network transport）** — 支持伪装为 `cellular` / `wifi` / `ethernet` / `vpn` 或隐藏特征
- **HTTP 代理（HTTP proxy）** — 支持伪装 `host:port` / `user:pass@host:port` 或隐藏系统代理检测

</details>

<details>
<summary><strong>定位、地区与账号可见性（6 项）</strong></summary>

- **最近位置（Last known location）** — 内置交互式地图经纬度选择器与位置伪装
- **模拟定位隐藏（Mock location）** — 屏蔽模拟定位检测标识
- **地区（Region）** 与 **时区（Time zone）** — 独立修改区域代码与 IANA 时区
- **账号列表（Accounts）** — 隐藏或伪装设备账号邮箱
- **应用列表可见性（App visibility）** — 隐藏非系统已安装应用列表，防止读取安装清单

</details>

<details>
<summary><strong>设备信息、传感器与 WebView（21 项）</strong></summary>

- **机型与编译属性**：设备名称（Device name）、Brand、Manufacturer、Model、Build product、Build device、Build ID、Build fingerprint、**Android 版本**、**SDK 版本**、Incremental、安全补丁日期（Security patch）、Bootloader、Build host、Build user
- **开发者与 USB 调试状态** — 隐藏开发者选项与 USB 调试开启状态
- **传感器（Sensors）** — 支持隐藏传感器列表或添加 1–25% 合成微幅抖动以对抗传感器指纹
- **电池信息（Battery information）** — 伪装电池容量（`1000–10000` mAh）
- **屏幕分辨率与 DPI（Display metrics）** — 自定义 `宽x高@DPI`
- **默认 WebView User-Agent** — 独立伪装 WebView UA 字符串
- **WebView 与 GPU 指纹防护** — 屏蔽 Canvas、WebGL 显卡特征、音频上下文与 WebRTC 指纹采集

</details>

---

## ☕ 支持与赞助 / Buy Me a Coffee

持续维护与适配需要大量精力，如果 ProtectMyAndroid 对你的隐私保护有所帮助，欢迎请作者喝一杯咖啡以支持后续更新：

- [![Support on Patreon](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Patreon%20(DevEmperor)-FF424D?logo=patreon&logoColor=fff&style=for-the-badge)](https://www.patreon.com/c/devemperor)

---

## ⚠️ 免责声明

- 本项目仅供 Android 隐私研究、安全测试与个人学习使用。
- 使用本模块所产生的一切配置变更及后果均由使用者自行承担。
- 请遵守所在地区法律法规及目标应用的使用条款，勿用于任何违规用途。

---

## ⭐ Star History

[![Star History Chart](https://api.star-history.com/chart?repos=NKR00711/ProtectMyAndroid%2CXposed-Modules-Repo/io.github.nkr00711.pmaxposed&type=date&legend=top-left)](https://www.star-history.com/?repos=NKR00711%2FProtectMyAndroid%2CXposed-Modules-Repo%2Fio.github.nkr00711.pmaxposed&type=date&legend=top-left)
