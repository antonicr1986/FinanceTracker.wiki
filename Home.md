# FinanceTracker

API REST para el seguimiento de finanzas personales, construida con .NET 8,
Entity Framework Core y SQL Server.

Este proyecto forma parte de mi portfolio como desarrollador .NET en transición
a DevOps. El código resuelve un problema sencillo a propósito —categorías,
transacciones y presupuestos— para que el interés esté en **cómo está
construido, desplegado y protegido**, no en la complejidad del dominio.

## Qué encontrarás aquí

Esta wiki no repite el [README](https://github.com/antonicr1986/FinanceTracker).
El README explica qué es el proyecto y cómo ejecutarlo; aquí se explica **por qué
está hecho así**: qué alternativas había en cada punto, cuál se eligió y a cambio
de qué.

| Página | De qué trata |
|---|---|
| [Arquitectura](Arquitectura) | Las capas, la dirección de dependencias y dónde se rompe la teoría |
| [Pipeline CI/CD](Pipeline-CI-CD) | El pipeline paso a paso y por qué cada pieza está donde está |
| [Decisiones técnicas](Decisiones-tecnicas) | Las decisiones de diseño con su contexto y su precio |
| [Seguridad](Seguridad) | Escaneo de secretos, y por qué las reglas por defecto no bastaban |

## Estado actual

- API funcional con autenticación JWT y 43 tests automatizados
- Contenedorizada, con SQL Server, mediante Docker Compose
- Pipeline que compila, prueba y publica la imagen en GitHub Container Registry
- Imágenes etiquetadas por commit, lo que permite desplegar o revertir cualquier versión
- Escaneo de secretos sobre todo el historial en cada push

Lo que **no** tiene todavía: despliegue automático. Hoy el pipeline produce un
artefacto listo para desplegar, pero es una persona quien lo levanta. Cerrar ese
hueco es el siguiente paso.
