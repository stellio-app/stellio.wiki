> 🇪🇸 [Inicio](es-Home) · [Instalación](es-Installation) · [Primeros pasos](es-Getting-Started) · [Guía paso a paso](es-How-To) · [Biblioteca](es-Library) · [Impresoras](es-Printers) · [Filamento](es-Filament) · [Descargas](es-Downloads) · [Inteligencia artificial](es-AI) · [Costes y gestión](es-Costs-and-Management) · [Acceso remoto y móvil](es-Remote-Access) · [Edición servidor](es-Server-Edition) · [Ajustes y datos](es-Settings-and-Data) · [Solución de problemas](es-Troubleshooting) · **Contribuir** · [Novedades](es-Changelog)

# Contribuir

Las contribuciones son bienvenidas. 🎉

1. Haga un **fork** del repositorio.
2. Cree su rama: `git checkout -b feature/MiFuncion`.
3. Haga commit: `git commit -m "Añade MiFuncion"`.
4. Haga push: `git push origin feature/MiFuncion`.
5. Abra una **Pull Request**.

Reglas: respetar el estilo existente, comentar en francés o inglés, probar en Windows si es posible, actualizar la documentación. Toda cadena nueva de la interfaz debe añadirse en los **8 archivos de idioma**.

## Tecnologías
| Componente | Tecnología |
|---|---|
| Backend | Python 3.8+, Flask, Waitress |
| Frontend | HTML5, CSS3, JavaScript puro (sin compilación) |
| Base de datos | SQLite (modo WAL) |
| Escritorio | pywebview (Windows, macOS) / navegador (servidor) |
| 3D | PyRender, rasterizador CPU con numpy, Three.js |
| Mallas | trimesh, pymeshfix, shapely, rectpack |
| IA | Ollama (local) |
| Red | paho-mqtt, smbclient, requests |
| Cifrado | cryptography (AES) |

## Estructura del repositorio
```
stellio/
├── main.py            Núcleo Flask: base de datos, auth, biblioteca, impresoras, IA, arranque
├── modules/           Funciones separadas de main.py (print_session, timelapse, quote_portal…)
├── interface/         index.html, script.js, style.css, management.js (JavaScript puro)
├── packaging/         launcher.py, instalador de Windows (.iss), permisos de macOS
├── languages/         Traducciones (8 idiomas) y changelog.json
├── tests/  tools/     Pruebas pytest, herramientas de mantenimiento
├── release-notes/     notes_version_X.Y.Z.txt
├── install-pi.sh      Instalación Raspberry Pi / Linux
└── stellio-lxc.sh     Instalación Proxmox LXC
```
Un módulo declara los servicios de `main.py` que usa (`_REQUIRED`), sus rutas (`_ROUTES`) y una función `init`. Comprobación antes de publicar: `python -m pytest tests -q`.

## Seguridad y privacidad
- Stellio es **local-first**: por defecto no se recopila ni se envía nada. Única excepción, si usted la activa: la IA en línea de la edición servidor.
- Los archivos de código y configuración no son accesibles desde el navegador; la API está protegida por sesión y CSRF; los invitados son de solo lectura; los secretos están cifrados.
- Cada versión se publica con una suma `.sha256` que verifica la actualización integrada.

## Licencia
**GNU AGPL v3**: puede copiar, modificar y distribuir Stellio; si lo modifica o lo ofrece como servicio de red, debe publicar el código fuente bajo la misma licencia.

## Colaboración y agradecimientos
Stellio es socio oficial de integración de **TigerTag** ([tigersystem.io](https://tigersystem.io)). Gracias a Ollama, Flask, Three.js, trimesh, Spoolman y a la comunidad maker. ☕ Apoyar: [Ko-fi](https://ko-fi.com/E6J828RYVD).

---
<sub>🌍 [🇫🇷 Français](fr-Contributing) · [🇬🇧 English](en-Contributing) · [🇩🇪 Deutsch](de-Contributing) · [🇵🇹 Português](pt-Contributing) · [🇮🇹 Italiano](it-Contributing) · [🇨🇳 中文](zh-Contributing) · [🇯🇵 日本語](ja-Contributing) · [Todos los idiomas](Home)</sub>
