# Roadmap

## En curso

- **[Publicar en MarketplaceForge](https://github.com/Tribucorp/chatrag/issues/21)** — spec,
  build e imagen protegida en `main`; demo registrada. El primer build falló con 404 en
  `workflow_dispatch`: falta dar acceso al repo al PAT de disparo de la plataforma; después,
  añadirla a un plan. Ver [[Despliegue]].
- **[Caso Dell / Ventisca TI y voz Riva](https://github.com/Tribucorp/chatrag/issues/19)** —
  fusionado; pendiente validar la voz en una Spark dedicada (perfil completo).

## Pendiente

- Validar el stack completo del `compose.spec.yaml` en un GB10 (NIM, Milvus e ingesta
  automática); hasta ahora se ha probado por piezas.
- `tribu-observability` (no integrado; la traza la cubre `tribu-audit`).
- OIDC del ecosistema en vez de solo email y contraseña (no existe aún en el SDK).
- Recolector de munistgo.cl sobre `tribu-rag` (hoy en `legacy/`), para retirar el prototipo.

## Épicas del prototipo (ElevenLabs)

[#6](https://github.com/Tribucorp/chatrag/issues/6), [#7](https://github.com/Tribucorp/chatrag/issues/7),
[#8](https://github.com/Tribucorp/chatrag/issues/8) y [#9](https://github.com/Tribucorp/chatrag/issues/9)
eran del prototipo (RAG de ElevenLabs, Vercel, credenciales de *socios*) y se cerraron el
22-nov-2026 como superadas por la arquitectura actual. Ver [[Historia]].

Ver también: [[Home]] · [[Despliegue]]
