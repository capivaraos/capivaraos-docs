# 保持 Herd 更新

已安装的 Herd 可以保持更新，**无需重新格式化**，也无需等待新的 ISO。更新分为两种类型：

| 类型 | 变更内容 | 工具 |
|---|---|---|
| **日常更新** | 同一代系统内的修复和新软件包版本 | 自动安全更新，以及 `dnf upgrade` |
| **跨代升级** | 升级到系统的下一代（新的 Fedora 基础系统） | `herd-upgrade` |

!!! note "本页面针对的是 Herd"
    桌面版使用不同的工具进行更新。本页面仅涵盖 Herd。关于桌面版，请参阅[保持系统更新](../update/index.md)。

!!! tip "从 Herd 1.0.1 升级而来？"
    Herd 1.0.1 没有 Herd 软件仓库，也没有自动更新。要在不重装的情况下迁移到 2.0，请遵循[从 Herd 1.0.1 升级](upgrade-1x.md)。

## 更新来自哪里

- **Fedora 的软件仓库**（`fedora` 和 `updates`），用于基础系统。
- **Herd 软件仓库**（`capivaraos-herd`），用于 Herd 软件包：品牌标识、加固、更新策略以及本页面中的工具。

dnf 会在安装每个软件包之前根据其签名密钥进行验证。对于 Herd 软件仓库，它还会检查仓库索引的签名，因此被篡改的软件包列表也会被拒绝。如何自行检查这些内容，请参阅[验证软件来源](security.md#verify-the-software)。

<a id="automatic-security-updates"></a>
## 自动安全更新

Herd 会**自动安装安全更新**，每天一次，并且不会重启服务器。这由 `dnf5-automatic.timer` 完成，它从首次启动起就已启用。策略位于 `/etc/dnf/automatic.conf`：

| 设置 | 值 | 含义 |
|---|---|---|
| `upgrade_type` | `security` | 仅更新标记为安全修复的内容 |
| `apply_updates` | `yes` | 下载并安装它们 |
| `reboot` | `never` | 服务器保持运行；由你选择何时重启 |

未标记为安全修复的更新会通过 `dnf upgrade` 获取（下一节）。

检查它是否已启用并查看上次运行的情况：

```bash
systemctl is-active dnf5-automatic.timer
journalctl -u dnf5-automatic.service -n 30
```

每次运行的结果也会显示在登录消息中。

该配置文件由你自行编辑。要关闭自动更新：

```bash
sudo systemctl disable --now dnf5-automatic.timer
```

!!! note "内核更新后重启"
    新内核，或正在运行的服务所使用的库的新版本，只有在重启后才会生效。请在维护窗口规划重启：`sudo systemctl reboot`。

!!! warning "Cockpit 中的自动更新卡片"
    Cockpit 的**软件更新**页面在 Herd 上显示 **Automatic updates: Disabled（自动更新：已禁用）**，即使 `dnf5-automatic.timer` 处于活动状态。该卡片并未显示 Herd 的策略。请不要通过该卡片更改设置；请使用上面的命令。

## 日常更新

要安装所有可用的更新，而不仅是安全修复：

```bash
sudo dnf upgrade --refresh
```

这会涵盖 Fedora 和 Herd 的软件仓库。Cockpit 的**软件更新**页面会在浏览器中列出并应用可用的更新。

## 跨代升级

`herd-upgrade` 会检查 Herd 是否可以迁移到更新的 Fedora 基础系统。

```bash
herd-upgrade                  # 仅检查：不更改任何内容
sudo herd-upgrade download    # 下载升级；服务器保持运行
```

默认情况下，当 Herd 软件仓库中没有目标 Fedora 版本的软件包时，`herd-upgrade` 会拒绝下载。Herd 2.0 没有可升级的更新一代。

<a id="snapshots-and-recovery"></a>
## 快照与恢复

这是值得提前规划的部分。

磁盘布局取决于 Herd 的安装方式。从 ISO 安装并选择**自动**分区时，根目录位于 **LVM + xfs** 上；**qcow2** 镜像的根目录位于 **ext4** 上，不使用 LVM。两者都**没有自动快照**，Herd 也**不会预装并配置 Snapper**。请确认你属于哪种情况：

- **根目录位于 LVM 上** —— 无自动快照。手动快照（`lvcreate -s …`）依赖于**卷组中的可用空间**。在根分区被扩展至占满磁盘的安装环境中，没有空间可用于创建快照。
- **根目录位于 Btrfs 上** —— 只有你自己安装并配置了 Snapper，才可能使用 Snapper 创建快照。
- **两者都不是** —— 不进行任何快照。

因此，在服务器上，**恢复途径就是你的备份**。在进行跨代升级前获取经过验证的备份，并将恢复该备份视为退路。

!!! warning "不要指望在 Herd 上进行快照回滚"
    快照回滚 —— 以及随之使用的 `lvconvert --merge` —— 仅在快照存在时才有效。Herd 不会自动创建快照：qcow2 镜像上没有快照；根目录位于 LVM 上时，只有你手动创建的快照才存在。请制定好备份计划。

### 另一种情况是内核无法启动

新内核启动失败不需要恢复任何数据。系统会保留**最近三个**已安装的内核版本（dnf 的默认行为），并且 GRUB 菜单允许你启动前一个版本。这涵盖的是内核变更，而不是跨代升级。

## 相关链接

- [从 Herd 1.0.1 升级](upgrade-1x.md)
- [安全与合规](security.md)
- [系统管理](administration.md)
- [Web 控制台 (Cockpit)](cockpit.md)
