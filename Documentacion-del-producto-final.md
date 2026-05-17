# Documentación del producto final

## Documentación técnica del producto

## Tabla de Contenidos

1. [Resumen Ejecutivo Técnico](#1-resumen-ejecutivo-técnico)
2. [Contexto y Alcance del Sistema](#2-contexto-y-alcance-del-sistema)
3. [Arquitectura de Alto Nivel](#3-arquitectura-de-alto-nivel)
4. [Frontend Web (Angular)](#4-frontend-web-angular)
5. [App Móvil (.NET MAUI)](#5-app-móvil-net-maui)
6. [Backend — Gateway](#6-backend--gateway)
7. [Backend — Microservicios](#7-backend--microservicios)
8. [Flujos Asíncronos (SQS + Workers)](#8-flujos-asíncronos-sqs--workers)
9. [Datos e Integraciones](#9-datos-e-integraciones)
10. [Infraestructura y Despliegue](#10-infraestructura-y-despliegue)
11. [Seguridad y Control de Acceso](#11-seguridad-y-control-de-acceso)
12. [Calidad de Software](#12-calidad-de-software)
13. [Operación y Soporte](#13-operación-y-soporte)
14. [Anexos](#14-anexos)

---

## 1. Resumen Ejecutivo Técnico

**TravelHub** es una plataforma de reserva de hospedajes en Latinoamérica compuesta por tres superficies de usuario (web Angular, app móvil .NET MAUI, y APIs REST) respaldadas por una arquitectura de microservicios Python con orquestación en Kubernetes.

| Componente | Tecnología | Propósito |
|---|---|---|
| Frontend Web | Angular 21, Bootstrap 5, i18n | Interfaz web para viajeros y proveedores |
| App Móvil | .NET MAUI 10, MVVM, C# 12 | Experiencia móvil nativa (Android/iOS) |
| Gateway | Flask (Python) | Proxy inverso, autenticación JWT, swagger |
| Microservicios (9) | Flask, SQLAlchemy, PostgreSQL | Lógica de negocio desacoplada |
| Workers (2) | Flask + SQS listeners | Procesamiento asíncrono de pagos y reservas |
| Lambdas (2) | AWS Lambda (Python) | Email y webhook de pagos |
| Infraestructura | AWS EKS, RDS, ElastiCache, SQS, ECR | Despliegue cloud nativo |

---

## 2. Contexto y Alcance del Sistema

### Problema que resuelve
TravelHub conecta viajeros con proveedores de hospedaje en 6 países de Latinoamérica (Argentina, Chile, Colombia, Ecuador, México, Perú), permitiendo buscar, reservar, pagar y gestionar estancias desde una plataforma unificada.

### Usuarios target
- **Viajeros (TRAVELER)**: Buscan alojamiento, reservan, pagan, hacen check-in QR
- **Proveedores (ACCOMODATION/MANAGER)**: Gestionan hospedajes, tarifas, descuentos y reservas
- **Administradores (ADMIN)**: Administración del sistema

### Funcionalidades core
1. Búsqueda de hospedajes por ciudad, fechas, capacidad y moneda
2. Visualización de detalle de propiedad (imágenes, amenities, reseñas, mapa)
3. Reserva con hold temporal (15 min) y cálculo de tarifas
4. Pago integrado con proveedor externo
5. Check-in mediante código QR
6. Gestión de tarifas y descuentos por temporada
7. Facturación y reportes
8. Notificaciones push (OneSignal) y email
9. Autenticación JWT con roles
10. Internacionalización (español e inglés)

---

## 3. Arquitectura de Alto Nivel

```
                    ┌──────────────┐
                    │   Internet   │
                    └──────┬───────┘
                           │
              ┌────────────┴────────────┐
              │      CloudFront CDN     │
              └────────────┬────────────┘
                           │
              ┌────────────┴────────────┐
              │   Angular SPA (Web)     │
              │   .NET MAUI (Móvil)     │
              └────────────┬────────────┘
                           │
              ┌────────────┴────────────┐
              │     Ingress NGINX       │
              │    (EKS - Kubernetes)   │
              └────────────┬────────────┘
                           │
              ┌────────────┴────────────┐
              │  Gateway (Flask :3010)  │
              │  Proxy + Auth JWT       │
              └──┬──┬──┬──┬──┬──┬──┬───┘
                 │  │  │  │  │  │  │
    ┌────────────┘  │  │  │  │  │  └──────────────┐
    │               │  │  │  │  │                  │
┌───┴──────┐  ┌────┴──┴──┴──┴──┴──────┐   ┌──────┴────────┐
│Frontend  │  │   Microservicios       │   │  Servicios    │
│ Angular  │  │   (Flask - EKS)        │   │  Externos     │
│ SPA      │  │                        │   │               │
└──────────┘  │ inventario :3000       │   │ OneSignal     │
              │ busquedas  :3002       │   │ Proveedor     │
              │ reserva    :3001       │   │  de Pago      │
              │ auth       :3004       │   │ CountryState  │
              │ comentarios:3003       │   │  City API     │
              │ transacciones:3005     │   └───────────────┘
              │ proveedores:3006       │
              │ clientes   :3007       │
              │ tarifas    :3008       │
              └───────┬────────────────┘
                      │
         ┌────────────┴───────────────────┐
         │         Infraestructura         │
         │  ┌─────┐ ┌──────┐ ┌─────────┐  │
         │  │ RDS │ │Redis│ │  SQS    │  │
         │  │(PG) │ │Cache│ │Colas    │  │
         │  └─────┘ └──────┘ └────┬────┘  │
         │                        │       │
         │              ┌─────────┴────┐  │
         │              │  Lambdas     │  │
         │              │ (email,      │  │
         │              │  webhook)    │  │
         │              └──────────────┘  │
         └────────────────────────────────┘
```

### Patrones arquitectónicos
| Patrón | Implementación |
|---|---|
| **API Gateway** | Gateway (Flask) proxy a todos los microservicios |
| **BFF (Backend For Frontend)** | busquedas_app orquesta búsquedas con datos de inventario + tarifas + disponibilidad |
| **SAGA / Event-Driven** | SQS + Workers para flujo de pagos y reservas |
| **Proxy Inverso** | Ingress NGINX con 9 rutas hacia los servicios |
| **Cache Aside** | Redis en busquedas_app (TTL 120s) |
| **Hold Pattern** | Redis en reserva_app para holds temporales (15 min) |

### Flujo End-to-End: Búsqueda → Reserva → Pago → Notificación

```
1. Usuario busca hospedaje
   → Angular/Maui → GET /api/v1/busquedas/search
   → busquedas_app consulta inventario + tarifas + disponibilidad
   → Responde con resultados cacheados en Redis

2. Usuario selecciona propiedad y habitación
   → Angular/Maui → GET /api/v1/inventarios/hospedajes/{id}/{currency}

3. Usuario inicia reserva (hold 15 min)
   → POST /api/v1/reservas/hold → reserva_app → Redis hold

4. Usuario confirma reserva
   → POST /api/v1/reservas/crear → reserva_app → PostgreSQL

5. Usuario paga
   → POST /api/v1/Transactions/payments → transaccionesapp
   → Crea sesión en proveedor externo de pago
   → Proveedor redirige/webhook → webhook_pagos (Lambda)
   → Lambda envía a SQS → transaccionesapp Worker procesa
   → Worker envía a SQS_RESERVAS → reserva_app Worker
   → Worker cambia estado, envía OneSignal push + SQS_MAIL
   → email Lambda lee SQS_MAIL y envía correo

6. Usuario hace check-in
   → GET /api/v1/reservas/completar/{id} (con código QR)
```

---

## 4. Frontend Web (Angular)

### 4.1. Stack tecnológico

| Dependencia | Versión | Propósito |
|---|---|---|
| @angular/core | ^21.2.12 | Framework |
| @angular/router | ^21.2.12 | Routing con lazy loading |
| @angular/forms | ^21.2.12 | Formularios reactivos |
| @auth0/angular-jwt | ^5.2.0 | Helper JWT |
| bootstrap | ^5.3.8 | Framework CSS |
| ngx-toastr | ^20.0.5 | Notificaciones toast |
| angularx-qrcode | ^21.0.5 | Generación de QR |
| chart.js | ^4.5.1 | Gráficos de facturación |
| @angular/localize | ^21.2.13 | i18n / localización |
| vitest | ^4.0.8 | Testing unitario |
| cypress | 15.13.1 | Testing E2E |

### 4.2. Estructura de módulos

```
src/app/
├── app.module.ts                          # Módulo raíz
├── app-routing.module.ts                  # Routing principal
│
├── auth/                                  # Módulo de autenticación (lazy)
│   ├── auth.module.ts
│   ├── auth-routing.module.ts
│   ├── auth.service.ts                    # login, registro, logout
│   ├── auth.ts / user.ts                  # Modelos
│   ├── LoginPage/                         # LoginComponent
│   └── CreatePage/                        # CreateComponent (standalone)
│
├── navbar/                                # Barra de navegación
├── searchbar/                             # Barra de búsqueda
├── footer/                                # Pie de página
├── utilities/                             # Role enum, AddressForm
├── reservas/                              # Servicio de reservas
│
├── PrincipalPage/                         # Página principal
├── ResultsPage/                           # Resultados de búsqueda
├── PropertyDetailPage/                    # Detalle de propiedad
│   ├── PropertyDetail/                    # Componente principal
│   ├── PropertyAmenities/                 # Amenidades
│   ├── PropertyAvailability/              # Disponibilidad
│   ├── PropertyImages/                    # Galería
│   ├── PropertyInfo/                      # Información
│   ├── PropertyMap/                       # Mapa
│   ├── PropertyReviews/                   # Reseñas
│   └── PropertyRooms/                     # Habitaciones
│
├── BookingHotelPage/                      # Gestión de reservas (proveedor)
├── PaymentPage/                           # Pago
│   ├── Payment/                           # Componente principal (standalone)
│   ├── PaymentMethod/                     # Método de pago
│   ├── PaymentRate/                       # Tarifa
│   └── PaymentReservationSummary/         # Resumen
│
├── CheckInPage/                           # Check-in con QR
├── ReservationsPage/                      # Reservas del viajero
├── ProviderPage/                          # Registro de proveedor
├── TravelerPage/                          # Registro de viajero
├── TarifasPage/                           # Gestión de tarifas
├── billingPage/                           # Facturación
└── HelpPage/                              # Ayuda
```

### 4.3. Mapa de rutas

| Ruta | Componente | Tipo | Auth |
|---|---|---|---|
| `/` | `PrincipalPageComponent` | Directa | No |
| `/auth` | `AuthModule` | Lazy module | No |
| `/auth/login` | `LoginPageComponent` | (en AuthModule) | No |
| `/auth/create` | `CreatePageComponent` | Standalone lazy | No |
| `/results` | `ResultsPageComponent` | Directa | No |
| `/property` | `PropertyDetailComponent` | Directa | No |
| `/booking` | `BookingHotelPageComponent` | Directa | No |
| `/reservations` | `ReservationsPageComponent` | Directa | No |
| `/billing` | `BillingPageComponent` | Directa | No |
| `/help` | `HelpPageComponent` | Directa | No |
| `/payment` | `PaymentComponent` | Standalone lazy | No |
| `/tarifas` | `TarifasPageComponent` | Standalone lazy | No |
| `/tarifas/new` | `TarifaCreateComponent` | Standalone lazy | No |
| `/tarifas/edit/:id` | `TarifaCreateComponent` | Standalone lazy | No |
| `/provider/new` | `ProviderFormComponent` | Standalone lazy | No |
| `/traveler/new` | `TravelerFormComponent` | Standalone lazy | No |
| `/check-in/:id` | `CheckInPageComponent` | Directa | No |

> Nota: No hay Guards de ruta (`CanActivate`). La autenticación se verifica en los servicios mediante `sessionStorage`.

### 4.4. Autenticación JWT

- **Login**: `POST /api/v1/auth/login` → recibe token JWT
- **Almacenamiento**: `sessionStorage` (claves: `token`, `idUsuario`, `role`)
- **Roles**: `ACCOMODATION`, `ADMIN`, `TRAVELER`, `MANAGER`
- **Configuración JWT**: `allowedDomains: ['127.0.0.1:5000']`
- **No hay HttpInterceptor**: cada servicio adjunta `Authorization: Bearer {token}` manualmente

### 4.5. Internacionalización (i18n)

- **Idioma fuente**: Español (`es`)
- **Traducción**: Inglés (`en`)
- **Formato**: Archivos XLF (`src/locale/messages.xlf`, `messages.en.xlf`)
- **Helper**: `locale-helper.ts` con detección por `pathname` o `localStorage`
- **Build multi-idioma**: `build:all` con `@angular/localize`
- **Scripts**: `translate.ps1` (PowerShell) y `merge-xlf.py` (Python)

### 4.6. Servicios y endpoints consumidos

| Servicio | Endpoints que consume |
|---|---|
| AuthService | `POST /api/v1/auth/login`, `POST /api/v1/auth/users` |
| CountryService | `GET /api/v1/inventarios/countries` |
| SearchBarService | `GET /api/v1/busquedas/search`, `GET /api/v1/inventarios/countries/{code}/popular-cities` |
| PrincipalPageService | `GET /api/v1/inventarios/countries/{code}/popular-accommodations` |
| PropertyDetailService | `GET /api/v1/inventarios/hospedajes/{id}/{currency}`, `GET /tarifas/publicas` |
| PropertyReviewsService | `GET /api/v1/reviews/hospedajes/{id}` |
| BookingHotelPageService | `GET /api/v1/inventarios/hotel`, habitaciones, CRUD reservas, usuarios |
| ReservasService | `POST /api/v1/reservas/hold`, `crear`, `tarifa` |
| ReservationsPageService | `GET /api/v1/reservas/usuario/{id}`, revocar, hoteles |
| PaymentService | `POST /api/v1/Transactions/payments`, `GET /payments/reserva/{id}` |
| BillingPageService | `GET /api/v1/Transactions/payments/property/{hotelId}` |
| TarifasService | CRUD `/api/v1/tarifas`, `/descuentos` |
| ProviderService | `POST /api/v1/Managers`, `GET /providers/{userId}` |
| TravelerService | `POST /api/v1/Travelers`, `GET /Users/{userId}` |
| ProviderLocationService | `https://api.countrystatecity.in/v1/...` (externa) |

### 4.7. Variables de entorno

```
Producción: https://dpyrs6tuvj15e.cloudfront.net
Desarrollo: localhost:3000-3008 por servicio
```

| Clave | Producción | Desarrollo |
|---|---|---|
| `inventariosUrl` | CloudFront | localhost:3000 |
| `reservasUrl` | CloudFront | localhost:3001 |
| `searchUrl` | CloudFront | localhost:3002 |
| `comentariosUrl` | CloudFront | localhost:3003 |
| `authUrl` | CloudFront | localhost:3004 |
| `trasacciones` | CloudFront | localhost:3005 |
| `proveedores` | CloudFront | localhost:3006 |
| `clientes` | CloudFront | localhost:3007 |
| `apiUrl` | CloudFront | localhost:3008 |

### 4.8. Testing

- **Unit tests - fronend**: 25 archivos `*.spec.ts` con vitest + jsdom (componentes y servicios). 62 tests unitarios.
- **Unit tests - backend**: Test unitarios con pytest donde hay 226 pruebas unitarias implementadas.
- **E2E**: 42 test E2E Cypress con Page Object pattern
- **Cobertura de E2E**: login, búsqueda, filtros de búsqueda, detalle de propiedad, reserva, pago, reservas de viajero, reservas de manager, creación de cuenta, tarifas, facturación.
- Monkey scripts para validar comportamiento de apps con eventos.

---

## 5. App Móvil (.NET MAUI)

### 5.1. Stack tecnológico

| Componente | Versión | Propósito |
|---|---|---|
| .NET MAUI | 10 | Framework multiplataforma |
| C# | 12 | Lenguaje con nullable enabled |
| CommunityToolkit.Maui | 14.1.0 | Toolkit comunitario |
| Newtonsoft.Json | 13.0.4 | Serialización JSON |
| sqlite-net-pcl | 1.9.172 | Base de datos local SQLite |
| OneSignalSDK.DotNet | 6.1.2 | Notificaciones push |
| QRCoder | 1.8.0 | Generación de QR |
| ZXing.Net.Maui.Controls | 0.7.4 | Escaneo de QR |
| xUnit + Moq | — | Testing unitario |

### 5.2. Arquitectura MVVM

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Views      │────▶│  ViewModels  │────▶│   Models    |
│ (16 páginas) │     │  (17 clases) │     │  (12 ent.)   │
└──────────────┘     └──────┬───────┘     └──────────────┘
                            │
                    ┌───────┴────────────────┐
                    │     Services (20)       │
                    │  ┌───────────────────┐  │
                    │  │ BackEndService    │  │
                    │  │ (HttpClient)      │  │
                    │  ├───────────────────┤  │
                    │  │ AuthService       │  │
                    │  │ BookingService    │  │
                    │  │ AccommodationSrch │  │
                    │  │ PropertyDetailSvc │  │
                    │  │ LocalizationSvc   │  │
                    │  │ UserSessionSvc    │  │
                    │  └───────────────────┘  │
                    └─────────────────────────┘
```

### 5.3. Pantallas y navegación

**TabBar principal (4 tabs)**:
| Tab | Ruta | Descripción |
|---|---|---|
| Buscar | `home` → `HomePage` | Inicio con búsqueda |
| Reservas | `bookings` → `ActiveBookingsPage` | Reservas activas |
| Mi Cuenta | `account` → `AccountPage` | Perfil del usuario |
| Configuración | `settings` → `SettingsPage` | Ajustes de accesibilidad e idioma |

**Rutas stack (12)**:
| Ruta | Descripción |
|---|---|
| `BookingDetailsPage` | Detalle de reserva |
| `BookingSummaryPage` | Resumen pre-confirmación |
| `SearchResultsPage` | Resultados de búsqueda |
| `PropertyDetailPage` | Detalle de propiedad |
| `RoomSelectionPage` | Selección de habitaciones |
| `TravelerDataPage` | Datos del viajero |
| `BookingConfirmedPage` | Confirmación de reserva |
| `AccountLoginPage` | Inicio de sesión |
| `CountryPage` | Selección de país |
| `AccountRegisterPage` | Registro de cuenta |
| `PaymentPage` | Procesamiento de pago |
| `QrScannerPage` | Escaneo QR (check-in) |
| `CurrencyPage` | Selección de moneda |

### 5.4. Autenticación

- Login: POST a `api/v1/auth/login` → almacena token en `Preferences`
- Sesión persistente entre reinicios de app
- Validación de expiración JWT mediante decodificación Base64Url
- OneSignal Login/Logout por userId para notificaciones segmentadas
- Evento `OnUnauthorizedResponse` en HTTP 401 → cierra sesión automáticamente

### 5.5. Accesibilidad

- **Modo Daltonismo**: soporte para protanopia, deuteranopia, tritanopia
- **Ajuste de texto**: 1.0x, 1.25x, 1.5x, 2.0x
- **Modo Oscuro**: paleta alternativa (`ColorsDark.xaml`)
- **Internacionalización**: `LocalizationService` + `TranslateExtension`

### 5.6. URL del backend

- Default: `https://dpyrs6tuvj15e.cloudfront.net`
- Obtención dinámica vía `https://www.travelhub.mediomasivo.com/api/config`
- Persistencia en `Preferences` mediante `BackendUrlProvider`

---

## 6. Backend — Gateway

### 6.1. Descripción

El Gateway (`gatewayapp`, puerto **3010**) es un proxy inverso Flask que enruta todas las peticiones de los clientes hacia los microservicios correspondientes. También maneja autenticación JWT y health checks.

### 6.2. Rutas del Gateway

| Método | Ruta | Recurso | Descripción |
|---|---|---|---|
| GET | `/api/v1/Gateway/health` | `Health` | Health check del gateway |
| GET/POST/PUT/DELETE | `/api/v1/inventarios/<path:path>` | `InventarioProxy` | → inventario_app:3000 |
| GET/POST/PUT/DELETE | `/api/v1/busquedas/<path:path>` | `BusquedasProxy` | → busquedas_app:3002 |
| GET/POST/PUT/DELETE | `/api/v1/reservas/<path:path>` | `ReservaProxy` | → reserva_app:3001 |
| GET/POST/PUT/DELETE | `/api/v1/auth/<path:path>` | `AuthProxy` | → autenticadorapp:3004 |
| GET/POST/PUT/DELETE | `/api/v1/Travelers/<path:path>` | `ClientesProxy` | → clientesapp:3007 |
| GET/POST/PUT/DELETE | `/api/v1/reviews/<path:path>` | `ComentariosProxy` | → comentariosapp:3003 |
| GET/POST/PUT/DELETE | `/api/v1/Transactions/<path:path>` | `TransaccionesProxy` | → transaccionesapp:3005 |
| GET/POST/PUT/DELETE | `/api/v1/Managers/<path:path>` | `ProveedoresProxy` | → proveedoresapp:3006 |
| POST | `/api/v1/Gateway/start-services` | `StartAllServices` | Inicia todos los microservicios |

### 6.3. Configuración clave

- `JWT_SECRET_KEY`: `o+jGoFFM5+EZULQUkXUkmxNU9eGSxU89GlCG9hbNSYI=`
- `JWT_ACCESS_TOKEN_EXPIRES`: 3600 segundos
- Swagger disponible en `/swagger/`

### 6.4. Archivos relevantes

```
gatewayapp/
├── main.py                              # Aplicación Flask
├── app/api/api.py                       # Proxies RESTful + StartAllServices
├── app/utils/token_helper.py            # Decoradores @token_required, @roles_required
├── app/data/list_apis.json              # URLs de todos los microservicios
├── requirements.txt
├── STARTUP_INSTRUCTIONS.md
└── Dockerfile
```

---

## 7. Backend — Microservicios

### 7.1. Inventario (`inventario_app` — puerto 3000)

**Responsabilidad**: Gestión de hospedajes, habitaciones, amenidades, imágenes y países.

**Modelos de datos**:
| Entidad | Tabla | Campos clave |
|---|---|---|
| HospedajeORM | `hospedajes` | id, providerId, nombre, país, ciudad, rating, reviews |
| HabitacionORM | `habitaciones` | id, propiedad_id (FK), código, categoría, precio |
| AmenidadORM | `amenidades` | id, name, icon |
| CountryORM | `countries` | id, name, code, CurrencyCode, CurrencySymbol |
| Hospedaje_ImagenORM | `hospedajes_imagenes` | id, hospedaje_id, url |

**Endpoints clave**:
| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/v1/inventarios/countries` | Lista de países |
| GET | `/api/v1/inventarios/countries/{code}/popular-cities` | Ciudades populares |
| GET | `/api/v1/inventarios/countries/{code}/popular-accommodations` | Top 5 hospedajes |
| GET | `/api/v1/inventarios/filtro` | Filtrar habitaciones |
| GET | `/api/v1/inventarios/hospedajes` | Lista/Crear hospedajes |
| GET | `/api/v1/inventarios/hospedajes/{id}/{currency}` | Hospedaje por ID con moneda |

**Datos semilla**: Archivos JSON para Argentina, Chile, Colombia, Ecuador, México, Perú.

---

### 7.2. Búsquedas (`busquedas_app` — puerto 3002)

**Responsabilidad**: Motor de búsqueda BFF que orquesta consultas a inventario + tarifas + disponibilidad.

**Endpoints**:
| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/v1/busquedas/search` | Búsqueda (ciudad, capacidad, fechas, moneda) |
| POST | `/api/v1/busquedas/seed` | Inicializar datos de prueba |

**Flujo de búsqueda**:
1. Consulta `inventario_app` por ciudad/capacidad
2. Consulta `reserva_app` para validar disponibilidad
3. Consulta `tarifasapp` para tarifas vigentes
4. Cachea resultados en **Redis** (TTL: 120s)

**Variables de entorno**: `INVENTARIOS_URL`, `RESERVAS_URL`, `REDIS_HOST`, `TARIFAS_URL`

---

### 7.3. Reservas (`reserva_app` — puerto 3001)

**Responsabilidad**: Gestión del ciclo de vida de reservas con hold temporal, confirmación, check-in y revocación.

**Modelo**:
| Entidad | Campos clave |
|---|---|
| ReservaORM (`reservas`) | id, public_id (unique), user_id, habitacion_id, check_in, check_out, estado (PENDIENTE/CONFIRMADA/COMPLETADA/REVOCADA), tarifa_id, precio_tarifa_aplicada, descuentos_aplicados (JSON) |

**Endpoints**:
| Método | Ruta | Auth | Descripción |
|---|---|---|---|
| POST | `/api/v1/reservas/disponibilidad` | No | Verificar disponibilidad |
| POST | `/api/v1/reservas/crear` | No | Crear reserva |
| POST | `/api/v1/reservas/hold` | No | Hold temporal (Redis, 15 min) |
| POST | `/api/v1/reservas/confirmar/{id}` | @token_required | Confirmar reserva |
| POST | `/api/v1/reservas/completar/{id}` | @token_required | Check-in |
| POST | `/api/v1/reservas/revocar/{id}` | No | Revocar + notificación OneSignal |
| GET | `/api/v1/reservas/usuario/{user_id}` | @token_required | Reservas por usuario |
| GET | `/api/v1/reservas/hotel` | @token_required | Reservas por hotel |
| GET | `/api/v1/reservas/{id}` | No | Reserva por ID |

**Worker SQS**: Escucha cola de reservas, cambia estados, envía notificaciones OneSignal y mensajes a cola de mail.

---

### 7.4. Autenticador (`autenticadorapp` — puerto 3004)

**Responsabilidad**: Registro, login y gestión de usuarios con JWT.

**Modelo**:
| Entidad | Campos clave |
|---|---|
| User (`users`) | id (UUID), username (unique), email (unique), password_hash, role (ACCOMODATION/TRAVELER/ADMIN/MANAGER), is_active, is_verified |

**Endpoints**:
| Método | Ruta | Auth | Descripción |
|---|---|---|---|
| POST | `/api/v1/auth/login` | No | Login → JWT |
| POST | `/api/v1/auth/users` | No | Crear usuario |
| GET/PUT/DELETE | `/api/v1/auth/users/{user_id}` | @token_required | CRUD usuario |

---

### 7.5. Transacciones (`transaccionesapp` — puerto 3005)

**Responsabilidad**: Procesamiento de pagos con integración a proveedor externo y gestión de proveedores de pago.

**Modelos**: `Payment`, `PaymentProvider`, `PaymentTransaction`

**Endpoints**:
| Método | Ruta | Descripción |
|---|---|---|
| POST | `/api/v1/Transactions/payments` | Crear pago (sesión con proveedor externo) |
| GET | `/api/v1/Transactions/payments/{id}` | Pago por ID |
| GET | `/api/v1/Transactions/payments/reserva/{reserva_id}` | Pagos por reserva |
| GET/POST | `/api/v1/Transactions/providers` | CRUD proveedores de pago |

**Integración externa**: `https://external-payment-provider.onrender.com/payment-sessions`

---

### 7.6. Tarifas (`tarifasapp` — puerto 3008)

**Responsabilidad**: Gestión de tarifas y descuentos por hospedaje, categoría de habitación y temporada.

**Modelos**:
| Entidad | Campos clave |
|---|---|
| Tarifa | id, hotel_id, identificador (unique), valor_base, moneda (COP/USD/PEN/MXN/CLP/ARS), categoria_habitacion, vigencia_inicio, vigencia_fin |
| Descuento | id, tarifa_id (FK), porcentaje, vigencia_inicio, vigencia_fin |

**Categorías de habitación**: SENCILLA, DOBLE, TRIPLE, SUITE, DELUXE, FAMILIAR

**Endpoints**:
| Método | Ruta | Auth | Descripción |
|---|---|---|---|
| GET/POST | `/api/v1/tarifas` | @token_required | Listar/Crear tarifas |
| GET | `/api/v1/tarifas/publicas` | No | Consulta pública por hotel_ids |
| GET/PUT/DELETE | `/api/v1/tarifas/{tarifa_id}` | @token_required | CRUD tarifa |
| GET/POST | `/api/v1/tarifas/descuentos` | @token_required | Listar/Crear descuentos |

---

### 7.7. Comentarios (`comentariosapp` — puerto 3003)

**Responsabilidad**: Reseñas y calificaciones de hospedajes.

**Modelo**: Review (id, hospedajeId, userId, userName, rating, comment)

**Endpoints**:
| Método | Ruta | Auth | Descripción |
|---|---|---|---|
| POST | `/api/v1/reviews` | @token_required | Crear review |
| GET/PUT/DELETE | `/api/v1/reviews/{id}` | @token_required | CRUD review |
| GET | `/api/v1/reviews/hospedajes/{id}` | No | Reviews por hospedaje |

---

### 7.8. Proveedores (`proveedoresapp` — puerto 3006)

**Responsabilidad**: Gestión de proveedores (empresas de hospedaje) y sus managers.

**Modelos**: Provider, Manager, ProviderDocument, ProviderAddress

**Endpoints**:
| Método | Ruta | Auth | Descripción |
|---|---|---|---|
| POST | `/api/v1/Managers` | No | Crear provider + manager + usuario asíncrono |
| GET/PUT/DELETE | `/api/v1/Managers/{id}` | @token_required | CRUD manager |
| GET | `/api/v1/Managers/providers/{userId}` | @token_required | Managers por provider |

**Async User Service**: Crea usuario en autenticadorapp vía HTTP POST con password temporal segura.

---

### 7.9. Clientes (`clientesapp` — puerto 3007)

**Responsabilidad**: Gestión de viajeros y su información personal.

**Modelos**: Traveler, TravelerDocument, TravelerAddress

**Endpoints**:
| Método | Ruta | Auth | Descripción |
|---|---|---|---|
| POST | `/api/v1/Travelers` | No | Crear Traveler + usuario asíncrono |
| GET/PUT/DELETE | `/api/v1/Travelers/{id}` | @token_required | CRUD Traveler |
| GET | `/api/v1/Travelers/users/{userId}` | @token_required | Traveler por userId |

---

### 7.10. Lambdas

| Lambda | Puerto | Handler | Trigger | Descripción |
|---|---|---|---|---|
| **email** | — | `app.entrypoint.main.handler` | SQS (SQS_MAIL) | Envía correos electrónicos |
| **webhook_pagos** | — | `app.entrypoint.main.handler` | HTTP (webhook) | Recibe callbacks de pago, envía a SQS |

---

## 8. Flujos Asíncronos (SQS + Workers)

### 8.1. Flujo completo de pago

```
Cliente → POST /api/v1/Transactions/payments
               ↓
         Crea sesión en proveedor externo de pago
               ↓
         Proveedor externo → callback HTTP
               ↓
         webhook_pagos (Lambda) → SQS_PAGOS
               ↓
         transaccionesapp Worker (lee SQS_PAGOS)
               ↓
         Procesa pago, actualiza estado en BD
               ↓
         Envía mensaje a SQS_RESERVAS
               ↓
         reserva_app Worker (lee SQS_RESERVAS)
               ↓
         Cambia estado de reserva (CONFIRMADA/COMPLETADA)
               ↓
         Envía notificación OneSignal push
               ↓
         Envía mensaje a SQS_MAIL
               ↓
         email Lambda (lee SQS_MAIL) → envía correo
```

### 8.2. Flujo de creación asíncrona de usuarios

```
POST /api/v1/Managers (proveedoresapp)
  → AsyncUserService.validate_user_creation_data()
  → AsyncUserService.create_user_in_auth_service()
  → HTTP POST a autenticadorapp:3004/api/v1/auth/users
  → Crea usuario con password temporal (secrets.token_urlsafe(16))
  → Crea Manager/Provider con userId devuelto
```

### 8.3. Colas SQS

| Cola | Descripción |
|---|---|
| `pagos_queue` | Mensajes de eventos de pago |
| `reservas_queue` | Mensajes de cambio de estado de reservas |
| `mail_queue` | Mensajes para envío de correos |

---

## 9. Datos e Integraciones

### 9.1. Bases de datos

| Componente | Motor | Propósito |
|---|---|---|
| Todos los microservicios | PostgreSQL (RDS) | Datos transaccionales |
| App Móvil | SQLite (local) | Caché offline de países y ciudades |
| Redis | ElastiCache | Caché de búsquedas (TTL 120s) y holds (TTL 900s) |

### 9.2. Integraciones externas

| Servicio | Propósito | Endpoint |
|---|---|---|
| **OneSignal** | Notificaciones push | API OneSignal |
| **Proveedor de Pago Externo** | Pasarela de pagos | `https://external-payment-provider.onrender.com/payment-sessions` |
| **CountryStateCity API** | Datos geográficos | `https://api.countrystatecity.in/v1/...` |
| **TravelHub Config** | Configuración dinámica de URL backend | `https://www.travelhub.mediomasivo.com/api/config` |

### 9.3. Variables de entorno del sistema

| Variable | Descripción |
|---|---|
| `DATABASE_URL` | Conexión PostgreSQL |
| `JWT_SECRET_KEY` | Clave secreta JWT |
| `REDIS_HOST` | Host de Redis (ElastiCache) |
| `INVENTARIOS_URL` | URL del servicio de inventario |
| `RESERVAS_URL` | URL del servicio de reservas |
| `TARIFAS_URL` | URL del servicio de tarifas |
| `AUTH_SERVICE_URL` | URL del servicio de autenticación |
| `SQS_PAGOS_URL` | Cola SQS de pagos |
| `SQS_RESERVAS_URL` | Cola SQS de reservas |
| `SQS_MAIL_URL` | Cola SQS de mail |
| `EXTERNAL_PAYMENT_SESSION_URL` | URL del proveedor externo de pagos |
| `PAYMENT_WEBHOOK_URL` | URL del webhook de pagos |
| `ONE_SIGNAL_APP_ID` | App ID de OneSignal |
| `ONE_SIGNAL_API_KEY` | API Key de OneSignal |
| `HOLD_TTL_SECONDS` | TTL para holds en Redis (default: 900) |

---

## 10. Infraestructura y Despliegue

### 10.1. AWS Infrastructure

| Servicio | Recurso | Configuración |
|---|---|---|
| **EKS** | Cluster Kubernetes | Orquestación de contenedores |
| **ECR** | Repositorios Docker | Imágenes de cada microservicio |
| **RDS** | PostgreSQL | Bases de datos por servicio |
| **ElastiCache** | Redis | Caché y holds |
| **SQS** | Colas (3) | Mensajería asíncrona |
| **Lambda** | Funciones (2) | email, webhook_pagos |
| **Secrets Manager** | Secretos | JWT, credenciales |
| **CloudFront** | CDN | Distribución del frontend |
| **VPC** | Red virtual | Aislamiento de red |

### 10.2. Terraform — Stacks

| Stack | Descripción |
|---|---|
| `ecr/` | Repositorios ECR para imágenes Docker |
| `rds/` | Base de datos RDS PostgreSQL |
| `eks/` | Cluster EKS Kubernetes |
| `elasticache/` | Redis ElastiCache |
| `sqs/` | Colas SQS (pagos, reservas) |
| `lambda/` | Funciones Lambda |
| `lambda-queue/` | Trigger SQS → Lambda |

### 10.3. Kubernetes

**Ingress NGINX** con 9 rutas:
```
/api/v1/reservas       → reservas-app-service
/api/v1/inventarios    → inventarios-app-service
/api/v1/busquedas      → busquedas-app-service
/api/v1/auth           → auth-app-service
/api/v1/reviews        → comentarios-app-service
/api/v1/Travelers      → clientes-app-service
/api/v1/Managers       → proveedores-app-service
/api/v1/Transactions   → transacciones-app-service
/api/v1/tarifas        → tarifas-app-service
```

Workers desplegados como deployments separados: `reservas-worker`, `transacciones-worker`.

### 10.4. Docker

Todos los microservicios Flask siguen el mismo patrón:
- Imagen base: `python:3.12-slim`
- Instalación: `build-essential` + `pip install -r requirements.txt`
- Servidor: `gunicorn` en puerto del servicio
- Lambdas: imagen base `public.ecr.aws/lambda/python:3.12`

### 10.5. CI/CD

**CodeBuild** — `buildspec_CI.yml` por microservicio (11 archivos):
1. `pip install -r requirements.txt`
2. `pytest tests/ -v`
3. Login ECR
4. Build + Push Docker image (tag: commit hash 7 chars)
5. Generar `imageDetail.json`

**CodeBuild CD** — `buildspec_CD.yml`:
1. Helm upgrade --install con chart del microservicio
2. kubectl apply -f k8s/gateway-ingress.yaml

**GitHub Actions** — `pr-develop-ci.yml`: ejecuta pruebas en PRs.

### 10.6. Makefile

```makefile
make ecr         # Crear repositorios ECR
make rds         # Aprovisionar RDS
make eks         # Crear cluster EKS
make elasticache # Aprovisionar Redis
make sqs         # Crear colas SQS
make lambda      # Crear funciones Lambda
make ingress     # Instalar NGINX Ingress Controller
make images      # ecr-login + docker-push-all
make deploy      # infra + images + ingress
make destroy     # Destruir toda la infraestructura
```

**Cuenta AWS**: `387050840675` | **Región**: `us-east-1` | **DB**: `proyectogrupo4:proyectogrupo4`

---

## 11. Seguridad y Control de Acceso

### 11.1. Autenticación JWT

- **Emisión**: autenticadorapp emite tokens JWT firmados con `JWT_SECRET_KEY`
- **Expiración**: 3600 segundos (1 hora)
- **Validación**: Gateway con decoradores `@token_required` y `@roles_required`
- **Almacenamiento cliente**: `sessionStorage` (web) / `Preferences` (móvil)

### 11.2. Roles de usuario

| Rol | Descripción |
|---|---|
| `TRAVELER` | Viajero que busca y reserva hospedajes |
| `ACCOMODATION` | Proveedor de hospedaje |
| `MANAGER` | Gestor de un proveedor |
| `ADMIN` | Administrador del sistema |

### 11.3. Control de acceso por endpoint

- Endpoints de consulta pública (búsqueda, detalle, reviews) no requieren autenticación
- Endpoints de modificación (crear/actualizar/eliminar) requieren `@token_required`
- Endpoints sensibles (confirmar/completar reservas, administración) requieren `@roles_required`
- Gateway valida el token en cada petición proxy

### 11.4. Seguridad de contraseñas

- Hash con Flask-JWT-Extended (werkzeug)
- Passwords temporales generadas con `secrets.token_urlsafe(16)` para creación asíncrona

### 11.5. Secrets Manager

AWS Secrets Manager almacena credenciales sensibles (JWT, DB passwords).

---

## 12. Calidad de Software

### 12.1. Resumen de pruebas

| Componente | Tipo | Cantidad | Framework | Cobertura |
|---|---|---|---|---|
| **Frontend Angular** | Unit tests | 25 `*.spec.ts` | vitest + jsdom | Componentes, servicios, pipes |
| **Frontend Angular** | E2E | 11 `*.cy.ts` | Cypress 15 | Flujos completos (login, búsqueda, reserva, pago, tarifas, facturación, creación de cuenta) |
| **Frontend Angular** | Page Objects | 11 | Cypress | Patrón Page Object para E2E |
| **Backend Python** | Integration/API | 9 micros con tests | pytest | Cada microservicio (excepto gateway, Lambdas) |
| **reserva_app** | Integration | 7 `test_*.py` | pytest | Hold, creación, cálculo tarifa, CRUD caché, reservas por hotel |
| **App Móvil** | Unit tests | 13 `*Tests*.cs` | xUnit + Moq | ViewModels, Services, MarkupExtensions |
| **Config testing** | — | 6 conftest + 4 confest | pytest | Fixtures de BD, clientes de prueba |
| **Pipeline CI** | — | 11 buildspec + 1 workflow | CodeBuild/GHA | Ejecución automática de tests |

### 12.2. Frontend Angular

**Unit tests (25 spec.ts)**:
- Componentes: App, LoginPage, BillingPage, Footer, HelpPage, Navbar, Payment, PaymentMethod, PrincipalPage, PropertyAmenities, PropertyDetail, PropertyImages, PropertyInfo, PropertyMap, PropertyReviews, PropertyRooms, ReservationsPage, ResultsPage, Searchbar
- Servicios: BillingPage, BookingHotelPage, CountryService, Navbar, ReservationsPage, Searchbar

**E2E Cypress (11 tests)**:
| Test | Descripción |
|---|---|
| `login.cy.ts` | Inicio de sesión |
| `searchbar.cy.ts` | Búsqueda de hospedajes |
| `search_filter_manager.cy.ts` | Filtros de búsqueda para manager |
| `propertydetail.cy.ts` | Detalle de propiedad |
| `reservation.cy.ts` | Flujo de reserva |
| `payment.cy.ts` | Flujo de pago |
| `travelerreservations.cy.ts` | Reservas del viajero |
| `managerreservations.cy.ts` | Reservas del manager |
| `createaccounttraveler.cy.ts` | Creación de cuenta |
| `tarifas.cy.ts` | Gestión de tarifas |
| `billing.cy.ts` | Facturación |

**Page Objects (11)**: billing, createformtraveler, hotelpage, login, navbar, payment, propertydetail, searchbar, tarifas, toastr, travelerpage.

### 12.3. Backend Python

| Microservicio | Archivos de test | Cobertura |
|---|---|---|
| **autenticadorapp** | `test_api.py` + conftest | API login, registro, CRUD usuarios |
| **busquedas_app** | `test_motor_busqueda.py` | Motor de búsqueda |
| **clientesapp** | `test_api.py` + conftest | CRUD viajeros |
| **comentariosapp** | `test_api.py` + conftest | CRUD reviews |
| **inventario_app** | `test_inventario.py` | CRUD hospedajes, filtros |
| **proveedoresapp** | `test_api.py` + conftest | CRUD proveedores |
| **reserva_app** | 7 tests | Hold, crear, confirmar, calcular tarifa, CRUD caché, reservas por hotel |
| **tarifasapp** | `test_api.py` | CRUD tarifas y descuentos |
| **transaccionesapp** | `test_api.py` + conftest | Pagos y proveedores |
| **Raíz** | `test_async_user_creation.py` | Flujo asíncrono de creación de usuarios |

**Infraestructura de test**: `conftest.py` raíz configura `DATABASE_URL=sqlite:///:memory:` para tests; `pytest.ini` con `--import-mode=importlib`.

### 12.4. App Móvil

| Categoría | Tests | Framework |
|---|---|---|
| **ViewModels** | AccountLogin, AccountRegister, BookingDetails, Country, Home, SearchResults, Settings (7) | xUnit + Moq |
| **Services** | AppConfiguration, AppSettings, Booking, Localization, Accessibility (5) | xUnit + Moq |
| **MarkupExtensions** | TranslateExtension (1) | xUnit |

### 12.5. Reportes de cobertura

Archivos `.coverage` generados en cada microservicio tras ejecutar `pytest tests/ -v`.

### 12.6. Convenciones de código

- Backend: Python con `--import-mode=importlib`
- Frontend: Angular CLI schematics con `standalone=false`
- Móvil: C# 12 con `nullable enable` e `implicit usings`

---

## 13. Operación y Soporte

### 13.1. Comandos útiles

#### Backend (desarrollo local)
```bash
# Iniciar microservicio individual
cd inventario_app && flask run --port 3000

# Iniciar todos los servicios vía gateway
curl -X POST http://localhost:3010/api/v1/Gateway/start-services

# Ejecutar tests de un servicio
cd inventario_app && pytest tests/ -v

# Seed de datos
curl -X POST http://localhost:3000/api/v1/inventarios/seed
```

#### Frontend
```bash
cd TravelHub-ProyectoFinal-FrontEnd

# Desarrollo
npm start                          # ng serve (español)
npm run start:en                   # ng serve (inglés)

# Build
npm run build:en                   # Build inglés
npm run build:all                  # Build multi-idioma

# Tests
npm test                           # Unit tests (vitest)
npm run e2e                        # Cypress E2E

# i18n
npm run extract-i18n               # Extraer textos a XLF
```

#### Infraestructura
```bash
# Despliegue completo
make deploy

# Push de imágenes Docker
make images

# Destruir infraestructura
make destroy

# Actualizar deployment en EKS
helm upgrade --install reserva-app ./chart
kubectl apply -f k8s/gateway-ingress.yaml
```

### 13.2. Health checks

Cada microservicio expone un endpoint `/api/v1/{servicio}/health`:
- Gateway: `GET /api/v1/Gateway/health`
- Inventario: `GET /api/v1/inventarios/health`
- Reservas: `GET /api/v1/reservas/health`
- (similar para todos los servicios)

### 13.3. Troubleshooting

| Problema | Posible causa | Solución |
|---|---|---|
| 401 Unauthorized | Token expirado o inválido | Re-autenticar (login) |
| 404 en gateway | Ruta mal configurada en Ingress | Verificar `gateway-ingress.yaml` |
| Hold expirado | TTL de 15 min superado | Iniciar nueva reserva |
| Redis no disponible | ElastiCache caído | Verificar `REDIS_HOST` |
| Error en pago | Proveedor externo no responde | Verificar `EXTERNAL_PAYMENT_SESSION_URL` |
| Tests fallan | Dependencias locales | Verificar `DATABASE_URL=sqlite:///:memory:` |
| SQS no procesa | Worker no está corriendo | Verificar deployment del worker en EKS |

### 13.4. Logging

- Los microservicios Flask usan logging estándar de Python
- Las Lambdas usan AWS Lambda Powertools (`aws-lambda-powertools`)
- Los workers SQS registran cada mensaje procesado
- OneSignal provee dashboard de notificaciones enviadas

---

## 14. Anexos

### 14.1. Mapa completo de carpetas

```
proyecto/
├── PLAN_TRABAJO_DOCUMENTACION_TECNICA_PRODUCTO.md
├── DOCUMENTACION_TECNICA.md
│
├── TravelHub-ProyectoFinal-FrontEnd/          # Angular Web App
│   ├── src/
│   │   ├── app/                              # Código fuente
│   │   │   ├── auth/                         # Autenticación
│   │   │   ├── navbar/                       # Navegación
│   │   │   ├── searchbar/                    # Búsqueda
│   │   │   ├── footer/                       # Pie de página
│   │   │   ├── utilities/                    # Utilidades
│   │   │   ├── reservas/                     # Servicio reservas
│   │   │   ├── PrincipalPage/                # Página principal
│   │   │   ├── ResultsPage/                  # Resultados
│   │   │   ├── PropertyDetailPage/           # Detalle propiedad
│   │   │   ├── BookingHotelPage/             # Gestión reservas
│   │   │   ├── PaymentPage/                  # Pago
│   │   │   ├── CheckInPage/                  # Check-in
│   │   │   ├── ReservationsPage/             # Reservas viajero
│   │   │   ├── ProviderPage/                 # Registro proveedor
│   │   │   ├── TravelerPage/                 # Registro viajero
│   │   │   ├── TarifasPage/                  # Gestión tarifas
│   │   │   ├── billingPage/                  # Facturación
│   │   │   └── HelpPage/                     # Ayuda
│   │   └── locale/                           # i18n
│   └── cypress/                              # E2E tests
│
├── TravelHub-ProyectoFinal-Movil/             # .NET MAUI App
│   ├── TravelHub/
│   │   └── App/
│   │       ├── Views/                        # 16 pantallas
│   │       ├── ViewModels/                   # 17 ViewModels
│   │       ├── Models/                       # 12 entidades
│   │       ├── DTOs/                         # 21 DTOs
│   │       ├── Services/                     # 20 servicios
│   │       └── Resources/                    # Estilos, fuentes
│   └── TravelHub.Tests/                      # Tests unitarios
│
├── TravelHub-ProyectoFinal/                   # Backend Python
│   ├── gatewayapp/                           # Gateway (puerto 3010)
│   ├── inventario_app/                       # Microservicio (3000)
│   ├── reserva_app/                          # Microservicio (3001)
│   ├── busquedas_app/                        # Microservicio (3002)
│   ├── comentariosapp/                       # Microservicio (3003)
│   ├── autenticadorapp/                      # Microservicio (3004)
│   ├── transaccionesapp/                     # Microservicio (3005)
│   ├── proveedoresapp/                       # Microservicio (3006)
│   ├── clientesapp/                          # Microservicio (3007)
│   ├── tarifasapp/                           # Microservicio (3008)
│   ├── email/                                # AWS Lambda
│   ├── webhook_pagos/                        # AWS Lambda
│   ├── k8s/                                  # Manifiestos Kubernetes
│   ├── terraform/                            # IaC (6 stacks)
│   └── makefile                              # Automatización
```

### 14.2. Glosario

| Término | Definición |
|---|---|
| **BFF** | Backend For Frontend — patrón donde un servicio intermedio orquesta datos para el frontend |
| **EKS** | Amazon Elastic Kubernetes Service |
| **ECR** | Amazon Elastic Container Registry |
| **RDS** | Amazon Relational Database Service |
| **SQS** | Amazon Simple Queue Service |
| **JWT** | JSON Web Token — estándar de token de acceso |
| **SAGA** | Patrón de transacciones distribuidas con compensación |
| **Hold** | Bloqueo temporal de disponibilidad (15 min en Redis) |
| **Ingress** | Recurso de Kubernetes para enrutamiento HTTP |
| **MVVM** | Model-View-ViewModel — patrón arquitectónico para UI |
| **i18n** | Internacionalización |
| **TTL** | Time To Live — tiempo de vida en caché |

### 14.3. Convenciones

- **Nomenclatura de servicios**: `{nombre}app` / `{nombre}_app` en Python
- **Puertos**: Desde 3000 (inventario) hasta 3010 (gateway)
- **Endpoints**: Prefijo `/api/v1/{servicio}/...`
- **Health checks**: `/api/v1/{servicio}/health`
- **Versionado de API**: `v1`
- **Base de datos**: `sqlite:///travelhub.db` por defecto en desarrollo, PostgreSQL en producción
- **Formato de respuestas**: JSON
- **Autenticación**: Header `Authorization: Bearer {token}`
- **Errores**: Códigos HTTP estándar (200, 201, 400, 401, 404, 500)
- **Seed endpoints**: `POST /api/v1/{servicio}/seed`
- **Clean endpoints**: `POST /api/v1/{servicio}/clean`

### 14.4. Equipo de desarrollo

| Miembro | Rol |
|---|---|
| Neider Fajardo | Full stack developer |
| Juan Camilo Mora | Full stack developer |
| Daniel Andrade | Full stack developer |
| Daniel Oicata | Full stack developer |

---
## Instructivo de usuario para el uso del producto

## Tabla de Contenidos

1. [Introducción](#1-introducción)
2. [Primeros pasos](#2-primeros-pasos)
3. [Navegación general](#3-navegación-general)
4. [Buscar hospedajes](#4-buscar-hospedajes)
5. [Explorar un hospedaje](#5-explorar-un-hospedaje)
6. [Reservar un hospedaje (Web)](#6-reservar-un-hospedaje-web)
7. [Reservar un hospedaje (Móvil)](#7-reservar-un-hospedaje-móvil)
8. [Gestionar reservas](#8-gestionar-reservas)
9. [Panel del proveedor (Web)](#9-panel-del-proveedor-web)
10. [Perfil y configuración (Móvil)](#10-perfil-y-configuración-móvil)
11. [Solución de problemas comunes](#11-solución-de-problemas-comunes)
12. [Cuentas de prueba](#12-cuentas-de-prueba)
13. [Preguntas frecuentes](#13-preguntas-frecuentes)

---

## 1. Introducción

**TravelHub** es una plataforma de reserva de hospedajes que conecta viajeros con proveedores de alojamiento en **6 países de Latinoamérica**: Argentina, Chile, Colombia, Ecuador, México y Perú.

### Cómo acceder

| Plataforma | URL / Descarga |
|---|---|
| 🖥️ **Web** | `https://dpyrs6tuvj15e.cloudfront.net` |
| 📱 **Android** | Descarga la app TravelHub desde Google Play (APK) |
| 📱 **iOS** | Descarga la app TravelHub desde App Store |

### Requisitos técnicos

- **Web**: Navegador moderno (Chrome 90+, Firefox 88+, Edge 90+, Safari 14+)
- **Móvil**: Android 5.0+ (API 21) o iOS 15.0+
- **Conexión a internet** estable

---

## 2. Primeros pasos

### 2.1. Crear una cuenta

Puedes registrarte como **Viajero** o como **Proveedor**.

#### 🖥️ Web

1. Haz clic en **«Crear Cuenta»** en la esquina superior derecha.
2. Se abrirá la página `/auth/create` con dos opciones: **«Viajero»** y **«Proveedor»**.
3. Selecciona el tipo de cuenta que deseas crear.

#### 📱 Móvil

1. Ve a la pestaña **«Mi Cuenta»** en el menú inferior.
2. Toca el enlace **«Regístrate»** debajo del formulario de inicio de sesión.

---

#### Formulario de Viajero

| Campo | Descripción | Ejemplo |
|---|---|---|
| Número de documento | Identificación oficial | 502356897 |
| Nombre | Nombres | Juan |
| Apellido | Apellidos | Pérez |
| Correo | Correo electrónico válido | juan@micorreo.com |
| Género | Selecciona una opción | Masculino / Femenino / Otro |
| Teléfono | Número de contacto | 3001234567 |
| Contraseña | Mínimo 8 caracteres | ******** |
| Dirección | Calle, ciudad, estado, país, código postal | Calle 123 #45-67, Bogotá, Colombia |

Todos los campos marcados con asterisco son obligatorios. La dirección incluye:
- **Línea 1**: Calle y número (ej. "Calle 123")
- **Línea 2**: Información adicional opcional (ej. "Apt 456")
- **Ciudad**: Selecciona del listado o escribe manualmente
- **Estado/Departamento**: Selecciona del listado o escribe manualmente
- **País**: Se completa automáticamente
- **Código postal**: ej. 12345

4. Haz clic en **«Crear mi cuenta»**.
5. Si todo es correcto, verás el mensaje "Traveler creado correctamente" y serás redirigido a la página de inicio de sesión.

---

#### Formulario de Proveedor

| Campo | Descripción | Ejemplo |
|---|---|---|
| Nombre de la empresa | Nombre comercial del hospedaje | Hoteles Andinos SAS |
| Número de documento | NIT, CUIT, RFC, RUC | 900123456 |
| Nombre del administrador | Nombre del encargado | Juan |
| Apellido del administrador | Apellido del encargado | Pérez |
| Correo del administrador | Correo electrónico | juan@micorreo.com |
| Contraseña | Mínimo 8 caracteres | ******** |
| Teléfono del administrador | Número de contacto | 3001234567 |
| Dirección | Mismos campos que viajero | Misma dirección |

4. Haz clic en **«Crear mi cuenta»**.
5. Si todo es correcto, verás el mensaje "Proveedor creado correctamente" y serás redirigido a la página de inicio de sesión.

---

### 2.2. Iniciar sesión

#### 🖥️ Web

1. Haz clic en **«Iniciar sesión»** en la esquina superior derecha.
2. Completa los campos:
   - **Email**: tu correo electrónico
   - **Contraseña**: tu contraseña
3. Haz clic en **«Iniciar sesión»**.
4. Si los datos son correctos, serás redirigido a la página principal.
5. Si el usuario o la contraseña son incorrectos, verás el mensaje **«Usuario o contraseña incorrectos»** en rojo.

#### 📱 Móvil

1. Ve a la pestaña **«Mi Cuenta»**.
2. Completa los campos de **Email** y **Contraseña**.
3. Toca **«Iniciar Sesión»**.
4. La sesión se guarda automáticamente entre reinicios de la app.

---

### 2.3. Cerrar sesión

#### 🖥️ Web

1. Haz clic en tu nombre de usuario en la esquina superior derecha.
2. Selecciona **«Cerrar Sesión»** del menú desplegable.
3. Verás el mensaje "Sesión cerrada correctamente".

#### 📱 Móvil

1. Ve a la pestaña **«Mi Cuenta»** (debes estar logueado).
2. Toca **«Cerrar Sesión»**.
3. La app volverá a la vista de inicio de sesión.

---

## 3. Navegación general

### 3.1. 🖥️ Barra de navegación (Web)

La barra superior contiene:

| Elemento | Descripción |
|---|---|
| **Logo TravelHub** | Haz clic para ir a la página principal |
| **Buscar** | Enlace a la barra de búsqueda |
| **Ofertas** | Hospedajes destacados (visible para viajeros) |
| **Reservas** | Tus reservas activas (visible para viajeros) |
| **Ayuda** | Página de ayuda con cuentas de prueba |
| **Selector de país** | 🇨🇴 Lista desplegable de países — cambia el país de búsqueda |
| **Selector de moneda** | 💰 Lista desplegable de monedas — cambia la moneda de precios |
| **Selector de idioma** | **ES** / **EN** — cambia el idioma de la interfaz |
| **Iniciar sesión** | Botón para iniciar sesión (cuando no estás autenticado) |
| **Crear Cuenta** | Botón para registrarse (cuando no estás autenticado) |
| **Menú de usuario** | Tu nombre con opciones: Configuración, Cerrar Sesión (cuando estás autenticado) |

**Para proveedores**, la barra muestra enlaces adicionales:
- **Habitaciones**: Gestionar habitaciones del hotel
- **Reservas**: Gestionar reservas del hotel
- **Tarifas**: Administrar tarifas y descuentos
- **Facturación**: Ver reportes de ingresos

### 3.2. 📱 Menú inferior (Móvil)

| Pestaña | Icono | Descripción |
|---|---|---|
| **Buscar** | 🔍 | Página de inicio con búsqueda y promociones |
| **Reservas** | 📋 | Lista de tus reservas activas |
| **Mi Cuenta** | 👤 | Perfil, inicio de sesión o registro |
| **Configuración** | ⚙️ | Accesibilidad (modo oscuro, daltonismo, tamaño texto) |

### 3.3. Selector de país, moneda e idioma

- **País**: Al cambiar de país, se actualizan las ciudades disponibles en la búsqueda y los hospedajes populares en la página principal.
- **Moneda**: Los precios se muestran en la moneda seleccionada (COP, USD, PEN, MXN, CLP, ARS).
- **Idioma**: La interfaz se muestra en español (ES) o inglés (EN).

---

## 4. Buscar hospedajes

### 4.1. 🖥️ Búsqueda rápida (Web)

En la página principal verás el formulario de búsqueda con 4 campos:

1. **Destino**: Empieza a escribir el nombre de una ciudad. Aparecerá un menú desplegable con sugerencias. Selecciona una ciudad de la lista.
2. **Check-In**: Selecciona la fecha de entrada haciendo clic en el campo.
3. **Check-Out**: Selecciona la fecha de salida.
4. **Huéspedes**: Ingresa el número de personas (mínimo 1).

> **Validación**: Si la fecha de salida es anterior o igual a la fecha de entrada, verás el mensaje "La fecha de salida debe ser posterior al check-in".

5. Haz clic en **«Buscar»**. El botón mostrará **«Buscando...»** mientras se procesa la búsqueda.

### 4.2. 📱 Búsqueda rápida (Móvil)

En la pantalla de inicio:

1. Verás un **carrusel** de imágenes promocionales.
2. En la sección de búsqueda:
   - **Ciudad**: Toca el selector para elegir una ciudad del listado.
   - **Check-In**: Toca para seleccionar fecha (formato dd/MM/yyyy).
   - **Check-Out**: Toca para seleccionar fecha.
   - **Huéspedes**: Toca el resumen (ej. "2 adultos, 1 niño, 1 habitación") para configurar:
     - **Adultos**: Botones + / -
     - **Niños**: Botones + / -
     - **Habitaciones**: Botones + / -
3. Toca **«Buscar»**.

### 4.3. Resultados de búsqueda

Los resultados se muestran como tarjetas con la siguiente información:

| Elemento | Descripción |
|---|---|
| **Imagen** | Fotografía del hospedaje |
| **Nombre** | Nombre del hotel o alojamiento |
| **Ubicación** | Ciudad y país |
| **Capacidad** | Número de personas que admite (ej. "2 persona(s)") |
| **Descripción** | Breve descripción de la habitación |
| **Rating** | Estrellas de calificación (1-5) + valor numérico |
| **Reseñas** | Número de opiniones de usuarios (ej. "(12 reseñas)") |
| **Precio** | Costo por noche en la moneda seleccionada |
| **Botón Ver detalle** | Para ver la información completa del hospedaje |

> **Contador**: En la parte superior verás "X Alojamientos encontrados".
> Si no hay resultados, aparecerá el mensaje **"No se encontraron hospedajes disponibles"**.

#### 📱 Filtros y ordenamiento (Móvil)

En la pantalla de resultados puedes:

1. **Filtrar**: Toca **«Filtros»** para ajustar:
   - **Precio máximo**: Desliza el control para definir el tope.
   - **Calificación mínima**: Desliza para exigir un rating mínimo.
   - Toca **«Aplicar»** o **«Limpiar»** para resetear.
2. **Ordenar**: Usa el selector de ordenamiento (ej. por precio, rating).

---

## 5. Explorar un hospedaje

### 5.1. 🖥️ Vista web

Al hacer clic en **«Ver detalle»** desde los resultados o desde la página principal, se abre la página de detalle con dos columnas:

**Columna izquierda**:

1. **Galería de imágenes**: 
   - Una imagen grande principal.
   - Miniaturas debajo. Haz clic en una miniatura para verla en grande.
2. **Opiniones de usuarios**: 
   - Título: "Opiniones de usuarios"
   - Cada opinión muestra: nombre del usuario, calificación en estrellas y comentario.
   - Si no hay opiniones: "Este hospedaje aún no tiene opiniones."
3. **Amenidades**: 
   - Título: "Amenidades"
   - Lista de servicios disponibles (WiFi, Desayuno, Piscina, Gimnasio, etc.) con iconos.

**Columna derecha**:

4. **Información general**:
   - **Nombre** del hospedaje (título grande).
   - **Ubicación**: "ciudad, país".
   - **Rating**: estrellas + valor numérico + "(X reseñas)".
   - **Descripción**: Texto completo del hospedaje.
   - **Dirección**: Calle y coordenadas.
5. **Mapa de ubicación**:
   - Mapa interactivo de OpenStreetMap con un marcador en la ubicación.
   - Enlace "Abrir mapa en nueva pestaña".

**Debajo de las columnas**:

6. **Disponibilidad seleccionada**: Muestra las fechas de check-in, check-out y capacidad que elegiste.
7. **Habitaciones disponibles**: Cada habitación muestra:
   - Imagen, descripción, código, capacidad.
   - **Tarifa vigente**: Si hay una tarifa especial aplicada, se muestra su nombre.
   - **Precio**: Con descuento aplicado (precio original tachado + precio final en verde) o sin descuento.
   - Botón **«Reservar ahora»**.

### 5.2. 📱 Vista móvil

1. **Galería de fotos**: Desliza horizontalmente para ver las imágenes.
2. **Información principal**: Nombre, dirección, rating (estrellas + número), precio desde.
3. **Descripción**: Texto completo del hospedaje.
4. **Amenidades**: Lista con iconos de servicios disponibles.
5. **Mapa**: Muestra la ubicación con un pin. Puedes interactuar con el mapa.
6. **Comentarios**: Opiniones de otros usuarios con calificación y texto.
7. **Botón «Elegir habitación»**: Al tocarlo, pasas a la selección de habitaciones.

---

## 6. Reservar un hospedaje (Web)

### 6.1. Seleccionar habitación y pagar

1. En la página de detalle, haz clic en **«Reservar ahora»** en la habitación deseada.
2. Si no has iniciado sesión, serás redirigido a la página de inicio de sesión. Después de iniciar sesión, serás devuelto al proceso de pago.
3. Se abrirá la página de pago con tres secciones:

### 6.2. Resumen de Reserva

Se muestran los datos de tu reserva:

| Dato | Valor |
|---|---|
| Hospedaje | Nombre del hotel |
| Propiedad ID | Identificador |
| Habitación | Descripción de la habitación |
| Habitación ID | Identificador |
| País | País del hospedaje |
| Personas | Número de huéspedes |
| Check-In | Fecha de entrada |
| Check-Out | Fecha de salida |
| Precio por noche | Costo por noche en la moneda seleccionada |

### 6.3. Tarifa de la Reserva

Se calcula automáticamente el desglose de costos:

| Concepto | Descripción |
|---|---|
| Precio por noche | Valor base de la habitación |
| Noches | Total de noches de la estancia |
| Precio base | Subtotal (precio × noches) |
| Descuento | 10% de descuento aplicado automáticamente |
| Impuestos | Impuestos calculados |
| **Total a pagar** | **Monto final** (destacado) |

### 6.4. Método de Pago

1. Se cargan los proveedores de pago disponibles.
2. Selecciona un método de pago haciendo clic en el logo o nombre del proveedor.
3. Si no hay proveedores disponibles, verás "No hay métodos de pago disponibles en este momento."
4. Haz clic en **«Confirmar Reserva»**.
5. El botón mostrará **«Procesando pago...»** mientras se procesa.
6. Se abrirá una nueva pestaña con la página de pago del proveedor externo.
7. Completa el pago en la página del proveedor.
8. Serás redirigido automáticamente a la página principal de TravelHub.

---

## 7. Reservar un hospedaje (Móvil)

El flujo de reserva en la app móvil consta de **6 pasos**:

### Paso 1: Seleccionar habitación

1. Desde el detalle del hospedaje, toca **«Elegir habitación»**.
2. Verás la lista de habitaciones disponibles con imagen, descripción, capacidad y precio.
3. Toca **«Seleccionar»** en la habitación deseada.
4. Toca **«Reservar»** para continuar.

### Paso 2: Datos del viajero

1. Completa o verifica tus datos personales:
   - **Nombre** y **Apellido**
   - **Email**
   - **Teléfono** (con código de país)
   - **Documento** de identidad
2. Toca **«Continuar»**.

### Paso 3: Resumen de reserva

1. Revisa el resumen completo:
   - **Propiedad**: Nombre y ubicación
   - **Fechas**: Check-In y Check-Out
   - **Noches**: Número de noches
   - **Viajero**: Tus datos personales
   - **Precio**: Detalle (precio por noche × noches = total)
2. Marca el **CheckBox** de **«Acepto los términos y condiciones»**.
3. Toca **«Reservar ahora»**.

### Paso 4: Confirmación

1. Verás una pantalla con:
   - ✅ **Check verde**: "¡Reserva confirmada!"
   - **Código de reserva** único (número destacado)
   - **Detalles**: Hotel, habitación, Check-In, Check-Out, precio total
2. Toca **«Realizar pago»** para ir al pago, o **«Ir al inicio»** para volver.

### Paso 5: Pago

1. Selecciona un **medio de pago** de la lista de proveedores disponibles.
2. Confirma el **total a pagar**.
3. Toca el botón de pago para completar la transacción.

---

## 8. Gestionar reservas

### 8.1. 🖥️ Ver reservas (Web)

1. Haz clic en **«Reservas»** en la barra de navegación.
2. Se muestra una tabla con tus reservas: ID Reserva, Hotel, Check-In, Check-Out.
3. Haz clic en una fila para ver el **detalle** de la reserva en un panel lateral (offcanvas):
   - Código, Hotel (nombre + dirección + país), Fechas, Valor (si aplica), Estado
   - Si la reserva está **confirmada**, se muestra un **código QR** para hacer check-in.

### 8.2. 📱 Ver reservas (Móvil)

1. Toca la pestaña **«Reservas»** en el menú inferior.
2. Verás la lista de tus reservas activas. Cada una muestra:
   - Imagen del hotel, nombre, ciudad
   - **Código de reserva**
   - **Estado** con badge de color:
     - 🟡 **Pendiente** (amarillo)
     - 🟢 **Confirmada** (verde)
     - 🔵 **Completada** (azul)
   - Fechas de Check-In y Check-Out
3. Toca una reserva para ver el **detalle completo**.

### 8.3. Cancelar una reserva

#### 🖥️ Web

1. En el panel de detalle de la reserva (offcanvas), haz clic en **«Cancelar Reserva»**.
2. Se abrirá un modal de confirmación: "¿Está seguro de que desea cancelar la reserva X? Esta acción no es reversible".
3. Haz clic en **«Cancelar Reserva»** (botón rojo) para confirmar.
4. La reserva será cancelada y el estado se actualizará.

#### 📱 Móvil

1. En la pantalla de detalle de la reserva, toca **«Cancelar»** (visible solo si la reserva es cancelable).
2. Confirma la cancelación.

### 8.4. Hacer check-in con código QR

#### 🖥️ Web

1. Accede a la URL: `https://.../check-in/{ID_RESERVA}`
2. Si no has iniciado sesión, serás redirigido al login. Después de iniciar sesión, serás devuelto al check-in.
3. El sistema validará la reserva:
   - ✅ **"Check-In Confirmado"** con código de reserva y detalles.
   - ❌ **"Error en el Check-In"** con mensaje de error.

#### 📱 Móvil (Escáner QR)

1. Desde la lista de reservas, toca **«Hacer Check-In»** en la reserva correspondiente.
2. Se abrirá la cámara con la instrucción: **"Apunta la cámara al código QR para hacer check-in"**.
3. Escanea el código QR que te proporciona el hotel.
4. Si el escaneo es exitoso, se procesará el check-in automáticamente.
5. Toca **«Cancelar»** para volver sin escanear.

---

## 9. Panel del proveedor (Web)

Esta sección es para usuarios con rol **Alojamiento (ACCOMODATION)**. Al iniciar sesión, la barra de navegación muestra enlaces adicionales.

### 9.1. Acceder al panel

Una vez que inicias sesión como proveedor, en la barra de navegación verás:

- **Habitaciones**: Gestiona las habitaciones de tu hotel.
- **Reservas**: Revisa y administra las reservas.
- **Tarifas**: Crea y edita tarifas y descuentos.
- **Facturación**: Consulta los ingresos generados.

### 9.2. Gestionar habitaciones

1. Haz clic en **«Habitaciones»** en la barra de navegación (se abre `/booking?mode=rooms`).
2. Verás una tabla con: ID, Tipo de Habitación, Capacidad, Precio, y las reservas asociadas.
3. Cada fila muestra las reservas vinculadas a esa habitación con su ID público, Check-In y Check-Out.

### 9.3. Ver y gestionar reservas del hotel

1. Haz clic en **«Reservas»** en la barra de navegación (se abre `/booking?mode=reservations`).
2. Verás una tabla con todas las reservas: ID, ID Habitación, Valor, Fechas, Estado.
3. Las filas son clickeables. Al hacer clic se abre un panel lateral (offcanvas) con el detalle completo.

**Confirmar una reserva**:
1. En el panel de detalle, busca reservas con estado **"pendiente"**.
2. Haz clic en **«Confirmar Reserva»** (botón verde).
3. En el modal de confirmación, haz clic en **«Confirmar»**.
4. La reserva pasará a estado **"confirmada"** y se generará un **código QR** para check-in.

**Revocar una reserva**:
1. En el panel de detalle, haz clic en **«Revocar Reserva»** (botón amarillo).
2. En el modal de confirmación, haz clic en **«Revocar»**.

**Generar QR de check-in**:
- Cuando una reserva está **confirmada**, el panel de detalle muestra automáticamente un **código QR** que el viajero puede escanear desde la app móvil para hacer check-in.

### 9.4. Filtrar reservas

1. Haz clic en **«Buscar Reservas»** en la parte superior.
2. Se abre un panel de filtros con los siguientes campos:
   - **Código de Reserva**: Busca por ID público.
   - **Habitación**: Filtra por tipo de habitación.
   - **Fecha Check-In**: Rango de fecha de entrada.
   - **Fecha Check-Out**: Rango de fecha de salida.
   - **Correo Usuario**: Email del huésped.
   - **Estado reserva**: Selecciona (Confirmada, Pendiente, Completada).
3. Haz clic en **«Aplicar Filtros»** para ver los resultados.
4. Haz clic en **«Remover Filtros»** para limpiar todos los filtros.

### 9.5. Gestionar tarifas y descuentos

#### Ver tarifas

1. Haz clic en **«Tarifas»** en la barra de navegación.
2. Verás la lista de tarifas creadas. Cada tarjeta muestra:
   - **Nombre** de la tarifa
   - **Identificador** y **Categoría** de habitación
   - **Descripción**
   - **Valor final** y **Moneda**
   - **Descuento** si aplica (texto verde): "Descuento: X MONEDA"
   - Botón **«Editar»** para modificar

#### Crear nueva tarifa

1. En la página de tarifas, haz clic en **«Nueva tarifa»**.
2. Completa el formulario:

**Información de la tarifa**:
| Campo | Descripción |
|---|---|
| Nombre de la tarifa | Ej. "Tarifa Flexible" |
| Categoría de habitación | Selecciona: SENCILLA, DOBLE, TRIPLE, SUITE, DELUXE, FAMILIAR |
| Valor por noche | Precio base en número |
| Moneda | COP, USD, PEN, MXN, CLP, ARS |
| Identificador | Código único, ej. "TAR-EST-001" |
| Descripción | Breve descripción (opcional) |

**Período de vigencia**:
| Campo | Descripción |
|---|---|
| Fecha de inicio | Desde cuándo aplica la tarifa |
| Fecha de finalización | Hasta cuándo aplica |

**Descuentos (Opcional)**:
1. Activa **«Agregar descuento»**.
2. Completa:
   - **Nombre del descuento**: Ej. "Promo verano"
   - **Porcentaje**: Ej. 15
   - **Activo**: Marca si está vigente
   - **Fecha de inicio/fin**: Período del descuento
3. Haz clic en **«Agregar a lista»** para añadirlo.
4. Puedes agregar múltiples descuentos. Cada uno se muestra con nombre, porcentaje y estado.
5. Puedes **eliminar** descuentos con el botón correspondiente.

3. Haz clic en **«Guardar tarifa»** para crear la tarifa.

#### Editar tarifa existente

1. En la lista de tarifas, haz clic en **«Editar»** en la tarifa deseada.
2. Se abrirá el mismo formulario con los datos precargados.
3. Modifica los campos necesarios.
4. Haz clic en **«Guardar tarifa»**.

### 9.6. Facturación y reportes

1. Haz clic en **«Facturación»** en la barra de navegación.
2. Selecciona el **mes** y **año** que deseas consultar.
3. Verás:

**Resumen**:
- **Ingreso total** del mes seleccionado.
- "Total generado por reservas confirmadas".

**Gráfico**:
- **Facturación diaria por reservas**: gráfico de línea que muestra los ingresos día a día.

**Desglose por habitación**:
| Columna | Descripción |
|---|---|
| Habitación | Tipo o descripción de la habitación |
| Reservas Confirmadas | Número de reservas en el período |
| Ingreso total | Monto generado por esa habitación |
| Porcentaje del total | % que representa del ingreso total |

---

## 10. Perfil y configuración (Móvil)

### 10.1. Perfil de usuario

Ve a la pestaña **«Mi Cuenta»** en el menú inferior.

- **Si no has iniciado sesión**: Verás el formulario de inicio de sesión con campos de email y contraseña, y un enlace **«Regístrate»**.
- **Si has iniciado sesión**: Verás:
   - **Foto de perfil** (circular)
   - **Nombre completo**
   - Opciones: **Editar Perfil**, **Historial**
   - **Selector de idioma**: Español / English
   - **Cerrar Sesión**
   - **Versión de la app** (ej. 1.5.0)

### 10.2. Cambiar idioma

1. En la pantalla **«Mi Cuenta»** (logueado), usa el selector de idioma.
2. Selecciona **Español** o **English**.
3. La interfaz se actualizará automáticamente al idioma seleccionado.

### 10.3. Configuración de accesibilidad

Ve a la pestaña **«Configuración»** en el menú inferior.

**Modo Oscuro**:
1. Activa el interruptor **«Modo Oscuro»**.
2. La interfaz cambiará a una paleta de colores oscuros para reducir la fatiga visual.

**Modo Daltonismo**:
1. Toca el selector **«Modo Daltonismo»**.
2. Selecciona el tipo:
   - **Protanopia** (dificultad para ver rojos)
   - **Deuteranopia** (dificultad para ver verdes)
   - **Tritanopia** (dificultad para ver azules)
3. Los colores de la interfaz se ajustarán para mejorar la legibilidad.

**Tamaño de Texto**:
1. Toca el selector **«Tamaño de Texto»**.
2. Selecciona entre: 1.0x, 1.25x, 1.5x, 2.0x.
3. El texto de la interfaz se ajustará al tamaño seleccionado.

**Restaurar valores predeterminados**:
- Toca el botón para volver a la configuración original.

---

## 11. Solución de problemas comunes

| Problema | Posible causa | Solución |
|---|---|---|
| **No puedo iniciar sesión** | Credenciales incorrectas | Verifica que el email y la contraseña sean correctos. Si olvidaste la contraseña, contacta al soporte. |
| **"Usuario o contraseña incorrectos"** | Usuario no registrado o contraseña errónea | Revisa que no tengas Bloq Mayús activado. Prueba con las cuentas de prueba de la sección 12. |
| **No encuentro resultados de búsqueda** | La ciudad no existe o no hay disponibilidad | Verifica el nombre de la ciudad. Prueba con ciudades populares como Bogotá, Ciudad de México o Buenos Aires. |
| **"No se encontraron hospedajes disponibles"** | Sin resultados para los filtros actuales | Amplía las fechas de búsqueda o reduce la capacidad de huéspedes. |
| **Mi reserva no aparece** | Sesión incorrecta o reserva no confirmada | Verifica que hayas iniciado sesión con la cuenta correcta. Revisa en "Reservas" si aparece como "pendiente". |
| **El pago no se procesa** | Problema con el proveedor externo | Verifica tu conexión a internet. Intenta con otro método de pago si está disponible. |
| **"No hay métodos de pago disponibles"** | Sin proveedores de pago activos | Contacta al administrador del sistema. |
| **El código QR no funciona** | Reserva no confirmada o QR inválido | Asegúrate de que la reserva esté en estado "confirmada" antes de hacer check-in. |
| **Error al cargar la página** | Problemas de conexión o servidor | Recarga la página. Si persiste, verifica tu conexión a internet. |
| **La app móvil no carga** | Sesión expirada o sin conexión | Verifica tu conexión. Si el token expiró, cierra sesión y vuelve a iniciar. |
| **Hold de reserva expirado** | Pasaron más de 15 minutos desde el inicio | Inicia el proceso de reserva nuevamente desde el principio. |
| **No veo las opciones de proveedor** | Iniciaste sesión como viajero | Debes iniciar sesión con una cuenta de tipo Alojamiento (ACCOMODATION). |

---

## 12. Cuentas de prueba

### 12.1. Usuarios genéricos

| Email | Contraseña | Rol |
|---|---|---|
| `usuario_prueba@gmail.com` | `usuario` | Viajero |
| `alojamiento_prueba@gmail.com` | `alojamiento` | Alojamiento (Proveedor) |

### 12.2. Usuarios multi-rol

**Viajeros (TRAVELER)** — Contraseña: `12345`

| Email |
|---|
| `usuario1@example.com` |
| `usuario2@example.com` |
| `usuario3@example.com` |
| `usuario4@example.com` |
| `usuario5@example.com` |
| `usuario6@example.com` |
| `usuario7@example.com` |
| `usuario8@example.com` |
| `usuario9@example.com` |
| `usuario10@example.com` |
| `usuario11@example.com` |
| `usuario12@example.com` |
| `usuario13@example.com` |
| `usuario14@example.com` |
| `usuario15@example.com` |
| `usuario16@example.com` |
| `usuario17@example.com` |
| `usuario18@example.com` |
| `usuario19@example.com` |
| `usuario20@example.com` |

**Alojamientos (ACCOMODATION)** — Contraseña: `12345`

| Email |
|---|
| `alojamiento1@example.com` |
| `alojamiento2@example.com` |
| `alojamiento3@example.com` |
| `alojamiento4@example.com` |
| `alojamiento5@example.com` |
| `alojamiento6@example.com` |
| `alojamiento7@example.com` |
| `alojamiento8@example.com` |
| `alojamiento9@example.com` |
| `alojamiento10@example.com` |
| `alojamiento11@example.com` |

---

## 13. Preguntas frecuentes

**¿Necesito crear una cuenta para buscar hospedajes?**
No. Puedes buscar hospedajes y ver el detalle sin haber iniciado sesión. Solo necesitas una cuenta para reservar y pagar.

**¿Puedo modificar una reserva después de crearla?**
No directamente. Puedes cancelar la reserva existente y crear una nueva con los datos actualizados.

**¿Cómo se aplican los descuentos?**
Los descuentos están asociados a las tarifas de cada habitación y se aplican automáticamente al calcular el costo total. Verás el precio original tachado y el precio con descuento en la página de detalle.

**¿Qué monedas aceptan?**
TravelHub acepta 6 monedas: COP (Peso colombiano), USD (Dólar), PEN (Sol peruano), MXN (Peso mexicano), CLP (Peso chileno), ARS (Peso argentino). Puedes cambiar la moneda en el selector de la barra de navegación o en la app móvil.

**¿Cómo contacto al hotel?**
En la página de detalle del hospedaje (web y móvil) encontrarás la dirección del hotel. También puedes contactarlos a través de los datos de contacto que aparecen en la sección de información.

**¿Cuánto tiempo tengo para completar el pago?**
Tienes **15 minutos** para completar el proceso de pago desde que inicias la reserva. Pasado ese tiempo, el "hold" de disponibilidad expira y debes iniciar el proceso nuevamente.

**¿Puedo usar TravelHub desde cualquier país?**
Sí, la plataforma está disponible globalmente. Los hospedajes están ubicados en Latinoamérica, pero puedes reservar desde cualquier lugar del mundo.

**¿Qué hago si el pago se procesó pero no veo mi reserva?**
Espera unos minutos y recarga la página. Si el problema persiste, contacta al soporte con el comprobante de pago y el ID de la transacción.

**¿Cómo sé que mi reserva está confirmada?**
Una reserva confirmada aparece con estado "confirmada" en tu lista de reservas y genera un código QR para check-in. También recibirás una notificación push (app móvil) y un correo electrónico de confirmación.

**¿Puedo cancelar una reserva ya pagada?**
Sí, desde la pantalla de detalle de la reserva puedes solicitar la cancelación. La reserva pasará a estado "revocada".

---

© 2026 TravelHub — Universidad de los Andes — Maestría en Ingeniería de Software MISO — Proyecto Final Grupo 4