# Avances de NexoTren

## En desarrollo

La aplicación de escritorio para Windows está en desarrollo privado. Seguimos trabajando en su funcionamiento, presentación y estabilidad. Este espacio comunica avances generales, sin publicar la implementación ni sus integraciones.

## Novedades verificadas · 21 de diciembre de 2026

- Se ha completado un pulido local de las fichas: Cercanías e Iryo muestran paradas y horarios **programados** cuando están disponibles; no equivalen a llegadas observadas ni confirman puntualidad. Ouigo muestra los detalles disponibles sin inventar un itinerario completo. Los marcadores de Cercanías sin dirección conocida se muestran de forma neutra.
- Tras este ajuste se han repetido formato, análisis, pruebas automatizadas (69 pruebas de aplicación y 3 de integración Windows), compilación y apertura del ejecutable local. Queda pendiente la revisión de uso con datos actuales y la preparación de una distribución; el código y los datos de la aplicación permanecen privados.
- El radar Windows en desarrollo local incorpora Cercanías/Rodalies cuando hay posiciones publicadas. Iryo y Ouigo aparecen únicamente como **estimaciones aproximadas**, no como ubicaciones exactas ni GPS de esas operadoras. Marcadores, filtros y ficha diferencian lo real, lo estimado y la demostración; la cobertura puede variar y no confirma puntualidad.
- **No hay versión pública descargable.**
- Se han actualizado los nombres de ciudades y pueblos del mapa local. Las etiquetas se muestran según el nivel de zoom y el espacio disponible, por lo que algunas aparecen al acercarse. Las vías siguen siendo orientativas; mejorar su trazado y cobertura queda para un paso posterior.
- La revisión visual detallada de los rótulos del mapa sigue pendiente.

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
