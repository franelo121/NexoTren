# Avances de NexoTren

## En desarrollo

La aplicación de escritorio para Windows está en desarrollo privado. Seguimos trabajando en su funcionamiento, presentación y estabilidad. Este espacio comunica avances generales, sin publicar la implementación ni sus integraciones.

## Novedades verificadas · 2 de enero de 2027

- Se pueden consultar bajo demanda avisos generales de Cercanías/Rodalies y cancelaciones publicadas de larga distancia Renfe. Si los datos no están disponibles o son antiguos, la aplicación lo indica. **Que no aparezca un aviso o una cancelación no garantiza servicio normal ni que un tren esté circulando.** Los avisos de red no se asignan automáticamente a trenes del mapa.
- En la ficha de un tren de larga distancia con datos recientes se puede pedir la evolución de su desfase publicado. No convierte horarios o previsiones en llegadas observadas; un cero o un hueco no demuestra puntualidad. No se inventan datos equivalentes para Iryo u Ouigo.
- Cambios guardados **solo en un commit local privado**. Formato y análisis limpios, 90 pruebas de aplicación y 6 de integración Windows, compilación y apertura del ejecutable. La revisión visual y una prueba en Windows limpio siguen pendientes. Este repositorio contiene solo novedades: **sin código, datos ni binarios descargables**.

## Novedades verificadas · 1 de enero de 2027

- Los puntos de estación AVE tienen un símbolo más visible y se distinguen mejor de los rótulos de ciudades. Su ubicación publicada no indica el andén, el acceso ni la parada vigente de un tren. Los mensajes al señalar trenes y estaciones, el crédito cartográfico y los indicadores de procedencia son más legibles; siguen identificándose estimaciones, observaciones antiguas y demostraciones.
- El mapa muestra menos pueblos pequeños a escalas generales, mantiene prioridad visual para localidades cercanas a estaciones publicadas y recupera detalle al acercar. No se han eliminado localidades ni se deducen itinerarios o paradas por proximidad. Se ha ajustado la consulta de rótulos durante el desplazamiento, **sin demostrar todavía una mejora de fluidez en uso real**.
- El botón «Apoya NexoTren» abre Ko-fi al pulsarlo; el aviso periódico sigue pudiendo cerrarse. No hay anuncios ni pagos integrados. Los cambios están guardados solo en el desarrollo local: pasaron 83 pruebas de aplicación, 5 de integración Windows, análisis y compilación, y se abrió el ejecutable. **La revisión visual sigue pendiente; aquí no se publica código, datos ni binarios, y no hay descarga.**

## Novedades verificadas · 30 de diciembre de 2026

- Los servicios tienen ahora colores diferenciados en los marcadores y en los nombres del buscador. El buscador incorpora filtros rápidos y palabras clave por tipo de tren; las tarjetas muestran el destino y la próxima estación **solo si constan** en los datos cargados. Si faltan, se indica «No disponible».
- Las estimaciones, observaciones antiguas y demostraciones siguen identificadas: **el color no significa posición en directo**. No se han añadido trenes ni fuentes nuevas ni se garantiza cobertura completa.
- Cambio guardado en un commit local privado. Se verificaron 82 pruebas automatizadas, 5 de integración Windows, análisis, compilación y apertura del ejecutable. La revisión visual de franelo sigue pendiente; **no se publica aquí código, datos ni binarios**.

## Novedades verificadas · 29 de diciembre de 2026

- La búsqueda antes mostrada como vista previa ya funciona en el desarrollo local para los trenes **cargados**: admite código, servicio y origen o destino cuando esos datos constan. Al seleccionar un resultado se abre su ficha y se centra el mapa; el seguimiento es opcional y puede desactivarse. No incorpora posiciones nuevas ni convierte estimaciones o datos antiguos en ubicaciones en vivo.
- Esta versión pasó 79 pruebas automatizadas y 5 de integración Windows, además de análisis, compilación y apertura del ejecutable. **Franelo la revisará visualmente otro día**; no se presenta como aprobada ni como versión descargable. La aplicación, su código, datos y binarios siguen fuera de este repositorio.

## Novedades verificadas · 28 de diciembre de 2026

- Se ha ajustado la preparación del mapa para que la interfaz pueda seguir respondiendo durante la carga. Una medición local muestra esa mejora de respuesta, pero no una reducción consistente del tiempo total ni del tamaño de los datos.
- El cambio está guardado únicamente en el desarrollo local. Pasó 75 pruebas automatizadas y 3 de integración Windows, además de análisis, compilación y apertura del ejecutable. La revisión visual específica y una medición prolongada siguen pendientes. **No se publica código, datos ni binarios; todavía no hay descarga.** El buscador sigue siendo solo una vista previa.

## Novedades verificadas · 26 de diciembre de 2026

- La barra superior se ha reorganizado y el diálogo de filtros separa mejor los grupos y controles; se puede desplazar también en ventanas compactas. La búsqueda mostrada en la cabecera es **solo una vista previa**: escribir, buscar y seguir trenes queda para una fase posterior.
- El mapa incorpora una capa que permite mostrar u ocultar pequeños puntos de estación AVE sin reemplazar los nombres de ciudades. Al señalar uno se muestran su nombre y su punto publicado; no representa un andén o acceso exacto, la parada confirmada de un tren en vivo ni la totalidad de las estaciones posibles.
- Franelo revisó y aprobó visualmente este conjunto. El desarrollo local pasó 75 pruebas automatizadas y 3 pruebas de integración Windows, además de análisis, compilación y apertura del ejecutable. **La aplicación, su código, datos y binarios permanecen fuera de este repositorio; no hay versión descargable.**

## Novedades verificadas · 24 de diciembre de 2026

- La ficha de cada tren se ha reorganizado para mostrar con más claridad la procedencia, el desfase publicado cuando existe y las secciones de itinerario, paradas, servicio e información. En el panel compacto, las pestañas son visibles y se puede desplazar el contenido para leer las advertencias completas.
- Las cuatro secciones comparten ahora una presentación en tarjetas oscuras, también para los datos parciales disponibles de Ouigo. El progreso visual solo aparece cuando hay un valor disponible; la información programada, estimada y observada sigue diferenciada. Franelo ha aprobado la revisión visual de la ficha.
- Se utiliza una **ilustración original genérica**, no una fotografía del tren ni una imagen que identifique su modelo. No se han añadido fotos ajenas sin derechos de uso comprobados, ni se han alterado las posiciones o las fuentes. Los horarios programados y las previsiones siguen separados de las observaciones.
- Tras el ajuste, la aplicación local pasó 73 pruebas automatizadas y 3 pruebas de integración Windows, además de análisis, compilación y apertura del ejecutable. El código y los datos permanecen locales; **todavía no hay versión descargable**.

## Novedades verificadas · 23 de diciembre de 2026

- Los marcadores del mapa se han renovado: muestran una dirección solo cuando se dispone de ella y la posición sigue vigente. Si no consta el rumbo, permanecen neutros. La selección se destaca; se muestran el código y el desfase publicado solo cuando están disponibles, sin presentar estimaciones ni demostraciones como ubicaciones exactas.
- Es posible mostrar u ocultar vías, ríos y rótulos del mapa. Esta opción no cambia las posiciones de los trenes ni su procedencia. No se ha añadido una capa de estaciones sin datos y derechos de uso comprobados.
- El cambio está implementado y probado localmente (71 pruebas de aplicación y 3 de integración Windows, compilación y apertura del ejecutable). Queda pendiente la revisión visual de los nuevos controles y marcadores. El código y los datos permanecen locales; **no hay versión pública descargable**.

## Novedades verificadas · 22 de diciembre de 2026

- El mapa local incorpora un trazado ferroviario offline más detallado, con distintos niveles de visibilidad al acercarse. Las líneas sirven como contexto visual y **no** son rutas, posiciones ni horarios de los trenes.
- Franelo ha revisado el aspecto de las vías y lo ha aprobado. También quedó aprobada la revisión visual de los rótulos de ciudades y pueblos. Se han repetido las pruebas automatizadas (69 de aplicación y 3 de integración Windows), la compilación y la apertura del ejecutable local. No se ha comprobado aún el uso prolongado ni la distribución en un Windows limpio.
- La aplicación y los datos cartográficos permanecen en el desarrollo local. **No hay versión pública descargable.**

## Novedades verificadas · 21 de diciembre de 2026

- Se ha completado un pulido local de las fichas: Cercanías e Iryo muestran paradas y horarios **programados** cuando están disponibles; no equivalen a llegadas observadas ni confirman puntualidad. Ouigo muestra los detalles disponibles sin inventar un itinerario completo. Los marcadores de Cercanías sin dirección conocida se muestran de forma neutra.
- Tras este ajuste se han repetido formato, análisis, pruebas automatizadas (69 pruebas de aplicación y 3 de integración Windows), compilación y apertura del ejecutable local. Queda pendiente la revisión de uso con datos actuales y la preparación de una distribución; el código y los datos de la aplicación permanecen privados.
- El radar Windows en desarrollo local incorpora Cercanías/Rodalies cuando hay posiciones publicadas. Iryo y Ouigo aparecen únicamente como **estimaciones aproximadas**, no como ubicaciones exactas ni GPS de esas operadoras. Marcadores, filtros y ficha diferencian lo real, lo estimado y la demostración; la cobertura puede variar y no confirma puntualidad.
- **No hay versión pública descargable.**
- Se han actualizado los nombres de ciudades y pueblos del mapa local. Las etiquetas se muestran según el nivel de zoom y el espacio disponible, por lo que algunas aparecen al acercarse. Las vías siguen siendo orientativas; mejorar su trazado y cobertura queda para un paso posterior.
- En aquel momento quedaba pendiente la revisión visual de los rótulos del mapa; se aprobó posteriormente.

## Novedades verificadas · 20 de diciembre de 2026

- El radar Windows ya incorpora Media Distancia (Regional), AVANT y AVANT EXP, además de los servicios de larga distancia existentes. Los filtros y la ficha muestran su categoría cuando hay datos disponibles. La cobertura puede ser parcial; una última posición antigua se distingue de una ubicación reciente.
- El apoyo voluntario desde la aplicación dirige a Ko-fi con confirmación previa. No es necesario donar para usar NexoTren.
- Primeros ajustes visuales del radar: colores más sobrios, filtros accesibles sin ocupar permanentemente el mapa y menos textos superpuestos. Se han revisado límites e islas y corregido trazos cartográficos que quedaban sueltos en algunas zonas fronterizas. Es trabajo local sujeto a revisión; las demás mejoras visuales siguen pendientes.
- El mapa incorpora contexto visual del sur de Francia y Andorra, recupera el rótulo de Cádiz y suaviza algunos detalles cartográficos confusos. La ficha muestra primero lo esencial y deja las explicaciones extensas disponibles al desplegarlas. Estos cambios son locales y aún necesitan revisión visual; no suponen cobertura ferroviaria nueva ni una versión pública.
- Se han comprobado pruebas automatizadas, compilación Windows y apertura de la aplicación en el desarrollo local. **Todavía no hay versión pública descargable.**

## Próximos pasos

- Mejorar la experiencia de uso y completar funcionalidades previstas.
- Seguir revisando la claridad de las estimaciones de Iryo y Ouigo; no se prometen posiciones exactas ni en directo.
- Definir una función de meteorología para una fase posterior. Aún no están decididos los datos que mostrará ni su fecha.
- Verificar la estabilidad antes de ofrecer una versión descargable.

Las novedades se publicarán aquí cuando estén verificadas. **Aún no hay descarga ni fecha de lanzamiento anunciada.**
