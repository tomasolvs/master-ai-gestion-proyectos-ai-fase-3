# Fase 3 — Operación y despliegue

## Arquitectura
Frontend original HTML/CSS/JS → FastAPI → validación Pydantic → pipeline Scikit-learn (imputación mediana + Random Forest original) → scoring y recomendación al técnico.

## MLOps
El entrenamiento conserva la función `make_synthetic_data()` y los hiperparámetros de Fase 2. Se agregaron gates de calidad de esquema, nulos, rango de criticidad y presencia de ambas clases. El manifiesto guarda versión, features, semilla, versiones de Python/Scikit-learn, métricas y SHA-256.

## Integración continua
`.github/workflows/ci.yml` se activa en push/PR de `main`. Instala dependencias, entrena, ejecuta pytest, construye Docker y publica el manifiesto como artefacto.

## Despliegue continuo
El workflow está versionado, pero no se afirma que exista un despliegue exitoso. Requiere configurar OIDC/IAM, environment `production`, variables `AWS_REGION`, `ECR_REPOSITORY`, `ECS_CLUSTER`, `ECS_SERVICE` y secret `AWS_DEPLOY_ROLE_ARN`.

`.github/workflows/deploy-aws.yml` se activa con tags v*. Usa OIDC para asumir rol AWS, publica en ECR, renderiza task definition y espera estabilidad de ECS. Requiere configuración de cuenta, red, roles, secretos y aprobación del environment production.

## Monitoreo y auditoría
`/health` informa disponibilidad y versión. `/ops/metrics` expone uptime, volumen de predicciones y distribución de riesgo. Logs JSON incluyen timestamp UTC, asset_id, model_version, riesgo y prioridad. Los contadores son locales al proceso y se reinician al reiniciar la aplicación; no agregan réplicas. En producción deben agregarse métricas persistentes, CloudWatch dashboards/alarms, latencia p95, tasa 5xx, drift y evaluación con etiquetas confirmadas.

## Métricas reproducidas
ROC-AUC 0.8091; matriz de confusión [[452,43],[54,51]]. Son resultados sobre datos sintéticos, no validación industrial.

## Pruebas
10 pruebas automatizadas aprobadas en GitHub Actions (ejecución CI #12): health, contrato de predicción, lectura extrema válida, criticidad inválida, vibración negativa, campo extra, disclosure sintético, endpoint de operación, calidad del dataset y manifiesto del modelo.

## Contenerización
Dockerfile ejecuta entrenamiento durante el build, usa usuario no privilegiado y healthcheck. La evidencia Docker de Fase 2 está preservada. El build Docker de Fase 3 se ejecutó correctamente en GitHub Actions (CI #12). La evidencia Docker de Fase 2 se conserva por separado y no se presenta como evidencia de Fase 3.

## Rollback
Mantener la imagen/tag y task definition anterior. Ante errores, drift o indisponibilidad, suspender recomendaciones y mantener el proceso manual; redeplegar la revisión anterior aprobada y registrar causa raíz. No automatizar órdenes de trabajo.
