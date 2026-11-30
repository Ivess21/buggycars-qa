# Buggy Cars Rating | QA Manual

Proyecto de pruebas manuales sobre [Buggy Cars Rating](https://buggy.justtestit.org/), una aplicación web de práctica.

## Alcance

- **Registro de usuarios:** 5 casos de prueba, positivos y negativos, asociados a 5 historias de usuario.
- **Reportes de bugs:** 4 defectos en registro, perfil y listado de vehículos.
- **Rendimiento y calidad web:** auditoría con Lighthouse.

## Casos de prueba

📄 [Historias de usuario y casos de prueba (.ods)](plan-y-casos/historias-y-casos-de-prueba.ods)

**Resultado:** 4 aprobados y 1 fallido.

| Caso | Historia | Qué verifica | Estado | Evidencia |
|---|---|---|---|---|
| CP-01 | US-01 | Registro con datos válidos | ✅ Aprobado | [Captura](evidencias/CP-01-registro-exitoso.png) |
| CP-02 | US-02 | Validación de campos obligatorios | ❌ Fallido (ver BG-004) | [Captura](evidencias/CP-02-campos-vacios.png) |
| CP-03 | US-03 | Rechazo de contraseña de 4 caracteres | ✅ Aprobado | [Captura](evidencias/CP-03-password-corta.png) |
| CP-04 | US-04 | Rechazo de contraseña sin mayúsculas | ✅ Aprobado | [Captura](evidencias/CP-04-password-sin-mayuscula.png) |
| CP-05 | US-05 | Rechazo de usuario ya existente | ✅ Aprobado | [Captura](evidencias/CP-05-usuario-existente.png) |

**Limitación:** US-01 también requiere iniciar sesión después del registro. Ningún caso de esta planilla verifica ese criterio.

## Bugs reportados

| ID | Módulo | Defecto | Prioridad | Evidencia |
|---|---|---|---|---|
| [BG-001](reportes-de-bugs/BG-001-perfil-caracteres.odt) | Perfil | Permite guardar nombre y apellido con caracteres especiales | Baja | Incluida en el reporte |
| [BG-002](reportes-de-bugs/BG-002-orden-rank.odt) | Listado | La columna Rank no ordena los vehículos numéricamente | Baja | [Página 1](evidencias/BG-002-pagina-1.png) · [Página 3](evidencias/BG-002-pagina-3.png) |
| [BG-003](reportes-de-bugs/BG-003-paginacion.odt) | Listado | La paginación permite avanzar a páginas inexistentes | Alta | [Captura](evidencias/BG-003-pagina-7-de-5.png) |
| [BG-004](reportes-de-bugs/BG-004-mensaje-last-name.odt) | Registro | Last Name muestra el mensaje de obligatorio de First Name | Media | [Captura](evidencias/BG-004-last-name.png) |

> Los reportes están en formato `.odt`. Se pueden descargar y abrir con LibreOffice.

## Seguimiento en Jira

Registro de los 4 defectos documentados en un tablero Kanban de Jira. Figuran en `To Do`: es un proyecto de práctica, sin un equipo de desarrollo que los corrija.

| Reporte | Ticket de Jira |
|---|---|
| BG-001 | KAN-1 |
| BG-002 | KAN-2 |
| BG-003 | KAN-3 |
| BG-004 | KAN-4 |

![Tablero de Jira con los 4 bugs en To Do](evidencias/JIRA-tablero.png)

### Ejemplo de ticket: BG-003

![Detalle del ticket KAN-3 en Jira](evidencias/JIRA-BG-003.png)

## Lighthouse

| Performance | Accessibility | Best Practices | SEO |
|:---:|:---:|:---:|:---:|
| 67 | 60 | 69 | 75 |

📄 [Reporte completo (PDF)](LighthouseReport.pdf)

> Lighthouse advirtió que las extensiones de Chrome afectaron negativamente el rendimiento de carga en esta ejecución. El puntaje de Performance debe interpretarse con esa limitación.

## Herramientas

- Jira: registro de defectos en un tablero Kanban.
- LibreOffice: casos de prueba y reportes de bugs.
- Flameshot: capturas de evidencia.
- Lighthouse: auditoría web.

## Nota sobre los datos

Las credenciales que aparecen en los documentos pertenecen a cuentas creadas solo para pruebas en un sitio de práctica.

## Autor

**Ives Agustín Acosta** · [LinkedIn](https://www.linkedin.com/in/ives-acosta)