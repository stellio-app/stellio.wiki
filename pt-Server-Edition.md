> 🇵🇹 [Início](pt-Home) · [Instalação](pt-Installation) · [Primeiros passos](pt-Getting-Started) · [Guia passo a passo](pt-How-To) · [Biblioteca](pt-Library) · [Impressoras](pt-Printers) · [Filamento](pt-Filament) · [Transferências](pt-Downloads) · [Inteligência artificial](pt-AI) · [Custos e gestão](pt-Costs-and-Management) · [Acesso remoto e móvel](pt-Remote-Access) · **Edição servidor** · [Definições e dados](pt-Settings-and-Data) · [Resolução de problemas](pt-Troubleshooting) · [Contribuir](pt-Contributing) · [Novidades](pt-Changelog)

# Edição servidor

A **edição servidor** ativa-se em Linux (Raspberry Pi, VM, LXC, Docker) ou com `STELLIO_HEADLESS=1`. O Windows e o macOS mantêm a aplicação de secretária. O Stellio funciona em segundo plano e usa-se a partir de um navegador: `http://<ip>:5000`.

## Raspberry Pi / Linux
Requisitos: recomenda-se Raspberry Pi 4 ou 5, Raspberry Pi OS de **64 bits**.

O `install-pi.sh` instala as dependências do sistema (`ffmpeg`, `unrar`, bibliotecas de renderização 3D), um ambiente Python dedicado e um **serviço systemd** `stellio` que arranca com o sistema e reinicia em caso de falha.

```bash
sudo systemctl status stellio
sudo systemctl restart stellio
sudo journalctl -u stellio -f
```
Pouca RAM? Aumente o swap se a instalação das dependências Python falhar e volte a executar o script.

## Proxmox VE (contentor LXC)
O script `stellio-lxc.sh` propõe definições **predefinidas** ou **avançadas** (CTID, núcleos, RAM, disco, bridge, VLAN, DHCP ou IP fixo, armazenamento, pasta do anfitrião a montar) e depois:
- cria um contentor **Debian 12 sem privilégios** (2 núcleos, 2 GB de RAM, 32 GB de disco, arranque automático);
- instala nele o Stellio com o `install-pi.sh`;
- mostra o endereço `http://<ip-do-contentor>:5000` e a palavra-passe de root.

```bash
pct exec <CTID> -- update-stellio              # atualizar
pct exec <CTID> -- journalctl -u stellio -f    # registos
```
- **Modo não interativo**: variáveis `var_mode=default var_cpu=4 var_ram=4096 var_disk=16 var_ip=192.168.1.50/24 var_gw=192.168.1.1` (lista no início do script).
- **Armazenamento**: `var_choose_storage=1`, `var_storage`, `var_template_storage`.
- **Idioma** do script: `var_lang=pt` (fr, en, de, es, pt, it, zh, ja).
- **Fontes**: neste contentor só são propostas as partilhas **SMB/NFS**. Com `var_mount=/host:/mnt/models`, também é permitida a «Pasta local». Definição: `/etc/systemd/system/stellio.service.d/sources.conf` (`STELLIO_ALLOWED_SOURCE_TYPES`).

## Salvaguardas (1.0.7)
O `install-pi.sh` configura:
- uma **vigilância a cada minuto** (`stellio-watchdog`): reinicia o Stellio se deixar de responder (3 verificações falhadas, 3 minutos de tolerância após um arranque), arranca-o se estiver parado, reinicia a rede se o endereço IP se perder e limpa registos e cache do apt se o disco tiver menos de 300 MB livres;
- um serviço que **nunca desiste** de reiniciar;
- limites de **CPU 75 %**, **RAM 75 % (abrandamento) / 85 % (limite rígido)**, prioridade baixa, e o Stellio é sacrificado primeiro quando falta memória;
- registos limitados a **100 MB**.

Intervenções da vigilância: `journalctl -t stellio-watchdog`. Os contentores existentes recebem tudo isto com `update-stellio`.

## Particularidades da edição servidor
- ☁️ **IA online** opcional (ver [Inteligência artificial](pt-AI)).
- 📥 **Perfis de slicer**: o Stellio não vê os slicers do seu PC e não se liga às nuvens dos slicers (Orca Cloud, Bambu Cloud…). Exporte os seus perfis (OrcaSlicer: Ficheiro → Exportar → Exportar pacote de predefinições) e importe-os em *Definições → Os meus perfis de slicer*, ou use uma **pasta de perfis vigiada** (Syncthing, partilha de rede, scp…).
- 🐯 **TigerTag**: início de sessão oficial com e-mail e palavra-passe; conta Google? Defina primeiro uma palavra-passe com «Esqueci-me da palavra-passe» na app TigerTag. Alternativa: copiar a pasta de dados do TigerTag Studio para o servidor.
- Após uma atualização, o navegador recarrega automaticamente.

## Variáveis de ambiente
| Variável | Função |
|---|---|
| `STELLIO_HEADLESS` | Força o modo servidor |
| `STELLIO_PORT` | Porta (predefinição 5000) |
| `STELLIO_SERVER_URL` | Endereço público do servidor |
| `STELLIO_DATA_DIR` | Pasta de dados |
| `STELLIO_ALLOWED_SOURCE_TYPES` | Tipos de fonte permitidos (`folder,smb,nfs`) |
| `STELLIO_START_MINIMIZED` | Arrancar minimizado |
| `STELLIO_NO_AUTO_INSTALL` | Desativa a instalação automática de módulos |

---
<sub>🌍 [🇫🇷 Français](fr-Server-Edition) · [🇬🇧 English](en-Server-Edition) · [🇩🇪 Deutsch](de-Server-Edition) · [🇪🇸 Español](es-Server-Edition) · [🇮🇹 Italiano](it-Server-Edition) · [🇨🇳 中文](zh-Server-Edition) · [🇯🇵 日本語](ja-Server-Edition) · [Todos os idiomas](Home)</sub>
