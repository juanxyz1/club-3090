# Lecciones técnicas — club-3090

## 2026-06-14 — Cuelgue silencioso de vLLM sin recuperación automática

**Qué falló:** El contenedor `vllm-qwen36-27b-dual` (default dual, `compose/dual/autoround-int4/fp8-mtp.yml`) entró en deadlock del engine: dejó de procesar a las 11:19, sin traceback ni crash. El puerto 8011 seguía aceptando TCP pero `/health` y `/v1/*` no respondían. Quedó muerto 2h+; Hermes (`localhost:8011`) y los `gmaps-worker-llm` que comparten el endpoint colgaron sin error.

**Por qué nadie lo detectó (causa raíz de la caída prolongada):**
- Los composes vLLM de `compose/` **no definían `healthcheck`** → `docker inspect` da `Health=NONE`.
- `restart: unless-stopped` **no reinicia un proceso colgado-pero-vivo** (PID 1 corriendo = "sano" para Docker; `Restarts=0`).
- `gmaps-autoheal` solo reinicia contenedores con `healthcheck` que pasen a `unhealthy` (`AUTOHEAL_CONTAINER_LABEL=autoheal`). Sin healthcheck + sin label `autoheal=true`, era ciego a este contenedor.

La causa raíz del deadlock del engine en sí quedó **indeterminada** (no hay traceback en logs). No atribuir sin evidencia.

**Regla para evitarlo:** Todo compose vLLM de producción debe declarar `healthcheck` (sondeo a `/health` con `timeout` corto: detecta el modo "TCP vivo, HTTP colgado") + `labels: [autoheal=true]`, con `start_period` generoso (≥600s) para no marcar `unhealthy` durante la carga del modelo. Aplicado a `fp8-mtp.yml`; **pendiente replicar al resto de composes vLLM** (`single/`, `dual4`, etc.) — ninguno lo tenía.

**Diagnóstico rápido cuando un consumidor (Hermes, workers) deja de responder:** comprobar primero si el endpoint del modelo está colgado, no la config del consumidor. `curl --max-time 8 localhost:<port>/v1/models` vacío + `docker logs --tail 1 -t <cont>` con timestamp viejo (sin logs recientes) = engine en deadlock → reiniciar el contenedor del modelo.
