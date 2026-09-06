# Pipeline CI/CD

Fichero: [`.github/workflows/ci.yml`](https://github.com/antonicr1986/FinanceTracker/blob/master/.github/workflows/ci.yml)

```
push a master
     │
     ├── secrets          escanea TODO el historial buscando credenciales
     │
     └── build-and-test   restaura, compila y ejecuta 43 tests
              │
              └── docker  construye la imagen y la publica en GHCR
```

## Los tres jobs

### `secrets`

Corre **en paralelo** con el build, sin esperarlo. La razón: si has filtrado una
credencial, da igual que el código compile. Que la noticia llegue cuanto antes.

Escanea el historial completo, no solo el último commit — de ahí el
`fetch-depth: 0` en el checkout. Los detalles están en [Seguridad](Seguridad).

### `build-and-test`

Restaura, compila en `Release` y ejecuta la batería de tests. Si un test falla,
el job muere y `docker` no llega a ejecutarse: **nunca se publica una imagen que
no haya pasado los tests**. Eso lo garantiza el `needs: build-and-test`.

### `docker`

Construye la imagen y la sube a GitHub Container Registry.

Tiene un `permissions: packages: write` que es obligatorio; sin él el push falla
con un 403, y es el error más habitual la primera vez.

El login solo ocurre `if: github.event_name == 'push'`. En los pull requests la
imagen se construye pero no se publica: se valida que el `Dockerfile` sigue
funcionando sin ensuciar el registro con imágenes de ramas que quizá no se
fusionen.

## Por qué GHCR y no Docker Hub

| | GHCR | Docker Hub (plan gratuito) |
|---|---|---|
| Autenticación | `GITHUB_TOKEN`, automático | Cuenta aparte y secretos que gestionar |
| Repos privados | Ilimitados | Uno |
| Límite de descargas | Sin límite en repos públicos | 100 cada 6 horas por IP anónima |
| Permisos | Heredados del repositorio | Gestión independiente |

El argumento decisivo es el primero: dentro de un workflow ya existe un
`GITHUB_TOKEN` inyectado automáticamente. Autenticarse contra GHCR son cinco
líneas y ningún secreto que administrar.

## Etiquetado: por qué el SHA y no `latest`

Cada imagen se publica con dos etiquetas:

```
ghcr.io/antonicr1986/financetracker:sha-<commit completo>
ghcr.io/antonicr1986/financetracker:latest
```

`latest` es cómodo y **mentiroso**: apunta a algo distinto cada semana, y no
sabes qué contiene. Peor aún, es *mutable*: Docker no vuelve a consultar el
registro si ya tiene una imagen con ese nombre en disco.

Ese comportamiento nos mordió montando esto. Habiendo descargado `latest` antes
de corregir un fallo, `docker compose up` seguía levantando la imagen antigua sin
avisar de nada. En un servidor eso se traduce en *"pero si ya desplegué el
arreglo, ¿por qué sigue fallando?"*.

La etiqueta por SHA no puede sufrir eso: apunta a una imagen y solo a una, para
siempre. Es lo que hace posible desplegar una versión concreta y volver atrás:

```bash
IMAGE_TAG=sha-<commit> docker compose -f docker-compose.prod.yml up -d
```

## `paths-ignore`: el compromiso

Los commits que solo tocan documentación no lanzan el pipeline:

```yaml
paths-ignore: ['**.md', 'LICENSE', '.gitignore', '.gitattributes']
```

Antes de esto, corregir una errata en el README compilaba, ejecutaba 43 tests y
publicaba una imagen idéntica a la anterior.

**El precio**: ya no todos los commits de `master` tienen su imagen en GHCR. Si
buscas la etiqueta de un commit que solo tocó documentación, no existe. En la
práctica no molesta, pero conviene saberlo antes de buscarla.

Dos detalles del comportamiento:

- El filtro se evalúa sobre **el push entero**, no commit a commit. Si el push
  mezcla un `.md` con un `.cs`, el pipeline se ejecuta. Nunca te quedas sin
  build por mezclar cosas.
- `workflow_dispatch` permite lanzarlo a mano desde la pestaña Actions. Es la
  vía para reconstruir sin cambiar código: por ejemplo cuando sale un parche de
  seguridad de la imagen base de .NET.

## Lo que este pipeline todavía no hace

**No despliega.** Produce un artefacto versionado y listo, pero levantarlo sigue
siendo un acto manual. Es integración continua y entrega continua; el despliegue
continuo es el escalón siguiente.
