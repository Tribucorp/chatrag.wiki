# Arquitectura

```
Navegador ──► app: Next.js 16 (BFF + UI)  ──bearer de servicio──►  api: FastAPI (chatrag-api)
              │ tribu-auth (sesión, rol → ACL)                      │
              │ /api/chat, /api/admin/*, /api/voice/*               ├─ tribu-rag ─► NIM embed + rerank ─► Milvus
              │ SQLite (usuarios y sesiones)                        ├─ tribu-http ─► NIM chat (Nemotron)
              └ secretos de primer arranque (volumen compartido)    ├─ tribu-guardrails · tribu-audit
                                                                    ├─ tribu-voice ─► Riva TTS / ASR (opcional)
                                                                    └─ tribu-licensing (solo imagen protegida)
```

- El **navegador nunca habla con la api** ni declara su identidad: el BFF valida la sesión,
  traduce el rol a ACL (`src/lib/acl.ts`) y reenvía con el bearer de servicio.
- El **filtrado por permisos ocurre en el servidor** (`rag.filter_by_acl`, fail-closed). Todo
  usuario ve lo público; los documentos internos llevan `acl:` en su cabecera.
- **Citas o abstención:** el modelo recibe las fuentes numeradas y marca cada dato con `[n]`;
  el backend devuelve solo las citas que el texto usa (`rag.select_cited`). Sin base accesible,
  se abstiene.

## Flujo de una consulta

1. `POST /api/chat` (BFF) → sesión → `X-User-Id` / `X-User-Acls` + bearer de servicio.
2. `POST /query` (api) → embedding (NIM) → búsqueda híbrida en Milvus pre-filtrada por tenant →
   rerank (NIM) → filtro de ACL.
3. Las citas se envuelven como datos no confiables (`tribu-guardrails`) y van al NIM de chat con
   el prompt «solo con estas fuentes, cita con [n]».
4. Respuesta + citas usadas. Si `tribu-audit` está configurado, queda en la cadena WORM.

## Módulos del Tribu SDK

Consumidos como dependencias git fijadas a la tag **v1.0.0** (Python) y GitHub Packages
(`@tribu/auth`, TypeScript). Nunca vendorizados.

| Módulo | Uso en ChatRAG |
|---|---|
| `tribu-rag` | Recuperación híbrida, dimensión 2048 con guard dinámico, ingesta del corpus |
| `tribu-http` | Cliente único hacia los NIM, egress deny-by-default |
| `tribu-auth` (TS) | Login, organización y roles; SQLite persistente |
| `tribu-guardrails` | Citas como datos no confiables; chequeo de «lethal trifecta» al arrancar |
| `tribu-audit` | Traza WORM HMAC en Postgres (opcional) |
| `tribu-voice` | TTS con voces **stock** (nunca clonación), avatar y token efímero (opcional) |
| `tribu-licensing` | Puerta de licencia por host de la imagen protegida — ver [[Licencias]] |

## Arranque sin intervención

Pensado para [[Despliegue]] en MarketplaceForge, donde no hay init-containers ni variables:

- La api genera en su **primer arranque** el bearer de servicio, el de admin y el secreto de
  sesión (`secretos.py`), ficheros 0600 en un volumen que el frontend lee.
- Siembra el corpus de ejemplo si `knowledge` está vacío y lo **ingiere sola** cuando el NIM de
  embeddings responde (`arranque.py`). Mientras tanto `/query` responde 503 «arrancando».
- Usuarios y sesiones en SQLite: sobreviven al reinicio.

## Código

```
src/                     Frontend (Next.js): app/, components/, lib/ (auth, acl, session, secrets)
backend/src/chatrag_api/ api FastAPI: app, rag, ingest, admin, voice, licencia, secretos, arranque
knowledge/               Corpus de ejemplo (Markdown con cabecera source:/acl:/title:)
deploy/                  Dockerfiles, compose de la Spark, marketplaceforge/, licencias
compose.spec.yaml        Lo que arranca sparkd en MarketplaceForge
legacy/elevenlabs-kb/    Prototipo anterior (no se ejecuta) — ver [[Historia]]
```

Ver también: [[Home]] · [[Puesta en marcha]] · [[Despliegue]] · [[Administración]]
