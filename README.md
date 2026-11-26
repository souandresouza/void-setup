# void-setup

Meu setup pós-instalação do **Void Linux (x86_64 / glibc / runit)**, convertido do Arch.
A ideia: instalar o Void com o `void-installer`, dar boot, e rodar **um comando** para ter os pacotes, serviços, grupos, PipeWire e configurações prontos.

> **Importante:** use a ISO **glibc**, não musl. Wine, Steam, driver NVIDIA e apps fechados não funcionam bem em musl.

## Uso rápido (logo após instalar o Void)

Logado como seu usuário, com internet:

```sh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/souandresouza/void-setup/main/bootstrap.sh)"
```

Ou, de forma mais explícita (sem `curl | sh`):

```sh
git clone https://github.com/souandresouza/void-setup.git
cd void-setup
sudo sh install.sh
```

Se quiser só clonar sem rodar nada:

```sh
sh bootstrap.sh --clone-only
```

O instalador faz perguntas antes de cada mudança relevante (seat manager, SDDM, multilib, mkinitcpio, autostart do PipeWire). Nada é aplicado sem confirmação, e pode ser rodado quantas vezes quiser.

## O que o instalador configura

- Instala os pacotes de `void_install_pkgs.txt` (214 nomes XBPS, já convertidos dos meus `lista_pacman.txt` + `lista_aur.txt`).
- Habilita serviços runit via symlinks: `dbus`, **elogind** (ou `seatd`), `NetworkManager`, `bluetoothd`, `cronied`, `tlp`, `zramen`, `iptables` e opcionalmente `sddm`.
- Ajusta grupos do usuário (`wheel`, `audio`, `video`, `input`, `network`, `storage`, etc.) e habilita `sudo` para `wheel` se ainda não estiver.
- Configura o PipeWire com `wireplumber` + interface PulseAudio (`10-wireplumber.conf` e `20-pipewire-pulse.conf`).
- Opcionalmente habilita os repos `multilib` / `multilib-nonfree` e troca `dracut` por `mkinitcpio`.

## Conteúdo do repo

| Arquivo | Função |
|---|---|
| `bootstrap.sh` | Clona/atualiza o repo e chama o instalador |
| `install.sh` | Copia os arquivos de referência para o home e chama `setup-void.sh` |
| `setup-void.sh` | O instalador em si (idempotente) |
| `void_install_pkgs.txt` | Lista limpa de pacotes XBPS |
| `void_equiv.txt` | Relatório: diretos / renomeados / Flatpak / manuais / específicos do Arch |
| `void_install_guide.md` | Guia completo de instalação e adaptações |
| `lista_pacman.txt`, `lista_aur.txt` | Listas originais do Arch |

## Apps que não vêm dos repos (Flatpak)

```sh
flatpak install -y flathub com.brave.Browser
flatpak install -y flathub org.localsend.localsend_app
flatpak install -y flathub dev.zed.Zed
```

## Diferenças em relação ao Arch que o setup já trata

| Arch | Void |
|---|---|
| `systemctl enable foo` | `ln -s /etc/sv/foo /var/service/` |
| systemd-logind | `elogind` **ou** `seatd` (escolha um; `dbus` obrigatório) |
| `pipewire-pulse` | symlink de `20-pipewire-pulse.conf` |
| `mkinitcpio` padrão | `dracut` padrão (trocável) |
| pacote `waybar` | pacote `Waybar` (maiúscula), binário `waybar` |
| AUR | `xbps-src` / Flatpak |

## Documentação oficial usada

- https://docs.voidlinux.org/installation/index.html
- https://docs.voidlinux.org/xbps/index.html
- https://docs.voidlinux.org/config/services/index.html
- https://docs.voidlinux.org/config/session-management.html
- https://docs.voidlinux.org/config/media/pipewire.html
- https://docs.voidlinux.org/config/kernel.html

## Observação

Este repo **não contém dotfiles pessoais** (nem tokens, nem config sensível). Os arquivos de config do compositor/barra continuam sendo copiados do seu backup; o guia lista as adaptações necessárias (`swaylock-effects`, `mangowm` → `mangowc`, `swaync` → `mako`, etc.).
