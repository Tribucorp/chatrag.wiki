# Administración

## Cuentas y roles

Login con `tribu-auth` (email y contraseña). Usuarios y sesiones en SQLite (`CHATRAG_AUTH_DB`):
sobreviven a los reinicios. El rol decide qué documentos internos ve cada uno; lo público lo ve
todo el mundo. Tabla única en `src/lib/acl.ts`.

| Rol | Ve | `/admin` |
|---|---|---|
| `cliente` | Solo la documentación pública | No |
| `tecnico` | + procedimientos internos de soporte (`acl: soporte`) | No |
| `comercial` | + tarifas y contratos (`acl: comercial`) | No |
| `adminSoporte` | Todo | Sí |

**Cuentas demo** (solo con `CHATRAG_AUTH_DEMO_SEED=1`): `cliente@`, `tecnico@`, `comercial@` y
`admin@ventisca-ti.example`, contraseña pública `ventisca-demo-2026` (aparece en `/login`).
Con ellas activas, cualquiera que lea esa contraseña es admin: **apagarlas para un cliente
real**.

## Panel `/admin`

Se entra con una cuenta `adminSoporte`; no hay que escribir nada más. El BFF añade el bearer de
admin del backend en el servidor (variable o fichero de secretos); el navegador nunca lo ve y
cualquier `Authorization` que mande se descarta. Sin sesión → 401; sin el rol → 403.

- **`/admin`** — estado del índice, subir un documento `.md`, reindexar `knowledge/`, auditoría.
- **`/admin/theme`** — nombre, logo, colores, tipografía, densidad, burbujas, textos de la
  cabecera y voz stock del asistente. Se aplica al momento, sin redeploy.
- **`/admin/conversations`** — conversaciones recientes y métricas (consultas, tasa de
  abstención, fuentes más citadas). Buffer en memoria: se pierde al reiniciar, no es el
  registro de cumplimiento (eso es `tribu-audit`).
- **`/api/admin/licencia`** — estado de la licencia y solicitud de huella (ver [[Licencias]]).

## Corpus

Markdown en `knowledge/` con cabecera:

```markdown
---
source: https://www.dell.com/support/kbdoc/...   # URL citable (o kb://interno/...)
acl: soporte                                     # vacío = público; inválido = nunca público
title: Credenciales por defecto de iDRAC9
---
```

Se sube desde `/admin` (se ingiere al momento) o se reindexa la carpeta entera. En
MarketplaceForge el corpus de ejemplo se siembra e ingiere solo en el primer arranque y nunca
pisa lo subido después.

## Voz

Apagada por defecto (`CHATRAG_VOICE_ENABLED`). Reglas que no cambia ninguna configuración: solo
voces **stock** del catálogo de `tribu-voice`, **nunca clonación**, y el reconocimiento de voz
solo transcribe — **nunca infiere la emoción** del usuario.

Ver también: [[Despliegue]] · [[Licencias]] · [[Arquitectura]]
