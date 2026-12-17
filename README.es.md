# Veracode Scripts

[English](README.md) | **Español**

> **Herramientas de la comunidad.** No son productos oficiales de Veracode y no están cubiertas por el soporte técnico de Veracode. Cada herramienta vive en su propio repositorio, con su README, sus issues y sus releases. Úsalas bajo tu propio criterio.

Esta página reúne scripts, plantillas de CI y complementos de GitHub Actions para desplegar el escaneo de Veracode en GitHub, GitLab, Bitbucket y Jenkins. También sirven para exportar hallazgos y generar informes, crear SBOM y VEX, y administrar un tenant de Veracode. Busca tu objetivo abajo, comprueba qué necesita la herramienta y sigue el enlace.

## Contenido

- [Empieza aquí](#empieza-aquí)
- [Herramientas por plataforma](#herramientas-por-plataforma)
- [Antes de empezar](#antes-de-empezar)
- [Catálogo](#catálogo)
- [Requisitos](#requisitos)
- [Cómo encajan las herramientas](#cómo-encajan-las-herramientas)
- [Limitaciones](#limitaciones)
- [Soporte](#soporte)

## Empieza aquí

| Quiero... | Empieza con |
|---|---|
| Desplegar el escaneo de Veracode en todos los repositorios de muchas organizaciones de GitHub | [Guía de despliegue de la GitHub Workflow Integration](docs/es/github-workflow-integration.md) |
| Copiar un pipeline listo para mi plataforma de CI | [pipeline-examples](https://github.com/ancient-cthulhu/pipeline-examples) |
| Fallar las PR solo por hallazgos nuevos o por encima de una severidad | [Gestión de baselines](https://github.com/ancient-cthulhu/Veracode-baseline-and-mitigation-management-for-pipeline-scans), [PR-Break-on-Severity](https://github.com/ancient-cthulhu/Workflow-App-PR-Break-on-Severity) |
| Mostrar los hallazgos a los desarrolladores dentro de sus PR | [PDF-Report-Helper](https://github.com/ancient-cthulhu/Workflow-App-PDF-Report-Helper) (GitHub), [Bitbucket-Code-Insights](https://github.com/ancient-cthulhu/Veracode-Bitbucket-Code-Insights) (Bitbucket) |
| Llevar todos los hallazgos a una hoja de cálculo | [Veracode-All-Findings-Extract](https://github.com/ancient-cthulhu/Veracode-All-Findings-Extract) |
| Descargar informes PDF de Veracode de muchas aplicaciones, o adjuntar uno a cada release | [Veracode-PDF-Report-Fetcher](https://github.com/ancient-cthulhu/Veracode-PDF-Report-Fetcher) |
| Saber por qué los escaneos están incompletos o mal empaquetados | [bulk-scan-health-py](https://github.com/ancient-cthulhu/bulk-scan-health-py) |
| Publicar un SBOM y un VEX para una release | [De SBOM a VEX](#cómo-encajan-las-herramientas) |
| Ordenar los proyectos de SCA por agente (vinculación, rama por defecto) | [SCA-Project-Auto-Linker](https://github.com/ancient-cthulhu/Veracode-SCA-Project-Auto-Linker), [SCA-AB-project-default-branch](https://github.com/ancient-cthulhu/Veracode-SCA-AB-project-default-branch) |
| Gestionar usuarios y equipos en bloque, o generar evidencias para una auditoría | [Veracode-Admin-Manager](https://github.com/ancient-cthulhu/Veracode-Admin-Manager), [veracode-tenant-audit](https://github.com/ancient-cthulhu/veracode-tenant-audit) |

## Herramientas por plataforma

| Plataforma | Herramientas |
|---|---|
| **GitHub** | [Bulk-Enterprise-Integration](https://github.com/ancient-cthulhu/Workflow-App-Bulk-Enterprise-Integration), [per-Lang-Override](https://github.com/ancient-cthulhu/Workflow-App-per-Lang-Override), [Bulk-Scan-Trigger](https://github.com/ancient-cthulhu/Workflow-App-Bulk-Scan-Trigger), [Upstream-Sync](https://github.com/ancient-cthulhu/Workflow-App-Upstream-Sync), [PR-Break-on-Severity](https://github.com/ancient-cthulhu/Workflow-App-PR-Break-on-Severity), [PDF-Report-Helper](https://github.com/ancient-cthulhu/Workflow-App-PDF-Report-Helper), [Gestión de baselines](https://github.com/ancient-cthulhu/Veracode-baseline-and-mitigation-management-for-pipeline-scans), [IaC-Mitigation-Tracker](https://github.com/ancient-cthulhu/Veracode-IaC-Mitigation-Tracker) |
| **GitLab** | [GitLab-Workflow-App-Bulk-Scan-Trigger](https://github.com/ancient-cthulhu/GitLab-Workflow-App-Bulk-Scan-Trigger), [veracode-gitlab-scan-link](https://github.com/ancient-cthulhu/veracode-gitlab-scan-link) |
| **Bitbucket** | [Veracode-Bitbucket-Code-Insights](https://github.com/ancient-cthulhu/Veracode-Bitbucket-Code-Insights) |
| **Jenkins** | [Veracode-Jenkins-Bulk-Integration](https://github.com/ancient-cthulhu/Veracode-Jenkins-Bulk-Integration), [Bitbucket-Code-Insights](https://github.com/ancient-cthulhu/Veracode-Bitbucket-Code-Insights) |
| **Cualquier CI** (incluidos Azure DevOps y AWS CodeBuild) | [pipeline-examples](https://github.com/ancient-cthulhu/pipeline-examples), [SBOM-Trim](https://github.com/ancient-cthulhu/Veracode-SBOM-Trim), [VEX-Generator](https://github.com/ancient-cthulhu/Veracode-VEX-Generator), [SCA-Risk-Update-Advisor-Report](https://github.com/ancient-cthulhu/Veracode-SCA-Risk-Update-Advisor-Report) (salida SARIF, gate de CI) |
| **Solo la plataforma Veracode** (desde cualquier máquina) | Todo lo de [Informes de hallazgos](#informes-de-hallazgos), [SCA, SBOM y VEX](#sca-sbom-y-vex) y [Administración y auditoría](#administración-y-auditoría) |

## Antes de empezar

1. **Instala Python 3.9 o posterior** (algunas herramientas necesitan 3.10 o 3.11, consulta [Requisitos](#requisitos)). Crea un entorno virtual por herramienta: `python -m venv .venv` y después `pip install -r requirements.txt` en el repositorio de la herramienta.
2. **Crea credenciales HMAC de la API de Veracode** y defínelas como `VERACODE_API_ID` / `VERACODE_API_KEY`, o guárdalas en `~/.veracode/credentials`. Muchas herramientas también aceptan `VERACODE_API_KEY_ID` / `VERACODE_API_KEY_SECRET`; cada README indica los nombres que lee. Ninguna herramienta acepta credenciales como argumentos de línea de comandos.
3. **Elige el tipo de cuenta correcto.** La mayoría de las herramientas de informes funcionan con una cuenta de servicio de API. Las APIs de SCA por agente y la configuración de la Workflow Integration necesitan una cuenta de **usuario humano** (consulta [Requisitos](#requisitos)).
4. **Comprueba tu región.** La mayoría de las herramientas detectan US o EU a partir del API ID. Workflow-App-Bulk-Enterprise-Integration y bulk-scan-health-py no admiten FedRAMP; en las demás se configura a mano.
5. **Haz primero una ejecución en seco.** Todas las herramientas que modifican GitHub, GitLab o Veracode tienen un modo de prueba (dry run) o de vista previa, y la mayoría deja un registro CSV o JSON de lo que cambió.

## Catálogo

**Tipo:** *CLI* es un script que ejecutas, *Overlay* son archivos que copias en un repositorio existente, *Workflow*, *Component* y *Library* son piezas de CI reutilizables, y *Template* es un repositorio que creas a partir de una plantilla.
**Modifica** indica dónde escribe la herramienta. Las de *solo lectura* solo leen de las APIs de Veracode y escriben archivos locales.

### Incorporación a escala

Las cuatro primeras herramientas configuran y mantienen la [Veracode GitHub Workflow Integration](https://docs.veracode.com/r/GitHub_Workflow_Integration_for_Repo_Scanning) (un repositorio `veracode` por organización más la Veracode Workflow App). Ejecútalas en orden: [guía de despliegue](docs/es/github-workflow-integration.md).

| Herramienta | Qué hace | Tipo | Modifica |
|---|---|---|---|
| [Workflow-App-Bulk-Enterprise-Integration](https://github.com/ancient-cthulhu/Workflow-App-Bulk-Enterprise-Integration) | En cada organización crea el repositorio `veracode`, los equipos de Veracode, el workspace y el agente de SCA y los secrets de la organización, y después vincula los equipos a los workspaces. Idempotente y reanudable. | CLI | GitHub, Veracode |
| [Workflow-App-per-Lang-Override](https://github.com/ancient-cthulhu/Workflow-App-per-Lang-Override) | Detecta los lenguajes, manifiestos y archivos IaC de cada repositorio y abre una PR con un `veracode.yml` mínimo que desactiva los escaneos que no aplican. | CLI | GitHub (PR) |
| [Workflow-App-Bulk-Scan-Trigger](https://github.com/ancient-cthulhu/Workflow-App-Bulk-Scan-Trigger) | Abre una issue de disparo en cada repositorio para que la Workflow App inicie un escaneo. Con ritmo controlado, sin duplicados, y puede saltarse los repositorios escaneados hace poco. | CLI | GitHub (issues) |
| [Workflow-App-Upstream-Sync](https://github.com/ancient-cthulhu/Workflow-App-Upstream-Sync) | Abre una PR por organización que actualiza el repositorio `veracode` a la última versión de [veracode/github-actions-integration](https://github.com/veracode/github-actions-integration). Los archivos que modificaste conservan tus cambios, y avisa de secrets que faltan y de acciones bloqueadas. | CLI | GitHub (PR) |
| [GitLab-Workflow-App-Bulk-Scan-Trigger](https://github.com/ancient-cthulhu/GitLab-Workflow-App-Bulk-Scan-Trigger) | Abre o cierra issues de disparo en grupos y subgrupos de GitLab para la Veracode GitLab Workflow Integration. | CLI | GitLab (issues) |
| [Veracode-Jenkins-Bulk-Integration](https://github.com/ancient-cthulhu/Veracode-Jenkins-Bulk-Integration) | Ejecuta SCA e IaC/Secrets en las PR y en la rama por defecto, y SAST en la rama por defecto, en un pipeline junto al build de cada equipo. Añade un `Jenkinsfile` de 2 líneas a cada repositorio mediante una PR. | Library | Jenkins, GitHub (PR) |

### Escaneos en pipelines de CI

| Herramienta | Qué hace | Tipo | Modifica |
|---|---|---|---|
| [pipeline-examples](https://github.com/ancient-cthulhu/pipeline-examples) | Pipelines de referencia para GitHub Actions, GitLab, Bitbucket, Azure DevOps, AWS CodeBuild y Jenkins. Todos siguen la misma estrategia: Pipeline Scan en ramas y PR, Policy Scan en la rama por defecto, SCA e IaC en cada ejecución. En inglés y en español. | Template | Nada |
| [veracode-gitlab-scan-link](https://github.com/ancient-cthulhu/veracode-gitlab-scan-link) | Muestra el enlace de la plataforma Veracode del build de Upload and Scan que el pipeline acaba de enviar. Solo para escaneos de política y de sandbox. | Component | Solo lectura |

### Feedback en PR y gates de build

| Herramienta | Qué hace | Tipo | Modifica |
|---|---|---|---|
| [Veracode-baseline-and-mitigation-management-for-pipeline-scans](https://github.com/ancient-cthulhu/Veracode-baseline-and-mitigation-management-for-pipeline-scans) | La rama por defecto es la baseline de Pipeline Scan, y las demás ramas y PR solo fallan por hallazgos nuevos. Las baselines se guardan en un repositorio en el que solo escribe CI. | Workflow | Repositorio de baselines |
| [Workflow-App-PR-Break-on-Severity](https://github.com/ancient-cthulhu/Workflow-App-PR-Break-on-Severity) | Hace fallar los jobs de SCA por agente e IaC/Secrets a partir de `break_build_severity_threshold` en `veracode.yml`, y añade una tabla de severidades al resumen del job. | Overlay | Nada |
| [Workflow-App-PDF-Report-Helper](https://github.com/ancient-cthulhu/Workflow-App-PDF-Report-Helper) | Publica un comentario en la PR con un PDF: un resumen ejecutivo y después cada hallazgo de SAST, SCA e IaC/Secrets con su ubicación y cómo corregirlo. Nunca hace fallar un build. | Overlay | GitHub (comentario en PR) |
| [Veracode-Bitbucket-Code-Insights](https://github.com/ancient-cthulhu/Veracode-Bitbucket-Code-Insights) | Muestra los hallazgos de SAST y SCA que incumplen la política como anotaciones de Code Insights en las líneas de las PR y en los commits de Bitbucket. Cloud o Data Center. | CLI | Bitbucket (anotaciones) |

### Informes de hallazgos

| Herramienta | Qué hace | Tipo | Modifica |
|---|---|---|---|
| [Veracode-All-Findings-Extract](https://github.com/ancient-cthulhu/Veracode-All-Findings-Extract) | Exporta los hallazgos de SAST, DAST, SCA, pruebas manuales e IaC a un único CSV, con un ID estable por hallazgo. Cada ejecución se marca `COMPLETE` o `INCOMPLETE` y va acompañada de un CSV de conciliación. | CLI | Solo lectura |
| [Veracode-Reporting-API-Portfolio-Report](https://github.com/ancient-cthulhu/Veracode-Reporting-API-Portfolio-Report) | Un resumen del portafolio y varios CSV a partir de un informe de hallazgos y otro de escaneos de la Reporting API. | CLI | Solo lectura |
| [Veracode-PDF-Report-Fetcher](https://github.com/ancient-cthulhu/Veracode-PDF-Report-Fetcher) | Descarga los informes Custom PDF de Veracode de las aplicaciones elegidas por nombre, colección, patrón, equipo, unidad de negocio o etiqueta, con presets de secciones. Menús interactivos o flags para CI, y workflows de GitHub Actions para un paquete mensual y un informe por release. | CLI | Solo lectura |
| [Veracode-Simple-Scan-Compare](https://github.com/ancient-cthulhu/Veracode-Simple-Scan-Compare) | Una fila por aplicación: hallazgos Critical/High de SAST y SCA en sus dos últimos escaneos de política, la diferencia y la tendencia. | CLI | Solo lectura |
| [bulk-scan-health-py](https://github.com/ancient-cthulhu/bulk-scan-health-py) | Versión en Python de `scan_health` de Veracode con sus 31 comprobaciones, para un tenant, una aplicación o un escaneo. Encuentra y prioriza problemas de empaquetado y configuración. Salida en HTML, Excel, CSV, JSON o Markdown. | CLI | Solo lectura |

### Container, IaC y Secrets

| Herramienta | Qué hace | Tipo | Modifica |
|---|---|---|---|
| [Veracode-IaC-Extract](https://github.com/ancient-cthulhu/Veracode-IaC-Extract) | Exporta los hallazgos de imágenes de contenedor, IaC y secretos a CSV, JSON, JSONL o Excel, con filtros por asset, tipo, política y fecha para entregar a cada equipo solo lo suyo. | CLI | Solo lectura |
| [Veracode-IaC-Mitigation-Tracker](https://github.com/ancient-cthulhu/Veracode-IaC-Mitigation-Tracker) | Una Action diaria clasifica los hallazgos como New, Open, Reopened o Fixed, publica páginas por equipo y gestiona mitigaciones aprobadas mediante PR. | Template | Su propio repositorio |

### SCA, SBOM y VEX

| Herramienta | Qué hace | Tipo | Modifica |
|---|---|---|---|
| [Veracode-Platform-SBOM-Fetcher](https://github.com/ancient-cthulhu/Veracode-Platform-SBOM-Fetcher) | Genera SBOM CycloneDX o SPDX de una aplicación, una colección o proyectos de un workspace de SCA. | CLI | Solo lectura |
| [Veracode-SBOM-Trim](https://github.com/ancient-cthulhu/Veracode-SBOM-Trim) | Elimina de un SBOM CycloneDX de Veracode los componentes propios, los archivos sin identificar y las rutas de build, corrige todas las referencias y valida el esquema. | CLI | Sin conexión |
| [Veracode-VEX-Generator](https://github.com/ancient-cthulhu/Veracode-VEX-Generator) | Convierte un SBOM y los hallazgos de SCA en CycloneDX VEX u OpenVEX. Las mitigaciones aprobadas en Veracode pasan a ser declaraciones `not_affected`. | CLI | Sin conexión |
| [Veracode-SCA-Project-Auto-Linker](https://github.com/ancient-cthulhu/Veracode-SCA-Project-Auto-Linker) | Vincula en bloque los proyectos de SCA por agente a los perfiles de aplicación por nombre o URL de git. Los que no encuentran pareja van a un CSV para revisarlos a mano. | CLI | Veracode |
| [Veracode-SCA-AB-project-default-branch](https://github.com/ancient-cthulhu/Veracode-SCA-AB-project-default-branch) | Fija la rama por defecto de muchos proyectos de SCA por agente a la vez, o los devuelve a Use Last Scanned. | CLI | Veracode |
| [Veracode-SCA-Risk-Update-Advisor-Report](https://github.com/ancient-cthulhu/Veracode-SCA-Risk-Update-Advisor-Report) | Issues de SCA por agente de todo el tenant, ordenadas por riesgo según su explotabilidad, con las correcciones de Update Advisor y un resumen ejecutivo por librería. Salida en CSV, JSON, SARIF o Markdown, y puede actuar como gate de CI. | CLI | Solo lectura |

### Administración y auditoría

| Herramienta | Qué hace | Tipo | Modifica |
|---|---|---|---|
| [Veracode-Admin-Manager](https://github.com/ancient-cthulhu/Veracode-Admin-Manager) | Gestiona en bloque equipos, usuarios, roles, pertenencia a equipos y unidades de negocio, de forma interactiva o desde archivos. Cada cambio queda registrado en un CSV. | CLI | Veracode |
| [veracode-tenant-audit](https://github.com/ancient-cthulhu/veracode-tenant-audit) | Audita identidad, RBAC, segregación por equipos, cuentas inactivas o privilegiadas y restricciones de SSO/IP, con detección opcional de cambios de identidad. Genera evidencias CSV y un informe HTML. | CLI | Solo lectura |
| [vrm-toolbox](https://github.com/ancient-cthulhu/vrm-toolbox) | Crea una aplicación de Veracode Risk Manager por cada asset de perfil de aplicación de Veracode y los vincula 1 a 1. | CLI | Veracode Risk Manager |

## Requisitos

| Herramienta | Python | Cuenta de Veracode | Otros accesos |
|---|---|---|---|
| Workflow-App-Bulk-Enterprise-Integration | 3.9+ | Administrator **humano**, más una cuenta de servicio de API para los secrets de la organización | PAT clásico de GitHub de un owner de la organización, git 2.31+ |
| Workflow-App-per-Lang-Override | 3.9+ | Ninguna | Token de GitHub o `gh auth login` |
| Workflow-App-Bulk-Scan-Trigger | 3.9+ | Solo para `--veracode-skip-existing` | CLI `gh` v2+, un PAT (no el `GITHUB_TOKEN` de Actions) |
| Workflow-App-Upstream-Sync | 3.10+ | Ninguna | PAT fine-grained: Contents, Pull requests y Workflows de lectura y escritura; git |
| GitLab-Workflow-App-Bulk-Scan-Trigger | 3.9+ | Solo para comprobar perfiles | Token de GitLab con rol Reporter (Maintainer para habilitar Issues) |
| Veracode-Jenkins-Bulk-Integration | n/a | Credenciales de API, token de agente de SCA | Jenkins con agentes Docker, PAT de GitHub con `repo` y `read:org` |
| pipeline-examples | n/a | Credenciales de API, token de agente de SCA | Java 8+ en el runner |
| veracode-gitlab-scan-link | 3.10+ (imagen del runner) | Results API | GitLab 17.0+ (16.11+ con `include: project`) |
| Veracode-baseline-and-mitigation-management-for-pipeline-scans | n/a | Credenciales de API | Repositorio de baselines y un token fine-grained con escritura en él |
| Workflow-App-PR-Break-on-Severity | 3.8+ (runner) | Los secrets existentes de la integración | Ninguno |
| Workflow-App-PDF-Report-Helper | La del runner | Ninguna | Ninguno (usa el token de la integración) |
| Veracode-Bitbucket-Code-Insights | 3.10+ | Results API (+ Upload and Scan API para el paso de escaneo) | Token de Bitbucket |
| Veracode-All-Findings-Extract | 3.9+ | Results API, o Reviewer / Security Lead | Ninguno |
| Veracode-Reporting-API-Portfolio-Report | 3.10+ | Rol Reporting API, con la Reporting API habilitada por el soporte de Veracode | Ninguno |
| Veracode-PDF-Report-Fetcher | 3.9+ | Results API, o Executive / Reviewer / Security Lead | Ninguno (no disponible en la región US Federal) |
| Veracode-Simple-Scan-Compare | 3.9+ | Results API, o Reviewer / Security Lead | Ninguno |
| bulk-scan-health-py | 3.11+ | Reviewer / Security Lead (Results API para cuentas de servicio) | Ninguno |
| Veracode-IaC-Extract | 3.9+ | Reviewer con acceso a Container/IaC | Ninguno |
| Veracode-IaC-Mitigation-Tracker | La del runner | Cuenta de servicio de API con acceso a Container/IaC | Repositorio privado de GitHub con Actions |
| Veracode-Platform-SBOM-Fetcher | 3.8+ | Credenciales de API | Un escaneo de los últimos 13 meses |
| Veracode-SBOM-Trim | 3.9+ | Ninguna (sin conexión) | Ninguno |
| Veracode-VEX-Generator | 3.9+ | Ninguna (sin conexión) | Exportaciones del SBOM y de los hallazgos |
| Veracode-SCA-Project-Auto-Linker | 3.9+ | Security Lead, Workspace Administrator o Workspace Editor **humano** | Ninguno |
| Veracode-SCA-AB-project-default-branch | 3.9+ | Security Lead, Workspace Administrator o Workspace Editor **humano** | Ninguno |
| Veracode-SCA-Risk-Update-Advisor-Report | 3.10+ | Usuario **humano** con acceso a los workspaces | Ninguno |
| Veracode-Admin-Manager | 3.9+ | Administrator o Admin API | Ninguno |
| veracode-tenant-audit | 3.9+ | Admin API | Ninguno |
| vrm-toolbox | 3.6+ | Acceso a Veracode Risk Manager | Ninguno |

## Cómo encajan las herramientas

**Ciclo de vida de la GitHub Workflow Integration.** Los comandos de cada paso están en la [guía de despliegue](docs/es/github-workflow-integration.md).

```mermaid
flowchart LR
  A[Bulk-Enterprise-Integration<br/>configura cada organización] --> B[Instala la<br/>Workflow App]
  B --> C[per-Lang-Override<br/>omite los escaneos que no aplican]
  C --> D[Bulk-Scan-Trigger<br/>primeros escaneos]
  D --> E[Upstream-Sync<br/>en cada release de Veracode]
  E --> E
  B -.-> F[Complementos: PR-Break-on-Severity,<br/>PDF-Report-Helper]
```

**De SBOM a VEX.** Las declaraciones VEX de los componentes eliminados por el recorte desaparecen.

```mermaid
flowchart LR
  A[SBOM-Fetcher<br/>o SBOM REST API] --> B[SBOM-Trim] --> C[VEX-Generator]
  D[Exportación de la Findings API<br/>con mitigaciones] --> C
```

- **Hallazgos de IaC:** IaC-Extract sirve para exportaciones puntuales. IaC-Mitigation-Tracker sigue los hallazgos en el tiempo y gestiona mitigaciones.
- **Exportaciones de hallazgos:** All-Findings-Extract es la exportación completa por hallazgo. El Portfolio Report es más rápido, pero solo ve los hallazgos actualizados en los últimos seis meses.
- **Informes PDF:** PDF-Report-Fetcher descarga el Custom PDF de Veracode del último escaneo de política publicado de cada aplicación. PDF-Report-Helper genera su propio PDF a partir de los resultados de CI de una pull request.

## Limitaciones

- Son herramientas de la comunidad, versionadas y mantenidas por separado. Fija un commit o una release antes de usarlas en producción.
- Veracode-SCA-AB-project-default-branch llama a los mismos endpoints internos que la página de Settings de la plataforma. Veracode no ofrece una API pública para este ajuste, así que puede dejar de funcionar sin aviso.
- La Reporting API solo devuelve objetos actualizados en los últimos seis meses, así que los recuentos de backlog del Portfolio Report son un mínimo, no un total.
- La Veracode Workflow App se instala a mano en cada organización de GitHub. Ninguna API puede instalarla.
- La SBOM API necesita un escaneo de los últimos 13 meses. Las aplicaciones más antiguas no devuelven SBOM.
- La Custom PDF API informa sobre el último escaneo de política publicado de cada aplicación (sin sandboxes) y no está disponible en la región US Federal.

## Soporte

Abre una issue en el repositorio de la herramienta. El soporte técnico de Veracode no cubre estas herramientas. Para preguntas sobre los productos de Veracode, usa tu canal de soporte habitual de Veracode.
