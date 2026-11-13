> 🇪🇸 [Inicio](es-Home) · [Instalación](es-Installation) · [Primeros pasos](es-Getting-Started) · [Guía paso a paso](es-How-To) · [Biblioteca](es-Library) · [Impresoras](es-Printers) · [Filamento](es-Filament) · [Descargas](es-Downloads) · [Inteligencia artificial](es-AI) · [Costes y gestión](es-Costs-and-Management) · [Acceso remoto y móvil](es-Remote-Access) · [Edición servidor](es-Server-Edition) · **Ajustes y datos** · [Solución de problemas](es-Troubleshooting) · [Contribuir](es-Contributing) · [Novedades](es-Changelog)

# Ajustes y datos

## Apariencia
- **Tema**: Oscuro / Claro / Sistema. Por defecto, **claro**; oscuro solo si el sistema (o usted) lo pide.
- **Temas de marca**: Stellio, Bambu, Prusa, Voron, Creality; 33 paletas, color de acento personalizado, imagen de fondo ajustable.
- **Accesibilidad**: alto contraste, animaciones reducidas, foco de teclado visible, tamaño del texto, modo daltónico.
- **8 idiomas**: fr, en, de, es, it, pt, ja, zh.
- Navegación reordenable arrastrando y soltando; **deshacer el último ajuste modificado**.

[![Ajustes](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/es/settings.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/es/settings.png)

## Atajos de teclado
| Atajo | Acción |
|---|---|
| `Ctrl+K` | Paleta de comandos |
| `Ctrl+F` | Búsqueda |
| `Ctrl+N` | Nueva descarga |
| `Ctrl+,` | Ajustes |
| `Ctrl+Z` | Deshacer la última eliminación |
| `Alt+1-8` | Navegación rápida |
| `Mayús+clic` | Seleccionar un rango |
| `↑ ↓ ← →` + `Intro` | Navegar y abrir |
| `F` | Favoritos |
| `T` | Gestor de etiquetas |
| `?` | Ayuda de atajos |
| `Esc` | Cerrar / borrar la búsqueda |

## ¿Dónde están mis datos?
| Sistema | Carpeta |
|---|---|
| Windows | `%APPDATA%\Stellio` |
| macOS / Linux | `~/.stellio` |
| Windows portátil | `data` junto a `Stellio.exe` |
| Personalizado | variable `STELLIO_DATA_DIR` |

Contenido: base de datos `stellio.db` (SQLite), ajustes `app_settings.json`, registro `stellio.log`, módulos descargados `extra_libs`. El código está separado de los datos y una actualización nunca lo toca.

## Copia de seguridad
- **Exportación / importación completa** (.zip) de sus datos.
- **Copias automáticas** programables.
- **Papelera** de 5 minutos, registro de operaciones con deshacer.
- Las actualizaciones nunca pierden datos.

## Registros y diagnóstico
- El nivel de registro por defecto es **advertencia**; el archivo `stellio.log` se recrea en cada inicio.
- **Modo debug**: actívelo en los Ajustes; se aplica al próximo inicio.
- **Exportar el diagnóstico** (Ajustes → Diagnóstico): secretos ocultos, impresoras integradas listadas (tipo, modelo, estado — sin nombre, dirección ni clave).
- Bloque **Salud de Stellio**: estado general de la aplicación.

## Sugerencias y errores
Desde la aplicación: **Sugerencias y errores** en la barra lateral. El mensaje se convierte en una incidencia de GitHub (anónima, mediante una GitHub App), con una insignia «Nueva respuesta».

---
<sub>🌍 [🇫🇷 Français](fr-Settings-and-Data) · [🇬🇧 English](en-Settings-and-Data) · [🇩🇪 Deutsch](de-Settings-and-Data) · [🇵🇹 Português](pt-Settings-and-Data) · [🇮🇹 Italiano](it-Settings-and-Data) · [🇨🇳 中文](zh-Settings-and-Data) · [🇯🇵 日本語](ja-Settings-and-Data) · [Todos los idiomas](Home)</sub>
