# 0001 · Flujo de ramas

- Estado: aceptada
- Fecha: 2026-12-06
- Autora: Paulina Zulen Sanchez Montes de Oca (PauSa-cloud)

## Contexto

Trabajo de forma individual en un fork de Tienda Ágora. `main` ya está protegida con un ruleset: exige PR y que el check "CI - fase de commit" esté en verde, y no permite borrar la rama ni hacer force push. CI tarda unos 30 s. El curso pide un cambio visible por semana y evidencia en PR.

## Decisión

Uso **desarrollo basado en tronco con ramas cortas**:

1. `main` es la única rama de larga duración y debe estar siempre en verde y lista para entregarse.
2. Cada cambio se hace en una rama corta que sale de `main` y se llama `PauSa-semana-NN/tema`, por ejemplo `PauSa-semana-01/registro`.
3. Cada rama entra en `main` por un PR con CI en verde. No hay commits directos a `main`.
4. Las ramas viven como mucho unos días y se borran al fusionar.
5. Los mensajes de commit y los títulos de PR empiezan por `PauSa-` y describen el cambio. Un hook `commit-msg` lo comprueba (`scripts/hooks/commit-msg`).
6. Las versiones se marcan con etiquetas en `main` (`vX.Y.Z`) cuando se empiecen a publicar artefactos.

## Alternativas descartadas

- **GitFlow** (`develop`, `release/*`, `hotfix/*`): está pensado para varios equipos y para versiones planificadas. Trabajando sola, añade fusiones y ramas que mantener sin ningún beneficio, y retrasa la integración, que es lo contrario de lo que busca la integración continua.
- **Commits directos a `main`**: son más rápidos, pero se saltan la revisión de CI antes de integrar y no dejan un PR como evidencia. Además, el ruleset ya lo impide.

## Consecuencias

- Cada cambio queda trazado a un PR y a un run de CI en verde.
- Los commits pequeños hacen que `git bisect` encuentre errores en pocos pasos (ver el laboratorio de la semana 1 en `BITACORA.md`).
- Si dos PR dependen uno del otro, se fusionan en orden y con *merge commit* para evitar conflictos.
- Esta decisión se revisará en la semana 2.
