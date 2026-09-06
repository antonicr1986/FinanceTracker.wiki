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

## Lo que falta

El **hook `pre-commit`**: gitleaks corriendo en la máquina de desarrollo antes de
que el commit exista siquiera. Es la única capa que evita de verdad que el
secreto llegue a estar en un commit.

Tiene sus límites —solo funciona donde lo instales, y se salta con
`--no-verify`— pero no es una barrera contra un atacante: es una red contra el
despiste, que es lo que causa la mayoría de estas fugas.
