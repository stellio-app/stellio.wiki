> 🇪🇸 [Inicio](es-Home) · [Instalación](es-Installation) · [Primeros pasos](es-Getting-Started) · [Guía paso a paso](es-How-To) · [Biblioteca](es-Library) · [Impresoras](es-Printers) · [Filamento](es-Filament) · [Descargas](es-Downloads) · [Inteligencia artificial](es-AI) · [Costes y gestión](es-Costs-and-Management) · **Acceso remoto y móvil** · [Edición servidor](es-Server-Edition) · [Ajustes y datos](es-Settings-and-Data) · [Solución de problemas](es-Troubleshooting) · [Contribuir](es-Contributing) · [Novedades](es-Changelog)

# Acceso remoto y móvil

## Móvil y tableta
- **Código QR** de acceso móvil a la biblioteca (**PWA instalable**).
- **App Android complementaria**: un código QR específico (Ajustes → acceso móvil) descarga el APK. Gestiona direcciones interna y externa con cambio automático, vinculación por QR, fotos directamente desde una impresión y lectura/escritura de etiquetas NFC OpenPrintTag.
- **Actualización de la app Android**: al abrirla, una ventana avisa de la nueva versión publicada en GitHub y ofrece descargarla e instalarla con un toque (suma de comprobación verificada).
- **Modo taller** a pantalla completa para tableta/móvil.

[![Actualización de la app Android](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/es/android-update.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/es/android-update.png)

## Acceso remoto
- **Cloudflare Tunnel** (gratuito, dirección aleatoria o fija), o una **dirección personalizada** (nombre de dominio, DynDNS, VPN, Tailscale…) para evitar Cloudflare, con regreso a Cloudflare con un clic.
- **Enlaces para compartir** temporales (24 h, un solo uso).

## Cuentas
- **Cuentas locales** con código de recuperación y pregunta secreta.
- **Confirmación de sesión**: al abrir la app con una sesión guardada, Stellio le pide confirmar la cuenta.
- **Cuentas de invitado de solo lectura**: comparta biblioteca, impresoras y stock sin riesgo.
- En un PC, el acceso por navegador a la app de Windows está bloqueado (token interno): use la ventana de la aplicación.

## Varias instancias de Stellio
- Las demás instalaciones de la red local se **detectan** y se añaden con un clic (introduzca su clave local).
- **Enviar un archivo** a otra instancia, a la carpeta que elija.
- Widget de estado de las instancias en el panel.

## Notificaciones
- Notificaciones nativas de **Windows**, notificaciones del **navegador** (Pi, móvil).
- **Push**: ntfy, Telegram, Discord o webhook, incluso con la ventana cerrada (fin de impresión, fallo, mantenimiento, stock).

## Domótica
- **MQTT / Home Assistant**: publicación del estado y descubrimiento automático; dispositivo MQTT «Stellio» y sensores.

---
<sub>🌍 [🇫🇷 Français](fr-Remote-Access) · [🇬🇧 English](en-Remote-Access) · [🇩🇪 Deutsch](de-Remote-Access) · [🇵🇹 Português](pt-Remote-Access) · [🇮🇹 Italiano](it-Remote-Access) · [🇨🇳 中文](zh-Remote-Access) · [🇯🇵 日本語](ja-Remote-Access) · [Todos los idiomas](Home)</sub>
