# Bitácora del proyecto Tienda Ágora

> Este archivo es **tuyo**: complétalo en tu fork. Una entrada por semana, enlazando evidencia (PR, runs, capturas).

## Equipo

| Integrante | Usuario de GitHub | Rol en la semana actual |
|---|---|---|
| Paulina Zulen Sanchez Montes de Oca | [PauSa-cloud](https://github.com/PauSa-cloud) | Integración |

- Modalidad: individual
- Fork: https://github.com/PauSa-cloud/eiec-tienda-agora-202611
- Nube: Azure for Students (no) · AWS Educate (no). Decisión: todo el trabajo se hará en local.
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
- Nivel alcanzado: base (en curso)
- PR: [#1 PauSa-semana-01/registro](https://github.com/PauSa-cloud/eiec-tienda-agora-202611/pull/1)
- Run del pipeline: [CI - fase de commit sobre `main`, en verde](https://github.com/PauSa-cloud/eiec-tienda-agora-202611/actions/runs/47709835009)
- Entorno: WSL Ubuntu 24.04, Python 3.12.3, `.venv` local. `make lint test`: flake8 sin errores, 30 pruebas pasan (3 deseleccionadas por `pytest.ini`).
- Decisión técnica de la semana: trabajar solo en local (WSL) en lugar de Codespaces o la nube. Descarto Azure y AWS: no doy de alta las cuentas y haré las prácticas de despliegue en local.
- Un fallo que el pipeline nos detectó y cómo lo leímos: ninguno esta semana; el primer run terminó en verde.
- Diagnóstico de madurez inicial (detalle en la tabla "Diagnóstico de madurez"): Construcción e integración 1 · Entornos y despliegue 0 · Gestión de versiones −1 · Pruebas 1 · Configuración y datos 0. Lo más débil es la gestión de versiones: no hay etiquetas ni artefacto versionado, así que no se sabría qué versión está desplegada.
- Aprendizaje / duda para la sesión: (pendiente)

## Semana 2

## Semana 3

## Semana 4 · Retrospectiva del bloque I

## Semana 5

## Semana 6

## Semana 7 · Entrega continua en la nube

## Semana 8 · Diagnóstico final, retrospectiva y limpieza de nube (opcional, antes del examen)
