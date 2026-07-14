# Puesta en marcha

```bash
npm install

# 1. Crea/actualiza el agente municipal en ElevenLabs (escribe el agent_id en .env)
npm run agent:create        # crear nuevo  |  agent:update si ya existe

# 2. (Opcional) Sube la base de conocimiento base (carpeta /knowledge)
npm run kb:upload

# 3. Rastrea munistgo.cl e ingiere páginas de servicios/trámites al RAG
npm run kb:crawl            # SITE_MAX=140 por defecto

# 4. Arranca el front
npm run dev                 # http://localhost:3000
```

> La `ELEVENLABS_API_KEY` se reutiliza de la cuenta del proyecto *socios*
> (en `.env`, **no** versionado). El agente municipal es **independiente** del
> agente X9 de socios. Ver [[Roadmap]] para la evaluación de independencia total.

## Personalizar

- **Más páginas del sitio al RAG:** `SITE_MAX=300 npm run kb:crawl`
  (o `SITEMAP=https://otro-sitio.cl/wp-sitemap.xml npm run kb:crawl`).
- **Añadir un enlace de trámite concreto:** crea un documento de texto en la KB
  que mapee el trámite a su URL, vincúlalo al agente e indéxalo (ver el patrón
  de "pago de multas").
- **Prompt / voz / identidad:** edita `scripts/create-agent.ts` y corre
  `npm run agent:update`.
- Los cambios de agente/RAG son **server-side** (no requieren redeploy del front).
  Cambios de front: `vercel deploy --prod --yes --scope tribucorp`.

## Notas

- "Toda la web" de munistgo.cl son ~6.956 URLs (mayormente noticias antiguas);
  el crawler ingiere el subconjunto evergreen de servicios/trámites para mantener
  el RAG útil y dentro de los límites de la cuenta. El tope y los filtros son
  configurables.
- La conexión automática GitHub↔Vercel requiere instalar la app de Vercel en la
  organización **Tribucorp** de GitHub (paso manual de una vez). Mientras tanto,
  el deploy se hace por CLI.

Ver también: [[Home]] · [[Arquitectura]] · [[Configuración del agente]] · [[Roadmap]]
