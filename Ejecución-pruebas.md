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

- Archivos de prueba ejecutados: 23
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

<img width="839" height="512" alt="imagen" src="https://github.com/user-attachments/assets/9961e86d-f788-4ab3-ad9e-78cc72f5f5fc" />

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

<img width="707" height="585" alt="imagen" src="https://github.com/user-attachments/assets/262ab622-6920-468b-aabc-b25b16ebdb61" />

## Evidencias - MS Comentarios

<img width="649" height="258" alt="imagen" src="https://github.com/user-attachments/assets/84a60f54-c01b-4074-bbf3-fdc7b53a3662" />

## Evidencias - MS Reservas

<img width="878" height="651" alt="imagen" src="https://github.com/user-attachments/assets/2e0d7737-703b-495d-8ea5-4889e446d8d6" />

## Evidencias - MS Autorización

<img width="658" height="316" alt="imagen" src="https://github.com/user-attachments/assets/4d81779b-c15c-4b97-818c-cc67fa3f8e3c" />

## Evidencias - MS Búsquedas

<img width="776" height="488" alt="imagen" src="https://github.com/user-attachments/assets/34cbfb7b-3a69-48ce-b80c-7d31803606db" />

## Evidencias - MS Clientes

<img width="767" height="460" alt="imagen" src="https://github.com/user-attachments/assets/6c961295-2eba-4d0a-98dd-5dc324b8f45c" />

## Evidencias - MS Proveedores
<img width="671" height="342" alt="imagen" src="https://github.com/user-attachments/assets/40215587-a515-42ed-96f7-7707fd323701" />

## Evidencias - MS Transacciones

<img width="773" height="734" alt="imagen" src="https://github.com/user-attachments/assets/b9d26829-06da-4ad0-815a-d03257c39d10" />

## Evidencias - MS Tarifas

<img width="706" height="323" alt="imagen" src="https://github.com/user-attachments/assets/17250e21-4d48-4c4b-948e-b131af3c4ca3" />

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

<img width="499" height="488" alt="imagen" src="https://github.com/user-attachments/assets/af7da41f-a2db-44af-b67a-b1bdb4f2dabf" />

<img width="478" height="517" alt="imagen" src="https://github.com/user-attachments/assets/03900560-641e-4593-acb6-4207d35456ba" />

<img width="442" height="305" alt="imagen" src="https://github.com/user-attachments/assets/01323ec2-b469-4176-b83e-e7de087e6eae" />


## Documentación de Pruebas Aplicación Móvil

### Introducción

Este documento describe la estrategia de pruebas implementada en la aplicación móvil TravelHub, así como su integración dentro del ciclo de desarrollo. El objetivo de estas pruebas es garantizar la calidad del código, validar el comportamiento de los componentes y servicios, y prevenir errores antes del despliegue a producción.

Las pruebas se dividen en dos categorías principales:
- **Pruebas Unitarias**: Validan la lógica de negocio en ViewModels y servicios
- **Pruebas End-to-End (E2E)**: Validan flujos completos de usuario en Android

### Herramientas y Tecnologías

#### Pruebas Unitarias
- **Framework**: xUnit (.NET)
- **Mocking**: Moq para aislar dependencias
- **Ejecución**: Dotnet CLI

Las pruebas unitarias se ejecutan de manera automatizada en el entorno de desarrollo y pueden integrarse fácilmente en pipelines de CI/CD.

#### Pruebas E2E
- **Framework**: Appium + xUnit
- **Patrón de Diseño**: Page Object Model (POM)
- **Plataforma**: Android
- **Servidor Appium**: Requerido en `http://localhost:4723`

El patrón Page Object Model permite abstraer la lógica de interacción con la interfaz en objetos de página independientes, mejorando la reutilización de código y mantenimiento.

---

### Ejecución de Pruebas Unitarias

#### Comando de Ejecución

Para ejecutar todas las pruebas unitarias desde la raíz del proyecto:

```powershell
# Desde TravelHub/ (raíz del proyecto)
dotnet test TravelHub.Tests\TravelHub.Tests.csproj
```

#### Cobertura

Las pruebas unitarias validan los siguientes componentes críticos:

- **ViewModels**: SearchViewModel, BookingViewModel, AuthViewModel, SettingsViewModel
- **Servicios de Negocio**: BookingService, AuthService, LocalizationService, MockDataService
- **Validaciones**: Transformación de datos, mapeo de DTOs, conversión de monedas

#### Estado Actual

Las pruebas unitarias cuentan con una cobertura integral que valida la lógica de negocio principal, permitiendo detectar errores en la capa de aplicación de manera temprana.

---

#### Evidencia de Ejecución de pruebas

<img width="1920" height="1080" alt="Captura de pantalla 2026-05-10 184424" src="https://github.com/user-attachments/assets/68a97e6f-9f82-4dc7-8a0c-0ebc9eee6074" />


### Ejecución de Pruebas End-to-End (E2E)

#### Introducción a Pruebas E2E

Las pruebas End-to-End validan el comportamiento completo de la aplicación desde la perspectiva del usuario final. Simulan interacciones reales con la interfaz gráfica, verificando que todos los componentes funcionen correctamente de manera integrada.

El objetivo de estas pruebas es:
- Validar flujos completos de usuario (búsqueda, reserva, configuración)
- Detectar errores de integración entre componentes UI
- Garantizar la correcta interacción con controles y navegación
- Asegurar la calidad desde la perspectiva del usuario final

#### Requisitos Previos

Para ejecutar las pruebas E2E, asegúrese de contar con:

- **Android SDK** configurado y disponible en el PATH
- **Emulador de Android** ejecutándose (API 30 o superior) o dispositivo Android conectado
- **Appium Server** ejecutándose en `http://localhost:4723`
- **.NET 10 SDK** instalado

#### Comando de Ejecución

```powershell
# Desde TravelHub/ (raíz del proyecto)
# Ejecutar todas las pruebas E2E
dotnet test TravelHub.E2E

# Ejecutar una suite de pruebas específica
dotnet test TravelHub.E2E --filter "FullyQualifiedName~SettingsTests"

# Ejecutar una prueba individual
dotnet test TravelHub.E2E --filter "FullyQualifiedName~SettingsTests.SettingsPage_DisplaysAllControls"
```

#### Cobertura de Pruebas E2E

Las pruebas E2E se organizan en cuatro suites funcionales:

| Suite | Cantidad | Estado | Funcionalidades |
|-------|----------|--------|-----------------|
| **SettingsTests** | 5 | Funcional | Modo oscuro, tamaño de texto, daltonismo, restaurar predeterminados |
| **SearchFlowTests** | 4 | Funcional | Búsqueda con parámetros, resultados, selección de propiedad |
| **BookingFlowTests** | 3 | Funcional | Flujo de reserva, resumen, confirmación |
| **AuthFlowTests** | 5 | Fucional | Login, registro, validación de credenciales, navegación |
| **TOTAL** | **17** | - | - |

#### Estado Actual de Ejecución

- **Pruebas Diseñadas**: 17
- **Pruebas Funcionales**: 5 (SettingsTests)
- **Pruebas en Desarrollo**: 12 (AuthFlow, SearchFlow, BookingFlow) 

Las pruebas de SettingsTests están completamente operativas y se ejecutan exitosamente, validando la accesibilidad y configuración de la aplicación.

#### Estrategia Incremental de Ejecución

Se implementa una estrategia incremental para garantizar la estabilidad y calidad:

1. **Una Suite Activa**: Solo una suite de pruebas se ejecuta en cada momento
2. **Validación Completa**: Se requiere que todas las pruebas de la suite pasen antes de activar la siguiente
3. **Control mediante Skip**: Utiliza atributos `[Fact(Skip="...")]` de xUnit para desactivar suites no preparadas
4. **Progresión Ordenada**: SettingsTests → SearchFlowTests → BookingFlowTests → AuthFlowTests

#### Estructura del Proyecto E2E

```
TravelHub.E2E/
├── Tests/
│   ├── AuthFlowTests.cs
│   ├── SearchFlowTests.cs
│   ├── BookingFlowTests.cs
│   └── SettingsTests.cs
├── Pages/
│   ├── BasePage.cs          # Clase base con métodos comunes
│   ├── LoginPage.cs
│   ├── AccountPage.cs
│   ├── SettingsPage.cs
│   ├── SearchResultsPage.cs
│   └── PropertyDetailPage.cs
├── Drivers/
│   └── AndroidDriverFactory.cs  # Gestión de driver Appium
├── Utilities/
│   ├── AppiumFixture.cs
│   └── TestDataFactory.cs
└── appsettings.json
```

#### Patrones Implementados

- **Page Object Model**: Separación de lógica de interacción en objetos de página
- **Base Page**: Métodos comunes reutilizables (WaitForPageLoad, EnterText, TapElement)
- **Test Fixture**: Inicialización y limpieza del driver Appium por prueba
- **Aislamiento de Datos**: TestDataFactory proporciona datos consistentes

#### Buenas Prácticas Implementadas

- Separación de pruebas por flujo funcional
- Uso de AutomationIds para identificación confiable de controles
- Manejo explícito de esperas y asincronía
- Captura de pantalla y PageSource en caso de fallos
- Ejecución secuencial e independiente de suites
- Logs en consola para trazabilidad de ejecución
- Aislamiento y reproducibilidad de cada prueba

#### Evidencia de Ejecución de pruebas

<img width="1920" height="1080" alt="Captura de pantalla 2026-05-10 184432" src="https://github.com/user-attachments/assets/b10bfad9-0074-4081-9481-b72b5162e94f" />

---

## Documentación Técnica - Flow Monkey Testing con Playwright

## Descripción General

Este script implementa un sistema automatizado de pruebas end-to-end (E2E) sobre una aplicación web Angular utilizando Playwright y Chromium.

El objetivo principal es simular el comportamiento de usuarios reales ejecutando flujos funcionales repetitivos y aleatorios durante un periodo determinado de tiempo, permitiendo detectar:

- Errores JavaScript
- Problemas de renderizado
- Fallos de formularios
- Problemas de navegación SPA
- Errores de integración frontend/backend
- Race conditions
- Fallos en componentes dinámicos
- Problemas de autocomplete y dependencias entre inputs

---

## Tecnologías utilizadas

- Node.js
- Playwright
- Chromium
- JavaScript

---

## Objetivos del Script

El script automatiza pruebas funcionales sobre la aplicación Angular ejecutando los siguientes flujos:

1. Flujo de búsqueda
2. Flujo de inicio de sesión
3. Flujo de registro de usuario
4. Flujo vista detalle propiedad
5. Flujo en filtros de reservas en page de hoteles
6. Flujo de creación y edición de tarifas
7. Flujo de vista de ingresos de los hoteles

Además:

- Genera screenshots automáticamente
- Captura errores JavaScript
- Captura errores de consola
- Genera reportes JSON y HTML
- Ejecuta iteraciones durante un tiempo configurable

---

## Configuración General

```js
const CONFIG = {
  HEADLESS: false,
  WAIT: 1200,
  SCREENSHOTS: true,
  TEST_DURATION_MINUTES: 20
};
```

## Parámetros

### HEADLESS

Define si Chromium se ejecuta visualmente o en segundo plano.

| Valor | Comportamiento |
|---|---|
| true | Navegador oculto |
| false | Navegador visible |

---

### WAIT

Tiempo de espera entre acciones automatizadas.

Unidad: milisegundos.

Ejemplo:

```js
WAIT: 1200
```

Significa:

- Espera 1.2 segundos después de ciertas interacciones
- Permite a Angular renderizar componentes y finalizar requests

---

### SCREENSHOTS

Activa o desactiva la captura automática de pantallas.

---

### TEST_DURATION_MINUTES

Duración total del test.

Ejemplo:

```js
TEST_DURATION_MINUTES: 20
```

El sistema ejecutará flujos continuamente durante 2 minutos.

---

## Ejecución Iterativa

El sistema ejecuta múltiples iteraciones:

```js
while (
  Date.now() - startTime <
  TEST_DURATION_MS
)
```

Durante el tiempo configurado:

- repite flujos
- genera variabilidad
- incrementa cobertura

---

# Reportes Generados

## Reporte JSON

Archivo:

```txt
flow-report.json
```

Contiene:

- flujos ejecutados
- timestamps
- errores
- screenshots
- iteraciones

---

## Reporte HTML

Archivo:

```txt
flow-report_final.html
```

Incluye:

- resumen visual
- errores
- screenshots
- métricas de ejecución

---

# Screenshots

Ubicación:

```txt
/screenshots
```

Capturas generadas:

- Home
- Login
- Registro
- Búsqueda
- Resultados

---

# Ejecución del Script

## Instalación

```bash
npm install -D playwright
npx playwright install
```

---

## Ejecución

```bash
node flow-monkey.js
```

---

## Evidencias de ejecución

[flow-report_final.html](https://github.com/user-attachments/files/27859658/flow-report_final.html)

## Resultado General

La aplicación presentó un comportamiento estable durante la automatización y soportó correctamente la navegación y ejecución de flujos funcionales. Los errores encontrados no bloquearon la operación del sistema, pero representan oportunidades de mejora en el manejo de estados y autenticación.