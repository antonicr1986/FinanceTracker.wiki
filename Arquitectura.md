# Arquitectura

La solución se reparte en cinco proyectos:

```
FinanceTracker.Api              Controladores REST, autenticación, arranque
FinanceTracker.Application      DTOs, interfaces y contratos
FinanceTracker.Domain           Entidades y enums. El núcleo
FinanceTracker.Infraestructure  EF Core, migraciones e implementación de servicios
FinanceTracker.Tests            Tests con xUnit y EF Core InMemory
```

## Dirección de las dependencias

Es lo único que de verdad define una arquitectura por capas. Las flechas van
así:

```
        Api
       ↙   ↘
Application → Infrastructure
       ↘   ↙
       Domain
        (no depende de nada)
```

**`Domain` no referencia a nadie.** Esa es la regla que sostiene todo lo demás:
las entidades del negocio no saben que existe una base de datos, ni una API, ni
Entity Framework. Se pueden compilar, leer y razonar por separado.

`Api` referencia a `Infrastructure` únicamente para registrar las
implementaciones en el contenedor de dependencias al arrancar. Los controladores
solo conocen las interfaces de `Application`.

## Dónde se rompe la teoría

En una arquitectura por capas de manual, la lógica de aplicación vive en la capa
`Application` e `Infrastructure` contiene solo lo que habla con el exterior:
base de datos, ficheros, correo.

Aquí no es así:

```
FinanceTracker.Infraestructure/Services/
  ├── TransactionService.cs   ← "el tipo de la transacción debe coincidir
  ├── BudgetService.cs           con el tipo de la categoría"
  └── CategoryService.cs      ← "no se puede borrar una categoría que tiene
                                 transacciones asociadas"
```

Esas son **reglas de negocio, y están en la capa de infraestructura**.
`Application` se quedó con los DTOs y las interfaces.

### Por qué

En un proyecto de este tamaño, separar la lógica de aplicación del acceso a
datos habría significado una capa de indirección más: servicios en `Application`
que llaman a repositorios en `Infrastructure`, con sus interfaces y sus mapeos.
Para tres entidades y un puñado de reglas, eso es más ceremonia que beneficio.

### Lo que cuesta

Conviene ser honesto sobre el precio, porque lo tiene:

- **Las reglas de negocio están acopladas a EF Core.** No se pueden probar sin
  un `DbContext`, aunque sea el proveedor InMemory. Se ve en los tests: todos
  montan un contexto para verificar reglas que en teoría no necesitan una base
  de datos.
- **Cambiar de ORM obligaría a tocar la lógica de negocio**, no solo la capa de
  datos. Es justo lo que la separación pretende evitar.
- **La frontera se difumina con el crecimiento.** Mientras haya tres servicios se
  sostiene; con quince, `Infrastructure` se convierte en un cajón de sastre.

### Cuándo lo cambiaría

Si el proyecto creciera, movería la lógica a `Application` detrás de interfaces
de repositorio, dejando en `Infrastructure` solo su implementación con EF Core.
No lo he hecho porque hoy no hay dolor que lo justifique, y refactorizar sin
dolor es una forma cara de no hacer nada.

## Sobre el nombre de la carpeta

`FinanceTracker.Infraestructure` está escrito con la grafía castellana, mientras
que el ensamblado se llama `FinanceTracker.Infrastructure`. Es una errata
temprana que quedó fijada: renombrar la carpeta rompería las rutas del `.sln`,
de los `.csproj` y del `Dockerfile` a cambio de nada. Se queda documentada aquí,
que es más útil que arreglarla.
