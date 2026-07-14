# Configuración del agente (estado actual)

| Campo | Valor |
|-------|-------|
| Agente | `agent_4601kv6z80g6f758mp1ppxhqawhq` ("Comuna de Santiago - Asistente de Voz") |
| LLM | `gemini-2.5-flash` · idioma `es` · RAG activado |
| Voz (TTS) | `rBqbBncz61jpuaOTI1GW` (Juan Manuel – conversacional, español LatAm) |
| Tool | `mostrar_enlace` (`tool_2401kv725wx1f70v4c5d6jvzp1qv`) |
| RAG | ~142 docs (`usage_mode: auto`, embeddings `e5_mistral_7b_instruct`) |

## Cómo se construyó (resumen del proyecto)

1. **Scaffold** Next.js 16 + interfaz de voz limpia (orbe animado, transcripción).
2. **Agente ElevenLabs** creado por API con RAG + voz en español (sin tocar socios).
3. **Voz** ajustada a una conversacional neutra latinoamericana.
4. **Reenfoque municipal**: identidad y ámbito restringidos a la comuna de Santiago;
   se retiraron los documentos generales de Chile.
5. **RAG del sitio**: `crawl-site-to-kb.ts` descubre URLs por el `wp-sitemap.xml`,
   filtra servicios/trámites (descarta noticias datadas), ingiere, vincula e indexa.
6. **Herramienta de enlaces**: `mostrar_enlace` registrada en el agente +
   implementada en el front como tarjetas clickeables.
7. **Enlaces específicos**: docs de texto que mapean un trámite a su URL
   (ej. pago de multas/TAG).
8. **Deploy** en Vercel (team Tribucorp) + repo en GitHub `Tribucorp/chatrag`.

Cada uno de estos pasos corresponde a una épica cerrada en
[issues](https://github.com/Tribucorp/chatrag/issues?q=is%3Aissue+is%3Aclosed+label%3A%C3%A9pica).

Ver también: [[Home]] · [[Arquitectura]] · [[Puesta en marcha]] · [[Roadmap]]
