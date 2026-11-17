# ChatRAG

Asistente RAG **on-prem** de **Tribucorp** que responde con **citas verificables**: cada dato de
la respuesta lleva el número de su fuente, y si tras filtrar por permisos no queda base, el
asistente **se abstiene** en vez de inventar. Es el **piloto nº1 de adopción del
[Tribu SDK](https://github.com/Tribucorp/tribu-sdk)**.

Todo corre en el equipo del cliente (Dell Pro Max GB10 / DGX Spark): modelos NVIDIA NIM para
chat, embeddings, rerank y voz, Milvus como índice. Sin APIs cloud.

## Casos

- **Ventisca TI** (demo, empresa ficticia): partner de soporte de servidores Dell PowerEdge.
  Documentación pública de Dell citada desde dell.com + base interna de soporte y comercial con
  permisos por rol. Es el caso que se instala por defecto.
- **Comuna de Santiago** (origen del proyecto): trámites y servicios de munistgo.cl.

## Páginas

- [[Arquitectura]] — piezas, flujo de una consulta, módulos del SDK.
- [[Puesta en marcha]] — desarrollo local y tests.
- [[Despliegue]] — MarketplaceForge, DGX Spark por SSH y entrega directa protegida.
- [[Administración]] — cuentas y roles, panel `/admin`, tema, corpus.
- [[Licencias]] — imagen protegida y licencia por host.
- [[Roadmap]] — qué está abierto.
- [[Historia]] — el prototipo con ElevenLabs que precedió a esto.

## Enlaces

- **Repo:** https://github.com/Tribucorp/chatrag
- **Issues:** https://github.com/Tribucorp/chatrag/issues
- **Constitución del repo:** `CLAUDE.md` (gana sobre cualquier otra doc)
- **Negocio** (plan, mercado, VPack): `01_PRODUCTOS/FORGE/40_CHATRAG/`
