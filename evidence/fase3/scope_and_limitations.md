# Bitácora Fase 3 — alcance de evidencias

- Base técnica: archivos fuente originales del ZIP Fase 2; se conservaron frontend, esquema Pydantic, generador sintético, Random Forest, FastAPI y pruebas preexistentes.
- El entrenamiento se ejecutó con el código original de Fase 2. ROC-AUC 0.8091 y matriz [[452,43],[54,51]] se reprodujeron sin alterar hiperparámetros ni semilla.
- Pruebas: 10/10 aprobadas localmente.
- API/frontend-backend: integración validada con TestClient; /health y /predict respondieron correctamente.
- Se añadieron manifiesto/hash de modelo, controles de calidad de datos, endpoint /ops/metrics, logs JSON, CI GitHub Actions, CD AWS ECR/ECS y task definition.
- Docker Engine no está disponible en este entorno de generación: no se afirma que la imagen Fase 3 se haya construido o ejecutado aquí. Fase 2 sí contiene evidencia aportada de Docker build/run.
- No se ejecutó GitHub Actions ni se desplegaron recursos AWS; se entregan workflows configurables.
- Los datos/etiquetas son sintéticos; el modelo no está validado para mantenimiento real ni para decisiones de seguridad industrial.
- No se hizo push al repositorio remoto. Se entrega rama Git local exportable como bundle.
