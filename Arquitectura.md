# Arquitectura

Misma arquitectura que el proyecto *socios* (partner-portal): **ElevenLabs
Conversational AI** gestionado (agente + RAG en el dashboard) con un front
Next.js que conecta la voz en tiempo real por WebSocket.

```
Navegador (Next.js)  ──websocket──►  ElevenLabs Conversational AI Agent
  src/components/voice-agent.tsx          ├─ System prompt (comuna de Santiago, ámbito restringido)
        │                                 ├─ Knowledge Base / RAG (~142 docs)
        │                                 │     ├─ 139 páginas de munistgo.cl
        │                                 │     ├─ Wikipedia: comuna de Santiago + Mario Desbordes
        │                                 │     └─ Pago de multas/TAG → tramites.munistgo.cl/pagotag
        │                                 ├─ Tool "mostrar_enlace" (enlaces de trámites)
        │                                 └─ TTS + STT + manejo de turnos
        └──◄ tool call: mostrar_enlace(url, titulo) ──┘   → tarjeta clickeable en la UI
```

## Qué hace

- 🎙️ **Voz conversacional en tiempo real** (STT + TTS + turnos los gestiona ElevenLabs).
- 🏛️ **Ámbito municipal estricto**: solo responde sobre la comuna de Santiago,
  su alcalde y temas del sitio; declina amablemente lo que esté fuera.
- 📚 **RAG sobre munistgo.cl**: ~142 documentos indexados (páginas del sitio +
  Wikipedia de la comuna y del alcalde + pago de multas).
- 🔗 **Enlaces de trámites**: el agente llama a la herramienta `mostrar_enlace`
  y el front muestra una **tarjeta clickeable** con el enlace directo
  (p. ej. pago de multas/TAG → `https://tramites.munistgo.cl/pagotag/`).
- 📝 **Transcripción en vivo** de la conversación.

## Stack

- **Next.js 16** (App Router) + React 19 + Tailwind v4
- **@11labs/client** para la conversación de voz
- **ElevenLabs Conversational AI** para agente, RAG, voz, transcripción y tools
- Desplegado en **Vercel** (team Tribucorp)

## Estructura del código

```
src/
  app/
    page.tsx              Interfaz limpia (orbe + intro municipal)
    layout.tsx            Metadatos + fondo aurora
    globals.css           Estilos del orbe y animaciones
  components/
    voice-agent.tsx       Lógica de voz + clientTools (mostrar_enlace) + tarjetas de enlace
scripts/
  create-agent.ts         Crea/actualiza el agente (prompt municipal, voz, RAG, tool)
  upload-kb.ts            Sube /knowledge/*.md a la KB y los vincula
  crawl-site-to-kb.ts     Rastrea el sitemap de un sitio e ingiere sus páginas al RAG
knowledge/                Docs base opcionales (markdown)
```

Ver también: [[Home]] · [[Puesta en marcha]] · [[Configuración del agente]] · [[Roadmap]]
