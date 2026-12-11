# KPIs de salud de comunidad y roadmap de producto

## 1. Objetivo

Definir indicadores clave de rendimiento (KPIs) para evaluar la salud de la comunidad académica de Chuspa Social y establecer una hoja de ruta de mejoras para la versión v0.2.0.

Los indicadores permitirán medir la participación de los usuarios, la actividad académica, la moderación de contenidos y el desempeño del marketplace.

Los valores de alerta propuestos son umbrales iniciales y deberán ajustarse con los datos reales de funcionamiento de la plataforma.

## 2. KPIs de salud de comunidad

### 2.1. Usuarios activos

*Objetivo:* medir cuántos usuarios participan activamente en la plataforma.

- Indicador: usuarios activos diarios (DAU) y mensuales (MAU).
- Fórmula: cantidad de usuarios únicos que realizaron al menos una actividad válida durante el período.
- Fuente SQL: data/analysis/usuarios_activos.sql.
- Complemento: data/analysis/resumen_actividad_mensual.sql.
- Frecuencia: diaria y mensual.

*Umbrales de alerta:*
- Normal: actividad estable o creciente.
- Advertencia: disminución superior al 10 % respecto al período anterior.
- Crítico: disminución superior al 20 % durante dos períodos consecutivos.

### 2.2. Publicaciones por materia

*Objetivo:* conocer qué materias generan mayor participación académica.

- Indicador: número de publicaciones agrupadas por materia.
- Fórmula: total de publicaciones válidas de cada materia durante un período.
- Fuente SQL: data/analysis/publicaciones_por_materia.sql.
- Frecuencia: semanal y mensual.

*Umbrales de alerta:*
- Advertencia: una materia activa presenta una reducción superior al 30 % de publicaciones.
- Crítico: una materia no registra publicaciones durante 30 días, cuando anteriormente tenía actividad.

### 2.3. Tiempo de resolución de reportes

*Objetivo:* evaluar la rapidez con la que el equipo de moderación atiende los reportes de la comunidad.

- Indicador: tiempo promedio entre la creación de un reporte y su resolución.
- Fórmula: suma de los tiempos de resolución dividida entre el número de reportes resueltos.
- Fuente relacionada: data/analysis/deteccion_spam_y_reportes.sql.
- Frecuencia: semanal y mensual.

*Consideración técnica:* la consulta relacionada con spam y reportes debe revisarse para comprobar si contiene las fechas de creación y resolución. Si no las contiene, será necesario instrumentar esos datos para calcular el KPI correctamente.

*Umbrales de alerta propuestos:*
- Normal: promedio inferior a 24 horas.
- Advertencia: promedio entre 24 y 48 horas.
- Crítico: promedio superior a 48 horas o más del 20 % de reportes pendientes durante más de 72 horas.

### 2.4. Tasa de libros vendidos

*Objetivo:* medir el éxito de las publicaciones del marketplace académico.

- Indicador: porcentaje de libros vendidos respecto al total de publicaciones de libros.
- Fórmula: (libros vendidos / total de libros publicados) × 100.
- Fuente SQL: data/analysis/tasa_vendidos.sql.
- Complemento: data/analysis/listings_por_categoria.sql.
- Frecuencia: semanal y mensual.

*Umbrales de alerta:*
- Advertencia: reducción superior al 15 % respecto al mes anterior.
- Crítico: reducción superior al 30 % durante dos meses consecutivos.

## 3. Indicadores complementarios

| Indicador | Consulta relacionada | Utilidad |
|---|---|---|
| Comentarios por hora | comentarios_por_hora.sql | Identificar horarios de participación. |
| Reacciones por publicación | reacciones_por_post.sql | Medir interacción con contenidos. |
| Retención y crecimiento | retencion_y_crecimiento_tablas.sql | Analizar permanencia y crecimiento. |
| Etiquetas más utilizadas | tags_mas_usados.sql | Identificar intereses de la comunidad. |
| Detección de spam y reportes | deteccion_spam_y_reportes.sql | Apoyar la moderación. |

## 4. Sistema de alertas de salud comunitaria

Se propone utilizar tres niveles:

- *Verde:* indicadores dentro de los valores esperados.
- *Amarillo:* desviaciones que requieren seguimiento.
- *Rojo:* problemas importantes que necesitan intervención.

Las alertas deben revisarse periódicamente y acompañarse de un análisis de las causas. Una variación puntual no debe considerarse automáticamente un problema estructural.

## 5. Matriz RICE y MoSCoW

RICE permite priorizar iniciativas mediante cuatro factores:

- Reach (alcance): usuarios afectados durante un período.
- Impact (impacto): beneficio esperado, medido en una escala de 0,5 a 3.
- Confidence (confianza): certeza de la estimación, expresada como porcentaje.
- Effort (esfuerzo): trabajo estimado en persona-mes.

*Fórmula:*

RICE = (Reach × Impact × Confidence) / Effort

Los valores siguientes son estimaciones iniciales para orientar la planificación de v0.2.0. No representan resultados medidos.

| N.º | Iniciativa | Reach | Impact | Conf. | Effort | RICE | MoSCoW |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | Panel de KPIs comunitarios | 500 | 3 | 90 % | 2 | 675 | Must |
| 2 | Notificaciones de reportes | 300 | 3 | 90 % | 2 | 405 | Must |
| 3 | Mejoras en moderación de contenido | 400 | 3 | 85 % | 2 | 510 | Must |
| 4 | Búsqueda avanzada por materia | 350 | 2 | 85 % | 2 | 297,5 | Should |
| 5 | Sistema de recomendaciones de libros | 250 | 2 | 80 % | 3 | 133,3 | Should |
| 6 | Seguimiento de publicaciones favoritas | 200 | 2 | 85 % | 1,5 | 226,7 | Should |
| 7 | Estadísticas personales de participación | 180 | 1,5 | 80 % | 1,5 | 144 | Could |
| 8 | Mejoras de accesibilidad | 300 | 2 | 90 % | 2 | 270 | Should |
| 9 | Historial de transacciones del marketplace | 220 | 2 | 80 % | 2 | 176 | Should |
| 10 | Insignias por participación académica | 150 | 1 | 70 % | 2 | 52,5 | Could |

### 5.1. Interpretación MoSCoW

- *Must:* funcionalidades indispensables para la versión.
- *Should:* mejoras importantes que deberían implementarse.
- *Could:* mejoras convenientes si existe capacidad disponible.
- *Won't (por ahora):* funcionalidades que se posponen para una versión posterior.

Las diez iniciativas anteriores se distribuyen entre Must, Should y Could. Las funcionalidades Won't se definirán durante la planificación final según la capacidad del equipo.

## 6. Roadmap propuesto para v0.2.0

### Primera etapa: salud y moderación

- Implementar un panel de KPIs.
- Mejorar la gestión de reportes.
- Fortalecer la moderación de contenido.

### Segunda etapa: experiencia académica

- Mejorar la búsqueda por materia.
- Incorporar estadísticas personales.
- Implementar seguimiento de publicaciones favoritas.

### Tercera etapa: marketplace y experiencia

- Mejorar las recomendaciones de libros.
- Incorporar historial de transacciones.
- Mejorar accesibilidad.
- Evaluar insignias de participación.

## 7. Seguimiento y revisión

Se recomienda:

1. Revisar los KPIs semanalmente.
2. Elaborar un resumen mensual de salud comunitaria.
3. Identificar tendencias negativas y sus posibles causas.
4. Revisar los umbrales de alerta con datos reales.
5. Actualizar las prioridades RICE y MoSCoW en cada planificación de versión.
6. Documentar las decisiones y cambios realizados.

## 8. Conclusión

Los KPIs propuestos permiten observar la evolución de Chuspa Social desde cuatro dimensiones principales: participación académica, actividad de la comunidad, moderación y marketplace.

La matriz RICE y MoSCoW proporciona un criterio estructurado para priorizar mejoras, aprovechar los recursos del equipo y orientar el desarrollo de la versión v0.2.0.

Las estimaciones y umbrales deberán validarse con información real antes de utilizarlos como objetivos definitivos.
