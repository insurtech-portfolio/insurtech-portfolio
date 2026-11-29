# Stack tecnológico oficial — Portfolio Insurtech

**Estado:** Aprobado  
**Versión:** 1.0  
**Fecha:** Noviembre de 2026

## 1. Objetivo

Definir las tecnologías, herramientas y plataformas que se utilizarán en los proyectos del Portfolio Insurtech.

El stack busca desarrollar aplicaciones que representen escenarios reales de la industria aseguradora, incorporando conocimientos de negocio, análisis funcional, arquitectura de software, desarrollo, bases de datos, infraestructura y cloud computing.

Se priorizarán herramientas gratuitas, ediciones Community y planes sin costo cuando estén disponibles. Antes de utilizar servicios pagos se evaluarán sus costos y alternativas.

## 2. Control de versiones y colaboración

- Git: control de versiones distribuido.
- GitHub: repositorios y colaboración.
- GitHub Projects: planificación y seguimiento del trabajo.
- GitHub Issues: requerimientos, tareas, defectos y mejoras.
- GitHub Pull Requests: revisión e integración de cambios.
- GitHub Actions: automatización de pruebas y procesos CI/CD.
- GitHub Wiki: documentación complementaria.
- GitHub Discussions: conversaciones y decisiones abiertas.
- GitHub Copilot: asistencia para programación.
- Dependabot: detección y actualización de dependencias vulnerables o desactualizadas, según disponibilidad.

La documentación principal de cada proyecto permanecerá versionada en archivos Markdown dentro de su repositorio.

## 3. Backend

**Lenguaje:** Java 21 LTS.  
**Framework:** Spring Boot.  
**IDE:** IntelliJ IDEA.  
**Herramienta de construcción:** Maven.

Componentes previstos:

- Spring Web: construcción de APIs REST.
- Spring Data JPA: acceso y persistencia de datos.
- Hibernate: implementación ORM.
- Spring Security: autenticación y autorización.
- Bean Validation: validación de datos de entrada.
- Spring Boot Actuator: información de salud y métricas.
- OpenAPI/Swagger: documentación de APIs.

La arquitectura inicial será un monolito modular. La adopción de microservicios se evaluará únicamente cuando exista una necesidad funcional o técnica.

## 4. Base de datos

**Motor:** PostgreSQL.

Se utilizará SQL para el diseño, consulta y manipulación de datos.

Se estudiarán e implementarán:

- Modelado conceptual, lógico y físico.
- Entidades y relaciones.
- Claves primarias y foráneas.
- Restricciones e índices.
- Transacciones.
- Consultas y joins.
- Integridad referencial.
- Migraciones y evolución del esquema.

**Herramienta de migraciones:** Flyway.

**Herramienta de administración:** DBeaver Community.

## 5. Frontend

**Lenguaje:** TypeScript.  
**Biblioteca:** React.  
**Framework:** Next.js.

Tecnologías complementarias:

- HTML.
- CSS.
- Tailwind CSS.
- Node.js y npm para herramientas y ejecución del ecosistema JavaScript.
- App Router de Next.js.

El frontend consumirá las APIs REST del backend Java mediante HTTP/HTTPS.

## 6. Contenedores y desarrollo local

- Docker.
- Docker Compose.
- Imágenes y contenedores.
- Volúmenes persistentes.
- Redes.
- Variables de entorno.
- Health checks.

El entorno local será la primera plataforma de ejecución y validación de los proyectos.

## 7. Testing y calidad

### Backend

- JUnit 5.
- Mockito.
- Testcontainers.
- Pruebas unitarias.
- Pruebas de integración.

### Frontend

- Vitest.
- React Testing Library.
- Playwright para pruebas end-to-end.

### Calidad de código

- Checkstyle o Spotless para Java.
- TypeScript en modo estricto.
- Revisiones mediante Pull Requests.
- Automatización de controles con GitHub Actions.

## 8. Cloud y despliegue

### Render

Se utilizará como plataforma inicial para publicar MVP y aplicaciones de demostración, previa evaluación de planes, límites y costos.

### Amazon Web Services (AWS)

Se estudiará como plataforma cloud empresarial, con foco en conocimientos transferibles al mercado laboral.

Servicios y conceptos a estudiar:

- IAM: identidades y permisos.
- VPC: redes virtuales.
- EC2: máquinas virtuales.
- S3: almacenamiento de objetos.
- RDS: bases de datos administradas.
- ECR: registro de imágenes de contenedores.
- ECS y Fargate: ejecución de contenedores.
- Application Load Balancer: distribución de tráfico.
- CloudWatch: monitoreo y logs.
- Secrets Manager: administración de secretos.

El aprendizaje de AWS no implica que todos los proyectos deban desplegarse en esa plataforma.

No se crearán recursos que generen costos sin revisar previamente su impacto económico.

## 9. Infraestructura como código y automatización

- Terraform: herramienta prevista para aprender infraestructura como código.
- GitHub Actions: integración continua y automatización de despliegues.
- Docker: empaquetado y ejecución reproducible.

Terraform se incorporará en una etapa posterior, una vez consolidados los fundamentos de infraestructura y cloud.

## 10. Arquitectura general

El modelo inicial de aplicación será:

1. Next.js, React y TypeScript para la interfaz.
2. Spring Boot y Java para la lógica de negocio y APIs.
3. PostgreSQL para persistencia.
4. Flyway para migraciones.
5. Docker Compose para ejecución local.
6. Render para publicación inicial.
7. AWS como plataforma de aprendizaje cloud.

## 11. Herramientas de trabajo

- IntelliJ IDEA: desarrollo backend Java.
- Visual Studio Code: frontend y documentación.
- Docker Desktop: administración de contenedores.
- DBeaver Community: administración PostgreSQL.
- Bruno: pruebas manuales de APIs.
- Git y GitHub: versionado y colaboración.
- Mermaid: diagramas técnicos y funcionales.

## 12. Principios de implementación

1. Priorizar el aprendizaje y la comprensión de las tecnologías.
2. Evitar complejidad innecesaria.
3. Implementar primero localmente.
4. Versionar código, scripts y documentación.
5. Aplicar pruebas desde etapas tempranas.
6. Mantener separados los módulos de negocio.
7. Evitar microservicios prematuros.
8. Controlar los costos de infraestructura.
9. Documentar las decisiones arquitectónicas.
10. Incorporar nuevas herramientas únicamente cuando aporten valor.

## 13. Evolución del stack

El stack podrá evolucionar mediante decisiones arquitectónicas documentadas. Cualquier modificación deberá evaluar impacto en los proyectos existentes, compatibilidad, costos y objetivos de aprendizaje.
