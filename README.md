# Fase 3 — Pipeline MLOps para Mantenimiento Predictivo | Grupo Bimbo

* Nombre: Tomás Olivares
* Nombre del curso: Gestión de proyectos de inteligencia artificial
* Nombre del profesor: Luis Ariel Vázquez Piña
* Módulo: 3 - Semana: 12
* Fecha: 29/11/2026

_Prototipo académico de una capa de IA para priorizar señales de riesgo de falla de activos industriales. Continúa el business case de Fase 1: combina condición del activo, historial de mantenimiento y criticidad. La IA se mantiene sólo como recomendador; el técnico conserva la decisión final._

## Arquitectura

Navegador (frontend HTML/JS) → API FastAPI (`POST /predict`) → pipeline Scikit-learn / Random Forest → scoring de riesgo y factores explicativos. El servicio expone `/health`, `/model/metrics` y `/docs`.

## Requisitos y ejecución

- Python 3.11 o Docker Engine.
- 2 GB RAM recomendados para entrenamiento inicial.
- Puerto local 8080 disponible.

Sin Docker:
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python scripts_train.py
uvicorn app.main:app --host 127.0.0.1 --port 8080
```

Docker:
```bash
docker build -t bimbo-maintenance-ai:1.1.0 .
docker run --rm -p 8080:8080 bimbo-maintenance-ai:1.1.0
```

Pruebas:
```bash
pytest -q
```

## Modelo y datos

Variables: temperatura, vibración, presión, consumo energético, horas de operación, órdenes de trabajo en 90 días, días desde último mantenimiento y criticidad (1–5). Las etiquetas se generan mediante una función probabilística sintética; no son fallas históricas reales.

- Random Forest: 250 árboles, max_depth=10, min_samples_leaf=3, seed=42.
- ROC-AUC reportado: 0.8091.
- Matriz de confusión: [[452, 43], [54, 51]].
- Las métricas corresponden a un conjunto sintético y no acreditan desempeño industrial.

## Fase 3 — MLOps/GitOps

Esta rama evoluciona el código original de Fase 2. Se conservan el generador sintético, las ocho features, el modelo, el contrato FastAPI, el frontend y las pruebas.

### Cambios incorporados

- Validaciones de calidad de datos antes del entrenamiento.
- Manifiesto `app/model_manifest.json` con versión, entorno, métricas y SHA-256.
- Endpoint `/ops/metrics` con uptime y contadores de predicción/riesgo.
- Logs JSON de predicción con timestamp UTC, asset ID, versión, riesgo y prioridad.
- CI con GitHub Actions: entrenamiento, pruebas, build Docker y artefacto del manifiesto.
- Workflow de CD para AWS: OIDC, ECR, render de task definition y despliegue ECS.
- Dockerfile con entrenamiento reproducible durante build, healthcheck y usuario no privilegiado.

### Evidencia de CI

La ejecución más reciente verificada al cierre de esta auditoría, **CI #20**, terminó en estado **Success** sobre el HEAD de `main`; completó entrenamiento, 10 pruebas, construcción de la imagen Docker y publicación del artefacto `model-manifest`.

- [Consultar ejecución CI #12](https://github.com/tomasolvs/master-ai-gestion-proyectos-ai-fase-3/actions/runs/46357286776)
- [Consultar workflows](.github/workflows/)

El CD de AWS está preparado a nivel de workflow y documentación, pero **no se ha ejecutado un despliegue en AWS**. No se deben interpretar los archivos de infraestructura como evidencia de recursos cloud activos.

### Documentación y entregables

- [Documento técnico de operación](docs/Documento_Tecnico_Operacion_Fase3.pdf)
- [Pipeline MLOps/GitOps](docs/Pipeline_MLOps_GitOps_Fase3.pdf)
- [Manual de despliegue AWS](docs/Manual_Despliegue_AWS_Fase3.pdf)
- [Guion de entrevista](interview/Guion_Entrevista_Fase3.pdf)
- [Portfolio técnico-estratégico (PPTX)](portfolio/Portfolio_Tecnico_Estrategico_Fase3.pptx)
- [Subtítulos de la simulación de entrevista (SRT)](interview/Simulacion_Entrevista_Fase3_Sin_Voz.srt)
- [Video final de simulación de entrevista (MP4, subtitulado y sin voz)](interview/Entrevista_Fase3_subtitulado.mp4)
- [Subtítulos editables (SRT)](interview/Simulacion_Entrevista_Fase3_Sin_Voz.srt)

El MP4 final está versionado directamente en este repositorio en `interview/Entrevista_Fase3_subtitulado.mp4`.

### Configuración AWS

Configurar `AWS_REGION`, `ECR_REPOSITORY`, `ECS_CLUSTER` y `ECS_SERVICE` como variables del environment `production`; configurar `AWS_DEPLOY_ROLE_ARN` como secret. El despliegue sólo puede ejecutarse después de configurar OIDC/IAM y los recursos AWS requeridos. La task definition de `infra/ecs-task-definition.json` contiene valores de ejemplo que deben reemplazarse.

## Limitaciones y uso responsable

- Uso meramente educativo; no usar para decisiones de seguridad industrial.
- No crear órdenes de trabajo automáticamente.
- Validar con datos históricos representativos, evaluación temporal, calibración, análisis por tipo de activo y aprobación de Operaciones/Seguridad antes de cualquier piloto real.
- Los umbrales explicativos son reglas didácticas.
- El score es experimental; no debe interpretarse como probabilidad operacional calibrada.
- Los contadores de `/ops/metrics` son en memoria por proceso y se reinician al reiniciar la aplicación.
- No hay telemetría ni CMMS real conectado.

## Estructura

```text
app/                 API, esquema, modelo y frontend
tests/               pruebas de contrato y validación
docs/                operación, MLOps/GitOps y despliegue
evidence/            resultados y evidencias de ejecución
infra/               task definition ECS
.github/workflows/   CI y CD preparado para AWS
interview/           guion y subtítulos
portfolio/           presentación ejecutiva
```


## Auditoría final de entrega

Consulta [AUDITORIA_ENTREGA_FASE3.md](AUDITORIA_ENTREGA_FASE3.md) para la matriz de cumplimiento de la rúbrica, evidencias verificadas y limitaciones pendientes. La fuente de código es este repositorio; los documentos y el video final se incluyen en el paquete de entrega descargable.
