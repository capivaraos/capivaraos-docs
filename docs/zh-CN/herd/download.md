# 下载与验证

## 选择镜像

Herd Community 2.0.0 提供两种 **x86_64** 架构的镜像：

| 镜像 | 文件 | 适用场景 |
|---|---|---|
| **安装版 ISO** | `CapivaraOS-HERD-2.0.0-x86_64.installer.iso` | 在物理服务器或虚拟机上全新安装 |
| **qcow2 磁盘镜像** | `CapivaraOS-HERD-2.0.0-x86_64.qcow2` | 配合 `cloud-init`，在云环境/虚拟化平台上快速启动 |

下载地址：

- **官方网站：** [capivaraos.org — 下载页面](https://capivaraos.org/en/download.html)
- **SourceForge：** [CapivaraOS-HERD/2.0.0 文件夹](https://sourceforge.net/projects/capivaraos/files/CapivaraOS-HERD/2.0.0/)

同一个文件夹下包含 `SHA256SUMS`（两个镜像的校验和）以及 `SHA256SUMS.asc`（其签名）。请将这两个文件与镜像一起下载。

## 1. 文件是否完整无损？（校验和）

```
0fac4847ccb6950803aa6c18a9d8daaacbea1f2b0ce728ed532945b825bbe375  CapivaraOS-HERD-2.0.0-x86_64.qcow2
c0934b5fe32999d422c4f14002b94f1c08d54456d83c441b9b6ad1597ff97ac9  CapivaraOS-HERD-2.0.0-x86_64.installer.iso
```

=== "Linux / macOS"

    ```bash
    # 将 SHA256SUMS 和镜像放在同一文件夹，然后运行：
    sha256sum -c --ignore-missing SHA256SUMS
    # 对于你下载的文件，它应该输出 "OK"
    ```

=== "Windows (PowerShell)"

    ```powershell
    Get-FileHash .\CapivaraOS-HERD-2.0.0-x86_64.installer.iso -Algorithm SHA256
    # 将输出结果与上面的值进行对比
    ```

    这可以检查文件是否完整无损。要同时检查该文件是否由我们发布（第 2 步），请使用 Windows 下的 GnuPG (Gpg4win) 或一台 Linux 机器。

!!! warning "如果校验和不匹配"
    请勿使用该镜像。哈希值不一致意味着下载损坏或文件被篡改 —— 请重新下载，最好从官方来源获取。

## 2. 文件是否由我们发布？（签名）

校验和能证明文件在传输过程中完整无损，但**不能证明是谁**发布了它：任何替换了镜像的人都可以同时发布匹配的校验和。签名才能回答这个问题。`SHA256SUMS.asc` 是 `SHA256SUMS` 的 GPG 签名，由 Herd 密钥生成，该密钥与签署 Herd 更新的密钥相同。

**a) 下载 Herd 公钥并检查：**

```bash
curl -fsSLO https://repo-herd.capivaraos.org/RPM-GPG-KEY-capivaraos-herd
gpg --show-keys --with-colons RPM-GPG-KEY-capivaraos-herd | grep -c '^pub'
gpg --show-keys --with-fingerprint RPM-GPG-KEY-capivaraos-herd
```

第二条命令（`grep -c`）**必须输出 `1`**：文件里有且仅有一把密钥。第三条命令显示该密钥，其指纹**必须完全一致**：

```
C852 6722 0A81 18C9 864F  0648 BE5B 82AD C8A2 85C0
```

!!! danger "如果数量不是 1 或指纹不匹配"
    停止操作。该文件不是 Herd 密钥。请勿使用镜像，并通过[安全渠道](https://www.capivaraos.org/en/trust-center.html)报告此事。

**b) 仅使用该密钥验证签名**（所有文件均在同一文件夹中）：

```bash
gpg --dearmor < RPM-GPG-KEY-capivaraos-herd > herd-key.gpg
LC_ALL=C gpgv --keyring ./herd-key.gpg SHA256SUMS.asc SHA256SUMS
# 预期输出：Good signature from "CapivaraOS Herd (repo signing key) ..."
```

`gpgv` 仅使用你在步骤 (a) 中检查过的密钥来验证签名，因此这里的 **Good signature** 意味着 `SHA256SUMS` 是由 Herd 密钥签署的。`LC_ALL=C` 只是为了让输出为英文，以匹配此处的文本。

然后，对这个 `SHA256SUMS` 运行步骤 1 中的校验和检查。

!!! note "Herd 密钥与桌面版密钥是分开的"
    桌面版镜像使用不同的密钥签署。请对 Herd 镜像和更新使用 Herd 密钥。

## 下一步

- 物理服务器/虚拟机 → [通过 ISO 安装](installation-iso.md)
- 云环境/虚拟化 → [云/VM 部署](installation-cloud.md)
- 已运行 Herd 1.0.1 → [从 Herd 1.0.1 升级](upgrade-1x.md)

---

*内容在 AI 协助下生成，并处于持续审核中。发现错误？[提交 issue](https://github.com/capivaraos/capivaraos-herd/issues)。*