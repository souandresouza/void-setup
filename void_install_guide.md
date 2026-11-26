# Guia de instalação Void Linux — mantendo o setup atual (Arch → Void)

Baseado em `~/lista_pacman.txt`, `~/lista_aur.txt`, `~/void_equiv.txt` e `~/void_install_pkgs.txt`.
Alvo: **x86_64 / glibc / runit**. Não use musl: Wine, Steam, driver NVIDIA e apps fechados quebram.

---

## 0. Antes de mexer no disco

- Faça backup de `~` (principalmente `~/.config/`: sway/hypr, waybar, kitty, zathura, shell, pywal).
- Baixe a ISO **base glibc** em <https://repo-default.voidlinux.org/live/current/> (`void-live-x86_64-<data>-base.iso`).
- Verifique integridade/autenticidade (`sha256sum -c sha256sum.txt --ignore-missing` + `minisign`, conforme Handbook).
- Tenha `~/void_install_pkgs.txt` (214 nomes XBPS) e `~/void_equiv.txt` em mãos ou em outro dispositivo.

> Se quiser btrfs + subvolumes (`@`, `@home`) para o snapper, o instalador não cria subvolumes por você: use o [guia chroot](https://docs.voidlinux.org/installation/guides/chroot.html) ou crie os subvolumes no cfdisk/manualmente antes de formatar.

---

## 1. Instalação base com `void-installer`

1. Boot pela ISO → login `root` / senha `voidlinux` → `void-installer`.
2. **Network**: DHCP ou Wi-Fi (SSID + senha WPA).
3. **Source**: `Network` (ISO base). *(Se usar ISO Xfce, obrigatoriamente `Local`.)*
4. **Hostname / Locale / Timezone / Root password**.
5. **User account**: crie seu usuário. O installer já coloca em `wheel`; depois ajuste os outros grupos.
6. **Partition**:
   - UEFI: GPT, partição EFI de ~512 MiB tipo `EFI System`, montada em `/boot/efi` (vfat).
   - BIOS: MBR.
   - `/` como `Linux filesystem` (btrfs é uma boa escolha, você usa `btrfs-progs` + `snapper`).
   - Swap: partição ou swapfile.
7. **Bootloader**: GRUB no disco correto.
8. **Install** → o instalador instala `base-system`, gera initramfs e instala o GRUB.
9. Reboot, remova a ISO.

Referência oficial: <https://docs.voidlinux.org/installation/live-images/guide.html>

---

## 2. Primeiro update e repositórios

```sh
xbps-install -Syu
xbps-install -S void-repo-multilib void-repo-multilib-nonfree   # 32-bit (Wine, mesa-vulkan-*-32bit)
xbps-install -S void-repo-nonfree                                # só se precisar de firmware/driver proprietário
xbps-install -Syu
xbps-remove -O                                                  # remove órfãos
vkpurge list                                                    # kernels antigos (limpar de vez em quando)
```

Locale (se necessário): descomente em `/etc/default/libc-locales`, rode
`xbps-reconfigure -f glibc-locales`, e defina `LANG=pt_BR.UTF-8` em `/etc/locale.conf`.

---

## 3. Instalar seus pacotes

Tudo que é instalável direto está em `~/void_install_pkgs.txt` (214 nomes únicos: 168 idênticos + 52 renomeados, com alguns alvos repetidos):

```sh
sudo xbps-install -S $(cat ~/void_install_pkgs.txt)
```

Se der erro por pacote inexistente, rode com `xargs -n 20` para identificar qual falhou:

```sh
cat ~/void_install_pkgs.txt | xargs -n 20 sudo xbps-install -S
```

Os 3 apps do Flatpak (Já em `~/void_equiv.txt`, seção 3):

```sh
flatpak install -y flathub com.brave.Browser
flatpak install -y flathub org.localsend.localsend_app
flatpak install -y flathub dev.zed.Zed
```

Kernel / initramfs: o default é **dracut**. Como você tinha `mkinitcpio` no Arch, pode manter o mesmo gerador:

```sh
sudo xbps-install -S mkinitcpio
sudo xbps-alternatives -l -g initramfs
sudo xbps-alternatives -s mkinitcpio
sudo xbps-reconfigure -f linux<x>.<y>
```

Referência: <https://docs.voidlinux.org/config/kernel.html>

---

## 4. Usuário, sudo e grupos

```sh
sudo visudo                 # descomente: %wheel ALL=(ALL) ALL
sudo usermod -aG wheel,audio,video,input,network,storage,plugdev,dialout,usbmon,cdrom,optical,scanner $USER
newgrp -                    # ou logout/login para aplicar
```

Se escolher **seatd** em vez de elogind, inclua `_seatd` na lista acima.

---

## 5. Serviços (runit)

No Void, services = symlinks. Em sistema rodando:

```sh
sudo ln -s /etc/sv/<servico> /var/service/
sudo sv up <servico>
sudo sv status <servico>
```

Em chroot (antes do primeiro boot), linke em `/etc/runit/runsvdir/default/`.

### Essenciais para o seu perfil

```sh
for s in dbus elogind NetworkManager bluetoothd cronied tlp zramen iptables; do
  [ -e /etc/sv/$s ] && sudo ln -s /etc/sv/$s /var/service/
done
```

> Escolha **um** gerenciador de seat:
> - `elogind` (recomendado para o seu stack — resolve `XDG_RUNTIME_DIR`, power, portais, sessão D-Bus);
> - ou `seatd` minimalista (wlroots), com `usermod -aG _seatd $USER`.
>
> Não use ambos ao mesmo tempo. Se usar seatd sem elogind, adicione `acpid`.
> `dbus` é pré-requisito do elogind e do PipeWire.

Login manager: você tinha `sddm`. Ele roda no Void; para iniciar sway nele, crie
`/usr/share/xsessions/sway.desktop` apontando `Exec=sway`. Alternativa simples:
`greetd` + `greetd-tuigreet` (instale à parte) ou iniciar o sway direto no tty:

```sh
dbus-run-session -- sway
```

Referência: <https://docs.voidlinux.org/config/services/index.html> e
<https://docs.voidlinux.org/config/session-management.html>

---

## 6. Wayland / compositor

- O pacote chama-se `Waybar` (**W maiúscula** na instalação), mas o binário continua `waybar` — seu `~/.config/sway/config` não muda.
- `mangowm-git` → `mangowc`: é o sucessor, o formato de config pode diferir; revise `~/.config/mangowc/`.
- `swaylock-effects` → `swaylock`: remova opções de efeitos do config.
- `swaync` → `mako` (ou `dunst`): config diferente, vai precisar adaptar.
- `uwsm` não existe: use `dbus-run-session sway` ou inicie direto pelo greetd/SDDM.
- `wshowkeys` não existe: `wev`/`xev` cobrem o uso típico.
- `wal-telegram-git`: aplique o tema do pywal no Telegram via script/config do app.

Drivers (você tem Intel e AMD):

```sh
sudo xbps-install -S mesa-dri mesa-intel-dri mesa-amdgpu-dri mesa-vulkan-intel mesa-vulkan-radeon linux-firmware
sudo xbps-reconfigure -f linux<x>.<y>
sudo vkpurge list
```

---

## 7. PipeWire (equivalente ao seu pipewire-pulse)

```sh
sudo mkdir -p /etc/pipewire/pipewire.conf.d
sudo ln -s /usr/share/examples/wireplumber/10-wireplumber.conf /etc/pipewire/pipewire.conf.d/
sudo ln -s /usr/share/examples/pipewire/20-pipewire-pulse.conf /etc/pipewire/pipewire.conf.d/
```

No config do compositor: `exec pipewire`. Teste com `wpctl status` e `pactl info`.

Compartilhamento de tela no Wayland: `xdg-desktop-portal-wlr` + `xdg-desktop-portal-gtk` + `slurp` (todos na sua lista). No Firefox, `MOZ_ENABLE_WAYLAND=1`.

Referência: <https://docs.voidlinux.org/config/media/pipewire.html>

---

## 8. Dotfiles e diferenças que ainda exigem atenção

Copie `~/.config` do backup e revise:

| Ajuste | Motivo |
|---|---|
| `~/.config/sway/config` | trocar efeitos do swaylock; `exec Waybar` → `exec waybar`; seat via elogind/seatd |
| `~/.config/waybar/` | config equivalente; `Waybar` é o nome do pacote |
| `~/.config/kitty/`, `zathura`, `nvim`, shell | normalmente 1:1 |
| pywal | `wal` existe; gere os templates novamente (`wal -R`) |
| `nano-syntax-highlighting` | copie os `nanorc` do Arch |
| `brave`, `localsend`, `zed` | Flatpak (seção 3) |
| `opencode` | instale via npm/curl |
| `onnxruntime-cpu` | `pip install onnxruntime` |
| `gst-plugin-va` | sem pacote; use `libva` + `gst-plugins-bad1` |
| `amd-ucode` | sem pacote separado; vem via kernel/`linux-firmware` |

---

## 9. Checagens finais

```sh
xbps-query -m                    # pacotes instalados explicitamente
xbps-query -Rs <nome>            # buscar no repo
sv status /var/service/*         # serviços
wpctl status                     # áudio
loginctl show-session ...        # se elogind
```

---

## Links oficiais

- Instalação: <https://docs.voidlinux.org/installation/index.html>
- XBPS: <https://docs.voidlinux.org/xbps/index.html>
- runit: <https://docs.voidlinux.org/config/services/index.html>
- Sessão/seat: <https://docs.voidlinux.org/config/session-management.html>
- Wayland: <https://docs.voidlinux.org/config/graphical-session/wayland.html>
- PipeWire: <https://docs.voidlinux.org/config/media/pipewire.html>
- Kernel: <https://docs.voidlinux.org/config/kernel.html>
- Bugs/ajuda: <https://github.com/void-linux/void-packages/issues>
