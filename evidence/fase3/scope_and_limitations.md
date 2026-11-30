# Bitácora Fase 3 — alcance de evidencias

- Base técnica: archivos fuente originales del ZIP Fase 2; se conservaron frontend, esquema Pydantic, generador sintético, Random Forest, FastAPI y pruebas preexistentes.
- El entrenamiento se ejecutó en GitHub Actions CI #12 con Python 3.11.18 y Scikit-learn 1.6.1. ROC-AUC 0.8091 y matriz [[452,43],[54,51]] se reprodujeron sin alterar hiperparámetros ni semilla.
- Pruebas: 10/10 aprobadas en GitHub Actions CI #12.
- API/frontend-backend: integración validada con TestClient; /health y /predict respondieron correctamente.
- Se añadieron manifiesto/hash de modelo, controles de calidad de datos, endpoint /ops/metrics, logs JSON, CI GitHub Actions, CD AWS ECR/ECS y task definition.
- Docker: build de la imagen Fase 3 completado exitosamente en GitHub Actions CI #12. No se afirma que se haya desplegado o ejecutado el contenedor en un servicio AWS.
- El artefacto model-manifest de CI #12 quedó publicado en GitHub Actions con retención hasta el 30/12/2026. El SHA del commit validado es f44d56385bbb9d306a4400b62284b0471d0bd7d1.
- Los workflows CI/CD están versionados en el repositorio; CI #12 fue exitoso. No se afirma que se hayan desplegado recursos AWS.
- Los datos/etiquetas son sintéticos; el modelo no está validado para mantenimiento real ni para decisiones de seguridad industrial.
- El repositorio Fase 3 está publicado en GitHub en la rama `main`; el historial remoto es la fuente de verdad.
