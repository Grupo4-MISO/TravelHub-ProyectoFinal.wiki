## Burndown Chart

A continucación, se presenta el Burndown Chart

<img width="1639" height="661" alt="imagen" src="https://github.com/user-attachments/assets/ce986dad-d79e-46b8-8619-2827a10aa2d4" />

## Análisis del Burndown Chart – Sprint 2

## Información general
- **Sprint:** Sprint 2  
- **Duración:** 14 de abril de 2026 – 26 de abril de 2026  
- **Puntos de historia totales al inicio:** 33
- **Eje X (fechas):** 15 abr, 17 abr, 19 abr, 21 abr, 23 abr, 25 abr  
- **Eje Y:** Puntos de historia restantes (0 – 33)

## Análisis de la trayectoria
### Comparación con la línea guía
- **Inicio del sprint (15 abr):**  
  El trabajo restante está por encima a la línea ideal. Esto sugiere que las actividades se terminaron al finalizar la primera semana del sprint.

- **Mitad del sprint (19–21 abr):**  
  La desviación se mantiene. En este punto el equipo mantiene buen ritmo de trabajo.

- **Final del sprint (25–26 abr):**  
  El trabajo restante alcanza el cero. Con todos los puntos de historia implementados.

4. **Utilizar herramientas de seguimiento diario** para detectar desviaciones antes de que se acumulen.

## Conclusión final
El burndown chart es un indicador clave de la salud del sprint. Basado en la gráfica analizada, el equipo presentó un desempeño estable comparando otros sprints.

---

## Velocity Chart


<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/1a2bb163-a395-42d5-ae32-cd95c53c3e6b" />



## Value Chart

A continuación, se adjunta la gráfica de valor de negocio:

<img width="1030" height="561" alt="imagen" src="https://github.com/user-attachments/assets/5e1bcd02-8ff4-4685-8bb3-ae30d5a59b18" />

## Análisis del Value Chart – Valor de negocio entregado (hasta semana 4)

## Información general
- **Métrica:** Valor del ingreso acumulado (escala 0–100)
- **Periodo planificado:** Semana 0 a semana 7
- **Periodo realmente ejecutado:** Semana 0 a semana 4
- **Valor máximo alcanzado:** 76% en la semana 4
- **Estado actual:** El valor restante (24%, desde semana 5 hasta 7) **no se ha podido implementar**.

## Datos reales (hasta semana 4)

| Semana | Valor acumulado | Incremento semanal | Observación |
|--------|----------------|--------------------|--------------|
| 0      | 0              | –                  | Inicio       |
| 1      | 23             | +23                | Implementado |
| 2      | 41             | +18                | Implementado |
| 3      | 60             | +19                | Implementado |
| 4      | 76             | +16                | Implementado |
| 5      | (86)           | –                  | No implementado |
| 6      | (94)           | –                  | No implementado |
| 7      | (100)          | –                  | No implementado |

*Los valores entre paréntesis son los planificados originalmente, no ejecutados.*

## Análisis de lo implementado (semanas 0–4)

### Logros alcanzados
- **Incremento sostenido alto:** En las primeras 4 semanas se entregaron 76 puntos de valor, con un ritmo promedio de **19 puntos por semana**.
- **Mayor pico en semana 1:** +23 puntos, indicando un entregable de altísimo valor inmediato.
- **Cobertura temprana:** A la semana 3 ya se tenía el 60% del valor total planificado. Esto demuestra una excelente priorización y ejecución inicial.

### Patrón de la curva (semanas 0–4)
La curva es **creciente y ligeramente desacelerada**:
- Semana 1: 23
- Semana 2: 18 (mantiene)
- Semana 3: 19 (se recupera)
- Semana 4: 16 (baja leve, pero todavía alto)

## Retrospectiva

A continuación, se adjunta el diagrama de estrella para nuestra restrospectiva:

<img width="1128" height="831" alt="imagen" src="https://github.com/user-attachments/assets/a782f56e-0f85-46a2-8ee8-0379d7393251" />

## Análisis de la retrospectiva – Diagrama Estrella de Mar

### Stop – Aspectos a eliminar urgentemente
El equipo ha identificado hábitos que dañan la predictibilidad, la transparencia y la colaboración:
- **Aislamiento y falta de comunicación**: trabajar por separado sin integrarse al equipo genera silos y retrabajos.
- **Mala gestión de tiempos y compromisos**: no respetar fechas ni cumplir lo pactado erosiona la confianza con stakeholders y dentro del equipo.
- **Estimación sin considerar incertidumbre**: ignorar riesgos técnicos lleva a sobreestimaciones o incumplimientos.
- **Cambios sin aviso y dejar tareas para el final**: introducen caos y estrés, dificultando la planificación.

### Keep doing – Prácticas que deben consolidarse
El equipo ya cuenta con una base sólida de ingeniería y colaboración:
- **Pair programming** y **revisión de código** mejoran la calidad y comparten conocimiento.
- **Dueños individuales por HU** aseguran responsabilidad clara, sin perder colaboración.
- **Integración continua y Pull Requests** mantienen el código estable y revisado.
- **Reuniones para aclarar objetivos** y **demostraciones conjuntas** alinean al equipo y detectan errores temprano.
- **Pruebas manuales** y **DoR** garantizan que las tareas estén listas antes de ser trabajadas.
- **Ayuda activa** y **puntualidad** fortalecen la cultura de equipo.

### Start – Oportunidades de mejora
Tres iniciativas muy valiosas para el siguiente sprint:
1. **TDD en Historias de Usuario**  
   - Beneficio: reduce defectos, documenta el comportamiento esperado y facilita el refactoring.  
   - Acción: dedicar 1 hora de capacitación interna y aplicar TDD en al menos una HU compleja.
2. **Visibilidad de disponibilidad para ayudar**  
   - Beneficio: elimina tiempos muertos y acelera el desbloqueo de compañeros.  
   - Acción: implementar un check-in diario rápido (“¿Quién terminó y puede ayudar?”) o usar un canal de Slack/Teams.
3. **Herramientas de análisis estático de código**  
   - Beneficio: detecta problemas de estilo, seguridad y mantenibilidad automáticamente.  
   - Acción: elegir una herramienta (SonarQube, ESLint, Pylint, etc.) e integrarla al pipeline de CI.

---

## Próximos pasos (plan de acción para el próximo sprint)

| Acción | Responsable | Fecha límite | Criterio de éxito |
|--------|-------------|--------------|-------------------|
| **Reunión de 30 min** para socializar la reclasificación y acordar el compromiso de eliminar los ítems de **Stop** | Scrum Master | Antes del primer día del sprint | El equipo entiende y acepta los cambios |
| **Implementar TDD** en una historia de usuario prioritaria | Equipo de desarrollo (pareja asignada) | Fin del sprint | La HU tiene pruebas unitarias escritas antes del código de producción |
| **Establecer un canal** para notificar disponibilidad de ayuda | Todo el equipo | Día 1 del sprint | Al menos 3 instancias de ayuda |
| **Seguimiento en daily meeting**  | Scrum Master | Cada daily | Reducción visible de comportamientos aislados y cambios sin aviso |

---

## Conclusión

El equipo tiene una base excelente de prácticas colaborativas y técnicas (Keep doing). El principal desafío está en **erradicar malos hábitos de comunicación y planificación** (Stop). Las tres propuestas de Start son maduras y atacan puntos débiles comunes. Con este plan de acción, el próximo sprint puede elevar significativamente su predictibilidad y calidad.
