# Guia de instalação/adaptação — Arch/CachyOS -> Void Linux

Gerado/atualizado em **2026-12-04** com base em:
- `~/lista_pacman.txt` e `~/lista_aur.txt` (backup do setup antigo)
- pacotes explicitamente instalados no CachyOS atual (`pacman -Qqe`, 277 pacotes)
- verificação de nomes no repositório Void (`xq-api.voidlinux.org`)

> Use ISO **x86_64 glibc** do Void Linux (não musl).

## 1) O que já foi ajustado neste repo

- `void_install_pkgs.txt`: lista limpa para `xbps-install` (pacotes que você usa no CachyOS e que têm equivalente no Void).
- `void_equiv.txt`: mapeamento **mesmo nome / nome diferente / Flatpak / manual / específico do Arch**.
- `setup-void.sh`: pós-instalação idempotente (serviços runit, grupos, sudo, PipeWire, multilib, mkinitcpio opcional).

## 2) Instalação base (resumo)

1. Instale o Void com `void-installer` (glibc).
2. No primeiro boot, conecte à internet e atualize:
   ```sh
   sudo xbps-install -Su
   ```
3. Rode o setup deste repo:
   ```sh
   git clone https://github.com/souandresouza/void-setup.git
   cd void-setup
   sudo sh install.sh
   ```

O `install.sh` copia os arquivos de referência para o seu `$HOME` e chama `setup-void.sh`.

## 3) Pacotes

Instalação manual (se não usar o script):

```sh
sudo xbps-install -S $(cat void_install_pkgs.txt)
```

Notas:
- **Multilib (32-bit/Wine/Steam/vulkan 32-bit):**
  ```sh
  sudo xbps-install -S void-repo-multilib void-repo-multilib-nonfree
  sudo xbps-install -S
  ```
- **Microcode AMD/Intel:** no Void não há `amd-ucode` separado; o microcode vem via `linux-firmware` (pacotes `linux-firmware-amd`/`linux-firmware-intel` já incluídos na lista).
- **Kernel Zen:** não existe equivalente direto do `linux-zen` do Arch no fluxo padrão; use o kernel `linux` do Void.

## 4) Serviços (runit) — equivalente ao que você usava no Arch

No Void, habilitar serviço = symlink em `/var/service`.

```sh
sudo ln -s /etc/sv/dbus /var/service/
sudo ln -s /etc/sv/elogind /var/service/      # padrão recomendado deste setup
sudo ln -s /etc/sv/NetworkManager /var/service/
sudo ln -s /etc/sv/bluetoothd /var/service/
sudo ln -s /etc/sv/cronie /var/service/
sudo ln -s /etc/sv/tlp /var/service/
sudo ln -s /etc/sv/zramen /var/service/
# opcional:
sudo ln -s /etc/sv/sddm /var/service/
```

Conferir:
```sh
sudo sv status /var/service/*
```

**Não use `systemctl`** (Void não usa systemd).

## 5) PipeWire / áudio

Pacotes já contemplados: `pipewire`, `wireplumber`, `alsa-pipewire`, `libjack-pipewire`, `libpulseaudio`.

Ativar integração de sessão (feito pelo `setup-void.sh`, ou manual):
```sh
sudo mkdir -p /etc/pipewire/pipewire.conf.d
sudo ln -s /usr/share/examples/wireplumber/10-wireplumber.conf /etc/pipewire/pipewire.conf.d/
sudo ln -s /usr/share/examples/pipewire/20-pipewire-pulse.conf /etc/pipewire/pipewire.conf.d/
```

No autostart do compositor (Sway/MangoWC):
```conf
exec pipewire
```

Teste:
```sh
wpctl status
pactl info
```

## 6) Seat/session (importante no Wayland)

Este setup usa **`elogind`** como padrão (recomendado para desktop Wayland):
- gerencia `XDG_RUNTIME_DIR`, sessão/seat e power management automaticamente.

O `setup-void.sh` habilita `dbus` + `elogind`.

## 7) Apps que você usa no CachyOS e como ficam no Void

### Disponíveis no Void (nomes ajustados)
- `yay`/AUR -> **não existe**; usar `xbps-src`, Flatpak ou binário manual.
- `waybar-git` -> `Waybar` (pacote com maiúscula).
- `mangowm-git` -> `mangowc`.
- `swaylock-effects` -> `swaylock` (sem efeitos do fork; revise config).
- `swaync` -> `mako` (ajustar binds/scripts de notificação).
- `python-*` (Arch) -> `python3-*` (Void).
- `imagemagick` -> `ImageMagick`.
- `thunar` -> `Thunar`.
- `mpv-full`/`vlc-plugins-all` -> `mpv`/`vlc`.
- `libreoffice-fresh` -> `libreoffice`.

### Flatpak (recomendado para os que não estão no repo)
```sh
flatpak install -y flathub com.brave.Browser
flatpak install -y flathub org.localsend.localsend_app
flatpak install -y flathub dev.zed.Zed
```

### Manuais / build
- `opencode`: instalar via script/binário oficial.
- `wshowkeys-git`: sem pacote; use `wev`.
- `wal-telegram-git`: script manual.
- `glaze`: sem pacote conhecido; build manual.
- `onnxruntime-cpu`: `pip`/`pipx` ou build.
- `swaylock-effects` (se quiser os efeitos): build via `xbps-src`.

## 8) Coisas do Arch que NÃO entram no Void

- `pacman-contrib`, `pkgfile`, `rebuild-detector`, `reflector`, `yay-bin`
- `systemd-boot-manager` (Void não usa systemd)
- `linux-zen` (use `linux` do Void)
- `hwdetect`, `netctl`, `lsb-release`, `ntfsprogs`
- `amd-ucode` pacote separado (microcode já vem pelo firmware)

## 9) Checklist pós-instalação

```sh
xbps-query -s '' | wc -l        # pacotes instalados
sv status /var/service/*        # serviços
id                               # grupos (wheel,audio,video,input,network,storage...)
wpctl status                    # pipewire
pactl info                      # pulse compat
```

Se algo não instalar pelo nome, confirme com:
```sh
xbps-query -Rs <nome>
```
