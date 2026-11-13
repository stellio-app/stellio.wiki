> 🇵🇹 [Início](pt-Home) · [Instalação](pt-Installation) · [Primeiros passos](pt-Getting-Started) · [Guia passo a passo](pt-How-To) · [Biblioteca](pt-Library) · [Impressoras](pt-Printers) · [Filamento](pt-Filament) · [Transferências](pt-Downloads) · **Inteligência artificial** · [Custos e gestão](pt-Costs-and-Management) · [Acesso remoto e móvel](pt-Remote-Access) · [Edição servidor](pt-Server-Edition) · [Definições e dados](pt-Settings-and-Data) · [Resolução de problemas](pt-Troubleshooting) · [Contribuir](pt-Contributing) · [Novidades](pt-Changelog)

# Inteligência artificial

## IA local (Ollama)
Por predefinição, a IA funciona **100 % localmente** com o [Ollama](https://ollama.com/). Pode ser desativada.

Funções:
- **Etiquetagem automática** e **descrição** dos modelos;
- **Pesquisa semântica** em linguagem natural;
- **Análise de imprimibilidade** e **orientações sugeridas**;
- **Recomendação de perfil de slicer** (geometria + histórico de sucessos);
- **Estimativa do tempo de impressão** antes do fatiamento;
- **Vigilância de falhas** (modelo de visão).

O endereço do servidor Ollama define-se nas Definições (`ollama_url`): pode apontar para uma máquina remota mais potente (útil num Raspberry Pi).

## IA online (edição servidor, opcional)
Em vez do Ollama, use o **Claude** (Anthropic), o **ChatGPT** (OpenAI) ou o **Gemini** (Google) com a **sua própria chave de API** (Definições → Inteligência artificial).
- A chave é cifrada no servidor e nunca é devolvida ao navegador.
- Os pedidos (nomes de ficheiros, etiquetas, descrições, fotos do S.O.S Print) vão para o fornecedor escolhido e são faturados na sua chave.
- O Ollama continua a ser a opção predefinida.

## S.O.S Print
Diagnóstico **adaptativo** de uma falha de impressão:
1. Descreve o problema (foto possível em cada passo) e, se quiser, as definições usadas (temperaturas, velocidades, retração…).
2. O Stellio faz **uma pergunta de cada vez** (4 no máximo) e reduz em direto uma lista de hipóteses.
3. Apresenta um **diagnóstico final**.

As conversas são guardadas: reabra-as ou marque-as como resolvidas.

> ℹ️ Os resultados «Sucesso / Falha» que avalia no histórico melhoram as recomendações.

---
<sub>🌍 [🇫🇷 Français](fr-AI) · [🇬🇧 English](en-AI) · [🇩🇪 Deutsch](de-AI) · [🇪🇸 Español](es-AI) · [🇮🇹 Italiano](it-AI) · [🇨🇳 中文](zh-AI) · [🇯🇵 日本語](ja-AI) · [Todos os idiomas](Home)</sub>
