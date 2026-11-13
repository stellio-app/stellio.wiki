> 🇵🇹 [Início](pt-Home) · [Instalação](pt-Installation) · [Primeiros passos](pt-Getting-Started) · [Guia passo a passo](pt-How-To) · [Biblioteca](pt-Library) · [Impressoras](pt-Printers) · **Filamento** · [Transferências](pt-Downloads) · [Inteligência artificial](pt-AI) · [Custos e gestão](pt-Costs-and-Management) · [Acesso remoto e móvel](pt-Remote-Access) · [Edição servidor](pt-Server-Edition) · [Definições e dados](pt-Settings-and-Data) · [Resolução de problemas](pt-Troubleshooting) · [Contribuir](pt-Contributing) · [Novidades](pt-Changelog)

# Filamento

## Fontes de inventário
| Fonte | Detalhes |
|---|---|
| **Spoolman** | Deteção automática na rede. O Stellio **já não lhe escreve** o consumo (evita a contagem a dobrar). |
| **Manual** | Bobinas introduzidas à mão, importação Excel/CSV. |
| **TigerTag** | Identificação NFC/RFID. Início de sessão com e-mail e palavra-passe (só se guarda um token cifrado) ou reutilização de uma sessão do TigerTag Studio. **Só leitura.** |
| **OpenPrintTag** | Norma aberta de etiquetas NFC: importação/exportação de ficheiros `.bin`, leitura/escrita a partir da app Android, peso consumido sempre atualizado. |
| **Bambu AMS / Creality CFS** | Leitura dos slots. |

**Open Filament Database**: procure uma bobina por marca, material e cor e crie-a com um clique (peso, diâmetro e densidade preenchidos).

## No dia a dia
- **Consumo automático** ao enviar ao slicer, com verificação de compatibilidade (há material suficiente?).
- **Alertas de stock baixo** no arranque, limite ajustável, caixa «A encomendar» e ligação de compra.
- **Voltar a comprar uma bobina**: primeiro a loja do fabricante (Arianeplast, Bambu Lab, Polymaker, eSUN, Sunlu…), depois lojas gerais; o stock é verificado automaticamente quando o site o permite.
- **Secagem**: registo, estado (seca / precisa de secagem) consoante o material, temperatura e duração sugeridas, lembretes.
- **Ficha da bobina**: impressões, gramas, custo e diferença não acompanhada.

## Pesagem e previsão
O bloco **Pesagem e previsão de filamento** estima a **data de esgotamento** de cada bobina a partir do seu consumo diário.
- O peso restante vem de uma pesagem manual ou do TigerTag.
- Os pesos do TigerTag alimentam **apenas a previsão**: só aparecem aqui para uma bobina **prestes a acabar** (14 dias ou menos). O resto está no inventário.
- Um formulário de pesagem manual está sempre disponível.

[![O inventário de filamento e o bloco «Pesagem e previsão»](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/pt/filament.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/pt/filament.png)

## Previsão de consumo
A biblioteca pode mostrar um **aviso de reposição** quando o stock não chega para os seus favoritos.

---
<sub>🌍 [🇫🇷 Français](fr-Filament) · [🇬🇧 English](en-Filament) · [🇩🇪 Deutsch](de-Filament) · [🇪🇸 Español](es-Filament) · [🇮🇹 Italiano](it-Filament) · [🇨🇳 中文](zh-Filament) · [🇯🇵 日本語](ja-Filament) · [Todos os idiomas](Home)</sub>
