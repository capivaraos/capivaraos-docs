# Segurança e compliance

O Herd já nasce **fortalecido por padrão** — um servidor recém-instalado vem com
um perfil de segurança sensato, sem você precisar configurar nada. Esta página
explica **o que vem ativado**, como **auditar** e como **ajustar**.

## O que vem fortalecido

| Área | Padrão no Herd |
|---|---|
| **SELinux** | `enforcing` |
| **Firewall** | `firewalld` liberando só **SSH** e **Cockpit** (mais `dhcpv6-client`); `mdns` desligado |
| **SSH** | só por **chave**; sem root; limites de tentativa (veja abaixo) |
| **Senhas** | qualidade mínima (`pwquality`) e idade de senha |
| **umask** | `027` em sessões de login (arquivos novos não ficam legíveis por "outros") |
| **Pacotes** | repositório do Herd assinado; o dnf confere pacotes e o índice do repositório (`gpgcheck`, `repo_gpgcheck`) |
| **Atualizações** | atualizações de segurança instaladas automaticamente todo dia, sem reinício automático (veja [Atualizar o Herd](atualizar.md)) |

### SSH — política padrão

Arquivo: `/etc/ssh/sshd_config.d/50-capivaraos-herd.conf`

```text
PermitRootLogin no
PasswordAuthentication no
PermitEmptyPasswords no
KbdInteractiveAuthentication no
X11Forwarding no
MaxAuthTries 3
LoginGraceTime 30
AllowAgentForwarding no
```

### Política de senha

- Qualidade — `/etc/security/pwquality.conf.d/50-capivaraos-herd.conf`: tamanho
  mínimo **12**, ao menos **3 classes** de caracteres, sem repetições/sequências
  longas.
- Idade — `/etc/login.defs`: máximo **90** dias, mínimo **7** dias.

!!! note "Cifras (crypto policy)"
    Ciphers/MACs/KEX do SSH e TLS seguem a **crypto-policy do sistema** (já forte
    por padrão no Fedora), em vez de valores fixos no Herd.

## Auditar: `herd-compliance-scan`

O Herd embarca um scanner **OpenSCAP** com o conteúdo do **SCAP Security Guide**
do Fedora. Rode:

```bash
sudo herd-compliance-scan
```

Isso avalia o sistema contra o perfil **`standard`** e gera:

```
/root/herd-compliance-<data>.html      # relatório legível (abra no navegador)
/root/herd-compliance-<data>.xml       # resultados XCCDF (máquina)
/root/herd-compliance-<data>.arf.xml   # ARF: evidência re-renderizável / auditoria
```

Para ver os perfis disponíveis ou rodar outro (aceita os **mesmos apelidos** do
[`herd-harden`](fortalecimento.md) — `standard`, `ospp`, `cis-l1`, `cis-l2`, `pci`
— ou o id completo):

```bash
herd-compliance-scan --list
sudo herd-compliance-scan ospp
```

!!! tip "ARF é a evidência"
    O `.arf.xml` é o formato *machine-readable* que guarda datastream + resultados
    juntos: dá para **re-gerar o relatório depois** sem escanear de novo e é o que
    ferramentas de auditoria/agregação consomem.

!!! tip "Copiar o relatório para ver no seu PC"
    ```bash
    scp usuario@<ip>:/root/herd-compliance-*.html .
    ```
    (ou abra o arquivo pelo **Terminal**/**Arquivos** do Cockpit.)

!!! note "No aarch64"
    O scan lista as regras de auditoria de `chmod`, `chown`, `lchown` e `stime`
    como *não aplicáveis* (*not applicable*). O aarch64 não tem essas chamadas
    de sistema; o Herd audita as chamadas que as substituem (`fchmodat`,
    `fchownat`, `clock_settime`).

!!! info "Por que `standard` é o padrão"
    O perfil `standard` é um baseline equilibrado: fecha o que importa (SSH,
    firewall, SELinux, senha, umask) sem derrubar serviço comum. Por isso é o
    que roda por padrão.

    Os perfis mais rígidos — `cis-l1`, `cis-l2`, `ospp` e `pci` — **vêm no
    sistema e rodam com um comando**, sem licença e sem nada a instalar:

    ```bash
    sudo herd-harden cis-l2        # dry-run por padrão
    sudo herd-harden cis-l2 --apply
    ```

    Eles mexem em muito mais coisa (o CIS Nível 2 avalia 438 regras, contra 75
    do `standard`) e podem quebrar serviços que você usa. Rode primeiro em
    dry-run, leia o que mudaria e decida — a escolha é sua, não uma limitação
    da edição.

## Verificar o software

O checksum da imagem e a assinatura dele provam que a imagem chegou inteira e é
nossa — veja [Download e verificação](download.md). Depois de instalar, estas
quatro conferências mostram que o sistema confia nas chaves certas e exige as
assinaturas delas. Você mesmo roda todas.

### 1. As chaves estão instaladas?

As chaves públicas do Herd vêm dentro do sistema, no pacote
`capivaraos-herd-repos`:

```bash
sudo rpm -q gpg-pubkey --qf '%{VERSION}  %{SUMMARY}\n' | grep -i capivaraos
```

Tem de listar exatamente duas chaves, a principal e a reserva. Cada linha
começa com a impressão digital da chave do passo 2, em minúsculas e sem
espaços. Nenhuma outra chave pode ter o nome CapivaraOS. Se a lista vier vazia
num servidor novo, faça antes a conferência 2 e depois rode `sudo systemctl
start dnf5-automatic.service` uma vez (isso também instala as atualizações de
segurança pendentes) e confira de novo.

### 2. As impressões digitais batem?

Este é o passo que importa. Compare o que está na sua máquina com os valores
publicados aqui:

```bash
gpg --show-keys --with-fingerprint /etc/pki/rpm-gpg/RPM-GPG-KEY-capivaraos-herd
```

O arquivo tem de ter uma chave, e a impressão digital dela **tem de ser
exatamente**:

```
C852 6722 0A81 18C9 864F  0648 BE5B 82AD C8A2 85C0
```

O sistema também traz uma chave reserva, usada para assinar só quando a chave
principal é trocada, numa rotação planejada ou depois de um comprometimento.
Confira do mesmo jeito:

```bash
gpg --show-keys --with-fingerprint /etc/pki/rpm-gpg/RPM-GPG-KEY-capivaraos-herd-reserve
```

Ele também tem de ter uma chave, e a impressão digital dela **tem de ser
exatamente**:

```
F4EF 73FA F615 7390 BB65  38FF A765 804F 4ADA 507E
```

!!! danger "Se alguma não bater"
    Pare. Uma chave diferente quer dizer que o sistema confia em alguém que não
    somos nós. Não aplique atualizações e avise pelo
    [canal privado de segurança](https://www.capivaraos.org/pt/trust-center.html).

A chave do Herd é **separada** da usada pelas edições desktop
(`75FA 3340 40FD 0150 4AAD  9337 E07F 78EA 4070 11BD`). Comprometer uma não
compromete a outra.

### 3. Os pacotes instalados são assinados?

```bash
rpm -q --qf '%{NAME}: %{RSAHEADER:pgpsig}\n' capivaraos-herd-branding capivaraos-herd-hardening
```

Cada linha tem de terminar em `Key ID be5b82adc8a285c0`. Para conferir um
arquivo de pacote antes de instalar:

```bash
LC_ALL=C rpm -K ./algum-pacote.rpm
# esperado: ...: digests signatures OK
```

Para um pacote alterado, ou assinado por uma chave em que o seu sistema não
confia, o `rpm -K` mostra `SIGNATURES NOT OK`.

### 4. O repositório exige assinatura?

```bash
grep -E 'gpgcheck|repo_gpgcheck' /etc/yum.repos.d/capivaraos-herd.repo
```

Todas as linhas têm de terminar em `1`. O `gpgcheck` confere cada pacote; o
`repo_gpgcheck` confere também o **índice** do repositório — sem ele, quem
controlasse o servidor poderia anunciar outra lista de pacotes, mesmo sem
conseguir assinar os pacotes. Os repositórios do Fedora também usam
`gpgcheck=1`.

!!! warning "O `makecache` não é o teste"
    No dnf5, o `dnf makecache` só **avisa** quando o metadado está mal
    assinado, e ainda sai com 0. Quem recusa é a **transação**. Para testar de
    verdade, faça uma operação real (`dnf check-update` ou `dnf upgrade`) — é
    aí que um repositório adulterado é rejeitado.

### Por que isso vale mesmo se o servidor cair

Cada pacote e o índice do repositório são conferidos contra as chaves públicas
do Herd instaladas no seu sistema. Um arquivo alterado no servidor do
repositório, ou numa CDN na frente dele, não bate mais com a assinatura, então
o seu sistema o recusa. Por isso a confiança está na chave, não em quem
hospeda.

## Ajustar

Toda a configuração vem do pacote `capivaraos-herd-hardening`. Você pode
sobrepor conforme a sua política.

### <a id="ssh"></a>SSH — habilitar senha (com ressalva)

!!! warning "Pense duas vezes"
    Autenticação por senha no SSH aumenta a superfície de ataque (força bruta).
    Prefira **chaves**. Só habilite senha se realmente precisar, e combine com
    `fail2ban`/limites de origem no firewall.

Crie um _drop-in_ que vem **depois** do nosso (ordem alfabética):

```bash
sudo tee /etc/ssh/sshd_config.d/60-local.conf >/dev/null <<'EOF'
PasswordAuthentication yes
EOF
sudo systemctl restart sshd
```

### Ajustar idade de senha

```bash
sudo tee /etc/security/pwquality.conf.d/60-local.conf >/dev/null <<'EOF'
minlen = 14
EOF
# idade: edite /etc/login.defs (PASS_MAX_DAYS / PASS_MIN_DAYS)
```

### Adicionar sua chave SSH

```bash
install -d -m 700 ~/.ssh
echo "ssh-ed25519 AAAA... voce@maquina" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

!!! warning "Vai aplicar `ospp`/`cis` ou o modo FIPS? Não dependa de ed25519"
    Esses perfis trocam a *crypto-policy* do sistema para **FIPS**, que **não
    aceita chaves ed25519** (nem cifras fora do conjunto FIPS). Gere uma chave
    **RSA** (`ssh-keygen -t rsa -b 3072`) ou **ECDSA** (`ssh-keygen -t ecdsa -b 384`)
    **antes** de fortalecer e confirme um login novo. Para o baseline padrão, a
    ed25519 continua ótima. Veja [Fortalecimento em 1 comando](fortalecimento.md).

## Boas práticas para produção

- Exponha o mínimo: só as portas necessárias no `firewalld`.
- Acesse o Cockpit por VPN/túnel, não aberto na internet.
- Mantenha as atualizações automáticas de segurança ligadas, rode o
  `dnf upgrade` com regularidade e planeje os reinícios — veja
  [Atualizar o Herd](atualizar.md).
- Rode o `herd-compliance-scan` periodicamente e trate o que fizer sentido para o
  seu ambiente.

## Criptografia em repouso e FIPS (opcional)

Dois reforços que ficam **desligados por padrão** (para não travar servidor
headless e nuvem) e você habilita quando a sua política pedir.

### Criptografia de disco (LUKS)

Protege os dados **em repouso** (disco roubado/descartado não vaza nada). É uma
decisão de **instalação**. Como o instalador do Herd é em **modo texto** (não tem
o checkbox "Criptografar" da versão gráfica), a criptografia é definida pelo
**kickstart** — o pacote `cryptsetup` já vem no payload da ISO,
então o install cifrado funciona offline. Use o template do
[kickstart do Herd](instalacao-iso.md):

```text
clearpart --all --initlabel
autopart --type=lvm --encrypted --passphrase=SUA-SENHA
```

Aponte o instalador para esse kickstart gerando uma ISO própria
(`KS=meu.ks ./build-iso.sh`, veja o [repositório](https://github.com/capivaraos/capivaraos-herd))
ou passando `inst.ks=<url>` no boot.

Conferir depois:

```bash
lsblk                       # o dispositivo deve aparecer como "crypt"
sudo cryptsetup status luks-<uuid>
```

!!! warning "Servidor headless: a senha é pedida no boot"
    Um volume LUKS pede a **senha a cada boot**. Sem console (físico/IPMI/serial),
    a máquina **não sobe sozinha** depois de reiniciar. Para auto-desbloqueio em
    servidor, o caminho é **NBDE** — `clevis` com **TPM2** (selo local) ou
    **Tang** (chave pela rede). **Não** use LUKS na imagem de **nuvem** (qcow2).

### Modo FIPS

O FIPS 140 força o uso apenas de módulos criptográficos validados e restringe os
algoritmos permitidos. Útil para requisitos governamentais/setoriais.

!!! warning "Modo FIPS não é validação FIPS"
    Ligar o `fips=1` põe o sistema em **modo FIPS**: ele passa a usar só os
    módulos criptográficos que a base entrega para esse modo e recusa algoritmos
    fora do conjunto permitido. Isso é uma **configuração**, não uma validação:
    nem o Herd nem a base se tornam "FIPS certificados" por ligar o modo. A
    validação CMVP é um processo formal, conduzido por laboratório credenciado
    sobre uma versão específica de um módulo. Se o seu requisito exige módulo
    **com validação CMVP**, confirme no
    [CMVP do NIST](https://csrc.nist.gov/projects/cryptographic-module-validation-program/validated-modules)
    o estado da versão exata que você usa — o modo estar ligado não comprova
    validação. Veja também a ressalva sobre conformidade em
    [Fortalecimento em 1 comando](fortalecimento.md).

!!! note "O Fedora não traz mais o `fips-mode-setup`"
    O Fedora [removeu o `fips-mode-setup`](https://fedoraproject.org/wiki/Changes/RemoveFipsModeSetup).
    O FIPS agora se liga com **`fips=1`** no kernel — **de preferência na
    instalação** (ligar depois "tem bugs sutis e não é mais recomendado", segundo
    o Fedora). O initramfs já traz o módulo `fips` e a crypto-policy vira FIPS
    sozinha quando o kernel está em modo FIPS.

**Recomendado — na instalação:** no menu de boot da ISO, edite a entrada
(tecla `e`/`Tab`) e acrescente **`fips=1`** à linha do kernel. O sistema
instalado já sobe em FIPS.

**Pós-instalação (com a ressalva acima):** no Herd o `/boot` é uma partição
separada, então o `fips=1` precisa vir acompanhado de `boot=UUID=<uuid do /boot>`.
Este bloco detecta o UUID sozinho:

```bash
if findmnt /boot >/dev/null 2>&1; then
  UUID=$(sudo blkid -s UUID -o value "$(findmnt -no SOURCE /boot)")
  ARGS="fips=1 boot=UUID=$UUID"
else
  ARGS="fips=1"
fi
sudo grubby --update-kernel=ALL --args="$ARGS"
sudo reboot
```

Conferir:

```bash
cat /proc/sys/crypto/fips_enabled     # 1 = ativo
update-crypto-policies --show          # FIPS
```

Para desativar: remova o `fips=1`
(`sudo grubby --update-kernel=ALL --remove-args="fips=1"`) e reinicie.

!!! warning "Teste o acesso antes de depender disso"
    O modo FIPS **restringe algoritmos**: em especial, **chaves SSH ed25519
    deixam de ser aceitas** (use **RSA** ou **ECDSA**), além de cifras e
    certificados fora do conjunto aprovado. **Confirme o login SSH numa segunda
    sessão** logo após reiniciar, antes de fechar o acesso que você tem.

## Créditos e licenças de terceiros

O `herd-compliance-scan` usa o **[SCAP Security Guide](https://github.com/ComplianceAsCode/content)**
(projeto ComplianceAsCode). O Herd redistribui o datastream do SSG para Fedora
(`ssg-fedora-ds.xml`), licenciado sob **BSD-3-Clause**:

> Copyright (c) 2012-2017, Red Hat, Inc. All rights reserved.
>
> A redistribuição e o uso, em código-fonte ou binário, com ou sem modificação,
> são permitidos desde que atendidas as condições da licença BSD-3-Clause
> (retenção do aviso de copyright, das condições e do *disclaimer*; sem uso do
> nome dos detentores para endosso). O texto integral acompanha o pacote
> `capivaraos-herd-hardening` em `/usr/share/licenses/capivaraos-herd-hardening/`
> e está disponível no [repositório do SSG](https://github.com/ComplianceAsCode/content/blob/master/LICENSE).

Os nomes de perfil (`standard`, `cis`, `cis_server_l1` etc.) vêm do próprio SSG.
"CIS" refere-se aos *benchmarks* do [Center for Internet Security](https://www.cisecurity.org/);
o Herd não reproduz o texto dos *benchmarks*, apenas executa os perfis
correspondentes disponibilizados pelo SSG.

---

*Conteúdo produzido com auxílio de IA, em revisão contínua. Encontrou um erro? [Abra uma issue](https://github.com/capivaraos/capivaraos-herd/issues).*
