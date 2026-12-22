# Requisitos

O Herd Community 2.0.1 é distribuído para **x86_64** e **aarch64** (ARM de 64 bits).

## Hardware mínimo e recomendado

| Componente | Mínimo | Recomendado |
|---|---|---|
| **Arquitetura** | x86_64 ou aarch64 (64 bits) | — |
| **CPU** | 1 núcleo | 2+ núcleos |
| **RAM** | 1 GB | 2 GB ou mais |
| **Disco** | 10 GB | 20 GB ou mais |
| **Rede** | 1 interface Ethernet | — |
| **Firmware** | x86_64: BIOS legado **ou** UEFI de 64 bits; aarch64: UEFI | UEFI |

!!! note "Servidor real x teste"
    Os mínimos acima bastam para subir e administrar o sistema. Para cargas de
    produção (bancos de dados, containers, etc.), dimensione CPU/RAM/disco
    conforme a aplicação.

## Firmware e boot

- No x86_64, a ISO instaladora funciona tanto em **UEFI** quanto em **BIOS
  legado**.
- No aarch64, o Herd precisa de firmware **UEFI**.
- Firmware **UEFI de 32 bits** não é suportado; no x86_64, o Herd precisa de
  UEFI de 64 bits ou BIOS legado.
- Em UEFI com **Secure Boot**, o Herd usa o `shim` assinado do Fedora; a QA
  testou o boot com Secure Boot ligado em máquinas virtuais QEMU (x86_64 e
  aarch64).
- O aarch64 foi testado pela QA só em máquinas virtuais QEMU, não em hardware
  ARM físico.

## Virtualização e nuvem

O Herd roda bem em virtualização e nuvem. A imagem **qcow2** já traz
`qemu-guest-agent` e `cloud-init`:

| Plataforma | Observação |
|---|---|
| **KVM/QEMU, libvirt** | Use a imagem `qcow2` diretamente |
| **Proxmox VE** | Importe o `qcow2` como disco da VM |
| **VMware / VirtualBox** | Use a ISO instaladora, ou converta o `qcow2` |
| **Nuvem (OpenStack, etc.)** | `qcow2` + `cloud-init` (datasource NoCloud/ConfigDrive) |

!!! tip "Firewall já vem restritivo"
    Por padrão o `firewalld` libera apenas **SSH (22)** e **Cockpit (9090)**.
    Planeje liberar as portas das suas aplicações — veja
    [Administração › Firewall](administracao.md#firewall).

## Rede

- Por padrão a rede é configurada por **DHCP**.
- IP fixo pode ser definido na instalação (Anaconda), depois via
  [`nmcli`](primeiros-passos.md#rede) ou pelo [Cockpit](cockpit.md).
- IPv6 via DHCPv6 é suportado (o serviço `dhcpv6-client` fica liberado no
  firewall de propósito).

---

*Conteúdo produzido com auxílio de IA, em revisão contínua. Encontrou um erro? [Abra uma issue](https://github.com/capivaraos/capivaraos-herd/issues).*
