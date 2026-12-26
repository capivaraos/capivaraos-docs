# 从 Herd 1.0.1 升级

Herd 1.0.1 基于 Fedora 44，且没有 Herd 软件仓库，因此不会接收 Herd 更新。本指南将已安装的 Herd 1.0.1 **在不重装的情况下**迁移到基于 Fedora 45 的 Herd 2.0。

整个过程分为两个阶段：

1. 将基础系统从 Fedora 44 迁移到 Fedora 45；
2. 添加已签名的 Herd 软件仓库并安装 Herd 2.0 软件包。

完成后，服务器将装有 Herd 2.0 软件包，自动更新已开启，Herd 更新来自已签名的软件仓库。参见[保持 Herd 更新](update.md)。

!!! warning "请先备份"
    跨代升级会将整个基础系统从 Fedora 44 迁移到 Fedora 45。请在开始前进行备份，并制定升级失败时的恢复方案。参见[快照与恢复](update.md#snapshots-and-recovery)。

以下每条命令都要在服务器上以管理员用户身份运行。过程需要互联网连接。

## 阶段 1：从 Fedora 44 到 Fedora 45

将 Fedora 44 更新到最新并重启：

```bash
sudo dnf upgrade --refresh
sudo systemctl reboot
```

在更新过程中，dnf 可能会要求导入 Fedora 44 签名密钥，该密钥从 `/etc/pki/rpm-gpg/RPM-GPG-KEY-fedora-44-x86_64` 读取。回答 yes。

下载 Fedora 45 升级。下载期间服务器保持运行：

```bash
sudo dnf system-upgrade download --releasever=45
```

dnf 会先要求确认下载，然后要求导入 Fedora 45 签名密钥，该密钥从服务器上已有的文件（`/etc/pki/rpm-gpg/RPM-GPG-KEY-fedora-45-x86_64`）读取。两项都回答 yes。

应用升级。服务器会重启以安装升级，这需要一段时间，之后将运行 Fedora 45：

```bash
sudo dnf offline reboot
```

dnf 会要求确认重启。

重启回来后，检查基础系统：

```bash
rpm -E %fedora
```

它必须输出 `45`。此时 `/etc/os-release` 仍显示 `VERSION="1.0.1 (Community)"`；阶段 2 会改变它。

## 阶段 2：Herd 软件仓库与 Herd 2.0 软件包

### 1. 下载 Herd 密钥并检查其指纹

```bash
curl -fsSLO https://repo-herd.capivaraos.org/RPM-GPG-KEY-capivaraos-herd
gpg --show-keys --with-colons RPM-GPG-KEY-capivaraos-herd | grep -c '^pub'
gpg --show-keys --with-fingerprint RPM-GPG-KEY-capivaraos-herd
```

第二条命令（`grep -c`）**必须输出 `1`**：该文件只包含一把密钥。第三条命令会显示该密钥，其指纹**必须完全一致**：

```
C852 6722 0A81 18C9 864F  0648 BE5B 82AD C8A2 85C0
```

!!! danger "如果计数不是 1 或指纹不匹配"
    立即停止，不要导入该文件。它不是 Herd 的密钥。请通过[私密安全渠道](https://www.capivaraos.org/en/trust-center.html)报告此事。

确认匹配后，导入它：

```bash
sudo rpmkeys --import RPM-GPG-KEY-capivaraos-herd
```

### 2. 下载仓库软件包并检查其签名

```bash
curl -fsSLO https://github.com/capivaraos/repo-herd/releases/download/herd-f45-x86_64-stable/capivaraos-herd-repos-2.0.0-2.fc45.herd.noarch.rpm
LC_ALL=C rpm -K capivaraos-herd-repos-2.0.0-2.fc45.herd.noarch.rpm
rpm -qp --qf '%{RSAHEADER:pgpsig}\n' capivaraos-herd-repos-2.0.0-2.fc45.herd.noarch.rpm
```

第一项检查必须以 `digests signatures OK` 结尾，第二项必须以 `Key ID be5b82adc8a285c0`（Herd 密钥）结尾。`LC_ALL=C` 只是让输出为英文，以便与本文文本一致。

!!! warning "不要跳过这项检查"
    dnf 不会检查你从磁盘安装的软件包文件的签名。上面两行就是检查。只有在两项都匹配时才安装该文件；否则请停止并报告。

安装它：

```bash
sudo dnf install ./capivaraos-herd-repos-2.0.0-2.fc45.herd.noarch.rpm
```

这会添加 Herd 软件仓库以及两把 Herd 公钥（主密钥和备用密钥）的文件。下一步的第一条 dnf 命令会针对每把密钥各询问一次是否导入。只有当指纹为 `C852 6722 0A81 18C9 864F  0648 BE5B 82AD C8A2 85C0` 和 `F4EF 73FA F615 7390 BB65  38FF A765 804F 4ADA 507E` 时才回答 yes（dnf 打印时不带空格）；否则回答 no 并报告。

### 3. 升级 Herd 软件包

```bash
sudo dnf upgrade --refresh
sudo dnf install capivaraos-herd-autoupdate capivaraos-herd-upgrade
sudo systemctl enable --now dnf5-automatic.timer
```

第一条命令将品牌标识和加固软件包升级到 2.0。第二条命令添加 2.0 中新增的两个软件包：自动安全更新策略和 `herd-upgrade`。第三条命令开启自动更新。

然后重启，使 `capivaraos-herd-hardening` 的审计规则生效：`sudo systemctl reboot`。

## 检查结果

```bash
grep -E '^(VERSION|VERSION_ID)=' /etc/os-release
sudo rpm -qa 'capivaraos-herd*' --qf '%{NAME}-%{VERSION}  %{RSAHEADER:pgpsig}\n'
systemctl is-active dnf5-automatic.timer
```

- `VERSION="2.0.1 (Community)"` 和 `VERSION_ID=45`；
- 五个 `capivaraos-herd-*` 软件包，均为 2.0.0，每个都带有 `Key ID be5b82adc8a285c0`；
- 定时器状态为 `active`。

现在你可以继续阅读 2.0 文档的其余部分，从[保持 Herd 更新](update.md)开始。
