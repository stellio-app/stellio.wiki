> 🇪🇸 [Inicio](es-Home) · [Instalación](es-Installation) · [Primeros pasos](es-Getting-Started) · [Guía paso a paso](es-How-To) · [Biblioteca](es-Library) · **Impresoras** · [Filamento](es-Filament) · [Descargas](es-Downloads) · [Inteligencia artificial](es-AI) · [Costes y gestión](es-Costs-and-Management) · [Acceso remoto y móvil](es-Remote-Access) · [Edición servidor](es-Server-Edition) · [Ajustes y datos](es-Settings-and-Data) · [Solución de problemas](es-Troubleshooting) · [Contribuir](es-Contributing) · [Novedades](es-Changelog)

# Impresoras

[![Impresoras](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/es/printers.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/es/printers.png)

## Marcas compatibles

| Marca | Modelos | Conexión |
|---|---|---|
| **Bambu Lab** | X1/X1C/X1E, X2D, P1P/P1S, P2S, A1/A1 mini, H2D/H2S/H2C | MQTT (LAN + nube): seguimiento, AMS, cámara, descubrimiento SSDP |
| **Prusa** | MK4, MK3.9, MK3.5, MINI+, XL, CORE One | PrusaLink (HTTP) |
| **Creality** | Series K1/K2, Ender-3 V3, Hi | WebSocket: seguimiento, CFS, descubrimiento UDP |
| **Elegoo** | Centauri Carbon 1 y 2, series de resina Saturn/Mars | SDCP (WebSocket) |
| **FlashForge** | Adventurer 5M/5M Pro, AD5X | API propietaria |
| **Klipper / Moonraker** | Cualquier máquina Klipper (Voron…) | HTTP: seguimiento, envío, cámara, horas exactas |
| **OctoPrint** | Cualquier impresora controlada por OctoPrint | HTTP |

Los demás modelos que hablan el mismo protocolo suelen funcionar. Cuéntenos en GitHub si el suyo funciona.

## Añadir una impresora
- **Descubrimiento automático** de la red local (SSDP, difusión UDP, sondeos dirigidos): las impresoras detectadas se añaden con un clic.
- Si no, entrada manual (tipo, modelo, dirección, clave de acceso).
- Indique el **volumen de impresión** (X, Y, Z): Stellio avisa antes del envío si la pieza es demasiado grande.

## Seguimiento
- Temperatura, progreso, cámara en directo; miniatura y nombre del archivo en curso en la tarjeta.
- Contador automático de horas de impresión.
- **Widget flotante** de progreso; se coloca a la izquierda de la flecha «subir» cuando esta aparece.

## Enviar al slicer / a la impresora
- Ventana de envío con **vista rápida** (peso, tiempo estimado), **selección de bobina** y calibraciones recordadas.
- **Comprobación previa a la impresión**: bobina que necesita secado, filamento abrasivo (se aconseja boquilla de acero endurecido), falta de calibración, volumen de impresión, material suficiente.
- **Reimprimir como la última vez** desde el historial.
- **Modo colaborativo ligero**: avisa si otro dispositivo está viendo el archivo o antes de un doble envío.
- **Abrir en el slicer** desde «Mis G-codes».
- **Slicer por impresora**: cada impresora puede tener su propio slicer por defecto (OrcaSlicer, QIDIStudio, Bambu Studio…). El envío lo usa con los perfiles (ajustes, filamento) asociados a esa impresora y la lista de perfiles se adapta.

[![Un slicer por impresora](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/es/printer-slicer.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/es/printer-slicer.png)

## Durante la impresión
- **Enchufe inteligente** (Shelly, Tasmota, Home Assistant): Stellio lee los vatios y registra el consumo real (kWh) y el coste.
- **Consumo real de filamento**, registrado tras la impresión.
- **Foto de fin de impresión** tomada al llegar al **100 %** (la pieza sigue en la cama), una sola foto para valorar *Conseguido/Fallido*.
- **Vigilancia de fallos por IA** (Ollama con visión, 100 % local): alerta ante espagueti o pieza despegada, **nunca una parada automática**.
- **Timelapse** automático (cámara → vídeo MP4, requiere ffmpeg).
- **Enlaces para compartir el estado**, de solo lectura.

## Mantenimiento
- **Mantenimiento predictivo** con tareas propias de cada marca.
- **Piezas de desgaste** (boquillas, placas, correas…) con alertas de stock, vinculadas a las tareas de mantenimiento.
- **Calibraciones** (flujo, pressure advance, temperaturas) por filamento e impresora.

---
<sub>🌍 [🇫🇷 Français](fr-Printers) · [🇬🇧 English](en-Printers) · [🇩🇪 Deutsch](de-Printers) · [🇵🇹 Português](pt-Printers) · [🇮🇹 Italiano](it-Printers) · [🇨🇳 中文](zh-Printers) · [🇯🇵 日本語](ja-Printers) · [Todos los idiomas](Home)</sub>
