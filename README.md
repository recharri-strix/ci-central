# ci-central

Plantillas de CI centralizadas para los microservicios.

| Recurso | Ruta | Funcion |
|---|---|---|
| Composite action | `setup-ambiente/action.yml` | checkout, Node.js y cache de `~/.npm` con `actions/cache` |
| Workflow reutilizable | `.github/workflows/docker-ci.yml` | build local, Trivy (CRITICAL aborta), publicacion en GHCR con tag del SHA |

## Uso

```yaml
jobs:
  ci:
    permissions:
      contents: read
      packages: write
    uses: recharri-strix/ci-central/.github/workflows/docker-ci.yml@main
    with:
      image-name: api-demo
```

Inputs: `image-name` (obligatorio), `node-version` (default `22`), `context` (default `.`).
El repositorio debe ser publico para que otros repositorios lo consuman.
