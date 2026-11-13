> 🇪🇸 [Inicio](es-Home) · [Instalación](es-Installation) · [Primeros pasos](es-Getting-Started) · [Biblioteca](es-Library) · [Impresoras](es-Printers) · [Filamento](es-Filament) · [Descargas](es-Downloads) · [Inteligencia artificial](es-AI) · [Costes y gestión](es-Costs-and-Management) · [Acceso remoto y móvil](es-Remote-Access) · [Edición servidor](es-Server-Edition) · [Ajustes y datos](es-Settings-and-Data) · [Solución de problemas](es-Troubleshooting) · [Contribuir](es-Contributing) · **Novedades**

# Novedades

Las novedades de cada versión de Stellio (página generada automáticamente a partir del changelog).

## v1.0.7

- Insignia de progreso de las impresoras oculta en la página Impresoras y dentro de la ventana de una impresora
- Aplicación Android rehecha: dirección interna (red local) y externa con cambio automático entre ambas, vinculación por código QR, cámara para las fotos de archivos terminados y S.O.S Print
- El APK se compila automáticamente en GitHub en cada versión cuando ha cambiado
- Foto al final de la impresión: se toma cuando la impresión llega al 100 % (la pieza sigue en la cama), en todas las impresoras, en lugar de unos segundos después de parar
- La insignia de progreso de impresión se coloca justo a la izquierda de la flecha «volver arriba» cuando se muestra, en todas las páginas (sin solaparse)
- Sección «Pesaje y previsión»: el peso TigerTag solo sirve para prever el agotamiento; solo se muestran las bobinas a punto de agotarse (el resto está en el inventario)
- macOS: si el puerto 5000 está ocupado («Receptor AirPlay»), Stellio elige automáticamente otro puerto libre en lugar de mostrar una ventana en blanco
- Foto al final de la impresión: una sola foto (sin duplicado con la detección IA) y nunca marcada «Fallido» automáticamente; un clic en la insignia de la galería permite elegir el resultado
- Las impresoras añadidas (tipo, modelo, estado — nunca nombre, dirección ni clave) aparecen siempre en la exportación de registros y en las issues de GitHub enviadas desde Stellio
- «Mis G-codes»: nuevo botón para enviar un G-code directamente al slicer predeterminado (en la lista y en la ficha)
- AppImage de Linux: compilada sobre una base más antigua (Ubuntu 22.04, glibc más antigua) para funcionar en más equipos, e incluye un archivo .zsync / información de actualización integrada (seguimiento de versiones, actualizaciones delta)
- AppImage: nombre simplificado sin «linux» (Stellio-vX.Y.Z-x86_64.AppImage)
- Tema: ahora sigue el sistema y empieza en claro por defecto (oscuro solo si el sistema o el usuario lo piden)
- Servidor / LXC de Proxmox: se añaden protecciones (también para contenedores existentes mediante update-stellio): comprobación automática cada minuto (reinicia Stellio si deja de responder, reinicia la red si se pierde la dirección IP, libera registros si el disco está casi lleno), servicio que nunca deja de reiniciarse, límites de CPU/RAM, registros limitados a 100 MB

## v1.0.6

- Nueva pantalla «Gestión» para lo financiero (presupuestos de clientes, contabilidad, stock de piezas), visible solo cuando las funciones de coste, presupuestos y facturación están activadas; las demás novedades están en «Para imprimir pronto», el inventario de filamento y los Ajustes (Notificaciones push, Slicer)
- Enlace de seguimiento para el cliente: consulta el presupuesto y lo acepta o rechaza en línea; la aceptación crea la tarea de impresión y muestra sus datos de anticipo (Stellio no procesa ningún pago)
- Exportación contable mensual: un archivo ZIP con el CSV de documentos, los PDF de facturas y el resumen de totales por mes
- Stock de piezas terminadas con umbral de alerta y reposición (tarea de impresión manual o automática)
- Reparto inteligente: Stellio propone la mejor impresora para cada tarea en espera (libre, material cargado, cola) y nunca inicia una impresión
- Resumen diario o semanal por notificación y push (tareas terminadas, retrasos, energía, bobinas, facturas, stock)
- Pesada de bobinas: peso restante TigerTag o pesada manual, consumo diario y fecha estimada de agotamiento
- Compartir perfiles de slicer: envío a otra instancia de Stellio vinculada o descarga del archivo original
- Corrección: el botón «Descargar» de un G-code vinculado a un archivo ya funciona también en la aplicación de Windows
- Corrección: la casilla «Foto al final de la impresión» (igual que la vigilancia por IA y el enchufe inteligente) vuelve a guardarse en impresoras Klipper, OctoPrint y PrusaLink
- Corrección: timelapse más fiable (imagen obtenida incluso sin URL de instantánea ni ffmpeg, microcortes de red tolerados); el descuento de bobina lee el peso en el G-code y avisa cuando se desconoce el peso del archivo
- «Mis me gusta / Mis creaciones»: comprobación automática de las cuentas conectadas en cada inicio de la aplicación de escritorio y cada 24 h en las ediciones de servidor
- Enlaces de presupuesto: siempre externos (nunca una dirección local); si el acceso remoto está desactivado, la pantalla «Gestión» ofrece activarlo con un clic

## v1.0.5

- Arquitectura: main.py se reparte en 14 módulos dentro de la carpeta modules/ (impresión, enchufe inteligente, timelapse, MQTT, notificaciones, compartir, seguimiento de clientes, copia de seguridad, comentarios, instancias remotas, perfiles de slicer, clientes, papelera, TigerTag, S.O.S Print), sin cambios de funcionamiento
- Seguridad: los archivos de código y configuración (.py, .sh, .yml, .db…) ya no son accesibles desde el navegador
- Corrección: icono del enchufe mal colocado en la tarjeta de la impresora
- Spoolman: Stellio ya no escribe el consumo en Spoolman (la bobina se descontaba dos veces: al enviar al slicer y después de imprimir, por Spoolman)

## v1.0.4

- Enchufe inteligente (Shelly, Tasmota, Home Assistant): Stellio lee los vatios durante la impresión y registra el consumo real (kWh) y su coste en el historial; la potencia medida sustituye después a la estimación en los presupuestos. Nueva ventana «Consumo» (por impresora, por periodo) y vatios en directo en la tarjeta de la impresora
- Cámara: foto automática al terminar cada impresión, añadida a la galería del archivo
- Vigilancia IA de fallos (Ollama de visión, 100 % local): alerta ante espaguetis o una pieza despegada, sin detener nunca la impresión automáticamente. Los tokens de los enchufes se cifran y nunca se devuelven al navegador

## v1.0.3

- Panel: el widget «Cuentas externas» ahora también funciona para cuentas de invitado (solo conectado / no conectado, nunca credenciales)
- Mis me gusta: los modelos de Creality Cloud muestran ahora título e imagen sin tener que probar en los ajustes; un error parcial (creaciones no encontradas) ya no se muestra si hay modelos

## v1.0.2

- Ventana «Elegir el destino» de «Mis me gusta» y «Mis creaciones»: misma presentación que la ventana Descargar (lista de carpetas, botón Crear una carpeta, botón Examinar)
- Nuevo modo daltónico (Ajustes > Accesibilidad): rojo-verde o azul-amarillo, para distinguir fácilmente éxito / aviso / error
- Nuevo tamaño de texto (Ajustes > Accesibilidad): Normal, Grande o Muy grande para personas con baja visión
- 8 paletas de color nuevas (rojo, amarillo, lima, gris…) y la lista de paletas ahora se puede plegar
- Imagen de fondo: elige cómo se muestra (llenar, imagen completa, mosaico) y ajusta su tamaño y posición
- 9 paletas más (negro y rojo, negro y amarillo, gris y rojo, plata…) y lista de paletas con desplazamiento
- 4 paletas más: negro y violeta, negro y naranja, gris y naranja, gris y violeta
- Actualización automática: una versión publicada hace menos de 10 minutos no se ofrece (salvo con «Buscar actualizaciones»)
- Miniaturas: por defecto usan el color del tema; la opción «Color de miniaturas manual» da prioridad al color elegido. Paletas negras más oscuras, negro y rojo más intenso
- Widgets «Stock de filamento bajo» y «Por pedir»: los filamentos negros o blancos se ven bien
- La pantalla de inicio usa los colores de la paleta elegida
- Miniaturas en pausa: el efecto de onda de los marcos en espera se detiene
- Pausa de miniaturas: la generación se detiene de verdad (también para las tarjetas visibles) y se desactivan las animaciones de espera
- Panel: el texto de los widgets ya no toca la barra de desplazamiento

## v1.0.1

- Demo y cuentas de invitado: «Buscar actualizaciones» y «Acerca de» muestran ahora la versión instalada (en lugar de «{{version}}» o «Cargando…»)
- Demo: se ocultan los widgets de administración del panel (MQTT / Home Assistant, actualizaciones, instancias, copias de seguridad)
- Ventana «Elegir el destino» (Mis me gusta / Mis creaciones): corregida la visualización de los botones e iconos
- Descargas: el archivo aparece enseguida en la biblioteca, sin esperar al análisis completo de las fuentes (útil con una carpeta de red), y la barra de progreso indica cómo va la generación de su miniatura

## v1.0.0

- «Mis likes» y «Mis creaciones»: el botón Descargar abre ahora una ventana para elegir el destino (carpeta de origen existente, carpeta nueva o añadir una carpeta de origen), en lugar de un mensaje que pedía elegir una antes. Igual para «Descargar todo»
- MakerWorld: cuando la sesión ha caducado o se rechaza, el mensaje lo indica con claridad (con el código HTTP) y pide volver a iniciar sesión, en lugar de un simple «no se encontró ningún archivo 3D»
- Visor 3D: los volúmenes modificadores, las partes negativas y los soportes forzados/bloqueados de los archivos 3MF de Bambu Studio / Orca ya no se muestran como piezas (se acabaron las cajas o cilindros estirados alrededor del modelo)
- Cuentas de invitado: el mensaje de «solo lectura» solo aparece justo después de hacer clic, no por una petición automática en segundo plano

## v0.9.9

- Generación de miniaturas más rápida: el renderizado por software (sin GPU) ahora está vectorizado con numpy, hasta 12× más rápido en modelos grandes (330 000 caras), con resultado idéntico
- Nuevo bloque «Salud de Stellio» en Ajustes → Diagnóstico: memoria, cola de miniaturas, tareas en curso, base de datos, disco, errores recientes, con alertas y copia en un clic
- Cancelación ampliada: la cola de miniaturas y la verificación de integridad ahora se pueden detener, con explicaciones en las ventanas correspondientes
- Nuevo registro de operaciones (tecla J, paleta de comandos o Ajustes → Diagnóstico): añadir, mover, renombrar, eliminar, convertir y dividir, con deshacer para un renombrado, movimiento o eliminación (desde la papelera)
- Tres widgets nuevos en el panel: Salud de Stellio, Papelera (restaura elementos eliminados) y Novedades (texto en el idioma de la interfaz)
- Nuevos «Mis me gusta» y «Mis creaciones»: encuentra los modelos que has marcado o publicado en MakerWorld y Thingiverse, con miniatura, creador y enlace al modelo. Una sección por plataforma, visible solo si la cuenta está conectada y tiene modelos; descarga con un clic o de todo lo que falta en la biblioteca
- Papelera completa: los presupuestos, facturas, clientes, pedidos, proyectos, bobinas y archivos eliminados ya no se borran de inmediato. Van a la papelera (30 días por defecto, ajustable), donde puede restaurarlos o eliminarlos definitivamente; tras cada eliminación aparece un botón Deshacer
- Apariencia: 12 paletas de colores nuevas (Medianoche, Océano, Bosque, Crepúsculo, Rosa, Brasa, Nord, Papel, Menta, Cielo, Lavanda, Cerezo), un editor para personalizar cada color de la interfaz (fondos, textos, bordes, estados) y exportar/importar temas
- Imagen de fondo personalizable (Ajustes → Apariencia): elige una imagen y ajusta oscurecimiento, desenfoque y opacidad de los paneles; las ventanas siguen siendo opacas
- Atajos de teclado: J (registro), flechas para recorrer la cuadrícula de la biblioteca, Intro para abrir el archivo seleccionado
- Conjunto de pruebas automatizadas añadido al repositorio (carpeta tests/, ejecutado por GitHub Actions)

## v0.9.8

- División de las placas de un 3MF: la ventana ahora muestra el progreso (barra de progreso y «placa 3 de 6»); la división se hace en segundo plano y sigue siendo todo o nada
- Progreso añadido a las operaciones largas que no lo tenían: conversión de varios archivos (barra de progreso y «2 / 5», en el botón y en una notificación), adición de archivos arrastrando y soltando, e importación de una copia de seguridad (porcentaje de envío, luego «Procesando en el servidor…»)
- Archivos de varias placas: el número de placas se muestra ahora en la miniatura (junto al icono)
- La división de placas (no se conserva ningún archivo) y la conversión por lotes (los archivos ya convertidos se conservan) ahora se pueden cancelar con un botón «Cancelar»

## v0.9.7

- Miniaturas: un archivo cuyo renderizado supera el tiempo límite ya no se reintenta en bucle (conservaba su miniatura provisional, pero la comprobación de cobertura lo volvía a poner en cola en cada pasada, con el mismo fallo); los archivos de 20 MB o más se renderizan de uno en uno para que una biblioteca grande no agote la memoria
- Miniaturas: el renderizado por CPU (cuando OpenGL no está disponible) ahora se ejecuta de uno en uno, porque varios renderizados simultáneos se ralentizaban entre sí (una malla grande: 6 s sola, 109 s cada una con seis a la vez) y superaban su tiempo límite; se omite la corrección de normales, innecesaria para este renderizado (12 s ahorrados en una malla grande, imagen idéntica)

## v0.9.6

- Memoria: las miniaturas cuyo renderizado supera el tiempo límite ya no se acumulan en segundo plano (seguían usando CPU y memoria mientras empezaban las siguientes, lo que podía agotar la RAM en bibliotecas muy grandes de archivos pesados): ahora se cuentan, se detienen solas lo antes posible y la generación espera a que terminen antes de continuar

## v0.9.5

- Tema: ahora sigue por defecto el modo claro/oscuro del sistema (también en la pantalla de creación de cuenta e inicio de sesión) y cambia en directo con el sistema; la opción Oscuro/Claro sigue disponible en los ajustes
- Idioma: en Windows/macOS, Stellio arranca en el idioma del sistema (o el elegido en el instalador); el selector de idioma desaparece de la página de inicio de sesión y permanece en los ajustes. El instalador de Windows también sigue el idioma del sistema (EN, FR, DE, ES, IT, PT, JA)
- Demo pública de solo lectura: STELLIO_DEMO=1 genera 12 modelos libres y abre la interfaz como invitado con un clic (guía docs/DEMO.md); README con GIF de demostración y capturas por función

## v0.9.4

- Panel: la rueda del ratón ahora desplaza la página aunque el cursor esté sobre un widget (antes, en la edición servidor/navegador, había que colocarlo en otro punto de la página para poder desplazarse)
- Textos que faltaban traducidos: el campo «Dirección externa» de las impresoras y los mensajes de envío al slicer del PC ahora aparecen en el idioma elegido, en Windows y en la edición servidor (LXC)
- Seguimiento para el cliente: un enlace público por pedido (en cola, imprimiendo, listo para recoger) para enviar a su cliente, con mensaje opcional; no se expone ningún precio ni dato interno y el enlace se revoca con un clic (botón de enlace en la cola de pedidos); si el acceso remoto no está activo, la ventana ofrece crear el enlace de Cloudflare con un clic en lugar de un enlace con dirección IP
- Nuevo filtro «Imprimible en casa ahora mismo» en la biblioteca: conserva solo los archivos que caben en la cama de al menos una de sus impresoras y cuyo peso cabe en sus bobinas en stock o en el AMS
- Búsqueda por foto (botón de cámara en la barra de búsqueda): encuentra en su biblioteca los modelos parecidos a una foto, con un modelo de visión de Ollama 100 % local; indexación en segundo plano, una imagen cada vez, pausable y suspendida si falta memoria; modo suave por defecto (en pausa mientras usa Stellio o la CPU está ocupada, la mitad de los núcleos, modelo descargado de la memoria al terminar), con opción «ir más rápido»
- Inventario de filamento: la sección de inventario manual se oculta cuando está desactivada en los ajustes
- Acerca de: logo de TigerTag y botones de colaboración acordes con el estilo global
- Conversor: nuevos formatos de salida (STL ASCII, PLY, OFF, GLB) y orígenes STEP/STP/PLY/AMF realmente aceptados
- Página Reparación rediseñada (resumen, herramientas, tarjeta de análisis con progreso)
- Detección de defectos non-manifold durante la generación de miniaturas y el análisis en segundo plano
- Ventana de filtros más ancha en varias columnas: todo visible sin desplazarse

## v0.9.3

- Tarjetas de impresora: cuando una impresora está sin conexión, un logotipo sustituye el cuadrado negro de la cámara, se ocultan los botones en directo (monitorización, actualizar) y la tarjeta ya no se abre al hacer clic; editar, mantenimiento y eliminar siguen disponibles
- Configuración de impresoras Klipper, OctoPrint y PrusaLink: nuevo campo «Dirección externa» (p. ej. https://impresora.midominio.com); Stellio usa la dirección local cuando responde y cambia automáticamente a la externa si no (estado, historial, cámara)
- Impresoras Klipper: el tiempo restante y el total estimado al inicio de una impresión ahora son realistas (p. ej. 15 h para una impresión de 4 h 20): Stellio parte de la estimación del slicer y se ajusta poco a poco al progreso real
- Windows y todas las ediciones: la generación de miniaturas se adapta dinámicamente al equipo sin bloquear el resto: menos renders en paralelo cuando la memoria escasea, pausa cuando queda menos del 10 % de RAM libre (1 GB como mínimo), un límite de memoria propio para Stellio (25 % de la RAM, de 1,5 a 6 GB) y liberación de la memoria no usada tras cada render
- Miniaturas: nuevo botón de pausa / reanudar junto a la barra de progreso para detener o reanudar la generación en cualquier momento (los renders ya iniciados terminan; al abrir un archivo se sigue generando su miniatura)
- Se ha eliminado el botón «Salir de la aplicación» del encabezado: Stellio se cierra con la cruz de la ventana

## v0.9.2

- Impresoras Klipper / Moonraker: el progreso mostrado ahora coincide con Mainsail (posición en el archivo G-code) en lugar del progreso basado en el tiempo (M73); la diferencia podía ser de varios puntos (p. ej. 27 % en Stellio frente a 19 % en Mainsail)
- Edición servidor / LXC: un escaneo grande (p. ej. una fuente SMB de ~2000 archivos) ya no puede saturar la máquina: se detectan los núcleos realmente asignados al contenedor (no los del host Proxmox), el renderizado de miniaturas se limita en consecuencia y baja a 1 si la memoria libre casi se agota, y Stellio se ejecuta con prioridad baja de CPU y disco
- Edición Proxmox (LXC): el script de instalación limita ahora el servicio Stellio al 75 % de la RAM (ralentización progresiva, parada a 85 %) y al 75 % de la CPU del contenedor; las miniaturas también se pausan cuando la memoria del contenedor está casi agotada, en lugar de ser eliminadas repetidamente por el kernel (OOM)

## v0.9.1

- Script de Proxmox: corregido el error «storage_type: command not found» al elegir el almacenamiento del contenedor
- Primera instalación: la ventana «Novedades» ya no aparece sobre la visita guiada; se muestra después (y no se muestra con una biblioteca vacía, donde la sustituye la invitación a añadir una fuente)
- Edición de servidor (Proxmox, Docker, Raspberry Pi…): el ajuste «Inicio» (iniciar Stellio al arrancar Windows) ya no se muestra, porque solo sirve para la versión de Windows
- Edición de servidor: «Enviar al slicer» ahora abre el archivo en el slicer instalado en tu PC (OrcaSlicer, Bambu Studio, PrusaSlicer), también para archivos de una fuente de red (SMB); con otros slicers se descarga el archivo

## v0.9.0

- Proyectos: al hacer clic en la imagen de una pieza de la lista de archivos del proyecto se abre en el visor 3D
- MQTT / Home Assistant: los sensores de bobina usan el icono de Spoolman (boquilla de impresora 3D) y se corrige un icono inexistente
- Script de Proxmox: el disco del contenedor pasa de 8 a 32 GB por defecto (evita un disco lleno por las miniaturas y las copias de seguridad)
- Biblioteca: cuando la fuente de un archivo no está disponible, su miniatura sigue visible pero mucho más oscura (desde que se carga la lista)
- Primer uso: tras la visita guiada, si la biblioteca está vacía, una ventana invita a añadir una fuente o archivos, con un botón «Añadir» que abre la ventana de añadir fuente
- Fuentes: la disponibilidad se comprueba ahora en dos pasos, primero la red y luego la fuente (servidor y después recurso compartido), con reacción inmediata a desconexiones y reconexiones y mostrando el último estado conocido al abrir, para que las miniaturas se oscurezcan sin esperar a un análisis
- Visor: si la red está caída o la fuente no está disponible, al hacer clic en la miniatura se muestra una ventana con el motivo en lugar de abrir el visor con un error, y el botón «Abrir en el visor» se oculta en la ventana de detalles (clic derecho)
- Biblioteca: cuando una fuente no es accesible durante el análisis automático (red caída, disco desconectado, conexión perdida durante el análisis), sus archivos y miniaturas se conservan en la biblioteca en lugar de eliminarse
- Detalles del archivo (clic derecho): si la fuente no está disponible, el archivo ya no se analiza; se muestra el motivo
- Nuevo: archivo de G-code en cada proyecto (sugerencia de GitHub). Conserve G-code con ajustes precisos, por ejemplo para piezas técnicas o prototipos con filamentos técnicos: material, boquilla, altura de capa, temperaturas, tiempo y peso se leen del archivo, con notas libres, descarga y eliminación
- Nuevo: menú Acciones de un archivo > «Mis G-code» para subir sus propios G-code asociados a ese archivo (ajustes leídos del archivo, notas, descarga, eliminación), conservados aunque la fuente no esté disponible
- Nuevo widget «G-code» en el panel: los G-code archivados (de proyectos y archivos) con sus ajustes; un clic abre el detalle con la misma presentación que el clic derecho en un archivo, con la miniatura del archivo y el G-code

## v0.8.9

- Nuevo: MQTT / Home Assistant crea también un dispositivo «Stellio» (además de las impresoras) con unos cuarenta sensores: número de archivos (total, STL, 3MF, G-code, nuevos del mes), tamaño de la biblioteca, favoritos, proyectos, fuentes, impresiones (total, hoy, 7 y 30 días, fallos, tasa de éxito, horas), impresoras en línea o imprimiendo, bobinas, mantenimientos pendientes, notificaciones sin leer, costes, presupuestos pendientes, facturas impagadas y vencidas, clientes, pedidos, versión, tiempo activo y tamaño de la base de datos. Los sensores de costes, presupuestos y pedidos siguen el interruptor «Costes, presupuestos y facturación»
- Nuevo: MQTT / Home Assistant añade más sensores. Por impresora: temperatura de la cámara, capa actual y total, horas de impresión acumuladas, días hasta el próximo mantenimiento, alertas «bobina casi vacía» y «deriva de impresión». Dispositivo Stellio: las mismas alertas como sensores binarios, una entidad por bobina de Spoolman, TigerTag o manual (peso restante), próxima entrega, piezas pendientes de imprimir, margen previsto y real, fecha de la última copia de seguridad, actualización disponible (comprobada cada 6 h) y última versión

## v0.8.8

- Nuevo: sección «Costes, presupuestos y facturación» en los ajustes, que agrupa tarifas de impresión, presupuestos y SMTP, con un interruptor general: desactivado, se oculta todo lo relativo a costes, presupuestos, facturas, clientes y pedidos (menús de acciones, fichas, proyectos, historial, estadísticas, panel). Los datos se conservan
- Nuevo: control y elección de bobina al enviar al slicer. La ventana de envío lista todo el inventario (Spoolman, TigerTag, manual, AMS) con la cantidad restante y un indicador suficiente / insuficiente; la bobina elegida se asigna al archivo y, si no basta, el envío pide confirmación indicando lo que falta; el envío grupal también permite elegir la bobina archivo por archivo, con control de la cantidad acumulada
- Nuevo: margen real en los pedidos. Cada pedido creado desde un presupuesto compara el margen previsto con el real hasta ahora (horas de impresión medidas, piezas fallidas como desecho, material), con un total en la cola de pedidos
- Nuevo: cola de pedidos. Un presupuesto marcado como «aceptado» crea automáticamente una tarea de impresión (pieza, cantidad, material) asignada a la impresora menos ocupada, con fecha de entrega prevista, seguimiento de piezas impresas y avisos de retraso; avance automático opcional con cada impresión terminada
- Nuevo: alertas proactivas. Notificación (y push) cuando una bobina está casi vacía (umbral ajustable), cuando la temperatura se desvía de la consigna o cuando el avance de una impresión se detiene
- Nuevo: mantenimiento predictivo. Cada tarea muestra su fecha estimada según tu ritmo real de impresión (horas por día en 30 días) y llega una notificación 3 días antes
- Nuevo: seguimiento de pagos. Cada presupuesto y factura tiene un estado (borrador, enviado, aceptado, pagado, vencido) y una fecha de vencimiento; el panel señala las facturas vencidas con el importe por cobrar (notificación push opcional «Facturas vencidas»)
- Nuevo: libreta de clientes. Fichas (datos de contacto, NIF, notas), historial y totales facturado / cobrado / pendiente por cliente, importación desde el historial de presupuestos, autocompletado y datos del cliente en presupuestos y facturas
- Nuevo: envío de presupuestos y facturas por correo (servidor SMTP configurable en ajustes, correo de prueba) y exportación contable CSV (periodo y tipos de documento a elegir, compatible con Excel)
- Nuevo: facturas de anticipo y abonos. Se puede emitir una factura de anticipo (en % o importe) desde un presupuesto; la factura final descuenta los anticipos ya facturados; se puede emitir un abono total o parcial sobre cualquier factura (numeración AB-AAAA-NNNN)
- MQTT: el botón de prueba ahora publica las entidades en Home Assistant, prefijo de descubrimiento configurable y aviso si MQTT no está activado/guardado

## v0.8.7

- Novedad: impresoras Bambuddy. Añade una impresora Bambu Lab gestionada por tu servidor Bambuddy (dirección, clave API, elige la impresora de la lista): estado, progreso, temperaturas, nombre del archivo, cámara y timelapse disponibles en Stellio
- Novedad: previsión de consumo de filamento. El inventario estima cuántos días durará cada bobina al ritmo de tus impresiones recientes y el widget «Por pedir» avisa antes de quedarte sin (umbral en días ajustable en los ajustes de stock bajo)
- Novedad: integración MQTT / Home Assistant. Stellio publica el estado de tus impresoras (estado, progreso, tiempo restante, temperaturas, archivo) en tu broker MQTT y declara automáticamente las entidades en Home Assistant; incluye eventos de impresión terminada y fallida (Ajustes › MQTT / Home Assistant) (edición servidor: Raspberry Pi, Proxmox, Linux)
- Novedad: colecciones inteligentes en la biblioteca. Etiquetas con contador en vivo (añadidos esta semana, nunca impresos, ya logrados, para reintentar, rápidos, grandes proyectos) filtran la biblioteca con un clic, junto a tus filtros guardados
- Mejora: las ventanas que contienen un formulario ya no se cierran al hacer clic fuera, para no perder lo que estabas escribiendo (la cruz, Cancelar y Esc siguen funcionando)
- Corrección: en la ventana de cálculo de costes, la etiqueta «Precio de la electricidad» ya no muestra la unidad duplicada y los campos de precio y potencia quedan alineados a la misma altura
- Mejora: al hacer clic en un presupuesto (panel o historial de presupuestos) se abre directamente su PDF en una ventana de vista previa, con un botón para descargarlo
- Mejora: las dos columnas de la página de Ajustes están equilibradas, con el mismo número de secciones a la izquierda y a la derecha
- Novedad: dos widgets en el panel. «Timelapses» muestra los últimos timelapses (un clic abre el vídeo) y «MQTT / Home Assistant» (edición servidor) muestra el estado de la conexión con el broker; al hacer clic se listan las entidades visibles en Home Assistant con sus valores y topics
- Presupuestos: descuento (en % o importe), edición de presupuestos existentes y creación de una factura definitiva numerada a partir de un presupuesto
- Presupuestos: PDF bloqueado contra modificaciones, casilla «Conforme» y recuadro de firma del cliente
- Presupuestos: copia de texto desactivada en el PDF, condiciones generales en la página 2 (texto por defecto en 8 idiomas, editable en Ajustes)
- Presupuestos: abrir un presupuesto desde el panel ya no pide ningún código (vista previa sin cifrar; el PDF descargado sigue bloqueado)

## v0.8.6

- Novedad: timelapse automático. Actívalo en los ajustes de una impresora: Stellio toma fotos con su cámara durante la impresión y crea un vídeo MP4 al final (lista, reproducción, descarga y eliminación desde la página Impresoras; intervalo ajustable, requiere ffmpeg)
- Novedad: enlaces para compartir en solo lectura. Desde el modo taller, crea un enlace secreto a una página sin cuenta que muestra el estado de las impresoras (progreso, tiempo restante, temperaturas, nombres de archivo opcionales), revocable en cualquier momento
- Novedad: alertas de deriva de calidad. El panel avisa cuando la tasa de fallos de una impresora, material o perfil aumenta claramente en los últimos 30 días
- Corrección: el modelo Bambu Lab elegido al añadir una impresora ahora se guarda correctamente (la cámara de X1/X2/P2/H2 usaba por error el modo del A1)

## v0.8.5

- Panel: al hacer clic en «Actualización disponible» se abre directamente la ventana de actualización (en vez de Ajustes)
- Envío al slicer: la comprobación previa indica ahora si la pieza cabe en la cama (y en qué otras impresoras cabe si es demasiado grande) o avisa de que no se ha indicado el volumen de impresión
- Impresoras: el volumen de impresión se sugiere automáticamente según el modelo (Bambu, Creality, Prusa, Elegoo, FlashForge…) y sigue siendo editable
- Historial: nuevo botón para crear un informe de impresión para compartir (imagen PNG con miniatura, duración, filamento, impresora y coste opcional) para descargar o copiar
- Nuevo «Modo taller»: pantalla completa de las impresoras (progreso, tiempo restante, temperaturas) pensada para tableta y móvil, mantiene la pantalla encendida y también se abre con #workshop

## v0.8.4

- Añadir impresora: la comprobación de compatibilidad está actualizada (Bambu X2D/P2S/H2, Elegoo Centauri Carbon 1 y 2 y resinas Saturn/Mars, FlashForge 5M/5M Pro/AD5X, Creality K1/K2/Ender-3 V3/Hi se reconocen como compatibles y eligen el tipo correcto)
- Añadir impresora: la etiqueta de Bambu Lab del selector de tipo enumera ahora todas las familias compatibles (X1, X2D, P1, P2S, A1, H2)
- Biblioteca: la etiqueta «Nuevo» de los archivos recientes ahora está traducida a todos los idiomas
- Documentación: los README (8 idiomas) muestran más capturas de las funciones clave y enumeran las marcas y modelos de impresoras compatibles
- Inventarios (Spoolman / manual / TigerTag): cada sección se puede contraer como en Ajustes y se recuerda su estado

## v0.8.3

- Ajustes: nueva opción «Rendimiento de las miniaturas» (Automático / Económico / Normal / Rápido) para elegir cuántas miniaturas se dibujan a la vez; en automático, un equipo modesto dibuja solo una a la vez y una regeneración grande se reparte en el tiempo
- Miniaturas: el indicador de progreso está traducido («Miniaturas: 120/800 · pendientes: 680»), muestra el número de renders simultáneos y se reinicia en cada actualización
- Miniaturas de 3MF multicolor: lectura más rápida de los colores pintados
- Miniaturas: los modelos muy detallados (copos de nieve, piezas caladas o planas, hasta 400 000 triángulos) ya no se deforman en esquirlas; los 3MF enormes (decenas de MB de malla) usan las vistas previas de placas del slicer, instantáneas y fieles; las miniaturas afectadas se regeneran automáticamente
- Corrección: durante la generación de miniaturas, la biblioteca ya no desaparece con «Error de conexión» (lectura protegida de la caché, lista conservada en pantalla, reintento automático)
- Miniaturas en red (SMB): copia mucho más rápida en bloques grandes, máximo 2 lecturas simultáneas para no saturar el NAS, pausa automática de un servidor inaccesible y un mensaje de error claro (en lugar de «expected str, bytes or os.PathLike object, not NoneType»)
- Miniaturas 3MF: se elimina el fondo blanco de las vistas previas del slicer (objeto recortado sobre el fondo oscuro) y se descartan las que muestran la cama cuadriculada en favor del render 3D con los colores del archivo; las miniaturas afectadas, también las de red, se regeneran automáticamente
- Miniaturas 3MF de PrusaSlicer: ya no se usa la vista previa del slicer con la cama cuadriculada; la pieza se renderiza en 3D como un STL (malla completa, color del filamento del archivo); las miniaturas afectadas se regeneran automáticamente
- Miniaturas 3MF de PrusaSlicer: un archivo cuyos filamentos tienen todos el mismo color se renderiza como pieza de un solo color (malla completa) en lugar de un render multicolor simplificado; los 3MF multicolor conservan más triángulos. Consola: avisos de red SMB inofensivos ocultados, constantes de diálogos de pywebview actualizadas
- Ajustes › Tarifas de impresión: el margen de precio (%) vuelve a poder configurarse una sola vez; es el valor por defecto del calculador de costes y de los presupuestos
- Historial de impresión: el precio de venta (coste + margen) se muestra junto al coste cuando hay un margen definido; las estadísticas y los informes siguen basándose en el coste real
- Windows: aparece un icono de Stellio junto al reloj mientras Stellio está en ejecución (clic = abrir, clic derecho = Abrir / Salir); versión portable: se comprueba la carpeta del navegador integrado antes de abrir y el detalle del error se escribe en los registros si la ventana no se abre

🔗 [GitHub Releases](https://github.com/stellio-app/stellio/releases)

---
<sub>🌍 [🇫🇷 Français](fr-Changelog) · [🇬🇧 English](en-Changelog) · [🇩🇪 Deutsch](de-Changelog) · [🇵🇹 Português](pt-Changelog) · [🇮🇹 Italiano](it-Changelog) · [🇨🇳 中文](zh-Changelog) · [🇯🇵 日本語](ja-Changelog) · [Todos los idiomas](Home)</sub>
