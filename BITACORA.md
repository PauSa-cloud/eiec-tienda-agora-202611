# Bitácora del proyecto Tienda Ágora

> Este archivo es **tuyo**: complétalo en tu fork. Una entrada por semana, enlazando evidencia (PR, runs, capturas).

## Equipo

| Integrante | Usuario de GitHub | Rol en la semana actual |
|---|---|---|
| Paulina Zulen Sanchez Montes de Oca | [PauSa-cloud](https://github.com/PauSa-cloud) | Integración |

- Modalidad: individual
- Fork: https://github.com/PauSa-cloud/eiec-tienda-agora-202611
- Nube: Azure for Students (no) · AWS (activa: cuenta "PauSa", proveedor Amazon Web Services México; verificada en la consola de Administración de facturación y costos el 2026-12-06). El trabajo de las semanas 1 a 5 se hará en local.
- Convención de nombres: ramas, commits y PR empiezan por `PauSa-`.

## Diagnóstico de madurez

| Dimensión | Nivel sem 1 | Nivel sem 4 | Nivel sem 8 | Evidencia |
|---|---|---|---|---|
| Construcción e integración | 1 |  |  | [`ci.yml`](https://github.com/PauSa-cloud/eiec-tienda-agora-202611/blob/main/.github/workflows/ci.yml) ejecuta lint y pruebas en cada push y PR a `main`. Un ruleset protege `main` (exige PR y checks en verde, no permite borrar la rama ni hacer force push). El [run](https://github.com/PauSa-cloud/eiec-tienda-agora-202611/actions/runs/47709835009) tarda unos 30 s. No llega a 2 porque no se miden la duración ni la tasa de fallos. |
| Entornos y despliegue | 0 |  |  | Solo hay despliegue local con script: `make run` y `make docker-run` en el [`Makefile`](https://github.com/PauSa-cloud/eiec-tienda-agora-202611/blob/main/Makefile). `infra/` y `pipelines/` son plantillas que no usa ningún workflow activo. No hay staging ni producción. |
| Gestión de versiones | −1 |  |  | El repositorio no tiene ninguna etiqueta (`git tag` está vacío). La versión `0.1.0` está fija en el `Makefile` y en `app/version.py`. CI no publica ningún artefacto versionado, solo informes de pruebas. Fuera de Docker, `/version` devuelve el commit `local`. El mecanismo `APP_VERSION`/`GIT_SHA` existe, pero aún no se usa. |
| Pruebas | 1 |  |  | Hay pruebas unitarias y de API (`tests/unit`, `tests/api`, 30 pasan) que CI ejecuta en cada cambio y publica con informe JUnit y de cobertura ([`ci.yml`](https://github.com/PauSa-cloud/eiec-tienda-agora-202611/blob/main/.github/workflows/ci.yml)). No llega a 2 porque no hay umbral de cobertura que bloquee. Los smoke tests existen, pero están excluidos (`-m "not smoke"` en `pytest.ini`). |
| Configuración y datos | 0 |  |  | La configuración se lee de variables de entorno (`APP_ENV`, `FEATURE_*` en [`app/config.py`](https://github.com/PauSa-cloud/eiec-tienda-agora-202611/blob/main/app/config.py)) y `.env` está en `.gitignore`. No hay configuración definida por entorno ni gestión de secretos. El catálogo y los carritos están en memoria (`app/products.py`, `app/cart.py`), sin esquema ni persistencia. |

---

## Plantilla de entrada semanal

```markdown
### Semana N · AAAA-MM-DD
- Nivel alcanzado: base / intermedio / avanzado
- PR: <enlace>
- Run del pipeline: <enlace>
- Decisión técnica de la semana: qué decidimos, qué alternativa descartamos y por qué
- Un fallo que el pipeline nos detectó y cómo lo leímos
- Aprendizaje / duda para la sesión
```

## Semana 1

### Semana 1 · 2026-12-06
- Nivel alcanzado: avanzado (bisect, decisión de ramas y hook commit-msg)
- PR: [#1 PauSa-semana-01/registro](https://github.com/PauSa-cloud/eiec-tienda-agora-202611/pull/1)
- Run del pipeline: [CI - fase de commit sobre `main`, en verde](https://github.com/PauSa-cloud/eiec-tienda-agora-202611/actions/runs/47709835009)
- Entorno: WSL Ubuntu 24.04, Python 3.12.3, `.venv` local. `make lint test`: flake8 sin errores, 30 pruebas pasan (3 deseleccionadas por `pytest.ini`).
- Decisión técnica de la semana: trabajar solo en local (WSL) en lugar de Codespaces o la nube. Descarto Azure. Tengo una cuenta de AWS activa, que se usará en las semanas 6 y 7 de despliegue en la nube. No publico el ID de la cuenta en el repositorio porque el fork es público.
- Un fallo que el pipeline nos detectó y cómo lo leímos: ninguno esta semana; el primer run terminó en verde.
- Diagnóstico de madurez inicial (detalle en la tabla "Diagnóstico de madurez"): Construcción e integración 1 · Entornos y despliegue 0 · Gestión de versiones −1 · Pruebas 1 · Configuración y datos 0. Lo más débil es la gestión de versiones: no hay etiquetas ni artefacto versionado, así que no se sabría qué versión está desplegada.
- Aprendizaje: aprendí a hacer un fork, que no sabía cómo se hacía ni para qué servía. Es mi copia del repositorio del curso, donde trabajo y dejo la evidencia sin tocar el original (`upstream`). También usé `reset` por primera vez (`git bisect reset` y `git reset --soft HEAD~1`). Ya conocía las ramas y los commits, pero nunca había necesitado revertir nada, porque siempre hago cambios pequeños y los pruebo constantemente. El laboratorio de `git bisect` confirmó por qué esa costumbre funciona.
- Duda para la sesión: no tengo claro qué es un antipatrón ni cómo reconocer los del Tema 1 en Tienda Ágora.

#### Preguntas para reflexionar

- **¿Por qué el Tema 2 insiste en versionar también scripts, configuración y pruebas?** Porque el sistema no es solo el código de `app/`. Cómo se construye, cómo se prueba y cómo se configura también decide si funciona. Esta semana lo vi en mi propio fork:
  - Las pruebas versionadas (`tests/`) permiten que CI compruebe cada cambio igual que en mi máquina.
  - El script del laboratorio (`scripts/lab_bisect.sh`) genera siempre el mismo escenario.
  - El hook `commit-msg` está en `scripts/hooks/` y no solo en `.git/hooks`, para que no se pierda al volver a clonar.

  Si algo de esto vive fuera del repositorio, no se puede reproducir ni saber qué versión se usó. El repositorio debe ser la única fuente de verdad.
- **¿Qué antipatrones del Tema 1 tiene Tienda Ágora hoy?** Pendiente: lo llevo como duda a la sesión.

#### Nivel avanzado

- Decisión de flujo de ramas: [`docs/decisiones/0001-flujo-de-ramas.md`](docs/decisiones/0001-flujo-de-ramas.md). Uso desarrollo basado en tronco con ramas cortas `PauSa-semana-NN/tema` y PR con CI en verde. Descarto GitFlow.
- Hook `commit-msg` versionado en [`scripts/hooks/commit-msg`](scripts/hooks/commit-msg). Exige que la primera línea empiece por `PauSa-` y tenga al menos 10 caracteres después del prefijo; permite `Merge`, `Revert`, `fixup!` y `squash!`. Se instala con `git config core.hooksPath scripts/hooks`. Lo probé con estos mensajes:
  - "arregla cosas": rechazado, falta el prefijo.
  - "PauSa-fix": rechazado, demasiado corto.
  - "PauSa-semana-01: mensaje correcto": aceptado.

#### Nivel intermedio · Laboratorio de *diff debugging* con `git bisect`

Comandos (en WSL, con `python3`):

```bash
bash scripts/lab_bisect.sh /tmp/lab-bisect
cd /tmp/lab-bisect
git bisect start HEAD v1.0
git bisect run python3 check.py
git bisect reset
```

Resultado: entre `v1.0` y `HEAD` había 7 commits, y `git bisect run` encontró el culpable probando solo 3 (`2093235` OK → `5c74e93` ROTO → `bf2dc97` ROTO).

También lo repetí a mano, marcando cada paso con `git bisect good` o `git bisect bad` después de ejecutar `python3 check.py` (en un laboratorio regenerado, con otros hashes): `6df9a12 Renombra variable interna` OK → `good`, `5115473 Mejora mensaje de check` ROTO → `bad`, `d88e96c Refactoriza el cálculo del subtotal` ROTO → `bad`. Git dio `d88e96c` como *first bad commit*: el mismo mensaje y el mismo diff que en la búsqueda automática.

- **¿Qué commit introdujo el error?** El commit `bf2dc97` "Refactoriza el cálculo del subtotal". El hash cambia cada vez que se regenera el laboratorio. Ese commit aplica el descuento dos veces:

  ```diff
  -    return round(sum(precios) * (1 - descuento), 2)
  +    subtotal = sum(precios) * (1 - descuento)
  +    return round(subtotal * (1 - descuento), 2)
  ```

  Con un descuento del 10 %, `total([100], 0.1)` devuelve 81 en lugar de 90.
- **¿Por qué su mensaje no ayudaba?** "Refactoriza" promete que el comportamiento no cambia, así que nadie revisaría ese commit buscando un error de cálculo. Además el mensaje no menciona el descuento, que es justo lo que cambió. Revisando el historial a mano, se habría descartado ese commit de los primeros.
- **¿Cómo cambiaría la búsqueda con un solo commit gigante?** `git bisect` se quedaría en un paso y diría "el culpable es el commit gigante", lo cual ya sabíamos. El error seguiría escondido entre todos los cambios de ese commit y habría que buscarlo a mano. Con commits pequeños, cada paso de la búsqueda descarta la mitad de los candidatos (7 commits se resuelven en 3 pasos, unos 1000 en 10), y el commit que se encuentra es tan pequeño que el error se ve en el diff.


## Semana 2

## Semana 3

## Semana 4 · Retrospectiva del bloque I

## Semana 5

## Semana 6

## Semana 7 · Entrega continua en la nube

## Semana 8 · Diagnóstico final, retrospectiva y limpieza de nube (opcional, antes del examen)
