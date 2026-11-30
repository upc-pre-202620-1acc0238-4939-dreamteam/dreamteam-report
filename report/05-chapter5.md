[← Volver al índice](00-chapter0.md#contenido)

# Conclusiones y recomendaciones

## Conclusiones

* **Validación de la Problemática y Enfoque Lean UX:**  
La validación de la problemática realizada en el TB1 de una manera profunda y teniendo en cuenta los segmentos objetivos que se ha realizado en nuestra primera entrega AV1, nos ha podido ayudar a poder contrastar y validar los Problem Statements y poder llevar esto al enfoque Lean UX, en esta sección se ha podido realizar el diseño de nuestro producto móvil, siguiendo una estructurada definida como un estilo general de lo que se va a tener en cuenta, así también como información de la arquitectura en el cual se destaca los tags, tipografía, botones, iconos, el color que vamos a escoger, el sistema de búsqueda así como también el de navegación. Teniendo en cuenta todo esto se ha podido realizar un diseño UI de nuestra landing page tanto en desktop como en mobile haciendo wireframes y mockups, posteriormente con la información necesaria y ayudándonos de las user stories establecidas hemos realizado el prototipado de nuestro app mobile con wireframes y mockups, además de implementar wireflow diagrams y user Flow diagrams en el cual se han visto happy y unhappy path por parte del usuario.

* **Arquitectura de Software y Modelado Domain-Driven Design (DDD):**  
  La aplicación rigurosa de Domain-Driven Design a nivel estratégico (EventStorming, Bounded Context Canvas y Context Mapping) y a nivel táctico demostró la viabilidad técnica para desacoplar el ecosistema de SafeBus en siete Bounded Contexts especializados: *Identity & Access Management (IAM)*, *Fleet & Workforce Management*, *Trip & Location Tracking*, *Passenger Identity & Journey*, *Safety Case Management*, *External Escalation* y *Risk Zone Intelligence*. Este particionamiento modular, junto con el modelado arquitectónico bajo el estándar C4 (Contexto, Contenedores y Componentes), garantiza que los flujos de alta exigencia temporal (como el despacho de alertas críticas y la telemetría en tiempo real) no colisionen con las consultas transaccionales de aforo ni con la gestión de usuarios, proveyendo una base robusta, escalable y mantenible para el ciclo de vida del software.

* **Especificación Ágil y Trazabilidad de Requisitos:**  
  La construcción de las 24 historias de usuario estructuradas con criterios de aceptación en lenguaje Gherkin (Given-When-Then), complementada con el mapa de impacto (*Impact Mapping*) y el *Product Backlog* priorizado en Story Points, asegura una trazabilidad directa entre las metas de negocio (reducir incidentes y tiempos de atención) y los incrementos de software a entregar en cada iteración. La formulación de historias técnicas (*Spike Stories*) para el consumo continuo de GPS en segundo plano y la ingesta ordenada de eventos de conteo de pasajeros redujo la incertidumbre tecnológica antes de iniciar la fase de codificación.

* **Producto Validado e Implementado**  
    Siguiendo la estructura del UX y UI design, así también como las user stories, se paso a la producción de nuestro proyecto en el cual se ha comenzado por la creación de la landing page en desktop en el cual debe de ser responsive y asemejarlo a Mobile, se ha realizado así también una primera versión de nuestra app móvil en Android Studio, teniendo en cuenta los mockups realizado y los happy e unhappy paths del usuario, asimismo se ha desplegado la landing page. Ademas de ello se ha evidenciado el Sprint número 1, abarcando todo lo que se ha trabajado tanto en el AV1 como en el TB1, en ello se evidencia la participación activa del equipo en diversas plataformas para delegar los roles de cada uno, etc.  

## Recomendaciones

* **Roadmap para el Sprint 1 (Hito TB1):**  
  Se recomienda priorizar la puesta en marcha de la infraestructura base del backend y el despliegue del Landing Page institucional estático, asegurando la exposición pública de los Términos y Condiciones y los formularios de contacto comercial. En paralelo, se debe avanzar con la implementación de los servicios RESTful del Bounded Context *Identity & Access Management (IAM)* y el flujo de validación de turnos mediante códigos QR (*Fleet & Workforce*), estableciendo las bases de autenticación y autorización requeridas para los demás componentes.

* **Roadmap para el Sprint 2 (Hito AV2):**  
  En la siguiente fase de desarrollo, el foco técnico debe orientarse a la sincronización en tiempo real de la telemetría GPS (*Trip & Location Tracking*) y al registro de cuentas de pasajeros con validación fotográfica y cálculo de distanciamiento geográfico (>100 metros durante 60 segundos) para el cierre automático del viaje. Asimismo, se sugiere configurar una suite de pruebas automatizadas (pruebas unitarias y de integración BDD) sobre los controladores y casos de uso principales para mantener la estabilidad del código.

* **Estrategia de Adopción y Mitigación de Barreras Operativas:**  
  A partir de las apreciaciones recogidas en las entrevistas de los supervisores, se recomienda incorporar en las aplicaciones interfaces minimalistas con guías de inducción rápida que reduzcan la resistencia al cambio del personal operativo. Además, la arquitectura debe considerar el almacenamiento local persistente (SQLite) en los dispositivos móviles para garantizar que las alertas y coordenadas emitidas en zonas de sombra o baja cobertura celular se encolen de forma segura y se transmitan automáticamente en cuanto se restablezca la conectividad.

---

# Video About-the-Product

- Screenshot: ![Pantalla de revisión de solicitudes de SafeBus](assets/sc-abp.png)
- URL OneDrive: https://1drv.ms/v/c/4ccbfea3dd84941e/IQB0CHFXqxYISIFu322g8kNdAQJ9yvG8B2zpcmwtbKYQnU4?e=J0Y2mZ
- URL YouTube: https://youtu.be/CmgAapos8QI
- Duración: 00:00:36

El video About-the-Product presenta SafeBus, la solución móvil de la startup DreamTeam orientada a la seguridad durante la ruta en el transporte público. Está dirigido a los visitantes del Landing Page, interesados en conocer el modelo de negocio y las características principales del producto, y a los usuarios de las aplicaciones, que realizan las tareas de seguridad soportadas por la solución. El tono es promocional y consistente con el adoptado para la marca, enfatizando la protección del conductor y del pasajero mediante un sistema integrado al vehículo.

El video recorre el producto a través de sus tres roles complementarios, construidos de forma nativa en Kotlin, Jetpack Compose y Material 3. El conductor valida su unidad por QR y dispone de un botón de emergencia que, con un solo toque, declara un caso Critical y lo envía a la empresa. El pasajero verifica el bus, inicia su viaje y puede enviar una solicitud de pánico con mensaje y evidencia. El supervisor monitorea la flota, atiende las emergencias y revisa los grupos de solicitudes. Se destaca el diferenciador de SafeBus: una solicitud individual no es una emergencia; al reunir tres pasajeros distintos en cinco minutos, el caso pasa a aprobación de la empresa y se genera una emergencia High, evitando falsas alarmas y priorizando la respuesta según la gravedad real.

---

# Video App Validation

[Evaluación vía Firebase App Distribution — ver heurísticas en Anexo E]

---

# Video About-The-Team

- **Screenshot:** ![Screenshot de Introduccion](assets/sc-abt.png)
- **URL OneDrive:** https://upcedupe-my.sharepoint.com/:v:/g/personal/u202320699_upc_edu_pe/IQDXRy9ktl1fRquoH1HdP_n4AUzi5EMRpRNn6OEb-hN48mg?e=EyNlQG&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D

- **URL YouTube:** https://youtu.be/UYOXSxXtMzw

El video **About-The-Team** resume el proceso de trabajo realizado por el equipo DreamTeam durante el desarrollo de SafeBus. Incluye escenas con imágenes o grabaciones de sesiones de trabajo real del equipo, complementadas con narración en voz en off, e incorpora el testimonio ante cámara de cada integrante, quien describe las actividades realizadas, el logro del student outcome correspondiente y el desarrollo de las competencias alcanzadas. El tono es reflexivo y cierra con la retrospectiva grupal del proyecto.

**Pauta de secuencias de contenido**

| Timing (hh:mm:ss) | Sección |
|---|---|
| 00:00| Introducción: presentación del equipo DreamTeam y del proyecto SafeBus. |
| 00:17| Resumen del proceso de trabajo: sesiones reales del equipo con narración en voz en off. |
| 01:02 | Testimonio – Mathias Joaquin Acuache Lucas: actividades, outcome y competencias (~1 minuto). |
| 02:31| Testimonio – Leonardo Sebastian Delgado Arriola: actividades, outcome y competencias (~1 minuto). |
| 03:31| Testimonio – Mathias Augusto Arechaga Saavedra: actividades, outcome y competencias (~1 minuto). |
| 04:53| Testimonio – Alvaro Sebastian Fernandez Linarez: actividades, outcome y competencias (~1 minuto). |
| 06:32| Testimonio – Valentino Andre Espinoza Orrego: actividades, outcome y competencias (~1 minuto). |



**Evidencias visuales para el video About-The-Team**

A continuación se muestran capturas reales del prototipo SafeBus que evidencian la fase de desarrollo y pruebas del equipo, incorporadas en el video About-The-Team.

![Organizacion del Equipo](assets/abteam2.png)

![Reuniones del equipo](assets/abteam1.png)

![Turno activo del conductor con botón de emergencia](assets/02-conductor-turno-emergencia.png)

![Solicitud de pánico del pasajero con mensaje y evidencia](assets/05-pasajero-solicitud-panico.png)

![Pantalla de revisión de solicitudes de SafeBus](assets/07-supervisor-revision-3de3.png)


---

# Glosario

| Término | Definición |
|---------|------------|
| Solicitud de pánico del pasajero | Mensaje y foto enviados por una cuenta asociada al viaje; una solicitud individual no activa una emergencia. |
| Umbral de solicitudes | Tres pasajeros distintos del mismo bus y turno en cinco minutos habilitan revisión empresarial. |
| Emergencia del conductor | Alerta Critical activada directamente sin umbral ni aprobación previa. |
| Emergencia de pasajeros | Alerta High activada por aprobación empresarial de una agrupación elegible. |
| Foto de rostro | Imagen privada aportada durante el registro del pasajero; no reemplaza evidencia de un incidente. |
| Cierre automático del viaje | Fin de la asociación tras más de 100 metros durante 60 segundos con ubicaciones válidas. |

---

# Bibliografía

> Requisitos mínimos: 4 papers Q1/Q2 (≤ 2 años de antigüedad) — 2 de dominio del
> problema, 2 de técnicas de desarrollo móvil aplicadas. Organizar por categorías:
> a) Dominio de negocio, b) Métodos/técnicas/approaches de ingeniería de software,
> c) Lenguajes, frameworks y herramientas. Formato APA. Ver Anexo G.

## a) Dominio de negocio

- Asociación Automotriz del Perú [AAP]. (2024). *Reporte estadístico sobre el parque automotor y siniestralidad vial en Lima y Callao*. AAP. https://aap.org.pe/
- Defensoría del Pueblo del Perú. (2024). *Informe defensorial sobre la seguridad ciudadana y la prevención del acoso en los servicios de transporte público urbano de Lima Metropolitana y Callao*. Defensoría del Pueblo. https://www.defensoria.gob.pe/
- Kapatsila, B., & Grisé, E. (2025). An empirical investigation of the impact of preferences for physical, social, and security factors on the feeling of safety on public transit. *Transportation Research Part A: Policy and Practice*, 193, 104501. https://doi.org/10.1016/j.tra.2025.104501
- La República. (2024, 20 de febrero). *Más de 14.000 denuncias por extorsión a nivel nacional: transportistas entre los sectores más afectados*. La República. https://larepublica.pe/
- Ledoux, J., & Marrone, M. (2024). The evolving landscape of public transport security: A review of technological advancements. *Transportation Research Part A: Policy and Practice*, 181, 103942. https://doi.org/10.1016/j.tra.2023.103942
- Ministerio de Transportes y Comunicaciones [MTC]. (2024). *Anuario estadístico de siniestralidad vial en el transporte terrestre urbano en el Perú*. Observatorio Nacional de Seguridad Vial. https://www.gob.pe/mtc
- Panamericana Televisión. (2025, 15 de enero). *Ola de extorsiones a transportistas: denuncian cobro de cupos y ataques armados en rutas de Lima y Callao*. Panamericana Digital. https://panamericana.pe/

## b) Métodos, técnicas y approaches de ingeniería de software

- Cohn, M. (2004). *User stories applied: For agile software development*. Addison-Wesley Professional. https://www.mountaingoatsoftware.com/books/user-stories-applied
- Evans, E. (2003). *Domain-driven design: Tackling complexity in the heart of software*. Addison-Wesley Professional. https://www.domainlanguage.com/ddd/
- Gothelf, J., & Seiden, J. (2021). *Lean UX: Designing great products with agile teams* (3.ª ed.). O'Reilly Media. https://www.oreilly.com/library/view/lean-ux-3rd/9781098108762/
- Ünlü, H., Demirörs, O., & Tüzün, E. (2024). Microservice-based projects in agile world: A structured interview. *Information and Software Technology*, 165, 107334. https://doi.org/10.1016/j.infsof.2023.107334
- Zhong, C., Li, S., Huang, H., Liu, X., Chen, Z., Zhang, Y., & Zhang, H. (2024). Domain-driven design for microservices: An evidence-based investigation. *IEEE Transactions on Software Engineering*, 50(6), 1425–1449. https://doi.org/10.1109/TSE.2024.3385835

## c) Lenguajes, frameworks y herramientas

- Android Developers. (2024). *Jetpack Compose: Modern toolkit for building native UI*. Google Developers. https://developer.android.com/develop/ui/compose
- Brown, S. (2024). *The C4 model for visualising software architecture*. Structurizr. https://c4model.com/
- PostgreSQL Global Development Group. (2024). *PostgreSQL 16.0 documentation*. PostgreSQL. https://www.postgresql.org/docs/16/index.html
- RabbitMQ. (2024). *RabbitMQ documentation: Messaging that just works*. Broadcom / VMware. https://www.rabbitmq.com/docs
- Spring Framework. (2024). *Spring Boot reference documentation (Version 3.3)*. VMware Tanzu. https://docs.spring.io/spring-boot/index.html

---

# Anexos
## Anexo. Enlaces y Recursos Digitales del Proyecto

| Recurso | Descripción | Identificador / Enlace |
| :--- | :--- | :--- |
| **Organización GitHub** | Espacio oficial de la startup | [GitHub Org](https://github.com/upc-pre-202620-1acc0238-4939-dreamteam) |
| **Repositorio del Reporte** | Código fuente del informe Markdown | [dreamteam-report](https://github.com/upc-pre-202620-1acc0238-4939-dreamteam/dreamteam-report) |
| **Event Storming** | link del Miro | [Event Storming](https://miro.com/app/board/uXjVHn-32vA=/?share_link_id=323821691090) |
| **Video Needfinding Interviews** | Compilación de entrevistas a conductores | `upc-pre-202620-1acc0238-4939-dreamteam-needfinding-av1.mp4` — [Ver Video]([completar-url]) |
| **Entrevista 1 (Carlos García)** | Grabación individual (Conductor, 45 años) | [Ver en SharePoint Stream](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202410344_upc_edu_pe/IQDxbGA3NcI4QJTFe6GnCx8pAQvz3SOZwqUSE4nQZNJK-xc?e=GFwsLX) |
| **Entrevista 2 (Miguel Torres)** | Grabación individual (Conductor, 42 años) | [Ver en SharePoint Stream](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202410344_upc_edu_pe/IQC9FCvjAeQ1RZ8q5zTOY0kYAV6r-v6TR54tpsqDX0SajP4?e=ueAqmB) |
| **Entrevista 3 (Jorge Mendoza)** | Grabación individual (Conductor, 38 años) | [Ver en SharePoint Stream](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202410344_upc_edu_pe/IQD4wjK9m5zCTYguNpfw6csmAUHHSHx-iHAi5NocSGR3BJU?e=ujXq9R) |
| **Reporte de Participación AV1** | Evaluación de desempeño del Team Leader | `upc-pre-202620-1acc0238-4939-dreamteam-performance-av1.docx` — [Ver Documento]([completar-url]) |

## Anexo A. Student Outcome

Ver estructura en [00-chapter0.md](00-chapter0.md#student-outcome).

## Anexo B. Participant Performance Report

Documento independiente en Word/PDF:
`upc-pre-202620-1acc0238-4939-dreamteam-performance-av1.docx` (y `.pdf`)

