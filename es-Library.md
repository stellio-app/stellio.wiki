> 🇪🇸 [Inicio](es-Home) · [Instalación](es-Installation) · [Primeros pasos](es-Getting-Started) · [Guía paso a paso](es-How-To) · **Biblioteca** · [Impresoras](es-Printers) · [Filamento](es-Filament) · [Descargas](es-Downloads) · [Inteligencia artificial](es-AI) · [Costes y gestión](es-Costs-and-Management) · [Acceso remoto y móvil](es-Remote-Access) · [Edición servidor](es-Server-Edition) · [Ajustes y datos](es-Settings-and-Data) · [Solución de problemas](es-Troubleshooting) · [Contribuir](es-Contributing) · [Novedades](es-Changelog)

# Biblioteca

[![La biblioteca](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/es/library.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/es/library.png)

## Fuentes y miniaturas
- Varias fuentes: carpetas locales, archivos, recursos SMB/NFS.
- **Miniaturas 3D automáticas** (PyRender, o un renderizador por CPU de respaldo) con vista ampliada al pasar el ratón.
- La generación **se pausa en cuanto usa la aplicación** y se reanuda después.
- Ajuste **Rendimiento de las miniaturas**: Automático / Eco / Normal / Rápido.
- Formatos: STL, 3MF (incluidos multiplaca y PrusaSlicer), OBJ, STEP/STP, PLY, AMF (convertidos a STL para los slicers que no los leen) y archivos comprimidos (ZIP, RAR, 7z, TAR) que se pueden explorar directamente.

## Organizar
- **Etiquetas** de colores, con etiquetado automático por IA; etiquetar varios archivos con un clic.
- **Favoritos**, filtros avanzados (tipo, tamaño, peso, estado de impresión), **filtros guardados**.
- Filtros de estado: «Enviado al slicer», «Ya impreso», «Ya conseguido», «Ya fallido».
- **Filtro «Stock de filamento»**: conserva solo los archivos imprimibles con las bobinas que tiene.
- El orden, la búsqueda y los filtros se **recuerdan** al reabrir la aplicación.
- Cola **«Imprimir pronto»**, reordenable y enviable al slicer.
- **Renombrado masivo** (buscar/reemplazar, prefijo, sufijo, numeración) con vista previa.
- **Deshacer eliminaciones** (`Ctrl+Z`) gracias a una papelera temporal de 5 minutos; vale también para etiquetas, proyectos y fuentes.
- **Halo verde / rojo** alrededor de la miniatura: verde para un archivo ya impreso con éxito, rojo para una impresión fallida (vistas galería y detalles).
- **Ya impreso** (menú ⋯ de un archivo): anote a mano una impresión hecha en otro sitio — elija la impresora, los ajustes (perfil del slicer) y la bobina, luego **Logrado** o **Fallido**. El archivo entra en los filtros «Ya logrado» / «Ya fallido» y su ficha (clic derecho) muestra impresora, ajustes y bobina.
- Selección rápida: `Mayús+clic` para un rango, flechas + `Intro`.
- **Detección de duplicados** (exactos y de geometría similar).
- **Origen del modelo**: enlace de origen, autor, licencia, notas, fecha de descarga.
- **Arrastrar y soltar** archivos 3D desde el explorador, también a través del navegador.

[![Halo verde (logrado) y rojo (fallido) en las miniaturas](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/es/library-halo.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/es/library-halo.png)

[![«Ya impreso»: impresora, ajustes, bobina](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/es/already-printed.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.9/es/already-printed.png)

## Búsqueda
- Búsqueda clásica y **búsqueda semántica por IA** («busco un soporte para…»), con las búsquedas recientes recordadas.
- **Colecciones inteligentes**.

## Proyectos / ensamblajes
Agrupe varios archivos para un mismo objeto.
- 3MF **multiplaca**: al añadirlo a un proyecto se divide en un 3MF por placa (6 placas = 6 archivos), guardados en una carpeta oculta.
- Acción **«Dividir placas»** en el menú ⋯ de un archivo.
- Tarjeta de proyecto: clic en la miniatura = visor 3D; el filtro «Todos / En curso / Terminados» se recuerda; **Coste del proyecto** con un botón.

[![Proyectos](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/es/projects.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/es/projects.png)

## Visor 3D y herramientas
- **Visor 3D** (Three.js, funciona sin conexión), navegación entre placas.
- **Colocación automática** en la cama (rectpack, o silueta real con shapely).
- **Reparación de malla** (trimesh + pymeshfix) con comparación antes/después.
- **Conversor** STL ↔ 3MF ↔ OBJ.
- **Análisis de imprimibilidad** (voladizos) y **orientaciones sugeridas**.
- **Comprobación de integridad** (archivos dañados o ausentes).
- **Estadísticas** detalladas (formatos, plataformas, fiabilidad de los perfiles).

[![El visor 3D](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/es/viewer.png)](https://raw.githubusercontent.com/wiki/stellio-app/stellio/images/v1.0.7/es/viewer.png)

## Historial y fotos
- **Historial** paginado por semanas, con valoración conseguido/fallido (que alimenta la IA), botones **Ver archivo** y **Reimprimir**, filtros por plataforma, resultado y fechas.
- **Galería de fotos** de impresión. La foto de fin de impresión se marca después como *Conseguido* o *Fallido* con un clic.
- **Mis G-codes**: G-codes vinculados a un archivo, descarga y botón **Abrir en el slicer**.
- **Copia de seguridad** de la biblioteca: ver [Ajustes y datos](es-Settings-and-Data).

---
<sub>🌍 [🇫🇷 Français](fr-Library) · [🇬🇧 English](en-Library) · [🇩🇪 Deutsch](de-Library) · [🇵🇹 Português](pt-Library) · [🇮🇹 Italiano](it-Library) · [🇨🇳 中文](zh-Library) · [🇯🇵 日本語](ja-Library) · [Todos los idiomas](Home)</sub>
