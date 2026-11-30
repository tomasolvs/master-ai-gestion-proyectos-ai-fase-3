# Fase 3 — Pipeline MLOps para Mantenimiento Predictivo | Grupo Bimbo

* Nombre: Tomás Olivares
* Nombre del curso: Gestión de proyectos de inteligencia artificial
* Nombre del profesor: Luis Ariel Vázquez Piña
* Módulo: 3 - Semana: 12
* Fecha:  29/11/2026

_Prototipo académico de una capa de IA para priorizar señales de riesgo de falla de activos industriales. Continúa el business case de Fase 1: combina condición del activo, historial de mantenimiento y criticidad. La IA se mantiene sólo como "recomendador"; el técnico conserva la decisión final._

## Arquitectura

Navegador (frontend HTML/JS) → API FastAPI (`POST /predict`) → pipeline Scikit-learn / Random Forest → scoring de riesgo y factores explicativos. El servicio expone `/health`, `/model/metrics` y `/docs`.

## Requisitos

- Python 3.11 o Docker Desktop / Docker Engine.
- 2 GB RAM recomendados para entrenamiento inicial.
- Puerto local 8080 disponible.

## Ejecución local sin Docker

```bash
python -m venv .venv
# macOS/Linux:
source .venv/bin/activate
# Windows PowerShell:
# .venv\Scripts\Activate.ps1
pip install -r requirements.txt
python scripts_train.py
uvicorn app.main:app --host 127.0.0.1 --port 8080
```

Abrir http://127.0.0.1:8080 y http://127.0.0.1:8080/docs.

## Construcción y ejecución Docker

```bash
docker build -t bimbo-maintenance-ai:1.0 .
docker run --rm -p 8080:8080 --name maintenance-ai bimbo-maintenance-ai:1.0
```

Verificar:
```bash
curl http://localhost:8080/health
curl -X POST http://localhost:8080/predict \
  -H "Content-Type: application/json" \
  -d '{"asset_id":"MOTOR-001","temperature_c":92,"vibration_mm_s":8.2,"pressure_bar":6.5,"energy_kw":48,"operating_hours":18000,"work_orders_90d":5,"days_since_maintenance":220,"asset_criticality":5}'
```

## Pruebas

```bash
pytest -q
```

## Variables del modelo

Temperatura, vibración, presión, consumo energético, horas de operación, órdenes de trabajo en 90 días, días desde último mantenimiento y criticidad (1–5). Las etiquetas se generan mediante una función probabilística sintética para demostrar el flujo ML; no son fallas históricas reales.

## Limitaciones y uso responsable
- Uso meramente educativo.
- No usar para decisiones de seguridad industrial.
- No crear órdenes de trabajo automáticamente.
- Validar con datos históricos representativos, evaluación temporal, calibración, análisis por tipo de activo y aprobación de Operaciones/Seguridad antes de cualquier piloto real.
- Los umbrales explicativos son reglas didácticas exclusivamente.
- El score es experimental y no debe interpretarse como probabilidad operacional calibrada o como un dato fiable por si solo.

## Estructura

```text
app/                 API, esquema, modelo y frontend
tests/               pruebas de contrato y validación
docs/                manual cloud e informe de pruebas
Dockerfile           imagen reproducible
requirements.txt     dependencias fijadas
scripts_train.py     entrenamiento explícito
```

## Fase 3 — Evolución MLOps/GitOps (rama `main`)
Esta rama evoluciona el código original de Fase 2; no sustituye el modelo ni la interfaz. Se conservan el generador de 3,000 registros sintéticos, las ocho features, Random Forest (250 árboles, max_depth=10, min_samples_leaf=3, seed=42), el contrato FastAPI, el frontend y las pruebas originales.

### Cambios añadidos
- Validaciones de calidad de datos antes del entrenamiento.
- Manifiesto `app/model_manifest.json` con versión, entorno, métricas y SHA-256.
- Endpoint `/ops/metrics` con uptime y contadores de predicción/riesgo.
- Logs JSON de predicción con timestamp UTC, asset ID, versión, riesgo y prioridad.
- CI GitHub Actions: entrenamiento, pruebas, build Docker y artefacto del manifiesto.
- CD AWS: OIDC, ECR, render de task definition y despliegue ECS.
- Dockerfile con entrenamiento reproducible durante build, healthcheck y usuario no privilegiado.

### Evidencia local de Fase 3
- ROC-AUC reproducido: 0.8091.
- Matriz de confusión: [[452, 43], [54, 51]].
- Pruebas: 10/10 aprobadas.
- Integración API probada localmente con TestClient: `/health`, `/predict`, `/model/metrics`, `/ops/metrics`.
- Los workflows CI/CD ya están versionados en `.github/workflows/`; su presencia no equivale a una ejecución exitosa. Verificar el resultado en GitHub Actions.
- Los contadores de `/ops/metrics` son en memoria por proceso y se reinician al reiniciar la aplicación.
- La salida de predicción sigue siendo recomendación experimental y requiere revisión humana.

### Reproducción
```bash
pip install -r requirements.txt
python scripts_train.py
pytest -q
uvicorn app.main:app --host 127.0.0.1 --port 8080
```
Docker:
```bash
docker build -t bimbo-maintenance-ai:1.1.0 .
docker run --rm -p 8080:8080 bimbo-maintenance-ai:1.1.0
```

### Configuración de GitHub Actions para AWS
Configurar `AWS_REGION`, `ECR_REPOSITORY`, `ECS_CLUSTER` y `ECS_SERVICE` como variables del environment `production`; configurar `AWS_DEPLOY_ROLE_ARN` como secret. El despliegue sólo puede ejecutarse después de configurar OIDC/IAM y los recursos AWS requeridos. Configurar trust OIDC en IAM, task execution role, VPC/subnets, security groups, log group, listener HTTPS y aprobación del environment `production`. La task definition de `infra/ecs-task-definition.json` contiene valores de ejemplo que deben reemplazarse.

### Limitaciones
No se ha acreditado un despliegue en AWS. Los contadores operacionales son locales al proceso y no persistentes. Datos y etiquetas sintéticos; no hay telemetría ni CMMS real. Las métricas no acreditan desempeño industrial. No conectar a OT/IT productivo ni automatizar órdenes de trabajo sin validación, aprobación y controles de seguridad.