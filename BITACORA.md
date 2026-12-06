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
| Construcción e integración |  |  |  |  |
| Entornos y despliegue |  |  |  |  |
| Gestión de versiones |  |  |  |  |
| Pruebas |  |  |  |  |
| Configuración y datos |  |  |  |  |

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
- Diagnóstico de madurez inicial: ver la tabla "Diagnóstico de madurez" (columna "Nivel sem 1").
- Aprendizaje / duda para la sesión: (pendiente)

## Semana 2

## Semana 3

## Semana 4 · Retrospectiva del bloque I

## Semana 5

## Semana 6

## Semana 7 · Entrega continua en la nube

## Semana 8 · Diagnóstico final, retrospectiva y limpieza de nube (opcional, antes del examen)
