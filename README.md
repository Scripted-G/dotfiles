
# Arch Linux & Sway Dotfiles

## About

This repository contains the Arch Linux + Sway desktop environment I previously built, configured, and maintained as my daily driver.

The setup was designed around three main priorities:

- A clean tiling workflow for focused work.
- A consistent Tokyo Night visual theme.
- A recoverable system built around Btrfs snapshots.

I kept the configuration modular where it was useful and relatively minimal so I could understand and maintain the system instead of relying on large copied configuration sets.

This project allowed me to develop practical Linux skills beyond operating system installation, including system configuration, package management, virtualization, storage management, and hardware configuration.

The repository is preserved as both a personal reference and a portfolio of my hands-on Linux experience.

## Status

**Historical configuration — no longer my active daily-driver environment.**

This repository documents a previously working personal workstation configuration rather than an actively maintained Arch Linux distribution or installation guide.

Because Arch Linux and its packages continue to evolve, some configuration details or installation steps may require adjustment on newer systems.

## Technical Experience

Building and maintaining this environment provided practical experience with:

- Linux system configuration and administration fundamentals.
- Official repository and AUR package management.
- Modular desktop and shell configuration.
- System service configuration using systemd.
- Btrfs snapshots and automated snapshot management.
- GRUB integration with grub-btrfs for system recovery.
- QEMU/KVM virtualization and libvirt.
- Host firewall and virtual network configuration.
- Hardware and peripheral configuration.
- Configuration management and technical documentation using GitHub.

## Hardware Used With This Setup

The Arch + Sway environment documented in this repository was used with the following hardware:

- **CPU:** AMD Ryzen 9 9900X
- **GPU:** NVIDIA GeForce RTX 5070 Ti
- **RAM:** 64 GB DDR5
- **Monitor:** ASUS ProArt PA278CGV — 27", 2560×1440, 120 Hz

## Environment Overview

| Component | Technology |
|-----------|------------|
| Window Manager | Sway |
| Status Bar | Waybar |
| Terminal | Alacritty |
| Shell | Bash + Starship |
| Application Launcher | Rofi |
| Greeter | greetd + nwg-hello |
| Lock Screen | Swaylock |
| Theme | Tokyo Night |
| Filesystem | Btrfs with Snapper snapshots |
| Bootloader | GRUB with grub-btrfs |
| Virtualization | QEMU/KVM + libvirt |
| Firewall | UFW |

## Repository Structure

    dotfiles/
    ├── assets/                  # Wallpaper
    ├── configs/
    │   ├── sway/               # Sway window manager config
    │   │   ├── config
    │   │   └── config.d/       # Modular config snippets
    │   ├── waybar/             # Status bar
    │   ├── alacritty/          # Terminal emulator
    │   ├── rofi/               # Application launcher
    │   ├── swaylock/           # Lock screen
    │   └── fastfetch/          # System info display
    ├── shell/                   # Shell configurations
    │   ├── .bashrc
    │   ├── .bash_profile
    │   ├── .gitconfig
    │   └── starship.toml
    ├── system/                  # System-level configs (reference only)
    │   ├── greetd/             # Login greeter
    │   ├── nwg-hello/          # Greeter theme
    │   ├── snapper/            # Btrfs snapshot configs
    │   ├── modprobe/           # Kernel module options
    │   └── grub-btrfs/         # GRUB snapshot boot entries
    └── packages/
        ├── official-packages.txt
        └── aur-packages.txt

## Installation

**Historical reference:** The following steps document how this environment was configured when it was in active use, with minor documentation corrections.

They have not been retested as a complete installation procedure on current Arch Linux systems.

Review the configuration files and commands before applying them. Some commands overwrite existing configuration files or modify system-level settings. Back up existing configurations before proceeding.

### Prerequisites

- Arch Linux installed with Sway
- Btrfs filesystem for the documented snapshot configuration
- An AUR helper (paru was used in this setup)

### 1. Clone Repository

```bash
git clone https://github.com/Scripted-G/dotfiles.git ~/dotfiles
```

### 2. Install Packages

Enable the multilib repository:

```bash
sudo nano /etc/pacman.conf
```

Uncomment the `[multilib]` section and its corresponding `Include` line.

Perform a full system upgrade:

```bash
sudo pacman -Syu
```

Avoid refreshing package databases without performing a full system upgrade, as partial upgrades are unsupported on Arch Linux.

Install official packages:

```bash
sudo pacman -S --needed $(cat ~/dotfiles/packages/official-packages.txt)
```

Install the AUR helper if it is not already installed:

```bash
sudo pacman -S --needed base-devel git
git clone https://aur.archlinux.org/paru.git /tmp/paru
cd /tmp/paru
makepkg -si
```

Install AUR packages:

```bash
paru -S --needed $(cat ~/dotfiles/packages/aur-packages.txt)
```

Review AUR packages and their build files before installation.

### 3. Create Config Directory

```bash
mkdir -p ~/.config
```

### 4. Copy User Configs

Back up any existing configuration files before copying.

```bash
cp -r ~/dotfiles/configs/{sway,waybar,alacritty,rofi,swaylock,fastfetch} ~/.config/
```

### 5. Copy Shell Configs

Review and back up existing shell configuration files before replacing them.

```bash
cp ~/dotfiles/shell/.bashrc ~/
cp ~/dotfiles/shell/.bash_profile ~/
cp ~/dotfiles/shell/starship.toml ~/.config/
```

### 6. Install Alacritty Themes

```bash
git clone https://github.com/alacritty/alacritty-theme ~/.config/alacritty/themes
```

### 7. Setup Wallpaper

```bash
mkdir -p ~/Pictures/Wallpapers
cp ~/dotfiles/assets/arch-linux-4k-wallpapers.png ~/Pictures/Wallpapers/
sudo mkdir -p /usr/share/backgrounds
sudo cp ~/dotfiles/assets/arch-linux-4k-wallpapers.png /usr/share/backgrounds/
```

### 8. Reload Sway

From an active Sway session:

```bash
swaymsg reload
```

## System Configuration (Reference)

The following sections document system-level configuration from my previous workstation.

These configurations depend on the installed packages, filesystem layout, hardware, user accounts, and services present on the target system. They should not be applied blindly to another installation.

### Greeter Setup (greetd + nwg-hello)

```bash
sudo cp ~/dotfiles/system/greetd/config.toml /etc/greetd/
sudo cp ~/dotfiles/system/nwg-hello/* /etc/nwg-hello/
```

```bash
sudo usermod -d /var/lib/greeter greeter
sudo mkdir -p /var/lib/greeter
sudo chown greeter:greeter /var/lib/greeter
sudo usermod -aG seat $USER
sudo systemctl enable greetd
```

### Snapper (Btrfs Snapshots)

Snapper was used to manage filesystem snapshots as part of my system recovery strategy.

The following commands assume that Snapper is installed and that the required Btrfs subvolumes and snapshot configuration prerequisites have already been established.

Copying these configuration files alone does not establish a complete Snapper installation.

```bash
sudo cp ~/dotfiles/system/snapper/root /etc/snapper/configs/
sudo cp ~/dotfiles/system/snapper/home /etc/snapper/configs/
sudo systemctl enable --now snapper-timeline.timer
sudo systemctl enable --now snapper-cleanup.timer
```

**Note:** Btrfs snapshots provide a useful system recovery mechanism but are not a substitute for independent backups.

### grub-btrfs

grub-btrfs was used to integrate Btrfs snapshots into the GRUB boot menu.

```bash
sudo cp ~/dotfiles/system/grub-btrfs/config /etc/default/grub-btrfs/
sudo systemctl enable --now grub-btrfsd
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

**Historical configuration note:** The configuration sets `GRUB_BTRFS_GBTRFS_SEARCH_DIRNAME="/grub"` as a workaround for GRUB prefix detection in my previous archinstall EFI boot configuration.

This setting was specific to that installation and may not be appropriate for other GRUB or EFI configurations.

### Xbox Controller (Bluetooth)

Driver and Bluetooth configuration:

```bash
paru -S xpadneo-dkms
sudo cp ~/dotfiles/system/modprobe/bluetooth.conf /etc/modprobe.d/
```

After installing the driver, I also used the following Steam settings to avoid input conflicts:

- "Enable Steam Input for Xbox controllers": OFF
- "Guide button focuses Steam": OFF

These settings reflect my previous hardware and software configuration.

### UFW Firewall

The following rules reflect the firewall configuration used in my previous workstation and virtualization environment.

```bash
sudo ufw enable
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow in on virbr0
sudo ufw allow out on virbr0
sudo ufw default allow routed
```

**Security note:** The permissive routed traffic policy allows forwarded traffic by default, subject to other applicable firewall rules.

This configuration should not be treated as a general-purpose firewall recommendation. Review forwarding requirements, virtual network configuration, and network trust boundaries before reusing these rules.

### Libvirt (Virtual Machines)

QEMU/KVM and libvirt were used to create and manage virtual machines on the Arch workstation.

```bash
sudo systemctl enable --now libvirtd
sudo systemctl enable --now virtnetworkd
sudo usermod -aG libvirt,kvm $USER
```

These commands reflect my previous installation. Libvirt service architecture and activation requirements may differ depending on the installed version and configuration.

Review the required services and group permissions before applying these settings to another system.

## Keybindings

| Key | Action |
|-----|--------|
| `Mod+Return` | Open terminal |
| `Mod+d` | Application launcher (rofi) |
| `Mod+q` | Close window |
| `Mod+Shift+Return` | Lock screen |
| `Mod+Shift+e` | Exit sway |
| `Mod+Shift+r` | Reload sway config |
| `Mod+h/j/k/l` | Focus left/down/up/right |
| `Mod+Shift+h/j/k/l` | Move window |
| `Mod+1-0` | Switch to workspace 1-10 |
| `Mod+Shift+1-0` | Move window to workspace |
| `Mod+f` | Fullscreen |
| `Mod+Shift+space` | Toggle floating |
| `Print` | Screenshot (full screen) |
| `Shift+Print` | Screenshot (select area) |

## Known Quirks

The following behaviors were observed in my previous configuration:

1. **nwg-hello .snapshots warning:** A cosmetic warning associated with the `/home/.snapshots` Snapper subvolume. I did not observe any functional impact.

2. **Greeter screen flicker:** Brief screen flickering during login screen initialization when using dual monitors with rotation.

These observations are preserved for reference and have not been investigated further.

## Project Reflection

This project represents an important stage in my development as a Linux user.

Using Arch as a daily driver encouraged me to explore how individual system components interact and how configuration decisions affect the overall desktop environment.

Rather than simply installing an operating system, I built an environment around my own requirements, maintained its configuration, and documented the results for future use.

Although this is no longer my active workstation configuration, the experience continues to inform my learning in Linux, virtualization, networking, and system administration.

## License

This project is licensed under the MIT License. See `LICENSE` for details.
