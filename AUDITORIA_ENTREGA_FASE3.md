# Auditoría final de entrega — Fase 3
**Proyecto:** Priorización predictiva de mantenimiento — Grupo Bimbo  
**Fecha de corte:** 30/11/2026  
**Rama auditada:** `main`  
**HEAD auditado:** `5fc7272bde4df945812ceb161f65e6d950889659`

## Dictamen ejecutivo
La entrega tiene una base técnica reproducible y evidencia verificable de integración continua. No debe presentarse como un sistema desplegado en producción: el CD a AWS está preparado, pero no ejecutado. Los datos y etiquetas son sintéticos, por lo que las métricas no demuestran desempeño industrial.

## Matriz contra la rúbrica

| Criterio | Evidencia verificable | Estado |
|---|---|---|
| Pipeline MLOps/GitOps (25%) | GitHub Actions ejecuta entrenamiento, 10 pruebas, build Docker y publica manifiesto. Modelo versionado y manifiesto con features, métricas, entorno y hash. | Cumple en CI; CD cloud preparado, no ejecutado |
| Monitoreo, auditoría y optimización (25%) | `/health`, `/model/metrics`, `/ops/metrics`, logs JSON, registro de versión y límites de uso documentados. | Parcial: contadores en memoria; sin telemetría persistente, alertas, drift ni validación operacional |
| Portfolio técnico-estratégico (25%) | Presentación de 13 diapositivas, caso de negocio, arquitectura, datos, métricas, riesgos, valor hipotético y siguientes pasos. | Cumple como portfolio académico; beneficios financieros son hipótesis |
| Presentación profesional (25%) | Guion de entrevista y simulación audiovisual con subtítulos entregada en el paquete. | Cumple como preparación; no acredita experiencia de producción |

## Evidencias técnicas verificadas
- CI #20: Success, sobre el HEAD auditado. Entrenamiento, pruebas, Docker build y publicación del artefacto finalizaron correctamente.
- Pruebas: 10/10 aprobadas en CI.
- Modelo: Random Forest, 3,000 registros sintéticos, ocho variables, split estratificado 80/20.
- ROC-AUC: 0.8091; matriz de confusión: `[[452, 43], [54, 51]]`.
- Métricas de clase positiva: precision 0.543, recall 0.486, F1 0.513.
- Docker: build verificado en GitHub Actions; no se afirma ejecución del contenedor en AWS.
- AWS: workflow ECR/ECS Fargate versionado y condicionado a configuración OIDC/IAM y variables/secretos; no existe evidencia de despliegue real.

## Limitaciones que deben declararse
1. Etiquetas y datos sintéticos; no hay datos históricos de Grupo Bimbo ni validación en planta.
2. Recall de clase positiva de 0.486: el modelo deja escapar una proporción importante de positivos en el hold-out sintético. No usar para decisiones operativas.
3. Los contadores de operación son locales al proceso y se reinician al reiniciar el servicio.
4. No hay integración con CMMS, telemetría persistente, dashboards/alertas, detección de drift ni monitoreo de latencia p95.
5. El CD AWS no se ejecutó; no se deben afirmar recursos cloud activos.
6. La evidencia Docker histórica de Fase 2 se conserva separada; la evidencia actual de build Fase 3 es la ejecución CI #20.

## Paquete de entrega
- Repositorio de código y workflows: https://github.com/tomasolvs/master-ai-gestion-proyectos-ai-fase-3
- CI #20: https://github.com/tomasolvs/master-ai-gestion-proyectos-ai-fase-3/actions/runs/46357286776
- Documentos, portfolio y video final: incluidos en el paquete ZIP descargable que acompaña esta auditoría. El MP4 final no está versionado en GitHub; no debe confundirse con el SRT, que sí está en el repositorio.

## Checklist antes de presentar
- [x] Código fuente, API, modelo, frontend y pruebas en `main`.
- [x] CI exitoso sobre HEAD auditado.
- [x] Entrenamiento reproducible y manifiesto de modelo.
- [x] Docker build de Fase 3 en CI.
- [x] Documentación técnica, MLOps/GitOps y manual AWS.
- [x] Portfolio PPTX/PDF y guion de entrevista en paquete.
- [x] Video final sin voz y subtítulos en paquete.
- [x] Limitaciones y estado real de AWS declarados.
- [ ] Despliegue AWS real y monitoreo persistente: fuera del alcance ejecutado.
