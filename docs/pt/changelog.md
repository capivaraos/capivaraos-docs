# Changelog

Principais marcos do desenvolvimento das distros do CapivaraOS.

> Este changelog cobre a identidade visual e os ajustes de sistema do CapivaraOS — não inclui o histórico de pacotes upstream do Fedora, KDE, Xfce ou GNOME.

---

## CapivaraOS Marsh

### 2.0.1
*Dezembro de 2026*

**Novidades**

- O CapivaraOS Marsh passa a mostrar a versão 2.0.1. Depois da atualização, um Marsh 2.0.0 mostra 2.0.1 no `/etc/os-release` e no fastfetch.
- No Marsh, os papéis de parede passam a vir num pacote próprio, o `capivaraos-wallpapers`. Visualmente, nada muda.
- O Marsh 2.0.1 vem com o COS Config Center 0.12.1 (veja [COS Config Center](#cos-config-center)).

**Correções**

- No Marsh, a sessão live deixa de bloquear a tela por inatividade ou depois de uma suspensão. O sistema instalado mantém o bloqueio normal.
- No Marsh, a sessão live deixa de definir o português como idioma de reserva dos aplicativos.
- No Marsh, as etapas de instalação do COS Dev Center aparecem em português numa sessão em português do Brasil e em inglês nos demais casos.
- No Marsh, o card de GPU do COS Dev Center identifica placas de vídeo NVIDIA e AMD pelo ID de fabricante PCI, e placas de outros fabricantes deixam de receber os pacotes da AMD (capivara-central 0.3.0-3).
- No Marsh, o card de GPU confere as assinaturas do RPM Fusion.

### 2.0.0
*Novembro de 2026*

A primeira versão da **Série 2**, reconstruída sobre o **Fedora 45** com **KDE Plasma 6.8** em sessão Wayland.

**Novidades**

- **Atualização sem reinstalar.** A partir desta versão o sistema sobe de versão e de geração no lugar, pela loja de aplicativos ou pelo terminal, a partir de um repositório assinado. Antes de cada upgrade de geração é tirado um instantâneo do sistema. Veja [Atualizar o sistema](atualizar/index.md).
- **COS Dev Center**, que abre no primeiro boot e monta a estação de trabalho: IA local na sua máquina, trilhas de linguagem, ferramentas de desenvolvimento e GitHub.
- **COS Config Center**, com nove módulos que resolvem no gráfico o que antes pedia terminal — codecs, teclado, idioma, firewall, discos, rede, limpeza, logs e diagnóstico.
- **Identidade visual própria do boot ao desktop**: tela de inicialização, menu de boot, ícones e tema, com coleção de wallpapers exclusiva. No Marsh o papel de parede muda conforme a hora do dia.
- O menu de boot da mídia passa a mostrar a versão do CapivaraOS, além da do Fedora.

**Correções**

- Em disco criptografado (LUKS), a tela de inicialização não desenhava o campo de senha: o sistema **parecia travado** na imagem da capivara, e a senha só podia ser digitada saindo para o modo texto.
- O papel de parede padrão não era aplicado no Fedora 45 e o desktop caía no wallpaper de fábrica do Plasma.
- O nome do computador nascia como `localhost-live` em vez de `capivaraos`. Nome escolhido por você continua sendo respeitado.
- O `fastfetch` mostrava apenas a capivara, sem as informações do sistema ao lado.
- A tela final do instalador deixa de exibir o bloco de feedback com QR que apontava para fora do projeto.

### 1.2.4
*Agosto de 2026*

- Correção: o CapivaraOS Marsh agora instala em computadores com firmware UEFI. Antes, a instalação percorria quase tudo e falhava no passo do carregador de inicialização, porque o instalador não reconhecia o CapivaraOS como um perfil próprio e procurava os arquivos de boot no lugar errado.
- Correção: o sistema instalado passa a iniciar em uma variedade maior de hardware (por exemplo, netbooks com armazenamento eMMC). Antes, em máquinas cujo armazenamento fosse diferente do usado para gerar a imagem, o sistema podia não encontrar o disco no primeiro boot e cair em modo de emergência.

### 1.2.3
*Agosto de 2026*

- Correção de detalhes de licença dos papéis de parede fotográficos.

### 1.2.2
*Julho de 2026*

- Nova identidade visual: logo da capivara caminhando em todo o branding — wallpapers, ícones, tela de boot, tela de login e instalador.
- Ícone do lançador de aplicativos no dock passa a ser a cabeça da capivara, no lugar da logo do KDE.
- Correção: a logo deixa de se sobrepor ao texto na tela de boas-vindas da sessão live.
- Correção: a ISO passa a incluir as atualizações do Fedora, evitando cerca de 1.000 pacotes de atualização no primeiro boot.
- Correção: a logo e o crédito de autoria dos papéis de parede fotográficos deixam de ser cortados em telas 4:3.
- Correção: a arte da logo deixa de aparecer como opção no seletor de papel de parede.

### 1.1.2
*Junho de 2026*

- Plymouth funcional — animação de boot com a logo do CapivaraOS exibe corretamente (corrigido: pacote `plymouth-plugin-script` ausente).
- Título correto no GRUB — o menu de inicialização mostra "CapivaraOS Marsh" permanentemente, mesmo após atualizações do sistema.
- Tela de atualização offline — Plymouth exibe percentual de progresso durante atualizações aplicadas no boot.
- Correção de duplicidade passageira no dock inferior logo após o login.
- Tela de boas-vindas do Plasma não abre mais no primeiro login.

### 1.1.0
*Junho de 2026*

- Primeira versão portada para Fedora 44, a partir da base original em Debian/trixie.

---

## CapivaraOS Pup

### 2.0.1
*Dezembro de 2026*

**Novidades**

- O CapivaraOS Pup passa a mostrar a versão 2.0.1. Depois da atualização, um Pup 2.0.0 mostra 2.0.1 no `/etc/os-release`, no fastfetch e no menu de inicialização.
- No Pup, os papéis de parede passam a vir num pacote próprio, o `capivaraos-wallpapers`. Visualmente, nada muda.
- O Pup 2.0.1 vem com o COS Config Center 0.12.1 (veja [COS Config Center](#cos-config-center)).

**Correções**

- No Pup, a sessão live deixa de bloquear a tela por inatividade.

### 2.0.0
*Novembro de 2026*

A primeira versão da **Série 2**, sobre o **Fedora 45** com **Xfce 4.20**.

**Novidades**

- **Atualização sem reinstalar**, com repositório assinado e instantâneo antes do upgrade de geração. Veja [Atualizar o sistema](atualizar/index.md).
- **COS Dev Center** e **COS Config Center**, os mesmos das outras edições — o Pup é leve, mas não é reduzido.
- Novo papel de parede padrão, **"rio"**, com capivaras no rio, exclusivo do Pup.
- O menu de boot da mídia passa a mostrar a versão do CapivaraOS.

**Correções**

- Em disco criptografado (LUKS), a tela de inicialização não desenhava o campo de senha e o sistema parecia travado.
- O nome do computador nascia como `localhost-live` em vez de `capivaraos`.
- O `fastfetch` mostrava apenas a capivara, sem as informações do sistema.
- A tela final do instalador deixa de exibir o bloco de feedback com QR.
- Correção da posição da logo no papel de parede "rio".

!!! warning "Atualizações do dia a dia no Pup"
    No Fedora 45 o atualizador gráfico do Xfce não lista as nossas atualizações — é limitação do componente, não do repositório. No Pup, use `sudo dnf upgrade --refresh`. Detalhes em [Atualizar o sistema](atualizar/index.md).

### 1.1.8
*Agosto de 2026*

- Correção: o CapivaraOS Pup agora instala em computadores com firmware UEFI. Antes, a instalação percorria quase tudo e falhava no passo do carregador de inicialização, porque o instalador não reconhecia o CapivaraOS como um perfil próprio e procurava os arquivos de boot no lugar errado.
- Correção: o sistema instalado passa a iniciar em uma variedade maior de hardware (por exemplo, netbooks com armazenamento eMMC). Antes, em máquinas cujo armazenamento fosse diferente do usado para gerar a imagem, o sistema podia não encontrar o disco no primeiro boot e cair em modo de emergência.

### 1.1.7
*Agosto de 2026*

- Correção: o papel de parede do CapivaraOS passa a ser aplicado automaticamente já no primeiro login (live e instalado). Antes, era preciso trocá-lo manualmente uma vez para que ele ficasse.

### 1.1.2
*Julho de 2026*

- Primeira versão beta pública do Pup, disponível para download.
- Nova identidade visual: logo da capivara caminhando em todo o branding — wallpapers, ícones, tela de boot, tela de login e instalador.
- Correção: a ISO passa a incluir as atualizações do Fedora. O repositório de updates era ignorado em silêncio por usar um nome reservado pelo Anaconda, e a imagem saía apenas com o Fedora 44 original.
- Correção: a logo e o crédito de autoria dos papéis de parede fotográficos deixam de ser cortados em telas 4:3.
- Correção: a identificação do sistema no `os-release` e no GRUB agora resiste a atualizações futuras do Fedora.

### 1.0.0
*Junho de 2026*

- Primeira versão da spin Xfce (Fedora 44), voltada para computadores com pelo menos 4 GB de RAM.
- Wallpapers exclusivos: 13 planos de fundo de cor sólida com a logo CapivaraOS e fotos de capivaras do Wikimedia Commons (CC BY/CC BY-SA), com créditos embutidos nas imagens.
- Branding completo no instalador gráfico — exibe logo e cores do CapivaraOS em vez do Fedora.
- Tema Plymouth próprio no boot e shutdown.
- Tela de login LightDM com identidade visual CapivaraOS.
- Sistema identificado corretamente como CapivaraOS Pup no `os-release` e no GRUB.

---

## CapivaraOS Snout

### 2.0.1
*Dezembro de 2026*

**Novidades**

- O CapivaraOS Snout passa a mostrar a versão 2.0.1. Depois da atualização, um Snout 2.0.0 mostra 2.0.1 no `/etc/os-release`, no fastfetch e no menu de inicialização.
- No Snout, os papéis de parede passam a vir num pacote próprio, o `capivaraos-wallpapers`. Visualmente, nada muda.
- O Snout 2.0.1 vem com o COS Config Center 0.12.1 (veja [COS Config Center](#cos-config-center)).

**Correções**

- No Snout, o card de GPU do COS Dev Center identifica placas de vídeo NVIDIA e AMD pelo ID de fabricante PCI, e placas de outros fabricantes deixam de receber os pacotes da AMD (capivara-central 0.2.3-2).
- No Snout, o card de GPU confere as assinaturas do RPM Fusion.

### 2.0.0
*Novembro de 2026*

A primeira versão da **Série 2**, sobre o **Fedora 45** com **GNOME 51** em sessão Wayland, sem modificações de leiaute.

**Novidades**

- **Atualização sem reinstalar**, com repositório assinado e instantâneo antes do upgrade de geração. Veja [Atualizar o sistema](atualizar/index.md).
- **COS Dev Center** e **COS Config Center**.
- Conjunto de ícones próprio, extensões curadas e coleção de wallpapers exclusiva, incluindo um só do Snout.

**Correções**

- Em disco criptografado (LUKS), a tela de inicialização não desenhava o campo de senha e o sistema parecia travado.
- O nome do computador nascia como `localhost-live` em vez de `capivaraos`.
- O `fastfetch` mostrava apenas a capivara, sem as informações do sistema.
- A tela final do instalador deixa de exibir o bloco de feedback com QR.

### 1.1.15
*Agosto de 2026*

- Correção: a tela de login volta a aparecer normalmente. Antes, quando o início automático de sessão estava desativado, o sistema não mostrava a tela de login e entrava numa sessão vazia — sem a lista de usuários e sem campo de senha —, e nesse estado não era possível abrir o Terminal. Causa: uma linha faltava na configuração da tela de login do GNOME, introduzida ao personalizar o papel de parede do login.
- O Terminal passa a vir fixado na barra de aplicativos (dock), facilitando o acesso.

### 1.1.9
*Agosto de 2026*

- Correção: o CapivaraOS Snout agora instala em computadores com firmware UEFI. Antes, a instalação percorria quase tudo e falhava no passo do carregador de inicialização, porque o instalador não reconhecia o CapivaraOS como um perfil próprio e procurava os arquivos de boot no lugar errado.
- Correção: o sistema instalado passa a iniciar em uma variedade maior de hardware (por exemplo, netbooks com armazenamento eMMC). Antes, em máquinas cujo armazenamento fosse diferente do usado para gerar a imagem, o sistema podia não encontrar o disco no primeiro boot e cair em modo de emergência.

### 1.1.6
*Agosto de 2026*

- Correção de detalhes de licença dos papéis de parede fotográficos.

### 1.1.5
*Julho de 2026*

- Primeira versão beta pública do Snout, disponível para download.
- Nova identidade visual: logo da capivara caminhando em todo o branding — wallpapers, ícones, tela de boot, tela de login GDM e instalador.
- Correção: a ISO passa a incluir as atualizações do Fedora. O repositório de updates era ignorado em silêncio por usar um nome reservado pelo Anaconda.
- Correção: a logo do painel "Sobre" do GNOME deixa de sair com as bordas cortadas.
- Correção: a identificação do sistema e a logo do CapivaraOS agora resistem a atualizações futuras do Fedora — três mecanismos que deveriam reaplicá-las nunca chegavam a rodar.

### 1.0.0
*Junho de 2026*

- Primeira versão da spin GNOME, com pacote de identidade visual (`capivaraos-branding`), wallpapers, tema de boot/login próprios e fundo do GDM via dconf.
- Ambiente GNOME padrão do Fedora Workstation, sem dock, menu global ou temas de terceiros.

---

## COS Config Center

Atualizações do app que chegam ao Marsh, Pup e Snout já instalados pelas atualizações normais do sistema.

### 0.12.1
*Dezembro de 2026*

- No Marsh, no Pup e no Snout, a página **Codecs e repositórios extras** confere os pacotes do RPM Fusion com as chaves do RPM Fusion antes de ativá-lo. Se alguma verificação falhar, o RPM Fusion não é ativado e os pacotes dele não são instalados.

### 0.12.0
*Novembro de 2026*

- No KDE Plasma (Marsh), o widget fixado na área de trabalho fica na área de trabalho, sem barra de título. No GNOME (Snout) e no Xfce (Pup), ele abre como uma janela flutuante.

---

## Herd by CapivaraOS

### 2.0.1
*Dezembro de 2026*

O Herd 2.0.1 é baseado no **Fedora 45**, para x86_64 e aarch64.

- **Correção de segurança:** as regras de auditoria de chamadas de sistema do `capivaraos-herd-hardening` passam a valer (2.0.0-3). Os servidores Herd 2.0.0 a recebem com as atualizações diárias de segurança; reinicie depois da atualização. Veja as [notas da versão](https://github.com/capivaraos/capivaraos-herd/releases/tag/herd-2.0.1) e o [aviso de segurança](https://github.com/capivaraos/capivaraos-herd/security/advisories/GHSA-x5j9-rj3q-757h).
- **Imagens aarch64**: ISO instaladora e qcow2 para ARM de 64 bits com firmware UEFI, testadas pela QA em máquinas virtuais QEMU. Veja [Download e verificação](herd/download.md).
- O instalador UEFI não para mais numa pergunta sobre o `grubby`.
- `herd-upgrade`: detecta uma raiz em LVM como usuário comum; o código de snapshot do Snapper foi removido; recomenda o snapshot LVM opcional depois do download.

### 2.0.0
*Novembro de 2026*

O Herd 2.0.0 é baseado no **Fedora 45**, para x86_64.

**Novidades**

- **Um repositório de atualizações do Herd assinado.** Os pacotes do Herd agora se atualizam com o `dnf`, como o resto do sistema. Cada pacote e o índice do repositório são assinados com a chave do Herd, e o dnf confere as duas assinaturas. Veja [Atualizar o Herd](herd/atualizar.md).
- **Atualizações automáticas de segurança.** Uma vez por dia, o Herd instala as atualizações marcadas como correção de segurança. Ele nunca reinicia sozinho: você escolhe quando. A política fica em `/etc/dnf/automatic.conf`.
- **`herd-upgrade`**, que verifica se o Herd pode passar para uma base Fedora mais nova. Por padrão ele só verifica. Ele se recusa a baixar quando o repositório do Herd não tem pacotes para a versão de destino do Fedora; hoje nenhuma versão mais nova tem.
- **Uma chave de assinatura reserva do Herd**: o sistema do Herd confia numa segunda chave pública, ao lado da principal. A impressão digital está em [Segurança](herd/seguranca.md).
- **Checksums assinados das imagens do Herd**: o `SHA256SUMS.asc` permite conferir que uma imagem do Herd é nossa. Veja [Download e verificação](herd/download.md).

**Herd 1.0.1**

- Usa o Herd 1.0.1? Veja [como atualizar para a 2.0 sem reinstalar](herd/atualizar-1x.md).

### 1.0.1
*Agosto de 2026*

- Fortalecimento em 1 comando: novo `herd-harden`, que aplica perfis do SCAP Security Guide (OSPP, CIS, PCI-DSS) via Ansible, com pré-visualização (dry-run) por padrão.
- Relatório de conformidade com evidência: o `herd-compliance-scan` passa a aceitar apelidos de perfil e a gerar também um arquivo ARF (evidência para auditoria), além do HTML/XML.
- Modo FIPS documentado para o Fedora 44 (via `fips=1` no kernel) e criptografia de disco (LUKS) como opções opt-in.
- A marca da linha passa a ser **Herd by CapivaraOS**.

### 1.0.0
*Agosto de 2026*

- Primeira versão estável da linha de servidor: base Fedora 44 headless, SELinux enforcing, SSH fortalecido, firewall restritivo, auditoria ativa e console web Cockpit incluído.
- Imagens qcow2 (nuvem/cloud-init) e ISO instaladora brandeada (x86_64).
