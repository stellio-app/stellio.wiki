> 🇪🇸 [Inicio](es-Home) · [Instalación](es-Installation) · [Primeros pasos](es-Getting-Started) · [Guía paso a paso](es-How-To) · [Biblioteca](es-Library) · [Impresoras](es-Printers) · [Filamento](es-Filament) · [Descargas](es-Downloads) · [Inteligencia artificial](es-AI) · [Costes y gestión](es-Costs-and-Management) · [Acceso remoto y móvil](es-Remote-Access) · [Edición servidor](es-Server-Edition) · [Ajustes y datos](es-Settings-and-Data) · **Solución de problemas** · [Contribuir](es-Contributing) · [Novedades](es-Changelog)

# Solución de problemas

Antes de nada: exporte el **diagnóstico** (Ajustes → Diagnóstico) y consérvelo para un informe.

## La pantalla se queda en blanco al iniciar (macOS)
El puerto **5000** suele estar ocupado por el *Receptor AirPlay* (un 403 en Safari). Stellio elige ahora **automáticamente** un puerto libre (5001–5030). Si no: Ajustes del Sistema → General → AirDrop y Handoff → desactive *Receptor AirPlay*. Registro: `~/.stellio/stellio.log` (vacío en el nivel normal: active el modo debug).

## El contenedor LXC deja de ser accesible
Desde el shell de Proxmox:
1. `pct status <CTID>` y luego `pct start <CTID>` si está detenido.
2. `pvesm status`: ¿**almacenamiento lleno**? Es la causa más frecuente cuando el almacenamiento se comparte.
3. `pct exec <CTID> -- free -m` y `dmesg -T | grep -i "oom\|killed process"`: falta de memoria.
4. `pct exec <CTID> -- ip -4 a`: ¿ha cambiado la IP de DHCP? Resérvela en el router.
5. `pct exec <CTID> -- systemctl status stellio` y `journalctl -u stellio -n 100`.

Desde la 1.0.7, la vigilancia automática trata los casos habituales; vea `journalctl -t stellio-watchdog`.

## Las miniaturas son lentas o no aparecen
- Elija *Ajustes → Rendimiento de las miniaturas*: **Eco** en una máquina pequeña.
- Los archivos muy pesados conservan una miniatura de sustitución tras agotar el tiempo.
- La generación se pausa mientras usa la aplicación: es normal.

## Mi impresora no se detecta
- Compruebe que está en la misma red (VLAN, Wi-Fi de invitados).
- Añádala a mano con su dirección IP y su clave.
- Bambu Lab: active el modo LAN; Klipper: la API de Moonraker debe ser accesible.

## Falta la foto de fin de impresión
Active la casilla *Foto de fin de impresión* en la impresora (igual que la vigilancia por IA y el enchufe inteligente) y compruebe que la cámara responde.

## «Módulo ausente»
En el primer inicio de cada versión, Stellio descarga los módulos que faltan. Compruebe su conexión a internet; no defina `STELLIO_NO_AUTO_INSTALL` salvo necesidad.

## Windows SmartScreen / macOS bloquea la aplicación
Los instaladores no están firmados. Compruebe el `.sha256` y luego *Más información → Ejecutar de todas formas* (Windows) o clic derecho → *Abrir* (macOS).

## Obtener ayuda
[GitHub Issues](https://github.com/stellio-app/stellio/issues), [Discord](https://discord.gg/ySxpHvS6bd) o **Sugerencias y errores** en la aplicación. Indique: versión de Stellio, sistema, pasos para reproducir, registro exportado.

---
<sub>🌍 [🇫🇷 Français](fr-Troubleshooting) · [🇬🇧 English](en-Troubleshooting) · [🇩🇪 Deutsch](de-Troubleshooting) · [🇵🇹 Português](pt-Troubleshooting) · [🇮🇹 Italiano](it-Troubleshooting) · [🇨🇳 中文](zh-Troubleshooting) · [🇯🇵 日本語](ja-Troubleshooting) · [Todos los idiomas](Home)</sub>
