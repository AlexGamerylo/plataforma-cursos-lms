# Plataforma de cursos corporativos

Área/Categoría: Trabajo para un cliente | Periodo: 2026 | Estado: En desarrollo

Plataforma web de formación corporativa (LMS) construida sobre WordPress con un plugin propio (`lms-core`) que concentra toda la lógica académica y la interfaz de usuario, acompañada de un tema mínimo personalizado.

**Problema que resuelve:** centraliza la capacitación interna de empresas y equipos en un solo sistema con acceso restringido, separando vistas y permisos para estudiantes, docentes, administradores académicos y empresas cliente, con seguimiento de progreso, asistencias, calificaciones y emisión de certificados.

**Qué hice en el proyecto:** desarrollo del plugin modular `lms-core` (21 módulos organizados por capas de dominio, aplicación, infraestructura y presentación), vistas e interfaz propia del frontend, tema ligero, pruebas automatizadas de verificación en Playwright, scripts de respaldo/despliegue y panel de monitoreo operativo.

> **Repositorio de presentación:** el código fuente es privado por tratarse de un trabajo para un cliente. Aquí se documenta su alcance, arquitectura general y capturas con datos de prueba.

## Equipo de trabajo

- [Jeremy Llerena](https://github.com/AlexGamerylo)

## Capturas / Demo

> **Nota sobre capturas:** todas las capturas corresponden a un entorno local con datos de prueba ficticios, sin información ni marcas de clientes reales.

![Panel del estudiante](docs/screenshots/main.png)

![Contenido de un curso](docs/screenshots/02-contenido-curso.png)

![Calificaciones del estudiante](docs/screenshots/03-calificaciones.png)

![Panel docente](docs/screenshots/04-panel-docente.png)

![Registro de asistencia](docs/screenshots/05-asistencias.png)

![Edición del contenido de un curso](docs/screenshots/06-docente-contenido.png)

## Módulos y funcionalidad

- [x] Acceso restringido con control de permisos por rol (RBAC): estudiante, docente, administración académica y vista empresa
- [x] Panel del estudiante con cursos activos, progreso promedio, próximas entregas, calendario, anuncios y certificados
- [x] Estructura de cursos por secciones y unidades con lecturas, documentos PDF, enlaces, videos en streaming, foros, tareas y evaluaciones
- [x] Libro de calificaciones (*gradebook*) con ponderación por categorías, notas publicadas y exportación a CSV
- [x] Módulo docente con cola de corrección manual, gestión de contenido de cursos y registro de asistencias para sesiones sincrónicas con evidencias
- [x] Panel de administración académica con indicadores globales, alertas operativas, gestión de cursos, usuarios, matrículas, empresas y plantillas
- [x] Vista empresa con seguimiento por cohorte, colaboradores, progreso, horas acumuladas, reportes y descargas
- [x] Emisión y verificación de certificados al completar los requisitos de cada curso
- [x] Flujo de operación con entorno local en Docker, migraciones versionadas de esquema, pruebas automatizadas en Playwright y panel de monitoreo

## Tecnologías

`PHP` | `WordPress` | `JavaScript` | `MariaDB` | `Redis` | `Bunny Stream` | `Docker` | `Playwright`

## Ejecución

Código privado: no se puede ejecutar.

## Métricas de Progreso

| Indicador | Valor |
| :--- | :--- |
| Commits totales | 4 |
| Issues/PRs fusionados | 1/1 issues · 1/1 PRs |
| Módulos en `lms-core` | 21 |
| Cambios cerrados en auditoría interna | 21/21 |
| Cobertura de pruebas | Verificación E2E y smoke tests con Playwright |
| Última actualización | 2026-12-16 |

## Retrospectiva y Aprendizajes

- **Habilidades desarrolladas:** arquitectura modular en PHP dentro de WordPress, diseño de control de acceso por roles, operación en VPS con MariaDB y Redis, pruebas E2E con Playwright y flujos de despliegue con rollback.
- **Qué funcionó bien:** aislar toda la lógica y las vistas dentro de un plugin propio (`lms-core`) separado del tema, y mantener un entorno local reproducible con Docker y datos sanitizados antes de cada entrega.
- **Qué se podría mejorar:** continuar ampliando la batería de pruebas automatizadas sobre flujos complejos de calificación y reportes por cohorte conforme avanza el desarrollo.
- **Conceptos técnicos clave aplicados:** separación por capas (Domain, Application, Infrastructure, Presentation), RBAC, migraciones versionadas de base de datos, caché con Redis y verificación post-despliegue.
