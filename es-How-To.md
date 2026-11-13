> 🇪🇸 [Inicio](es-Home) · [Instalación](es-Installation) · [Primeros pasos](es-Getting-Started) · **Guía paso a paso** · [Biblioteca](es-Library) · [Impresoras](es-Printers) · [Filamento](es-Filament) · [Descargas](es-Downloads) · [Inteligencia artificial](es-AI) · [Costes y gestión](es-Costs-and-Management) · [Acceso remoto y móvil](es-Remote-Access) · [Edición servidor](es-Server-Edition) · [Ajustes y datos](es-Settings-and-Data) · [Solución de problemas](es-Troubleshooting) · [Contribuir](es-Contributing) · [Novedades](es-Changelog)

# Guía paso a paso

Cada función de Stellio: **para qué sirve y cómo usarla**. Los detalles técnicos están en las demás páginas; aquí se practica.

> 💡 En toda la aplicación: `Ctrl+K` abre la **paleta de comandos** (ir a un sitio, lanzar una acción, encontrar un archivo, una etiqueta, una bobina) y `?` muestra los atajos.

## Orientarse en Stellio

| Menú | Para qué sirve |
|---|---|
| **Panel** | Impresiones en curso, stock bajo, archivos recientes; widgets reordenables. |
| **Biblioteca** | Todos tus modelos 3D, con miniaturas, etiquetas, filtros y búsqueda. |
| **Favoritos** | Tus modelos preferidos, a un clic. |
| **Imprimir pronto** | Tu lista de espera de impresiones, reordenable. |
| **Proyectos** | Varios archivos agrupados para un mismo objeto. |
| **Impresoras** | Seguimiento en directo, envío, mantenimiento, piezas de desgaste. |
| **Inventario de filamento** | Tus bobinas, la previsión de agotamiento, el secado. |
| **Historial** | Cada impresión enviada, valorada como éxito o fallo. |
| **Galería** | Las fotos de tus impresiones. |
| **Estadísticas** | Fiabilidad, consumo, formatos, informes. |
| **Gestión** | Costes, presupuestos de clientes, pedidos, contabilidad. |
| **Modo taller** | Pantalla completa para tableta o móvil. |
| **S.O.S Print** | Diagnóstico guiado de una impresión fallida. |
| **Descargar** | Obtener modelos de Printables, MakerWorld, Thingiverse… |
| **Reparación** | Encontrar y reparar mallas dañadas. |
| **Convertidor** | Pasar de un formato 3D a otro. |
| **Duplicados** | Detectar archivos repetidos. |
| **Papelera** | Restaurar lo que has eliminado. |
| **Ajustes** | Apariencia, slicer, IA, copias de seguridad, acceso remoto. |

## Añadir y encontrar mis archivos

1. Haz clic en **Añadir una fuente** (o `Ctrl+K` y «Añadir una fuente») y elige una **carpeta**, un archivo suelto o un recurso **SMB / NFS**. Las carpetas 3D encontradas en tu ordenador se sugieren.
2. Stellio escanea y crea las **miniaturas 3D** en segundo plano; la generación se pausa mientras usas la aplicación.
3. Para encontrar un modelo: escribe en la barra de **búsqueda** o descríbelo en lenguaje natural («un soporte para auriculares») con la búsqueda por IA.
4. Arrastra y suelta archivos 3D desde el explorador para añadirlos directamente.

💡 Los archivos comprimidos (ZIP, RAR, 7z, TAR) se exploran sin extraerlos.

## Organizar con etiquetas, favoritos y filtros

1. Abre el menú **⋯** de un archivo, o selecciona varios (`Mayús+clic` para un rango) para actuar en bloque.
2. Añade **etiquetas** de colores a mano o deja que la IA las proponga; `T` abre el gestor de etiquetas.
3. Haz clic en la estrella para marcar un modelo como **favorito** (`F` abre los favoritos).
4. Combina **filtros** (tipo, tamaño, peso, estado de impresión, «Stock de filamento») y **guarda** el filtro para reutilizarlo.
5. Para renombrar muchos archivos: **Renombrado en bloque** (buscar/reemplazar, prefijo, sufijo, numeración), con vista previa antes de confirmar.

## Ver y preparar un modelo en 3D

1. Haz clic en la miniatura de un archivo: se abre el **visor 3D** (funciona sin conexión).
2. Gira y haz zoom; en un 3MF multiplaca, cambia de una placa a otra.
3. Lanza el **análisis de imprimibilidad** (voladizos): Stellio propone **orientaciones** recomendadas.
4. Usa la **colocación automática** para disponer varias piezas en la cama de tu impresora.
5. Envía el resultado al slicer desde el visor.

## Reparar una malla dañada

1. Abre **Reparación**: Stellio lista los archivos con agujeros o aristas abiertas (el análisis también se hace en segundo plano al crear las miniaturas).
2. Elige un archivo y lanza la **reparación**; compara **antes / después**.
3. El archivo se repara en su sitio; se conserva una copia de seguridad `.bak` por si acaso.

## Convertir archivos

1. Abre **Convertidor** y elige uno o varios archivos (STL, 3MF, OBJ, PLY, AMF, STEP).
2. Selecciona el formato de salida: STL, 3MF, OBJ, PLY, OFF o GLB.
3. Si hace falta, marca **Reparar automáticamente la malla** y **Eliminar el archivo original**.
4. Inicia la conversión. Una conversión por lotes se puede cancelar en cualquier momento: los archivos ya convertidos se conservan.

## Poner orden: duplicados y papelera

1. Abre **Duplicados**: se agrupan los archivos idénticos y los de **geometría similar** (el mismo modelo renombrado o reexportado).
2. Conserva el que quieras y elimina los demás.
3. ¿Eliminado por error? `Ctrl+Z` lo deshace durante 5 minutos; la **Papelera** guarda los elementos más tiempo y permite restaurarlos o eliminarlos definitivamente.

## Agrupar archivos en proyectos

1. Abre **Proyectos** y crea uno; añade los archivos de un mismo objeto (cuerpo, tapa, soportes…).
2. Un 3MF **multiplaca** añadido a un proyecto se divide en un 3MF por placa (también disponible: **Dividir las placas**, en el menú ⋯).
3. Sigue el avance («En curso» / «Terminados») y haz clic en **Coste del proyecto** para valorar todo el conjunto.

## Descargar modelos

1. Abre **Descargar** (o `Ctrl+N`) y pega el enlace de un modelo (Printables, MakerWorld, Thingiverse, Nexprint, Creality Cloud, Snapmaker Space).
2. Conecta una vez la cuenta que se pida (consulta [Descargas](es-Downloads)).
3. Elige la **fuente** de destino: el archivo llega con su **origen** (enlace, autor, licencia).
4. Stellio comprueba cada día si existe una **nueva versión** del modelo; **Mis likes** y **Mis creaciones** recuperan tus modelos de las cuentas conectadas.

## Conectar una impresora

1. Abre **Impresoras → Añadir**: la **detección de red** propone las máquinas encontradas; si no, introduce tipo, dirección y clave de acceso.
2. Indica el **volumen de impresión** (X, Y, Z): Stellio te avisa antes del envío si una pieza es demasiado grande.
3. Si quieres, elige el **slicer de esta impresora** (1.0.8): será el que se abra para esta máquina.
4. Activa las opciones útiles: **timelapse**, **foto de fin de impresión**, **vigilancia por IA**, **enchufe inteligente** (consumo real).

## Enviar un archivo al slicer

1. Desde la biblioteca o el visor, haz clic en **Enviar al slicer**.
2. En la ventana: mira la **estimación** (peso, tiempo), elige la **impresora**, la **bobina** y el **perfil de ajustes**, o deja «Automático».
3. Lee las **comprobaciones antes de imprimir**: bobina por secar, filamento abrasivo, volumen superado, material insuficiente.
4. Haz clic en **Enviar**: el archivo se abre en el slicer de la impresora (o en el de Ajustes), con los perfiles vinculados a la máquina. La bobina se descuenta si lo has pedido.

💡 Para vincular perfiles a una impresora, impórtalos desde Ajustes → Slicer.

## Preparar lo siguiente: «Imprimir pronto»

1. En el menú **⋯** de un archivo, elige **Añadir a imprimir pronto**.
2. Abre **Imprimir pronto**: arrastra para **reordenar**.
3. Envía un elemento directamente al slicer o quítalo de la lista.

## Seguir una impresión

1. En la tarjeta de la impresora: temperatura, progreso, **cámara en directo** y nombre del archivo en curso.
2. Un **widget flotante** muestra el avance en todas las páginas.
3. La **campana** te avisa (fin, fallo, mantenimiento, stock bajo); activa las **notificaciones push** (ntfy, Telegram, Discord, webhook) para enterarte con la ventana cerrada.
4. Al 100 %, Stellio toma la **foto final**: márcala como *Éxito* o *Fallo* con un clic. El **timelapse** se monta automáticamente.

## Valorar, reimprimir, encontrar tus fotos

1. Abre **Historial**: filtra por plataforma, resultado o fechas.
2. Valora cada impresión como **éxito** o **fallo**: alimenta las recomendaciones y las estadísticas.
3. **Ver el archivo** o **Reimprimir** como la última vez (mismos ajustes).
4. Encuentra tus fotos en la **Galería**; **Mis G-codes** guarda los G-codes vinculados a un archivo con el botón **Abrir en el slicer**.

## Controlar mis bobinas

1. Abre **Inventario de filamento**: añade bobinas a mano (o importa Excel/CSV), vincula **Spoolman**, **TigerTag** u **OpenPrintTag**, o busca una bobina en la **Open Filament Database**.
2. Al enviar al slicer, elige la bobina: Stellio **descuenta** el consumo y comprueba que queda suficiente.
3. En **Pesaje y previsión**, pesa una bobina: Stellio estima su **fecha de agotamiento** y te avisa cuando se acerca.
4. Registra el **secado** de una bobina para seguir su estado; usa **Recomprar** para abrir la tienda del fabricante.

## Calcular un coste y hacer un presupuesto

1. Abre la calculadora desde un archivo (**Coste**) o un proyecto (**Coste del proyecto**).
2. Revisa material, electricidad, **desgaste de la máquina**, **gastos fijos**, **margen** y **cantidad**: se muestran el precio unitario y el total.
3. Haz clic en **Generar el presupuesto (PDF)**: indica cliente y descripción. El PDF se conserva y se encuentra en el widget **Presupuestos**.
4. Fija el margen por defecto en **Ajustes → Tarificación de impresión**.

## Gestionar pedidos, clientes y facturas

1. Activa *Activar las funciones de coste, presupuesto y facturación* en Ajustes: aparece la pantalla **Gestión**.
2. Envía un presupuesto al cliente con su **enlace de seguimiento**: puede aceptarlo o rechazarlo en línea; la aceptación crea la tarea de impresión. **Stellio no procesa ningún pago.**
3. Sigue la **cola de pedidos**, los pagos, las facturas de anticipo y los abonos; el **reparto inteligente** propone la impresora adecuada sin lanzar nunca una impresión.
4. Cada mes, exporta la **contabilidad** (ZIP con CSV y PDF).

## Mantener mis impresoras

1. En la tarjeta de una impresora, abre **Mantenimiento** y elige la **marca**: se ofrecen tareas recomendadas.
2. Añádelas a tu seguimiento: pasan a «pendientes» según las horas de impresión y los días transcurridos.
3. Registra tus **piezas de desgaste** (boquillas, placas, correas) con umbral de alerta y tus **calibraciones** por filamento.

## Diagnosticar un fallo: S.O.S Print e IA

1. Abre **S.O.S Print** y describe el problema (foto posible).
2. Responde a las preguntas, una a una (4 como máximo): Stellio reduce las hipótesis y da un **diagnóstico final**.
3. Para la IA local, instala [Ollama](https://ollama.com/) y configúralo en **Ajustes → Inteligencia artificial**. La **vigilancia de fallos** te avisa sin detener nunca la impresión.

## Usar Stellio en el móvil y a distancia

1. En **Ajustes → Acceso móvil**, escanea el **código QR**: la biblioteca se abre en tu móvil (instalable como una aplicación).
2. Para la app **Android**, escanea el código QR específico.
3. Fuera de casa: activa el **acceso remoto** (Cloudflare Tunnel o dirección personalizada) o crea un **enlace para compartir** temporal.
4. Comparte en solo lectura con una **cuenta de invitado**.

## Copia de seguridad y restauración

1. Abre **Ajustes → Copia de seguridad y datos** y **exporta** tus datos (.zip).
2. Programa **copias de seguridad automáticas**.
3. Para restaurar, **importa** el archivo .zip. Una actualización de Stellio nunca toca tus datos.

## Atajos que conviene conocer

| Atajo | Acción |
|---|---|
| `Ctrl+K` | Paleta de comandos |
| `Ctrl+N` | Nueva descarga |
| `Ctrl+Z` | Deshacer la última eliminación |
| `F` · `T` | Favoritos · gestor de etiquetas |
| `?` | Ayuda de atajos |

Lista completa: [Ajustes y datos](es-Settings-and-Data).

---
<sub>🌍 [🇫🇷 Français](fr-How-To) · [🇬🇧 English](en-How-To) · [🇩🇪 Deutsch](de-How-To) · [🇵🇹 Português](pt-How-To) · [🇮🇹 Italiano](it-How-To) · [🇨🇳 中文](zh-How-To) · [🇯🇵 日本語](ja-How-To) · [Todos los idiomas](Home)</sub>
