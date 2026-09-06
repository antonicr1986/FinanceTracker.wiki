# Decisiones técnicas

Cada decisión con su contexto, lo que se descartó y el precio que se paga. Las
decisiones sin precio suelen ser decisiones mal entendidas.

---

## 1. Las migraciones se aplican al arrancar la API

**Contexto.** La aplicación se despliega contra un contenedor de SQL Server
vacío. Sin esquema, la API arranca pero todos los endpoints fallan con
`Invalid object name 'Transactions'`.

**Alternativas.** Aplicarlas en un paso propio del pipeline
(`dotnet ef database update`) antes de desplegar.

**Elección.** En `Program.cs`, al arrancar:

```csharp
using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    db.Database.Migrate();
}
```

**Por qué.** La imagen queda autosuficiente: quien haga `docker compose up`
tiene la aplicación funcionando sin pasos adicionales. Para un proyecto de un
solo contenedor es lo habitual y lo más simple de explicar.

**Lo que cuesta.** Con varias réplicas, todas intentarían migrar a la vez y
habría carreras. Además la aplicación necesita permisos DDL en producción, que
es más de lo que debería tener. Si esto creciera, el paso saldría al pipeline.

---

## 2. Swagger está activo siempre, no solo en desarrollo

**Contexto.** La plantilla de .NET monta Swagger dentro de
`if (app.Environment.IsDevelopment())`. En el contenedor, `ASPNETCORE_ENVIRONMENT`
no está definido, así que .NET asume `Production` y **Swagger no se monta**. El
README prometía Swagger en `localhost:8080/swagger`, y eso devolvía un 404.

**Alternativas.** Definir `ASPNETCORE_ENVIRONMENT=Development` en el compose
—una mentira que además activa páginas de error detalladas—, o condicionarlo a
una variable propia.

**Elección.** Quitar la condición.

**Por qué.** En un proyecto de portfolio, **Swagger es la demostración**:
cualquiera levanta la imagen y prueba la API en el navegador sin escribir una
sola petición a mano.

**Lo que cuesta.** En una API real no querrías exponer públicamente toda la
superficie de tu API. Ahí lo correcto sería condicionarlo a una variable de
configuración.

---

## 3. Etiquetar las imágenes por SHA de commit

**Contexto.** Hay que poder desplegar una versión concreta y volver a una
anterior.

**Alternativas.** Confiar en `latest`.

**Elección.** Publicar ambas: `sha-<commit>` y `latest`, pero **desplegar
siempre por SHA**.

**Por qué.** `latest` es mutable, y Docker no vuelve a consultar el registro si
ya tiene localmente una imagen con ese nombre. Eso produce el escenario en que
crees haber desplegado un arreglo y sigue corriendo la versión antigua.

**Lo que cuesta.** Los comandos son más largos y hay que saber qué SHA quieres.
A cambio, "esto es exactamente lo que hay en producción" deja de ser una
suposición.

Está desarrollado en [Pipeline CI/CD](Pipeline-CI-CD).

---

## 4. Los commits de documentación no lanzan el pipeline

**Contexto.** Corregir una errata del README compilaba, ejecutaba 43 tests y
publicaba una imagen byte a byte idéntica a la anterior.

**Alternativas.** Dejarlo así, para que todo commit tenga su imagen.

**Elección.** `paths-ignore` para `**.md`, `LICENSE`, `.gitignore` y
`.gitattributes`.

**Lo que cuesta.** Se pierde la garantía de que **todo** commit de `master`
tenga imagen publicada. Un commit de solo documentación no genera etiqueta.

---

## 5. Un fichero de compose distinto para producción

**Contexto.** El `docker-compose.yml` de desarrollo construye desde el código
(`build: .`), no persiste la base de datos y expone el puerto 1433.

**Elección.** Un `docker-compose.prod.yml` aparte que consume la imagen
publicada.

Diferencias, y el motivo de cada una:

| Cambio | Por qué |
|---|---|
| `image:` en lugar de `build:` | Consume el artefacto del pipeline; no necesita el código fuente |
| Volumen con nombre para la BD | Los datos sobreviven a `docker compose down` |
| Healthcheck en SQL Server | La API no arranca hasta que la base acepta conexiones |
| Puerto 1433 sin exponer | La base de datos solo es accesible desde la red interna |
| `IMAGE_TAG` parametrizable | Permite desplegar y revertir por SHA |

El healthcheck sustituye a un `restart: on-failure` que dejaba a la API
estrellarse dos o tres veces mientras SQL Server arrancaba. Funcionaba, pero por
insistencia, no por diseño.

---

## 6. La lógica de negocio vive en Infrastructure

Es la decisión más discutible del proyecto y está explicada, con su precio y con
las condiciones en que la cambiaría, en [Arquitectura](Arquitectura).

---

## 7. Documentar las fugas antiguas en vez de reescribir el historial

**Contexto.** El escaneo de secretos encuentra credenciales en commits
antiguos. No se pueden borrar sin reescribir el historial.

**Elección.** Registrarlas en `.gitleaksignore` con qué eran y qué se hizo.

**Por qué.** Un pipeline permanentemente en rojo deja de leerse, y entonces una
fuga nueva pasa desapercibida entre las viejas.

**Lo que cuesta.** Las credenciales siguen en el historial. Solo es aceptable
porque están revocadas: el arreglo real fue revocarlas, no ocultarlas.

Desarrollado en [Seguridad](Seguridad).
