# Despliegue de la Veracode GitHub Workflow Integration

[English](../github-workflow-integration.md) | **Español**

> **Herramientas de la comunidad.** No son productos oficiales de Veracode y no están cubiertas por el soporte técnico de Veracode.

La [Veracode GitHub Workflow Integration](https://docs.veracode.com/r/GitHub_Workflow_Integration_for_Repo_Scanning) escanea los repositorios de forma centralizada desde un repositorio `veracode` por organización de GitHub, que ejecuta los workflows de [veracode/github-actions-integration](https://github.com/veracode/github-actions-integration). La Veracode Workflow App lanza esos workflows en los push, en las PR y con las issues de disparo. Los repositorios de aplicación no necesitan ningún archivo de workflow.

Las herramientas de abajo cubren cada etapa a escala. Todas tienen un modo de prueba (dry run): ejecútalo primero y haz un piloto en una organización antes de seguir con las demás.

| Etapa | Herramienta | Cuándo |
|---|---|---|
| 1. Configurar cada organización | [Workflow-App-Bulk-Enterprise-Integration](https://github.com/ancient-cthulhu/Workflow-App-Bulk-Enterprise-Integration) | Una vez por organización, y de nuevo para las organizaciones nuevas |
| 2. Instalar la Workflow App | Interfaz de GitHub | Una vez por organización |
| 3. Omitir los escaneos que no aplican | [Workflow-App-per-Lang-Override](https://github.com/ancient-cthulhu/Workflow-App-per-Lang-Override) | Antes del primer escaneo, y después de forma periódica |
| 4. Lanzar los primeros escaneos | [Workflow-App-Bulk-Scan-Trigger](https://github.com/ancient-cthulhu/Workflow-App-Bulk-Scan-Trigger) | Una vez, y después para los repositorios desactualizados |
| 5. Complementos opcionales | [PR-Break-on-Severity](https://github.com/ancient-cthulhu/Workflow-App-PR-Break-on-Severity), [PDF-Report-Helper](https://github.com/ancient-cthulhu/Workflow-App-PDF-Report-Helper) | Una vez, copiados en el repositorio `veracode` |
| 6. Mantenerse al día | [Workflow-App-Upstream-Sync](https://github.com/ancient-cthulhu/Workflow-App-Upstream-Sync) | Después de cada release de Veracode |

## Cuentas que necesitas

| Cuenta | La usa | Notas |
|---|---|---|
| PAT clásico de GitHub de un owner de la organización | Etapa 1 | La lista completa de scopes está en el README de Bulk-Enterprise-Integration. |
| PAT de GitHub (dedicado) | Etapas 3 y 4 | No reutilices el token de la Workflow App. Un `GITHUB_TOKEN` de Actions no puede lanzar los workflows. |
| PAT fine-grained de GitHub | Etapa 6 | Contents, Pull requests y Workflows de lectura y escritura en los repositorios `veracode`. |
| Administrator **humano** de Veracode | Etapa 1 | Crea equipos, workspaces y agentes de SCA. Nunca se guarda en GitHub. |
| Cuenta de servicio de API de Veracode | Etapa 1 → secrets de la organización | Se guarda en los secrets `VERACODE_API_ID` / `VERACODE_API_KEY` de la organización, que usan los escaneos. |

En organizaciones con SAML SSO, autoriza cada token en cada organización.

## 1. Configurar cada organización

```bash
git clone https://github.com/ancient-cthulhu/Workflow-App-Bulk-Enterprise-Integration
cd Workflow-App-Bulk-Enterprise-Integration
pip install requests PyYAML veracode-api-signing pynacl

# Solo lectura. Genera out/orgs.txt, out/teams_map.csv y los informes
export GITHUB_TOKEN="..."
python script.py --enterprise YOUR-ENTERPRISE

# Si los equipos de Veracode no se llaman como las organizaciones, edita antes out/teams_map.csv
export VERACODE_API_ID="..." VERACODE_API_KEY="..."         # Administrator humano
export VERACODE_SA_API_ID="..." VERACODE_SA_API_KEY="..."   # cuenta de servicio
python script.py --apply --enterprise YOUR-ENTERPRISE \
  --import-repo --set-teams-file out/teams_map.csv \
  --create-teams --set-secrets --link-teams-to-workspaces
```

Para elegir organizaciones concretas, usa `--orgs-file orgs.txt` en lugar de `--enterprise`. Si una ejecución se interrumpe, repite el mismo comando con `--continue`.

## 2. Instalar la Workflow App

Instala `veracode-workflow-app` en cada organización con los enlaces de `out/manual_install_links.csv`. GitHub no ofrece una API para instalar apps de terceros. Al repetir la ejecución de prueba del paso 1, verás qué organizaciones aún no tienen la app o tienen una política de Actions que bloquea las acciones necesarias.

## 3. Omitir los escaneos que no aplican

```bash
git clone https://github.com/ancient-cthulhu/Workflow-App-per-Lang-Override
cd Workflow-App-per-Lang-Override

# Solo lectura. Muestra qué repositorios recibirían un override y por qué
python script.py --org my-org --dry-run --report audit.json

# Abre una PR en cada repositorio que necesita un override
python script.py --org my-org --report run1.json
```

Los repositorios en los que aplican todos los escaneos no reciben ningún archivo. La herramienta actualiza o elimina sus propios overrides cuando cambian los repositorios, y no toca los `veracode.yml` escritos a mano salvo que uses `--force`.

## 4. Lanzar los primeros escaneos

```bash
git clone https://github.com/ancient-cthulhu/Workflow-App-Bulk-Scan-Trigger
cd Workflow-App-Bulk-Scan-Trigger
gh auth login

# Solo lectura
python script.py --dry-run --stale-days 30 --veracode-skip-existing my-org

# Piloto en una parte de los repositorios para confirmar que los escaneos terminan
python script.py --repo-wildcard "api-*" --create-interval 30 --max-inflight 10 my-org

# Todo, a un ritmo que puedan seguir los runners y la cola de Veracode
python script.py --org-file orgs.txt --stale-days 30 --veracode-skip-existing \
  --workers 5 --create-interval 25 --max-inflight 15 --batch-size 50 --batch-pause 1200
```

Las issues de disparo solo funcionan si `veracode.yml` tiene `issues.trigger: true` y el texto de la issue coincide con el comando configurado. Elimina las issues sobrantes con `--delete`.

## 5. Complementos opcionales

Cópialos en el repositorio `veracode` de cada organización. Los repositorios de aplicación no cambian.

- **[PR-Break-on-Severity](https://github.com/ancient-cthulhu/Workflow-App-PR-Break-on-Severity):** define `break_build_severity_threshold` en `veracode.yml`. Los jobs de SCA por agente e IaC/Secrets fallarán a partir de esa severidad.
- **[PDF-Report-Helper](https://github.com/ancient-cthulhu/Workflow-App-PDF-Report-Helper):** añade un job de informe por cada workflow de escaneo, que publica un PDF con los hallazgos como comentario en la PR. Nunca hace fallar un build.

Upstream-Sync (paso 6) conserva los dos complementos en las actualizaciones, porque nunca reemplaza los archivos que modificaste.

## 6. Mantenerse al día con las releases de Veracode

```bash
git clone https://github.com/ancient-cthulhu/Workflow-App-Upstream-Sync
cd Workflow-App-Upstream-Sync

# Solo lectura. Lee upstream-report/report.md
python veracode_upstream_sync.py --orgs my-org

# Una PR en una organización. Haz merge y lanza un escaneo
python veracode_upstream_sync.py --orgs my-org --apply

# Despliega en todas el commit de upstream que probaste
python veracode_upstream_sync.py --orgs-file orgs.txt --ref <tested sha> --apply
```

Cada PR indica si es *seguro hacer merge* o si hay que *corregir antes del merge*. `--revert --apply` deshace la última actualización en una organización.

## ¿No usas la Workflow Integration?

- Para añadir los escaneos al workflow de GitHub Actions de cada repositorio, usa [Veracode-Pipeline-Inject](https://github.com/ancient-cthulhu/Veracode-Pipeline-Inject).
- En GitLab, usa [GitLab-Workflow-App-Bulk-Scan-Trigger](https://github.com/ancient-cthulhu/GitLab-Workflow-App-Bulk-Scan-Trigger) con la Veracode GitLab Workflow Integration.
- En Jenkins, usa [Veracode-Jenkins-Bulk-Integration](https://github.com/ancient-cthulhu/Veracode-Jenkins-Bulk-Integration).
