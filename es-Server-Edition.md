> 🇪🇸 [Inicio](es-Home) · [Instalación](es-Installation) · [Primeros pasos](es-Getting-Started) · [Guía paso a paso](es-How-To) · [Biblioteca](es-Library) · [Impresoras](es-Printers) · [Filamento](es-Filament) · [Descargas](es-Downloads) · [Inteligencia artificial](es-AI) · [Costes y gestión](es-Costs-and-Management) · [Acceso remoto y móvil](es-Remote-Access) · **Edición servidor** · [Ajustes y datos](es-Settings-and-Data) · [Solución de problemas](es-Troubleshooting) · [Contribuir](es-Contributing) · [Novedades](es-Changelog)

# Edición servidor

La **edición servidor** se activa en Linux (Raspberry Pi, VM, LXC, Docker) o con `STELLIO_HEADLESS=1`. Windows y macOS conservan la aplicación de escritorio. Stellio funciona en segundo plano y se usa desde un navegador: `http://<ip>:5000`.

## Raspberry Pi / Linux
Requisitos: se recomienda Raspberry Pi 4 o 5, Raspberry Pi OS de **64 bits**.

`install-pi.sh` instala las dependencias del sistema (`ffmpeg`, `unrar`, bibliotecas de renderizado 3D), un entorno Python dedicado y un **servicio systemd** `stellio` que arranca con el sistema y se reinicia si falla.

```bash
sudo systemctl status stellio
sudo systemctl restart stellio
sudo journalctl -u stellio -f
```
¿Poca RAM? Aumente el swap si falla la instalación de las dependencias de Python y vuelva a lanzar el script.

## Proxmox VE (contenedor LXC)
El script `stellio-lxc.sh` ofrece ajustes **por defecto** o **avanzados** (CTID, núcleos, RAM, disco, puente, VLAN, DHCP o IP fija, almacenamiento, carpeta del host a montar) y después:
- crea un contenedor **Debian 12 sin privilegios** (2 núcleos, 2 GB de RAM, 32 GB de disco, arranque automático);
- instala en él Stellio con `install-pi.sh`;
- muestra la dirección `http://<ip-del-contenedor>:5000` y la contraseña de root.

```bash
pct exec <CTID> -- update-stellio              # actualizar
pct exec <CTID> -- journalctl -u stellio -f    # registros
```
- **Modo no interactivo**: variables `var_mode=default var_cpu=4 var_ram=4096 var_disk=16 var_ip=192.168.1.50/24 var_gw=192.168.1.1` (lista al principio del script).
- **Almacenamiento**: `var_choose_storage=1`, `var_storage`, `var_template_storage`.
- **Idioma** del script: `var_lang=es` (fr, en, de, es, pt, it, zh, ja).
- **Fuentes**: en este contenedor solo se ofrecen los recursos **SMB/NFS**. Con `var_mount=/host:/mnt/models` también se permite «Carpeta local». Ajuste: `/etc/systemd/system/stellio.service.d/sources.conf` (`STELLIO_ALLOWED_SOURCE_TYPES`).

## Salvaguardas (1.0.7)
`install-pi.sh` configura:
- una **vigilancia cada minuto** (`stellio-watchdog`): reinicia Stellio si deja de responder (3 comprobaciones fallidas, 3 minutos de gracia tras un arranque), lo arranca si está detenido, reinicia la red si se pierde la dirección IP y limpia registros y caché de apt si quedan menos de 300 MB libres en el disco;
- un servicio que **nunca renuncia** a reiniciarse;
- límites de **CPU 75 %**, **RAM 75 % (ralentización) / 85 % (límite duro)**, prioridad baja, y Stellio se sacrifica primero si falta memoria;
- registros limitados a **100 MB**.

Intervenciones de la vigilancia: `journalctl -t stellio-watchdog`. Los contenedores existentes reciben todo esto con `update-stellio`.

## Particularidades de la edición servidor
- ☁️ **IA en línea** opcional (ver [Inteligencia artificial](es-AI)).
- 📥 **Perfiles de slicer**: Stellio no ve los slicers de su PC y no se conecta a las nubes de los slicers (Orca Cloud, Bambu Cloud…). Exporte sus perfiles (OrcaSlicer: Archivo → Exportar → Exportar paquete de preajustes) e impórtelos en *Ajustes → Mis perfiles de slicer*, o use una **carpeta de perfiles vigilada** (Syncthing, recurso de red, scp…).
- 🐯 **TigerTag**: inicio de sesión oficial con correo y contraseña; ¿cuenta de Google? Primero defina una contraseña con «Olvidé mi contraseña» en la app TigerTag. Alternativa: copiar la carpeta de datos de TigerTag Studio al servidor.
- Tras una actualización, el navegador se recarga automáticamente.

## Variables de entorno
| Variable | Función |
|---|---|
| `STELLIO_HEADLESS` | Fuerza el modo servidor |
| `STELLIO_PORT` | Puerto (por defecto 5000) |
| `STELLIO_SERVER_URL` | Dirección pública del servidor |
| `STELLIO_DATA_DIR` | Carpeta de datos |
| `STELLIO_ALLOWED_SOURCE_TYPES` | Tipos de fuente permitidos (`folder,smb,nfs`) |
| `STELLIO_START_MINIMIZED` | Iniciar minimizado |
| `STELLIO_NO_AUTO_INSTALL` | Desactiva la instalación automática de módulos |

---
<sub>🌍 [🇫🇷 Français](fr-Server-Edition) · [🇬🇧 English](en-Server-Edition) · [🇩🇪 Deutsch](de-Server-Edition) · [🇵🇹 Português](pt-Server-Edition) · [🇮🇹 Italiano](it-Server-Edition) · [🇨🇳 中文](zh-Server-Edition) · [🇯🇵 日本語](ja-Server-Edition) · [Todos los idiomas](Home)</sub>
