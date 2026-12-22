# Changelog

Key milestones in the development of CapivaraOS's distros.

> This changelog only covers CapivaraOS's branding and system tweaks — it doesn't include the upstream Fedora, KDE, Xfce or GNOME package history.

---

## CapivaraOS Marsh

### 2.0.1
*December 2026*

**New**

- CapivaraOS Marsh shows version 2.0.1. After the update, a Marsh 2.0.0 system shows 2.0.1 in `/etc/os-release` and fastfetch.
- On Marsh, the wallpapers now come in their own package, `capivaraos-wallpapers`. They look the same as before.
- Marsh 2.0.1 comes with COS Config Center 0.12.1 (see [COS Config Center](#cos-config-center)).

**Fixed**

- On Marsh, the live session no longer locks the screen when idle or after a suspend. The installed system keeps the normal lock.
- On Marsh, the live session no longer sets Portuguese as the fallback language for apps.
- On Marsh, the COS Dev Center installation steps are in Portuguese in a Brazilian Portuguese session and in English otherwise.
- On Marsh, the GPU card in COS Dev Center identifies NVIDIA and AMD graphics cards by their PCI vendor ID, so graphics cards from other makers no longer get the AMD packages (capivara-central 0.3.0-3).
- On Marsh, the GPU card checks RPM Fusion signatures.

### 2.0.0
*November 2026*

The first release of **Series 2**, rebuilt on **Fedora 45** with **KDE Plasma 6.8** on a Wayland session.

**New**

- **Upgrades without reinstalling.** From this release on, the system moves between versions and between generations in place, through the software centre or the terminal, from a signed repository. A snapshot is taken before each generation upgrade. See [Keeping your system updated](update/index.md).
- **COS Dev Center**, which opens at first boot and sets up the workstation: local AI on your own machine, language tracks, dev tools and GitHub.
- **COS Config Center**, with nine modules that handle graphically what used to need a terminal — codecs, keyboard, language, firewall, disks, network, cleanup, logs and diagnostics.
- **A visual identity of our own from boot to desktop**: boot splash, boot menu, icons and theme, with an exclusive wallpaper collection. On Marsh the wallpaper changes with the time of day.
- The media boot menu now shows the CapivaraOS version alongside Fedora's.

**Fixed**

- On an encrypted disk (LUKS), the boot splash drew no password field: the system **looked frozen** on the capybara image, and the password could only be typed by dropping to text mode.
- The default wallpaper was not applied on Fedora 45 and the desktop fell back to Plasma's stock wallpaper.
- The computer name came up as `localhost-live` instead of `capivaraos`. A name you choose yourself is still respected.
- `fastfetch` showed only the capybara, without the system information beside it.
- The installer's final screen no longer shows the feedback block with a QR code pointing outside the project.

### 1.2.4
*August 2026*

- Fix: CapivaraOS Marsh now installs on computers with UEFI firmware. Previously the installation went almost all the way and then failed at the bootloader step, because the installer did not recognize CapivaraOS as its own profile and looked for the boot files in the wrong place.
- Fix: the installed system now boots on a wider range of hardware (for example, netbooks with eMMC storage). Previously, on machines whose storage differed from the one used to build the image, the system could fail to find the disk on first boot and drop into emergency mode.

### 1.2.3
*August 2026*

- Minor licensing fixes to the photo wallpapers.

### 1.2.2
*July 2026*

- New visual identity: the walking capybara logo across all branding — wallpapers, icons, boot splash, login screen and installer.
- The dock's application launcher icon is now the capybara head, replacing the KDE logo.
- Fix: the logo no longer overlaps the text on the live session's welcome screen.
- Fix: the ISO now ships with Fedora updates included, avoiding roughly 1,000 update packages on first boot.
- Fix: the logo and photo credit on the photographic wallpapers are no longer cropped off on 4:3 screens.
- Fix: the logo artwork no longer shows up as an option in the wallpaper picker.

### 1.1.2
*June 2026*

- Plymouth now works correctly — boot animation with the CapivaraOS logo displays properly (fix: missing `plymouth-plugin-script` package).
- GRUB title stays correct — boot menu permanently shows "CapivaraOS Marsh", even after system updates.
- Offline update screen — Plymouth shows progress percentage during boot-time updates.
- Fixed a brief duplicate bottom dock appearing right after login.
- Plasma's welcome screen no longer opens on first login.

### 1.1.0
*June 2026*

- First release ported to Fedora 44, from the original Debian/trixie base.

---

## CapivaraOS Pup

### 2.0.1
*December 2026*

**New**

- CapivaraOS Pup shows version 2.0.1. After the update, a Pup 2.0.0 system shows 2.0.1 in `/etc/os-release`, fastfetch and the boot menu.
- On Pup, the wallpapers now come in their own package, `capivaraos-wallpapers`. They look the same as before.
- Pup 2.0.1 comes with COS Config Center 0.12.1 (see [COS Config Center](#cos-config-center)).

**Fixed**

- On Pup, the live session no longer locks the screen when idle.

### 2.0.0
*November 2026*

The first release of **Series 2**, on **Fedora 45** with **Xfce 4.20**.

**New**

- **Upgrades without reinstalling**, with a signed repository and a snapshot before each generation upgrade. See [Keeping your system updated](update/index.md).
- **COS Dev Center** and **COS Config Center**, the same as the other editions — Pup is light, not cut down.
- A new default wallpaper, **"rio"**, with capybaras in the river, exclusive to Pup.
- The media boot menu now shows the CapivaraOS version.

**Fixed**

- On an encrypted disk (LUKS), the boot splash drew no password field and the system looked frozen.
- The computer name came up as `localhost-live` instead of `capivaraos`.
- `fastfetch` showed only the capybara, without the system information.
- The installer's final screen no longer shows the feedback block with a QR code.
- Fixed the logo placement on the "rio" wallpaper.

!!! warning "Day-to-day updates on Pup"
    On Fedora 45, Xfce's graphical updater does not list our updates — a limitation of that component, not of the repository. On Pup, use `sudo dnf upgrade --refresh`. Details in [Keeping your system updated](update/index.md).

### 1.1.8
*August 2026*

- Fix: CapivaraOS Pup now installs on computers with UEFI firmware. Previously the installation went almost all the way and then failed at the bootloader step, because the installer did not recognize CapivaraOS as its own profile and looked for the boot files in the wrong place.
- Fix: the installed system now boots on a wider range of hardware (for example, netbooks with eMMC storage). Previously, on machines whose storage differed from the one used to build the image, the system could fail to find the disk on first boot and drop into emergency mode.

### 1.1.7
*August 2026*

- Fix: the CapivaraOS wallpaper is now applied automatically on the first login (live and installed). Previously you had to change it manually once for it to stick.

### 1.1.2
*July 2026*

- First public beta release of Pup, available to download.
- New visual identity: the walking capybara logo across all branding — wallpapers, icons, boot splash, login screen and installer.
- Fix: the ISO now ships with Fedora updates included. The updates repository was being silently ignored because it used a name reserved by Anaconda, so images shipped with plain Fedora 44.
- Fix: the logo and photo credit on the photographic wallpapers are no longer cropped off on 4:3 screens.
- Fix: the system identification in `os-release` and GRUB now survives future Fedora updates.

### 1.0.0
*June 2026*

- First release of the Xfce spin (Fedora 44), designed for computers with at least 4 GB of RAM.
- Exclusive wallpapers: 13 solid-color backgrounds with the CapivaraOS logo, plus capybara photos from Wikimedia Commons (CC BY/CC BY-SA) with embedded credits.
- Full branding in the graphical installer — shows CapivaraOS logo and colors instead of Fedora's.
- Custom Plymouth boot theme on startup and shutdown.
- LightDM login screen with CapivaraOS visual identity.
- System correctly identified as CapivaraOS Pup in `os-release` and GRUB.

---

## CapivaraOS Snout

### 2.0.1
*December 2026*

**New**

- CapivaraOS Snout shows version 2.0.1. After the update, a Snout 2.0.0 system shows 2.0.1 in `/etc/os-release`, fastfetch and the boot menu.
- On Snout, the wallpapers now come in their own package, `capivaraos-wallpapers`. They look the same as before.
- Snout 2.0.1 comes with COS Config Center 0.12.1 (see [COS Config Center](#cos-config-center)).

**Fixed**

- On Snout, the GPU card in COS Dev Center identifies NVIDIA and AMD graphics cards by their PCI vendor ID, so graphics cards from other makers no longer get the AMD packages (capivara-central 0.2.3-2).
- On Snout, the GPU card checks RPM Fusion signatures.

### 2.0.0
*November 2026*

The first release of **Series 2**, on **Fedora 45** with **GNOME 51** on a Wayland session, with no layout modifications.

**New**

- **Upgrades without reinstalling**, with a signed repository and a snapshot before each generation upgrade. See [Keeping your system updated](update/index.md).
- **COS Dev Center** and **COS Config Center**.
- An icon set of our own, curated extensions and an exclusive wallpaper collection, including one only Snout has.

**Fixed**

- On an encrypted disk (LUKS), the boot splash drew no password field and the system looked frozen.
- The computer name came up as `localhost-live` instead of `capivaraos`.
- `fastfetch` showed only the capybara, without the system information.
- The installer's final screen no longer shows the feedback block with a QR code.

### 1.1.15
*August 2026*

- Fix: the login screen shows up correctly again. Previously, when automatic login was turned off, the system did not show the login screen and instead entered an empty session — with no user list and no password field —, and in that state the Terminal could not be opened. Cause: a missing line in the GNOME login screen configuration, introduced when customizing the login wallpaper.
- The Terminal now comes pinned to the app dock for easier access.

### 1.1.9
*August 2026*

- Fix: CapivaraOS Snout now installs on computers with UEFI firmware. Previously the installation went almost all the way and then failed at the bootloader step, because the installer did not recognize CapivaraOS as its own profile and looked for the boot files in the wrong place.
- Fix: the installed system now boots on a wider range of hardware (for example, netbooks with eMMC storage). Previously, on machines whose storage differed from the one used to build the image, the system could fail to find the disk on first boot and drop into emergency mode.

### 1.1.6
*August 2026*

- Minor licensing fixes to the photo wallpapers.

### 1.1.5
*July 2026*

- First public beta release of Snout, available to download.
- New visual identity: the walking capybara logo across all branding — wallpapers, icons, boot splash, GDM login screen and installer.
- Fix: the ISO now ships with Fedora updates included. The updates repository was being silently ignored because it used a name reserved by Anaconda.
- Fix: the logo in GNOME's "About" panel is no longer cropped at the edges.
- Fix: the system identification and the CapivaraOS logo now survive future Fedora updates — three mechanisms meant to reapply them were never actually running.

### 1.0.0
*June 2026*

- First release of the GNOME spin, with its own branding package (`capivaraos-branding`), wallpapers, boot/login theme, and GDM background via dconf.
- Stock Fedora Workstation GNOME environment, with no dock, global menu, or third-party themes.

---

## COS Config Center

Updates to the app that reach installed Marsh, Pup and Snout systems through the regular system updates.

### 0.12.1
*December 2026*

- On Marsh, Pup and Snout, the **Codecs and extra repositories** page checks the RPM Fusion packages against the RPM Fusion keys before it turns on RPM Fusion. If any check fails, RPM Fusion is not turned on and its packages are not installed.

### 0.12.0
*November 2026*

- On KDE Plasma (Marsh), the widget pinned to the desktop stays on the desktop, without a title bar. On GNOME (Snout) and Xfce (Pup) it opens as a floating window.

---

## Herd by CapivaraOS

### 2.0.1
*December 2026*

Herd 2.0.1 is based on **Fedora 45**, for x86_64 and aarch64.

- **Security fix:** the syscall audit rules of `capivaraos-herd-hardening` take effect (2.0.0-3). Herd 2.0.0 servers receive it with the daily security updates; reboot after the update. See the [release notes](https://github.com/capivaraos/capivaraos-herd/releases/tag/herd-2.0.1) and the [security advisory](https://github.com/capivaraos/capivaraos-herd/security/advisories/GHSA-x5j9-rj3q-757h).
- **aarch64 images**: installer ISO and qcow2 for 64-bit ARM with UEFI firmware, tested by QA in QEMU virtual machines. See [Download and verify](herd/download.md).
- The UEFI installer no longer stops on a `grubby` question.
- `herd-upgrade`: detects an LVM root as a normal user; the Snapper snapshot code is removed; advises the optional LVM snapshot after the download.

### 2.0.0
*November 2026*

Herd 2.0.0 is based on **Fedora 45**, for x86_64.

**New**

- **A signed Herd update repository.** Herd packages now update with `dnf`, like the rest of the system. Each package and the repository index are signed with the Herd key, and dnf checks both signatures. See [Keeping Herd updated](herd/update.md).
- **Automatic security updates.** Once a day, Herd installs the updates marked as security fixes. It never reboots on its own: you choose when. The policy is in `/etc/dnf/automatic.conf`.
- **`herd-upgrade`**, which checks whether Herd can move to a newer Fedora base. By default it only checks. It refuses to download when the Herd repository has no packages for the target Fedora release; today no newer release has them.
- **A reserve Herd signing key**: Herd systems trust a second public key alongside the main one. Its fingerprint is in [Security](herd/security.md).
- **Signed Herd image checksums**: `SHA256SUMS.asc` lets you check that a Herd image is ours. See [Download and verify](herd/download.md).

**Herd 1.0.1**

- Running Herd 1.0.1? See [how to upgrade it to 2.0 without reinstalling](herd/upgrade-1x.md).

### 1.0.1
*August 2026*

- One-command hardening: new `herd-harden`, which applies SCAP Security Guide profiles (OSPP, CIS, PCI-DSS) via Ansible, with a dry-run preview by default.
- Compliance report with evidence: `herd-compliance-scan` now accepts profile aliases and also produces an ARF file (auditing evidence), alongside HTML/XML.
- FIPS mode documented for Fedora 44 (via `fips=1` on the kernel) and disk encryption (LUKS) as opt-in options.
- The line is now branded **Herd by CapivaraOS**.

### 1.0.0
*August 2026*

- First stable release of the server line: headless Fedora 44 base, SELinux enforcing, hardened SSH, restrictive firewall, auditing on, and the Cockpit web console included.
- qcow2 images (cloud/cloud-init) and a branded installer ISO (x86_64).
