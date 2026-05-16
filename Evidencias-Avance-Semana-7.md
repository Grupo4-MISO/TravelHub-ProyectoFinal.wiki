## Información general

 **Sprint:** Sprint 3

 **Duración:** 27 de abril de 2026 – 19 de mayo de 2026

 **Puntos de historia totales:** 42

## Burndown Chart

Al finalizar la semana 7 se culminaron todas las actividades que se tenían pendientes tanto para aplicativo web como móvil.

<img width="1643" height="658" alt="imagen" src="https://github.com/user-attachments/assets/c16f04af-793d-4967-85f4-41d475704c52" />

## Velocity Chart

Para la semana 7 en términos de velocidad, ejecutamos exactamente lo proyecto que correspondía a 14 puntos de historia de usuario (PHU). Esto se debe a que se terminaron las historias de usuario pendiente en el aplicativo web.

<img width="872" height="437" alt="imagen" src="https://github.com/user-attachments/assets/0256516c-e419-48a7-a596-427087f77322" />

## Value Chart

Al finalizar la semana 7 los avances realizados de las tareas comprometidas en el sprint se dieron principalmente en las funcionalidades web, culminando las Historias de Usuario relacionadas con crear, editar y aplicar descuentos sobre una tarifa desde el portal de hoteles, adicionalmente también se agrego un buscado y filtrado sobre las reservas de que tienen los hoteles y por último, un dashboard donde los hoteles pueden ver sus ingresos sobre reservas activas que tienen.

<img width="1647" height="722" alt="imagen" src="https://github.com/user-attachments/assets/37ec76a8-5597-4fce-a7ec-4c8ee0285b9b" />

## Release burndown chart

Como se puede observar en el gráfico del Release burndown chart, no queda trabajo pendiente en términos de puntos de historia de usuario (PHU) donde para el sprint III se tenían 42 PHU, se cumplieron todos y al finalizar el proyecto se cumplieron los 108 PHU en total.

<img width="826" height="510" alt="imagen" src="https://github.com/user-attachments/assets/5e21c32f-65be-4005-933b-9efdd6b4c194" />

## Code coverage chart

<img width="730" height="404" alt="imagen" src="https://github.com/user-attachments/assets/c96458ec-fdf9-429f-8cd4-17aca6d5a98e" />

### Análisis de cobertura – Sprint II

- Cobertura más alta: Búsquedas con 91%. Muy bien.
- Promedio general: Aproximadamente 82%. Es un nivel aceptable.
- La mayoría de los microservicios tiene cobertura mayor al 70%, lo que muestra consistencia.

## Retrospectiva

A continuación, se adjunta el diagrama de estrella para nuestra restrospectiva:

<img width="1084" height="824" alt="imagen" src="https://github.com/user-attachments/assets/dd36a38f-446f-48f2-9e6a-1dcefd8d0426" />

# Resumen General

La retrospectiva evidencia un equipo con buenas prácticas técnicas y de colaboración ya establecidas, especialmente en temas de integración continua, revisión de código y comunicación frecuente. Sin embargo, también se identifican problemas relacionados con la gestión del tiempo, disciplina en procesos de revisión y fortalecimiento de prácticas de calidad como pruebas unitarias y automatización.

El equipo demuestra una orientación clara hacia la mejora continua y una buena disposición para adoptar procesos más maduros de desarrollo.

---

# Análisis por Categoría

# 1. Stop (Dejar de hacer)

## Aspectos identificados
- Llegar tarde a las reuniones de equipo.
- Postergar tareas.
- Aceptar Pull Requests sin revisión de cambios.
- Estimar y priorizar sin tener todo en cuenta.

## Análisis

### Problemas de disciplina operativa
El equipo reconoce dificultades relacionadas con la puntualidad y la procrastinación. Esto puede generar:
- Retrasos acumulativos.
- Desorganización en la planeación.
- Dependencia entre tareas bloqueadas.
- Reducción de productividad colectiva.

### Riesgo técnico en revisiones de código
Aceptar Pull Requests sin revisión es uno de los hallazgos más importantes. Esto puede ocasionar:
- Bugs en producción.
- Deuda técnica.
- Integraciones inestables.
- Código inconsistente.

El equipo ya reconoce el problema, lo cual es positivo porque indica conciencia de calidad.

### Planeación con incertidumbre
La retrospectiva muestra que las estimaciones actuales presentan incertidumbre tecnológica y falta de información suficiente. Esto indica:
- Historias poco refinadas.
- Investigación insuficiente antes del desarrollo.
- Posible falta de spikes técnicos.

---

# 2. Keep Doing (Seguir haciendo)

## Aspectos identificados
- Reuniones de revisión de actividades semanales.
- Pair Programming.
- Daily meetings.
- Mantener documentación actualizada.
- Integraciones de código mediante Pull Requests.
- Cada integrante realiza sus actividades.
- Movimiento de tareas de estado en el tablero.

## Análisis

### Buena cultura de comunicación
El equipo mantiene múltiples mecanismos de comunicación:
- Dailies.
- Revisiones semanales.
- Seguimiento visual de tareas.

Esto favorece:
- Transparencia.
- Visibilidad del progreso.
- Detección temprana de bloqueos.

### Prácticas ágiles correctamente implementadas
El uso constante del tablero y la actualización de estados demuestra:
- Adopción real de metodologías ágiles.
- Seguimiento organizado del flujo de trabajo.
- Responsabilidad individual.

### Pair Programming como fortaleza
La práctica de Pair Programming aporta:
- Transferencia de conocimiento.
- Reducción de errores.
- Mayor cohesión técnica.
- Mejor calidad del código.

### Documentación activa
Mantener documentación actualizada es una práctica madura poco común en muchos equipos. Esto:
- Reduce dependencia entre miembros.
- Facilita onboarding.
- Mejora mantenibilidad.

---

# 3. Start (Comenzar a hacer)

## Aspectos identificados
- Detallar las tareas del tablero ToDo.
- Informar bloqueos o dudas lo antes posible.
- Socializar decisiones de arquitectura.
- Automatizar releases desde milestones.
- Probar la aplicación en dispositivos físicos.
- Implementar Pipeline para pruebas E2E.

## Análisis

### Necesidad de mayor refinamiento
El equipo identifica que las tareas necesitan mayor detalle. Esto puede indicar:
- Historias ambiguas.
- Criterios de aceptación poco claros.
- Dificultades para estimar.

Se recomienda:
- Refinamientos semanales.
- Historias más pequeñas.
- Definición clara de “Done”.

### Escalamiento temprano de bloqueos
El hecho de mencionar bloqueos sugiere que algunos problemas permanecen ocultos demasiado tiempo.

Impactos posibles:
- Retrasos innecesarios.
- Trabajo duplicado.
- Dependencias no visibles.

### Arquitectura poco socializada
El equipo reconoce que las decisiones técnicas deben compartirse mejor. Esto es importante porque:
- Evita conocimiento centralizado.
- Reduce dependencia de personas específicas.
- Mejora consistencia técnica.

### Madurez DevOps en crecimiento
Las propuestas de:
- Automatizar releases.
- Seguir con pipelines E2E.
- Probar en dispositivos físicos.

muestran una evolución hacia prácticas más maduras de CI/CD y aseguramiento de calidad.

---

# 4. More Of (Hacer más)

## Aspectos identificados
- Reuniones periódicas para revisar avances.
- Explicación del trabajo realizado al grupo.
- Uso de convenciones de nombres para commits.
- Demostraciones e integraciones continuas.
- Revisar en detalle Pull Requests.
- Añadir variables al strings.xml.

## Análisis

### Intercambio constante de conocimiento
El equipo quiere aumentar la socialización técnica. Esto indica:
- Interés por compartir conocimiento.
- Necesidad de alineación técnica.
- Intención de fortalecer colaboración.

### Mejora del versionamiento
El uso de convenciones para commits refleja interés en:
- Mejor trazabilidad.
- Historial más limpio.
- Facilitar debugging y auditoría.

### Integración continua más frecuente
El equipo reconoce el valor de integrar constantemente para:
- Detectar conflictos temprano.
- Reducir errores de merge.
- Mantener estabilidad.

### Pull Requests más rigurosos
Este punto aparece tanto en “Stop” como en “More Of”, indicando que:
- El equipo considera crítica la calidad de revisión.
- Existe conciencia de una debilidad actual.
- Hay intención real de mejorar el proceso.

---

# 5. Less Of (Hacer menos)

## Aspectos identificados
- Hacer cambios sin informar al equipo.
- Integraciones de código sin pruebas unitarias.

## Análisis

### Problemas de comunicación técnica
Realizar cambios sin informar puede generar:
- Conflictos de integración.
- Trabajo duplicado.
- Decisiones inconsistentes.
- Pérdida de trazabilidad.

### Déficit de pruebas automatizadas
La ausencia de pruebas unitarias es probablemente el riesgo técnico más importante encontrado en la retrospectiva.

Consecuencias:
- Bugs frecuentes.
- Regresiones.
- Baja confianza en despliegues.
- Dificultad para refactorizar.

Este hallazgo además conecta directamente con:
- Mejora de Pull Requests.
- Automatización de calidad.

---

# Hallazgos Principales

## Fortalezas del equipo
- Buena comunicación diaria.
- Uso activo de prácticas ágiles.
- Cultura de documentación.
- Pair Programming.
- Integración mediante Pull Requests.
- Interés por mejorar procesos técnicos.

## Debilidades principales
- Falta de pruebas unitarias.
- Revisiones de código insuficientes.
- Problemas de puntualidad y procrastinación.
- Planeación con incertidumbre.
- Bloqueos comunicados tarde.

---

# Nivel de Madurez del Equipo

El equipo se encuentra en una etapa intermedia de madurez ágil y técnica:

### Aspectos maduros
- Organización del trabajo.
- Comunicación frecuente.
- Colaboración técnica.
- Uso de Git y Pull Requests.

### Aspectos aún inmaduros
- Automatización de calidad.
- Testing.
- Estimaciones.
- Governance técnico.
- Rigurosidad en revisiones.

---

# Recomendaciones Estratégicas

## Corto plazo
1. Hacer obligatoria la revisión de Pull Requests.
2. Definir checklist de revisión.
3. Mejorar puntualidad y seguimiento de tareas.
4. Comunicar bloqueos en menos de 24 horas.
5. Definir criterios mínimos de testing.

## Mediano plazo
1. Implementar pruebas unitarias obligatorias.
2. Automatizar pruebas E2E.
3. Formalizar estándares de arquitectura.
4. Implementar convenciones de commits.

## Largo plazo
1. Métricas de calidad de código.
2. Cobertura mínima de pruebas.
3. Automatización completa de releases.
4. Estrategia de branching más robusta.
5. Monitoreo de calidad continua.

---

# Conclusión

La retrospectiva refleja un equipo comprometido, colaborativo y con disposición a mejorar. Existe una base sólida de prácticas ágiles y de comunicación, pero el principal reto actual está en fortalecer la calidad técnica mediante mejores revisiones, pruebas automatizadas y procesos de integración más rigurosos.

El equipo ya tiene identificadas correctamente sus principales debilidades, lo cual es una señal positiva de madurez. Si se implementan las acciones propuestas, el grupo puede evolucionar rápidamente hacia un proceso de desarrollo más estable, predecible y escalable.