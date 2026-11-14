> 🇵🇹 [Início](pt-Home) · [Instalação](pt-Installation) · [Primeiros passos](pt-Getting-Started) · [Guia passo a passo](pt-How-To) · [Biblioteca](pt-Library) · [Impressoras](pt-Printers) · [Filamento](pt-Filament) · [Transferências](pt-Downloads) · [Inteligência artificial](pt-AI) · [Custos e gestão](pt-Costs-and-Management) · **Acesso remoto e móvel** · [Edição servidor](pt-Server-Edition) · [Definições e dados](pt-Settings-and-Data) · [Resolução de problemas](pt-Troubleshooting) · [Contribuir](pt-Contributing) · [Novidades](pt-Changelog)

# Acesso remoto e móvel

## Telemóvel e tablet
- **Código QR** de acesso móvel à biblioteca (**PWA instalável**).
- **App Android complementar**: um código QR próprio (Definições → acesso móvel) transfere o APK. Gere endereços interno e externo com alternância automática, emparelhamento por QR, fotos diretamente a partir de uma impressão e leitura/escrita de etiquetas NFC OpenPrintTag.
- **Atualização da app Android**: ao abrir, uma janela avisa da nova versão publicada no GitHub e propõe descarregá-la e instalá-la com um toque (soma de verificação validada).
- **Modo oficina** em ecrã inteiro para tablet/telemóvel.

[![Atualização da app Android](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/pt/android-update.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/pt/android-update.png)

## Acesso remoto
- **Cloudflare Tunnel** (gratuito, endereço aleatório ou fixo), ou um **endereço personalizado** (nome de domínio, DynDNS, VPN, Tailscale…) para evitar o Cloudflare, com regresso ao Cloudflare com um clique.
- **Ligações de partilha** temporárias (24 h, uso único).

## Contas
- **Contas locais** com código de recuperação e pergunta secreta.
- **Confirmação de sessão**: ao abrir a app com uma sessão guardada, o Stellio pede para confirmar a conta.
- **Contas de convidado só de leitura**: partilhe biblioteca, impressoras e stock sem risco.
- Num PC, o acesso por navegador à app do Windows está bloqueado (token interno): use a janela da aplicação.

## Várias instâncias do Stellio
- As outras instalações da rede local são **detetadas** e adicionam-se com um clique (introduza a sua chave local).
- **Enviar um ficheiro** para outra instância, para a pasta que escolher.
- Widget de estado das instâncias no painel.

## Notificações
- Notificações nativas do **Windows**, notificações do **navegador** (Pi, telemóvel).
- **Push**: ntfy, Telegram, Discord ou webhook, mesmo com a janela fechada (fim de impressão, falha, manutenção, stock).

## Domótica
- **MQTT / Home Assistant**: publicação do estado e descoberta automática; dispositivo MQTT «Stellio» e sensores.

---
<sub>🌍 [🇫🇷 Français](fr-Remote-Access) · [🇬🇧 English](en-Remote-Access) · [🇩🇪 Deutsch](de-Remote-Access) · [🇪🇸 Español](es-Remote-Access) · [🇮🇹 Italiano](it-Remote-Access) · [🇨🇳 中文](zh-Remote-Access) · [🇯🇵 日本語](ja-Remote-Access) · [Todos os idiomas](Home)</sub>
