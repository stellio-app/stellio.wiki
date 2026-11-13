> 🇵🇹 [Início](pt-Home) · [Instalação](pt-Installation) · [Primeiros passos](pt-Getting-Started) · [Guia passo a passo](pt-How-To) · [Biblioteca](pt-Library) · [Impressoras](pt-Printers) · [Filamento](pt-Filament) · [Transferências](pt-Downloads) · [Inteligência artificial](pt-AI) · [Custos e gestão](pt-Costs-and-Management) · [Acesso remoto e móvel](pt-Remote-Access) · [Edição servidor](pt-Server-Edition) · **Definições e dados** · [Resolução de problemas](pt-Troubleshooting) · [Contribuir](pt-Contributing) · [Novidades](pt-Changelog)

# Definições e dados

## Aparência
- **Tema**: Escuro / Claro / Sistema. Por predefinição, **claro**; escuro apenas se o sistema (ou você) o pedir.
- **Temas de marca**: Stellio, Bambu, Prusa, Voron, Creality; 33 paletas, cor de destaque personalizada, imagem de fundo ajustável.
- **Acessibilidade**: alto contraste, animações reduzidas, foco de teclado visível, tamanho do texto, modo daltónico.
- **8 idiomas**: fr, en, de, es, it, pt, ja, zh.
- Navegação reordenável arrastando e largando; **anular a última definição alterada**.

[![Definições](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/pt/settings.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/pt/settings.png)

## Atalhos de teclado
| Atalho | Ação |
|---|---|
| `Ctrl+K` | Paleta de comandos |
| `Ctrl+F` | Pesquisa |
| `Ctrl+N` | Nova transferência |
| `Ctrl+,` | Definições |
| `Ctrl+Z` | Anular a última eliminação |
| `Alt+1-8` | Navegação rápida |
| `Shift+clique` | Selecionar um intervalo |
| `↑ ↓ ← →` + `Enter` | Navegar e abrir |
| `F` | Favoritos |
| `T` | Gestor de etiquetas |
| `?` | Ajuda dos atalhos |
| `Esc` | Fechar / limpar a pesquisa |

## Onde estão os meus dados?
| Sistema | Pasta |
|---|---|
| Windows | `%APPDATA%\Stellio` |
| macOS / Linux | `~/.stellio` |
| Windows portátil | `data` junto a `Stellio.exe` |
| Personalizado | variável `STELLIO_DATA_DIR` |

Conteúdo: base de dados `stellio.db` (SQLite), definições `app_settings.json`, registo `stellio.log`, módulos transferidos `extra_libs`. O código fica separado dos dados e uma atualização nunca lhe toca.

## Cópia de segurança
- **Exportação / importação completa** (.zip) dos seus dados.
- **Cópias automáticas** programáveis.
- **Reciclagem** de 5 minutos, registo de operações com anulação.
- As atualizações nunca perdem dados.

## Registos e diagnóstico
- O nível de registo predefinido é **aviso**; o ficheiro `stellio.log` é recriado em cada arranque.
- **Modo debug**: ative-o nas Definições; aplica-se no próximo arranque.
- **Exportar o diagnóstico** (Definições → Diagnóstico): segredos ocultados, impressoras integradas listadas (tipo, modelo, estado — sem nome, endereço nem chave).
- Bloco **Saúde do Stellio**: estado geral da aplicação.

## Sugestões e erros
Na aplicação: **Sugestões e erros** na barra lateral. A mensagem torna-se uma issue do GitHub (anónima, através de uma GitHub App), com um distintivo «Nova resposta».

---
<sub>🌍 [🇫🇷 Français](fr-Settings-and-Data) · [🇬🇧 English](en-Settings-and-Data) · [🇩🇪 Deutsch](de-Settings-and-Data) · [🇪🇸 Español](es-Settings-and-Data) · [🇮🇹 Italiano](it-Settings-and-Data) · [🇨🇳 中文](zh-Settings-and-Data) · [🇯🇵 日本語](ja-Settings-and-Data) · [Todos os idiomas](Home)</sub>
