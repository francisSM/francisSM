### Hola, soy Francisco

Estudiante de último año de **Ingeniería Informática** con enfoque generalista en ingeniería de software, resolución práctica de problemas y construcción de sistemas completos de punta a punta. Combino desarrollo **backend, full-stack y móvil** con administración de **infraestructura Linux**, seguridad aplicada e integración de servicios y hardware, priorizando soluciones mantenibles, eficientes y adaptadas a restricciones reales de operación.

---

### Stack Técnico

| Área | Mayor dominio | Uso de apoyo / Experiencia |
| :--- | :--- | :--- |
| **Lenguajes** | Python, TypeScript, JavaScript, SQL | Go, Dart, Kotlin, Bash, Pawn |
| **Frontend & Móvil** | React, Next.js, HTML5, CSS3 | Flutter (Riverpod), React Native (Expo), Jetpack Compose |
| **Backend & APIs** | FastAPI, Node.js, Express, APIs REST, OpenAPI, Server-Sent Events (SSE) | Go (APIs REST, JWT/JWKS, proxy en streaming), Prisma ORM, microservicios, RabbitMQ |
| **Bases de Datos** | PostgreSQL (Supabase, PostGIS), SQLite (modo WAL y `sqflite` offline-first) | MariaDB, MongoDB |
| **Linux, Redes & Seguridad** | Debian, Ubuntu, Armbian (SBC), Nginx, Caddy (reverse proxy / HTTPS), Tailscale (VPN mesh) | Cifrado E2EE (AES-256-GCM), servidores dedicados (ReHLDS, panel web), hardware biométrico en red local |
| **Contenedores & CI/CD** | Docker (contenedores endurecidos `read_only` / non-root), operación en VPS Linux, GitHub Actions (CI/CD y Releases) | Entornos de prueba aislados, automatización de servicios Linux, firma de binarios y checksums SHA-256 |
| **Testing, QA & Docs** | Pruebas de integración, contrato OpenAPI, E2E y smoke Docker; documentación de arquitectura y despliegue | Pruebas unitarias (`go test -race`, Flutter widget tests), BDD (Behave / Gherkin) |
| **Flujo & Herramientas** | Git (Gitflow, feature branches, Conventional Commits), GitHub, GitLab, VS Code, PyCharm | Flujos de ingeniería asistida por IA (revisión, prototipado y refactorización) |

---

### Proyectos Destacados *(privados por confidencialidad)*

#### 1. Aplicación móvil offline-first de gestión profesional con cifrado Zero-Knowledge (E2EE) *(Desplegado en producción)*
> Aplicación Android para gestión operativa (finanzas, comisiones, inventario, cuotas y agenda) diseñada para operar completamente sin conexión con sincronización delta cifrada en segundo plano y respaldo redundante.
- **Stack:** Flutter (Dart, Riverpod, `sqflite`), Go 1.23, SQLite (modo WAL), AES-256-GCM, Docker, Caddy/Nginx, Google Sign-In & Drive API, GitHub Actions.
- **Logros técnicos:**
  - **Cifrado Zero-Knowledge (AES-256-GCM):** sobres cifrados en cliente con derivación de claves y bóveda envuelta; el servidor jamás almacena ni inspecciona datos de negocio en texto plano.
  - **Backend Go en producción:** binario estático en contenedor Docker endurecido (`read_only`, usuario no-root) con SQLite WAL, autenticación Google Sign-In (RS256/JWKS), rotación de refresh tokens anti-replay y auditoría sin PII alineada a **ISO/IEC 25010 y 27001/27002**.
  - **Respaldo y auto-actualización segura:** respaldo silencioso en VPS + Google Drive (`drive.appdata`) y distribución de APK ARM64 firmados desde CI/CD con verificación `SHA-256` mediante un proxy autenticado en streaming.
  - **Calidad automatizada:** pipeline CI/CD en GitHub Actions con chequeo de higiene de secretos, 5 niveles de pruebas en Go (`-race`, contrato OpenAPI, integración y smoke Docker) más análisis estático y widget tests en Flutter.

#### 2. Sistema biométrico autónomo de control de asistencia *(Desplegado en producción)*
> Registro y monitoreo de asistencia en entorno industrial con conectividad intermitente, operando de forma local sin depender de la nube.
- **Stack:** Python (FastAPI), SQLite (modo WAL), Server-Sent Events (SSE), Armbian Linux (SBC), terminal biométrico en red local, Tailscale.
- **Logros técnicos:**
  - Integración directa de hardware biométrico con procesamiento local (*edge computing*) para operación autónoma sin conexión a internet.
  - Diseño de persistencia concurrente y resiliente con SQLite en modo WAL adaptada a hardware embebido.
  - Actualización de estados en tiempo real mediante SSE y administración remota segura a través de red VPN mesh (Tailscale).

#### 3. Aplicación móvil de reporte de incidentes urbanos geolocalizados
> Plataforma full-stack para el registro, consulta y visualización geográfica de incidentes comunitarios reportados por usuarios.
- **Stack:** React Native (Expo), Python (FastAPI), PostgreSQL con PostGIS.
- **Logros técnicos:**
  - Modelado relacional y consultas espaciales con PostGIS para indexar y filtrar reportes por ubicación.
  - Construcción de una API REST desacoplada en FastAPI para gestionar el ciclo de vida de los reportes.
  - Integración completa entre cliente móvil multiplataforma y base de datos geoespacial.

#### 4. Plataforma web de gestión de gastos compartidos
> Aplicación full-stack para centralizar el registro, división y seguimiento de gastos compartidos en grupos u hogares sin planillas manuales.
- **Stack:** Next.js, TypeScript, Prisma, PostgreSQL (Supabase).
- **Logros técnicos:**
  - Tipado de extremo a extremo desde el esquema de base de datos con Prisma hasta la interfaz en Next.js y TypeScript.
  - Diseño de flujos CRUD completos y cálculo automático de balances sobre PostgreSQL gestionado.

#### 5. Infraestructura Linux autogestionada y servidores dedicados *(En producción)*
> Operación de entornos propios, aislados y estables para alojar aplicaciones web, APIs, ambientes de prueba y servidores dedicados de baja latencia.
- **Stack:** Linux (Debian/Ubuntu), Docker, Nginx / Caddy, panel web de administración, ReHLDS, Pawn (AMX Mod X).
- **Logros técnicos:**
  - Operación continua de VPS Linux con contenedores Docker y enrutamiento mediante reverse proxy.
  - Provisión de entornos de prueba aislados para validar despliegues antes de pasar a producción.
  - Desarrollo y compilación local de plugins modulares personalizados en Pawn.

---

### Prácticas de Ingeniería y Flujo de Trabajo

- **Control de versiones ordenado:** trabajo sistemático con Git mediante Gitflow, ramas por funcionalidad (*feature branches*), Pull Requests, releases versionados y mensajes estandarizados con Conventional Commits.
- **Arquitectura pragmática:** selección de lenguajes, motores y patrones según las restricciones reales del sistema (Go + SQLite WAL en contenedores endurecidos, arquitecturas *offline-first* ante conectividad intermitente, o PostgreSQL/PostGIS para cargas relacionales y espaciales).
- **Seguridad por diseño y operación responsable:** cifrado Zero-Knowledge en cliente (AES-256-GCM), contenedores Docker endurecidos (`read_only`, non-root), controles alineados a ISO/IEC 25010 y 27001/27002, administración remota sobre VPN privada (Tailscale) y verificación automática de higiene de secretos en CI.
- **Validación multi-capa y CI/CD:** pruebas de contrato OpenAPI, integración, detector de condiciones de carrera (`-race`), pruebas de widgets/E2E y pipelines automatizados en GitHub Actions.
- **Documentación y colaboración:** documentación clara de arquitectura, contratos de API y despliegue, junto con experiencia coordinando equipos en proyectos técnicos.

---

### Profundizando Actualmente

- **Sistemas distribuidos y mensajería asíncrona:** desacoplamiento de servicios con colas de mensajes (RabbitMQ), sincronización *offline-first* y despliegues reproducibles en contenedores.
- **Seguridad aplicada y observabilidad en producción:** criptografía en aplicaciones cliente-servidor, endurecimiento de contenedores y monitoreo operativo de servicios autogestionados.
- **Ingeniería asistida por IA:** integración disciplinada de herramientas de IA en revisión, prototipado y refactorización manteniendo control técnico, pruebas automatizadas y calidad de código.
