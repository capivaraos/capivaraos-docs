# 更新日志

CapivaraOS 各发行版开发过程中的关键里程碑。

> 本更新日志仅涵盖 CapivaraOS 的品牌标识和系统调整 —— 不包括上游 Fedora、KDE、Xfce 或 GNOME 的软件包历史。

---

## CapivaraOS Marsh

### 2.0.1
*2026 年 12 月*

**新特性**

- CapivaraOS Marsh 显示版本号 2.0.1。更新后，Marsh 2.0.0 系统会在 `/etc/os-release` 和 fastfetch 中显示 2.0.1。
- 在 Marsh 上，壁纸现在由独立软件包 `capivaraos-wallpapers` 提供，外观与之前相同。
- Marsh 2.0.1 自带 COS Config Center 0.12.1（参见 [COS Config Center](#cos-config-center)）。

**修复**

- 在 Marsh 上，Live 会话不再在空闲或休眠后锁屏。已安装的系统仍保持正常的锁屏行为。
- 在 Marsh 上，Live 会话不再将葡萄牙语设为应用程序的回退语言。
- 在 Marsh 上，COS Dev Center 的安装步骤在巴西葡萄牙语会话中显示为葡萄牙语，其他情况下显示为英语。
- 在 Marsh 上，COS Dev Center 的 GPU 卡片通过 PCI 厂商 ID 识别 NVIDIA 和 AMD 显卡，其他厂商的显卡不会再被安装 AMD 软件包（capivara-central 0.3.0-3）。
- 在 Marsh 上，GPU 卡片会校验 RPM Fusion 签名。

### 2.0.0
*2026 年 11 月*

**Series 2** 的首个版本，基于 **Fedora 45** 重新构建，采用运行于 Wayland 会话的 **KDE Plasma 6.8**。

**新特性**

- **无需重装即可升级。** 从此版本开始，系统可以通过软件中心或终端，从已签名的软件仓库在不同版本和代际之间进行原地迁移。每次跨代升级前都会创建快照。参见[保持系统更新](update/index.md)。
- **COS Dev Center**，在首次启动时打开并配置工作站：在本地机器上运行本地 AI、语言环境、开发工具和 GitHub。
- **COS Config Center**，包含九个模块，以图形化方式处理过去需要终端才能完成的任务 —— 编解码器、键盘、语言、防火墙、磁盘、网络、清理、日志和诊断。
- **从启动到桌面的全套自有视觉标识**：启动画面、启动菜单、图标和主题，并附带专属壁纸集。在 Marsh 上，壁纸会随一天中的时段自动变换。
- 介质启动菜单现在会同时显示 CapivaraOS 版本和 Fedora 版本。

**修复**

- 在加密磁盘 (LUKS) 上，启动画面不显示密码输入框：系统在水豚图像上**看起来像死机了**，只能通过切换到文本模式来输入密码。
- 在 Fedora 45 上默认壁纸未生效，桌面回退到了 Plasma 的默认壁纸。
- 计算机名显示为 `localhost-live` 而不是 `capivaraos`。用户自定义的名称仍会被尊重。
- `fastfetch` 仅显示水豚图案，没有旁边的系统信息。
- 安装程序的最终界面不再显示带有指向项目外部二维码的反馈区块。

### 1.2.4
*2026 年 8 月*

- 修复：CapivaraOS Marsh 现在可以在 UEFI 固件的电脑上安装了。以前，安装过程几乎全部完成，然后在引导加载程序（bootloader）步骤失败，因为安装程序没有将 CapivaraOS 识别为其自身的配置，导致在错误的位置寻找引导文件。
- 修复：已安装的系统现在可以在更广泛的硬件上启动（例如，带 eMMC 存储的上网本）。以前，在存储设备与构建镜像时使用的设备不同的机器上，系统在首次启动时可能无法找到磁盘并进入紧急模式。

### 1.2.3
*2026 年 8 月*

- 对照片壁纸做了一些小的授权修复。

### 1.2.2
*2026 年 7 月*

- 全新视觉标识：在所有品牌元素中采用行走的水豚标志 —— 壁纸、图标、启动画面、登录界面和安装程序。
- Dock 栏的应用程序启动器图标现在变成了水豚头，取代了 KDE 标志。
- 修复：Live 会话欢迎界面上的标志不再与文本重叠。
- 修复：ISO 现在包含了 Fedora 的更新，避免在首次启动时出现大约 1,000 个更新包。
- 修复：在 4:3 屏幕上，摄影壁纸上的标志和照片来源信息不再被裁剪。
- 修复：标志图案不再作为选项出现在壁纸选择器中。

### 1.1.2
*2026 年 6 月*

- Plymouth 现在工作正常 —— 带有 CapivaraOS 标志的启动动画能够正确显示（修复：缺失 `plymouth-plugin-script` 包）。
- GRUB 标题正确显示 —— 即使系统更新后，启动菜单也永久显示“CapivaraOS Marsh”。
- 离线更新界面 —— Plymouth 在启动时更新期间显示进度百分比。
- 修复了登录后立即出现底部 Dock 栏闪烁重影的问题。
- Plasma 的欢迎界面不再在首次登录时打开。

### 1.1.0
*2026 年 6 月*

- 从最初的 Debian/trixie 基础系统移植到 Fedora 44 的首个版本。

---

## CapivaraOS Pup

### 2.0.1
*2026 年 12 月*

**新特性**

- CapivaraOS Pup 显示版本号 2.0.1。更新后，Pup 2.0.0 系统会在 `/etc/os-release`、fastfetch 和启动菜单中显示 2.0.1。
- 在 Pup 上，壁纸现在由独立软件包 `capivaraos-wallpapers` 提供，外观与之前相同。
- Pup 2.0.1 自带 COS Config Center 0.12.1（参见 [COS Config Center](#cos-config-center)）。

**修复**

- 在 Pup 上，Live 会话不再在空闲时锁屏。

### 2.0.0
*2026 年 11 月*

**Series 2** 的首个版本，基于 **Fedora 45** 和 **Xfce 4.20**。

**新特性**

- **无需重装即可升级**，配有已签名的软件仓库，并且在每次跨代升级前创建快照。参见[保持系统更新](update/index.md)。
- **COS Dev Center** 和 **COS Config Center**，与其他版本相同 —— Pup 是轻量，而非阉割版。
- 全新的默认壁纸 **"rio"**，水豚在河中，为 Pup 专属。
- 介质启动菜单现在显示 CapivaraOS 版本。

**修复**

- 在加密磁盘 (LUKS) 上，启动画面不显示密码输入框，系统看起来像死机了。
- 计算机名显示为 `localhost-live` 而不是 `capivaraos`。
- `fastfetch` 仅显示水豚图案，没有系统信息。
- 安装程序的最终界面不再显示带有二维码的反馈区块。
- 修复了 "rio" 壁纸上标志的位置。

!!! warning "Pup 的日常更新"
    在 Fedora 45 上，Xfce 的图形化更新程序不会列出我们的更新 —— 这是该组件的限制，而非仓库的问题。在 Pup 上，请使用 `sudo dnf upgrade --refresh`。详情见[保持系统更新](update/index.md)。

### 1.1.8
*2026 年 8 月*

- 修复：CapivaraOS Pup 现在可以在 UEFI 固件的电脑上安装了。以前，安装过程几乎全部完成，然后在引导加载程序（bootloader）步骤失败，因为安装程序没有将 CapivaraOS 识别为其自身的配置，导致在错误的位置寻找引导文件。
- 修复：已安装的系统现在可以在更广泛的硬件上启动（例如，带 eMMC 存储的上网本）。以前，在存储设备与构建镜像时使用的设备不同的机器上，系统在首次启动时可能无法找到磁盘并进入紧急模式。

### 1.1.7
*2026 年 8 月*

- 修复：CapivaraOS 壁纸现在会在首次登录（Live 和已安装）时自动应用。以前你需要手动更换一次壁纸才能使其固定生效。

### 1.1.2
*2026 年 7 月*

- Pup 的首个公开测试版，可供下载。
- 全新视觉标识：在所有品牌元素中采用行走的水豚标志 —— 壁纸、图标、启动画面、登录界面和安装程序。
- 修复：ISO 现在包含了 Fedora 的更新。更新仓库之前被静默忽略，因为它使用了一个被 Anaconda 保留的名称，导致镜像只携带了纯净的 Fedora 44。
- 修复：在 4:3 屏幕上，摄影壁纸上的标志和照片来源信息不再被裁剪。
- 修复：`os-release` 和 GRUB 中的系统标识现在能够在未来的 Fedora 更新中保留下来。

### 1.0.0
*2026 年 6 月*

- Xfce 衍生版（Fedora 44）的首个版本，专为内存至少 4 GB 的电脑设计。
- 专属壁纸：13 张带有 CapivaraOS 标志的纯色背景，以及来自 Wikimedia Commons 的水豚照片（CC BY/CC BY-SA），带有内嵌版权信息。
- 图形化安装程序中的完整品牌标识 —— 显示 CapivaraOS 的标志和颜色，而不是 Fedora 的。
- 启动和关机时的自定义 Plymouth 启动主题。
- 带有 CapivaraOS 视觉风格的 LightDM 登录界面。
- 系统在 `os-release` 和 GRUB 中正确标识为 CapivaraOS Pup。

---

## CapivaraOS Snout

### 2.0.1
*2026 年 12 月*

**新特性**

- CapivaraOS Snout 显示版本号 2.0.1。更新后，Snout 2.0.0 系统会在 `/etc/os-release`、fastfetch 和启动菜单中显示 2.0.1。
- 在 Snout 上，壁纸现在由独立软件包 `capivaraos-wallpapers` 提供，外观与之前相同。
- Snout 2.0.1 自带 COS Config Center 0.12.1（参见 [COS Config Center](#cos-config-center)）。

**修复**

- 在 Snout 上，COS Dev Center 的 GPU 卡片通过 PCI 厂商 ID 识别 NVIDIA 和 AMD 显卡，其他厂商的显卡不会再被安装 AMD 软件包（capivara-central 0.2.3-2）。
- 在 Snout 上，GPU 卡片会校验 RPM Fusion 签名。

### 2.0.0
*2026 年 11 月*

**Series 2** 的首个版本，基于 **Fedora 45** 和 **GNOME 51**（运行于 Wayland 会话），未对布局进行修改。

**新特性**

- **无需重装即可升级**，配有已签名的软件仓库，并且在每次跨代升级前创建快照。参见[保持系统更新](update/index.md)。
- **COS Dev Center** 和 **COS Config Center**。
- 我们自有的图标集、精心挑选的扩展插件以及专属壁纸集，其中包含一款仅 Snout 才有的壁纸。

**修复**

- 在加密磁盘 (LUKS) 上，启动画面不显示密码输入框，系统看起来像死机了。
- 计算机名显示为 `localhost-live` 而不是 `capivaraos`。
- `fastfetch` 仅显示水豚图案，没有系统信息。
- 安装程序的最终界面不再显示带有二维码的反馈区块。

### 1.1.15
*2026 年 8 月*

- 修复：登录界面再次正确显示。以前，当关闭自动登录时，系统不显示登录界面，而是进入一个空会话 —— 没有用户列表也没有密码输入框 —— 在这种状态下无法打开终端。原因：自定义登录壁纸时，GNOME 登录界面配置中缺失了一行。
- 终端应用现在固定在应用坞 (Dock) 中，以便于访问。

### 1.1.9
*2026 年 8 月*

- 修复：CapivaraOS Snout 现在可以在 UEFI 固件的电脑上安装了。以前，安装过程几乎全部完成，然后在引导加载程序（bootloader）步骤失败，因为安装程序没有将 CapivaraOS 识别为其自身的配置，导致在错误的位置寻找引导文件。
- 修复：已安装的系统现在可以在更广泛的硬件上启动（例如，带 eMMC 存储的上网本）。以前，在存储设备与构建镜像时使用的设备不同的机器上，系统在首次启动时可能无法找到磁盘并进入紧急模式。

### 1.1.6
*2026 年 8 月*

- 修复了摄影壁纸的微小许可问题。

### 1.1.5
*2026 年 7 月*

- Snout 的首个公开测试版，可供下载。
- 全新视觉标识：在所有品牌元素中采用行走的水豚标志 —— 壁纸、图标、启动画面、GDM 登录界面和安装程序。
- 修复：ISO 现在包含了 Fedora 的更新。更新仓库之前被静默忽略，因为它使用了一个被 Anaconda 保留的名称。
- 修复：GNOME “关于”面板中的标志边缘不再被裁剪。
- 修复：系统标识和 CapivaraOS 标志现在能够在未来的 Fedora 更新中保留下来 —— 之前三个旨在重新应用它们的机制实际上根本没有运行。

### 1.0.0
*2026 年 6 月*

- GNOME 衍生版的首个版本，带有自有的品牌包（`capivaraos-branding`）、壁纸、启动/登录主题，以及通过 dconf 设置的 GDM 背景。
- 纯净的 Fedora Workstation GNOME 环境，没有 Dock 栏、全局菜单或第三方主题。

---

## COS Config Center

通过常规系统更新推送到已安装 Marsh、Pup 和 Snout 系统的应用更新。

### 0.12.1
*2026 年 12 月*

- 在 Marsh、Pup 和 Snout 上，**编解码器与额外仓库**页面在启用 RPM Fusion 之前，会先用 RPM Fusion 的密钥校验相关软件包。如果任何一项校验失败，就不会启用 RPM Fusion，也不会安装其中的软件包。

### 0.12.0
*2026 年 11 月*

- 在 KDE Plasma (Marsh) 上，固定在桌面上的小组件会保留在桌面上，没有标题栏。在 GNOME (Snout) 和 Xfce (Pup) 上，它作为浮动窗口打开。

---

## Herd by CapivaraOS

### 2.0.1
*2026 年 12 月*

Herd 2.0.1 基于 **Fedora 45**，适用于 x86_64 和 aarch64 架构。

- **安全修复：** `capivaraos-herd-hardening` 的系统调用审计规则生效（2.0.0-3）。Herd 2.0.0 服务器会通过每日安全更新收到该修复；更新后请重启。参见[版本说明](https://github.com/capivaraos/capivaraos-herd/releases/tag/herd-2.0.1)和[安全公告](https://github.com/capivaraos/capivaraos-herd/security/advisories/GHSA-x5j9-rj3q-757h)。
- **aarch64 镜像**：面向 64 位 ARM、采用 UEFI 固件的安装版 ISO 和 qcow2 镜像，已由 QA 在 QEMU 虚拟机中测试。参见[下载与验证](herd/download.md)。
- UEFI 安装程序不再在 `grubby` 提问处停下。
- `herd-upgrade`：普通用户也可检测 LVM 根目录；移除了 Snapper 快照相关代码；下载后会建议可选创建的 LVM 快照。

### 2.0.0
*2026 年 11 月*

Herd 2.0.0 基于 **Fedora 45**，适用于 x86_64 架构。

**新特性**

- **带有签名的 Herd 更新仓库。** Herd 软件包现在可以和系统的其他部分一样通过 `dnf` 更新。每个软件包和仓库索引都使用 Herd 密钥签名，dnf 会同时校验这两个签名。参见[保持 Herd 更新](herd/update.md)。
- **自动安全更新。** 每天一次，Herd 会安装标记为安全修复的更新。它绝不会自行重启：由你决定何时重启。策略位于 `/etc/dnf/automatic.conf`。
- **`herd-upgrade`**，用于检查 Herd 是否可以迁移到较新的 Fedora 基础系统。默认情况下它只进行检查。当 Herd 仓库没有适用于目标 Fedora 版本的软件包时，它会拒绝下载；目前还没有更新的版本提供这些软件包。
- **备用 Herd 签名密钥**：Herd 系统在主密钥之外还会信任第二把公钥。其指纹见[安全与合规](herd/security.md)。
- **已签名的 Herd 镜像校验和**：`SHA256SUMS.asc` 让你可以验证 Herd 镜像确实是由我们发布的。参见[下载与验证](herd/download.md)。

**Herd 1.0.1**

- 正在运行 Herd 1.0.1？请参阅[如何在不重装的情况下升级到 2.0](herd/upgrade-1x.md)。

### 1.0.1
*2026 年 8 月*

- 一键加固：全新的 `herd-harden`，通过 Ansible 应用 SCAP 安全指南配置档（OSPP、CIS、PCI-DSS），默认带有试运行预览。
- 带有证据的合规报告：`herd-compliance-scan` 现在接受配置档别名，并除了 HTML/XML 之外，还会生成 ARF 文件（审计证据）。
- 记录了 Fedora 44 的 FIPS 模式（通过内核上的 `fips=1`）以及作为可选选项的磁盘加密 (LUKS)。
- 该产品线现已更名为 **Herd by CapivaraOS**。

### 1.0.0
*2026 年 8 月*

- 服务器产品线的首个稳定版本：无头 Fedora 44 基础系统、SELinux 强制模式、SSH 加固、严格的防火墙、开启审计，并包含 Cockpit Web 控制台。
- 提供 qcow2 镜像（云环境/cloud-init）和带有品牌标识的安装版 ISO (x86_64)。