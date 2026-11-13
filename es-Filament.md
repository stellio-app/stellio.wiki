> 🇪🇸 [Inicio](es-Home) · [Instalación](es-Installation) · [Primeros pasos](es-Getting-Started) · [Guía paso a paso](es-How-To) · [Biblioteca](es-Library) · [Impresoras](es-Printers) · **Filamento** · [Descargas](es-Downloads) · [Inteligencia artificial](es-AI) · [Costes y gestión](es-Costs-and-Management) · [Acceso remoto y móvil](es-Remote-Access) · [Edición servidor](es-Server-Edition) · [Ajustes y datos](es-Settings-and-Data) · [Solución de problemas](es-Troubleshooting) · [Contribuir](es-Contributing) · [Novedades](es-Changelog)

# Filamento

## Fuentes de inventario
| Fuente | Detalles |
|---|---|
| **Spoolman** | Detección automática en la red. Stellio **ya no le escribe** el consumo (evita el doble recuento). |
| **Manual** | Bobinas introducidas a mano, importación Excel/CSV. |
| **TigerTag** | Identificación NFC/RFID. Inicio de sesión con correo y contraseña (solo se guarda un token cifrado) o reutilización de una sesión de TigerTag Studio. **Solo lectura.** |
| **OpenPrintTag** | Estándar abierto de etiquetas NFC: importación/exportación de archivos `.bin`, lectura/escritura desde la app Android, peso consumido siempre actualizado. |
| **Bambu AMS / Creality CFS** | Lectura de los slots. |

**Open Filament Database**: busque una bobina por marca, material y color y créela con un clic (peso, diámetro y densidad rellenados).

## Día a día
- **Consumo automático** al enviar al slicer, con comprobación de compatibilidad (¿queda material suficiente?).
- **Alertas de stock bajo** al iniciar, umbral ajustable, casilla «Por pedir» y enlace de compra.
- **Volver a comprar una bobina**: primero la tienda del fabricante (Arianeplast, Bambu Lab, Polymaker, eSUN, Sunlu…), luego tiendas generales; el stock se comprueba automáticamente cuando el sitio lo permite.
- **Secado**: registro, estado (seca / necesita secado) según el material, temperatura y duración sugeridas, recordatorios.
- **Ficha de bobina**: impresiones, gramos, coste y diferencia sin seguimiento.

## Pesaje y previsión
El bloque **Pesaje y previsión de filamento** estima la **fecha de agotamiento** de cada bobina según su consumo diario.
- El peso restante procede de un pesaje manual o de TigerTag.
- Los pesos de TigerTag alimentan **solo la previsión**: aquí solo aparecen para una bobina **a punto de agotarse** (14 días o menos). El resto está en el inventario.
- Un formulario de pesaje manual siempre está disponible.

[![El inventario de filamento y el bloque «Pesaje y previsión»](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/es/filament.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/es/filament.png)

## Previsión de consumo
La biblioteca puede mostrar un **aviso de reposición** cuando el stock no basta para sus favoritos.

---
<sub>🌍 [🇫🇷 Français](fr-Filament) · [🇬🇧 English](en-Filament) · [🇩🇪 Deutsch](de-Filament) · [🇵🇹 Português](pt-Filament) · [🇮🇹 Italiano](it-Filament) · [🇨🇳 中文](zh-Filament) · [🇯🇵 日本語](ja-Filament) · [Todos los idiomas](Home)</sub>
