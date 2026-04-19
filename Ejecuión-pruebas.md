# Documentación de Pruebas Frontend

## Introducción

Este documento describe la estrategia de pruebas implementada en el frontend de la aplicación, así como su integración dentro del pipeline de integración continua. El objetivo de estas pruebas es garantizar la calidad del código, validar el comportamiento de los componentes y prevenir errores antes del despliegue a producción.

## Herramientas y Tecnologías

Las pruebas del frontend están desarrolladas utilizando un framework de testing moderno para aplicaciones basadas en componentes (Angular). Se emplean pruebas unitarias enfocadas en validar tanto la lógica como la interacción de los componentes y servicios.

Las pruebas se ejecutan automáticamente dentro del pipeline de integración continua utilizando un entorno controlado, lo que asegura consistencia en los resultados.

### Ejecución de Pruebas

Durante el proceso de integración continua, las pruebas se ejecutan como parte de la fase de validación del código. Esto ocurre antes de la construcción del artefacto final, lo que permite detectar errores de manera temprana.

El comando de ejecución de pruebas lanza todos los archivos con extensión `.spec.ts`, los cuales contienen los casos de prueba definidos para cada componente o servicio.

## Cobertura de Pruebas

Actualmente, el frontend cuenta con un conjunto de pruebas que cubren múltiples módulos funcionales de la aplicación. Entre los principales componentes evaluados se encuentran:

- Página de autenticación (Login)
- Página principal (Home)
- Página de resultados de búsqueda
- Página de detalle de propiedades
- Componentes de navegación (navbar, footer)
- Componentes de búsqueda
- Servicios asociados a funcionalidades clave

Cada componente posee su respectivo archivo de pruebas donde se validan aspectos como:

- Renderizado correcto
- Interacción con el usuario
- Manejo de datos
- Integración con servicios

## Resultados de Ejecución

La ejecución más reciente de las pruebas muestra los siguientes resultados:

- Archivos de prueba ejecutados: 20
- Total de pruebas: 62
- Pruebas exitosas: 62
- Pruebas fallidas: 0

El tiempo total de ejecución fue aproximadamente de 4.5 segundos, incluyendo fases de transformación, configuración del entorno e importación de módulos.

Estos resultados indican que el sistema se encuentra estable desde el punto de vista del frontend, ya que todas las pruebas definidas han sido superadas correctamente.

## Integración con CI/CD

Las pruebas están completamente integradas en el pipeline de CI/CD. Cada vez que se realiza un push a la rama principal, se ejecuta automáticamente el conjunto de pruebas. En caso de que alguna prueba falle, el pipeline se detiene y no se continúa con el proceso de construcción y despliegue.

Este enfoque asegura que únicamente código validado y funcional sea promovido a los siguientes entornos.

## Buenas Prácticas Implementadas

La estrategia de pruebas sigue buenas prácticas de desarrollo, incluyendo:

- Separación de pruebas por componente
- Uso de mocks para dependencias externas
- Pruebas aisladas y reproducibles
- Ejecución automática en cada integración

## Evidencias de ejecución

<img width="869" height="518" alt="imagen" src="https://github.com/user-attachments/assets/1c3570e5-9788-4548-8603-5fd7ac98d1f5" />

# Documentación de Pruebas Backend

## Introducción

Este documento describe la estrategia de pruebas implementada en el backend del sistema y su integración dentro del pipeline de integración continua. El objetivo principal es validar la lógica de negocio, garantizar la integridad de los datos y asegurar que los servicios funcionen correctamente antes de ser desplegados.

## Herramientas y Tecnologías

Las pruebas del backend están desarrolladas en Python utilizando el framework `pytest`. Esta herramienta permite ejecutar pruebas unitarias de manera eficiente y proporciona reportes detallados sobre el estado de cada caso de prueba.

Las pruebas se ejecutan automáticamente dentro del pipeline de integración continua, lo que asegura que todos los cambios sean validados antes de avanzar a las siguientes etapas del proceso.

## Ejecución de Pruebas

Durante la fase de integración continua se ejecuta el siguiente comando:

```bash
pytest tests/ -v
```

## Integración con CI/CD

Las pruebas están completamente integradas en el pipeline de integración continua. Cada vez que se realiza un push a la rama `main`, se ejecutan automáticamente antes del proceso de construcción de la imagen Docker.

Si alguna prueba falla, el pipeline se detiene y no se continúa con el despliegue. Esto garantiza que únicamente código validado sea promovido a producción.

## Buenas Prácticas

La estrategia de pruebas implementa buenas prácticas de desarrollo, tales como:

- Validación de lógica de negocio mediante pruebas unitarias  
- Cobertura de escenarios exitosos y de error  
- Pruebas automatizadas en cada integración  
- Organización clara de los casos de prueba  
- Ejecución reproducible en entornos controlados

## Evidencias - MS Inventarios

<img width="701" height="459" alt="imagen" src="https://github.com/user-attachments/assets/380f6f7e-0bcf-4b8f-b4ce-46f008fcc1e6" />

## Evidencias - MS Comentarios

<img width="668" height="255" alt="imagen" src="https://github.com/user-attachments/assets/060dab42-db5d-4037-b566-a85858fcfd21" />

## Evidencias - MS Reservas

<img width="772" height="658" alt="imagen" src="https://github.com/user-attachments/assets/9f2e36f7-9f1f-4562-8a2d-99d2511b5221" />

## Evidencias - MS Autorización

<img width="666" height="356" alt="imagen" src="https://github.com/user-attachments/assets/fc44b2ef-3adf-452b-ac31-32d1cb83f70e" />

## Evidencias - MS Búsquedas

<img width="781" height="500" alt="imagen" src="https://github.com/user-attachments/assets/93fe230c-8fcc-40d3-be20-6da4cdd62dd4" />
