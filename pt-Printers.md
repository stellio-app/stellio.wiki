> 🇵🇹 [Início](pt-Home) · [Instalação](pt-Installation) · [Primeiros passos](pt-Getting-Started) · [Guia passo a passo](pt-How-To) · [Biblioteca](pt-Library) · **Impressoras** · [Filamento](pt-Filament) · [Transferências](pt-Downloads) · [Inteligência artificial](pt-AI) · [Custos e gestão](pt-Costs-and-Management) · [Acesso remoto e móvel](pt-Remote-Access) · [Edição servidor](pt-Server-Edition) · [Definições e dados](pt-Settings-and-Data) · [Resolução de problemas](pt-Troubleshooting) · [Contribuir](pt-Contributing) · [Novidades](pt-Changelog)

# Impressoras

[![Impressoras](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/pt/printers.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/pt/printers.png)

## Marcas suportadas

| Marca | Modelos | Ligação |
|---|---|---|
| **Bambu Lab** | X1/X1C/X1E, X2D, P1P/P1S, P2S, A1/A1 mini, H2D/H2S/H2C | MQTT (LAN + nuvem): acompanhamento, AMS, câmara, descoberta SSDP |
| **Prusa** | MK4, MK3.9, MK3.5, MINI+, XL, CORE One | PrusaLink (HTTP) |
| **Creality** | Séries K1/K2, Ender-3 V3, Hi | WebSocket: acompanhamento, CFS, descoberta UDP |
| **Elegoo** | Centauri Carbon 1 e 2, séries de resina Saturn/Mars | SDCP (WebSocket) |
| **FlashForge** | Adventurer 5M/5M Pro, AD5X | API proprietária |
| **Klipper / Moonraker** | Qualquer máquina Klipper (Voron…) | HTTP: acompanhamento, envio, câmara, horas exatas |
| **OctoPrint** | Qualquer impressora controlada pelo OctoPrint | HTTP |

Os outros modelos que falam o mesmo protocolo costumam funcionar. Diga-nos no GitHub se o seu funciona.

## Adicionar uma impressora
- **Descoberta automática** da rede local (SSDP, difusão UDP, sondagens dirigidas): as impressoras detetadas adicionam-se com um clique.
- Caso contrário, introdução manual (tipo, modelo, endereço, chave de acesso).
- Indique o **volume de impressão** (X, Y, Z): o Stellio avisa antes do envio se a peça for demasiado grande.

## Acompanhamento
- Temperatura, progresso, câmara em direto; miniatura e nome do ficheiro em curso no cartão.
- Contador automático de horas de impressão.
- **Widget flutuante** de progresso; fica à esquerda da seta «subir» quando esta aparece.

## Enviar ao slicer / à impressora
- Janela de envio com **pré-visualização rápida** (peso, tempo estimado), **escolha da bobina** e calibrações recordadas.
- **Verificação antes da impressão**: bobina que precisa de secagem, filamento abrasivo (aconselha-se bico de aço endurecido), calibração em falta, volume de impressão, material suficiente.
- **Reimprimir como da última vez** a partir do histórico.
- **Modo colaborativo leve**: avisa se outro dispositivo estiver a ver o ficheiro ou antes de um envio duplicado.
- **Abrir no slicer** a partir de «Os meus G-codes».
- **Slicer por impressora**: cada impressora pode ter o seu próprio slicer por defeito (OrcaSlicer, QIDIStudio, Bambu Studio…). O envio usa-o com os perfis (definições, filamento) associados a essa impressora e a lista de perfis adapta-se.

[![Um slicer por impressora](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/pt/printer-slicer.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/pt/printer-slicer.png)

## Durante a impressão
- **Tomada inteligente** (Shelly, Tasmota, Home Assistant): o Stellio lê os watts e regista o consumo real (kWh) e o custo.
- **Consumo real de filamento**, registado após a impressão.
- **Foto de fim de impressão** tirada quando a impressão chega aos **100 %** (a peça ainda está na mesa), uma única foto para avaliar *Sucesso/Falha*.
- **Vigilância de falhas por IA** (Ollama com visão, 100 % local): alerta perante esparguete ou peça descolada, **nunca uma paragem automática**.
- **Timelapse** automático (câmara → vídeo MP4, requer ffmpeg).
- **Ligações de partilha do estado**, só de leitura.

## Manutenção
- **Manutenção preditiva** com tarefas próprias de cada marca.
- **Peças de desgaste** (bicos, placas, correias…) com alertas de stock, ligadas às tarefas de manutenção.
- **Calibrações** (fluxo, pressure advance, temperaturas) por filamento e impressora.

---
<sub>🌍 [🇫🇷 Français](fr-Printers) · [🇬🇧 English](en-Printers) · [🇩🇪 Deutsch](de-Printers) · [🇪🇸 Español](es-Printers) · [🇮🇹 Italiano](it-Printers) · [🇨🇳 中文](zh-Printers) · [🇯🇵 日本語](ja-Printers) · [Todos os idiomas](Home)</sub>
