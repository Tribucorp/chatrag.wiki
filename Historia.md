# Historia

## Prototipo con ElevenLabs (julio 2026)

ChatRAG nació como asistente **de voz** para la comuna de Santiago sobre **ElevenLabs
Conversational AI**: agente, RAG (~142 páginas de munistgo.cl), voz y herramienta
`mostrar_enlace` gestionados en la nube, con un front Next.js desplegado en Vercel.

Se sustituyó por la arquitectura actual (ver [[Arquitectura]]) porque el producto tiene que
correr **on-prem** en el equipo del cliente, con **citas verificables** y permisos por rol, y
sin proveedores cloud de voz ni de LLM. Su tooling (recolector del sitemap de munistgo.cl,
subida a la KB) se conserva en `legacy/elevenlabs-kb/` sin ejecutarse, hasta portar el
recolector sobre `tribu-rag`.

## Hitos de la arquitectura actual

| Fecha | Hito |
|---|---|
| sep-2026 | Adopción del Tribu SDK: backend FastAPI con `tribu-rag`, `tribu-http`, `tribu-audit` (#10–#16) |
| sep–nov-2026 | Login real con `tribu-auth`; plataforma: admin, tema, voz Riva, despliegue en DGX Spark (#18) |
| nov-2026 | Caso Ventisca TI (soporte Dell), voz Riva real, imagen protegida y licencia por host (#20) |
| nov-2026 | Next 16.4.6 por las alertas críticas de Dependabot (#22) |
| nov-2026 | MarketplaceForge: spec, build protegido, primer arranque sin intervención (#23) |

Ver también: [[Home]] · [[Roadmap]]
