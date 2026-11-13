> 🇵🇹 [Início](pt-Home) · [Instalação](pt-Installation) · [Primeiros passos](pt-Getting-Started) · [Guia passo a passo](pt-How-To) · [Biblioteca](pt-Library) · [Impressoras](pt-Printers) · [Filamento](pt-Filament) · [Transferências](pt-Downloads) · [Inteligência artificial](pt-AI) · [Custos e gestão](pt-Costs-and-Management) · [Acesso remoto e móvel](pt-Remote-Access) · [Edição servidor](pt-Server-Edition) · [Definições e dados](pt-Settings-and-Data) · **Resolução de problemas** · [Contribuir](pt-Contributing) · [Novidades](pt-Changelog)

# Resolução de problemas

Antes de mais: exporte o **diagnóstico** (Definições → Diagnóstico) e guarde-o para um relatório.

## O ecrã fica branco no arranque (macOS)
A porta **5000** está muitas vezes ocupada pelo *Recetor AirPlay* (um 403 no Safari). O Stellio escolhe agora **automaticamente** uma porta livre (5001–5030). Caso contrário: Definições do Sistema → Geral → AirDrop e Handoff → desative o *Recetor AirPlay*. Registo: `~/.stellio/stellio.log` (vazio no nível normal: ative o modo debug).

## O contentor LXC fica inacessível
A partir da shell do Proxmox:
1. `pct status <CTID>` e depois `pct start <CTID>` se estiver parado.
2. `pvesm status`: **armazenamento cheio**? É a causa mais frequente quando o armazenamento é partilhado.
3. `pct exec <CTID> -- free -m` e `dmesg -T | grep -i "oom\|killed process"`: falta de memória.
4. `pct exec <CTID> -- ip -4 a`: o IP de DHCP mudou? Reserve-o no router.
5. `pct exec <CTID> -- systemctl status stellio` e `journalctl -u stellio -n 100`.

Desde a 1.0.7, a vigilância automática trata os casos habituais; veja `journalctl -t stellio-watchdog`.

## As miniaturas são lentas ou não aparecem
- Escolha *Definições → Desempenho das miniaturas*: **Eco** numa máquina pequena.
- Os ficheiros muito pesados mantêm uma miniatura de substituição após um tempo limite.
- A geração faz pausa enquanto usa a aplicação: é normal.

## A minha impressora não é detetada
- Verifique se está na mesma rede (VLAN, Wi-Fi de convidados).
- Adicione-a à mão com o seu endereço IP e a sua chave.
- Bambu Lab: ative o modo LAN; Klipper: a API do Moonraker tem de estar acessível.

## Falta a foto de fim de impressão
Ative a caixa *Foto de fim de impressão* na impressora (tal como a vigilância por IA e a tomada inteligente) e verifique se a câmara responde.

## «Módulo em falta»
No primeiro arranque de cada versão, o Stellio transfere os módulos em falta. Verifique a ligação à internet; não defina `STELLIO_NO_AUTO_INSTALL` salvo necessidade.

## O Windows SmartScreen / macOS bloqueia a aplicação
Os instaladores não estão assinados. Verifique o `.sha256` e depois *Mais informações → Executar mesmo assim* (Windows) ou clique com o botão direito → *Abrir* (macOS).

## Obter ajuda
[GitHub Issues](https://github.com/stellio-app/stellio/issues), [Discord](https://discord.gg/ySxpHvS6bd) ou **Sugestões e erros** na aplicação. Indique: versão do Stellio, sistema, passos para reproduzir, registo exportado.

---
<sub>🌍 [🇫🇷 Français](fr-Troubleshooting) · [🇬🇧 English](en-Troubleshooting) · [🇩🇪 Deutsch](de-Troubleshooting) · [🇪🇸 Español](es-Troubleshooting) · [🇮🇹 Italiano](it-Troubleshooting) · [🇨🇳 中文](zh-Troubleshooting) · [🇯🇵 日本語](ja-Troubleshooting) · [Todos os idiomas](Home)</sub>
