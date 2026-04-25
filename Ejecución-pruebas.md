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

<img width="921" height="659" alt="imagen" src="https://github.com/user-attachments/assets/3c81f21d-960f-40b9-999e-e29b7d190e98" />

## Evidencias - MS Autorización

<img width="666" height="356" alt="imagen" src="https://github.com/user-attachments/assets/fc44b2ef-3adf-452b-ac31-32d1cb83f70e" />

## Evidencias - MS Búsquedas

<img width="781" height="500" alt="imagen" src="https://github.com/user-attachments/assets/93fe230c-8fcc-40d3-be20-6da4cdd62dd4" />

## Evidencias - MS Clientes

<img width="709" height="409" alt="imagen" src="https://github.com/user-attachments/assets/3cd9cc86-2959-4448-803f-37da30d4bd40" />

## Evidencias - MS Proveedores

<img width="628" height="340" alt="imagen" src="https://github.com/user-attachments/assets/eef9f74d-f55b-4401-91ad-cd1cf4f47476" />

## Evidencias - MS Transacciones

<img width="826" height="671" alt="imagen" src="https://github.com/user-attachments/assets/2fdeacfa-48d8-4b72-b37f-1fd959b61902" />

# Documentación de Pruebas End-to-End (E2E) con Cypress en Angular

## Introducción

Las pruebas End-to-End (E2E) son un tipo de pruebas que validan el comportamiento completo de una aplicación desde la perspectiva del usuario final. Estas pruebas simulan interacciones reales con la interfaz gráfica, verificando que todos los componentes del sistema funcionen correctamente de manera integrada.

En este proyecto, las pruebas E2E se implementan utilizando **Cypress** en una aplicación desarrollada con **Angular**, siguiendo el patrón de diseño **Page Object Model (POM)**. Este enfoque permite estructurar el código de pruebas de manera modular, mantenible y escalable.

---

## Objetivos de las Pruebas E2E

- Validar flujos completos de usuario (login, búsqueda, navegación, etc.).
- Detectar errores de integración entre frontend y backend.
- Garantizar la correcta interacción entre componentes UI.
- Asegurar la calidad del sistema desde la perspectiva del usuario.

---

## Herramienta Utilizada: Cypress

**Cypress** es un framework moderno para pruebas E2E que permite:

- Ejecución rápida en navegador real.
- Interacción directa con el DOM.
- Debugging sencillo.
- Automatización de flujos complejos.

### Características relevantes:

- Esperas automáticas (`auto-waiting`)
- Simulación de eventos del usuario
- Acceso a elementos mediante selectores
- Manejo de asincronía sin promesas explícitas

---

## Patrón de Diseño: Page Object Model (POM)

El patrón **Page Object Model** consiste en abstraer la lógica de interacción con la interfaz en clases independientes llamadas *Page Objects*.

### Ventajas:

- Reutilización de código
- Separación de responsabilidades
- Mantenimiento simplificado
- Mayor legibilidad de las pruebas

---

## Estructura del Proyecto

```bash
cypress/
│
├── e2e/
│   └── login.cy.ts
│
├── pages/
│   ├── login.ts
│   ├── toastr.ts
│   └── search-bar.ts
│
├── utils/
│   └── helper.ts
```

## Ejecución de pruebas

<img width="435" height="233" alt="imagen" src="https://github.com/user-attachments/assets/4c1a9037-3362-4b7c-b0fe-f8c0a2c97809" />


<img width="426" height="203" alt="imagen" src="https://github.com/user-attachments/assets/293caef7-72d4-4c6d-8c21-e9173f5e711d" />

<img width="434" height="362" alt="imagen" src="https://github.com/user-attachments/assets/18ec6720-2050-47d1-8aab-093438b94444" />

<img width="460" height="361" alt="imagen" src="https://github.com/user-attachments/assets/d6af0053-0120-41f9-8c33-ef2f3e3c1bec" />

<img width="444" height="366" alt="imagen" src="https://github.com/user-attachments/assets/60848c2a-3b24-44a3-baf4-aa0ff1a0d178" />
