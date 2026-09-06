# Seguridad

El repositorio escanea su historial completo buscando credenciales en cada push.
Esta página explica por qué hicieron falta reglas propias y cómo se afinaron.

Ficheros: [`.gitleaks.toml`](https://github.com/antonicr1986/FinanceTracker/blob/master/.gitleaks.toml)
y el job `secrets` de [`ci.yml`](https://github.com/antonicr1986/FinanceTracker/blob/master/.github/workflows/ci.yml)

## Tres capas, y solo dos previenen

| Cuándo actúa | Qué es | ¿Impide la fuga? | Qué detecta |
|---|---|---|---|
| Antes del commit | Hook `pre-commit` | Sí | Lo que configures |
| Durante el push | Push protection de GitHub | Sí | Patrones de proveedor |
| Después del push | gitleaks en Actions | **No** | Todo, incluidas conexiones |

El reparto es incómodo: **lo que previene detecta poco, y lo que detecta todo
llega tarde.**

GitHub Actions se ejecuta *después* de que el commit esté en el servidor. Un job
en rojo no significa "no se subió", significa **"ya está subido, ve a revocarlo"**.
Su valor está en auditar el pasado, cubrir a quien no tenga el hook local, y
dejar constancia de cuándo entró cada cosa.

## Por qué no basta con lo que trae GitHub

El escaneo de secretos de GitHub busca **patrones de proveedores conocidos**:
claves de Google, tokens de AWS, de Stripe. Funciona bien con eso.

Pero una contraseña dentro de una cadena de conexión no tiene forma reconocible:

```
Data Source=servidor;Initial Catalog=basedatos;User=usuario;Password=xxxxxxx;
```

Es texto suelto. Ningún patrón de proveedor lo describe. Y en un proyecto .NET,
**esa es precisamente la forma que toma una fuga**: un `App.config`, un
`appsettings.json`, un `secrets.json`.

Por eso la configuración extiende las reglas por defecto con dos propias:

- `connection-string-password` — contraseñas dentro de cadenas de conexión
- `hardcoded-credential` — credenciales asignadas directamente en el código

## Afinar es la mitad del trabajo

Los números del proceso, sobre el conjunto de repositorios auditados:

```
reglas por defecto            →    3 hallazgos
+ reglas propias              →  119 hallazgos
+ exclusiones por ruta        →   26 hallazgos, todos reales
```

El primer intento se dejaba fuera la mayoría de las fugas reales. El segundo
encontraba de todo, pero **90 de los 119 eran fixtures de tests y ejemplos de
README**: contraseñas de mentira que están ahí a propósito.

Una herramienta que avisa 119 veces cuando 90 son ruido se desactiva en una
semana. Por eso la configuración excluye por ruta:

```toml
paths = [
  '''(?i)(^|/)tests?/''',
  '''(?i)Tests?\.(cs|java|js|ts|py)$''',
  '''(?i)\.md$''',
  '''(?i)\.example($|\.)''',
]
```

**Una alerta que se ignora es peor que no tener alerta**, porque da una falsa
sensación de cobertura.

## Cómo se comprueba que el escáner funciona

Un escaneo que no encuentra nada puede significar dos cosas: que el repositorio
está limpio, o que la configuración está rota. Para distinguirlas se usa un
control negativo: aplicar **la misma configuración** a un repositorio con fugas
conocidas y verificar que las encuentra.

FinanceTracker da cero. Esa misma configuración, sobre repositorios con
credenciales antiguas, da veintiséis. El cero es un cero de verdad.

## Detalles de la implementación

**`fetch-depth: 0`** — por defecto Actions descarga solo el último commit. Con
esto trae el historial entero, y el escaneo pasa a ser una auditoría continua en
vez de un guardia de la puerta.

**`--redact`** — sin esta opción, el secreto encontrado se escribe en el log de
la ejecución. En un repositorio público, esos logs los lee cualquiera. Sería
irónico que la herramienta anti-fugas publicase el secreto en su propio informe.

**Binario con versión fijada** en lugar de una acción de terceros. Menos
dependencias y menos superficie que pueda cambiar bajo los pies.

**Job en `ubuntu-latest`**, y sin `needs`. Arranca antes que cualquier otra
cosa, que es lo que quieres de un aviso de este tipo.

## La capa que sí previene: el hook `pre-commit`

gitleaks corre también en la máquina de desarrollo, antes de que el commit
exista. Es la única capa que evita de verdad que el secreto llegue a estar en un
commit.

Se instala **una sola vez para todos los repositorios**:

```bash
git config --global core.hooksPath ~/.githooks
```

Eso importa más de lo que parece. Los hooks viven normalmente en `.git/hooks/`,
que **no se copia al clonar**: instalados repositorio por repositorio, se pierden
en cuanto clonas de nuevo o mueves las carpetas. Con `core.hooksPath` es un solo
fichero que cubre lo que tienes hoy y lo que clones mañana.

El hook ejecuta `gitleaks git --staged`, que revisa solo lo preparado para
commitear y usa el `.gitleaks.toml` del repositorio en el que estés. La misma
versión de gitleaks y la misma configuración que el CI: un secreto que pase el
hook no puede sorprender después al pipeline.

### Un detalle que casi lo rompe en silencio

Git ejecuta los hooks en un **shell no interactivo**, que puede no cargar el
`/etc/profile` de Git Bash — que es justo el que añade `~/bin` al `PATH`.

El resultado habría sido el peor posible: `gitleaks version` funcionando al
escribirlo a mano, pero el hook sin encontrarlo y dejando pasar todos los
commits sin revisar. Una protección que crees tener y no tienes es peor que no
tener ninguna, porque dejas de mirar.

Por eso el hook busca el ejecutable en el `PATH` y, si no lo encuentra, en
`$HOME/bin` explícitamente.

### Sus límites, dichos claramente

- **Se salta** con `git commit --no-verify`.
- **Solo protege las máquinas donde lo instales**, porque vive en la
  configuración global de cada una, no en los repositorios.
- Si gitleaks no está instalado, avisa pero deja pasar. Es deliberado: bloquear
  commits en una máquina sin configurar haría git inservible, y el resultado
  sería que alguien quitase la configuración entera.

No es una barrera contra un atacante: es una red contra el despiste, que es lo
que causa la mayoría de estas fugas.
