# Bitácora del proyecto Tienda Ágora

> Este archivo es **tuyo**: complétalo en tu fork. Una entrada por semana, enlazando evidencia (PR, runs, capturas).

## Equipo

| Integrante | Usuario de GitHub | Rol en la semana actual |
|---|---|---|
|  |  |  |

- Modalidad: individual
- Fork: [https://github.com/USUARIO/eiec-tienda-agora-202611](https://github.com/elychart-glo/eiec-tienda-agora-202611)
- Nube: Azure for Students (activa) · AWS Educate (activa)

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

- Nivel alcanzado: base
- PR: Pendiente de creación.
- Run del pipeline: CI - fase de commit, ejecución exitosa.
- Decisión técnica de la semana:  Utilizar un entorno virtual de Python para aislar las dependencias del proyecto y ejecutar la API mediante Uvicorn.
- Alternativa descartada: Instalar GNU Make en Windows, ya que fue posible iniciar la aplicación directamente desde PowerShell.
- Un fallo que el pipeline nos detectó y cómo lo leímos: Inicialmente no fue posible ejecutar el comando make run porque GNU Make no estaba instalado.    --Posteriormente, Python no encontraba el módulo Uvicorn porque se estaba utilizando el intérprete global.
- Solución aplicada: Se activó el entorno virtual .venv y se ejecutó la aplicación utilizando python -m uvicorn app.main:app --reload.
- Evidencia: API iniciada correctamente, documentación disponible en /docs y workflow de integración continua ejecutado satisfactoriamente.

- Aprendizaje: Comprender la importancia de los entornos virtuales, la automatización de pruebas y la integración continua mediante GitHub Actions.
- Duda para la sesión: Identificar las mejores prácticas para automatizar pruebas y despliegues en diferentes entornos.

## Semana 2

## Semana 3

## Semana 4 · Retrospectiva del bloque I

## Semana 5

## Semana 6

## Semana 7 · Entrega continua en la nube

## Semana 8 · Diagnóstico final, retrospectiva y limpieza de nube (opcional, antes del examen)
