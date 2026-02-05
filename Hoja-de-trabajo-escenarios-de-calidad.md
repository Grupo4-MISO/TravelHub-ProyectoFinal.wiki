# Escenarios de calidad

## Desempeño

- ID: EC001
- Requisito de calidad: Desempeño
- Version: 1

|Fuente|Estímulo|Artefacto|Ambiente|
|--------|--------|--------|--------|
|Usuario que ingresa al sistema de cualquier país|Se realiza una búsqueda de hospedajes sin filtros o con cualquiera de los filtros disponibles y sus combinaciones|Sistema de consultas|Operación normal de 100 usuarios concurrentes por país|

|Respuesta|Medida de la respuesta|
|---------|---------|
|Información de todos los hospedajes disponibles para le usuario según sus filtros de búsqueda|Menos de 800ms (p95)|

---

- ID: EC002
- Requisito de calidad: Desempeño
- Version: 1

|Fuente|Estímulo|Artefacto|Ambiente|
|--------|--------|--------|--------|
|Usuario que ingresa al sistema de cualquier país|Se selecciona la propiedad para ver su detalle.|Sistema de consultas|Operación normal de 100 usuarios concurrentes por país|

|Respuesta|Medida de la respuesta|
|---------|---------|
|Información detallada de una de las propiedades|Menos de 500ms (p95)|

## Disponibilidad

- ID: EC003
- Requisito de calidad: Disponibilidad
- Version: 1

|Fuente|Estímulo|Artefacto|Ambiente|
|--------|--------|--------|--------|
|Usuario de Travelhub de cualquier país|El usuario ingresa al sistema para realizar cualquiera de las actividades permitidas|Todo el sistema|Operación normal de 100 usuarios concurrentes por país|

|Respuesta|Medida de la respuesta|
|---------|---------|
|El sistema se encuentra funcional y disponible, respondiendo dentro de los tiempos esperados|Mayor al 99.95% mensualmente|

---

- ID: EC004
- Requisito de calidad: Disponibilidad
- Version: 1

|Fuente|Estímulo|Artefacto|Ambiente|
|--------|--------|--------|--------|
|Encargado de despliegue de las aplicaciones|Se realiza el despliegue de una nueva versión de alguno de los servicios existentes|Sistema a desplegar|Operación normal de 100 usuarios concurrentes por país|

|Respuesta|Medida de la respuesta|
|---------|---------|
|El despliegue se realiza exitosamente sin generar indisponibilidad o interrupciones en el funcionamiento del código|0% de indisponibilidad del servicio desplegado en la ventana de despliegue.|

## Facilidad de modificación

- ID: EC005
- Requisito de calidad: Facilidad de modificación
- Version: 1

|Fuente|Estímulo|Artefacto|Ambiente|
|--------|--------|--------|--------|
|Equipo de desarrollo|Se agrega o se realizan cambios en el código de alguno de los servicios|Sistema modificado|Operación normal de 100 usuarios concurrentes por país|

|Respuesta|Medida de la respuesta|
|---------|---------|
|Código nuevo funcional en el repositorio central|Cobertura de pruebas mayor al 80%.|

---

- ID: EC006
- Requisito de calidad: Facilidad de modificación
- Version: 1

|Fuente|Estímulo|Artefacto|Ambiente|
|--------|--------|--------|--------|
|Equipo de desarrollo|Se agrega un nuevo canal de distribución (OTA)|Sistema de distribución|Operación normal de 100 usuarios concurrentes por país|

|Respuesta|Medida de la respuesta|
|---------|---------|
|Nuevo canal de distribución disponible|Implementación realizada en menos de 60 horas, con un solo desarrollador.|
