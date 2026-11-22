# Despliegue

Tres formas, según quién instala:

| Vía | Para | Imagen de la api | Licencia |
|---|---|---|---|
| **MarketplaceForge** | Partners que instalan desde el catálogo | Protegida, sin puerta | La controla la plataforma |
| **DGX Spark por SSH** | Nuestros equipos y validación en hardware real | Normal o protegida | Opcional |
| **Entrega directa protegida** | Un cliente concreto fuera del marketplace | Protegida con puerta | Por host — ver [[Licencias]] |

La «imagen protegida» (`deploy/Dockerfile.backend.protegido`) compila con Nuitka nuestro código
y los `tribu_*` puros a `.so` y borra los `.py`: en la imagen no queda fuente legible. Sin
`CHATRAG_LICENSE_KEYS` sale la variante **sin puerta**; con claves, la puerta de licencia va
horneada y es obligatoria. Todas las imágenes corren sin root (UID 10001).

## MarketplaceForge

Piezas en el repo: `compose.spec.yaml` (lo que arranca `sparkd`), `.github/workflows/build.yml`
y `deploy/marketplaceforge/` (README y `preparar_build.sh`, que construye los 7 wheels del SDK).

- **Cómo se publica:** un push a `main` (canal beta, versión = sha[0:12]) o a un tag (stable)
  llega al webhook de la plataforma, que crea el build y dispara `build.yml`. El pipeline
  reutilizable de `Tribucorp/sparkhub` construye en ARM64, escanea (grype), firma (cosign) y
  publica en Harbor. **No se lanza a mano**: el `build_id` lo crea la API.
- **Imágenes:** `app` (frontend) y `api` (protegida sin puerta) propias; `etcd` y `milvus`
  replicadas por digest (Milvus standalone con **almacenamiento local, sin MinIO**: las imágenes
  comunitarias de MinIO ya no se publican, así que el compose de Milvus de `tribu-rag`, que lo
  usa, no se despliega tal cual); los 5 NIM (chat Nemotron Nano 9B, embed, rerank, Magpie TTS, Parakeet
  ASR) los descarga el equipo con la clave NGC del partner.
- **Memoria:** ~89 GB de los 121 GB del GB10 con voz. La primera vez cada NIM descarga su
  modelo (20-30 min).
- **Acceso:** `http://<IP del equipo>:3000` desde la red del cliente. El micrófono solo funciona
  en https o en `localhost`.
- **Variables del partner (portal):** `CHATRAG_AUTH_DEMO_SEED` (`0` para un cliente real),
  `CHATRAG_VOICE_ENABLED`, `CHATRAG_AUTH_PROTOCOL` (`https` con TLS delante),
  `CHATRAG_ALLOWED_HOSTS`.
- **Estado (22-nov-2026):** demo `chatrag` registrada y webhook activo. El push de `9c50d41` a
  `main` (17-nov) creó el build `01a1e75f…`, pero la API lo marcó `failed`: `workflow_dispatch`
  devolvió **404** de GitHub (log de `/ecs/sparkhub-api`). `build.yml` existe en `main`, así que
  el 404 es el de «sin acceso»: el PAT `GITHUB_BUILD_DISPATCH_TOKEN` (secreto
  `sparkhub/github-build-dispatch-token`) no tiene acceso a `Tribucorp/chatrag` (con showrunforge y
  metropolis_vlm sí dispara bien). Arreglo: añadir el repo al token en GitHub y hacer un
  push nuevo a `main`. Aún no está en ningún plan.

## DGX Spark por SSH

`deploy/despliegue_spark.sh`, desde el Mac, por fases e idempotente:

- **completo** (por defecto): Spark dedicada con los NIM, Milvus y la app
  (`deploy/docker-compose.chatrag-spark.yml`).
- **compartido** (`SPARK_PERFIL=compartido`): Spark que ya sirve NIM y Milvus (spark-69f8):
  solo api + frontend en red de host (`deploy/docker-compose.chatrag-spark-compartido.yml`).

```bash
SPARK_PERFIL=compartido bash deploy/despliegue_spark.sh 5   # build + up
SPARK_PERFIL=compartido bash deploy/despliegue_spark.sh 7   # humo: /health, /login, consulta citada
```

El frontend escucha en loopback salvo que `CHATRAG_FRONTEND_BIND_HOST` fije la IP Tailscale:
entonces se abre por la tailnet (nunca `0.0.0.0`). Con loopback se entra por túnel:
`ssh -L 3001:localhost:3000 <spark>` → http://localhost:3001.

**spark-69f8 hoy:** imágenes protegidas con licencia real
(`CHATRAG-SPARK-69F8-2026`, 365 días), perfil compartido, abierta por la tailnet en
http://spark-69f8.taild09659.ts.net:3000. Usa el Milvus del proyecto `rag-milvus`: si alguien
lo pausa, el chat deja de responder.

## Entrega directa protegida

Imagen protegida **con** puerta + override `deploy/docker-compose.licencia.yml`, que monta la
huella del host y el sobre de licencia:

```bash
CHATRAG_API_IMAGE=chatrag-api:protegido CHATRAG_FRONTEND_IMAGE=chatrag-frontend:protegido \
CHATRAG_LICENSE_PATH=/ruta/license.json \
docker compose --env-file deploy/.env.chatrag-spark \
  -f deploy/docker-compose.chatrag-spark-compartido.yml -f deploy/docker-compose.licencia.yml up -d --no-build
```

- No poner la imagen protegida en el `.env` de `despliegue_spark.sh`: su fase de build
  reconstruiría esa etiqueta con la imagen normal.
- Al pasar un host de la imagen normal a la protegida, los volúmenes existentes son de root:
  `chown -R 10001:10001` una vez (comando en el propio override).

Ver también: [[Licencias]] · [[Administración]] · [[Arquitectura]]
