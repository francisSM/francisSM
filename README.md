### Hola, soy Francisco

Estudiante de último año de **Ingeniería Informática** con enfoque generalista en ingeniería de software, resolución práctica de problemas y construcción de sistemas completos de punta a punta. Combino desarrollo **backend, full-stack y móvil** con administración de **infraestructura Linux** e integración de hardware y servicios, priorizando soluciones mantenibles, estables y adaptadas a restricciones reales de operación.

---

### Stack Técnico

| Área | Mayor dominio | Uso de apoyo / Experiencia |
| :--- | :--- | :--- |
| **Lenguajes** | Python, TypeScript, JavaScript, SQL | Kotlin, Bash, Pawn |
| **Frontend & Móvil** | React, Next.js, HTML5, CSS3 | React Native (Expo), Jetpack Compose |
| **Backend & APIs** | FastAPI, Node.js, Express, APIs REST, Server-Sent Events (SSE) | Prisma ORM, arquitectura orientada a microservicios, RabbitMQ |
| **Bases de Datos** | PostgreSQL (Supabase, PostGIS), SQLite (modo WAL) | MariaDB, MongoDB |
| **Linux, Redes & Sistemas** | Debian, Ubuntu, Armbian (SBC), Nginx (reverse proxy), Tailscale (VPN mesh) | Servidores dedicados (ReHLDS, PufferPanel), hardware biométrico en red local |
| **Contenedores & Despliegue** | Docker, operación de servicios y APIs en VPS Linux autogestionados | Entornos de prueba aislados, automatización de servicios Linux, GitHub Actions |
| **Testing, QA & Docs** | Contratos de API, pruebas de integración y E2E, documentación de arquitectura y despliegue | Pruebas unitarias en lógica crítica, BDD (Behave / Gherkin) |
| **Flujo & Herramientas** | Git (Gitflow, feature branches, Conventional Commits), GitHub, GitLab, VS Code, PyCharm | Flujos de ingeniería asistida por IA (revisión, prototipado y refactorización) |

---

### Proyectos Destacados *(privados por confidencialidad)*

#### 1. Sistema biométrico autónomo de control de asistencia
> Registro y monitoreo de asistencia en entorno industrial con conectividad intermitente, operando de forma local sin depender de la nube.
- **Stack:** Python (FastAPI), SQLite (modo WAL), Server-Sent Events (SSE), Armbian Linux (SBC), terminal biométrico en red local, Tailscale.
- **Logros técnicos:**
  - Integración directa de hardware biométrico con procesamiento local (*edge computing*) para operación autónoma sin conexión a internet.
  - Diseño de persistencia concurrente y resiliente con SQLite en modo WAL adaptada a hardware embebido.
  - Actualización de estados en tiempo real mediante SSE y administración remota segura a través de red VPN mesh (Tailscale).

#### 2. Aplicación móvil de reporte de incidentes urbanos geolocalizados
> Plataforma full-stack para el registro, consulta y visualización geográfica de incidentes comunitarios reportados por usuarios.
- **Stack:** React Native (Expo), Python (FastAPI), PostgreSQL con PostGIS.
- **Logros técnicos:**
  - Modelado relacional y consultas espaciales con PostGIS para indexar y filtrar reportes por ubicación.
  - Construcción de una API REST desacoplada en FastAPI para gestionar el ciclo de vida de los reportes.
  - Integración completa entre cliente móvil multiplataforma y base de datos geoespacial.

#### 3. Plataforma web de gestión de gastos compartidos
> Aplicación full-stack para centralizar el registro, división y seguimiento de gastos compartidos en grupos u hogares sin planillas manuales.
- **Stack:** Next.js, TypeScript, Prisma, PostgreSQL (Supabase).
- **Logros técnicos:**
  - Tipado de extremo a extremo desde el esquema de base de datos con Prisma hasta la interfaz en Next.js y TypeScript.
  - Diseño de flujos CRUD completos y cálculo automático de balances sobre PostgreSQL gestionado.

#### 4. Infraestructura Linux autogestionada y servidores dedicados
> Operación de entornos propios, aislados y estables para alojar aplicaciones web, ambientes de prueba y servidores dedicados de baja latencia.
- **Stack:** Linux (Debian/Ubuntu), Docker, Nginx, PufferPanel, ReHLDS, Pawn (AMX Mod X).
- **Logros técnicos:**
  - Operación continua de VPS Linux con contenedores Docker y enrutamiento mediante Nginx como reverse proxy.
  - Provisión de entornos de prueba aislados para validar despliegues antes de pasar a producción.
  - Desarrollo y compilación local de plugins modulares personalizados en Pawn.

---

### Prácticas de Ingeniería y Flujo de Trabajo

- **Control de versiones ordenado:** trabajo sistemático con Git mediante Gitflow, ramas por funcionalidad (*feature branches*), Pull Requests y mensajes estandarizados con Conventional Commits.
- **Arquitectura pragmática:** selección de tecnologías y motores de persistencia según el contexto real del problema (SQLite WAL en entornos edge sin red frente a PostgreSQL/PostGIS para cargas relacionales y geoespaciales).
- **Seguridad y operación responsable:** administración remota sobre redes privadas (Tailscale) sin exponer servicios innecesarios, separación de configuraciones sensibles y resguardo estricto de código propietario.
- **Validación orientada a integración:** verificación de contratos de API, flujos completos (E2E) y comportamiento en entornos aislados antes de liberar cambios.
- **Documentación y colaboración:** documentación clara de arquitectura, instalación y despliegue, junto con experiencia coordinando equipos en proyectos técnicos.

---

### Profundizando Actualmente

- **Automatización de pruebas y CI/CD:** estandarización de pruebas unitarias complementarias a integración/E2E y automatización de pipelines.
- **Sistemas distribuidos y mensajería asíncrona:** desacoplamiento de servicios con colas de mensajes (RabbitMQ) y despliegues reproducibles en contenedores.
- **Ingeniería asistida por IA:** integración disciplinada de herramientas de IA en revisión, prototipado y refactorización manteniendo control técnico y calidad de código.
