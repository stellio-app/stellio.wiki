> 🇵🇹 [Início](pt-Home) · **Instalação** · [Primeiros passos](pt-Getting-Started) · [Guia passo a passo](pt-How-To) · [Biblioteca](pt-Library) · [Impressoras](pt-Printers) · [Filamento](pt-Filament) · [Transferências](pt-Downloads) · [Inteligência artificial](pt-AI) · [Custos e gestão](pt-Costs-and-Management) · [Acesso remoto e móvel](pt-Remote-Access) · [Edição servidor](pt-Server-Edition) · [Definições e dados](pt-Settings-and-Data) · [Resolução de problemas](pt-Troubleshooting) · [Contribuir](pt-Contributing) · [Novidades](pt-Changelog)

# Instalação

| Plataforma | Ficheiro / método | Modo |
|---|---|---|
| 🪟 Windows | `Stellio-Setup-<version>.exe` | Aplicação de secretária |
| 🪟 Windows portátil | `Stellio-v<version>-portable-win64.zip` | Aplicação de secretária, sem instalação |
| 🍎 macOS | `.dmg` (Apple Silicon `arm64` ou Intel `x86_64`) | Aplicação de secretária |
| 🐧 Linux | `Stellio-v<version>-x86_64.AppImage` | Aplicação de secretária |
| 🍓 Raspberry Pi / Linux | `install-pi.sh` | Servidor (navegador) |
| 🖥️ Proxmox VE | `stellio-lxc.sh` | Contentor LXC com um só comando |
| 📲 Android | APK complementar | Ver [Acesso remoto e móvel](pt-Remote-Access) |

Todos os ficheiros estão na página [Releases](https://github.com/stellio-app/stellio/releases), cada um com uma soma de verificação `.sha256`.

## Windows

1. Transfira o instalador a partir das Releases.
2. Execute `Stellio-Setup-<version>.exe`.
3. Pronto.

**Versão portátil**: descompacte em qualquer lugar (disco, pen USB) e execute `Stellio.exe`. Os seus dados ficam na pasta `data` junto do executável (mantenha o ficheiro `portable.flag`).

> ⚠️ O instalador **não está assinado**: o Windows SmartScreen pode mostrar um aviso. Verifique o `.sha256` se quiser; a atualização integrada confirma-o antes de instalar.

## macOS

Abra o `.dmg` e arraste o Stellio para Aplicações. Escolha o ficheiro adequado ao seu Mac: `arm64` (M1, M2, M3…) ou `x86_64` (Intel). As versões não são notarizadas: no primeiro arranque, clique com o botão direito → **Abrir**.

> Se o ecrã ficar branco: a porta 5000 pode estar ocupada pelo «Recetor AirPlay» do macOS. O Stellio escolhe então automaticamente outra porta livre. Ver [Resolução de problemas](pt-Troubleshooting).

## Linux (AppImage)

```bash
chmod +x Stellio-v*-x86_64.AppImage
./Stellio-v*-x86_64.AppImage
```
O AppImage inclui as suas informações de atualização (`.zsync`).

## Raspberry Pi / servidor Linux

Modo **servidor sem interface**: o Stellio funciona em segundo plano e usa-se a partir de um navegador. Detalhes em [Edição servidor](pt-Server-Edition).

```bash
curl -O https://raw.githubusercontent.com/stellio-app/stellio/main/install-pi.sh
chmod +x install-pi.sh
./install-pi.sh
```

## Proxmox VE

Na **Shell do anfitrião Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/stellio-app/stellio/main/stellio-lxc.sh)"
```
Detalhes em [Edição servidor](pt-Server-Edition).

## Atualizações

- **Secretária**: o Stellio deteta novas versões no GitHub e aplica um patch `.zip` (o mesmo mecanismo no Windows, macOS e Linux). O widget «Atualização» do painel abre a janela de atualização.
- **Servidor**: a mesma atualização automática, ou `update-stellio` (contentor LXC) / `./install-pi.sh` (Raspberry Pi).
- No primeiro arranque de cada versão, os módulos em falta (orçamentos PDF, importação de folhas de cálculo, notificações…) são transferidos automaticamente.

---
<sub>🌍 [🇫🇷 Français](fr-Installation) · [🇬🇧 English](en-Installation) · [🇩🇪 Deutsch](de-Installation) · [🇪🇸 Español](es-Installation) · [🇮🇹 Italiano](it-Installation) · [🇨🇳 中文](zh-Installation) · [🇯🇵 日本語](ja-Installation) · [Todos os idiomas](Home)</sub>
