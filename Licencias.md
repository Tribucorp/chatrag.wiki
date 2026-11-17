# Licencias (imagen protegida con puerta)

Solo aplica a la **entrega directa** de la imagen protegida (ver [[Despliegue]]). En
MarketplaceForge la api va sin puerta: quién instala lo controla la plataforma.

## Cómo funciona

- La imagen lleva **horneadas** (compiladas dentro del `.so`) la obligatoriedad y las claves
  públicas de confianza. Ninguna variable de entorno las apaga ni las cambia.
- Al arrancar, `licencia.py` verifica con `tribu-licensing` (crate Rust): firma Ed25519 del
  sobre `chatrag-license/v1`, caducidad (+ gracia), retroceso del reloj y **huella del host**.
- **Huella:** machine-id, serial NVMe, MAC de las NIC físicas y serial DMI (si es legible). Se
  descartan las interfaces virtuales (docker, veth, puentes, tailscale). La licencia exige N de
  M componentes (por defecto la mitad + 1), así que cambiar una pieza no la invalida.
- Si algo no cuadra, el servicio **no se cae**: queda **inerte** (503 en todo salvo `/health`,
  `/theme` y `/admin/licencia`) y el chat muestra el motivo.

| Estado | Significado |
|---|---|
| `valida` | Licencia correcta para este host |
| `gracia` | Caducada, dentro del periodo de gracia |
| `inerte` | Sin licencia o no válida; el motivo dice por qué |
| `desactivada` | Imagen sin puerta (desarrollo, normal o MarketplaceForge) |

Motivos de `inerte` más comunes: `sin_licencia`, `otro_host` (la huella no coincide),
`caducada`, `reloj_atrasado`, `invalid_signature`, `estado_no_persistible` (no puede escribir
`/data`, suele ser un volumen de root).

## Emitir una licencia

La clave privada de emisión (`chatrag-2026`) vive solo en el Mac de Javier
(`~/.tribu/licencias/`). Cambiar de clave invalida todas las licencias emitidas.

```bash
# 1. En el host del cliente: solicitud de huella (o GET /admin/licencia → "solicitud")
docker run --rm -v /etc/machine-id:/host/etc/machine-id:ro -v /sys:/host/sys:ro \
  chatrag-api:protegido chatrag-licencia huella > solicitud.json

# 2. En el Mac: firmar
cd backend && uv run python ../deploy/emitir_licencia.py emitir \
  --clave-privada ~/.tribu/licencias/chatrag-2026.ed25519 --key-id chatrag-2026 \
  --solicitud solicitud.json --site-id <equipo> --tenant-id <cliente> --dias 365 \
  --salida license.json

# 3. En el host: montar license.json (CHATRAG_LICENSE_PATH en docker-compose.licencia.yml)
```

Consultar el estado: `GET /health` (resumen) o `GET /api/admin/licencia` con sesión de admin.

## Construir la imagen con puerta

```bash
docker build -f deploy/Dockerfile.backend.protegido \
  --build-arg CHATRAG_LICENSE_KEYS=chatrag-2026:cf2faa831cff0a71fe753e696f56f119ca9bf604510b4875a29edbe7d543fe6d \
  -t chatrag-api:protegido .
```

La etiqueta `chatrag.licencia.claves` de la imagen dice con qué claves se horneó (vacía = sin
puerta).

## Verificado en hardware real

- **spark-69f8:** huella de 4 componentes; licencia propia `valida`; la misma sin montar `/sys`
  → `otro_host`.
- **GB10 promaxgb10-98b9:** ningún hash en común con spark-69f8; la licencia de la Spark allí →
  `otro_host`, incluso con variables de entorno que intentan apagar la puerta.

Ver también: [[Despliegue]] · [[Administración]]
