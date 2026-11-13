> 🇬🇧 [Home](en-Home) · [Installation](en-Installation) · [Getting started](en-Getting-Started) · [Step-by-step guide](en-How-To) · [Library](en-Library) · [Printers](en-Printers) · [Filament](en-Filament) · [Downloads](en-Downloads) · **Artificial intelligence** · [Costs and management](en-Costs-and-Management) · [Remote and mobile access](en-Remote-Access) · [Server edition](en-Server-Edition) · [Settings and data](en-Settings-and-Data) · [Troubleshooting](en-Troubleshooting) · [Contributing](en-Contributing) · [What's new](en-Changelog)

# Artificial intelligence

## Local AI (Ollama)
By default, AI runs **100% locally** with [Ollama](https://ollama.com/). It can be turned off.

Features:
- **Auto-tagging** and **description** of models;
- Natural-language **semantic search**;
- **Printability analysis** and **suggested orientations**;
- **Slicer profile recommendation** (geometry + success history);
- **Print time estimation** before slicing;
- **Failure watch** (vision model).

The Ollama server address is set in Settings (`ollama_url`): you can point to a more powerful remote machine (useful on a Raspberry Pi).

## Online AI (server edition, optional)
Instead of Ollama, use **Claude** (Anthropic), **ChatGPT** (OpenAI) or **Gemini** (Google) with **your own API key** (Settings → Artificial intelligence).
- The key is encrypted on the server and never sent back to the browser.
- Requests (file names, tags, descriptions, S.O.S Print photos) go to the provider you chose and are billed on your key.
- Ollama remains the default.

## S.O.S Print
**Adaptive** diagnosis of a print failure:
1. You describe the problem (a photo is possible at every step) and, if you want, the settings used (temperatures, speeds, retraction…).
2. Stellio asks **one question at a time** (4 at most) and narrows a live list of hypotheses.
3. It gives a **final diagnosis**.

Conversations are saved: reopen them or mark them as resolved.

> ℹ️ The "Success / Failed" results you rate in the history improve the recommendations.

---
<sub>🌍 [🇫🇷 Français](fr-AI) · [🇩🇪 Deutsch](de-AI) · [🇪🇸 Español](es-AI) · [🇵🇹 Português](pt-AI) · [🇮🇹 Italiano](it-AI) · [🇨🇳 中文](zh-AI) · [🇯🇵 日本語](ja-AI) · [All languages](Home)</sub>
