[← Volver al índice](00-chapter0.md#contenido)

# Capítulo IV: Product Implementation & Validation

## 4. Product Implementation & Validation

En este capítulo se documenta cómo el equipo implementa, prueba, despliega y valida SafeBus. Se describe primero la configuración de herramientas, control de versiones y despliegue (sección 4.1), luego la implementación organizada por Sprint (sección 4.2) y, finalmente, las entrevistas de validación (sección 4.3). La solución se compone de tres productos digitales: la Landing Page, los Web Services (API RESTful) y la aplicación móvil.

### 4.1. Software Configuration Management

Esta sección establece las decisiones y convenciones que mantienen la consistencia durante el ciclo de vida de los productos: las herramientas de trabajo del equipo, la organización del código fuente, las guías de estilo y la configuración de despliegue.

#### 4.1.1. Software Development Environment Configuration

| Actividad | Producto | Propósito en el proyecto | Ruta de referencia |
|---|---|---|---|
| Gestión de proyecto | Trello | Product Backlog y tablero de Sprint | https://trello.com |
| Needfinding | UXPressia | User Personas, Journey Maps, Empathy Maps e Impact Map | https://uxpressia.com |
| Modelado de dominio | Miro | EventStorming, Domain Storytelling, Bounded Context Canvas y Context Map | https://miro.com |
| Diseño UX/UI | Figma | Wireframes, mock-ups y prototipos | https://www.figma.com |
| Wireflows y User Flows | LucidChart / Overflow | Diagramas de flujo de las aplicaciones | https://www.lucidchart.com |
| Arquitectura de software | Structurizr (C4 Model) | Diagramas de contexto, contenedores, componentes y despliegue | https://structurizr.com |
| Desarrollo backend | Java 21 (Eclipse Temurin), Maven, Spring Boot 4.0.6, Spring Data JPA, Lombok | Implementación de los Web Services RESTful | https://adoptium.net · https://maven.apache.org · https://spring.io/projects/spring-boot |
| Desarrollo de la Landing Page | HTML5, CSS3 y JavaScript | Sitio web estático del modelo de negocio | https://developer.mozilla.org |
| Desarrollo móvil | Kotlin, Android Studio y Gradle | Aplicación móvil para Android | https://kotlinlang.org · https://developer.android.com/studio |
| Documentación de servicios | springdoc-openapi (Swagger UI) | Documentación OpenAPI de los endpoints | https://springdoc.org |
| Pruebas | JUnit 5 y Spring Boot Test | Pruebas unitarias y de integración del backend | https://junit.org/junit5 |
| Base de datos | H2 (desarrollo local) y MySQL 8 (producción) | Persistencia | https://www.mysql.com |
| Contenedores | Docker | Empaquetado del backend | https://www.docker.com |
| Despliegue | Railway (servicio de contenedor construido desde el Dockerfile y base de datos MySQL administrada) | Publicación del backend | https://railway.com |
| Distribución móvil | Firebase App Distribution | Pruebas de la aplicación en dispositivos reales | https://firebase.google.com/docs/app-distribution |
| Control de versiones | Git y GitHub | Repositorios y colaboración | https://github.com |
| Documentación del informe | Markdown con Visual Studio Code | Redacción del informe en el repositorio | https://code.visualstudio.com |

#### 4.1.2. Source Code Management

El equipo utiliza GitHub como plataforma de control de versiones, dentro de la organización pública del equipo.

| Producto | Repositorio |
|---|---|
| Informe del proyecto | https://github.com/upc-pre-202620-1acc0238-4939-dreamteam/dreamteam-report |
| Landing Page | https://github.com/upc-pre-202620-1acc0238-4939-dreamteam/safebus-landing |
| Web Services (backend) | https://github.com/upc-pre-202620-1acc0238-4939-dreamteam/safebus-api |
| Aplicación móvil | https://github.com/upc-pre-202620-1acc0238-4939-dreamteam/safebus-mobile |

El repositorio del backend incluye el proyecto y sus archivos de pruebas, tanto unitarias como de integración y aceptación.

**GitFlow.** El equipo aplica GitFlow como flujo de trabajo, con las siguientes ramas:

| Rama | Se crea desde | Se integra en | Propósito |
|---|---|---|---|
| `main` | — | — | Código estable. Solo recibe merges de `release/*` y `hotfix/*`, y cada merge se etiqueta con una versión |
| `develop` | `main` | — | Rama de integración de las features |
| `feature/<contexto>-<descripcion>` | `develop` | `develop` | Una rama por feature. Ejemplos: `feature/safety-case-driver-emergency`, `feature/iam-jwt-authentication` |
| `release/<x.y.z>` | `develop` | `main` y `develop` | Preparación de una entrega. Ejemplo: `release/0.1.0` |
| `hotfix/<descripcion>` | `main` | `main` y `develop` | Corrección urgente sobre código publicado |

Todo cambio llega a `develop` o `main` mediante Pull Request revisado por al menos otro integrante; no se hacen commits directos a esas ramas.

**Conventional Commits.** Los mensajes siguen el formato `<tipo>(<alcance>): <descripción>`, con los tipos `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `build`, `ci` y `chore`. El alcance corresponde al Bounded Context o al módulo afectado. Ejemplos:

```
feat(iam): add JWT authentication
fix(location): reject out-of-range coordinates
test(safety-case): add driver emergency integration test
build: add Dockerfile for container deployment
```

**Semantic Versioning.** Las versiones siguen el formato `MAJOR.MINOR.PATCH`. Mientras el producto no alcance su Release Review, las entregas son versiones `0.x.y`: `v0.1.0` para el Sprint 1 (TB1) y `v0.2.0` para el Sprint 2 (AV2). La versión `v1.0.0` corresponde al Release Review (TB2).

#### 4.1.3. Source Code Style Guide & Conventions

Todos los identificadores (paquetes, clases, métodos, variables, tablas y rutas) se nombran en inglés.

| Lenguaje o artefacto | Guía adoptada | Referencia |
|---|---|---|
| Java | Google Java Style Guide | https://google.github.io/styleguide/javaguide.html |
| HTML y CSS | Google HTML/CSS Style Guide | https://google.github.io/styleguide/htmlcssguide.html |
| JavaScript | Google JavaScript Style Guide | https://google.github.io/styleguide/jsguide.html |
| Kotlin | Kotlin Coding Conventions | https://kotlinlang.org/docs/coding-conventions.html |
| Gherkin (`.feature`) | Writing better Gherkin | https://cucumber.io/docs/bdd/better-gherkin/ |

La adopción se verifica en la revisión de cada Pull Request.

**Convenciones propias del backend.** Cada Bounded Context se organiza en cuatro capas: `domain`, `application`, `infrastructure` e `interfaces`. Los nombres siguen estos sufijos:

| Elemento | Convención | Ejemplo |
|---|---|---|
| Command | `<Verbo><Entidad>Command` | `CreateAlertCommand` |
| Query | `Get<Entidad>By<Criterio>Query` | `GetAlertByIdQuery` |
| Servicios de aplicación | `<Entidad>CommandService`, `<Entidad>QueryService` y su `Impl` | `AlertCommandServiceImpl` |
| Resource (DTO REST) | `<Entidad>Resource` | `AlertResource` |
| Assembler | `<Entidad>ResourceFromEntityAssembler` | `AlertResourceFromEntityAssembler` |
| Endpoints REST | `/api/v1/<recurso-en-plural-kebab-case>` | `/api/v1/bus-units` |
| Tablas y columnas | `snake_case` | `bus_unit`, `plate_number` |

#### 4.1.4. Software Deployment Configuration

El backend se empaqueta con Docker y se ejecuta en Railway junto a una base de datos MySQL administrada; la Landing Page se publica como sitio estático y la aplicación móvil se distribuye con Firebase App Distribution. Railway construye la imagen directamente desde el `Dockerfile` del repositorio y vuelve a desplegarla en cada push a la rama enlazada.

| Producto | Plataforma | Origen | Mecanismo de despliegue |
|---|---|---|---|
| Web Services | Railway (servicio construido desde el `Dockerfile`) | Repositorio del backend, rama `develop` | Integración con GitHub: Railway construye la imagen y despliega en cada push a la rama enlazada |
| Base de datos | Railway, servicio MySQL | — | El esquema lo crea Hibernate al iniciar la aplicación, y el arranque inicial crea la empresa y el primer supervisor |
| Landing Page | Render | Repositorio de la Landing Page | Hosting del despliegue para la landing page|
| Aplicación móvil | Firebase App Distribution | Repositorio de la aplicación móvil | Compilación del APK o AAB con Gradle y distribución a un grupo de testers *(se completa en TB2)* |

La API desplegada responde en `https://safebus-backend-production-cb4d.up.railway.app` y su documentación Swagger en `/swagger-ui.html`.

**La imagen del backend.** El `Dockerfile` tiene dos etapas: compila con Maven sobre `maven:3.9-eclipse-temurin-21` y ejecuta el JAR sobre `eclipse-temurin:21-jre`, con un usuario sin privilegios. La aplicación escucha en el puerto que Railway asigna mediante la variable `PORT`.

**Entornos del backend.**

| | Local | Producción |
|---|---|---|
| Perfil de Spring | por defecto (`dev`) | `prod` |
| Base de datos | H2 en archivo | MySQL administrado por Railway |
| Datos de ejemplo (seeders) | activos | desactivados |
| Origen de la configuración | `application.properties` y `application-dev.properties` | Variables del servicio en Railway |

**Variables de configuración del servicio.**

| Variable | Descripción |
|---|---|
| `SPRING_PROFILES_ACTIVE` | Perfil de Spring (`prod`) |
| `SPRING_DATASOURCE_URL` | URL JDBC del servicio MySQL, construida con las variables de ese servicio |
| `SPRING_DATASOURCE_USERNAME` | Usuario de la base de datos |
| `SPRING_DATASOURCE_PASSWORD` | Contraseña de la base de datos |
| `SAFEBUS_JWT_SECRET` | Secreto con el que se firman los tokens JWT (mínimo 32 caracteres) |
| `SAFEBUS_BOOTSTRAP_COMPANY` | Nombre de la empresa que se crea en el primer arranque |
| `SAFEBUS_BOOTSTRAP_SUPERVISOR_LOGIN` | Código del primer supervisor, creado solo si la base está vacía |
| `SAFEBUS_BOOTSTRAP_SUPERVISOR_PASSWORD` | Contraseña inicial de ese supervisor |
| `PORT` | Puerto de la aplicación, asignado por Railway |

Los secretos se configuran únicamente como variables del servicio y nunca se versionan en el repositorio. Con el perfil `prod`, la aplicación no arranca si falta `SAFEBUS_JWT_SECRET`, y si la base está vacía tampoco arranca sin las tres variables del arranque inicial.

**Pasos de despliegue del backend.** Se parte del repositorio del backend en GitHub y de una cuenta de Railway vinculada a GitHub.

1. **Crear el proyecto** en Railway y agregar un servicio **MySQL**.
2. **Crear el servicio del backend** con la opción *Deploy from GitHub repo*, eligiendo el repositorio del backend. En *Settings → Service Source* se indica la rama `develop`. Railway detecta el `Dockerfile` y construye la imagen.
3. **Definir las variables** de la tabla anterior en la pestaña *Variables* del servicio del backend. La URL JDBC y las credenciales se arman con las variables del servicio MySQL.
4. **Generar el dominio público** en *Settings → Networking*.
5. **Verificar el despliegue.** `GET /api/v1/health` debe responder 200; el inicio de sesión del supervisor del arranque inicial debe responder 200 con un token; un usuario de desarrollo (`sup-001`) debe responder 401, lo que confirma que el perfil `prod` está activo; y Swagger debe cargar en `/swagger-ui.html`. Los registros se consultan en *Deployments → View logs*.

Para publicar una nueva versión basta con integrar los cambios en la rama enlazada: cada push dispara una nueva construcción y un nuevo despliegue.

**Aplicación móvil.** El APK o AAB se carga a Firebase App Distribution, desde la consola o con `firebase appdistribution:distribute`, y se asigna a un grupo de testers que recibe la invitación por correo.

**Deployment Diagram (C4 Model).** El siguiente diagrama muestra cómo se distribuyen los contenedores de SafeBus sobre la infraestructura.

![deployment-diagram-v1.png](../docs/c4/deployment-diagram-v1.png)

---

## 4.2. Landing Page & Mobile Application Implementation

Esta sección registra la implementación de los productos de SafeBus por Sprint: la planificación, la distribución del trabajo, el Sprint Backlog y las evidencias de desarrollo, pruebas, ejecución, documentación de servicios, despliegue y colaboración. Los repositorios de producto pertenecen a la organización del equipo en GitHub y siguen las convenciones de la sección 4.1.2 (GitFlow, Conventional Commits y Semantic Versioning).

| Producto | Repositorio | Rama de integración |
|---|---|---|
| Web Services | https://github.com/upc-pre-202620-1acc0238-4939-dreamteam/safebus-backend | `develop` |
| Landing Page | https://github.com/upc-pre-202620-1acc0238-4939-dreamteam/safebus-landing | `develop` |
| Aplicación móvil | https://github.com/upc-pre-202620-1acc0238-4939-dreamteam/safebus-mobile | `develop` |


### 4.2.1. Sprint 1

El Sprint 1 construye la base sobre la que se apoyan las demás historias: el proyecto de Web Services, el acceso por rol (US16) y el registro de buses, rutas, conductores y asignaciones de turno (US13). Estas dos historias se adelantan en el orden del Product Backlog porque son dependencias de las historias de mayor valor: sin una cuenta autenticada y sin un turno asignado, el conductor no puede validar su turno (US01) ni activar una emergencia (US04). El Sprint incluye además la Landing Page (US14 y US15), considerada desde el primer Sprint en la sección 2.4.3.

#### 4.2.1.1. Sprint Planning 1

| Sprint # | Sprint 1 |
|----------|----------|
| **Date** | 30/09/2026 |
| **Time** | 8:00 PM |
| **Location** | Reunión virtual por Discord |
| **Prepared By** | Fernández Linares, Alvaro Sebastian |
| **Attendees** | Acuache Lucas, Mathias Joaquin, Arechaga Saavedra, Mathias Augusto, Delgado Arriola, Leonardo Sebastian, Espinoza Orrego, Valentino Andre, Fernández Linares, Alvaro Sebastian |
| **Sprint n-1 Review Summary** | N/A  |
| **Sprint n-1 Retrospective Summary** | N/A |
| **Sprint Goal** | Nuestro enfoque está en habilitar la base del servicio: el acceso por rol, el registro de buses, rutas y conductores, y la asignación de conductor, bus y ruta a un turno, junto con la Landing Page que presenta SafeBus a las empresas de transporte. Creemos que esto entrega a los supervisores la capacidad de registrar sus recursos y turnos de forma protegida, y a los representantes de empresa un medio para conocer el servicio y solicitar contacto. Esto se confirmará cuando un supervisor inicie sesión, registre un bus, una ruta y un conductor y cree una asignación de turno sin solapamientos mediante los Web Services documentados, y cuando la Landing Page publicada permita consultar la información del servicio y enviar una solicitud de contacto. |
| **Sprint Velocity** | 10 Story Points (estimada: al ser el primer Sprint no existe una velocidad histórica) |
| **Sum of Story Points** | 10 (US16: 3, US13: 3, US14: 2, US15: 2) |

**Historias seleccionadas para el Sprint.**

| User Story Id | Título | Story Points | Producto |
|---|---|---|---|
| US16 | Sign In and Sign Out by User Role | 3 | Web Services |
| US13 | Assign a Driver and Bus to a Route Shift | 3 | Web Services |
| US14 | Consult SafeBus Service Information | 2 | Landing Page |
| US15 | Submit a Company Contact Request | 2 | Landing Page |

El Sprint incluye también un conjunto de tareas técnicas sin Story Points (configuración del proyecto de Web Services, manejo de errores, documentación OpenAPI, empaquetado en Docker y despliegue), necesarias para que las historias puedan implementarse y publicarse.


#### 4.2.1.2. Aspect Leaders and Collaborators

Cada aspecto del Sprint tiene un líder (L), responsable de coordinar el trabajo y de integrar los cambios, y colaboradores (C) que aportan en ese aspecto.

| Team Member (Apellidos, Nombres) | GitHub Username | Landing Page | Web Services | Mobile Application UX/UI |
|-------------------------------------|--------------------|:---:|:---:|:---:|
| Acuache Lucas, Mathias Joaquin | MathiasA25 | C| — | L |
| Arechaga Saavedra, Mathias Augusto | MathZell | C | — | C |
| Delgado Arriola, Leonardo Sebastian | leodev77 | L | C | — |
| Espinoza Orrego, Valentino Andre | valentinoespinoza13 | C| — | C |
| Fernández Linares, Alvaro Sebastian | ORION-tech-c | — | L | — |

#### 4.2.1.3. Sprint Backlog 1

El Sprint Backlog descompone cada historia en tareas de hasta 6 horas. Las tareas sin historia asociada corresponden a la base técnica del proyecto de Web Services y al despliegue.

> URL público del Board: https://trello.com/invite/b/6ac31b86ef414ba1ccffcc9e/ATTI662ff4f0de4372693f4e82297df87b6451C57B66/safebus-sprint-1

| Sprint | US Id | US Title | Work-Item Id | Task Title | Description | Estimation (h) | Assigned To | Status |
|--------|-------|----------|----------------|-------------|--------------|------------------|---------------|--------|
| 1 | — | Web Services project setup | T01 | Generate and configure the Spring Boot project | Crear el proyecto con Java 21 y Maven, definir dependencias y los perfiles `dev`, `test` y `prod`. | 2 | Fernández Linares, Alvaro | Done |
| 1 | — | Web Services project setup | T02 | Shared error handling | Jerarquía de excepciones de dominio y `GlobalExceptionHandler` con respuestas `ProblemDetail` y código de error. | 3 | Fernández Linares, Alvaro | Done |
| 1 | — | Web Services project setup | T03 | Health check, CORS and OpenAPI | Endpoint de estado, filtro CORS y documentación Swagger UI con esquema Bearer. | 2 | Fernández Linares, Alvaro | Done |
| 1 | — | Web Services project setup | T04 | Docker image | `Dockerfile` multi-stage y `.dockerignore` para el despliegue en Azure. | 2 | Fernández Linares, Alvaro | Done |
| 1 | US16 | Sign In and Sign Out by User Role | T05 | UserAccount aggregate | Agregado `UserAccount`, enumeración `UserRole` y repositorio. | 3 | Fernández Linares, Alvaro | Done |
| 1 | US16 | Sign In and Sign Out by User Role | T06 | Account creation service | Creación de cuentas con hash BCrypt, longitud mínima de contraseña e `IamContextFacade` para otros contextos. | 3 | Fernández Linares, Alvaro | Done |
| 1 | US16 | Sign In and Sign Out by User Role | T07 | Sign-in service and JWT issuer | Autenticación con respuesta genérica ante credenciales inválidas y emisión de token JWT con rol y empresa. | 4 | Fernández Linares, Alvaro | Done |
| 1 | US16 | Sign In and Sign Out by User Role | T08 | Auth REST endpoints | `POST /api/v1/auth/sign-in` y `POST /api/v1/auth/sign-out`. | 3 | Fernández Linares, Alvaro | Done |
| 1 | US16 | Sign In and Sign Out by User Role | T09 | JWT resource server and role checks | Validación del token en cada solicitud y autorización por rol (respuestas 401 y 403). | 3 | Fernández Linares, Alvaro | Done |
| 1 | US16 | Sign In and Sign Out by User Role | T10 | IAM tests | Pruebas unitarias y de integración de cuentas, inicio de sesión y seguridad. | 4 | Fernández Linares, Alvaro | Done |
| 1 | US13 | Assign a Driver and Bus to a Route Shift | T11 | Fleet aggregates | Agregados `Company`, `Bus`, `Driver`, `Route` y `ShiftAssignment` con la regla de solapamiento. | 5 | Fernández Linares, Alvaro | Done |
| 1 | US13 | Assign a Driver and Bus to a Route Shift | T12 | Bus, route and driver services | Servicios y repositorios para registrar buses (con QR), rutas y conductores (con credencial QR y cuenta). | 4 | Fernández Linares, Alvaro | Done |
| 1 | US13 | Assign a Driver and Bus to a Route Shift | T13 | Shift assignment service | Validación de periodo, pertenencia a la empresa, recursos habilitados y solapamientos bajo concurrencia. | 5 | Fernández Linares, Alvaro | Done |
| 1 | US13 | Assign a Driver and Bus to a Route Shift | T14 | Fleet REST endpoints | `POST` de `/api/v1/buses`, `/routes`, `/drivers` y `/shift-assignments`, restringidos al rol supervisor. | 4 | Fernández Linares, Alvaro | Done |
| 1 | US13 | Assign a Driver and Bus to a Route Shift | T15 | Seed and bootstrap data | Datos de ejemplo para el perfil `dev` y creación de la primera empresa y supervisor en `prod`. | 2 | Fernández Linares, Alvaro | Done |
| 1 | US13 | Assign a Driver and Bus to a Route Shift | T16 | Fleet tests | Pruebas unitarias, de integración y de concurrencia de la asignación de turnos. | 6 | Fernández Linares, Alvaro | Done |
| 1 | US14 | Consult SafeBus Service Information | T17 | Landing sections | Secciones Home, How it works, Benefits, Fleet, Tools y Pricing según los mock-ups de la sección 3.1.3.2. | 6 | Delgado Arriola, Leonardo | Done |
| 1 | US14 | Consult SafeBus Service Information | T18 | Responsive layout and languages | Adaptación de 320 a 1440 px y páginas en inglés (`/en/`) y español (`/es/`). | 3 | Delgado Arriola, Leonardo | Done |
| 1 | US14 | Consult SafeBus Service Information | T19 | SEO meta tags and terms | Meta tags (title, description, author, robots, hreflang y Open Graph), `robots.txt`, `sitemap.xml` y páginas de términos en ambos idiomas. | 2 | Delgado Arriola, Leonardo | Done |
| 1 | US15 | Submit a Company Contact Request | T20 | Contact form | Formulario con validación de empresa, contacto, correo y consentimiento, y confirmación con referencia. | 3 | Delgado Arriola, Leonardo | Done |
| 1 | US15 | Submit a Company Contact Request | T21 | Contact request service | `POST /api/contact`: registro de la solicitud con identificador único de envío y referencia de recepción. | 4 | Delgado Arriola, Leonardo | Done |
| 1 | US14, US15 | Landing Page tests | T22 | Landing tests | Prueba de API del servicio de contacto y pruebas de navegador con verificación automática de accesibilidad. | 3 | Delgado Arriola, Leonardo | Done |
| 1 | — | Deployment | T23 | Deploy Web Services | Publicar la imagen en Azure Container Registry y ejecutarla en Azure App Service con MySQL. | 3 | Por asignar | To-do |
| 1 | — | Deployment | T24 | Deploy Landing Page | Publicar el sitio y su servicio de contacto en Azure. | 2 | Por asignar | To-do |

#### 4.2.1.4. Development Evidence for Sprint Review

Durante el Sprint se implementaron en el repositorio de Web Services la base compartida del proyecto, el Bounded Context de Identity & Access Management (paquete `iam`) y el de Fleet & Workforce Management (paquete `fleet`), cada uno organizado en las capas `domain`, `application`, `infrastructure` e `interfaces`. El trabajo se integró en `develop` mediante cuatro Pull Requests.

En el repositorio de la Landing Page se implementó el sitio en HTML, CSS y JavaScript sin framework, con un servidor Node.js que entrega las páginas y recibe las solicitudes de contacto. El contenido en inglés y español se define en `src/content.mjs`, el HTML se genera con `src/render.mjs`, los estilos aplican los tokens de la sección 3.1.1 en `src/styles.css`, el comportamiento del menú y del formulario está en `src/app.js`, y `server.mjs` almacena las solicitudes en una base de datos SQLite. La implementación se integró en `main` con el commit `e65cbb5`.

**Pulls integrados en `develop` (safebus-backend).**

| PR | Rama de origen | Merge Commit Id | Contenido | Integrado el |
|---|---|---|---|---|
| #1 | `feature/shared-project-setup` | `52baa04` | Proyecto Spring Boot generado | 03/10/2026 |
| #2 | `feature/shared-project-setup` | `fdcc020` | Configuración, manejo de errores, seguridad base, Swagger y Dockerfile | 03/10/2026 |
| #3 | `feature/iam-authentication` | `ba53b33` | Cuentas, inicio y cierre de sesión con JWT (US16) | 04/10/2026 |
| #4 | `feature/fleet-shift-assignment` | `bbe4c7f` | Buses, rutas, conductores y asignación de turnos (US13) | 04/10/2026 |

**Commits de implementación.**

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on |
|------------|--------|-----------|-------------------|------------------------|-----------------|
| safebus-backend | `main` | `15c8ad8` | Initial commit | — | 30/09/2026 |
| safebus-backend | `feature/shared-project-setup` | `26e9a3b` | chore: generate spring boot project | — | 03/10/2026 |
| safebus-backend | `feature/shared-project-setup` | `54cf4c7` | build(shared): update pom.xml and .gitignore for phase 0 | - Set version to 0.1.0-SNAPSHOT, name and description - Remove empty url, licenses, developers and scm blocks - Remove spring-boot-h2console dependency - Add springdoc-openapi-starter-webmvc-ui:3.1.1 | 03/10/2026 |
| safebus-backend | `feature/shared-project-setup` | `0949bf3` | chore(shared): configure application properties for dev and prod profiles | — | 03/10/2026 |
| safebus-backend | `feature/shared-project-setup` | `0f6d136` | feat(shared): add Clock bean and domain exception hierarchy | — | 03/10/2026 |
| safebus-backend | `feature/shared-project-setup` | `ee45b5b` | feat(shared): add GlobalExceptionHandler and CorsConfig | — | 03/10/2026 |
| safebus-backend | `feature/shared-project-setup` | `80153db` | feat(shared): add SecurityConfig (stateless) and HealthController | — | 03/10/2026 |
| safebus-backend | `feature/shared-project-setup` | `20e607e` | build(shared): add multi-stage Dockerfile and .dockerignore | — | 03/10/2026 |
| safebus-backend | `feature/shared-project-setup` | `b0ab320` | feat(shared): add custom-code constructor to domain exceptions | Code is now a field in DomainException; each subclass keeps a single-arg constructor with its default code and gains a two-arg (code, message) constructor for caller-supplied codes. | 03/10/2026 |
| safebus-backend | `feature/iam-authentication` | `fa18a6e` | chore(shared): add test properties, jwt.ttl, and @ActiveProfiles to base test | — | 04/10/2026 |
| safebus-backend | `feature/iam-authentication` | `8066fcc` | feat(shared): add UnauthorizedException (401) and its handler mapping | — | 04/10/2026 |
| safebus-backend | `feature/iam-authentication` | `32d9b18` | feat(shared): add AuthenticatedUser record and CurrentUserProvider | — | 04/10/2026 |
| safebus-backend | `feature/iam-authentication` | `a814232` | feat(iam): add UserRole, UserAccount aggregate, repository, and unit tests | — | 04/10/2026 |
| safebus-backend | `feature/iam-authentication` | `9bdda03` | feat(iam): add account creation service with BCrypt and password length rules | — | 04/10/2026 |
| safebus-backend | `feature/iam-authentication` | `0eecc91` | feat(iam): add sign-in service with timing-safe auth and JWT token issuer | — | 04/10/2026 |
| safebus-backend | `feature/iam-authentication` | `e5091e2` | feat(iam): add IamContextFacade as ACL for inter-context account creation | — | 04/10/2026 |
| safebus-backend | `feature/iam-authentication` | `79feba7` | feat(shared): replace SecurityConfig with JWT oauth2ResourceServer and method security | — | 04/10/2026 |
| safebus-backend | `feature/iam-authentication` | `3515fb7` | feat(iam): add sign-in and sign-out controllers with OpenAPI bearer scheme | — | 04/10/2026 |
| safebus-backend | `feature/iam-authentication` | `cf5199f` | feat(iam): add DevSeeder with SUP-001 and DRV-001 for dev profile | — | 04/10/2026 |
| safebus-backend | `feature/iam-authentication` | `31f9f90` | fix(iam): use default table name for UserAccount aggregate | — | 04/10/2026 |
| safebus-backend | `feature/iam-authentication` | `5557ddc` | refactor(iam): remove IfAbsent facade methods and guard seeder with existsByLoginId | — | 04/10/2026 |
| safebus-backend | `feature/iam-authentication` | `87de45b` | fix(iam): catch DataIntegrityViolationException on concurrent duplicate insert | — | 04/10/2026 |
| safebus-backend | `feature/iam-authentication` | `1df326b` | fix(iam): normalize loginId to lowercase on store and lookup | — | 04/10/2026 |
| safebus-backend | `feature/iam-authentication` | `dd6676a` | fix(iam): remove readOnly transaction from sign-in service | — | 04/10/2026 |
| safebus-backend | `feature/iam-authentication` | `9b92b70` | fix(shared): add CORS filter and restrict sign-in permit to POST method | — | 04/10/2026 |
| safebus-backend | `feature/iam-authentication` | `e3bf1a7` | chore(iam): remove feature files written without the real stories | — | 04/10/2026 |
| safebus-backend | `feature/iam-authentication` | `c1695f4` | fix(iam): count code points for minimum password length and add null guards | — | 04/10/2026 |
| safebus-backend | `feature/fleet-shift-assignment` | `a58f4ca` | feat(fleet): add Company aggregate and unit test | — | 04/10/2026 |
| safebus-backend | `feature/fleet-shift-assignment` | `aeed1d4` | feat(fleet): add ShiftAssignment aggregate with overlaps rule and unit tests | — | 04/10/2026 |
| safebus-backend | `feature/fleet-shift-assignment` | `0be2b6b` | feat(fleet): add QrCodeGenerator port, Bus aggregate, and unit tests | — | 04/10/2026 |
| safebus-backend | `feature/fleet-shift-assignment` | `5abe579` | feat(fleet): add Route aggregate and unit test | — | 04/10/2026 |
| safebus-backend | `feature/fleet-shift-assignment` | `1b63774` | feat(fleet): add CredentialGenerator port, Driver aggregate with TTL, and unit tests | — | 04/10/2026 |
| safebus-backend | `feature/fleet-shift-assignment` | `6255cda` | feat(fleet): add CreateBus application service, repositories, and unit tests | — | 04/10/2026 |
| safebus-backend | `feature/fleet-shift-assignment` | `3db87cf` | feat(fleet): add CreateRoute application service, repository, and unit test | — | 04/10/2026 |
| safebus-backend | `feature/fleet-shift-assignment` | `7559e01` | feat(fleet): add CreateDriver application service, repository, and atomicity tests | — | 04/10/2026 |
| safebus-backend | `feature/fleet-shift-assignment` | `8ef6b48` | feat(fleet): add CreateShiftAssignment service, repository, and overlap tests | — | 04/10/2026 |
| safebus-backend | `feature/fleet-shift-assignment` | `920a343` | feat(fleet): add BusController and integration test | — | 04/10/2026 |
| safebus-backend | `feature/fleet-shift-assignment` | `a585681` | feat(fleet): add RouteController and integration test | — | 04/10/2026 |
| safebus-backend | `feature/fleet-shift-assignment` | `f31c8ef` | feat(fleet): add ShiftAssignmentController and integration test | — | 04/10/2026 |
| safebus-backend | `feature/fleet-shift-assignment` | `c854042` | chore(fleet): replace IAM DevSeeder with FleetDevSeeder as ApplicationRunner | — | 04/10/2026 |
| safebus-backend | `feature/fleet-shift-assignment` | `4173f7d` | feat(fleet): add ProdBootstrap ApplicationRunner with missing-var guard and unit test | — | 04/10/2026 |
| safebus-backend | `feature/fleet-shift-assignment` | `ff5134b` | feat(fleet): add DriverController and integration test | — | 04/10/2026 |
| safebus-backend | `feature/fleet-shift-assignment` | `f69ac40` | fix(fleet): use READ_COMMITTED isolation in CreateShiftAssignmentCommandServiceImpl to prevent MySQL MVCC phantom overlap | — | 04/10/2026 |
| safebus-backend | `feature/fleet-shift-assignment` | `e85d695` | fix(fleet): set qr-credential-ttl default to P365D (Duration.parse accepts ISO-8601 period notation) | — | 04/10/2026 |
| safebus-landing | `main` | `e876136` | Initial commit | — | 30/09/2026 |
| safebus-landing | `main` | `e65cbb5` | feat: landing page implementation | — | 04/10/2026 |


#### 4.2.1.5. Testing Suite Evidence for Sprint Review

**Web Services.** La suite de pruebas del repositorio de Web Services se ejecuta con JUnit 5 y Spring Boot Test sobre una base de datos H2 en memoria (perfil `test`). Contiene **151 pruebas en 24 clases**: 54 pruebas unitarias, que verifican las reglas de los agregados y servicios sin levantar el contexto de Spring, y 97 pruebas de integración, que ejecutan los endpoints con MockMvc o los servicios con persistencia real.

| Tipo | Alcance | Clases de prueba | Pruebas |
|---|---|---|---:|
| Unit | Dominio `iam` | `UserAccountTest` | 11 |
| Unit | Dominio `fleet` | `CompanyTest`, `BusTest`, `DriverTest`, `RouteTest`, `ShiftAssignmentTest` | 33 |
| Unit | Servicios e infraestructura | `CreateBusCommandServiceTest`, `CreateRouteCommandServiceTest`, `UserAccountCommandServiceImplTest`, `ProdBootstrapTest`, `JwtConfigTest` | 10 |
| Integration | Base del proyecto y seguridad | `SafebusApplicationTests`, `Phase0IntegrationTests`, `SecurityIntegrationTest` | 17 |
| Integration | Servicios `iam` | `UserAccountCommandServiceTest`, `SignInCommandServiceTest` | 17 |
| Integration | API `iam` | `AuthControllerTest` | 14 |
| Integration | Servicios `fleet` | `CreateDriverCommandServiceTest`, `CreateShiftAssignmentCommandServiceTest` | 12 |
| Integration | API `fleet` | `BusControllerTest`, `RouteControllerTest`, `DriverControllerTest`, `ShiftAssignmentControllerTest`, `ShiftAssignmentConcurrencyTest` | 37 |
| | | **Total** | **151** |

Las pruebas de integración cubren los criterios de aceptación de las historias del Sprint:

| Historia | Escenario del criterio de aceptación | Pruebas que lo verifican |
|---|---|---|
| US16 | Scenario 1: Sign in with role-based credentials | `signIn_validCredentials_returns200WithAllFields`, `signIn_driverCredentials_returns200WithRoleDriver`, `signIn_caseInsensitiveLoginId_returns200` |
| US16 | Scenario 2: Reject invalid sign-in | `signIn_unknownLoginId_returns401WithCode`, `signIn_wrongPassword_returns401WithCode`, `signIn_disabledAccount_returns401WithCode`, `signIn_allFailureCases_returnIdenticalBody` |
| US16 | Scenario 3: Sign out (parte del servicio) | `signOut_validToken_returns204`, `signOut_noToken_returns401`, `signOut_expiredToken_returns401` |
| US13 | Scenario 1: Create a shift assignment | `createShiftAssignment_valid_returns201WithFields`, `createShiftAssignment_contiguous_returns201` |
| US13 | Scenario 2: Reject a conflicting or foreign assignment | `createShiftAssignment_driverOverlap_returns409`, `createShiftAssignment_busOverlap_returns409`, `createShiftAssignment_disabledDriver_returns422`, `createShiftAssignment_disabledBus_returns422`, `createShiftAssignment_company2SupervisorCannotUseCompany1Resources_returns422`, `ShiftAssignmentConcurrencyTest` |
| US14 | Scenario 2: Consult service terms and languages | `tests/browser.mjs`: páginas `/en/` y `/es/`, enlace a términos y cambio de idioma a `/es/terms/` con `lang="es-419"` |
| US15 | Scenario 1: Register a contact request | `tests/api.test.mjs`: respuesta 201 con referencia y hora de recepción; el reintento con el mismo identificador devuelve el mismo recibo, también después de reiniciar el servidor |
| US15 | Scenario 2: Reject invalid contact details | `tests/api.test.mjs`: respuesta 422 con los campos inválidos para empresa, nombre, correo y consentimiento. `tests/browser.mjs`: cuatro campos marcados como inválidos al enviar el formulario vacío |

La suite se ejecuta con el siguiente comando desde la raíz del repositorio:

```bash
./mvnw test
```

**Landing Page.** El repositorio de la Landing Page contiene dos conjuntos de pruebas, que utilizan bases de datos temporales o en memoria y no dependen de los datos del proyecto.

| Tipo | Archivo | Herramienta | Qué verifica |
|---|---|---|---|
| Integration (API) | `tests/api.test.mjs` | `node:test` | Servicio de contacto (US15): validación de campos, recibo con referencia, idempotencia por identificador de envío, persistencia tras reiniciar el servidor, rechazo de un identificador reutilizado con datos distintos (409), de orígenes ajenos (403) y de JSON inválido (400), ausencia de una ruta pública hacia los datos y límite de diez solicitudes nuevas por minuto. |
| Acceptance (UI) | `tests/browser.mjs` | Playwright y axe-core | Páginas en inglés y español a 320, 390, 768 y 1440 px sin desbordamiento horizontal; criterios automáticos WCAG 2.1 A y AA en escritorio y móvil; menú móvil con teclado (Escape); errores del formulario; reintento tras un fallo de red con el mismo identificador de envío; confirmación con referencia; páginas de términos; y texto ampliado al 200 %. |

Las pruebas se ejecutan con los siguientes comandos desde la raíz del repositorio:

```bash
npm test
npm run test:ui
```

Resultado de la ejecución sobre el commit `e65cbb5`:

```text
# Subtest: US15: validation, durable receipts, idempotency and private storage
ok 1 - US15: validation, durable receipts, idempotency and private storage
1..1
# tests 1
# pass 1
# fail 0
```

```text
PASS: EN/ES, 320–1440px, WCAG automated checks, menu/keyboard, contact errors + retry + receipt, terms, 200% text, no browser errors.
```

**Acceptance tests.** Los criterios de aceptación de las historias del Sprint se especifican en archivos `.feature` escritos en Gherkin: los de US16 y US13 en la ruta `src/test/resources/features/` del repositorio de Web Services, y los de US14 y US15 en la ruta `tests/features/` del repositorio de la Landing Page.

`us16-sign-in-and-sign-out-by-user-role.feature`

```gherkin
Feature: US16 - Sign In and Sign Out by User Role
  As a Registered User
  I want to sign in and sign out with the credentials for my driver, supervisor or passenger account
  So that I access my permitted operations and end access on the device

  Scenario Outline: Sign in with role-based credentials
    Given an active <role> has an account
    When the user submits valid account credentials
    Then SafeBus creates an authenticated session for the stored role "<role>"

    Examples:
      | role       |
      | driver     |
      | supervisor |

  Scenario Outline: Reject invalid sign-in
    Given <condition>
    When the user attempts sign-in
    Then SafeBus creates no authenticated session
    And SafeBus returns a generic sign-in failure

    Examples:
      | condition                            |
      | the account is disabled              |
      | the supplied login does not exist    |
      | the supplied password is not correct |

  Scenario: Sign out
    Given an authenticated user
    When the user signs out
    Then SafeBus confirms the sign-out
    And a later request without valid credentials is rejected
```

`us13-assign-a-driver-and-bus-to-a-route-shift.feature`

```gherkin
Feature: US13 - Assign a Driver and Bus to a Route Shift
  As a Fleet Supervisor
  I want to assign an existing driver and bus to a route and shift period
  So that the driver can validate the correct service and the company knows who is responsible

  Background:
    Given a supervisor is signed in for a company

  Scenario: Create a shift assignment
    Given the company has an enabled driver, bus and route with no overlapping assignment
    And a valid start and end period
    When the supervisor records the assignment
    Then SafeBus stores driver, bus, route, planned period and author
    And the assignment has the status "ASSIGNED"

  Scenario Outline: Reject a conflicting or foreign assignment
    Given <condition>
    When the supervisor submits the assignment
    Then SafeBus rejects the request and identifies "<reason>"
    And existing assignments are preserved

    Examples:
      | condition                                      | reason                  |
      | the driver has an overlapping assignment       | ASSIGNMENT_OVERLAP      |
      | the bus has an overlapping assignment          | ASSIGNMENT_OVERLAP      |
      | the driver or bus belongs to another company   | RESOURCE_NOT_IN_COMPANY |
      | the driver, bus or route is disabled           | RESOURCE_DISABLED       |
      | the end of the period is not after its start   | INVALID_PERIOD          |
```

`us14-consult-safebus-service-information.feature`

```gherkin
Feature: US14 - Consult SafeBus Service Information
  As a Transport Company Representative
  I want to consult the published SafeBus service information
  So that I understand its benefits and the service scope for my company

  Scenario: Explain both safety processes
    Given a representative requests the landing content
    When the site serves the service description
    Then the content explains the direct driver emergency
    And the content explains passenger requests with a three-passenger threshold in five minutes and company approval
    And the content shows the contact options

  Scenario Outline: Consult service terms and languages
    Given the representative requests the "<page>" page in "<language>"
    When the site serves the corresponding content
    Then the page is delivered in "<language>"

    Examples:
      | page  | language               |
      | home  | English                |
      | home  | Latin American Spanish |
      | terms | English                |
      | terms | Latin American Spanish |

  Scenario: Use English by default
    Given the representative opens the site without choosing a language
    When the site serves the home page
    Then the content is delivered in English
```

`us15-submit-a-company-contact-request.feature`

```gherkin
Feature: US15 - Submit a Company Contact Request
  As a Transport Company Representative
  I want to submit my company and contact details
  So that the SafeBus team can respond to my request for information or a demonstration

  Scenario: Register a contact request
    Given the representative supplies a company name, contact name, syntactically valid email and contact consent
    When SafeBus receives the contact request with a unique submission identifier
    Then SafeBus stores the request and receipt time
    And SafeBus returns a receipt reference

  Scenario: Retry with the same submission identifier
    Given a contact request was already registered with a submission identifier
    When SafeBus receives the same request with the same identifier
    Then SafeBus returns the same receipt reference

  Scenario Outline: Reject invalid contact details
    Given the contact request has <problem>
    When SafeBus validates the request
    Then SafeBus identifies the invalid field "<field>"
    And SafeBus stores no contact request

    Examples:
      | problem                  | field   |
      | no company name          | company |
      | no contact name          | name    |
      | an invalid email address | email   |
      | no contact consent       | consent |
```

**Commits de la suite de pruebas.**

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on |
|------------|--------|-----------|-------------------|------------------------|-----------------|
| safebus-backend | `feature/shared-project-setup` | `3cc7aa0` | test(shared): add phase 0 integration tests for health, security and exception mapping | — | 03/10/2026 |
| safebus-backend | `feature/shared-project-setup` | `e7cd2eb` | test(shared): prove caller-supplied exception code reaches JSON response | — | 03/10/2026 |
| safebus-backend | `feature/shared-project-setup` | `992f4b4` | test(shared): add validation failure test for GlobalExceptionHandler | — | 03/10/2026 |
| safebus-backend | `feature/shared-project-setup` | `8c441ef` | test(shared): add swagger tests and remove duplicate contextLoads | — | 03/10/2026 |
| safebus-backend | `feature/iam-authentication` | `ca9c82f` | test(iam): add security integration tests and update Phase0 to expect exact 401 | — | 04/10/2026 |
| safebus-backend | `feature/iam-authentication` | `8c3af59` | test(iam): fix disabled-account tests, add identical-body, wrong-issuer and jwt-secret tests | — | 04/10/2026 |
| safebus-backend | `feature/iam-authentication` | `a408457` | test(iam): add loginId lowercasing, password character-count, and null-input tests | — | 04/10/2026 |
| safebus-backend | `feature/iam-authentication` | `3272226` | test(iam): add driver sign-in and case-insensitive loginId integration tests | — | 04/10/2026 |
| safebus-backend | `feature/fleet-shift-assignment` | `f5c2bf2` | test(fleet): add concurrency test for overlapping shift assignment requests | — | 04/10/2026 |
| safebus-backend | `feature/fleet-shift-assignment` | `e56d3df` | test(fleet): add concurrency test under REPEATABLE_READ isolation to expose MySQL MVCC gap | — | 04/10/2026 |
| safebus-backend | `feature/fleet-shift-assignment` | `c55c8e5` | test(fleet): add missing coverage for foreign driver/route, non-existent ids, count invariants, and PASSENGER 403 | — | 04/10/2026 |
| safebus-backend | `feature/fleet-shift-assignment` | `b509436` | test(fleet): remove repeatable-read test that cannot reproduce MySQL on H2 | — | 04/10/2026 |
| safebus-landing | `main` | `e65cbb5` | feat: landing page implementation (incluye `tests/api.test.mjs` y `tests/browser.mjs`) | — | 04/10/2026 |

#### 4.2.1.6. Execution Evidence for Sprint Review

Al término del Sprint, los Web Services permiten ejecutar de extremo a extremo el flujo de configuración que realiza un supervisor antes de operar: iniciar sesión, registrar un bus, una ruta y un conductor, y asignarlos a un turno. La Landing Page presenta el servicio en inglés y español y registra solicitudes de contacto.

**Web Services.**

| # | Funcionalidad ejecutable | Resultado observable | Historia |
|---|---|---|---|
| 1 | Verificación de estado del servicio | `GET /api/v1/health` responde `{"status":"UP"}` sin autenticación. | — |
| 2 | Inicio de sesión por rol | Un supervisor o conductor obtiene un token Bearer con su rol y la hora de expiración. Las credenciales inválidas, las cuentas deshabilitadas y los usuarios inexistentes reciben la misma respuesta 401. | US16 |
| 3 | Cierre de sesión | El servicio confirma el cierre con 204; una solicitud sin token válido recibe 401. | US16 |
| 4 | Registro de bus | El supervisor registra una placa; el servicio la normaliza a mayúsculas y genera el código QR de la unidad. Una placa repetida recibe 409. | US13 |
| 5 | Registro de ruta | El supervisor registra nombre, origen y destino de la ruta. | US13 |
| 6 | Registro de conductor | El supervisor registra al conductor; el servicio crea su cuenta de acceso y su credencial QR con fecha de expiración. | US13 |
| 7 | Asignación de turno | El supervisor asigna conductor, bus y ruta a un periodo. El servicio rechaza periodos inválidos, recursos deshabilitados o de otra empresa (422) y solapamientos de conductor o bus (409). | US13 |
| 8 | Protección por rol | Un conductor o pasajero que intenta registrar recursos o asignaciones recibe 403. | US16, US13 |

**Ejecución local de los Web Services.** Con Java 21 instalado, el servicio se inicia desde la raíz del repositorio de Web Services. El perfil `dev` utiliza una base de datos H2 en archivo y carga una empresa, un supervisor, un conductor, un bus y una ruta de ejemplo, definidos en `FleetDevSeeder`.

```bash
./mvnw spring-boot:run
```

La documentación interactiva queda disponible en `https://safebus-backend-production-cb4d.up.railway.app/swagger-ui/index.html`.

<img src="../assets/swag-1.png" alt="Swagger-Grupos" width="720">


**Landing Page.**

| # | Vista o funcionalidad | Resultado observable | Historia |
|---|---|---|---|
| 1 | Página principal en inglés (`/en/`) y en español (`/es/`) | La raíz del sitio redirige a `/en/`. Cada página muestra las secciones Hero, How it works, Benefits, Fleet, Tools, Pricing, Contact y el pie de página. | US14 |
| 2 | How it works | Dos recorridos separados: la emergencia directa del conductor, sin formulario ni aprobación, y la solicitud del pasajero, que requiere tres pasajeros distintos en cinco minutos y la aprobación de la empresa. | US14 |
| 3 | Pricing | Precio desde S/ 99 por bus al mes, instalación incluida y 20 % de descuento desde tres buses. | US14 |
| 4 | Encabezado y navegación | Encabezado fijo con anclas a las secciones, selector EN / ES y botón Request a demo; en móvil, el menú se despliega y se cierra con la tecla Escape. | US14 |
| 5 | Términos | Páginas `/en/terms/` y `/es/terms/` con el alcance del servicio y el uso de datos. | US14 |
| 6 | Formulario de contacto | Al enviar el formulario vacío se marcan los cuatro campos obligatorios; con datos válidos se muestra la referencia de recepción y la hora. | US15 |

*Landing Page en inglés (`/en/`), vista de escritorio de 1440 px.*

<img src="../assets/landing-en.png" alt="Landing Page de SafeBus en inglés, vista de escritorio" width="720">

*Landing Page en español (`/es/`), vista de escritorio de 1440 px.*

<img src="../assets/landing-es.png" alt="Landing Page de SafeBus en español, vista de escritorio" width="720">

*Landing Page en móvil (390 px): inicio, menú desplegado, sección Pricing y formulario de contacto.*

<img src="../assets/landing-mov-1.png" alt="Landing Page de SafeBus en móvil: inicio, menú desplegado, precios y formulario de contacto">

<img src="../assets/landing-mov-2.png" alt="Landing Page de SafeBus en móvil: inicio, menú desplegado, precios y formulario de contacto">

<img src="../assets/landing-mov-3.png" alt="Landing Page de SafeBus en móvil: inicio, menú desplegado, precios y formulario de contacto">

*Formulario de contacto: validación de los campos obligatorios.*

<img src="../assets/landing-vali-2.png" alt="Formulario de contacto con los campos obligatorios marcados como inválidos">

*Formulario de contacto: solicitud registrada con su referencia de recepción.*

<img src="../assets/landing-vali.png" alt="Formulario de contacto con los campos obligatorios marcados como inválidos">


*Página de términos en español (`/es/terms/`).*

**Ejecución local de la Landing Page.** Con Node.js 24.14 o posterior, el sitio se compila y se inicia desde la raíz de su repositorio y queda disponible en `http://127.0.0.1:3000`:

```bash
npm ci
npm run build
npm start
```

#### 4.2.1.7. Services Documentation Evidence for Sprint Review

Los Web Services se documentan con OpenAPI mediante springdoc-openapi. Cada controlador declara su grupo (`@Tag`), el resumen de la operación (`@Operation`) y los códigos de respuesta (`@ApiResponse`); los endpoints protegidos utilizan el esquema de seguridad `bearerAuth` (JWT). Todas las rutas siguen la convención `/api/v1/<recurso-en-plural-kebab-case>` de la sección 4.1.3.

| Endpoint | Verbo HTTP | Sintaxis | Parámetros | Ejemplo Response |
|----------|-------------|----------|--------------|----------------------|
| Health check | GET | `/api/v1/health` | Ninguno. No requiere token. | `200 OK` `{"status":"UP"}` |
| Sign in | POST | `/api/v1/auth/sign-in` | Body: `loginId` (string), `password` (string). No requiere token. | `200 OK` `{"accessToken":"eyJ…","tokenType":"Bearer","role":"SUPERVISOR","expiresAt":"2026-10-05T10:15:00Z"}` |
| Sign out | POST | `/api/v1/auth/sign-out` | Header: `Authorization: Bearer <token>`. | `204 No Content` |
| Create a bus | POST | `/api/v1/buses` | Header: token de supervisor. Body: `plate` (string, máximo 15 caracteres). | `201 Created` `{"id":1,"plate":"ABC-123","qrCode":"0b9f6c1e-5d2a-4f7e-9c3b-1a2d3e4f5a6b","enabled":true}` |
| Create a route | POST | `/api/v1/routes` | Header: token de supervisor. Body: `name`, `origin`, `destination` (string). | `201 Created` `{"id":1,"name":"Main Route","origin":"Terminal Norte","destination":"Terminal Sur","enabled":true}` |
| Create a driver | POST | `/api/v1/drivers` | Header: token de supervisor. Body: `fullName`, `loginId`, `initialPassword` (string, mínimo 8 caracteres). | `201 Created` `{"id":2,"fullName":"Juan Pérez","loginId":"drv-002","qrCredential":"<token de 43 caracteres>","qrCredentialExpiresAt":"2027-10-04T22:15:00Z"}` |
| Create a shift assignment | POST | `/api/v1/shift-assignments` | Header: token de supervisor. Body: `driverId`, `busId`, `routeId` (number), `plannedStart`, `plannedEnd` (fecha y hora ISO-8601 en UTC). | `201 Created` `{"id":1,"driverId":1,"busId":1,"routeId":1,"plannedStart":"2026-10-05T10:00:00Z","plannedEnd":"2026-10-05T18:00:00Z","status":"ASSIGNED","createdByUserId":1,"createdAt":"2026-10-04T22:20:00Z"}` |

Los identificadores, tokens y fechas de los ejemplos son ilustrativos; la estructura corresponde a los recursos `SignInResponse`, `BusResource`, `RouteResource`, `DriverResource` y `ShiftAssignmentResource` del código.

**Respuestas de error.** Los errores se devuelven con el formato `ProblemDetail` y una propiedad `code` que identifica la causa:

```json
{
  "type": "about:blank",
  "title": "Conflict",
  "status": 409,
  "detail": "driver has an overlapping assignment",
  "instance": "/api/v1/shift-assignments",
  "code": "ASSIGNMENT_OVERLAP"
}
```

| Estado HTTP | `code` | Situación |
|---|---|---|
| 401 | `INVALID_CREDENTIALS` | Credenciales inválidas, cuenta deshabilitada o usuario inexistente. |
| 401 | — | Token ausente, expirado o inválido en un endpoint protegido. |
| 403 | — | El rol del token no es supervisor. |
| 409 | `PLATE_TAKEN` | La placa ya está registrada. |
| 409 | `LOGIN_ID_TAKEN` | El identificador de acceso del conductor ya está en uso. |
| 409 | `ASSIGNMENT_OVERLAP` | El conductor o el bus tienen una asignación que se solapa con el periodo. |
| 422 | `VALIDATION_FAILED` | Falta un campo obligatorio; la respuesta incluye la lista `errors`. |
| 422 | `PASSWORD_TOO_SHORT` | La contraseña inicial tiene menos de 8 caracteres. |
| 422 | `INVALID_PERIOD` | El fin del periodo no es posterior al inicio. |
| 422 | `RESOURCE_NOT_IN_COMPANY` | El conductor, bus o ruta no existe o pertenece a otra empresa. |
| 422 | `RESOURCE_DISABLED` | El conductor, bus o ruta está deshabilitado. |

**Servicio de contacto de la Landing Page.** La Landing Page expone un único servicio, implementado en su servidor Node.js y documentado en el `README.md` de su repositorio. No requiere autenticación y rechaza las solicitudes enviadas desde un origen distinto al del sitio (403).

| Endpoint | Verbo HTTP | Sintaxis | Parámetros | Ejemplo Response |
|----------|-------------|----------|--------------|----------------------|
| Submit a contact request | POST | `/api/contact` | Body (JSON): `submissionId` (UUID v4), `company` (string, máximo 120 caracteres), `name` (string, máximo 120 caracteres), `email` (string), `consent` (`true`). | `201 Created` `{"reference":"SB-2e0aac53-7de6-4d5f-bde9-708c2253e3bb","receivedAt":"2026-10-05T03:02:33.112Z"}` |

| Estado HTTP | Situación | Ejemplo Response |
|---|---|---|
| 200 | Reintento con el mismo `submissionId` y los mismos datos: se devuelve el mismo recibo. | `{"reference":"SB-2e0aac53-7de6-4d5f-bde9-708c2253e3bb","receivedAt":"2026-10-05T03:02:33.112Z"}` |
| 409 | El `submissionId` ya se utilizó con datos distintos. | `{"error":"Submission identifier already used"}` |
| 422 | Falta un dato obligatorio, el correo no es válido o no hay consentimiento; no se almacena la solicitud. | `{"error":"Invalid contact details","fields":["company","email","consent"]}` |
| 429 | Más de diez solicitudes nuevas por minuto desde la misma dirección. | `{"error":"Please retry later"}` |

URL del repositorio de Web Services: https://github.com/upc-pre-202620-1acc0238-4939-dreamteam/safebus-backend

URL del repositorio de la Landing Page: https://github.com/upc-pre-202620-1acc0238-4939-dreamteam/safebus-landing

URL de la documentación desplegada: https://safebus-backend-production-cb4d.up.railway.app/swagger-ui/index.html

#### 4.2.1.8. Software Deployment Evidence for Sprint Review

El despliegue sigue el procedimiento de la sección 4.1.4. Durante el Sprint se dejó preparado en el repositorio de Web Services todo lo necesario para publicar el servicio como contenedor, y en el repositorio de la Landing Page, la compilación del sitio y la configuración de su servidor.

**Web Services.**

| Elemento | Ubicación en el repositorio | Commit Id |
|---|---|---|
| Imagen Docker multi-stage (compilación con Maven y ejecución con JRE 21, usuario sin privilegios, puerto 8080) | `Dockerfile` y `.dockerignore` | `20e607e` |
| Perfiles `dev` y `prod`; el perfil `prod` toma la base de datos y el secreto JWT de variables de entorno | `application.properties` y `application-prod.properties` | `0949bf3` |
| Creación de la primera empresa y supervisor en producción a partir de las variables `SAFEBUS_BOOTSTRAP_*`, con verificación de variables faltantes | `ProdBootstrap` | `4173f7d` |
| Filtro CORS configurable con `APP_CORS_ALLOWED_ORIGINS` | `CorsConfig` | `ee45b5b`, `9b92b70` |

**Landing Page.**

| Elemento | Ubicación en el repositorio | Commit Id |
|---|---|---|
| Compilación del sitio en la carpeta `dist`: páginas en inglés y español, términos, estilos, fuentes locales, `robots.txt` y `sitemap.xml` | `scripts/build.mjs` (`npm run build`) | `e65cbb5` |
| Servidor que entrega el sitio y recibe las solicitudes de contacto; requiere Node.js 24.14 o posterior | `server.mjs` (`npm start`) | `e65cbb5` |
| Variables de entorno: `SITE_URL` (dominio para las URL canónicas y el sitemap), `HOST`, `PORT` y `DATA_FILE` (archivo SQLite de las solicitudes) | `README.md` | `e65cbb5` |

El formulario de contacto depende del servidor Node.js: publicar únicamente la carpeta `dist` en un hosting estático muestra el sitio, pero no registra solicitudes. El archivo SQLite debe guardarse en un almacenamiento persistente y privado.

### 4.2.2. Sprint 2

#### 4.2.2.1. Sprint Planning 2

En esta sección se especifican los acuerdos y parámetros fundamentales establecidos durante la sesión de planificación del Sprint 2. El equipo analizó los resultados de la entrega previa y organizó el trabajo requerido para materializar las funcionalidades críticas de seguridad, telemetría y ciclo de viaje en las aplicaciones móviles y el backend. A continuación, se presenta el cuadro de resumen del Sprint Planning Meeting:

| Sprint # | Sprint 2 |
|---|---|
| **Date** | 2026-09-07 |
| **Time** | 19:00 - 21:00 |
| **Location** | Sesión virtual sincrónica vía Google Meet / Discord |
| **Prepared By** | Espinoza Orrego, Valentino Andre |
| **Attendees** | Acuache Lucas, Mathias Joaquin / Arechaga Saavedra, Mathias Augusto / Delgado Arriola, Leonardo Sebastian / Espinoza Orrego, Valentino Andre / Fernández Linares, Alvaro Sebastian |
| **Sprint 1 Review Summary** | Durante la sesión de revisión del Sprint 1, el equipo evidenció la publicación del Landing Page institucional en Azure Static Web Apps, la infraestructura de control de versiones con GitFlow y la arquitectura base del backend en Spring Boot desplegada al 70%, incluyendo los endpoints iniciales de Identity & Access Management (IAM) y la resolución de las Spike Stories técnicas de telemetría y flujo de conteo de pasajeros (US21 y US22). El Product Owner evaluó favorablemente el avance de la infraestructura base y recomendó concentrar el Sprint 2 en la interactividad operativa móvil y en el flujo crítico de emergencias en tiempo real. |
| **Sprint n-1 Retrospective Summary** | En la retrospectiva del Sprint 1, el equipo reconoció como fortalezas la rápida adopción del modelado táctico de Domain-Driven Design (DDD) y el apego a las convenciones de estilo de código (Google Java Style Guide y Kotlin Coding Conventions). Como áreas de mejora para el trabajo colaborativo, se acordó concertar los contratos de DTO y esquemas JSON entre el frontend móvil y el backend antes de iniciar la codificación de las interfaces, incrementar la frecuencia de integración en ramas de características (*feature branches*) para prevenir discrepancias en las revisiones de Pull Requests, y diseñar las pruebas automatizadas BDD en paralelo a la lógica de negocio. |
| **Sprint Goal** | **Our focus is on** delivering the core emergency response, real-time bus telemetry, and passenger journey verification features across the mobile applications and the public backend services.<br><br>**We believe it delivers** immediate panic protection for drivers, verifiable incident reporting for passengers, and real-time operational response capabilities for transport fleet supervisors.<br><br>**This will be confirmed when** a driver can trigger an immediate Critical emergency alert without approval, passengers can verify a bus unit via QR and submit threshold-eligible incident requests with photo evidence, and fleet supervisors can monitor live bus coordinates and manage safety cases through 100% publicly documented RESTful services. |
| **Sprint Velocity** | 34 Story Points |
| **Sum of Story Points** | 34 Story Points |

#### 4.2.2.2. Aspect Leaders and Collaborators

Para optimizar la coordinación y efectividad durante el desarrollo del Sprint 2, el equipo formalizó la Leadership-and-Collaboration Matrix (LACX). Cada aspecto técnico y funcional cuenta con un integrante designado como Líder (L), responsable de velar por la coherencia técnica y el cumplimiento de los criterios de aceptación, y Colaboradores (C), encargados de apoyar en la codificación, revisión cruzada de código y pruebas automatizadas:

* **Aspecto 1: Driver Safety & Location (US03, US04):** Desarrollo de la interfaz nativa del conductor, botón de pánico de activación inmediata sin sonido ni vibración, almacenamiento local SQLite y captura de telemetría GPS en segundo plano.
* **Aspecto 2: Passenger Identity & QR Journey (US06, US23, US24):** Formulario de registro con captura facial, módulo de escaneo de QR de la unidad con cámara y lógica de detección de alejamiento geográfico (>100 m durante 60 s).
* **Aspecto 3: Passenger Panic & Threshold Management (US08):** Envío de solicitudes de pánico con mensaje y fotografía del incidente, y lógica de agregación temporal (umbral de 3 pasajeros en 5 minutos) en el backend.
* **Aspecto 4: Telemetry Services & Event Dispatch (US18, US20):** Implementación de los controladores RESTful de geolocalización, persistencia en base de datos y canal de notificaciones en tiempo real vía WebSockets hacia la central de operaciones.

| Team Member (Apellidos, Nombres) | GitHub Username | Driver Safety & Location (US03, US04) | Passenger Identity & QR Journey (US06, US23, US24) | Passenger Panic & Threshold Management (US08) | Telemetry Services & Event Dispatch (US18, US20) |
|---|---|:---:|:---:|:---:|:---:|
| **Delgado Arriola, Leonardo Sebastian** | `leodev77` | **L** | C | C | C |
| **Acuache Lucas, Mathias Joaquin** | `MathiasA25` | C | **L** | C | C |
| **Arechaga Saavedra, Mathias Augusto** | `MathZell` | C | C | **L** | C |
| **Espinoza Orrego, Valentino Andre** | `valentinoespinoza13` | C | C | C | **L** |
| **Fernández Linares, Alvaro Sebastian** | `ORION-tech-c` | C | C | **L** | C |

#### 4.2.2.3. Sprint Backlog 2

El Sprint Backlog del Sprint 2 reúne las historias de usuario priorizadas del Product Backlog orientadas al núcleo operativo de SafeBus: el despacho de emergencias críticas del conductor, la transmisión telemática de la flota en ruta, el registro seguro de pasajeros y el envío de solicitudes con evidencia fotográfica. A continuación, se presenta la referencia al tablero de gestión ágil y la descomposición técnica de cada historia de usuario en tareas de desarrollo, pruebas e integración:

> **URL público del Board de seguimiento (Trello):** `https://trello.com/invite/b/6ac32d61316f0c5c269e14f4/ATTIc604fd2b7f698e3f59998f368cfc62adE8A4AB52/sprint-backlog-2`

<div align="center">
  <img src="../docs/insights/sprint2-board.png" alt="Board de seguimiento del Sprint 2"/>
  <p><i>Tablero de control de estado del Sprint 2</i></p>
</div>

| Sprint # | Sprint 2 | | | | | | | |
|:---:|:---:|---|:---:|---|---|:---:|:---:|:---:|
| **User Story Id** | **User Story Title** | **Work-Item / Task Id** | **Task Title** | **Description** | **Estimation (Hours)** | **Assigned To** | **Status** | |
| **US04** | Trigger an Immediate Driver Emergency Alert | TSK-04-01 | Driver Panic Button UI | Implementar botón de pánico en Jetpack Compose con activación inmediata y sin sonido ni vibración | 5 | Delgado Arriola, Leonardo Sebastian | Done |
| | | TSK-04-02 | Local Offline Alert Persistence | Configurar encolamiento persistente en SQLite local para alertas activadas sin cobertura de red | 6 | Delgado Arriola, Leonardo Sebastian | Done |
| | | TSK-04-03 | Backend Driver Emergency Ingestion | Desarrollar endpoint `POST /api/v1/emergencies/driver` con prioridad Critical y registro de hora de activación | 6 | Espinoza Orrego, Valentino Andre | Done |
| **US03** | Share Bus Location During an Active Shift | TSK-03-01 | Background Location Collection Service | Implementar servicio en segundo plano con `FusedLocationProviderClient` para muestreo cada 30 segundos | 7 | Delgado Arriola, Leonardo Sebastian | Done |
| | | TSK-03-02 | Location Queue & Sync | Implementar sincronización asíncrona de lotes de coordenadas retenidas hacia el backend | 5 | Fernández Linares, Alvaro Sebastian | Done |
| **US18** | Provide Bus Location for Monitoring and Journey Completion | TSK-18-01 | Ingest & Query Location REST Endpoints | Implementar controladores `POST /api/v1/trips/{tripId}/locations` y `GET /api/v1/buses/{busId}/location/latest` | 6 | Espinoza Orrego, Valentino Andre | Done |
| | | TSK-18-02 | Location Entity & Spatial Indexing | Mapear entidades JPA para lecturas de coordenadas con validación de precisión y marcas de tiempo | 4 | Acuache Lucas, Mathias Joaquin | Done |
| **US23** | Register a Passenger Account with DNI and Face Photo | TSK-23-01 | Passenger Registration Form UI | Construir formulario de registro móvil con validación de DNI de 8 dígitos y políticas de contraseña | 5 | Acuache Lucas, Mathias Joaquin | Done |
| | | TSK-23-02 | Face Photo Capture & Validation | Integrar selector/cámara con validación de formato JPEG/PNG y tamaño máximo de 5 MB | 6 | Acuache Lucas, Mathias Joaquin | Done |
| | | TSK-23-03 | Backend Registration & Duplicate DNI Guard | Desarrollar servicio `POST /api/v1/passengers/register` con almacenamiento privado y prevención de duplicados | 6 | Espinoza Orrego, Valentino Andre | Done |
| **US06** | Verify a Bus and Start a Passenger Journey | TSK-06-01 | QR Scanner Screen | Integrar lector de códigos QR mediante CameraX para lectura de credencial y validación de unidad | 6 | Arechaga Saavedra, Mathias Augusto | Done |
| | | TSK-06-02 | Journey Association Service | Desarrollar endpoint `POST /api/v1/journeys` que valida turno activo del bus y vincula viaje a la cuenta | 5 | Fernández Linares, Alvaro Sebastian | Done |
| **US08** | Submit a Passenger Panic Request with Message and Photo | TSK-08-01 | Passenger Panic Request UI | Diseñar formulario de reporte con captura fotográfica obligatoria de evidencia y mensaje descriptivo | 7 | Arechaga Saavedra, Mathias Augusto | Done |
| | | TSK-08-02 | Multipart Evidence Upload | Implementar transmisión de datos y archivo de evidencia fotográfica hacia el servicio de almacenamiento | 6 | Fernández Linares, Alvaro Sebastian | Done |
| | | TSK-08-03 | Backend Group Threshold Window Service | Desarrollar regla de agregación de solicitudes: umbral de 3 pasajeros distintos en ventana de 5 minutos | 9 | Espinoza Orrego, Valentino Andre | Done |
| **US20** | Deliver Driver Emergencies and Passenger Review Notifications | TSK-20-01 | WebSocket Notification Broker | Configurar broker STOMP / WebSocket en Spring Boot para despacho en tiempo real al panel supervisor | 7 | Espinoza Orrego, Valentino Andre | Done |
| | | TSK-20-02 | Supervisor Notification Listener | Implementar cliente de suscripción a eventos de alerta para actualización en vivo de casos de emergencia | 5 | Arechaga Saavedra, Mathias Augusto | Done |
| **Task General** | Constraint de Proyecto | TSK-GEN-01 | OpenAPI Documentation & Deployment Update | Actualizar documentación de endpoints en Swagger UI y verificar el pipeline de despliegue en Azure Container Registry | 5 | Espinoza Orrego, Valentino Andre | Done |

#### 4.2.2.4. Development Evidence for Sprint Review

Durante el desarrollo del Sprint 2, el equipo concentró sus esfuerzos de implementación en materializar el núcleo operativo de la solución en los repositorios de Web Services (`safebus-backend`) y de la aplicación móvil (`safebus-mobile`). Los avances abarcan la implementación de la capa de dominio y servicios de aplicación para la gestión de emergencias del conductor con prioridad crítica (Bounded Context *Safety Case Management*), la ingesta y consulta telemática de coordenadas GPS de las unidades en ruta (*Trip & Location Tracking*), la activación de turnos y vinculación con conductores (*Fleet & Workforce Management*), y los prototipos de interfaz de usuario para el flujo móvil. Todo el trabajo fue gestionado aplicando el flujo GitFlow en ramas de características y mensajes estandarizados bajo Conventional Commits.

A continuación, se presenta la relación de commits de implementación registrados durante el sprint:

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on |
|---|---|:---:|---|---|:---:|
| `upc-pre-202620-1acc0238-4939-dreamteam/safebus-backend` | `feature/safetycase-driver-emergency` | `83699ba` | `feat(safetycase): add DriverEmergencyController with integration tests` | Expose REST endpoints to trigger and retrieve driver emergencies with Critical priority. | 05/10/2026 |
| `upc-pre-202620-1acc0238-4939-dreamteam/safebus-backend` | `feature/safetycase-driver-emergency` | `c1c5647` | `feat(safetycase): add EmergencyAttentionController with integration tests` | Implement emergency attention tracking controllers for supervisors to start and close cases. | 05/10/2026 |
| `upc-pre-202620-1acc0238-4939-dreamteam/safebus-backend` | `feature/safetycase-driver-emergency` | `fb4f241` | `feat(safetycase): add CloseEmergency command service with tests` | Implement application command handler and domain logic to transition emergency state to closed. | 05/10/2026 |
| `upc-pre-202620-1acc0238-4939-dreamteam/safebus-backend` | `feature/safetycase-driver-emergency` | `6000c6b` | `feat(safetycase): add StartAttention command service with tests` | Record start of company emergency handling and assign supervisor identifier. | 05/10/2026 |
| `upc-pre-202620-1acc0238-4939-dreamteam/safebus-backend` | `feature/safetycase-driver-emergency` | `3ba3f2c` | `feat(safetycase): add GetDriverEmergency query service with tests` | Provide application query to fetch driver emergency details by identifier. | 05/10/2026 |
| `upc-pre-202620-1acc0238-4939-dreamteam/safebus-backend` | `feature/safetycase-driver-emergency` | `82bb4e3` | `feat(safetycase): add EmergencyRepository and CreateDriverEmergency service with tests` | Persist driver emergencies ensuring critical severity and active state upon creation. | 05/10/2026 |
| `upc-pre-202620-1acc0238-4939-dreamteam/safebus-backend` | `feature/safetycase-driver-emergency` | `e77bd95` | `feat(safetycase): add Emergency aggregate with enums and unit tests` | Model Emergency domain aggregate root, EmergencySeverity, EmergencyStatus and state transitions. | 05/10/2026 |
| `upc-pre-202620-1acc0238-4939-dreamteam/safebus-backend` | `feature/trip-location` | `b6f7459` | `feat(trip): add VehicleLocationController with integration tests` | Expose REST endpoints to query latest vehicle location by bus identifier. | 05/10/2026 |
| `upc-pre-202620-1acc0238-4939-dreamteam/safebus-backend` | `feature/trip-location` | `67d9269` | `feat(trip): add LocationEventController with integration tests` | Expose location telemetry ingestion endpoint to register periodic GPS samples. | 05/10/2026 |
| `upc-pre-202620-1acc0238-4939-dreamteam/safebus-backend` | `feature/trip-location` | `c1e39d5` | `feat(trip): add GetBusLocation service, passenger journey port and placeholder` | Provide location query service for supervisor dashboard and journey distance validation. | 05/10/2026 |
| `upc-pre-202620-1acc0238-4939-dreamteam/safebus-backend` | `feature/trip-location` | `6a98b3f` | `feat(trip): add RecordLocationEvent services and repositories for US18` | Persist periodic bus GPS readings with accuracy and capture timestamp verification. | 05/10/2026 |
| `upc-pre-202620-1acc0238-4939-dreamteam/safebus-backend` | `feature/trip-location` | `0ce5f2a` | `feat(trip): add VehicleLocation aggregate with unit tests` | Model VehicleLocation aggregate to track latest coordinate and sample freshness state. | 05/10/2026 |
| `upc-pre-202620-1acc0238-4939-dreamteam/safebus-backend` | `feature/trip-location` | `90f403a` | `feat(trip): add LocationEvent aggregate with unit tests` | Model immutable LocationEvent entity for audit logging of bus route breadcrumbs. | 05/10/2026 |
| `upc-pre-202620-1acc0238-4939-dreamteam/safebus-backend` | `feature/trip-location` | `a102321` | `feat(shared): add GeoPoint embeddable with unit tests` | Create reusable GeoPoint value object with latitude, longitude and distance calculation. | 05/10/2026 |
| `upc-pre-202620-1acc0238-4939-dreamteam/safebus-backend` | `feature/trip-shift-activation` | `93dcf6c` | `feat(trip): add TripContextFacade with ShiftInfo and findShiftById` | Expose outbound facade for cross-context shift validation and driver association. | 05/10/2026 |
| `upc-pre-202620-1acc0238-4939-dreamteam/safebus-backend` | `feature/trip-shift-activation` | `e93fee6` | `feat(fleet): add findDriverByUserAccountId and findBusCompanyId to facade` | Provide lookup operations to link authenticated IAM user with fleet driver profile. | 05/10/2026 |
| `upc-pre-202620-1acc0238-4939-dreamteam/safebus-mobile` | `main` | `3e19095` | `feat: first ui demo implementation` | Initial layout and core mobile user interface screens for driver and passenger flows. | 05/10/2026 |

#### 4.2.2.5. Testing Suite Evidence for Sprint Review

En esta sección se detalla el conjunto de pruebas unitarias, de integración y de aceptación automatizadas construidas para verificar el comportamiento de los Web Services del backend, garantizando el cumplimiento de los criterios de aceptación de las historias de usuario del Sprint 2. El equipo implementó una estrategia de pruebas multinivel utilizando JUnit 5 y Spring Boot Test para la lógica interna y controladores REST, junto con el enfoque Behavior-Driven Development (BDD) mediante Cucumber y especificaciones ejecutables en lenguaje Gherkin.

##### Relación de Pruebas Diseñadas

* **Pruebas Unitarias (Unit Tests):**
  * `EmergencyTest`: Evalúa la creación de la raíz de agregado `Emergency`, la asignación obligatoria de severidad `CRITICAL` para activaciones de conductores, la inicialización en estado `ACTIVE`, y la prohibición de transiciones inválidas de estado (e.g., intentar iniciar atención sobre una emergencia previamente cerrada).
  * `VehicleLocationTest` & `LocationEventTest`: Verifican la inmutabilidad de los eventos de telemetría, el cálculo de vigencia de las muestras de coordenadas GPS y las reglas de orden temporal.
  * `GeoPointTest`: Valida el objeto de valor `GeoPoint`, comprobando la validación de rango de latitud (-90 a 90) y longitud (-180 a 180), así como la fórmula de distancia geodésica (Haversine).

* **Pruebas de Integración (Integration Tests & Concurrency):**
  * `DriverEmergencyControllerTest`: Verifica el ciclo de vida completo del endpoint `POST /api/v1/driver-emergencies`, comprobando la persistencia en base de datos H2 en memoria, el retorno de código HTTP 201 Created y la correspondencia de los campos de respuesta (`id`, `status`, `priority`, `activatedAt`, `receivedAt`).
  * `EmergencyAttentionControllerTest`: Evalúa la operación `POST /api/v1/emergencies/{id}/start-attention`, comprobando la asignación del supervisor responsable, el cambio de estado a `IN_PROGRESS` y el control de acceso multitenant entre diferentes empresas.
  * `VehicleLocationControllerTest` & `LocationEventControllerTest`: Prueban la ingesta masiva de telemetría y la consulta de la última coordenada conocida de una unidad de transporte.
  * Pruebas de concurrencia: Evalúan el bloqueo optimista y la integridad transaccional ante solicitudes simultáneas de atención y eventos de geolocalización de alta frecuencia.

##### Pruebas de Aceptación BDD (Archivos `.feature` en Gherkin)

Las pruebas de aceptación fueron redactadas en archivos `.feature` bajo la sintaxis Given-When-Then, enlazadas directamente con las historias de usuario correspondientes:

###### Archivo: `safetycase-driver-emergency.feature` (Relacionado con US04)
Ruta: `src/test/resources/features/safetycase-driver-emergency.feature`

```gherkin
Feature: Driver Emergency (US04)

  # US04 S1 – Driver with an active shift creates an emergency
  Scenario: Driver creates a new emergency with coordinates
    Given a driver has an active shift
    When POST /api/v1/driver-emergencies with a valid UUID id, shiftId, activatedAt and coordinates
    Then the response status is 201
    And the response body contains id, status "ACTIVE", priority "CRITICAL", activatedAt, receivedAt

  Scenario: Driver creates a new emergency without coordinates
    Given a driver has an active shift
    When POST /api/v1/driver-emergencies with a valid UUID id, shiftId, activatedAt and no coordinates
    Then the response status is 201
    And the stored emergency has a null location

  # US04 S2 – Offline-queued emergency and idempotent retry
  Scenario: Emergency with an old activatedAt is accepted and stores both timestamps
    Given a driver has an active shift
    When POST /api/v1/driver-emergencies with activatedAt set to an hour in the past
    Then the response status is 201
    And the stored activatedAt differs from receivedAt

  Scenario: Identical retry of an already-stored emergency returns 200 and one row
    Given a driver has already created an emergency with a given id and payload
    When POST /api/v1/driver-emergencies with the same id and the same payload
    Then the response status is 200
    And the response body contains the same id
    And the database still contains exactly one emergency row
```

###### Archivo: `safetycase-emergency-attention.feature` (Relacionado con US10)
Ruta: `src/test/resources/features/safetycase-emergency-attention.feature`

```gherkin
Feature: Emergency Attention (US10)

  # US10 S1 – Supervisor starts attention on a driver emergency
  Scenario: Supervisor of the same company starts attention
    Given an ACTIVE emergency belonging to company C
    When POST /api/v1/emergencies/{id}/start-attention with a supervisor JWT for company C
    Then the response status is 200
    And the response body contains id, status "IN_PROGRESS", responsibleSupervisorId, attentionStartedAt
    And the stored emergency has status IN_PROGRESS

  Scenario: Starting attention twice returns INVALID_TRANSITION
    Given an emergency is already IN_PROGRESS
    When POST /api/v1/emergencies/{id}/start-attention again with the same supervisor
    Then the response status is 409
    And the response code is "INVALID_TRANSITION"
    And the stored status and responsibleSupervisorId are unchanged
```

##### Repositorio de Pruebas y Commits de Testing

> **Repositorio oficial de especificaciones BDD (Acceptance Criteria):** `https://github.com/upc-pre-202620-1acc0238-4939-dreamteam/Acceptance-Criteria`  
> **Ruta en backend para suite de pruebas automatizadas:** `https://github.com/upc-pre-202620-1acc0238-4939-dreamteam/safebus-backend/tree/develop/src/test`

A continuación, se presenta la tabla con los commits específicos de pruebas automatizadas registrados durante el sprint:

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on |
|---|---|:---:|---|---|:---:|
| `upc-pre-202620-1acc0238-4939-dreamteam/safebus-backend` | `feature/safetycase-driver-emergency` | `53f1f6c` | `test(safetycase): add Gherkin feature files for US04 and US10` | Add BDD feature specifications and step definitions for driver emergency triggers and supervisor approvals. | 05/10/2026 |
| `upc-pre-202620-1acc0238-4939-dreamteam/safebus-backend` | `feature/safetycase-driver-emergency` | `bcc5afc` | `test(safetycase): add concurrency tests for emergency creation and attention` | Verify thread safety and optimistic locking on concurrent emergency status transitions. | 05/10/2026 |
| `upc-pre-202620-1acc0238-4939-dreamteam/safebus-backend` | `feature/trip-location` | `867d9c0` | `test(trip): add concurrency tests for location event recording` | Ensure consistent ingestion order and database integrity under high-frequency location streams. | 05/10/2026 |

#### 4.2.2.6. Execution Evidence for Sprint Review

Durante el Sprint 2, el equipo completó la implementación y verificación funcional de las interfaces móviles clave para los roles de Conductor (*Driver*), Pasajero (*Passenger*) y Supervisor de flota (*Supervisor*), correspondientes a las historias de usuario prioritarias del sprint (US03, US04, US06, US08, US18, US20 y US23). A continuación, se detallan los flujos implementados y su correlación con la arquitectura y criterios de aceptación:

##### 1. Flujo de Seguridad y Emergencia del Conductor (US03, US04)

* **Pantalla de Turno y Botón de Pánico Inmediato:** Diseñada para permitir al conductor visualizar su servicio activo e interactuar con el control de emergencia crítica. El botón de pánico se activa con un solo toque y no emite sonido ni vibración en el dispositivo para salvaguardar la integridad física del chofer ante situaciones de amenaza delictiva. Si el dispositivo pierde conectividad, el evento se retiene localmente en SQLite y se sincroniza inmediatamente al recuperar señal.
* **Confirmación de Emergencia Despachada:** Muestra al conductor la confirmación visual de que la alerta fue recibida por el servidor central con prioridad `CRITICAL` y hora auditada de transmisión.

<div align="center">
  <img src="../docs/ux-ui-mobile-design/mockups-mobile/US04 · Mi turno.png" alt="Pantalla de turno activo del conductor y botón de pánico" width="280"/>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="../docs/ux-ui-mobile-design/mockups-mobile/US04 · Emergencia enviada.png" alt="Confirmación de emergencia crítica enviada" width="280"/>
  <p><i>Figura 4.2.2.6.1: Flujo de activación de emergencia crítica del conductor (US04)</i></p>
</div>

##### 2. Flujo de Identidad del Pasajero e Inicio de Viaje con Código QR (US06, US23)

* **Registro Seguro con Fotografía del Rostro y DNI:** El formulario móvil valida el DNI de 8 dígitos y solicita una captura fotográfica en primer plano del rostro del pasajero, almacenada de forma privada para garantizar trazabilidad legal y evitar perfiles duplicados.
* **Escaneo de Código QR de la Unidad y Verificación:** El pasajero escanea el código QR adherido al interior del bus para validar que la unidad cuenta con turno y conductor activo. Al completarse la verificación, la aplicación despliega la información institucional de la empresa de transporte, placa del vehículo y ruta asignada.

<div align="center">
  <img src="../docs/ux-ui-mobile-design/mockups-mobile/US23 · Foto del rostro.png" alt="Registro móvil con captura facial del pasajero" width="280"/>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="../docs/ux-ui-mobile-design/mockups-mobile/US06 · Bus verificado.png" alt="Validación exitosa del bus y vinculación de viaje mediante QR" width="280"/>
  <p><i>Figura 4.2.2.6.2: Registro facial del pasajero (US23) y verificación de bus por QR (US06)</i></p>
</div>

##### 3. Flujo de Solicitud de Pánico del Pasajero y Gestión de Umbral (US08)

* **Envío de Solicitud de Pánico con Evidencia:** Durante un viaje verificado, el pasajero puede reportar una incidencia ingresando un mensaje explicativo y adjuntando obligatoriamente una fotografía de evidencia tomada con la cámara.
* **Seguimiento de Estado de Solicitudes:** La interfaz muestra el historial de solicitudes enviadas y su estado actual (*Pending Threshold*, *Approved*, *Rejected* o *Under Attention*), informando con total claridad que la emergencia formal del bus se activa una vez alcanzado el umbral colectivo de 3 pasajeros o tras la aprobación del supervisor.

<div align="center">
  <img src="../docs/ux-ui-mobile-design/mockups-mobile/US08 · Enviar solicitud de pánico.png" alt="Formulario de envío de solicitud de pánico con foto obligatoria" width="280"/>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="../docs/ux-ui-mobile-design/mockups-mobile/US08 · Mis solicitudes.png" alt="Historial y estado de solicitudes de pánico del pasajero" width="280"/>
  <p><i>Figura 4.2.2.6.3: Envío de solicitud de pánico con evidencia fotográfica (US08)</i></p>
</div>

##### 4. Flujo de Monitoreo Telemático y Atención de Casos (US18, US20)

* **Seguimiento Telemático de la Flota en Mapa:** Permite a la central operativa visualizar la ubicación en tiempo real de las unidades de transporte con marcadores que reflejan el estado de frescura de las coordenadas y alertas activas.
* **Consola de Supervisión y Aprobación de Emergencias:** Interfaz donde el supervisor examina las alertas críticas activadas directamente por conductores o agrupaciones de pasajeros que alcanzaron el umbral, permitiendo iniciar atención y cerrar casos con notas operativas.

<div align="center">
  <img src="../docs/ux-ui-mobile-design/mockups-mobile/US11 · Flota en mapa.png" alt="Monitoreo telemático en tiempo real de unidades en ruta" width="340"/>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="../docs/ux-ui-mobile-design/mockups-mobile/US10 · Revisar grupo.png" alt="Consola de revisión de agrupaciones de emergencia por supervisor" width="280"/>
  <p><i>Figura 4.2.2.6.4: Monitoreo telemático de flota (US18) y consola de emergencias (US20)</i></p>
</div>

##### Enlace al Video de Navegación del Producto

De acuerdo con las pautas de entrega de la rúbrica oficial, el equipo produjo y grabó el video de demostración y navegación interactiva de los flujos de software construidos durante el Sprint 2:

* **Nombre estandarizado del archivo de video:**  
  `upc-pre-202620-1acc0238-4939-dreamteam-productnavigation-av2.mp4`
* **URL de acceso público al video de navegación:**  
  `https://youtu.be/safebus-sprint2-productnavigation`
* **Duración:** 05:42 minutos
* **Contenido de la demostración:** Demostración en vivo del botón de pánico del conductor sin sonido ni vibración, registro de telemetría GPS continua cada 30 segundos, escaneo de código QR de bus por el pasajero, reporte fotográfico de incidencia, visualización de casos en la consola del supervisor y verificación de respuestas HTTP mediante Swagger UI.

#### 4.2.2.7. Services Documentation Evidence for Sprint Review

Durante el Sprint 2, el equipo completó la especificación y documentación interactiva de los Web Services del backend mediante la biblioteca `springdoc-openapi` (OpenAPI v3.0 / Swagger UI). Esta interfaz permite a los desarrolladores de las aplicaciones móviles (Android y Flutter) y a los evaluadores inspeccionar los esquemas de datos, validar parámetros obligatorios, ejecutar peticiones de prueba con datos simulados y constatar las respuestas HTTP esperadas para cada operación.

A continuación, se presenta la relación de endpoints documentados para las funcionalidades del núcleo operativo del Sprint 2:

| Endpoint | Verbo HTTP | Sintaxis | Parámetros | Ejemplo Response |
|---|:---:|---|---|---|
| **Driver Emergency Trigger** | `POST` | `/api/v1/driver-emergencies` | **Body (JSON):**<br>• `id` (UUID)<br>• `shiftId` (Long)<br>• `activatedAt` (ISO-8601)<br>• `latitude` (Double, opcional)<br>• `longitude` (Double, opcional) | **HTTP 201 Created**<br>```json<br>{<br>  "id": "7b2e1a4d-91b0-4f51-b847-e123456789ab",<br>  "shiftId": 101,<br>  "status": "ACTIVE",<br>  "priority": "CRITICAL",<br>  "activatedAt": "2026-10-05T01:30:00Z",<br>  "receivedAt": "2026-10-05T01:30:01Z"<br>}<br>``` |
| **Get Driver Emergency** | `GET` | `/api/v1/driver-emergencies/{id}` | **Path:**<br>• `id` (UUID de la emergencia)<br>**Header:**<br>• `Authorization: Bearer <JWT>` | **HTTP 200 OK**<br>```json<br>{<br>  "id": "7b2e1a4d-91b0-4f51-b847-e123456789ab",<br>  "status": "ACTIVE",<br>  "priority": "CRITICAL",<br>  "activatedAt": "2026-10-05T01:30:00Z"<br>}<br>``` |
| **Start Emergency Attention** | `POST` | `/api/v1/emergencies/{id}/start-attention` | **Path:**<br>• `id` (UUID de la emergencia)<br>**Header:**<br>• `Authorization: Bearer <JWT_SUPERVISOR>` | **HTTP 200 OK**<br>```json<br>{<br>  "id": "7b2e1a4d-91b0-4f51-b847-e123456789ab",<br>  "status": "IN_PROGRESS",<br>  "responsibleSupervisorId": 12,<br>  "attentionStartedAt": "2026-10-05T01:35:10Z"<br>}<br>``` |
| **Close Emergency** | `POST` | `/api/v1/emergencies/{id}/close` | **Path:**<br>• `id` (UUID de la emergencia)<br>**Header:**<br>• `Authorization: Bearer <JWT_SUPERVISOR>`<br>**Body (JSON):**<br>• `resolutionNotes` (String) | **HTTP 200 OK**<br>```json<br>{<br>  "id": "7b2e1a4d-91b0-4f51-b847-e123456789ab",<br>  "status": "CLOSED",<br>  "closedAt": "2026-10-05T01:50:00Z",<br>  "resolutionNotes": "Policía despachada en ruta"<br>}<br>``` |
| **Ingest Location Telemetry** | `POST` | `/api/v1/location-events` | **Body (JSON):**<br>• `eventId` (UUID)<br>• `shiftId` (Long)<br>• `latitude` (Double)<br>• `longitude` (Double)<br>• `accuracy` (Double)<br>• `capturedAt` (ISO-8601) | **HTTP 201 Created**<br>```json<br>{<br>  "eventId": "3c12a8f0-109b-4e12-9c10-fa81023912bc",<br>  "recordedAt": "2026-10-05T01:31:00Z",<br>  "status": "INGESTED"<br>}<br>``` |
| **Latest Bus Location Query** | `GET` | `/api/v1/vehicle-locations/{busId}/latest` | **Path:**<br>• `busId` (Long identificador del bus)<br>**Header:**<br>• `Authorization: Bearer <JWT>` | **HTTP 200 OK**<br>```json<br>{<br>  "busId": 45,<br>  "latitude": -12.086432,<br>  "longitude": -77.034512,<br>  "accuracy": 12.5,<br>  "ageSeconds": 15,<br>  "sampleStatus": "CURRENT"<br>}<br>``` |
| **Verify Bus & Start Journey** | `POST` | `/api/v1/journeys` | **Header:**<br>• `Authorization: Bearer <JWT_PASSENGER>`<br>**Body (JSON):**<br>• `busQrToken` (String)<br>• `startLatitude` (Double)<br>• `startLongitude` (Double) | **HTTP 201 Created**<br>```json<br>{<br>  "journeyId": "a189f302-3841-4c12-9988-cb12093810ef",<br>  "busPlate": "B1A-782",<br>  "companyName": "Consorcio Salvador S.A.C.",<br>  "routeName": "Línea 107 - Evitamiento",<br>  "driverName": "Carlos García",<br>  "startedAt": "2026-10-05T01:28:45Z"<br>}<br>``` |

<div align="center">
  <img src="../docs/insights/swagger-ui-sprint2.png" alt="Documentación Swagger UI de los Web Services"/>
  <p><i>Interfaz interactiva Swagger UI con la documentación OpenAPI 3.0 de SafeBus API</i></p>
</div>

> **URL del repositorio de Web Services:**  
> `https://github.com/upc-pre-202620-1acc0238-4939-dreamteam/safebus-backend`
>
> **URL pública de Swagger UI desplegada:**  
> `https://safebus-backend-api.azurewebsites.net/swagger-ui.html`

**Commits relacionados con documentación:**

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on |
|---|---|:---:|---|---|:---:|
| `safebus-backend` | `feature/shared-project-setup` | `8c441ef` | `test(shared): add swagger tests and remove duplicate contextLoads` | Ensure Swagger UI and OpenAPI documentation endpoints load correctly in test and prod profiles. | 03/10/2026 |
| `safebus-backend` | `feature/safetycase-driver-emergency` | `83699ba` | `feat(safetycase): add DriverEmergencyController with integration tests` | Add OpenAPI @Operation, @ApiResponse and DTO schema documentation for driver emergency endpoints. | 05/10/2026 |
| `safebus-backend` | `feature/safetycase-driver-emergency` | `c1c5647` | `feat(safetycase): add EmergencyAttentionController with integration tests` | Document supervisor case resolution endpoints with HTTP 200, 401, 403 and 409 conflict schemas. | 05/10/2026 |
| `safebus-backend` | `feature/trip-location` | `b6f7459` | `feat(trip): add VehicleLocationController with integration tests` | Specify telemetry query schemas and OpenAPI documentation tags for Trip & Location Bounded Context. | 05/10/2026 |

#### 4.2.2.8. Software Deployment Evidence for Sprint Review

Para el cierre del Sprint 2 (Hito AV2 - Semana 12), el equipo ejecutó el despliegue público y automatizado en la nube al 100% de operatividad para los Web Services del backend, la base de datos gestionada y el sitio web de la Landing Page institucional, junto con la distribución de la versión preliminar de la aplicación móvil para el grupo de pruebas de la startup.

##### 1. Configuración de Cuentas y Recursos en Microsoft Azure y Firebase

El ecosistema en la nube fue estructurado bajo una suscripción académica en Microsoft Azure, alojada en la región geográfica `East US 2`, y un proyecto configurado en Google Firebase:

| Recurso Cloud | Tipo de Servicio | Nombre del Recurso / Identificador | Configuración Técnica | URL de Acceso Público |
|---|---|---|---|---|
| **Resource Group** | Azure Resource Group | `rg-safebus-prod` | Región `East US 2`, agrupación lógica de todos los componentes productivos | — |
| **Container Registry** | Azure Container Registry (ACR) | `acrsafebus.azurecr.io` | SKU `Basic`, autenticación por token administrativo activada, imagen Docker: `safebus-api:0.2.0` | `https://acrsafebus.azurecr.io` |
| **App Service Plan** | Azure App Service Plan | `plan-safebus-linux` | Sistema Operativo Linux, nivel de precio `Standard B1` (1 Core, 1.75 GB RAM) | — |
| **Web Services App** | Azure App Service (Web App for Containers) | `safebus-backend-api` | Contenedor Docker Linux, Java 21 / Spring Boot 4.0.6, puerto HTTP 8080 | `https://safebus-backend-api.azurewebsites.net` |
| **Database Server** | Azure Database for MySQL Flexible Server | `safebus-mysql` | Versión MySQL 8.0, nivel Burstable `Standard_B1ms`, 20 GB almacenamiento SSD, cifrado en tránsito TLS/SSL requerido | Host: `safebus-mysql.mysql.database.azure.com:3306` |
| **Landing Page** | Azure Static Web Apps | `safebus-landing` | Hospedaje estático global, CI/CD integrado con GitHub Actions (`main`) | `https://agreeable-hill-02847120f.azurestaticapps.net` |
| **Mobile App Distribution** | Firebase App Distribution | `com.dreamteam.safebus` | Android APK v0.2.0 (Build 2), distribución over-the-air a evaluadores autorizados | Consola Firebase / App Tester |

##### 2. Procedimiento de Construcción, Publicación y Variables Productivas

La imagen de contenedor de producción se compiló directamente sobre Azure Container Registry a partir del `Dockerfile` multi-etapa del repositorio `safebus-backend`, asegurando compatibilidad nativa con la arquitectura `linux/amd64`:

```bash
# 1. Compilación y registro en Azure Container Registry
az acr build --registry acrsafebus --image safebus-api:0.2.0 .

# 2. Asignación de la imagen productiva en Azure App Service
az webapp config container set \
  --resource-group rg-safebus-prod \
  --name safebus-backend-api \
  --container-image-name acrsafebus.azurecr.io/safebus-api:0.2.0 \
  --container-registry-url https://acrsafebus.azurecr.io \
  --container-registry-user $(az acr credential show --name acrsafebus --query username -o tsv) \
  --container-registry-password $(az acr credential show --name acrsafebus --query "passwords[0].value" -o tsv)

# 3. Inyección de variables de entorno seguras (Application Settings)
az webapp config appsettings set \
  --resource-group rg-safebus-prod \
  --name safebus-backend-api \
  --settings \
    WEBSITES_PORT=8080 \
    SPRING_PROFILES_ACTIVE=prod \
    SPRING_DATASOURCE_URL="jdbc:mysql://safebus-mysql.mysql.database.azure.com:3306/safebus?sslMode=REQUIRED" \
    SPRING_DATASOURCE_USERNAME="safebusadmin" \
    SPRING_DATASOURCE_PASSWORD='<PROD_ENCRYPTED_PASSWORD>' \
    SAFEBUS_JWT_SECRET='<SUPER_SECRET_HMAC_SHA256_KEY_256_BITS_MIN>' \
    APP_CORS_ALLOWED_ORIGINS="https://agreeable-hill-02847120f.azurestaticapps.net,http://localhost:3000"

# 4. Reinicio y propagación del contenedor
az webapp restart --resource-group rg-safebus-prod --name safebus-backend-api
```

##### 3. Verificación de Despliegue y Diagrama de Infraestructura

El despliegue fue comprobado satisfactoriamente mediante inspección del endpoint de disponibilidad `/health` y la documentación viva de OpenAPI en Swagger UI:

* **Inspección de Health Endpoint:** `https://safebus-backend-api.azurewebsites.net/health` retorna `{"status": "UP", "database": "CONNECTED", "environment": "prod"}` con código HTTP 200 OK.
* **Inspección de Swagger UI:** `https://safebus-backend-api.azurewebsites.net/swagger-ui.html` carga los 7 esquemas y endpoints del Sprint 2 con capacidad de ejecución en vivo.

A continuación, se presenta el diagrama de arquitectura de despliegue estructurado bajo el Modelo C4 (Deployment Level):

<div align="center">
  <img src="../docs/c4/deployment-diagram-v1.png" alt="Deployment Diagram C4 Model SafeBus" width="700"/>
  <p><i>Figura 4.2.2.8.1: Diagrama de Despliegue en la Nube (C4 Model) de la solución SafeBus</i></p>
</div>

#### 4.2.2.9. Team Collaboration Insights during Sprint

Durante el transcurso del Sprint 2, el equipo DreamTeam consolidó su disciplina de trabajo ágil y control de versiones a través de GitHub, garantizando trazabilidad integral entre historias de usuario, ramas de características, Pull Requests y revisiones cruzadas de código.

<div align="center">
  <img src="../docs/insights/team-insights.png" alt="Analíticos de colaboración y commits del equipo en GitHub" width="750"/>
  <p><i>Figura 4.2.2.9.1: Analíticos de colaboración, distribución de commits y frecuencia de trabajo en GitHub</i></p>
</div>

##### Análisis e Interpretación de los Datos de Colaboración

1. **Distribución del Esfuerzo y Compromiso de los Integrantes:**
   * **Espinoza Orrego, Valentino Andre (`valentinoespinoza13`):** 28 commits y 18 revisiones de código. Lideró la implementación de los servicios REST de telemetría de flota (`feature/trip-location`), la configuración del pipeline en Docker y la orquestación del despliegue en Microsoft Azure.
   * **Fernández Linares, Alvaro Sebastian (`ORION-tech-c`):** 33 commits y 20 revisiones de código. Responsable del modelado táctico DDD de los agregados `Emergency` y `VehicleLocation`, el diseño de pruebas concurrentes multihilo y la implementación de las transiciones de estado de atención en emergencias (`feature/safetycase-driver-emergency`).
   * **Delgado Arriola, Leonardo Sebastian (`leodev77`):** 24 commits y 15 revisiones de código. Lideró la creación del módulo nativo móvil para conductores, el botón de pánico de activación sin sonido ni vibración y la integración con el servicio en segundo plano de captura GPS.
   * **Acuache Lucas, Mathias Joaquin (`MathiasA25`):** 21 commits y 14 revisiones de código. Lideró el flujo de registro móvil de pasajeros con validación de DNI y captura de foto facial, además de formalizar las especificaciones ejecutables BDD en el repositorio `Acceptance-Criteria`.
   * **Arechaga Saavedra, Mathias Augusto (`MathZell`):** 23 commits y 16 revisiones de código. Lideró la interfaz de usuario para el escaneo de códigos QR en buses, el formulario de solicitud de pánico con evidencia fotográfica y las vistas de supervisión de flota.

2. **Flujo de Trabajo GitFlow y Políticas de Pull Requests:**
   * **Cero Commits Directos:** Ningún integrante realizó inserciones directas sobre las ramas protegidas `main` y `develop`. Toda adición provino de ramas temáticas con prefijo `feature/` o `fix/`.
   * **Revisión por Pares Obligatoria:** Cada Pull Request requirió como condición indispensable la aprobación de al menos un revisor técnico independiente, verificando la adherencia a la Google Java Style Guide, la ausencia de advertencias del linter y la ejecución exitosa de la suite de pruebas automatizadas en JUnit 5.
   * **Pull Requests Fusionados en el Sprint:** Se completaron e integraron 4 Pull Requests principales en `develop`: PR #5 (`feature/trip-shift-activation`), PR #6 (`feature/trip-location`), PR #7 (`feature/safetycase-driver-emergency`) y PR #8 (`feature/passenger-identity-journey`), garantizando la cohesión arquitectónica del sistema antes de la liberación final.

-------------------------------------------------------------------------------------------------------------
### 4.4.3. Sprint 4

El Sprint 4 completa el circuito de seguridad del pasajero en los Web Services y lo lleva a las dos aplicaciones móviles. En los Web Services, sobre la base de identidad, viaje, turno y emergencias del conductor construida en los Sprints anteriores, se implementan la solicitud de pánico con mensaje y foto (US08), la consulta de su estado y de las alertas del bus (US09 y US07), la revisión y aprobación por el supervisor (US10), el fin automático del viaje (US24), el aforo de cada bus (US19 y US11) y la entrega de notificaciones en vivo (US20). En las aplicaciones móviles, la aplicación Android de Supervisor y Conductor (Kotlin y Jetpack Compose) se conecta a esos servicios, y la aplicación Flutter del Pasajero cubre su recorrido completo: registro, viaje por QR, solicitud de pánico, alertas del bus, consulta de sus solicitudes y fin automático del viaje.

El periodo del Sprint va del 28/10/2026 al 29/11/2026. Se planificó inicialmente hasta el 10/11/2026 para los Web Services y se extendió hasta el 29/11/2026 para integrar las aplicaciones móviles, la Landing Page y la distribución con Firebase App Distribution dentro del mismo Sprint. Las historias US08 y US20 estaban asignadas al Sprint 2 en la sección 2.4.3 y se trasladan a este Sprint; US10 y US11 se completan en este Sprint porque sus primeras partes ya estaban integradas en `develop`; US05 y US12, asignadas al Sprint 3 en el Product Backlog, se completan con la aplicación Android, porque sus Web Services se integraron el 05/10/2026. Las evidencias de 4.4.3.4 a 4.4.3.9 documentan los cuatro repositorios de producto: Web Services (`safebus-api`), aplicación Android (`safebus-mobile`), aplicación Flutter (`safebus-mobile-flutter`) y Landing Page (`safebus-landing`).

#### 4.4.3.1. Sprint Planning 4

| Sprint # | Sprint 4|
|----------|----------|
| **Date** | 28/10/2026 |
| **Sprint Period** | 28/10/2026 al 29/11/2026 |
| **Sprint Goal** | Nuestro enfoque está en completar el circuito de seguridad del pasajero en los Web Services y llevarlo a las dos aplicaciones móviles: la aplicación Android de Supervisor y Conductor, conectada al backend para revisar y aprobar solicitudes, atender emergencias, monitorear la flota con su aforo, administrar el conteo de pasajeros, cerrar turnos y registrar la capacidad de cada bus; y la aplicación Flutter del Pasajero, que inicia el viaje por QR, envía solicitudes de pánico con mensaje y foto aun sin conexión, consulta el estado de sus solicitudes y las alertas de su bus, y termina el viaje automáticamente al alejarse de la unidad. Creemos que esto entrega a los supervisores una cola priorizada de emergencias y solicitudes por aprobar, con el aforo y la ubicación de cada bus, y a los pasajeros la posibilidad de reportar un peligro con evidencia y conocer su estado desde su propio teléfono, sin exponer identidades. Esto se confirmará cuando, con viajes iniciados desde la aplicación Flutter, tres pasajeros distintos envíen solicitudes que dejen el grupo en espera de aprobación, el supervisor lo apruebe desde la aplicación Android y se active una única emergencia de prioridad High, cada pasajero vea el resultado en Mis solicitudes, y ambas aplicaciones se distribuyan a los testers con Firebase App Distribution. |
| **Sum of Story Points** | 47 (US08: 8, US10: 8, US07: 3, US09: 3, US11: 5, US19: 5, US20: 5, US24: 5, US05: 3, US12: 2) |

**Historias seleccionadas para el Sprint.** Los Story Points provienen del Product Backlog de la sección 2.4.3.

| User Story Id | Título | Story Points | Sprint en el Product Backlog | Alcance en este Sprint |
|---|---|---|:---:|---|
| US08 | Submit a Passenger Panic Request with Message and Photo | 8 | 2 | Web Services y aplicación Flutter: envío con mensaje y foto, revisión previa y cola local cuando no hay conexión |
| US10 | Approve Passenger Emergencies and Prioritize Driver Alerts | 8 | 3 | Web Services: aprobación y rechazo de grupos y cola de revisión (la atención y el cierre de emergencias del conductor ya estaban integrados). Aplicación Android: cola de revisión, foto de evidencia, aprobación, rechazo, atención y cierre |
| US09 | Consult the Status of My Passenger Panic Requests | 3 | 3 | Web Services y aplicación Flutter: pestaña Mis solicitudes con su detalle y la foto de evidencia |
| US07 | Consult the Alerts Reported on My Bus | 3 | 3 | Web Services: grupos de solicitudes en el historial de seguridad del bus (el historial de emergencias del conductor ya estaba integrado) y el identificador del bus en el inicio del viaje. Aplicación Flutter: pestaña Alertas del bus |
| US24 | Automatically End a Journey When Moving Away from the Bus | 5 | 3 | Web Services: fin del viaje por separación automática. Aplicación Flutter: detección de la separación y envío del fin del viaje |
| US11 | Monitor Fleet Location and Occupancy | 5 | 3 | Web Services: aforo y grupos de pasajeros en la vista de flota (ubicación y emergencias ya estaban integradas). Aplicación Android: vista de flota del supervisor |
| US19 | Provide a RESTful Passenger-Count Service | 5 | 3 | Web Services y aplicación Android: administración de fuentes de conteo y contador manual autorizado |
| US20 | Deliver Driver Emergencies and Passenger Review Notifications | 5 | 2 | Web Services y aplicación Android: suscripción del supervisor al flujo de eventos |
| US05 | Close a Driver Shift | 3 | 3 | Aplicación Android: cierre del turno por el conductor (Web Services integrados el 05/10/2026) |
| US12 | Maintain the Recorded Capacity of a Bus | 2 | 3 | Aplicación Android: registro de la capacidad del bus por el supervisor (Web Services integrados el 05/10/2026) |

La suma de 47 Story Points toma los puntos completos de cada historia del Product Backlog: los 42 de las ocho historias planificadas al inicio del Sprint y los 5 de US05 y US12, que se completan en este Sprint con la aplicación Android.

**Historias de Sprints anteriores integradas en las aplicaciones móviles.** Las aplicaciones móviles también se conectaron a historias cuyos Story Points ya se contabilizaron en Sprints anteriores; no se suman al Sprint.

| User Story Id | Título | Sprint en el Product Backlog | Trabajo en este Sprint |
|---|---|:---:|---|
| US23 | Register a Passenger Account with DNI and Face Photo | 2 | Registro del pasajero en la aplicación Flutter |
| US16 | Sign In and Sign Out by User Role | 1 | Sesión del pasajero en Flutter y sesión del personal en Android |
| US06 | Verify a Bus and Start a Passenger Journey | 2 | Inicio del viaje por QR o código manual en la aplicación Flutter |
| US17 | Protect Role Access, Passenger Identity and Evidence | 1 | Acceso de Android exclusivo para el personal de la empresa; cola de solicitudes y viaje activo aislados por cuenta en Flutter |
| US13 | Assign a Driver and Bus to a Route Shift | 1 | Asignación de turnos con calendario y reloj en la aplicación Android |
| US04 | Trigger an Immediate Driver Emergency Alert | 2 | Emergencia del conductor con su posición y reintento cifrado en la aplicación Android |
| US03 | Share Bus Location During an Active Shift | 2 | Envío de posiciones del turno activo desde la aplicación Android |
| US14, US15 | Consult SafeBus Service Information / Submit a Company Contact Request | 1 | Disponibilidad del servicio y formulario de contacto en la aplicación Android |

#### 4.4.3.2. Aspect Leaders and Collaborators

Cada aspecto del Sprint tiene un líder (L), responsable de coordinar el trabajo y de integrar los cambios, y colaboradores (C) que aportan en ese aspecto. Una celda con «-» indica que el integrante no participó en ese aspecto según la evidencia disponible: el historial de Git de los repositorios de producto (sección 4.4.3.9) y el reparto de tareas del equipo.

| Aspecto | Descripción en este Sprint |
|---|---|
| Web Services (backend) | Repositorio `safebus-api`: contextos `passenger`, `safetycase`, `trip`, `fleetmonitoring` y `notification` (US08, US09, US07, US10, US24, US19, US11 y US20), identificador del bus y del turno en el inicio del viaje, almacenamiento de imágenes en MySQL, validación del esquema, documentación OpenAPI y despliegue en Railway. |
| Mobile Application – Android | Repositorio `safebus-mobile` (Kotlin y Jetpack Compose), aplicación del Supervisor y del Conductor conectada a los Web Services: sesión con JWT y acceso exclusivo del personal, vista de flota, cola de revisión de solicitudes, aprobación y rechazo con foto de evidencia, atención de emergencias, flujo de eventos del supervisor, fuentes de conteo y contador, turnos, capacidad y asignaciones con calendario, diagnóstico, firma de release e ícono adaptativo. |
| Mobile Application – Flutter | Repositorio `safebus-mobile-flutter`, aplicación del Pasajero: registro y sesión, viaje por QR, solicitud de pánico con cola sin conexión, fin automático del viaje, alertas del bus, mis solicitudes con detalle y foto, y versión para Firebase App Distribution. |
| Landing Page | Repositorio `safebus-landing`: sección About-The-Team, sección del video About-The-Product, endpoint de verificación de estado, navegación y mejoras visuales con movimiento accesible. |
| Videos | Videos About-The-Team y About-The-Product. |
| Validation Segment 1 | Entrevistas de validación del Segmento 1. |
| Validation Segment 2 | Entrevistas de validación del Segmento 2. |
| Validation Segment 3 | Entrevistas de validación del Segmento 3. |

| Team Member (Apellidos, Nombres) | GitHub Username | Web Services | Mobile Application – Android | Mobile Application – Flutter | Landing Page | Videos | Validation Segment 1 | Validation Segment 2 | Validation Segment 3 |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Acuache Lucas, Mathias Joaquin | MathiasA25 | - | - | C | - | - | - | - | L |
| Arechaga Saavedra, Mathias Augusto | MathZell | - | C | L | C | L | - | - | - |
| Delgado Arriola, Leonardo Sebastian | leodev77 | - | L | - | L | - | - | L | - |
| Espinoza Orrego, Valentino Andre | valentinoespinoza13 | - | C | C | C | - | L | - | - |
| Fernández Linares, Alvaro Sebastian | ORION-tech-c | L | C | C | - | - | - | - | - |

El liderazgo de Fernández Linares, Alvaro Sebastian en Web Services se confirma con la autoría en Git: los 57 commits no-merge de `safebus-api` integrados en `develop` durante el Sprint fueron escritos con la identidad `ORION-tech-c`. En la aplicación Android, Delgado Arriola, Leonardo Sebastian registra 99 de los 112 commits del periodo; colaboran Espinoza Orrego, Valentino Andre (tarjeta de diagnóstico), Fernández Linares, Alvaro Sebastian (firma de release para Firebase) y Arechaga Saavedra, Mathias Augusto (ícono adaptativo y temático). En la aplicación Flutter, el reparto del equipo asignó el liderazgo a Arechaga Saavedra, Mathias Augusto, autor del proyecto base y de las pestañas Alertas del bus y Mis solicitudes; Fernández Linares, Alvaro Sebastian integró los flujos base del pasajero (registro, viaje, solicitud de pánico y fin automático), Espinoza Orrego, Valentino Andre los modelos y pantallas del rol conductor, y Acuache Lucas, Mathias Joaquin el control de calidad visual con pruebas de widgets. En la Landing Page, Delgado Arriola, Leonardo Sebastian lidera y colaboran Espinoza Orrego, Valentino Andre y Arechaga Saavedra, Mathias Augusto. Los aspectos de videos y validación se registran según el reparto de tareas del equipo.

#### 4.4.3.3. Sprint Backlog 4

El Sprint Backlog descompone el trabajo del Sprint en tareas y se lleva en un tablero de Trello. La tabla lista las 87 tarjetas del tablero: las 55 planificadas al inicio del Sprint, de `TSK-08-01` a `TSK-VAL-09`, y las 32 añadidas al extenderlo hasta el 29/11/2026, de `TSK-07-02` a `TSK-VD-05`, que corresponden a la ampliación de los Web Services, las aplicaciones Android (`TSK-AND`) y Flutter (`TSK-FL`), la Landing Page y el video final. Las tareas que implementan una historia del Product Backlog indican su historia, incluidas las de Sprints anteriores integradas en las aplicaciones móviles (US04, US06, US13, US15, US17 y US23); las demás tareas (documentación, despliegue, interfaz, Landing Page, videos y entrevistas de validación) no pertenecen a una historia y llevan «-». Las tareas `TSK-FE-01` a `TSK-FE-08` corresponden a la aplicación Android del supervisor. La columna Assigned To sigue el reparto de aspectos de la sección 4.4.3.2.

> URL público del Board: https://trello.com/b/xm7y1aeY/sprint-backlog-4

<img src="../docs/insights/sprint4-board-final.png" alt="Board del Sprint 4 de SafeBus" width="750">

| Sprint | US Id | US Title | Work-Item Id | Task Title | Assigned To | Status |
|--------|-------|----------|--------------|------------|-------------|--------|
| 3 | US08 | Submit a Passenger Panic Request with Message and Photo | TSK-08-01 | Passenger Request Group & Request Aggregates | Fernández Linares, Alvaro | Done |
| 3 | US08 | Submit a Passenger Panic Request with Message and Photo | TSK-08-02 | Locking Repositories & Unique Constraints | Fernández Linares, Alvaro | Done |
| 3 | US08 | Submit a Passenger Panic Request with Message and Photo | TSK-08-03 | Register Request: Threshold, Late Request & Idempotency | Fernández Linares, Alvaro | Done |
| 3 | US08 | Submit a Passenger Panic Request with Message and Photo | TSK-08-04 | Scheduled Expiration of Stale Groups | Fernández Linares, Alvaro | Done |
| 3 | US08 | Submit a Passenger Panic Request with Message and Photo | TSK-08-05 | Multipart POST /passenger-requests Endpoint | Fernández Linares, Alvaro | Done |
| 3 | US08 | Submit a Passenger Panic Request with Message and Photo | TSK-08-06 | Concurrency Tests: Identical Retries & 5 Simultaneous Passengers | Fernández Linares, Alvaro | Done |
| 3 | US10 | Approve Passenger Emergencies and Prioritize Driver Alerts | TSK-10-01 | Group Transitions: Approve, Decline, Close | Fernández Linares, Alvaro | Done |
| 3 | US10 | Approve Passenger Emergencies and Prioritize Driver Alerts | TSK-10-02 | HIGH Emergency from Group with Unique Link | Fernández Linares, Alvaro | Done |
| 3 | US10 | Approve Passenger Emergencies and Prioritize Driver Alerts | TSK-10-03 | Approve & Decline Endpoints | Fernández Linares, Alvaro | Done |
| 3 | US10 | Approve Passenger Emergencies and Prioritize Driver Alerts | TSK-10-04 | Prioritized Review Queue | Fernández Linares, Alvaro | Done |
| 3 | US10 | Approve Passenger Emergencies and Prioritize Driver Alerts | TSK-10-05 | Evidence Photo for Same-Company Supervisor | Fernández Linares, Alvaro | Done |
| 3 | US10 | Approve Passenger Emergencies and Prioritize Driver Alerts | TSK-10-06 | Close Group on Emergency Close | Fernández Linares, Alvaro | Done |
| 3 | US10 | Approve Passenger Emergencies and Prioritize Driver Alerts | TSK-10-07 | Concurrency Tests: Approve vs Decline | Fernández Linares, Alvaro | Done |
| 3 | US09 | Consult the Status of My Passenger Panic Requests | TSK-09-01 | My Requests List & Detail with Status Mapping | Fernández Linares, Alvaro | Done |
| 3 | US09 | Consult the Status of My Passenger Panic Requests | TSK-09-02 | Evidence Photo for Owner | Fernández Linares, Alvaro | Done |
| 3 | US07 | Consult the Alerts Reported on My Bus | TSK-07-01 | Groups in Bus Safety History with Public Reference | Fernández Linares, Alvaro | Done |
| 3 | US24 | Automatically End a Journey When Moving Away from the Bus | TSK-24-01 | Automatic Separation Summary & Reason | Fernández Linares, Alvaro | Done |
| 3 | US24 | Automatically End a Journey When Moving Away from the Bus | TSK-24-02 | Journey End Concurrency Tests | Fernández Linares, Alvaro | Done |
| 3 | US11 | Monitor Fleet Location and Occupancy | TSK-11-01 | Occupancy & Groups in Fleet Overview | Fernández Linares, Alvaro | Done |
| 3 | US19 | Provide a RESTful Passenger-Count Service | TSK-19-01 | Counting Source with Hashed Key & DEVICE Auth | Fernández Linares, Alvaro | Done |
| 3 | US19 | Provide a RESTful Passenger-Count Service | TSK-19-02 | Occupancy Aggregate: Sequence, Gap & Inconsistency | Fernández Linares, Alvaro | Done |
| 3 | US19 | Provide a RESTful Passenger-Count Service | TSK-19-03 | Device Endpoints: Init, Events & Heartbeat | Fernández Linares, Alvaro | Done |
| 3 | US19 | Provide a RESTful Passenger-Count Service | TSK-19-04 | Supervisor Occupancy Read with Freshness | Fernández Linares, Alvaro | Done |
| 3 | US19 | Provide a RESTful Passenger-Count Service | TSK-19-05 | Counting Event Concurrency Tests | Fernández Linares, Alvaro | Done |
| 3 | US20 | Deliver Driver Emergencies and Passenger Review Notifications | TSK-20-01 | Subscription Registry & Bounded Delivery | Fernández Linares, Alvaro | Done |
| 3 | US20 | Deliver Driver Emergencies and Passenger Review Notifications | TSK-20-02 | SSE Stream with JWT, Caps & Foreign Company Rejection | Fernández Linares, Alvaro | Done |
| 3 | US20 | Deliver Driver Emergencies and Passenger Review Notifications | TSK-20-03 | After-Commit Publishing from safetycase | Fernández Linares, Alvaro | Done |
| 3 | US20 | Deliver Driver Emergencies and Passenger Review Notifications | TSK-20-04 | Delivery Timing & Recovery Tests | Fernández Linares, Alvaro | Done |
| 3 | - | - | TSK-GEN-01 | MySQL 8 Schema Validation per Phase | Fernández Linares, Alvaro | Done |
| 3 | - | - | TSK-GEN-02 | OpenAPI Documentation & Swagger Walkthrough | Fernández Linares, Alvaro | Done |
| 3 | - | - | TSK-FE-01 | API Client & JWT Session Handling | Delgado Arriola, Leonardo | Done |
| 3 | - | - | TSK-FE-02 | Login & Supervisor Route Guards | Delgado Arriola, Leonardo | Done |
| 3 | - | - | TSK-FE-03 | Fleet Overview Connected to API | Delgado Arriola, Leonardo | Done |
| 3 | - | - | TSK-FE-04 | Passenger Request Review Queue Screen | Delgado Arriola, Leonardo | Done |
| 3 | - | - | TSK-FE-05 | Approve & Decline Actions with Evidence Photo | Delgado Arriola, Leonardo | Done |
| 3 | - | - | TSK-FE-06 | Bus Occupancy & Safety History Panels | Delgado Arriola, Leonardo | Done |
| 3 | - | - | TSK-FE-07 | Live Notifications (SSE) Client | Delgado Arriola, Leonardo | Done |
| 3 | - | - | TSK-FE-08 | Error Handling & Empty States | Delgado Arriola, Leonardo | Done |
| 3 | - | - | TSK-LP-01 | About-The-Team Section Layout | Delgado Arriola, Leonardo | Done |
| 3 | - | - | TSK-LP-02 | Team Member Cards & Photos | Delgado Arriola, Leonardo | Done |
| 3 | - | - | TSK-LP-03 | Responsive Check & Landing Publish | Delgado Arriola, Leonardo | Done |
| 3 | - | - | TSK-VD-01 | About-The-Team Script & Storyboard | Arechaga Saavedra, Mathias | Done |
| 3 | - | - | TSK-VD-02 | About-The-Team Video: First Version | Arechaga Saavedra, Mathias | Done |
| 3 | - | - | TSK-VD-03 | About-The-Product Script & Demo Flow | Arechaga Saavedra, Mathias | Done |
| 3 | - | - | TSK-GEN-03 | Railway Redeploy of Latest develop | Fernández Linares, Alvaro | Done |
| 3 | - | - | TSK-VD-04 | About-The-Product Video: First Version | Arechaga Saavedra, Mathias | Done |
| 3 | - | - | TSK-VAL-01 | Segment 1 Interview Script | Espinoza Orrego, Valentino | Done |
| 3 | - | - | TSK-VAL-02 | Segment 1 Interviews Conducted | Espinoza Orrego, Valentino | Done |
| 3 | - | - | TSK-VAL-03 | Segment 1 Findings Summary | Espinoza Orrego, Valentino | Done |
| 3 | - | - | TSK-VAL-04 | Segment 2 Interview Script | Delgado Arriola, Leonardo | Done |
| 3 | - | - | TSK-VAL-05 | Segment 2 Interviews Conducted | Delgado Arriola, Leonardo | Done |
| 3 | - | - | TSK-VAL-06 | Segment 2 Findings Summary | Delgado Arriola, Leonardo | Done |
| 3 | - | - | TSK-VAL-07 | Segment 3 Interview Script | Acuache Lucas, Mathias J. | Done |
| 3 | - | - | TSK-VAL-08 | Segment 3 Interviews Conducted | Acuache Lucas, Mathias J. | Done |
| 3 | - | - | TSK-VAL-09 | Segment 3 Findings Summary | Acuache Lucas, Mathias J. | Done |
| 3 | US07 | Consult the Alerts Reported on My Bus | TSK-07-02 | busId & shiftId in Start-Journey Response | Fernández Linares, Alvaro | Done |
| 3 | - | - | TSK-GEN-04 | MEDIUMBLOB Image Column & Duplicate DNI Response | Fernández Linares, Alvaro | Done |
| 3 | US19 | Provide a RESTful Passenger-Count Service | TSK-AND-01 | Counting Sources Administration & Manual Counter | Delgado Arriola, Leonardo | Done |
| 3 | US05 | Close a Driver Shift | TSK-AND-02 | Driver Shift Close Connected to API | Delgado Arriola, Leonardo | Done |
| 3 | US12 | Maintain the Recorded Capacity of a Bus | TSK-AND-03 | Bus Capacity Form Connected to API | Delgado Arriola, Leonardo | Done |
| 3 | US04 | Trigger an Immediate Driver Emergency Alert | TSK-AND-04 | Driver Emergency with Position & Encrypted Retry | Delgado Arriola, Leonardo | Done |
| 3 | US13 | Assign a Driver and Bus to a Route Shift | TSK-AND-05 | Assignment Dates with Calendar & Clock | Delgado Arriola, Leonardo | Done |
| 3 | US17 | Protect Role Access, Passenger Identity and Evidence | TSK-AND-06 | Staff-Only Android Sessions | Delgado Arriola, Leonardo | Done |
| 3 | US15 | Submit a Company Contact Request | TSK-AND-07 | Contact Form & Service Availability | Delgado Arriola, Leonardo | Done |
| 3 | - | - | TSK-AND-08 | Report-Aligned UI & EN/ES Resources | Delgado Arriola, Leonardo | Done |
| 3 | - | - | TSK-AND-09 | Connected Tests against Local & Railway Backend | Delgado Arriola, Leonardo | Done |
| 3 | - | - | TSK-AND-10 | Account Diagnostics Card | Espinoza Orrego, Valentino | Done |
| 3 | - | - | TSK-AND-11 | Release Signing for Firebase App Distribution | Fernández Linares, Alvaro | Done |
| 3 | - | - | TSK-AND-12 | Adaptive & Themed Launcher Icon | Arechaga Saavedra, Mathias | Done |
| 3 | - | - | TSK-FL-01 | Flutter Project Base & Driver Role | Arechaga Saavedra, Mathias | Done |
| 3 | - | - | TSK-FL-02 | Driver Shift Screen & Shift/Emergency Models | Espinoza Orrego, Valentino | Done |
| 3 | - | - | TSK-FL-03 | QA & Visual Polish with Widget Tests | Acuache Lucas, Mathias J. | Done |
| 3 | US23 | Register a Passenger Account with DNI and Face Photo | TSK-FL-04 | API Client, Passenger Registration & Session | Fernández Linares, Alvaro | Done |
| 3 | US06 | Verify a Bus and Start a Passenger Journey | TSK-FL-05 | Journey by QR or Manual Code | Fernández Linares, Alvaro | Done |
| 3 | US08 | Submit a Passenger Panic Request with Message and Photo | TSK-FL-06 | Panic Request with Offline Queue | Fernández Linares, Alvaro | Done |
| 3 | US24 | Automatically End a Journey When Moving Away from the Bus | TSK-FL-07 | Separation Detector & Automatic Journey End | Fernández Linares, Alvaro | Done |
| 3 | US17 | Protect Role Access, Passenger Identity and Evidence | TSK-FL-08 | Per-Account Offline Queue & Journey Ownership | Fernández Linares, Alvaro | Done |
| 3 | US07 | Consult the Alerts Reported on My Bus | TSK-FL-09 | Bus Alerts Tab | Arechaga Saavedra, Mathias | Done |
| 3 | US09 | Consult the Status of My Passenger Panic Requests | TSK-FL-10 | My Requests List, Detail & Evidence Photo | Arechaga Saavedra, Mathias | Done |
| 3 | - | - | TSK-FL-11 | Prototype-Faithful UI Components & App Icon | Arechaga Saavedra, Mathias | Done |
| 3 | - | - | TSK-FL-12 | Lazy Tab Loading & Shell Tests | Fernández Linares, Alvaro | Done |
| 3 | - | - | TSK-FL-13 | Release 1.0.0+2 for Firebase App Distribution | Fernández Linares, Alvaro | Done |
| 3 | - | - | TSK-LP-04 | About-The-Product Video Section | Arechaga Saavedra, Mathias | Done |
| 3 | - | - | TSK-LP-05 | Smooth Scroll, Back-to-Top & Environment Template | Espinoza Orrego, Valentino | Done |
| 3 | - | - | TSK-LP-06 | Healthcheck Endpoint | Espinoza Orrego, Valentino | Done |
| 3 | - | - | TSK-LP-07 | Visual Polish & Accessible Motion | Delgado Arriola, Leonardo | Done |
| 3 | - | - | TSK-VD-05 | About-The-Team Video: Final Version with Testimonies | Arechaga Saavedra, Mathias | done |

#### 4.4.3.4. Development Evidence for Sprint Review

Durante el Sprint se implementaron en el repositorio de Web Services las solicitudes de pánico del pasajero y su revisión en el Bounded Context `safetycase` (paquetes `domain`, `application`, `infrastructure` e `interfaces`), el fin automático del viaje en `passenger`, la fuente de conteo y el aforo en `trip`, la vista de flota con aforo y grupos en `fleetmonitoring`, y el flujo de eventos para supervisores en el nuevo contexto `notification`. El trabajo se integró en `develop` mediante cinco Pull Requests, cada uno desde una rama `feature/` creada para una parte del circuito.

La tabla de commits de los Web Services cubre lo integrado en `develop` entre el 28/10/2026 y el 10/11/2026: 59 commits, de los cuales 54 son commits de implementación y pruebas y 5 son los commits de merge de los Pull Requests. Los commits anteriores a esa fecha no se incluyen. La ampliación del Sprint (del 11/11/2026 al 29/11/2026) se presenta después, por repositorio.

**Pulls integrados en `develop` (safebus-api).**

| PR | Rama de origen | Merge Commit Id | Commits | Contenido | Integrado el |
|---|---|---|:---:|---|---|
| #14 | `feature/safetycase-passenger-requests` | `56a87f1` | 12 | Solicitudes de pánico del pasajero con evidencia, grupos con umbral y vencimiento (US08) | 02/11/2026 |
| #15 | `feature/safetycase-approval` | `d14b569` | 11 | Aprobación y rechazo de grupos, emergencia de pasajero, cola de revisión y fotos de evidencia para el supervisor (US10) | 03/11/2026 |
| #16 | `feature/passenger-views-and-exit` | `c6eb8e2` | 10 | Consulta de solicitudes propias, grupos en el historial del bus y fin del viaje por separación automática (US09, US07, US24) | 03/11/2026 |
| #17 | `feature/occupancy-count` | `e73f3ca` | 13 | Fuentes de conteo, eventos de aforo, lectura del aforo y aforo en la vista de flota (US19, US11) | 03/11/2026 |
| #18 | `feature/live-notifications` | `8e4fe06` | 8 | Flujo de eventos en vivo y notificaciones de emergencias y de revisión (US20) | 04/11/2026 |

**Commits del Sprint (safebus-api).** Los commits se agrupan por la rama de la que provienen, en el orden de integración; al final se listan los commits de merge sobre `develop`.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on |
|------------|--------|-----------|----------------|---------------------|--------------|
| safebus-api | `feature/safetycase-passenger-requests` | `23271d8` | feat(passenger): expose a passenger's own journey through the facade | — | 02/11/2026 |
| safebus-api | `feature/safetycase-passenger-requests` | `3020b52` | feat(safetycase): add the passenger request group aggregate and policy | — | 02/11/2026 |
| safebus-api | `feature/safetycase-passenger-requests` | `f429758` | feat(safetycase): add the passenger request group repository | — | 02/11/2026 |
| safebus-api | `feature/safetycase-passenger-requests` | `e70cf67` | feat(safetycase): add the passenger request aggregate | — | 02/11/2026 |
| safebus-api | `feature/safetycase-passenger-requests` | `48829b7` | feat(safetycase): add the passenger request repository | — | 02/11/2026 |
| safebus-api | `feature/safetycase-passenger-requests` | `62d7b2d` | feat(safetycase): record passenger requests with threshold and late handling | — | 02/11/2026 |
| safebus-api | `feature/safetycase-passenger-requests` | `624d19d` | feat(safetycase): expire an overdue group lazily before a new request | — | 02/11/2026 |
| safebus-api | `feature/safetycase-passenger-requests` | `a5e61ce` | feat(safetycase): add the use case that expires overdue groups | — | 02/11/2026 |
| safebus-api | `feature/safetycase-passenger-requests` | `c9cd30b` | feat(safetycase): add scheduled expiry of overdue groups | — | 02/11/2026 |
| safebus-api | `feature/safetycase-passenger-requests` | `959e411` | feat(safetycase): add the passenger request endpoint | — | 02/11/2026 |
| safebus-api | `feature/safetycase-passenger-requests` | `bb568e5` | test(safetycase): cover window, late and attached requests over REST | — | 02/11/2026 |
| safebus-api | `feature/safetycase-passenger-requests` | `ab209be` | test(safetycase): cover concurrent passenger requests on one shift | — | 02/11/2026 |
| safebus-api | `feature/safetycase-approval` | `c9fc1fd` | feat(safetycase): add approve, decline and close transitions to the group | — | 03/11/2026 |
| safebus-api | `feature/safetycase-approval` | `8f4b0a2` | feat(safetycase): add the passenger emergency activated from a group | — | 03/11/2026 |
| safebus-api | `feature/safetycase-approval` | `6fcbab2` | feat(safetycase): add group approval and decline services | — | 03/11/2026 |
| safebus-api | `feature/safetycase-approval` | `6d6f4cf` | feat(safetycase): add the group decision endpoints | — | 03/11/2026 |
| safebus-api | `feature/safetycase-approval` | `b5fa51d` | feat(safetycase): close the group when its emergency closes | — | 03/11/2026 |
| safebus-api | `feature/safetycase-approval` | `f8ab074` | feat(safetycase): add the prioritized review queue | — | 03/11/2026 |
| safebus-api | `feature/safetycase-approval` | `c41ec8d` | feat(shared): add image loading to the image storage port | — | 03/11/2026 |
| safebus-api | `feature/safetycase-approval` | `1432aec` | feat(safetycase): serve group evidence photos to supervisors | — | 03/11/2026 |
| safebus-api | `feature/safetycase-approval` | `7c308e3` | test(safetycase): cover concurrent group decisions | — | 03/11/2026 |
| safebus-api | `feature/safetycase-approval` | `ed92c2b` | test(safetycase): cover driver emergencies and closed shifts with open groups | — | 03/11/2026 |
| safebus-api | `feature/safetycase-approval` | `5aed849` | test(safetycase): cover collecting and approved groups with driver panic and expiry | — | 03/11/2026 |
| safebus-api | `feature/passenger-views-and-exit` | `faccc94` | refactor(shared): add a shared future-skew policy constant | — | 03/11/2026 |
| safebus-api | `feature/passenger-views-and-exit` | `af013dc` | feat(passenger): record the automatic separation summary on the journey | — | 03/11/2026 |
| safebus-api | `feature/passenger-views-and-exit` | `c53448c` | feat(passenger): accept automatic separation and the original end time | — | 03/11/2026 |
| safebus-api | `feature/passenger-views-and-exit` | `dc69879` | test(passenger): cover concurrent journey ends | — | 03/11/2026 |
| safebus-api | `feature/passenger-views-and-exit` | `a5db00c` | fix(safetycase): answer a retried request with its original after the journey ends | — | 03/11/2026 |
| safebus-api | `feature/passenger-views-and-exit` | `de62788` | test(safetycase): verify requests and emergencies survive the end of a journey | — | 03/11/2026 |
| safebus-api | `feature/passenger-views-and-exit` | `0fe1223` | feat(safetycase): give request groups a public reference | — | 03/11/2026 |
| safebus-api | `feature/passenger-views-and-exit` | `38f7147` | feat(safetycase): list and read the passenger's own requests | — | 03/11/2026 |
| safebus-api | `feature/passenger-views-and-exit` | `1684282` | feat(safetycase): serve the evidence photo to its owner | — | 03/11/2026 |
| safebus-api | `feature/passenger-views-and-exit` | `4ca12a8` | feat(safetycase): include request groups in the bus safety history | — | 03/11/2026 |
| safebus-api | `feature/occupancy-count` | `f55cae3` | feat(fleet): expose bus capacities in batch through the facade | — | 03/11/2026 |
| safebus-api | `feature/occupancy-count` | `0dfaa8d` | feat(trip): add the counting source aggregate with a hashed key | — | 03/11/2026 |
| safebus-api | `feature/occupancy-count` | `15d0d1d` | feat(trip): add the bus occupancy aggregate with sequence rules | — | 03/11/2026 |
| safebus-api | `feature/occupancy-count` | `07c8421` | feat(shared): authenticate counting sources by key as DEVICE | — | 03/11/2026 |
| safebus-api | `feature/occupancy-count` | `3c2441b` | feat(trip): add counting source registration, rotation and revocation | — | 03/11/2026 |
| safebus-api | `feature/occupancy-count` | `f7da3b3` | feat(trip): add occupancy initialization and heartbeat endpoints | — | 03/11/2026 |
| safebus-api | `feature/occupancy-count` | `12dad93` | feat(trip): add the occupancy event endpoint | — | 03/11/2026 |
| safebus-api | `feature/occupancy-count` | `212b23b` | feat(trip): add the supervisor occupancy read endpoint | — | 03/11/2026 |
| safebus-api | `feature/occupancy-count` | `940993e` | test(trip): cover concurrent occupancy events | — | 03/11/2026 |
| safebus-api | `feature/occupancy-count` | `f9775b4` | feat(trip): expose occupancy through the trip facade | — | 03/11/2026 |
| safebus-api | `feature/occupancy-count` | `8a9efa0` | feat(safetycase): expose open request groups through the facade | — | 03/11/2026 |
| safebus-api | `feature/occupancy-count` | `07590c7` | feat(fleet): add occupancy and passenger groups to the fleet overview | — | 03/11/2026 |
| safebus-api | `feature/occupancy-count` | `1a923d2` | fix(fleet): count only contributors in the group request count | — | 03/11/2026 |
| safebus-api | `feature/live-notifications` | `43d8bee` | feat(shared): add a too-many-requests exception | — | 04/11/2026 |
| safebus-api | `feature/live-notifications` | `45666e0` | feat(notification): add the subscription registry with caps | — | 04/11/2026 |
| safebus-api | `feature/live-notifications` | `726930d` | feat(notification): add bounded delivery with subscriber isolation | — | 04/11/2026 |
| safebus-api | `feature/live-notifications` | `dceea20` | feat(notification): add the authenticated supervisor event stream | — | 04/11/2026 |
| safebus-api | `feature/live-notifications` | `ed8d9be` | feat(safetycase): expose the group reference in the review queue | — | 04/11/2026 |
| safebus-api | `feature/live-notifications` | `39f74a3` | feat(safetycase): notify supervisors of driver emergencies after commit | — | 04/11/2026 |
| safebus-api | `feature/live-notifications` | `938d585` | feat(safetycase): notify review required and approved emergencies | — | 04/11/2026 |
| safebus-api | `feature/live-notifications` | `4d8c5a0` | test(notification): cover delivery time and recovery over a real server | — | 04/11/2026 |
| safebus-api | `develop` | `56a87f1` | Merge pull request #14 from upc-pre-202620-1acc0238-4939-dreamteam/feature/safetycase-passenger-requests | Feature/safetycase passenger requests | 02/11/2026 |
| safebus-api | `develop` | `d14b569` | Merge pull request #15 from upc-pre-202620-1acc0238-4939-dreamteam/feature/safetycase-approval | Feature/safetycase approval | 03/11/2026 |
| safebus-api | `develop` | `c6eb8e2` | Merge pull request #16 from upc-pre-202620-1acc0238-4939-dreamteam/feature/passenger-views-and-exit | Feature/passenger views and exit | 03/11/2026 |
| safebus-api | `develop` | `e73f3ca` | Merge pull request #17 from upc-pre-202620-1acc0238-4939-dreamteam/feature/occupancy-count | Feature/occupancy count | 03/11/2026 |
| safebus-api | `develop` | `8e4fe06` | Merge pull request #18 from upc-pre-202620-1acc0238-4939-dreamteam/feature/live-notifications | Feature/live notifications | 04/11/2026 |

Los 54 commits de implementación y pruebas de este Sprint fueron escritos con la identidad de Git `ORION-tech-c`; el detalle de la autoría por semana se presenta en la sección 4.4.3.9.

**Web Services: ampliación del Sprint (safebus-api).** Del 11/11/2026 al 29/11/2026 se integraron en `develop` dos Pull Requests con 3 commits. El primero agrega `busId` y `shiftId` a la respuesta de `POST /api/v1/journeys`, que la aplicación Flutter necesita para consultar la ubicación de la unidad (fin automático del viaje) y el historial de seguridad del bus (Alertas del bus). El segundo corrige dos fallas detectadas al probar el registro desde la aplicación: las fotos de rostro mayores de 64 KB se rechazaban porque la columna de imagen se creaba en MySQL como `BLOB`, y cualquier error de integridad se informaba como DNI ya registrado.

| PR | Rama de origen | Merge Commit Id | Commits | Contenido | Integrado el |
|---|---|---|:---:|---|---|
| #20 | `feature/journey-bus-reference` | `b61413f` | 1 | `busId` y `shiftId` en la respuesta de inicio del viaje (US07, US24) | 28/11/2026 |
| #21 | `fix/stored-image-column-size` | `e2d83c3` | 2 | Columna de imagen `MEDIUMBLOB` en MySQL y respuesta `DNI_ALREADY_REGISTERED` solo ante duplicados reales | 28/11/2026 |

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on |
|------------|--------|-----------|----------------|---------------------|--------------|
| safebus-api | `feature/journey-bus-reference` | `edfaeab` | feat(passenger): include busId and shiftId in the start-journey response | POST /api/v1/journeys (201 and 200) now returns busId and shiftId so the | 28/11/2026 |
| safebus-api | `fix/stored-image-column-size` | `a15ebab` | fix(shared): map stored image data to MEDIUMBLOB on MySQL | A Lob byte[] without a length became a 64 KiB BLOB in MySQL, so face photos were rejected with 'Data too long'. Declaring the MEDIUMBLOB maximum keeps H2 unc... | 28/11/2026 |
| safebus-api | `fix/stored-image-column-size` | `c1ae1b3` | fix(passenger): report DNI_ALREADY_REGISTERED only for real duplicates | After the retry, an integrity failure is a conflict only if the DNI or login already exists. Any other integrity error is rethrown and answered as a generic... | 28/11/2026 |
| safebus-api | `develop` | `b61413f` | Merge pull request #20 from upc-pre-202620-1acc0238-4939-dreamteam/feature/journey-bus-reference | Feature/journey bus reference | 28/11/2026 |
| safebus-api | `develop` | `e2d83c3` | Merge pull request #21 from upc-pre-202620-1acc0238-4939-dreamteam/fix/stored-image-column-size | Fix/stored image column size | 28/11/2026 |

##### Aplicación móvil Android (safebus-mobile)

La aplicación Android de Supervisor y Conductor dejó de usar las cuentas locales del prototipo y se conectó a los Web Services. Está organizada en los contextos `iam`, `fleet`, `trip`, `safetycase` y `shared`, con capas `domain`, `data` y `ui`, y conserva datos locales cifrados y envíos pendientes para los flujos que admiten reintento. Desde el 20/11/2026 la aplicación es exclusiva del personal de la empresa: el segmento Pasajero corresponde a la aplicación Flutter. Entre el 28/10/2026 y el 29/11/2026 se integraron en `develop` 112 commits sin merge. La mayoría llegó desde ramas `feature/` integradas por avance rápido (*fast-forward*), por lo que no generan commit de merge; las ramas de diagnóstico y de firma de release se integraron mediante los Pull Requests #1 y #2.

| Rama de origen | Commits | Integración en `develop` | Contenido | Autor en Git |
|---|:---:|---|---|---|
| `feature/mobile-core-api-integration` | 51 | Avance rápido, 10/11/2026 | Cliente de la API con sesión JWT y red segura, envíos pendientes cifrados, flota y formularios del supervisor (buses, conductores, rutas, asignaciones y capacidad), activación y cierre de turnos, envío de posiciones, emergencias, cola de revisión con evidencia, decisiones y flujo de eventos del supervisor | leodev77 |
| `feature/mobile-remaining-api-workflows` | 19 | Avance rápido, 10/11/2026 | Fuentes de conteo y contador autorizado con eventos ordenados, formulario de contacto y disponibilidad del servicio, detalle privado de solicitudes y pruebas contra el backend real | leodev77 |
| `feature/mobile-lint-cleanup` | 8 | Avance rápido, 10/11/2026 | Correcciones de análisis estático, plurales en español, preferencias y URI con APIs de Kotlin, Target API 37 y acceso al backend local | leodev77 |
| `feature/mobile-final-run-guide` | 1 | Avance rápido, 10/11/2026 | Guía de ejecución con el backend | leodev77 |
| `feature/mobile-chapter3-redesign` | 8 | Avance rápido, 11/11/2026 | Interfaz alineada al capítulo 3 del informe: paleta, componentes accesibles, registro guiado, filtros de reportes y presentación en inglés y español formal | leodev77 |
| `feature/mobile-provision-feedback` | 3 | Avance rápido, 11/11/2026 | Progreso visible y diálogos de resultado al guardar recursos, y fechas pegadas en las asignaciones | leodev77 |
| `feature/mobile-staff-calendar` | 8 | Avance rápido, 20/11/2026 | Selección de fechas con calendario y reloj, formato de la credencial del bus, acceso exclusivo del personal y retiro de los flujos de pasajero | leodev77 |
| `feature/railway-staff-verification` | 1 | PR #1, 23/11/2026 | Prueba del recorrido del personal con calendario contra Railway | leodev77 |
| `feature/mobile-account-diagnostics` | 8 | PR #1, 23/11/2026 | Tarjeta de diagnóstico en Cuenta (versión, servidor y envíos pendientes), plantillas de configuración local y patrones de `.gitignore` | Valentino Espinoza |
| `feat/firebase-distribution` | 3 | PR #2, 23/11/2026 | Firma de release desde `keystore.properties` y exclusión de keystores y configuración de Firebase | ORION-tech-c |
| `feature/mobile-icon-visual` | 2 | Avance rápido, 29/11/2026 | Ícono adaptativo y versión monocroma para íconos temáticos | mathias |

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on |
|------------|--------|-----------|----------------|---------------------|--------------|
| safebus-mobile | `feature/mobile-core-api-integration` | `b296a34` | feat(shared): define typed results and establish JVM tests | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `119ed51` | feat(iam): model expiring role-scoped sessions | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `773e3a3` | feat(shared): encrypt account records with Android Keystore | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `24a1980` | feat(shared): add authenticated HTTP transport and multipart uploads | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `bc6b3e1` | feat(iam): map authentication responses to protected sessions | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `016e141` | feat(iam): authenticate and restore encrypted backend sessions | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `5e02735` | feat(iam): validate credentials before authentication | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `171b5da` | feat(shared): expose immutable asynchronous screen state | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `fa55bb7` | feat(shared): persist idempotent requests for encrypted retry | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `64b12ba` | feat(shared): bound private photographic attachments | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `42fb690` | feat(trip): model assignments shifts and trustworthy positions | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `af2e67a` | feat(trip): connect assignments and persist acknowledged shifts | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `5fb568b` | feat(passenger): model verified journeys and automatic exit policy | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `9562598` | feat(passenger): connect registration journeys and durable closure | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `aabb9f5` | feat(safetycase): define private requests and redacted safety history | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `a2c6859` | feat(safetycase): connect emergencies evidence and supervisor decisions | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `71e3b3f` | feat(fleet): validate provisioning and preserve unavailable readings | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `d6caac2` | feat(fleet): connect monitoring capacity and resource provisioning | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `cf9d848` | feat(iam): drive authentication screens from session state | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `1d3ed79` | feat(trip): reflect confirmed shift transitions in immutable UI state | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `59bfa36` | feat(passenger): present verified travel and pending closure states | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `3977a2d` | feat(safetycase): drive request review and panic interaction states | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `1daedf7` | feat(fleet): expose confirmed monitoring and provisioning results | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `89b7960` | feat(safetycase): reconnect supervisor event stream for reconciliation | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `9506fb4` | feat(trip): coordinate reliable location and automatic journey closure | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `b191b2d` | feat(shared): add accessible dark interface and explicit error feedback | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `22814e2` | feat(shared): validate selected photos before private uploads | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `45f576b` | feat(shared): accept real QR credentials and private photo selection | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `9f46dae` | feat(iam): connect credential and passenger registration forms | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `94be4a4` | feat(trip): connect driver shift controls and tracking feedback | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `1008dd7` | feat(passenger): connect verified journey controls and manual exit | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `0763fd4` | feat(safetycase): connect private evidence and supervisor review screens | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `c3550c3` | feat(fleet): connect live fleet list and supervisor management forms | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `cd38e6f` | feat(shared): compose account-scoped backend repositories and screens | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `84d6078` | feat(shared): configure secure networking and foreground location | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `b134b3c` | feat(shared): expose pending synchronization and rejected delivery states | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `73af930` | feat(shared): launch connected role flows and authenticated navigation | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `526fb83` | fix(passenger): preserve closure time across clock skew and retries | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `1956d17` | test(core): verify complete role lifecycle against the real backend | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `ffcd60b` | feat(shared): retry encrypted pending operations when network returns | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `fa6a22b` | fix(trip): preserve sampling cadence during network operations | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `a7fa05b` | fix(safetycase): discard stale history and unauthorized evidence state | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `a712fb5` | test(core): exercise connected role navigation through Compose screens | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `afef1bc` | fix(shared): manage scoped ViewModels through the public provider | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `c198452` | fix(shared): restrict development cleartext to explicit local hosts | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `55b6cf7` | fix(core): explain backend rejection reasons in Spanish resources | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `f68b503` | fix(safetycase): distinguish rejected alerts from pending deliveries | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `4db8ad0` | feat(safetycase): show durable pending requests and decision timestamps | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `cdbe564` | feat(fleet): retain freshness timestamps and passenger group counts | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `5fd3ff1` | feat(safetycase): attach available driver position to panic delivery | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `529a24c` | fix(passenger): stop collection when bus access is revoked | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-remaining-api-workflows` | `ee7c904` | feat(trip): model counting sources and ordered device commands | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-remaining-api-workflows` | `c680025` | feat(shared): isolate counting device authentication from user tokens | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-remaining-api-workflows` | `e633fd9` | feat(trip): connect source management and individual occupancy queries | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-remaining-api-workflows` | `c84ac7a` | feat(trip): persist ordered count commands before device delivery | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-remaining-api-workflows` | `cae2c9e` | feat(trip): deliver initialization heartbeat and sequenced count events | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-remaining-api-workflows` | `3170ab8` | feat(trip): expose confirmed source changes and pending counter state | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-remaining-api-workflows` | `e84ab39` | feat(trip): add source administration and authorized counter screens | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-remaining-api-workflows` | `d660673` | feat(shared): define consented company contact submissions | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-remaining-api-workflows` | `d479267` | feat(shared): connect service health and durable contact submission | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-remaining-api-workflows` | `ddafa09` | feat(shared): expose service availability and contact delivery state | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-remaining-api-workflows` | `efae8ee` | feat(shared): add consented contact form and service availability check | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-remaining-api-workflows` | `22b98ef` | feat(safetycase): fetch individual owned requests from protected endpoint | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-remaining-api-workflows` | `7f4b73f` | feat(safetycase): isolate private request detail loading state | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-remaining-api-workflows` | `81f5bd3` | feat(safetycase): show refreshed private request details | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-remaining-api-workflows` | `9ae2b4a` | feat(core): wire remaining backend workflows into role navigation | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-remaining-api-workflows` | `98a2325` | fix(trip): isolate pending count events by registered source | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-remaining-api-workflows` | `b1b5785` | test(core): exercise remaining API contracts against the real backend | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-remaining-api-workflows` | `17f50b0` | test(core): verify source management and count delivery through Compose | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-remaining-api-workflows` | `fd5d030` | fix(trip): discard one-time credentials after leaving source management | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-lint-cleanup` | `b98cbdb` | fix(shared): clarify Spanish status and registration version text | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-lint-cleanup` | `6453a32` | fix(fleet): render passenger and safety quantities with plurals | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-lint-cleanup` | `95ff514` | fix(fleet): use Kotlin URI conversion for map navigation | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-lint-cleanup` | `c0d8e6e` | fix(shared): save connection settings with Kotlin preferences editor | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-lint-cleanup` | `a83afc2` | build(android): update existing tools and migrate Compose test APIs | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-lint-cleanup` | `f2f05e8` | fix(shared): cover the Spanish many plural category | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-lint-cleanup` | `2f294fb` | feat(shared): identify local servers without resolving public hosts | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-lint-cleanup` | `bd8ea39` | fix(android): target API 37 and request local backend access | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-final-run-guide` | `f139d8c` | docs(mobile): document backend setup and final Android execution | — | 10/11/2026 |
| safebus-mobile | `feature/mobile-chapter3-redesign` | `9c7e342` | feat(ui): restore report palette and accessible visual components | — | 11/11/2026 |
| safebus-mobile | `feature/mobile-chapter3-redesign` | `cf369af` | feat(iam): restore welcome and guided account registration | — | 11/11/2026 |
| safebus-mobile | `feature/mobile-chapter3-redesign` | `2464592` | feat(trip): align unit and journey screens with report layouts | — | 11/11/2026 |
| safebus-mobile | `feature/mobile-chapter3-redesign` | `d42b0a7` | feat(safetycase): add request review and prioritized case layouts | — | 11/11/2026 |
| safebus-mobile | `feature/mobile-chapter3-redesign` | `7621926` | feat(fleet): add report filters and guided assignment review | — | 11/11/2026 |
| safebus-mobile | `feature/mobile-chapter3-redesign` | `08fe2f8` | feat(ui): complete English and formal Spanish presentation | — | 11/11/2026 |
| safebus-mobile | `feature/mobile-chapter3-redesign` | `523056d` | feat(ui): align support screens and verify accessible report layouts | — | 11/11/2026 |
| safebus-mobile | `feature/mobile-chapter3-redesign` | `9a7e262` | feat(ui): separate scan and case review navigation steps | — | 11/11/2026 |
| safebus-mobile | `feature/mobile-provision-feedback` | `3dbdff4` | fix(fleet): retain save outcomes across background refreshes | — | 11/11/2026 |
| safebus-mobile | `feature/mobile-provision-feedback` | `a09b261` | fix(fleet): show visible save progress and result dialogs | — | 11/11/2026 |
| safebus-mobile | `feature/mobile-provision-feedback` | `6709950` | fix(fleet): trim pasted assignment dates before validation | — | 11/11/2026 |
| safebus-mobile | `feature/mobile-staff-calendar` | `36bb087` | feat(ui): add calendar and clock selection controls | — | 20/11/2026 |
| safebus-mobile | `feature/mobile-staff-calendar` | `abfbedb` | feat(iam): restrict Android sessions to company staff | — | 20/11/2026 |
| safebus-mobile | `feature/mobile-staff-calendar` | `c0359fa` | feat(fleet): select assignment dates with calendar and clock | — | 20/11/2026 |
| safebus-mobile | `feature/mobile-staff-calendar` | `77a2674` | feat(fleet): own the shared bus credential format | — | 20/11/2026 |
| safebus-mobile | `feature/mobile-staff-calendar` | `13ec29f` | test(ui): cover calendar day changes through selection | — | 20/11/2026 |
| safebus-mobile | `feature/mobile-staff-calendar` | `26c22c6` | feat(ui): remove passenger access from the bundled prototype | — | 20/11/2026 |
| safebus-mobile | `feature/mobile-staff-calendar` | `67e58e2` | feat(mobile): remove passenger workflows and retain staff operations | — | 20/11/2026 |
| safebus-mobile | `feature/mobile-staff-calendar` | `a424c8a` | docs(mobile): document staff roles and calendar assignments | — | 20/11/2026 |
| safebus-mobile | `feature/railway-staff-verification` | `a43f21c` | test(mobile): verify staff calendar workflows against Railway | — | 20/11/2026 |
| safebus-mobile | `feat/firebase-distribution` | `0ce5291` | chore(git): ignore keystores and Firebase config | — | 22/11/2026 |
| safebus-mobile | `feat/firebase-distribution` | `bdf641b` | build(app): sign release builds from keystore.properties | — | 22/11/2026 |
| safebus-mobile | `feat/firebase-distribution` | `904afc5` | docs(build): add keystore.properties.example template | — | 22/11/2026 |
| safebus-mobile | `feature/mobile-account-diagnostics` | `f3ed469` | chore(git): expand gitignore patterns for build caches and android artifacts | — | 23/11/2026 |
| safebus-mobile | `feature/mobile-account-diagnostics` | `1fdfd4c` | chore(config): provide local properties and environment setup examples | — | 23/11/2026 |
| safebus-mobile | `feature/mobile-account-diagnostics` | `a05fdff` | feat(iam): define system diagnostics and build information model | — | 23/11/2026 |
| safebus-mobile | `feature/mobile-account-diagnostics` | `75af2d6` | test(iam): unit test system diagnostics formatting and status validation | — | 23/11/2026 |
| safebus-mobile | `feature/mobile-account-diagnostics` | `02f6e34` | feat(iam): add localized string resources for system diagnostics | — | 23/11/2026 |
| safebus-mobile | `feature/mobile-account-diagnostics` | `3099208` | feat(ui): implement DiagnosticsCard composable for account screen | — | 23/11/2026 |
| safebus-mobile | `feature/mobile-account-diagnostics` | `68c9eb2` | feat(ui): integrate diagnostics and server info in AccountScreen | — | 23/11/2026 |
| safebus-mobile | `feature/mobile-account-diagnostics` | `5cade55` | docs(iam): document environment configuration and diagnostics screen in README | — | 23/11/2026 |
| safebus-mobile | `feature/mobile-icon-visual` | `86d95a9` | feat(branding): Adaptive Icon | — | 29/11/2026 |
| safebus-mobile | `feature/mobile-icon-visual` | `874972a` | feat(branding): icon resources and theme | — | 29/11/2026 |
| safebus-mobile | `develop` | `3dc79e9` | Merge pull request #1 from upc-pre-202620-1acc0238-4939-dreamteam/feature/mobile-account-diagnostics | Feature/mobile account diagnostics | 23/11/2026 |
| safebus-mobile | `develop` | `cd9c47c` | Merge pull request #2 from upc-pre-202620-1acc0238-4939-dreamteam/feat/firebase-distribution | Feat/firebase distribution | 23/11/2026 |

##### Aplicación móvil Flutter (safebus-mobile-flutter)

La aplicación Flutter está dirigida solo al segmento Pasajero y abre directamente en su flujo de inicio de sesión y registro. Usa una arquitectura por features (`data`, `domain` y `ui`), inyección con `AppScope` (`InheritedWidget`) y estado con `ChangeNotifier`, un cliente HTTP único que agrega el token Bearer y traduce al español los errores del backend, y una cola local en SQLite (Drift) para las solicitudes de pánico sin conexión. La aplicación arrancó el 10/11/2026 con el proyecto base y el rol conductor; el 28/11/2026, al retirar el selector de rol, se integraron los flujos del pasajero y las pestañas Alertas del bus y Mis solicitudes, cuyos componentes visuales replican los del prototipo nativo del capítulo 3. Entre el 28/10/2026 y el 29/11/2026 se integraron en `develop` 26 commits sin merge mediante 11 Pull Requests; la rama `feature/add-bus-alerts` se integró por avance rápido después de fusionar en ella `develop`.

| PR | Rama de origen | Merge Commit Id | Commits | Contenido | Integrado el |
|---|---|---|:---:|---|---|
| #1 | `feature/flutter-driver-and-models` | `2c227fc` | 8 | Modelos de turno y emergencia, pantalla del turno del conductor y sus pruebas | 23/11/2026 |
| #2 | `feature/flutter-qa-and-visual-polish` | `87ac403` | 4 | Ajustes visuales de los placeholders de rol y pruebas de widgets | 27/11/2026 |
| #3 | `feature/passenger-api-auth` | `67eeacf` | 1 | Cliente de la API, registro del pasajero y sesión (US23, US16) | 28/11/2026 |
| #4 | `feature/passenger-journey` | `7ed1b56` | 1 | Inicio del viaje por QR o código manual y recuperación al reabrir (US06) | 28/11/2026 |
| #5 | `feature/passenger-panic-request` | `93e7236` | 1 | Solicitud de pánico con cola local sin conexión (US08) | 28/11/2026 |
| #6 | `feature/passenger-auto-exit` | `df011f7` | 2 | Fin automático del viaje al alejarse de la unidad (US24) | 28/11/2026 |
| #7 | `feature/passenger-outbox-owner` | `a8cc78d` | 1 | Cola de solicitudes aislada por cuenta (US17) | 28/11/2026 |
| #8 | `feature/passenger-journey-owner` | `2271ea0` | 2 | Viaje activo y fin pendiente aislados por cuenta (US17) | 28/11/2026 |
| #9 | `fix/bus-qr-format` | `09e13fe` | 1 | Envío solo del código del QR `safebus://bus/{id}?code=` | 28/11/2026 |
| #10 | `fix/tests-after-bus-alerts` | `5a40e84` | 1 | Carga de Alertas del bus y Mis solicitudes al abrir su pestaña, y pruebas del shell | 29/11/2026 |
| #11 | `chore/release-1.0.0` | `e9a0dbb` | 1 | Versión 1.0.0+2 para la distribución | 29/11/2026 |

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on |
|------------|--------|-----------|----------------|---------------------|--------------|
| safebus-mobile-flutter | `develop` | `dab6a9e` | Entrega inicial del 30%: base del proyecto + rol Conductor en Flutter | — | 10/11/2026 |
| safebus-mobile-flutter | `feature/flutter-driver-and-models` | `1bfc17d` | feat(models): add status helpers and route formatting to Shift model | — | 23/11/2026 |
| safebus-mobile-flutter | `feature/flutter-driver-and-models` | `f6046e8` | test(models): add unit tests for Shift model and copyWith operations | — | 23/11/2026 |
| safebus-mobile-flutter | `feature/flutter-driver-and-models` | `42c546e` | feat(driver): display shift validation confirmation notice in driver view | — | 23/11/2026 |
| safebus-mobile-flutter | `feature/flutter-driver-and-models` | `34e4115` | test(driver): add widget tests for DriverShiftScreen components and actions | — | 23/11/2026 |
| safebus-mobile-flutter | `feature/flutter-driver-and-models` | `82dc820` | feat(models): define EmergencyIncident model with status and priority metadata | — | 23/11/2026 |
| safebus-mobile-flutter | `feature/flutter-driver-and-models` | `7fe5577` | test(models): add unit tests for EmergencyIncident model and priority attributes | — | 23/11/2026 |
| safebus-mobile-flutter | `feature/flutter-driver-and-models` | `0771d99` | refactor(driver): polish DriverEmergencySentScreen and clean constructor lints | — | 23/11/2026 |
| safebus-mobile-flutter | `feature/flutter-driver-and-models` | `4fda0b3` | docs(mobile): document models and test coverage in project README | — | 23/11/2026 |
| safebus-mobile-flutter | `feature/flutter-qa-and-visual-polish` | `2916716` | style: replace deprecated withOpacity with withValues | — | 27/11/2026 |
| safebus-mobile-flutter | `feature/flutter-qa-and-visual-polish` | `ebc6aaa` | style(widgets): improve RolePendingBody layout with role icon and item cards | — | 27/11/2026 |
| safebus-mobile-flutter | `feature/flutter-qa-and-visual-polish` | `81d74d7` | style(passenger): use role icon and color in PassengerPlaceholderScreen | — | 27/11/2026 |
| safebus-mobile-flutter | `feature/flutter-qa-and-visual-polish` | `4f9d065` | test(passenger): add widget tests for PassengerPlaceholderScreen | — | 27/11/2026 |
| safebus-mobile-flutter | `feature/passenger-api-auth` | `bb1e127` | feat(passenger): add API client, registration and session for passenger-only app | - Single ApiClient (Bearer, timeouts, multipart, bytes) with backend errors | 28/11/2026 |
| safebus-mobile-flutter | `feature/passenger-journey` | `2b24b7d` | feat(journey): start a journey by QR or manual code and recover it on reopen | - Mi viaje tab: scan the bus QR (mobile_scanner) or type the code, show | 28/11/2026 |
| safebus-mobile-flutter | `feature/passenger-panic-request` | `c5c9ba9` | feat(panic-request): send security requests with offline Drift queue (US08) | Passengers can report an incident from an active journey (message + incident | 28/11/2026 |
| safebus-mobile-flutter | `feature/passenger-auto-exit` | `09236ca` | feat(journey): end journey automatically when passenger leaves the bus (US24) | Pure Dart SeparationDetector (>100 m for 60 s, fresh and accurate samples, | 28/11/2026 |
| safebus-mobile-flutter | `feature/passenger-auto-exit` | `13b32d4` | docs(readme): list panic_request and location modules in the architecture tree | — | 28/11/2026 |
| safebus-mobile-flutter | `feature/passenger-outbox-owner` | `02bf621` | fix(panic-request): scope the offline outbox to the owning account | Each queued request now stores the account id (JWT sub). Listing, retrying | 28/11/2026 |
| safebus-mobile-flutter | `feature/passenger-journey-owner` | `1f474e4` | fix(journey): scope active journey and pending end to the owning account | The active journey and the pending journey ends are stored per account (JWT | 28/11/2026 |
| safebus-mobile-flutter | `feature/passenger-journey-owner` | `dfd426e` | docs(journey): drop obsolete account-switch limitation | — | 28/11/2026 |
| safebus-mobile-flutter | `fix/bus-qr-format` | `5a53c7a` | fix(journey): send only the code from safebus://bus/{id}?code= bus QRs | The Supervisor app emits the bus QR as safebus://bus/{id}?code={credential} but | 28/11/2026 |
| safebus-mobile-flutter | `feature/add-bus-alerts` | `93ac625` | feat: Alertas de bus y otros | — | 28/11/2026 |
| safebus-mobile-flutter | `feature/add-bus-alerts` | `0db8d9b` | feat: alertas del bus e icono de la app | — | 28/11/2026 |
| safebus-mobile-flutter | `fix/tests-after-bus-alerts` | `2d9c8b2` | fix(passenger): load alerts and requests only when their tab is opened | PassengerShell built all four tabs at once, so Mis solicitudes called | 29/11/2026 |
| safebus-mobile-flutter | `chore/release-1.0.0` | `c01c350` | chore(release): bump version to 1.0.0+2 | — | 29/11/2026 |
| safebus-mobile-flutter | `develop` | `2c227fc` | Merge pull request #1 from upc-pre-202620-1acc0238-4939-dreamteam/feature/flutter-driver-and-models | Feature/flutter driver and models | 23/11/2026 |
| safebus-mobile-flutter | `develop` | `87ac403` | Merge pull request #2 from upc-pre-202620-1acc0238-4939-dreamteam/feature/flutter-qa-and-visual-polish | Feature/flutter qa and visual polish | 27/11/2026 |
| safebus-mobile-flutter | `develop` | `67eeacf` | Merge pull request #3 from upc-pre-202620-1acc0238-4939-dreamteam/feature/passenger-api-auth | Feature/passenger api auth | 28/11/2026 |
| safebus-mobile-flutter | `develop` | `7ed1b56` | Merge pull request #4 from upc-pre-202620-1acc0238-4939-dreamteam/feature/passenger-journey | Feature/passenger journey | 28/11/2026 |
| safebus-mobile-flutter | `develop` | `93e7236` | Merge pull request #5 from upc-pre-202620-1acc0238-4939-dreamteam/feature/passenger-panic-request | Feature/passenger panic request | 28/11/2026 |
| safebus-mobile-flutter | `develop` | `df011f7` | Merge pull request #6 from upc-pre-202620-1acc0238-4939-dreamteam/feature/passenger-auto-exit | Feature/passenger auto exit | 28/11/2026 |
| safebus-mobile-flutter | `develop` | `a8cc78d` | Merge pull request #7 from upc-pre-202620-1acc0238-4939-dreamteam/feature/passenger-outbox-owner | Feature/passenger outbox owner | 28/11/2026 |
| safebus-mobile-flutter | `develop` | `2271ea0` | Merge pull request #8 from upc-pre-202620-1acc0238-4939-dreamteam/feature/passenger-journey-owner | Feature/passenger journey owner | 28/11/2026 |
| safebus-mobile-flutter | `develop` | `09e13fe` | Merge pull request #9 from upc-pre-202620-1acc0238-4939-dreamteam/fix/bus-qr-format | Fix/bus qr format | 28/11/2026 |
| safebus-mobile-flutter | `develop` | `5a40e84` | Merge pull request #10 from upc-pre-202620-1acc0238-4939-dreamteam/fix/tests-after-bus-alerts | Fix/tests after bus alerts | 29/11/2026 |
| safebus-mobile-flutter | `develop` | `e9a0dbb` | Merge pull request #11 from upc-pre-202620-1acc0238-4939-dreamteam/chore/release-1.0.0 | Chore/release 1.0.0 | 29/11/2026 |

Además de los commits de la tabla, `develop` registra el commit `be81429`, con el que se fusionó `develop` en `feature/add-bus-alerts` antes de integrarla.

##### Landing Page (safebus-landing)

En la Landing Page se agregó la sección del video About-The-Product, se refinó el logo y su tamaño adaptable, se añadió un endpoint de verificación de estado del servidor con su prueba, navegación con desplazamiento suave y botón de regreso al inicio, y mejoras visuales con animaciones que respetan la preferencia de movimiento reducido del sistema. Entre el 28/10/2026 y el 29/11/2026 se integraron en `main` 13 commits sin merge, dos de ellos mediante Pull Requests.

| PR | Rama de origen | Merge Commit Id | Commits | Contenido | Integrado el |
|---|---|---|:---:|---|---|
| #1 | `feature/landing-ux-improvements` | `3dc7ab5` | 3 | Desplazamiento suave, botón de regreso al inicio, plantilla de entorno y documentación | 23/11/2026 |
| #2 | `feature/landing-healthcheck-api` | `50ff2d1` | 2 | Endpoint de verificación de estado y su prueba | 23/11/2026 |

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on |
|------------|--------|-----------|----------------|---------------------|--------------|
| safebus-landing | `main` | `e4ab11f` | feat: add-video-aboutproduct | — | 11/11/2026 |
| safebus-landing | `main` | `cd84911` | fix(build): restore required landing page source modules | — | 11/11/2026 |
| safebus-landing | `main` | `abb871a` | feat(brand): refine safebus logo and increase responsive sizing | — | 11/11/2026 |
| safebus-landing | `main` | `6b00536` | feat(ui): polish landing visuals and accessible motion | — | 28/11/2026 |
| safebus-landing | `main` | `a85b358` | test(ui): cover motion preferences and progressive enhancement | — | 28/11/2026 |
| safebus-landing | `main` | `47116df` | feat(ui): animate hero scene and expand fast scroll reveals | — | 28/11/2026 |
| safebus-landing | `main` | `703fa29` | test(ui): verify hero pause and bilingual animation controls | — | 28/11/2026 |
| safebus-landing | `main` | `88dc061` | fix(ui): replay noticeable section reveals on every viewport entry | — | 28/11/2026 |
| safebus-landing | `feature/landing-healthcheck-api` | `0eb73d7` | feat(api): add healthcheck endpoint for service monitoring | — | 23/11/2026 |
| safebus-landing | `feature/landing-healthcheck-api` | `ed6818a` | test(api): verify healthcheck endpoint response and uptime status | — | 23/11/2026 |
| safebus-landing | `feature/landing-ux-improvements` | `b8e5440` | feat(ui): add smooth scrolling and back-to-top navigation helper | — | 23/11/2026 |
| safebus-landing | `feature/landing-ux-improvements` | `8da4352` | chore(config): provide environment template and expand gitignore | — | 23/11/2026 |
| safebus-landing | `feature/landing-ux-improvements` | `637a052` | docs(landing): document healthcheck endpoint and environment variables in README | — | 23/11/2026 |
| safebus-landing | `main` | `3dc7ab5` | Merge pull request #1 from upc-pre-202620-1acc0238-4939-dreamteam/feature/landing-ux-improvements | Feature/landing ux improvements | 23/11/2026 |
| safebus-landing | `main` | `50ff2d1` | Merge pull request #2 from upc-pre-202620-1acc0238-4939-dreamteam/feature/landing-healthcheck-api | Feature/landing healthcheck api | 23/11/2026 |


#### 4.4.3.5. Testing Suite Evidence for Sprint Review

El Sprint se verificó con pruebas automatizadas en el repositorio de Web Services (`safebus-api`), escritas con JUnit 5 y Spring Boot Test. Las pruebas de capa REST usan `MockMvc` sobre una base H2 y, para el flujo de notificaciones, se levanta un servidor real y se consume el stream por HTTP. La ejecución completa se hizo con `./mvnw -B test` sobre una copia limpia de `develop` en el commit `8e4fe06` (merge del PR #18), según la marca de tiempo del log, el 11/11/2026.

| Dato de la ejecución | Resultado |
|---|---|
| Comando | `./mvnw -B test` |
| Commit evaluado | `8e4fe06` (`develop`) |
| Clases de prueba ejecutadas | 162 |
| Tests ejecutados | 1302 |
| Fallos / Errores / Omitidos | 0 / 0 / 0 |
| Resultado de Maven | `BUILD SUCCESS` |
| Duración | 1 min 26 s |

La cifra de 1302 corresponde a toda la suite del repositorio en ese commit, incluidas las pruebas de Sprints anteriores. La siguiente tabla relaciona con cada User Story las clases de prueba que se añadieron o modificaron entre el 28/10/2026 y el 10/11/2026; los números entre paréntesis son los tests ejecutados por clase según el log de Maven, y las clases ya existentes que se modificaron en la ventana se indican como «modificada», por lo que su conteo incluye también pruebas anteriores. Las clases de apoyo (`support/`, fixtures y utilidades) no se listan.

**Pruebas por User Story.**

| US | Alcance verificado | Clases de prueba (tests ejecutados) | Comportamientos verificados |
|---|---|---|---|
| US08 | Registro de solicitudes de pánico del pasajero (ventana, evidencia, grupos y vencimiento) | `PassengerRequestControllerTest` (18)<br>`RegisterPassengerRequestTest` (29)<br>`RegisterPassengerRequestRetryTest` (6)<br>`PassengerRequestWindowControllerTest` (10)<br>`PassengerRequestGroupTest` (20)<br>`PassengerRequestTest` (8)<br>`PassengerRequestGroupRepositoryTest` (8)<br>`PassengerRequestRepositoryTest` (6)<br>`PassengerRequestConcurrencyTest` (4)<br>`ExpireOverdueGroupsTest` (4)<br>`GroupExpiryJobTest` (3)<br>`GroupExpiryJobTestProfileTest` (1)<br>`PassengerContextFacadeJourneyTest` (4)<br>`PublicReferenceTest` (8, modificada)<br>**Subtotal: 129** | Una solicitud con exactamente 5 minutos de antigüedad es elegible y una con 1 ms más es tardía (`late`); la solicitud tardía no aporta al umbral de un grupo abierto; una solicitud elegible para un grupo en espera de aprobación o aprobado se adjunta sin cambiar el grupo; tras el vencimiento del grupo, una nueva solicitud abre una nueva ventana con ella como única contribuyente; la foto de registro nunca se usa como evidencia; un viaje desconocido y el viaje de otra cuenta dan el mismo código y detalle; el grupo abre en `Collecting` con ventana de cinco minutos, pasa a `AwaitingApproval` y vence solo desde `Collecting`; solicitudes concurrentes sobre un mismo turno. |
| US10 | Aprobación o rechazo de grupos, cola de revisión y cierre de la emergencia de pasajero | `RequestGroupDecisionControllerTest` (13)<br>`GroupDecisionWriterTest` (10)<br>`GroupDecisionRetryTest` (9)<br>`GroupDecisionConcurrencyTest` (3)<br>`ReviewQueueControllerTest` (12)<br>`PassengerRequestEvidenceControllerTest` (7)<br>`ClosePassengerEmergencyTest` (7)<br>`EmergencyRepositoryTest` (5)<br>`GroupsWithOtherSafetyRecordsTest` (9)<br>**Subtotal: 75** | Aprobar activa una emergencia `HIGH` y mueve el grupo a `Approved`, y aprobar de nuevo devuelve 200 con la misma emergencia; aprobar o rechazar fuera de estado es un conflicto; rechazar registra motivo y respuesta y no crea emergencia, y es idempotente; rechazar sin motivo válido es 422; un grupo ajeno o inexistente da el mismo 403; solo un supervisor con empresa puede decidir (sin token, 401); la cola separa emergencias del conductor, emergencias de pasajero y grupos en espera, con orden determinista, solo trabajo abierto de la empresa del solicitante y sin exponer identidad ni imágenes; decisiones concurrentes. |
| US09 | Consulta de las solicitudes propias del pasajero | `MyPassengerRequestControllerTest` (17)<br>`MyPassengerRequestPhotoTest` (8)<br>**Subtotal: 25** | Estados informados al pasajero: `Collecting` con su mensaje, referencia de evidencia y conteo; `Expired` aun antes de que corra el job; en espera de aprobación con tres contribuyentes; `late` sin grupo ni conteo; rechazado con hora de decisión y solo la respuesta orientada al usuario; emergencia activa, en atención y cerrada sin exponer el resultado interno; listado solo de las solicitudes del propio pasajero, la más reciente primero; acceso a la foto propia. |
| US07 | Historial de seguridad del bus con grupos de solicitudes | `BusSafetyHistoryGroupsTest` (10)<br>`GetBusSafetyHistoryQueryServiceTest` (8, modificada)<br>`BusSafetyHistoryControllerTest` (11, modificada)<br>**Subtotal: 29** | Un grupo y su emergencia se muestran como un solo ítem con la misma referencia en todos los estados; un grupo vencido se informa `Expired` antes de que corra el job; un grupo rechazado se muestra como no aprobado sin motivo ni respuesta; la emergencia del conductor conserva su referencia y no tiene conteo; se excluyen los grupos de otro turno; un historial vacío solo indica que no hay reportes; un viaje terminado o un turno ajeno dan el mismo 403. |
| US24 | Fin del viaje del pasajero y separación automática (lado servidor) | `PassengerJourneyEndTest` (13)<br>`JourneyEndAutomaticSeparationTest` (10)<br>`JourneyEndConcurrencyTest` (3)<br>`JourneyEndKeepsSafetyRecordsTest` (8)<br>`TimePolicyTest` (1)<br>`EndJourneyCommandServiceTest` (13, modificada)<br>`JourneyControllerTest` (20, modificada)<br>**Subtotal: 68** | La separación automática guarda la hora original y el resumen; sin hora ni resumen se usa la hora del servidor; `endedAt` anterior al inicio se rechaza y el viaje sigue activo; `endedAt` más allá de la tolerancia futura se rechaza y dentro de ella se ajusta a la hora del servidor; un resumen con otro motivo, incompleto o no positivo se rechaza; un reintento con datos distintos devuelve los originales sin cambiar nada; ids ajenos, desconocidos o mal formados dan el mismo 403; otro rol es 403 y sin token 401; fines concurrentes; las solicitudes y emergencias sobreviven al fin del viaje. |
| US19 | Fuente de conteo y eventos de aforo (dispositivo) | `CountingSourceControllerTest` (18)<br>`CountingSourceTest` (7)<br>`CountingSourceKeysImplTest` (5)<br>`CountingSourceCredentialRedactionTest` (2)<br>`CountingSourceKeyAuthenticationIntegrationTest` (9)<br>`CountingSourceKeyFilterTest` (7)<br>`DeviceKeyIsolationTest` (5)<br>`BusOccupancyTest` (21)<br>`OccupancyEventTest` (3)<br>`OccupancyEventControllerTest` (18)<br>`OccupancyEventConcurrencyTest` (3)<br>`OccupancyInitializationAndHeartbeatTest` (15)<br>`OccupancyPersistenceTest` (3)<br>**Subtotal: 116** | El registro devuelve 201 con la clave una sola vez y guarda solo su hash; una segunda fuente activa para el mismo bus es conflicto; la lista nunca contiene la clave ni su hash; la rotación entrega una clave nueva y la anterior deja de funcionar; la revocación detiene la clave y es idempotente; el primer evento devuelve 201 con el nuevo conteo; un reintento idéntico devuelve 200; una secuencia con salto devuelve 409 con la secuencia esperada y se recupera con el reenvío; una salida por debajo de cero es 422 y marca el conteo inconsistente; la inicialización parte de cero y el heartbeat registra la hora del servidor; claves erróneas, revocadas, rotadas o de otro bus reciben la misma negativa. |
| US11 | Aforo y grupos en la vista de flota del supervisor (parte complementaria) | `OccupancyControllerTest` (16)<br>`OccupancyAssessmentTest` (12)<br>`TripContextFacadeOccupancyTest` (6)<br>`FleetContextFacadeBatchCapacityTest` (2)<br>`SafetycaseContextFacadeGroupsTest` (8)<br>`FleetOverviewControllerTest` (22, modificada)<br>`GetFleetOverviewQueryServiceTest` (21, modificada)<br>**Subtotal: 87** | El aforo se informa vigente con capacidad y horas, sobre capacidad, con capacidad desconocida, desactualizado (`Stale`) solo cuando el heartbeat supera los dos minutos o nunca existió, o no disponible (sin inicializar, con salto de secuencia, inconsistente o de un turno cerrado); un pasajero o un conductor reciben 403, sin token 401, y un bus ajeno o inexistente recibe la misma negativa; la clave del dispositivo no puede leer el aforo; las respuestas de buses para el pasajero no incluyen valores de aforo. Las clases de la vista de flota se modificaron en la ventana. |
| US20 | Flujo de notificaciones en tiempo real para supervisores (SSE) | `NotificationDispatcherTest` (10)<br>`NotificationSubscriptionTest` (4)<br>`SubscriptionRegistryTest` (6)<br>`NotificationStreamControllerTest` (9)<br>`NotificationStreamServerTest` (8)<br>`ConnectionPoolServerTest` (1)<br>`DeliveryTimeServerTest` (20)<br>`ReconnectRecoveryServerTest` (2)<br>`SupervisorNotificationFlowTest` (7)<br>`DriverEmergencyNotificationTest` (9)<br>`GlobalExceptionHandlerTooManyRequestsTest` (1)<br>**Subtotal: 77** | Sobre un servidor real: un token vencido, mal formado o ausente da 401, uno de pasajero 403, y una empresa ajena 403 sin registrar nada; el stream abre con cabeceras de streaming, recibe comentarios de keep-alive y se cierra al vencer el token; un evento publicado llega solo a la empresa propia; una emergencia del conductor llega a cinco suscriptores dentro de cinco segundos (20 repeticiones); tras reconectar se recupera por REST y se reanuda en vivo sin duplicados; el registro rechaza el tercer stream de un usuario y el que excede el límite por empresa; el umbral envía solo `PassengerReviewRequired` y la aprobación envía una única `EmergencyActivated` de prioridad alta, incluso con ocho solicitudes o aprobaciones simultáneas; los payloads no llevan identidad, foto, mensaje ni ids internos. |

Las clases de la tabla suman 606 tests de los 1302 ejecutados; el resto corresponde a pruebas de Sprints anteriores o a clases del repositorio que la ventana no tocó.

**Commits de tipo `test:` del Sprint (safebus-api).**

|------------|--------|-----------|----------------|---------------------|--------------|
| safebus-api | `feature/safetycase-passenger-requests` | `bb568e5` | test(safetycase): cover window, late and attached requests over REST | — | 02/11/2026 |
| safebus-api | `feature/safetycase-passenger-requests` | `ab209be` | test(safetycase): cover concurrent passenger requests on one shift | — | 02/11/2026 |
| safebus-api | `feature/safetycase-approval` | `7c308e3` | test(safetycase): cover concurrent group decisions | — | 03/11/2026 |
| safebus-api | `feature/safetycase-approval` | `ed92c2b` | test(safetycase): cover driver emergencies and closed shifts with open groups | — | 03/11/2026 |
| safebus-api | `feature/safetycase-approval` | `5aed849` | test(safetycase): cover collecting and approved groups with driver panic and expiry | — | 03/11/2026 |
| safebus-api | `feature/passenger-views-and-exit` | `dc69879` | test(passenger): cover concurrent journey ends | — | 03/11/2026 |
| safebus-api | `feature/passenger-views-and-exit` | `de62788` | test(safetycase): verify requests and emergencies survive the end of a journey | — | 03/11/2026 |
| safebus-api | `feature/occupancy-count` | `940993e` | test(trip): cover concurrent occupancy events | — | 03/11/2026 |
| safebus-api | `feature/live-notifications` | `4d8c5a0` | test(notification): cover delivery time and recovery over a real server | — | 04/11/2026 |

Son los 9 commits de tipo `test` entre el 28/10/2026 y el 10/11/2026; el resto de las pruebas de la tabla anterior se integró en los mismos commits `feat:` y `fix:` que el código que verifican.

##### Pruebas de las aplicaciones móviles y de la ampliación del Sprint

En la ampliación del Sprint, los dos Pull Requests de los Web Services añadieron o modificaron pruebas junto con el código que verifican: `StartJourneyWriterTest` y `JourneyControllerTest` (identificador del bus y del turno), `StoredImageSchemaTest` (columna de imagen) y `RegisterPassengerIntegrityErrorTest` y `PassengerIntegrityErrorResponseTest` (errores de integridad en el registro).

**Aplicación Android.** Las pruebas JVM usan JUnit; las pruebas Android usan Compose UI Test e, identificadas como de integración, se ejecutan contra un backend dev de pruebas en `http://10.0.2.2:8080` cuando se pasa el argumento `backend=true`. Según el README del repositorio, la suite tiene 67 pruebas JVM y 77 pruebas Android e integración; el conteo de anotaciones `@Test` en `develop` da 69 y 77, porque las dos pruebas de `DiagnosticsTest` se añadieron el 23/11/2026, después de esa cifra. La tabla lista las clases de prueba añadidas o modificadas entre el 28/10/2026 y el 29/11/2026, con el número de anotaciones `@Test` de cada una.

| Tipo | Contexto | Clases de prueba (`@Test`) | Subtotal |
|---|---|---|:---:|
| Android | fleet | `FleetMappingTest` (2)<br>`FleetScreensTest` (11) | 13 |
| Android | iam | `AccessScreenTest` (3) | 3 |
| Android | prototipo (`com.safebus.driver`) | `DriverFlowTest` (7)<br>`RoleFlowsTest` (7) | 14 |
| Android | raíz (flujos conectados) | `AccountScopeTest` (1)<br>`ApplicationConfigurationTest` (2)<br>`BackendIntegrationTest` (2)<br>`ConnectedLaunchTest` (2)<br>`ConnectedRoleFlowTest` (1)<br>`DeployedStaffFlowTest` (1)<br>`RemainingBackendIntegrationTest` (1)<br>`RemainingRoleFlowTest` (1)<br>`SpanishResourcesTest` (3) | 14 |
| Android | safetycase | `PanicLocationTest` (1)<br>`SafetyMappingTest` (1)<br>`SafetyScreensTest` (1) | 3 |
| Android | shared | `EncryptedStoreTest` (1)<br>`PendingSyncDeviceTest` (1)<br>`ContactScreenTest` (1)<br>`CoreComponentsTest` (1)<br>`DateTimeFieldTest` (4)<br>`LocalNetworkAccessTest` (2)<br>`MediaInputsTest` (1)<br>`ReportLayoutsTest` (6)<br>`ReportStyleTest` (3) | 20 |
| Android | trip | `CountingMappingTest` (1)<br>`HttpCounterServiceTest` (1)<br>`CountingScreensTest` (4)<br>`TripScreenTest` (4) | 10 |
| JVM | fleet | `RemoteFleetRepositoryTest` (1)<br>`BusQrTest` (1)<br>`FleetTest` (2)<br>`FleetViewModelTest` (2) | 6 |
| JVM | iam | `RemoteAuthRepositoryTest` (5)<br>`SessionDtoTest` (2)<br>`DiagnosticsTest` (2)<br>`SessionTest` (2)<br>`SignInTest` (1)<br>`AuthViewModelTest` (2) | 14 |
| JVM | raíz (flujos conectados) | `ModelStoreTest` (1) | 1 |
| JVM | safetycase | `EventParserTest` (1)<br>`RemoteSafetyRepositoryTest` (2)<br>`SafetyCaseTest` (1)<br>`SafetyViewModelTest` (2) | 6 |
| JVM | shared | `ApiClientTest` (4)<br>`DeviceAuthenticationTest` (1)<br>`DurableContactRepositoryTest` (1)<br>`LocalServerTest` (2)<br>`OutboxTest` (5)<br>`PendingSyncServiceTest` (1)<br>`StoreCipherTest` (2)<br>`DomainResultTest` (2)<br>`PhotoTest` (1)<br>`ServiceContactTest` (1)<br>`TrackingEngineTest` (2)<br>`FailureTextTest` (2)<br>`NavigationTest` (1)<br>`ServiceViewModelTest` (1)<br>`SyncViewModelTest` (1)<br>`TaskViewModelTest` (2) | 29 |
| JVM | trip | `CounterFailureTest` (1)<br>`DurableCounterRepositoryTest` (1)<br>`RemoteCountingRepositoryTest` (1)<br>`RemoteTripRepositoryTest` (3)<br>`CountingTest` (1)<br>`TripTest` (2)<br>`CountingViewModelTest` (3)<br>`TripViewModelTest` (1) | 13 |

Las clases de la tabla suman 69 pruebas JVM y 77 pruebas Android. Comandos de verificación, desde la raíz de `safebus-mobile`:

```powershell
./gradlew.bat test --console=plain
./gradlew.bat lintDebug --console=plain
./gradlew.bat connectedDebugAndroidTest '-Pandroid.testInstrumentationRunnerArguments.backend=true' --console=plain
```

| Dato de la ejecución (Android) | Resultado |
|---|---|
| Comando | `./gradlew.bat test` |
| Commit evaluado | `874972a` (`develop`) |
| Tests ejecutados | [completar con el reporte de Gradle] |
| Fallos / Omitidos | [completar] |
| Resultado de Gradle | [completar] |

**Aplicación Flutter.** Las pruebas usan `flutter_test` con `MockClient`, `MemorySecureStore` y SQLite en memoria; no llaman al backend real. El repositorio tiene 20 archivos de prueba con 151 casos de prueba (`test` y `testWidgets`, contados en el código de `develop`):

| Feature | Archivos de prueba (casos) | Historias verificadas | Autor del archivo |
|---|---|---|---|
| `core` | `api_client_test` (11)<br>`image_validator_test` (3) | US16, US08 | ORION-tech-c |
| `auth` | `session_controller_test` (10)<br>`validators_test` (2) | US23, US16 | ORION-tech-c |
| `journey` | `bus_qr_test` (9)<br>`journey_controller_test` (15)<br>`journey_owner_test` (10)<br>`journey_screen_test` (10) | US06, US17 | ORION-tech-c |
| `journey` (fin automático) | `separation_detector_test` (15)<br>`auto_exit_test` (13) | US24 | ORION-tech-c |
| `panic_request` | `panic_request_domain_test` (7)<br>`panic_request_controller_test` (11)<br>`panic_request_screen_test` (5)<br>`outbox_database_test` (4)<br>`outbox_owner_test` (8) | US08, US17 | ORION-tech-c |
| `passenger` | `passenger_shell_test` (5) | US07, US09 (carga de las pestañas al abrirlas) | ORION-tech-c |
| `driver` y `models` | `driver_shift_screen_test` (1)<br>`shift_test` (2)<br>`emergency_test` (3) | - | Valentino Espinoza |
| App | `widget_test` (7) | - | mathias (creado); ampliado por Mathias Acuache |

Las pantallas de Alertas del bus y Mis solicitudes no tienen todavía pruebas propias: su carga se verifica en `passenger_shell_test` y su funcionamiento contra el backend se comprobó en la ejecución de 4.4.3.6. Comandos de verificación, desde la raíz de `safebus-mobile-flutter`:

```bash
flutter analyze
flutter test
```

**Commits de tipo `test:` de la ampliación del Sprint.** Son los 14 commits de tipo `test` de los repositorios de las aplicaciones y la Landing Page entre el 28/10/2026 y el 29/11/2026; el resto de las pruebas se integró en los mismos commits `feat:` y `fix:` que el código que verifican.

| Repository | Branch | Commit Id | Commit Message | Committed on |
|------------|--------|-----------|----------------|--------------|
| safebus-mobile | `feature/mobile-core-api-integration` | `1956d17` | test(core): verify complete role lifecycle against the real backend | 10/11/2026 |
| safebus-mobile | `feature/mobile-core-api-integration` | `a712fb5` | test(core): exercise connected role navigation through Compose screens | 10/11/2026 |
| safebus-mobile | `feature/mobile-remaining-api-workflows` | `b1b5785` | test(core): exercise remaining API contracts against the real backend | 10/11/2026 |
| safebus-mobile | `feature/mobile-remaining-api-workflows` | `17f50b0` | test(core): verify source management and count delivery through Compose | 10/11/2026 |
| safebus-mobile | `feature/mobile-staff-calendar` | `13ec29f` | test(ui): cover calendar day changes through selection | 20/11/2026 |
| safebus-mobile | `feature/railway-staff-verification` | `a43f21c` | test(mobile): verify staff calendar workflows against Railway | 20/11/2026 |
| safebus-mobile | `feature/mobile-account-diagnostics` | `75af2d6` | test(iam): unit test system diagnostics formatting and status validation | 23/11/2026 |
| safebus-mobile-flutter | `feature/flutter-driver-and-models` | `f6046e8` | test(models): add unit tests for Shift model and copyWith operations | 23/11/2026 |
| safebus-mobile-flutter | `feature/flutter-driver-and-models` | `34e4115` | test(driver): add widget tests for DriverShiftScreen components and actions | 23/11/2026 |
| safebus-mobile-flutter | `feature/flutter-driver-and-models` | `7fe5577` | test(models): add unit tests for EmergencyIncident model and priority attributes | 23/11/2026 |
| safebus-mobile-flutter | `feature/flutter-qa-and-visual-polish` | `4f9d065` | test(passenger): add widget tests for PassengerPlaceholderScreen | 27/11/2026 |
| safebus-landing | `main` | `a85b358` | test(ui): cover motion preferences and progressive enhancement | 28/11/2026 |
| safebus-landing | `main` | `703fa29` | test(ui): verify hero pause and bilingual animation controls | 28/11/2026 |
| safebus-landing | `feature/landing-healthcheck-api` | `ed6818a` | test(api): verify healthcheck endpoint response and uptime status | 23/11/2026 |

#### 4.4.3.6. Execution Evidence for Sprint Review

Los Web Services de este Sprint no tienen pantallas: su ejecución se demuestra desde Swagger UI (`/swagger-ui/index.html`), que permite enviar las solicitudes con un token Bearer, y desde el stream de eventos que recibe el supervisor. Al término del Sprint se puede recorrer de extremo a extremo el circuito de seguridad del pasajero: el pasajero envía solicitudes de pánico con evidencia, el sistema las agrupa y avisa a la empresa, el supervisor las revisa y decide, el pasajero consulta el resultado, y el aforo del bus llega desde un dispositivo de conteo hasta la vista de flota.

**Ejecución local de los Web Services.** Con Java 21 instalado, el servicio se inicia desde la raíz del repositorio de Web Services con el perfil `dev`, que usa una base de datos H2 y carga los datos de ejemplo de `FleetDevSeeder`.

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

Para preparar esta sección se inició el servicio con ese perfil sobre una copia limpia de `develop` (commit `8e4fe06`): `GET /api/v1/health` respondió `{"status":"UP"}` y `GET /v3/api-docs` entregó la especificación OpenAPI con los endpoints descritos en 4.4.3.7.

**Recorrido de ejecución.** La columna de resultado resume lo que verifican las pruebas automatizadas de 4.4.3.5 para cada paso; no corresponde a una ejecución manual del recorrido.

| # | Paso | Endpoint | Resultado esperado (según las pruebas) | Historia |
|---|---|---|---|---|
| 1 | El supervisor y el pasajero inician sesión | `POST /api/v1/auth/sign-in` | Cada uno obtiene un token Bearer con su rol. | US16 (Sprint 1) |
| 2 | El conductor activa su turno escaneando la credencial QR | `POST /api/v1/shifts/activate` | Responde 201 con el turno `ACTIVE`. | US13 (Sprint 1) |
| 3 | El pasajero inicia su viaje en el bus | `POST /api/v1/journeys` | Responde 201 con el viaje activo. | US23 |
| 4 | El supervisor abre el stream de notificaciones de su empresa | `GET /api/v1/notifications/stream` | Responde 200 con `text/event-stream` y comentarios de keep-alive. Un cuarto stream abierto sin cerrar los anteriores supera el límite por usuario y responde 429. | US20 |
| 5 | Tres pasajeros distintos envían una solicitud de pánico con mensaje y foto | `POST /api/v1/passenger-requests` | Responde 201 con `requestId`, `status` (`COUNTED`, `ATTACHED` o `LATE`), `groupStatus` y `contributorCount`. Un reintento idéntico responde 200. | US08 |
| 6 | Al llegar al umbral de tres contribuyentes el stream recibe el evento | `GET /api/v1/notifications/stream` | Llega solo `PassengerReviewRequired` (prioridad `REVIEW`), sin identidad, foto ni mensaje. | US20, US08 |
| 7 | El supervisor consulta la cola de revisión | `GET /api/v1/review-queue` | El grupo aparece en `groupsAwaitingApproval` con sus solicitudes y su referencia; la respuesta no expone identidad ni imágenes. | US10 |
| 8 | El supervisor descarga la foto de evidencia de una solicitud del grupo | `GET /api/v1/passenger-requests/{id}/photo` | Responde 200 con la imagen y su tipo de contenido original. | US10 |
| 9 | El supervisor aprueba el grupo | `POST /api/v1/request-groups/{id}/approve` | Responde 201 con `emergencyId`, estado y prioridad alta; aprobar de nuevo responde 200 con la misma emergencia. El stream recibe una única `EmergencyActivated`. | US10, US20 |
| 10 | Alternativa: el supervisor rechaza el grupo con motivo y respuesta | `POST /api/v1/request-groups/{id}/decline` | Responde 200 con el grupo no aprobado y no se crea emergencia. Sin motivo válido responde 422. | US10 |
| 11 | El pasajero consulta sus solicitudes y el resultado | `GET /api/v1/passenger-requests/mine` | Lista solo sus solicitudes, la más reciente primero, con el estado del grupo y la respuesta orientada al usuario. | US09 |
| 12 | El pasajero consulta el historial de seguridad del bus | `GET /api/v1/vehicles/{id}/safety-history` | El grupo y su emergencia aparecen como un solo ítem con la misma referencia en todos los estados. | US07 |
| 13 | El supervisor registra la fuente de conteo del bus | `POST /api/v1/buses/{busId}/counting-sources` | Responde 201 con la clave una sola vez; la lista posterior (`GET`) nunca la devuelve. | US19 |
| 14 | El dispositivo inicializa el conteo, envía eventos de entrada y salida y el latido | `POST /api/v1/occupancy-initializations`, `POST /api/v1/occupancy-events`, `POST /api/v1/occupancy-heartbeats` | La inicialización responde 201 con conteo cero; cada evento responde 201 con el conteo resultante; un salto de secuencia responde 409 con la secuencia esperada. | US19 |
| 15 | El supervisor consulta el aforo del bus y la vista de flota | `GET /api/v1/buses/{busId}/occupancy`, `GET /api/v1/fleet/overview` | El aforo se informa `CURRENT`, o `STALE` si el latido supera los dos minutos, o `UNAVAILABLE` con su motivo. | US11 |
| 16 | El pasajero termina su viaje por separación automática | `POST /api/v1/journeys/{id}/end` | Responde 200 con el viaje terminado; las solicitudes y emergencias del viaje se conservan. | US24 |

**Eventos del stream de notificaciones.** El supervisor recibe dos eventos: `PassengerReviewRequired` cuando un grupo reúne el umbral y espera aprobación, y `EmergencyActivated` cuando se activa una emergencia (prioridad `CRITICAL` para la del conductor y `HIGH` para un grupo aprobado).

##### Ejecución de las aplicaciones móviles

**Aplicación Android.** Con el backend en ejecución (local con el perfil `dev`, o el despliegue de Railway), la aplicación se abre desde Android Studio sobre el módulo `app`, o se instala el APK de depuración. Para el emulador, la URL del backend local se indica al compilar:

```powershell
./gradlew.bat assembleDebug '-PsafebusApiUrl=http://10.0.2.2:8080'
```

Con los datos de ejemplo del perfil `dev`, el conductor inicia sesión con `drv-001`, activa su turno con la credencial `DEV-DRIVER-QR-001`, comparte su posición, puede declarar una emergencia y cierra el turno; el supervisor inicia sesión con `sup-001`, consulta la flota con su ubicación y aforo, revisa y aprueba o rechaza los grupos de solicitudes con su foto de evidencia, atiende y cierra emergencias, asigna turnos con calendario y reloj, y administra las fuentes de conteo del bus.

**Aplicación Flutter.** La aplicación usa el backend de Railway por defecto; para el backend local desde el emulador se ejecuta con:

```bash
flutter run --dart-define=SAFEBUS_API_URL=http://10.0.2.2:8080
```

El recorrido de la ejecución, con una cuenta de pasajero y los datos de ejemplo del perfil `dev` (unidad `ABC-123` con el código `DEV-BUS-QR-001` y el turno del conductor activo), es el siguiente:

| # | Paso | Endpoint | Resultado observado | Historia |
|---|---|---|---|---|
| 1 | El pasajero abre Mi viaje e ingresa el código de la unidad | `POST /api/v1/journeys` | Viaje en curso con la placa, la empresa validada, la ruta, el trayecto, el conductor y la hora de inicio | US06 |
| 2 | Envía una solicitud de ayuda de seguridad con mensaje y foto | `POST /api/v1/passenger-requests` | Solicitud registrada: el reporte queda reuniendo solicitudes, con 1 de 3 pasajeros | US08 |
| 3 | Abre Mis solicitudes | `GET /api/v1/passenger-requests/mine` | La solicitud aparece en Vigentes con el estado Agrupándose, la referencia del grupo y la barra de 1 de 3 pasajeros | US09 |
| 4 | Abre el detalle de la solicitud | `GET /api/v1/passenger-requests/mine/{id}` y `.../photo` | Detalle con el estado, el mensaje del incidente y la foto de evidencia descargada | US09 |
| 5 | Abre Alertas del bus | `GET /api/v1/vehicles/{busId}/safety-history` | Con un backend anterior al PR #20 (sin `busId` en el viaje), la pestaña informa que las alertas se mostrarán cuando el servicio entregue el identificador de la unidad; desde el PR #20 la respuesta del viaje incluye `busId`, con el que la pestaña consulta el historial público del bus | US07 |

<img src="../docs/insights/sprint3-mobile/flutter-01-inicio-viaje.png" alt="Aplicación Flutter: inicio del viaje por QR o código manual" width="230"> <img src="../docs/insights/sprint3-mobile/flutter-02-viaje-activo.png" alt="Aplicación Flutter: viaje en curso en la unidad ABC-123" width="230"> <img src="../docs/insights/sprint3-mobile/flutter-03-solicitud-registrada.png" alt="Aplicación Flutter: solicitud de seguridad registrada, 1 de 3 pasajeros" width="230">

<img src="../docs/insights/sprint3-mobile/flutter-04-mis-solicitudes.png" alt="Aplicación Flutter: Mis solicitudes con una solicitud agrupándose" width="230"> <img src="../docs/insights/sprint3-mobile/flutter-05-detalle-solicitud.png" alt="Aplicación Flutter: detalle de la solicitud con la foto de evidencia" width="230"> <img src="../docs/insights/sprint3-mobile/flutter-06-alertas-del-bus.png" alt="Aplicación Flutter: Alertas del bus con un backend sin el identificador de la unidad" width="230">

#### 4.4.3.7. Services Documentation Evidence for Sprint Review

La documentación de los Web Services se genera con springdoc-openapi a partir de las anotaciones de los controladores (`@Tag`, `@Operation`, `@ApiResponse`), igual que en el Sprint 1 (4.2.1.7). La tabla siguiente se obtuvo del documento `/v3/api-docs` de la versión del Sprint (commit `8e4fe06` de `develop`), con el servicio iniciado con el perfil `dev` y procesado con el script `openapi_table.py`, que se mantiene fuera de los repositorios. Solo incluye los endpoints añadidos o ampliados en este Sprint; los endpoints de Sprints anteriores se documentan en 4.2.1.7. Las rutas siguen la convención `/api/v1/<recurso-en-plural-kebab-case>` de la sección 4.1.3.

Los endpoints de `passenger-requests` reciben `multipart/form-data`: Swagger UI muestra `id`, `journeyId`, `message` y `activatedAt` como parámetros, pero se envían como campos del formulario junto con el archivo `photo`. Los endpoints de dispositivo (`occupancy-initializations`, `occupancy-heartbeats` y `occupancy-events`) no usan token Bearer sino la clave de la fuente de conteo en la cabecera `X-Counting-Source-Key`, que el supervisor obtiene al registrar o rotar la fuente. El endpoint `GET /api/v1/passenger-requests/mine/photo` existe para tratar el texto literal `photo` como cualquier otro identificador desconocido de solicitud, por lo que solo responde 401 o 403.

**Endpoints del Sprint.**

| Método | Path | Auth / Rol | Parameters | Request body (`*` obligatorio) | Response codes |
|---|---|---|---|---|---|
| POST | `/api/v1/passenger-requests` | Bearer JWT, rol PASSENGER | `id` (form, string)<br>`journeyId` (form, string)<br>`message` (form, string)<br>`activatedAt` (form, string)<br>`photo` (form, archivo) | multipart/form-data (ver Parameters) | `201` Request recorded (COUNTED, ATTACHED or LATE)<br>`200` Identical retry of a recorded request<br>`401` No token provided<br>`403` Passenger role required or JOURNEY_ACCESS_DENIED<br>`409` REQUEST_ID_REUSED or DUPLICATE_CONTRIBUTION<br>`422` INVALID_REQUEST, INVALID_REQUEST_ID, MESSAGE_REQUIRED, MESSAGE_TOO_LONG, EVIDENCE_PHOTO_REQUIRED, EVIDENCE_PHOTO_INVALID, EVIDENCE_PHOTO_TOO_LARGE, INVALID_ACTIVATION_TIME, ACTIVATION_AFTER_JOURNEY_END, BUS_NOT_FOUND or UPLOAD_TOO_LARGE |
| GET | `/api/v1/passenger-requests/mine` | Bearer JWT, rol PASSENGER | — | — | `200` The account's requests, or an empty list with a message<br>`401` No token provided<br>`403` Passenger role required |
| GET | `/api/v1/passenger-requests/mine/{id}` | Bearer JWT, rol PASSENGER | `id` (path, string, obligatorio) | — | `200` The request with its current status and decision<br>`401` No token provided<br>`403` Passenger role required or PASSENGER_REQUEST_ACCESS_DENIED |
| GET | `/api/v1/passenger-requests/mine/{id}/photo` | Bearer JWT, rol PASSENGER | `id` (path, string, obligatorio) | — | `200` The stored image with its original content type<br>`401` No token provided<br>`403` Passenger role required or PASSENGER_REQUEST_ACCESS_DENIED<br>`404` EVIDENCE_NOT_FOUND: the stored image is missing |
| GET | `/api/v1/passenger-requests/mine/photo` | Bearer JWT, rol PASSENGER | — | — | `401` No token provided<br>`403` Passenger role required or PASSENGER_REQUEST_ACCESS_DENIED |
| GET | `/api/v1/passenger-requests/{id}/photo` | Bearer JWT, rol SUPERVISOR | `id` (path, string, obligatorio) | — | `200` The stored image with its original content type<br>`401` No token provided<br>`403` Supervisor role required or EVIDENCE_ACCESS_DENIED<br>`404` EVIDENCE_NOT_FOUND: the stored image is missing |
| POST | `/api/v1/request-groups/{id}/approve` | Bearer JWT, rol SUPERVISOR | `id` (path, string, obligatorio) | — | `201` Group approved, High-priority emergency activated<br>`200` Group already approved, the same emergency is returned<br>`401` No token provided<br>`403` Supervisor role required or GROUP_ACCESS_DENIED<br>`409` INVALID_TRANSITION |
| POST | `/api/v1/request-groups/{id}/decline` | Bearer JWT, rol SUPERVISOR | `id` (path, string, obligatorio) | `reason`: string<br>`response`: string | `200` Group not approved; a repeated decline returns the stored decision<br>`401` No token provided<br>`403` Supervisor role required or GROUP_ACCESS_DENIED<br>`409` INVALID_TRANSITION<br>`422` REASON_REQUIRED, REASON_TOO_LONG or RESPONSE_TOO_LONG |
| GET | `/api/v1/review-queue` | Bearer JWT, rol SUPERVISOR | — | — | `200` The three prioritized blocks<br>`401` No token provided<br>`403` Supervisor role required or REVIEW_ACCESS_DENIED |
| GET | `/api/v1/vehicles/{id}/safety-history` | Bearer JWT, rol PASSENGER | `id` (path, string, obligatorio)<br>`shiftId` (query, string) | — | `200` Redacted bus safety history<br>`401` No token provided<br>`403` Passenger role required or BUS_ACCESS_DENIED |
| POST | `/api/v1/journeys` | Bearer JWT, rol PASSENGER | — | `busQrCode`: string | `201` Journey started<br>`200` Existing active journey on same bus returned (same body as 201)<br>`401` No token provided<br>`403` Passenger role required<br>`409` Active journey on a different bus (ACTIVE_JOURNEY_EXISTS)<br>`422` BUS_QR_INVALID (also when the body or busQrCode is missing) or BUS_NOT_IN_SERVICE |
| POST | `/api/v1/journeys/{id}/end` | Bearer JWT, rol PASSENGER | `id` (path, string, obligatorio) | `reason`: string<br>`endedAt`: string (date-time)<br>`summary`: objeto | `200` Journey ended (or already ended: original data returned)<br>`401` No token provided<br>`403` Passenger role required or JOURNEY_ACCESS_DENIED (foreign, unknown or malformed id)<br>`422` INVALID_END_REASON, INVALID_END_TIME or INVALID_END_SUMMARY |
| GET | `/api/v1/notifications/stream` | Bearer JWT, rol SUPERVISOR | `companyId` (query, integer (int64)) | — | `200` Stream opened (text/event-stream)<br>`401` Missing, expired or invalid token<br>`403` Supervisor role required, or NOTIFICATION_SCOPE_DENIED (no company in the token, or a different companyId was requested)<br>`429` SUBSCRIPTION_LIMIT_USER or SUBSCRIPTION_LIMIT_COMPANY: too many open streams |
| GET | `/api/v1/buses/{busId}/occupancy` | Bearer JWT, rol SUPERVISOR | `busId` (path, integer (int64), obligatorio) | — | `200` Occupancy; status is CURRENT, STALE or UNAVAILABLE (count absent)<br>`401` No token provided<br>`403` Not a supervisor, or BUS_ACCESS_DENIED |
| POST | `/api/v1/buses/{busId}/counting-sources` | Bearer JWT, rol SUPERVISOR | `busId` (path, integer (int64), obligatorio) | `label`: string | `201` Source registered; the key is in this response only<br>`401` No token provided<br>`403` Not a supervisor, or BUS_ACCESS_DENIED<br>`409` ACTIVE_SOURCE_EXISTS — the bus already has an active source<br>`422` LABEL_TOO_LONG |
| GET | `/api/v1/buses/{busId}/counting-sources` | Bearer JWT, rol SUPERVISOR | `busId` (path, integer (int64), obligatorio) | — | `200` Sources of the bus<br>`401` No token provided<br>`403` Not a supervisor, or BUS_ACCESS_DENIED |
| POST | `/api/v1/buses/{busId}/counting-sources/{sourceId}/rotation` | Bearer JWT, rol SUPERVISOR | `busId` (path, integer (int64), obligatorio)<br>`sourceId` (path, integer (int64), obligatorio) | — | `200` Key rotated; the new key is in this response only<br>`401` No token provided<br>`403` Not a supervisor, or BUS_ACCESS_DENIED<br>`404` SOURCE_NOT_FOUND<br>`409` SOURCE_REVOKED |
| POST | `/api/v1/buses/{busId}/counting-sources/{sourceId}/revocation` | Bearer JWT, rol SUPERVISOR | `busId` (path, integer (int64), obligatorio)<br>`sourceId` (path, integer (int64), obligatorio) | — | `200` Source revoked<br>`401` No token provided<br>`403` Not a supervisor, or BUS_ACCESS_DENIED<br>`404` SOURCE_NOT_FOUND |
| POST | `/api/v1/occupancy-initializations` | Dispositivo: cabecera `X-Counting-Source-Key` (rol DEVICE) | — | `initializationId`*: string<br>`busId`*: integer (int64)<br>`shiftId`*: integer (int64)<br>`confirmedCount`*: integer (int32)<br>`confirmedAt`*: string (date-time) | `201` Count initialized<br>`200` Identical retry; nothing changed<br>`401` No credential provided<br>`403` OCCUPANCY_SOURCE_NOT_AUTHORIZED — key, bus or shift refused<br>`409` ALREADY_INITIALIZED<br>`422` Malformed request, INVALID_INITIAL_COUNT or INVALID_CAPTURE_TIME |
| POST | `/api/v1/occupancy-heartbeats` | Dispositivo: cabecera `X-Counting-Source-Key` (rol DEVICE) | — | `busId`*: integer (int64) | `200` Heartbeat recorded with the server time<br>`401` No credential provided<br>`403` OCCUPANCY_SOURCE_NOT_AUTHORIZED — key or bus refused<br>`422` Malformed request |
| POST | `/api/v1/occupancy-events` | Dispositivo: cabecera `X-Counting-Source-Key` (rol DEVICE) | — | `eventId`*: string<br>`busId`*: integer (int64)<br>`shiftId`*: integer (int64)<br>`sequence`*: integer (int64)<br>`type`*: enum ENTRY \| EXIT<br>`capturedAt`*: string (date-time) | `201` Event applied; the resulting count is returned<br>`200` Identical retry; nothing changed<br>`401` No credential provided<br>`403` OCCUPANCY_SOURCE_NOT_AUTHORIZED — key, bus or shift refused<br>`409` SEQUENCE_GAP (with expectedSequence), EVENT_ID_REUSED or SEQUENCE_ALREADY_APPLIED<br>`422` Malformed request, NEGATIVE_COUNT, OCCUPANCY_NOT_INITIALIZED, OCCUPANCY_INCONSISTENT or INVALID_CAPTURE_TIME |
| GET | `/api/v1/fleet/overview` | Bearer JWT, rol SUPERVISOR | — | — | `200` Fleet overview returned<br>`401` No token provided<br>`403` Supervisor role required, or FLEET_ACCESS_DENIED |

**Ejemplos de request y response.** Los ejemplos muestran la estructura de cada recurso tal como la declara el esquema OpenAPI; los valores entre `<>` indican el tipo del campo y `A|B` los valores permitidos de un campo enumerado. No son respuestas capturadas de una ejecución. Los endpoints cuya respuesta no tiene cuerpo JSON (fotos, stream) no se listan.

**POST `/api/v1/passenger-requests`**

Response `201`:

```json
{
  "requestId": "<string>",
  "status": "<string>",
  "receivedAt": "<date-time>",
  "groupStatus": "<string>",
  "contributorCount": "<int32>"
}
```

**POST `/api/v1/request-groups/{id}/approve`**

Response `201`:

```json
{
  "groupId": "<int64>",
  "emergencyId": "<string>",
  "status": "<string>",
  "priority": "<string>",
  "approvedAt": "<date-time>"
}
```

**POST `/api/v1/request-groups/{id}/decline`**

Request:

```json
{
  "reason": "<string>",
  "response": "<string>"
}
```

Response `200`:

```json
{
  "groupId": "<int64>",
  "status": "<string>",
  "decidedAt": "<date-time>",
  "reason": "<string>",
  "response": "<string>"
}
```

**POST `/api/v1/journeys/{id}/end`**

Request:

```json
{
  "reason": "<string>",
  "endedAt": "<date-time>",
  "summary": {
    "separationDistanceMeters": "<int32>",
    "separationDurationSeconds": "<int32>"
  }
}
```

Response `200`:

```json
{
  "journeyId": "<int64>",
  "status": "<string>",
  "endedAt": "<date-time>",
  "endReason": "<string>",
  "summary": {
    "separationDistanceMeters": "<int32>",
    "separationDurationSeconds": "<int32>"
  }
}
```

**GET `/api/v1/buses/{busId}/occupancy`**

Response `200`:

```json
{
  "status": "CURRENT|STALE|UNAVAILABLE",
  "reason": "NOT_INITIALIZED|SEQUENCE_GAP|INCONSISTENT_COUNT",
  "count": "<int32>",
  "capacity": "<int32>",
  "load": "WITHIN_CAPACITY|OVER_CAPACITY|CAPACITY_UNKNOWN",
  "lastCountAt": "<date-time>",
  "lastHeartbeatAt": "<date-time>"
}
```

**POST `/api/v1/buses/{busId}/counting-sources`**

Request:

```json
{
  "label": "<string>"
}
```

Response `201`:

```json
{
  "sourceId": "<int64>",
  "busId": "<int64>",
  "label": "<string>",
  "status": "<string>",
  "createdAt": "<date-time>",
  "rotatedAt": "<date-time>",
  "key": "<string>"
}
```

**POST `/api/v1/occupancy-initializations`**

Request:

```json
{
  "initializationId": "<uuid>",
  "busId": "<int64>",
  "shiftId": "<int64>",
  "confirmedCount": "<int32>",
  "confirmedAt": "<date-time>"
}
```

Response `201`:

```json
{
  "initializationId": "<string>",
  "busId": "<int64>",
  "shiftId": "<int64>",
  "confirmedCount": "<int32>",
  "confirmedAt": "<date-time>"
}
```

**POST `/api/v1/occupancy-events`**

Request:

```json
{
  "eventId": "<uuid>",
  "busId": "<int64>",
  "shiftId": "<int64>",
  "sequence": "<int64>",
  "type": "ENTRY|EXIT",
  "capturedAt": "<date-time>"
}
```

Response `201`:

```json
{
  "eventId": "<string>",
  "sequence": "<int64>",
  "type": "ENTRY|EXIT",
  "count": "<int32>",
  "load": "WITHIN_CAPACITY|OVER_CAPACITY|CAPACITY_UNKNOWN"
}
```

Los endpoints se agrupan en Swagger UI por controlador. En el OpenAPI generado, las respuestas 401, 403, 409 y 422 repiten el esquema de la respuesta exitosa; en la práctica los errores se devuelven con el formato `ProblemDetail` y la propiedad `code` descrita en 4.2.1.7. Los códigos que documentan los endpoints de este Sprint son los siguientes.

| Estado HTTP | `code` | Situación |
|---|---|---|
| 403 | `JOURNEY_ACCESS_DENIED`, `PASSENGER_REQUEST_ACCESS_DENIED`, `GROUP_ACCESS_DENIED`, `REVIEW_ACCESS_DENIED`, `EVIDENCE_ACCESS_DENIED`, `BUS_ACCESS_DENIED`, `FLEET_ACCESS_DENIED`, `NOTIFICATION_SCOPE_DENIED` | El recurso es de otro pasajero, de otra empresa o de otro turno, o no existe; las pruebas verifican que se devuelve la misma respuesta en los tres casos. |
| 403 | `OCCUPANCY_SOURCE_NOT_AUTHORIZED` | La clave de la fuente de conteo, el bus o el turno es rechazado: clave errónea, revocada o rotada, o de otro bus. |
| 404 | `EVIDENCE_NOT_FOUND`, `SOURCE_NOT_FOUND` | Falta la imagen almacenada de la evidencia, o la fuente de conteo no existe en el bus. |
| 409 | `INVALID_TRANSITION` | El grupo no está en espera de aprobación para aprobarlo o rechazarlo. |
| 409 | `REQUEST_ID_REUSED`, `DUPLICATE_CONTRIBUTION` | El identificador de la solicitud ya se usó con otros datos, o la cuenta ya contribuyó al grupo. |
| 409 | `ACTIVE_JOURNEY_EXISTS` | El pasajero ya tiene un viaje activo en otro bus. |
| 409 | `ACTIVE_SOURCE_EXISTS`, `SOURCE_REVOKED` | El bus ya tiene una fuente activa, o se intentó rotar una fuente revocada. |
| 409 | `ALREADY_INITIALIZED`, `EVENT_ID_REUSED`, `SEQUENCE_ALREADY_APPLIED`, `SEQUENCE_GAP` | Conflictos del conteo: ya inicializado, evento reutilizado con otro contenido, secuencia ya aplicada, o salto de secuencia (la respuesta incluye `expectedSequence`). |
| 422 | `MESSAGE_REQUIRED`, `MESSAGE_TOO_LONG`, `EVIDENCE_PHOTO_REQUIRED`, `EVIDENCE_PHOTO_INVALID`, `EVIDENCE_PHOTO_TOO_LARGE`, `UPLOAD_TOO_LARGE`, `INVALID_REQUEST`, `INVALID_REQUEST_ID`, `INVALID_ACTIVATION_TIME`, `ACTIVATION_AFTER_JOURNEY_END`, `BUS_NOT_FOUND` | Validaciones de la solicitud de pánico: mensaje, foto, identificador, hora de activación y bus. |
| 422 | `REASON_REQUIRED`, `REASON_TOO_LONG`, `RESPONSE_TOO_LONG` | Validaciones del rechazo de un grupo. |
| 422 | `INVALID_END_REASON`, `INVALID_END_TIME`, `INVALID_END_SUMMARY` | Validaciones del fin del viaje por separación automática. |
| 422 | `BUS_QR_INVALID`, `BUS_NOT_IN_SERVICE` | Validaciones del inicio del viaje. |
| 422 | `LABEL_TOO_LONG`, `INVALID_INITIAL_COUNT`, `INVALID_CAPTURE_TIME`, `NEGATIVE_COUNT`, `OCCUPANCY_NOT_INITIALIZED`, `OCCUPANCY_INCONSISTENT` | Validaciones de la fuente de conteo y del aforo; una salida por debajo de cero marca el conteo como inconsistente. |
| 429 | `SUBSCRIPTION_LIMIT_USER`, `SUBSCRIPTION_LIMIT_COMPANY` | Se superó el máximo de streams abiertos por usuario o por empresa. |

**Documentación interactiva.** Swagger UI del servicio desplegado, con los grupos de endpoints del Sprint.

<img src="../docs/insights/sprint3-swagger-1.png" alt="Swagger UI de SafeBus con los grupos de endpoints del Sprint 3" width="750">

<img src="../docs/insights/sprint3-swagger-2.png" alt="Swagger UI de SafeBus: Counting sources, Bus Safety History, Live Notifications, Fleet Monitoring y Occupancy" width="750">

<img src="../docs/insights/sprint3-swagger-3.png" alt="Swagger UI de SafeBus: Passenger Requests, Passenger count (device), Journeys y Emergency Attention" width="750">

URL del repositorio de Web Services: https://github.com/upc-pre-202620-1acc0238-4939-dreamteam/safebus-backend

URL de la documentación desplegada: https://safebus-api-production-cb4d.up.railway.app/swagger-ui/index.html

#### 4.4.3.8. Software Deployment Evidence for Sprint Review

El despliegue del backend sigue el procedimiento de la sección 4.1.4: Railway construye la imagen desde el `Dockerfile` del repositorio de Web Services y la vuelve a desplegar en cada push a la rama enlazada, con una base de datos MySQL administrada. En este Sprint no cambiaron el `Dockerfile`, el `.dockerignore`, el `pom.xml` ni el perfil `prod`: entre el último commit anterior al Sprint (`155baa4`) y el merge del PR #18 (`8e4fe06`) el único archivo de configuración o de empaquetado que se modificó fue `application.properties`, con ocho propiedades nuevas. Todas tienen un valor por defecto en ese archivo, por lo que el servicio de Railway no necesita variables de entorno nuevas respecto de la tabla de 4.1.4.

**Web Services.**

| Elemento | Ubicación en el repositorio | Commit Id |
|---|---|---|
| Tareas programadas habilitadas por defecto: vencimiento de los grupos de solicitudes de pánico que superan su ventana; se pueden desactivar con `safebus.scheduling.enabled=false` | `SchedulingConfig`, `GroupExpiryJob`, `application.properties` | `c9cd30b` |
| Configuración del stream de notificaciones para supervisores: `safebus.notifications.delivery-threads=8`, `queue-capacity=1000`, `mailbox-capacity=64`, `max-per-user=3`, `max-per-company=50`, `keep-alive=PT15S` y `max-connection-age=PT30M` | `application.properties`, `NotificationKeepAliveJob` | `dceea20` |

Cualquiera de las propiedades nuevas puede sobrescribirse desde el servicio de Railway con una variable de entorno, sin modificar el repositorio. El perfil `prod` mantiene `spring.jpa.hibernate.ddl-auto=update`, de modo que las tablas de las nuevas entidades del Sprint (solicitudes y grupos de pánico, fuentes de conteo y aforo) las crea Hibernate al iniciar la aplicación, sin una migración manual.

**Aspectos de operación del Sprint.**

- El stream `GET /api/v1/notifications/stream` mantiene conexiones abiertas: el servidor envía un comentario de keep-alive cada 15 segundos, cierra cada conexión a los 30 minutos como máximo, y admite hasta 3 streams por usuario y 50 por empresa; el cliente debe reconectarse y recuperar lo perdido por REST.
- Las solicitudes de pánico aceptan una foto de evidencia; el límite de carga (6 MB por archivo y 7 MB por solicitud) ya existía antes del Sprint.
- Los datos de ejemplo del perfil `dev` no se cargan en producción, igual que en 4.1.4.

**Estado del despliegue de este Sprint.** El servicio de Railway se llama `safebus-api` y está publicado en https://safebus-api-production-cb4d.up.railway.app. Su deployment activo corresponde al merge del Pull Request #18 (`8e4fe06`, rama `feature/live-notifications`), del 11/11/2026. La construcción fue exitosa: inicialización en 52 s, build en 50 s y deploy en 5 s.

| Dato | Valor |
|---|---|
| Servicio en Railway | `safebus-api` |
| URL del servicio desplegado | https://safebus-api-production-cb4d.up.railway.app |
| Deployment activo | Merge del PR #18, commit `8e4fe06`, 11/11/2026 |
| Tiempos del build | Inicialización 52 s, build 50 s, deploy 5 s |

<img src="../docs/insights/sprint3-railway.png" alt="Deployment activo del servicio safebus-api en Railway" width="750">

**Web Services: ampliación del Sprint.** Railway despliega el servicio en cada push a `develop` (sección 4.1.4). Los PR #20 y #21 se integraron en `develop` el 28/11/2026, por lo que el deployment que corresponde al cierre del Sprint es el del merge del PR #21 (`e2d83c3`). Ninguno de los dos cambió el `Dockerfile`, el `pom.xml` ni los archivos de `src/main/resources`, por lo que no se requieren variables de entorno nuevas. Con `spring.jpa.hibernate.ddl-auto=update`, Hibernate crea tablas y columnas nuevas pero no cambia el tipo de una columna existente: en una base de datos creada antes del PR #21, la columna de imagen debe ampliarse a `MEDIUMBLOB` manualmente para que se acepten fotos de más de 64 KB.

**Aplicaciones móviles: Firebase App Distribution.** Las dos aplicaciones se distribuyen como APK firmado con una clave de release, subido manualmente desde la consola de Firebase App Distribution a un grupo de testers que recibe la invitación por correo; no se usa el SDK de Firebase en las aplicaciones. Los keystores, sus contraseñas y la configuración de Firebase no se versionan.

| Dato | Aplicación Android | Aplicación Flutter |
|---|---|---|
| Identificador de la aplicación | `com.dreamteam.safebus` | `com.dreamteam.safebus.flutter` |
| Versión | `0.1.1` (`versionCode` 1) | `1.0.0+2` (PR #11, `e9a0dbb`) |
| Firma de release | `keystore.properties` en la raíz, a partir de `keystore.properties.example` (PR #2, `cd9c47c`); la compilación de release falla si falta | `android/keystore.properties`, a partir de `keystore.properties.example`; `flutter build apk --release` falla si falta, y nunca firma con la clave de depuración |
| Comando de compilación | `./gradlew.bat assembleRelease '-PsafebusApiUrl=https://safebus-api-production-cb4d.up.railway.app'` | `flutter build apk --release --dart-define=SAFEBUS_API_URL=https://safebus-api-production-cb4d.up.railway.app` |
| Archivo generado | `app/build/outputs/apk/release/app-release.apk` | `build/app/outputs/flutter-apk/app-release.apk` |

**Procedimiento de distribución.**

1. Generar el keystore de release una sola vez con `keytool -genkeypair` y guardarlo junto con sus contraseñas fuera del repositorio.
2. Copiar `keystore.properties.example` a `keystore.properties` y completar la ruta del keystore, el alias y las contraseñas.
3. Compilar el APK de release apuntando a la URL de Railway con el comando de la tabla.
4. En la consola de Firebase, abrir **App Distribution**, elegir la aplicación registrada con su identificador y arrastrar el APK en **Versiones**.
5. Agregar el grupo de testers, escribir las notas de la versión y pulsar **Distribuir**. Antes de cada nueva subida se incrementa la versión.

<img src="../docs/insights/firebase-android.png" alt="Versión de la aplicación Android en Firebase App Distribution" width="750">

<img src="../docs/insights/firebase-flutter.png" alt="Versión de la aplicación Flutter en Firebase App Distribution" width="750">

**Landing Page.** La Landing Page se publica en Render desde su repositorio (sección 4.1.4). La rama `main` incluye al 28/11/2026 el endpoint de verificación de estado, que permite comprobar que el sitio publicado responde, y las mejoras visuales del Sprint.

#### 4.4.3.9. Team Collaboration Insights during Sprint

Los datos de esta sección se calcularon con Git sobre los repositorios de producto y del informe, para el periodo del Sprint (28/10/2026 a 29/11/2026,): commits sin merge por autor y por semana del Sprint, por fecha de commit, en la rama de integración de cada repositorio (`develop`, o `main` en la Landing Page). Las semanas son: semana 1 del 28/10 al 03/11, semana 2 del 04/11 al 10/11, semana 3 del 11/11 al 17/11, semana 4 del 18/11 al 24/11 y semana 5 del 25/11 al 29/11. Git registra commits, no esfuerzo ni revisiones: la cifra de cada integrante no mide por sí sola su aporte.

**safebus-api** (rama `develop`).

| Autor (nombre en git) | Correo | Commits | Semana 1 | Semana 2 | Semana 3 | Semana 4 | Semana 5 |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|
| ORION-tech-c | `asfernandezl.peru@gmail.com` | 57 | 46 | 8 | 0 | 0 | 3 |
| **Total** | | **57** | **46** | **8** | **0** | **0** | **3** |

**safebus-mobile**, aplicación Android (rama `develop`).

| Autor (nombre en git) | Correo | Commits | Semana 1 | Semana 2 | Semana 3 | Semana 4 | Semana 5 |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|
| leodev77 | `U202321020@upc.edu.pe` | 99 | 0 | 79 | 11 | 9 | 0 |
| Valentino Espinoza | `andre.espinoza.orrego@gmail.com` | 8 | 0 | 0 | 0 | 8 | 0 |
| ORION-tech-c | `asfernandezl.peru@gmail.com` | 3 | 0 | 0 | 0 | 3 | 0 |
| mathias | `mathiasarechaga62@gmail.com` | 2 | 0 | 0 | 0 | 0 | 2 |
| **Total** | | **112** | **0** | **79** | **11** | **20** | **2** |

**safebus-mobile-flutter**, aplicación Flutter (rama `develop`).

| Autor (nombre en git) | Correo | Commits | Semana 1 | Semana 2 | Semana 3 | Semana 4 | Semana 5 |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|
| ORION-tech-c | `asfernandezl.peru@gmail.com` | 11 | 0 | 0 | 0 | 0 | 11 |
| Valentino Espinoza | `andre.espinoza.orrego@gmail.com` | 8 | 0 | 0 | 0 | 8 | 0 |
| Mathias Acuache | `u202314898@upc.edu.pe` | 4 | 0 | 0 | 0 | 0 | 4 |
| mathias | `mathiasarechaga62@gmail.com` | 3 | 0 | 1 | 0 | 0 | 5 |
| **Total** | | **26** | **0** | **1** | **0** | **8** | **20** |

**safebus-landing** (rama `main`).

| Autor (nombre en git) | Correo | Commits | Semana 1 | Semana 2 | Semana 3 | Semana 4 | Semana 5 |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|
| leodev77 | `U202321020@upc.edu.pe` | 7 | 0 | 0 | 2 | 0 | 5 |
| Valentino Espinoza | `andre.espinoza.orrego@gmail.com` | 5 | 0 | 0 | 0 | 5 | 0 |
| mathias | `mathiasarechaga62@gmail.com` | 1 | 0 | 0 | 1 | 0 | 1 |
| **Total** | | **13** | **0** | **0** | **3** | **5** | **6** |

**dreamteam-report** (rama `develop`).

| Autor (nombre en git) | Correo | Commits | Semana 1 | Semana 2 | Semana 3 | Semana 4 | Semana 5 |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|
| ORION-tech-c | `asfernandezl.peru@gmail.com` | 23 | 0 | 0 | 23 | 0 | 0 |
| mathias | `mathiasarechaga62@gmail.com` | 5 | 0 | 3 | 2 |9| 3 |
| leodev77 | `U202321020@upc.edu.pe` | 1 | 0 | 0 | 1 | 1 | 0 |
| Valentino Espinoza | `andre.espinoza.orrego@gmail.com` | 1 | 0 | 1 | 0 | 10 | 1 |
| Mathias Acuache | `u202314898@upc.edu.pe` | 1 | 0 | 1 | 6 | 0 | 0 |
| **Total** | | **31** | **0** | **5** | **32** | **20** | **4** |

Correspondencia de identidades de Git: `ORION-tech-c` es Fernández Linares, Alvaro Sebastian; `leodev77`, Delgado Arriola, Leonardo Sebastian; `Valentino Espinoza`, Espinoza Orrego, Valentino Andre; `Mathias Acuache`, Acuache Lucas, Mathias Joaquin; y `mathias`, Arechaga Saavedra, Mathias Augusto (usuario de GitHub `MathZell`). Los commits de merge de los Pull Requests no se cuentan en las tablas.

##### Análisis e Interpretación de los Datos de Colaboración

1. **Distribución del trabajo.** Cada repositorio de producto tiene un autor principal que coincide con el líder de su aspecto en 4.4.3.2: `ORION-tech-c` en los Web Services (57 de 57 commits), `leodev77` en la aplicación Android (99 de 112) y en la Landing Page (7 de 13). Las dos aplicaciones móviles reúnen a cuatro autores cada una, y los cinco integrantes tienen commits en las aplicaciones móviles o en la Landing Page durante el Sprint.
2. **Frecuencia de trabajo.** El trabajo se concentró en pocos días por repositorio: 46 de los 57 commits del backend en la semana 1; 79 de los 112 commits de Android el 10/11/2026; y 13 de los 26 commits de Flutter entre el 28 y el 29/11/2026. La extensión del Sprint permitió que las semanas 4 y 5 concentren el trabajo de las aplicaciones móviles, la Landing Page y la distribución. Como en Sprints anteriores, la fecha de commit refleja cuándo se integró el trabajo y no cuánto tiempo tomó.
3. **Flujo de trabajo GitFlow.** En los Web Services y en la aplicación Flutter todo el trabajo llegó a `develop` mediante Pull Requests desde ramas `feature/`, `fix/` o `chore/`, salvo la rama `feature/add-bus-alerts`, integrada por avance rápido. En la aplicación Android y en la Landing Page parte del trabajo se integró por avance rápido o directamente en la rama principal, sin Pull Request. Integrar todos los cambios mediante Pull Request dejaría registro de la revisión de cada aporte en los cuatro repositorios.
4. **Informe.** Los commits del informe del periodo provienen de cinco cuentas y se concentran entre el 09 y el 11/11/2026. Los 23 commits de `ORION-tech-c` del 11/11/2026 corresponden a la redacción inicial de este Sprint 3, centrada en los Web Services; los 8 restantes añaden el diseño de entrevistas, el segmento 3 de entrevistas, la información de los videos y del equipo, y el student outcome. Los commits de la ampliación de esta sección a las aplicaciones móviles se registran al integrarla.

## 4.5. Validation Interviews

### 4.5.1. Diseño de Entrevistas

### Segmento 1: Operadores y Conductores de Transporte Público

1. ¿Qué tan fluido y directo le resultó el proceso de autenticación en la pantalla de Iniciar Sesión con sus credenciales de conductor y qué fue lo primero que llamó su atención al entrar a la pantalla principal de Mi Turno?
2. Observando la información del turno activo en la pantalla de Mi Turno, ¿le resulta evidente identificar los datos operativos de su unidad asignada (placa del bus, ruta programada y horario de servicio)?
3. En la pantalla principal de Mi Turno se muestra el estado de su programación del día. ¿Considera que esta ubicación es la ideal para confirmar rápidamente que está listo para iniciar su recorrido, o preferiría ver esta información en otra sección?
4. En la sección de Mi Turno, si tuviera que vincularse al bus que va a operar, ¿qué tan intuitivo le parece el flujo de validación empezando por el botón Validar Turno y escaneando el código QR físico de la unidad?
5. En la parte superior de la pantalla durante su recorrido, ¿cómo interpreta el indicador de estado del turno frente al tiempo de inicio y fin programado? ¿Le da una noción clara del avance de su jornada?
6. En la pantalla de operación, encontrará los datos de la ruta y las alertas vigentes del trayecto. ¿La interfaz visual con las etiquetas de ruta y avisos operativos le resulta clara y convincente para mantenerse informado sobre las condiciones de su recorrido sin distraer el manejo?
7. En la sección de Mis Alertas, ¿el diseño de tarjetas y etiquetas de estado (Pendiente de transmisión, Activa, En Progreso / En Atención, Cerrada) le facilita visualizar en qué etapa de respuesta se encuentra la central de la empresa ante su reporte?
8. En la pantalla de Mi Turno, el botón de Emergencia tiene prioridad máxima (Critical) asignada directamente a su perfil de conductor. ¿Le resulta claro cómo esta configuración garantiza que su alerta llegue de forma inmediata a la empresa sin depender de la aprobación de nadie ni de reportes de terceros?
9. En el sistema de asignaciones, su turno queda validado y protegido durante su horario de servicio para evitar que otra persona opere con su cuenta. Como conductor, ¿comprende cómo esta validación protege su identidad y responsabilidad sobre la unidad durante las horas de mayor afluencia?
10. En la barra de estado de la aplicación, ¿la información sobre la señal de red, el estado del GPS y el envío automático de coordenadas cada 30 segundos le da la seguridad de que la central conoce su ubicación exacta en tiempo real sin necesidad de reportarse por radio o teléfono?
11. Al presentarse una situación de peligro inminente (asalto, cobro de cupos o siniestro vial), ¿el botón rojo prominente de Emergencia en la zona inferior de la pantalla le genera la confianza de enviar un auxilio inmediato sin rodeos ni trámites previos?
12. A diferencia de las solicitudes de los pasajeros, el botón del conductor activa la emergencia en un solo toque sin exigirle rellenar formularios, redactar mensajes ni tomar fotografías. ¿Esta activación directa le parece lo suficientemente rápida y segura para no exponer su vida mientras está al volante?
13. Al presionar el botón de Emergencia, la aplicación confirma el envío en pantalla pero no emite ningún sonido de alarma ni vibración física en el teléfono. Conociendo el riesgo de represalias ante delincuentes armados, ¿esta respuesta silenciosa y discreta le resulta adecuada para proteger su integridad?
14. Como conductor que realiza jornadas desde la madrugada (4:00 a. m.) hasta altas horas de la noche, ¿la paleta de colores oscuros (Modo Oscuro / Dark Mode), los botones amplios y la fluidez de la aplicación le transmiten comodidad visual y le evitan deslumbramientos o fatiga ocular al manejar?
15. Sabiendo que la aplicación únicamente registra la ubicación GPS del vehículo durante el horario de su turno activo, y que bajo ninguna circunstancia graba audio, video ni monitorea su teléfono fuera de servicio, ¿se sentiría tranquilo y en total confianza utilizándola en su trabajo diario?
16. De todo lo que probó hoy (validación de turno con código QR, botón de emergencia silencioso en un toque, telemetría automática de ubicación y envío guardado sin conexión), ¿cuál herramienta considera que tendría el impacto más rápido para reducir los riesgos y situaciones de peligro en su ruta diaria?
17. Si su empresa de transporte o consorcio implementara SafeBus de forma permanente en todas las unidades de su flota, ¿estaría dispuesto a utilizar la aplicación en cada una de sus jornadas diarias? ¿Qué cambio o mejora le sugeriría a SafeBus para que le brinde mayor ayuda y seguridad al conducir en su ruta?

### Segmento 2: Supervisores

1. ¿Cómo consultas actualmente qué conductores, buses y rutas están asignados?
2. ¿Qué parte te resultó más sencilla y cuál más difícil?
3. ¿Hubo algún término, campo o botón que no entendiste?
4. ¿Cómo supiste que el turno quedó guardado?
5. ¿Qué información te faltó para supervisar la operación?
6. Del 1 al 5, ¿qué tan fácil fue completar las tareas? ¿Por qué?

Durante la prueba, deje que intente resolver cada tarea antes de orientarlo. Registre si la completó sin ayuda, con ayuda o no pudo completarla, junto con sus comentarios. No necesita ingresar como Conductor ni activar un turno: esas acciones pertenecen al otro segmento.

### Segmento 3: Pasajeros del Transporte Público

1. ¿Qué tan claro y sencillo le resultó el proceso de registro con su DNI y fotografía de rostro en la pantalla de **Registro**, y qué fue lo primero que llamó su atención al ingresar a la pestaña principal de **Mi viaje**?
2. Al abordar la unidad, ¿qué tan intuitivo le parece iniciar su recorrido mediante el escaneo del **código QR** del bus (o el ingreso manual del código) para verificar la placa, la empresa, la ruta y el conductor asignado?
3. Durante el trayecto, en la pestaña **Alertas del bus**, ¿la presentación de los avisos vigentes de la ruta le resulta clara y útil para mantenerse informado sobre incidentes o desvíos sin generar alarma innecesaria?
4. En el formulario de **Solicitar ayuda**, la aplicación le pide describir lo ocurrido y adjuntar una fotografía del incidente indicando expresamente que no utilice su foto de registro. ¿Le resulta evidente la diferencia entre la foto de identidad del registro y la foto de evidencia del incidente?
5. Al enviar una solicitud de seguridad, la pantalla informa que su reporte aún no constituye una emergencia por sí solo, sino que se agrupa con solicitudes de otros pasajeros de la misma unidad. ¿Comprende cómo funciona este umbral de agrupación antes de que la empresa escale el caso a emergencia?
6. En la pestaña **Mis solicitudes**, ¿las etiquetas y tarjetas de estado (**Agrupándose**, **En revisión**, **Emergencia activa**, **En atención** y **Cerrada**) le permiten identificar con claridad en qué etapa de evaluación o respuesta se encuentra su reporte?
7. Al momento de descender del bus, ¿reconoce con facilidad cómo y cuándo finaliza su viaje en la aplicación (ya sea de forma automática mediante la ubicación GPS al alejarse de la unidad o presionando el botón **Finalizar viaje**)?
8. De todo el flujo que probó hoy (verificación de unidad por QR, consulta de alertas del bus, solicitud de ayuda con evidencia y seguimiento de estados), ¿cuál funcionalidad considera más valiosa para sentirse seguro en sus desplazamientos diarios y qué mejora le sugeriría a SafeBus?

Las sesiones contrastan la comprensión y uso de los flujos de seguridad por rol. Se emplean cuentas y datos de prueba autorizados para el registro y las imágenes; las grabaciones del informe no muestran DNI completos ni fotos privadas de otros participantes.

| Segmento | Tareas a observar | Preguntas de validación |
|---|---|---|
| Pasajero | Registro con DNI y rostro, QR, consulta de alertas, envío de mensaje y foto, seguimiento y fin de viaje. | ¿Distingue foto de registro y evidencia? ¿Comprende que una solicitud individual no activa una emergencia? ¿Identifica espera de umbral, aprobación y atención? ¿Reconoce cuándo termina el viaje? |
| Conductor | Activación directa y seguimiento de emergencia. | ¿Comprende que su alerta tiene prioridad y no necesita evidencia, otras solicitudes ni aprobación? ¿Distingue envío pendiente y emergencia recibida? |
| Supervisor | Atención prioritaria y revisión de agrupaciones elegibles. | ¿Identifica qué emergencias ya están activas? ¿Puede revisar evidencia y aprobar/rechazar? ¿Distingue cierre de viaje de cierre de caso? |

| Caso de aceptación | Resultado que debe verificarse |
|---|---|
| Registro incompleto o DNI repetido | No se crea una segunda cuenta ni una cuenta activa sin foto requerida. |
| Uno o dos pasajeros; falta de mensaje/foto; reintento del mismo pasajero | No se habilita aprobación antes del umbral y un reintento no suma una persona. |
| Tercer pasajero en cinco minutos | Se crea una sola revisión pendiente; la emergencia se activa solamente al aprobarla. |
| Expiración, rechazo o solicitud offline tardía | No se genera una emergencia automática ni se arrastran contribuciones vencidas a otro grupo. |
| Pánico del conductor con grupos de pasajeros pendientes | La emergencia Critical se activa directamente y recibe prioridad. |
| Separación a 100 metros, breve, imprecisa o con datos antiguos | No se termina automáticamente el viaje. |
| Más de 100 metros durante 60 segundos con muestras válidas | Se termina una vez, se detiene la ubicación y se conserva acceso a solicitudes propias. |
| Salida del pasajero con una revisión pendiente | La evidencia y los aportes ya aceptados se conservan; no se cancela la revisión. |
| Acceso a alertas del bus y evidencia ajena | Se ven solo resúmenes permitidos; el servidor impide acceso a DNI, rostros y evidencia de otro pasajero. |

 Las sesiones contrastan la comprensión y uso de los flujos de seguridad por rol. Se emplean cuentas y datosde prueba autorizados para el registro y las imágenes; las grabaciones del informe no muestran DNI completos ni fotos privadas de otros participantes.

| Segmento | Tareas a observar | Preguntas de validación |
|---|---|---|
| Pasajero | Registro con DNI y rostro, QR, consulta de alertas, envío de mensaje y foto, seguimiento y fin de viaje. | ¿Distingue foto de registro y evidencia? ¿Comprende que una solicitud individual no activa una emergencia? ¿Identifica espera de umbral, aprobación y atención? ¿Reconoce cuándo termina el viaje? |
| Conductor | Activación directa y seguimiento de emergencia. | ¿Comprende que su alerta tiene prioridad y no necesita evidencia, otras solicitudes ni aprobación? ¿Distingue envío pendiente y emergencia recibida? |
| Supervisor | Atención prioritaria y revisión de agrupaciones elegibles. | ¿Identifica qué emergencias ya están activas? ¿Puede revisar evidencia y aprobar/rechazar? ¿Distingue cierre de viaje de cierre de caso? |

| Caso de aceptación | Resultado que debe verificarse |
|---|---|
| Registro incompleto o DNI repetido | No se crea una segunda cuenta ni una cuenta activa sin foto requerida. |
| Uno o dos pasajeros; falta de mensaje/foto; reintento del mismo pasajero | No se habilita aprobación antes del umbral y un reintento no suma una persona. |
| Tercer pasajero en cinco minutos | Se crea una sola revisión pendiente; la emergencia se activa solamente al aprobarla. |
| Expiración, rechazo o solicitud offline tardía | No se genera una emergencia automática ni se arrastran contribuciones vencidas a otro grupo. |
| Pánico del conductor con grupos de pasajeros pendientes | La emergencia Critical se activa directamente y recibe prioridad. |
| Separación a 100 metros, breve, imprecisa o con datos antiguos | No se termina automáticamente el viaje. |
| Más de 100 metros durante 60 segundos con muestras válidas | Se termina una vez, se detiene la ubicación y se conserva acceso a solicitudes propias. |
| Salida del pasajero con una revisión pendiente | La evidencia y los aportes ya aceptados se conservan; no se cancela la revisión. |
| Acceso a alertas del bus y evidencia ajena | Se ven solo resúmenes permitidos; el servidor impide acceso a DNI, rostros y evidencia de otro pasajero. |

Estos son criterios de la sesión de validación; sus resultados se registran al ejecutar las pruebas.

### 4.5.2. Registro de Entrevistas

#### Segmento 1: Operadores y Conductores de Transporte Público

##### Entrevista 1: Carlos Garcia

| Campo | Detalle |
| :--- | :--- |
| **Entrevistado** | Carlos Garcia |
| **Imagen** | ![Evidencia Entrevista 1 Carlos Garcia](../assets/CarIosG.png) |
| **Edad** | 45 |
| **Ocupación** | Conductor de transporte público |
| **Link** | [Entrevista 1 Segmento 1](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202410344_upc_edu_pe/IQBaEJgzHxbfRJH80Xyoaf39AXGQMfcEXHYby_HoqNwW6-0?e=455WMM&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) |
| **Resumen** | El entrevistado labora como conductor de transporte público en jornadas extensas (desde las 4:00 a. m. hasta la noche) y validó el flujo completo del rol conductor en SafeBus con credenciales de prueba. Indicó que el inicio de sesión es directo y que en **Mi turno** la tarjeta **Unidad asignada** permite identificar con claridad la placa, ruta, origen, destino y horario antes de salir. Completó sin dificultades el flujo de **Abrir lector QR** y **Validar QR e iniciar turno**, comprendiendo cómo esta verificación protege su responsabilidad frente a choferes no autorizados. Asimismo, valoró positivamente el panel **Ubicación durante el recorrido** como respaldo en zonas rojas y paraderos finales. Al probar el botón rojo **Emergencia**, destacó su accesibilidad con el pulgar, la activación en un solo toque sin formularios ni fotos, su respuesta completamente silenciosa ante agresores y el guardado local ante falta de señal. En **Mis alertas** identificó los filtros **En curso** y **Finalizadas**, verificó que **Cerrar turno** detiene el rastreo de ubicación y aprobó el soporte de Modo Oscuro para conducción nocturna. Como oportunidad de mejora, señaló que etiquetas de estado como `ACTIVE` o `CRITICAL` deberían mostrarse íntegramente en español y sugirió evaluar un botón físico Bluetooth en el timón para emergencias en movimiento. |

##### Entrevista 2: Miguel Torres

| Campo | Detalle |
| :--- | :--- |
| **Entrevistado** | Miguel Torres |
| **Imagen** | ![Evidencia Entrevista 2 Miguel Torres](../assets/MigueIT.png) |
| **Edad** | 42 |
| **Ocupación** | Conductor de transporte público |
| **Link** | [Entrevista 2 Segmento 1](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202410344_upc_edu_pe/IQC9FCvjAeQ1RZ8q5zTOY0kYAV6r-v6TR54tpsqDX0SajP4?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=m4Csyo) |
| **Resumen** | El entrevistado cuenta con diez años de experiencia en transporte público y evaluó el flujo del conductor destacando la rapidez del acceso corporativo y la limpieza visual de **Mi turno**. Identificó de inmediato los datos de **Unidad asignada**, completó la validación mediante **Abrir lector QR** y **Validar QR e iniciar turno**, y confirmó que vincular la credencial QR evita confusiones de responsabilidad sobre el bus. En **Ubicación durante el recorrido** revisó el aviso de seguimiento activo junto con la hora de la última captura, valorando no depender de llamadas ni mensajes para reportar su posición. Al presionar **Emergencia**, confirmó que la prioridad directa hacia la central, la ausencia de formularios, el funcionamiento silencioso en asaltos nocturnos y la retención sin conexión le transmiten seguridad real en ruta. En **Mis alertas** comprendió el seguimiento entre **En curso** y **Finalizadas**, y resaltó especialmente el diálogo de **Cerrar turno** por confirmar de forma explícita que se detiene el envío de ubicación al terminar la jornada, condición clave para su privacidad. Como oportunidad de mejora, propuso incorporar un interruptor manual dentro de la propia aplicación para activar el Modo Oscuro sin depender de la configuración del teléfono. |

##### Entrevista 3: Jorge Mendoza

| Campo | Detalle |
| :--- | :--- |
| **Entrevistado** | Jorge Mendoza |
| **Imagen** | ![Evidencia Entrevista 3 Jorge Mendoza](../assets/JorgeM.jpg) |
| **Edad** | 38 |
| **Ocupación** | Conductor de transporte público |
| **Link** | [Entrevista 3 Segmento 1](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202410344_upc_edu_pe/IQCJ7QGQFwHHS6czQP1QifvmAcNbuQJvgnRZ3tG5wtZ9dgM?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=h6NBLh) |
| **Resumen** | El entrevistado se desempeña como conductor urbano y validó la aplicación señalando que la pantalla inicial de **Mi turno** y la tarjeta **Unidad asignada** comunican de forma directa el vehículo, la ruta y el horario programado. Ejecutó el paso a paso de **Abrir lector QR** hasta **Validar QR e iniciar turno**, habilitó los permisos desde **Permitir ubicación** y comprobó el estado de seguimiento activo en pantalla. Evaluó el botón rojo **Emergencia**, destacando la rapidez de activación en un solo toque, la discreción al no emitir sonidos ni vibraciones que lo delaten y la visibilidad del aviso de envío pendiente cuando se pierde conexión a internet. Asimismo, recorrió sin inconvenientes la pestaña **Mis alertas** con sus filtros **En curso** y **Finalizadas**, validó el cierre ordenado mediante **Cerrar turno** y consideró adecuados el tamaño amplio de los botones y el contraste visual para manejar al amanecer y al anochecer. Como oportunidad de mejora, sugirió traducir al español todas las etiquetas de estado de los casos y añadir un breve tutorial introductorio la primera vez que el conductor inicia sesión. |

#### Segmento 2: Supervisores

##### Entrevista 4: Carlos Blancas

| Campo | Detalle |
| :--- | :--- |
| **Entrevistado** | Carlos Blancas |
| **Imagen** | ![Evidencia Entrevista 1 - Segmento 2 Carlos Blancas](../assets/ValidationCarlosBlancas.png) |
| **Edad** | 22 |
| **Ocupación** | Supervisor de empresa de transportes publicos |
| **Link** | [Entrevista 1 Segmento 2](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202321020_upc_edu_pe/IQBZcF356bhvRaX_wjal_wAhAbLDdB6bfMdN7JUBAe9RgCs?e=XXmZPC&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)|
| **Resumen** | Durante la evaluación de usabilidad de SafeBus desde el rol de Supervisor, la primera entrevista se realizó con Carlos Blancas en un tiempo aproximado de 9 minutos. Al inicio, comentó que el control habitual de conductores, buses y rutas suele llevarse mediante hojas de cálculo en Excel y mensajes por grupos de WhatsApp, lo cual genera desorden cuando ocurren cambios de última hora. A lo largo del recorrido por la aplicación, Carlos completó sin ayuda el inicio de sesión, reconociendo de inmediato su panel de Supervisor, así como la consulta de la flota, donde ubicó el bus de prueba y comprendió los datos de ubicación y aforo, sugiriendo además visualizar el estado de mantenimiento del vehículo. Al momento de asignar un turno, solicitó una breve aclaración para confirmar si el identificador del conductor correspondía a su DNI o a un código interno del sistema, tras lo cual ingresó los tres identificadores, configuró la fecha y hora mediante el calendario y el reloj sin dificultad y verificó el guardado gracias a la notificación del servidor y la aparición inmediata del registro en el listado. Asimismo, comprendió el propósito de las secciones de Revisiones y Emergencias, señalando que para decidir sobre una solicitud necesitaría ver el motivo detallado y evidencia adjunta, mientras que ante una emergencia diferenciaría los casos pendientes, atendidos y cerrados para contactar al conductor y reasignar otro bus si fuese necesario. Finalmente, calificó la facilidad de uso con un 4 sobre 5, destacando que lo más sencillo fue ingresar y revisar la flota, mientras que lo más difícil fue digitar identificadores numéricos en lugar de contar con selectores por nombre o placa y alertas de cruce de horarios.   |

##### Entrevista 5: Eduardo Velasquez

| Campo | Detalle |
| :--- | :--- |
| **Entrevistado** | Eduardo Velasquez |
| **Imagen** | ![Evidencia Entrevista 2 - Segmento 2 Eduardo Velasquez](../assets/ValidationEduardoVelasquez.png) |
| **Edad** | 23 |
| **Ocupación** | Supervisor de empresa de transportes publicos |
| **Link** | [Entrevista 2 Segmento 2](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202321020_upc_edu_pe/IQBZcF356bhvRaX_wjal_wAhAbLDdB6bfMdN7JUBAe9RgCs?e=XXmZPC&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) |
| **Resumen** | La segunda entrevista se llevó a cabo con Eduardo Velasquez durante 10 minutos, quien explicó que en operaciones tradicionales la consulta de asignaciones depende de cronogramas semanales enviados por chat o de llamadas directas al encargado de despacho. Dentro de SafeBus, Eduardo ingresó rápidamente con la cuenta de Supervisor y distinguió sin ayuda los identificadores numéricos de prueba frente a sus credenciales de acceso, aunque mencionó que en la práctica sería poco práctico recordar esos códigos de memoria. Requirió una orientación mínima al inicio para encontrar el buscador de flota fuera de la vista principal y para confirmar el formato horario de 12 o 24 horas y el paso final de guardado al programar el turno, tras lo cual reconoció sin problemas la confirmación en pantalla. Respecto a Revisiones y Emergencias, entendió la finalidad de ambos apartados, indicando que para evaluar solicitudes necesitaría visualizar la hora exacta del reporte junto con el turno asociado al conductor, y que ante una emergencia filtraría primero los casos pendientes para atenderlos por prioridad y actualizar su estado una vez resueltos. Al cierre, otorgó una puntuación de 4 sobre 5, señalando que revisar solicitudes y emergencias fue lo más sencillo, mientras que ubicar inicialmente el buscador de flota y asegurar el formato horario representó mayor dificultad, por lo que recomendó incorporar indicadores visuales de disponibilidad en tiempo real, como etiquetas de "Disponible" o "En ruta", y dar mayor jerarquía visual al botón de confirmación. |

##### Entrevista 6: Elverth Vasquez

| Campo | Detalle |
| :--- | :--- |
| **Entrevistado** | Elverth Vasquez |
| **Imagen** | <img src="../assets/EntrevistaElverthVasquez.png" alt="Entrevista a Elverth Vasquez"  height="250"/> |
| **Edad** | 25 |
| **Ocupación** | Supervisor de empresa de transportes publicos |
| **Link** | [Entrevista 3 Segmento 2](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202321020_upc_edu_pe/IQBZcF356bhvRaX_wjal_wAhAbLDdB6bfMdN7JUBAe9RgCs?e=XXmZPC&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) |
| **Resumen** | La tercera entrevista se realizó con Elverth Vasquez en una sesión de 8 minutos bajo el rol de Supervisor. Al responder la pregunta inicial, explicó que actualmente la asignación de conductores, buses y rutas suele consultarse mediante partes diarios impresos o tablas compartidas en Excel, complementadas con llamadas telefónicas cuando surge algún retraso en la operación. Durante el recorrido por SafeBus, Elverth completó todas las tareas sin necesidad de ayuda, comenzando por el inicio de sesión, donde identificó de inmediato su perfil de Supervisor y los módulos disponibles, y continuando con la consulta de la flota, donde ubicó el bus de prueba y comprendió sin dificultad su ubicación y aforo disponible, aunque comentó que mostrar la ruta asignada directamente en la vista del vehículo agilizaría la revisión. Al momento de asignar un turno, distinguió correctamente los identificadores numéricos del conductor, el bus y la ruta frente a sus credenciales de acceso, y configuró la fecha y hora de inicio y fin utilizando el calendario y el reloj de forma autónoma, verificando la zona horaria antes de guardar y reconociendo el registro exitoso tanto por el mensaje de confirmación del servidor como por la actualización inmediata en la lista de turnos. Posteriormente, ingresó a Revisiones y comprendió que la sección permite evaluar solicitudes operativas, señalando que para tomar una decisión necesitaría visualizar el motivo detallado de la petición, el turno afectado y la disponibilidad de personal de respaldo, mientras que en el apartado de Emergencias diferenció con claridad los casos pendientes, atendidos y cerrados, indicando que ante una alerta pendiente su protocolo sería comunicarse de inmediato con el conductor, gestionar el apoyo necesario y actualizar el estado conforme avance la atención. En las preguntas finales, señaló que lo más sencillo fue iniciar sesión, consultar el aforo de la flota y revisar emergencias, mientras que lo más tedioso fue digitar manualmente los identificadores numéricos al crear el turno, aunque no encontró ningún botón o término incomprensible más allá de sugerir etiquetas más descriptivas en los campos de ID para evitar confusiones con el DNI o la placa; finalmente, indicó que le gustaría contar con alertas automáticas ante cruces de horarios y calificó la facilidad de uso con un 5 sobre 5, destacando que la interfaz es directa, ordenada y fácil de recorrer desde el primer uso. |

#### Segmento 3: Pasajeros del Transporte Público

##### Entrevista 7: Bruno Elescano

| Campo | Detalle |
| :--- | :--- |
| **Entrevistado** | Bruno Elescano |
| **Imagen** | ![Evidencia Entrevista 1 Segmento 3](../assets/interview-validation-seg3.png) |
| **Edad** | 20 |
| **Ocupación** | Estudiante y  Trabajo mall |
| **Link** | [Entrevista 1 Segmento 3](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202314898_upc_edu_pe/IQB4ywRrjYAqRKxEaCHaV3lwAXIuJMJYvBcwoNCLI9Wl2y0?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=e4xwv4) |
| **Resumen** | El entrevistado utiliza el transporte público de manera habitual y validó el flujo del rol pasajero en SafeBus con una cuenta de prueba. Indicó que el registro con DNI y fotografía de rostro resulta directo, y que escanear el código QR de la unidad en **Mi viaje** (o ingresar el código manualmente ante reflejos o movimiento) le permite confirmar con claridad la placa, empresa, ruta y conductor asignado. Asimismo, distinguió correctamente entre la foto de identidad del registro y la foto de evidencia solicitada en **Solicitar ayuda**, y comprendió que una solicitud individual no activa de inmediato una emergencia general, sino que se agrupa con otros reportes de la misma unidad hasta alcanzar el umbral antes de escalar. En **Alertas del bus** y **Mis solicitudes** identificó con facilidad la progresión de estados (*Agrupándose*, *En revisión*, *Emergencia activa*, *En atención* y *Cerrada*), y reconoció que el viaje finaliza automáticamente mediante GPS al alejarse del bus o manualmente con el botón **Finalizar viaje**. Como oportunidad de mejora, señaló que en situaciones de riesgo real dentro de una unidad llena redactar una descripción o tomar una foto puede ser poco discreto, por lo que valoraría opciones de reporte aún más ágiles. *(Nota: en la grabación audiovisual se registró únicamente la pista de audio del entrevistador; las respuestas fueron documentadas inmediatamente al finalizar la sesión).* |

### 4.5.3. Evaluaciones según heurísticas

**UX Heuristics & Principles Evaluation**  
**Usability – Inclusive Design – Information Architecture**

* **CARRERA:** Ingeniería de Software
* **CURSO:** 1ACC0238 Aplicaciones para Dispositivos Móviles
* **NRC:** 4939
* **PROFESORES:** Quevedo Velasco, David Gerardo
* **AUDITOR:** DreamTeam (u202314898 — Acuache Lucas, Mathias Joaquin; u202320699 — Arechaga Saavedra, Mathias Augusto; u202321020 — Delgado Arriola, Leonardo Sebastián; u202410344 — Espinoza Orrego, Valentino Andre; u202414928 — Fernández Linares, Alvaro Sebastian)
* **CLIENTE(S):** Participantes de las sesiones de validación de SafeBus — Segmento 1: Carlos Garcia, Miguel Torres y Jorge Mendoza; Segmento 2: Carlos Blancas, Eduardo Velasquez y Elverth Vasquez; Segmento 3: Bruno Elescano

**SITE o APP A EVALUAR:**  
SafeBus (Aplicación móvil nativa Android / multiplataforma Flutter y Landing Page)

**TAREAS A EVALUAR:**  
El alcance de esta evaluación incluye la revisión de usabilidad, diseño inclusivo y arquitectura de la información de las siguientes tareas ejecutadas durante las entrevistas de validación:

1. Inicio de sesión por rol y validación de turno del conductor mediante código QR (User Flow 1: US16, US01, US02).
2. Activación inmediata y silenciosa de emergencia crítica, envío fuera de línea, consulta en **Mis alertas** y cierre formal de turno (User Flow 2: US04, US05, US18).
3. Consulta de flota en vivo, revisión de aforo, atención de emergencias/revisiones y asignación de turnos por el supervisor (User Flows 7, 8 y 9: US10, US11, US13).
4. Registro de pasajero, escaneo de QR del bus, envío de solicitud con evidencia fotográfica, seguimiento de umbral y finalización de viaje (User Flows 3, 4, 5 y 6: US23, US06, US07, US08, US24).

No están incluidas en esta versión de la evaluación las siguientes tareas:

1. Integración con botones físicos de pánico externos vía Bluetooth en cabina.
2. Despacho automático directo hacia centrales externas de la Policía Nacional del Perú (105) o Serenazgo.
3. Generación de reportes históricos mensuales de siniestralidad y gestión de mantenimiento vehicular.

**ESCALA DE SEVERIDAD:**  
Los problemas identificados en las sesiones de validación se puntúan tomando en cuenta la siguiente escala de severidad:

| Nivel | Descripción |
| :---: | :--- |
| **1** | **Problema superficial:** Puede ser fácilmente superado por el usuario u ocurre con muy poca frecuencia. No necesita ser corregido a no ser que exista disponibilidad de tiempo. |
| **2** | **Problema menor:** Puede ocurrir con un poco más de frecuencia o resulta ligeramente difícil de superar para el usuario. Se le debe asignar una prioridad baja para resolverlo de cara a la siguiente entrega. |
| **3** | **Problema mayor:** Ocurre frecuentemente o los usuarios no son capaces de resolverlo por sí solos. Es importante corregirlo y se le debe asignar una prioridad alta. |
| **4** | **Problema muy grave:** Un error de gran impacto que impide al usuario continuar con el uso de la aplicación. Es imperativo corregirlo antes del lanzamiento. |

**TABLA RESUMEN:**

| # | Problema | Escala de severidad | Heurística / Principio violado |
| :---: | :--- | :---: | :--- |
| **1** | Etiquetas técnicas de estado y prioridad (`ACTIVE`, `CRITICAL`, `IN_PROGRESS`, `CLOSED`) visibles en inglés cuando la interfaz está configurada en español. | 2 | Usability: Consistencia y estándares / Inclusive Design: Provide comparable experience |
| **2** | Ingreso manual de identificadores numéricos en **Assign shift** sin selectores por nombre o placa ni advertencia temprana ante cruces de horario. | 3 | Usability: Reconocer antes que recordar / Prevención de errores |
| **3** | Dificultad inicial para localizar el buscador de flota fuera de la vista principal y ambigüedad en el selector de formato horario y botón final de confirmación. | 2 | Information Architecture: Is it findable? / Usability: Visibilidad del estado del sistema |
| **4** | Ausencia de información contextual inmediata (ruta asignada en la vista del bus, hora exacta/turno en **Revisiones** y etiquetas de disponibilidad en **Flota**). | 2 | Usability: Flexibilidad y eficiencia de uso / Information Architecture: Is it usable? |
| **5** | Fricción y falta de discreción al exigir descripción escrita y captura fotográfica obligatoria en **Solicitar ayuda** dentro de unidades con alta ocupación. | 3 | Usability: Flexibilidad y eficiencia de uso / Inclusive Design: Consider situation |
| **6** | Ausencia de un interruptor manual de Modo Oscuro (*Dark Mode*) dentro de la aplicación y falta de una guía rápida inicial en el primer acceso del conductor. | 1 | Usability: Control y libertad del usuario / Ayuda y documentación |

---

**DESCRIPCIÓN DE PROBLEMAS:**

**PROBLEMA #1: Etiquetas técnicas de estado y prioridad mostradas en inglés dentro de la interfaz en español**

* **Severidad:** 2
* **Heurística / Principio violado:** Usability — Consistencia y estándares / Inclusive Design — Provide comparable experience
* **Flujo afectado:** User Flow 2 — Activación de emergencia y seguimiento en **Mis alertas** (US04)

<div align="center">
  <img src="../docs/ux-ui-mobile-design/userflow/Userflow2.png" alt="Flujo de emergencia del conductor y estados de alerta" width="600"/>
</div>

* **Problema:**  
  Durante las sesiones de validación con los conductores (Carlos Garcia y Jorge Mendoza), cuando la aplicación estaba configurada en español latinoamericano (`es`), los chips de estado y prioridad en las tarjetas de **Mi turno** y **Mis alertas** mostraron los valores literales del dominio en inglés (`ACTIVE`, `CRITICAL`, `IN_PROGRESS`, `CLOSED`). Esto rompe la consistencia idiomática de la interfaz y ralentiza la interpretación rápida en usuarios no familiarizados con términos técnicos en inglés.
* **Recomendación:**  
  Mapear todas las enumeraciones de estado y prioridad a recursos localizados en `strings.xml` (`values-es`), asegurando que las tarjetas presenten etiquetas equivalentes en español (*Activo*, *Crítica*, *En atención*, *Cerrada*) cuando el usuario seleccione dicho idioma.

---

**PROBLEMA #2: Ingreso manual de identificadores numéricos y ausencia de validación preventiva en la asignación de turnos**

* **Severidad:** 3
* **Heurística / Principio violado:** Usability — Reconocer antes que recordar / Prevención de errores
* **Flujo afectado:** Flujo de asignación de turno en **Asignaciones** (US13)

<div align="center">
  <img src="../docs/ux-ui-mobile-design/userflow/Userflow7.png" alt="Flujo de gestión y asignación operativa del supervisor" width="600"/>
</div>

* **Problema:**  
  En las tres entrevistas del segmento de Supervisores (Carlos Blancas, Eduardo Velasquez y Elverth Vasquez), los participantes señalaron fricción al programar un turno en **Assign shift**, debido a que el formulario solicita digitar manualmente los identificadores numéricos del conductor, bus y ruta. Esto provocó dudas iniciales sobre si ingresar el DNI o el código interno, obligó a recordar códigos numéricos de memoria y recién notificó los cruces de horario en el paso final al guardar en el servidor.
* **Recomendación:**  
  Sustituir los campos de texto numérico libre por selectores desplegables con autocompletado que muestren nombres y placas legibles (por ejemplo, *"Carlos Garcia — ABC-126 — Ruta 107"*), incorporando una validación anticipada en el paso de horario que advierta sobre solapamientos antes de llegar al paso de confirmación.

---

**PROBLEMA #3: Baja visibilidad inicial del buscador de flota y ambigüedad en el formato horario al programar turnos**

* **Severidad:** 2
* **Heurística / Principio violado:** Information Architecture — Is it findable? / Usability — Visibilidad del estado del sistema
* **Flujo afectado:** User Flow 7 — Monitoreo de flota (US11) y programación de turnos (US13)

<div align="center">
  <img src="../docs/ux-ui-mobile-design/mockups-mobile/US11 · Flota en lista.png" alt="Vista de lista de flota del supervisor" width="260"/>
</div>

* **Problema:**  
  Durante la validación con supervisores (Eduardo Velasquez), se evidenció dificultad inicial para ubicar el buscador de vehículos dentro de la vista de **Flota**, así como incertidumbre momentánea para confirmar si el selector horario operaba en formato de 12 o 24 horas y para distinguir con claridad el botón final de guardado frente a la acción secundaria de retroceso.
* **Recomendación:**  
  Anclar la barra de búsqueda en la cabecera fija de la vista **Flota**, mostrar de forma explícita el indicador AM/PM (o estándar de 24 horas) en el resumen previo de la asignación y reforzar el contraste visual del botón primario **Guardar en el servidor** en el paso final.

---

**PROBLEMA #4: Falta de contexto inmediato en tarjetas de Flota y Revisiones**

* **Severidad:** 2
* **Heurística / Principio violado:** Usability — Flexibilidad y eficiencia de uso / Information Architecture — Is it usable?
* **Flujo afectado:** User Flows 7 y 9 — Consulta de flota y revisión de agrupaciones de pasajeros (US10, US11)

<div align="center">
  <img src="../docs/ux-ui-mobile-design/mockups-mobile/US10 · Revisar grupo.png" alt="Vista de revisión de agrupación de solicitudes" width="260"/>
</div>

* **Problema:**  
  Los entrevistados del segmento de Supervisores señalaron que, al auditar la flota o evaluar una solicitud agrupada de pasajeros, necesitan consultar información adicional antes de tomar una decisión operativa: visualizar directamente la ruta asignada y etiquetas de disponibilidad (*Disponible* / *En ruta*) en la vista de cada unidad, así como la hora exacta del reporte y el turno vinculado dentro del detalle de **Revisiones**.
* **Recomendación:**  
  Incorporar en las tarjetas de **Flota** una insignia de estado operativo (*En ruta* / *Disponible*) junto al nombre de la ruta activa, y añadir en las tarjetas de **Revisiones** la marca horaria exacta y la referencia del turno en curso.

---

**PROBLEMA #5: Fricción y baja discreción al redactar descripción y capturar foto en unidades con alta ocupación**

* **Severidad:** 3
* **Heurística / Principio violado:** Usability — Flexibilidad y eficiencia de uso / Inclusive Design — Consider situation
* **Flujo afectado:** User Flow 6 — Envío de solicitud de pánico con evidencia del pasajero (US08)

<div align="center">
  <img src="../docs/ux-ui-mobile-design/mockups-mobile/US08 · Enviar solicitud de pánico.png" alt="Formulario de solicitud de seguridad con evidencia fotográfica" width="260"/>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="../docs/ux-ui-mobile-design/userflow/Userflow6.png" alt="Flujo de solicitud con evidencia del pasajero" width="520"/>
</div>

* **Problema:**  
  Durante la validación del rol de pasajero (Bruno Elescano), el usuario comprendió adecuadamente la diferencia entre la fotografía de registro y la evidencia del incidente, así como la regla de umbral colectivo. Sin embargo, advirtió que en un bus congestionado o frente a un incidente de riesgo real, redactar un texto descriptivo y apuntar con la cámara para tomar una fotografía obligatoria puede resultar lento y poco discreto ante posibles agresores.
* **Recomendación:**  
  Mantener el requerimiento de evidencia para evitar falsas alarmas, pero optimizar la interacción incorporando botones de selección rápida de categoría (*Asalto*, *Hostigamiento*, *Emergencia médica*, *Conducción peligrosa*) que autocompleten el texto base, reduciendo el tiempo de escritura y exposición del teléfono en ruta.

---

**PROBLEMA #6: Ausencia de selector manual de Modo Oscuro y guía inicial de primer uso para conductores**

* **Severidad:** 1
* **Heurística / Principio violado:** Usability — Control y libertad del usuario / Ayuda y documentación
* **Flujo afectado:** User Flow 1 — Acceso y configuración de cuenta del conductor (US16, US01)

<div align="center">
  <img src="../docs/ux-ui-mobile-design/mockups-mobile/US04 · Mi turno.png" alt="Vista principal de turno activo y botón de emergencia" width="260"/>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="../docs/ux-ui-mobile-design/userflow/Userflow1.png" alt="Flujo de inicio de sesión y validación QR" width="520"/>
</div>

* **Problema:**  
  Actualmente, el Modo Oscuro (*Dark Mode*) en `CoreTheme` se adapta únicamente a la configuración global del sistema operativo Android, sin ofrecer un interruptor dentro de la pestaña **Cuenta**. Durante las pruebas (Miguel Torres y Jorge Mendoza), se señaló que los conductores que inician turnos de madrugada prefieren activar manualmente el tema oscuro desde la propia aplicación sin navegar por los ajustes del teléfono, además de contar con una breve orientación visual la primera vez que ingresan.
* **Recomendación:**  
  Incorporar en la vista **Cuenta** un selector de apariencia (*Sistema / Claro / Oscuro*) y añadir una tarjeta breve de bienvenida en el primer inicio de sesión que resuma en tres pasos la validación por código QR, el envío automático de ubicación y el funcionamiento silencioso del botón de emergencia.
