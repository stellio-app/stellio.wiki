> 🇵🇹 [Início](pt-Home) · [Instalação](pt-Installation) · [Primeiros passos](pt-Getting-Started) · [Guia passo a passo](pt-How-To) · [Biblioteca](pt-Library) · [Impressoras](pt-Printers) · [Filamento](pt-Filament) · [Transferências](pt-Downloads) · [Inteligência artificial](pt-AI) · [Custos e gestão](pt-Costs-and-Management) · [Acesso remoto e móvel](pt-Remote-Access) · [Edição servidor](pt-Server-Edition) · [Definições e dados](pt-Settings-and-Data) · [Resolução de problemas](pt-Troubleshooting) · **Contribuir** · [Novidades](pt-Changelog)

# Contribuir

As contribuições são bem-vindas. 🎉

1. Faça um **fork** do repositório.
2. Crie o seu ramo: `git checkout -b feature/MinhaFuncao`.
3. Faça commit: `git commit -m "Adiciona MinhaFuncao"`.
4. Faça push: `git push origin feature/MinhaFuncao`.
5. Abra um **Pull Request**.

Regras: respeitar o estilo existente, comentar em francês ou inglês, testar no Windows se possível, atualizar a documentação. Qualquer nova cadeia de texto da interface deve ser adicionada nos **8 ficheiros de idioma**.

## Tecnologias
| Componente | Tecnologia |
|---|---|
| Backend | Python 3.8+, Flask, Waitress |
| Frontend | HTML5, CSS3, JavaScript puro (sem compilação) |
| Base de dados | SQLite (modo WAL) |
| Secretária | pywebview (Windows, macOS) / navegador (servidor) |
| 3D | PyRender, rasterizador CPU com numpy, Three.js |
| Malhas | trimesh, pymeshfix, shapely, rectpack |
| IA | Ollama (local) |
| Rede | paho-mqtt, smbclient, requests |
| Cifragem | cryptography (AES) |

## Estrutura do repositório
```
stellio/
├── main.py            Núcleo Flask: base de dados, auth, biblioteca, impressoras, IA, arranque
├── modules/           Funções separadas do main.py (print_session, timelapse, quote_portal…)
├── interface/         index.html, script.js, style.css, management.js (JavaScript puro)
├── packaging/         launcher.py, instalador do Windows (.iss), permissões do macOS
├── languages/         Traduções (8 idiomas) e changelog.json
├── tests/  tools/     Testes pytest, ferramentas de manutenção
├── release-notes/     notes_version_X.Y.Z.txt
├── install-pi.sh      Instalação Raspberry Pi / Linux
└── stellio-lxc.sh     Instalação Proxmox LXC
```
Um módulo declara os serviços do `main.py` que usa (`_REQUIRED`), as suas rotas (`_ROUTES`) e uma função `init`. Verificação antes de publicar: `python -m pytest tests -q`.

## Segurança e privacidade
- O Stellio é **local-first**: por predefinição, nada é recolhido nem enviado. Única exceção, se a ativar: a IA online da edição servidor.
- Os ficheiros de código e configuração não são acessíveis a partir do navegador; a API é protegida por sessão e CSRF; os convidados são só de leitura; os segredos são cifrados.
- Cada versão é publicada com uma soma `.sha256` que a atualização integrada verifica.

## Licença
**GNU AGPL v3**: pode copiar, modificar e distribuir o Stellio; se o modificar ou o oferecer como serviço de rede, tem de publicar o código-fonte sob a mesma licença.

## Parceria e agradecimentos
O Stellio é parceiro oficial de integração da **TigerTag** ([tigersystem.io](https://tigersystem.io)). Obrigado ao Ollama, Flask, Three.js, trimesh, Spoolman e à comunidade maker. ☕ Apoiar: [Ko-fi](https://ko-fi.com/E6J828RYVD).

---
<sub>🌍 [🇫🇷 Français](fr-Contributing) · [🇬🇧 English](en-Contributing) · [🇩🇪 Deutsch](de-Contributing) · [🇪🇸 Español](es-Contributing) · [🇮🇹 Italiano](it-Contributing) · [🇨🇳 中文](zh-Contributing) · [🇯🇵 日本語](ja-Contributing) · [Todos os idiomas](Home)</sub>
