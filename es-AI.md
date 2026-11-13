> 🇪🇸 [Inicio](es-Home) · [Instalación](es-Installation) · [Primeros pasos](es-Getting-Started) · [Guía paso a paso](es-How-To) · [Biblioteca](es-Library) · [Impresoras](es-Printers) · [Filamento](es-Filament) · [Descargas](es-Downloads) · **Inteligencia artificial** · [Costes y gestión](es-Costs-and-Management) · [Acceso remoto y móvil](es-Remote-Access) · [Edición servidor](es-Server-Edition) · [Ajustes y datos](es-Settings-and-Data) · [Solución de problemas](es-Troubleshooting) · [Contribuir](es-Contributing) · [Novedades](es-Changelog)

# Inteligencia artificial

## IA local (Ollama)
Por defecto, la IA funciona **100 % en local** con [Ollama](https://ollama.com/). Se puede desactivar.

Funciones:
- **Etiquetado automático** y **descripción** de los modelos;
- **Búsqueda semántica** en lenguaje natural;
- **Análisis de imprimibilidad** y **orientaciones sugeridas**;
- **Recomendación de perfil de slicer** (geometría + historial de éxitos);
- **Estimación del tiempo de impresión** antes de laminar;
- **Vigilancia de fallos** (modelo de visión).

La dirección del servidor Ollama se define en los Ajustes (`ollama_url`): puede apuntar a una máquina remota más potente (útil en una Raspberry Pi).

## IA en línea (edición servidor, opcional)
En lugar de Ollama, use **Claude** (Anthropic), **ChatGPT** (OpenAI) o **Gemini** (Google) con **su propia clave de API** (Ajustes → Inteligencia artificial).
- La clave se cifra en el servidor y nunca se devuelve al navegador.
- Las peticiones (nombres de archivo, etiquetas, descripciones, fotos de S.O.S Print) van al proveedor elegido y se facturan con su clave.
- Ollama sigue siendo la opción por defecto.

## S.O.S Print
Diagnóstico **adaptativo** de un fallo de impresión:
1. Usted describe el problema (foto posible en cada paso) y, si quiere, los ajustes usados (temperaturas, velocidades, retracción…).
2. Stellio hace **una pregunta cada vez** (4 como máximo) y reduce en directo una lista de hipótesis.
3. Entrega un **diagnóstico final**.

Las conversaciones se guardan: vuelva a abrirlas o márquelas como resueltas.

> ℹ️ Los resultados «Conseguido / Fallido» que valora en el historial mejoran las recomendaciones.

---
<sub>🌍 [🇫🇷 Français](fr-AI) · [🇬🇧 English](en-AI) · [🇩🇪 Deutsch](de-AI) · [🇵🇹 Português](pt-AI) · [🇮🇹 Italiano](it-AI) · [🇨🇳 中文](zh-AI) · [🇯🇵 日本語](ja-AI) · [Todos los idiomas](Home)</sub>
