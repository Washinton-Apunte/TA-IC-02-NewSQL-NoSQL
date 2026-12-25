# TA-IC-02 — FORM — Investigación individual: NewSQL frente a NoSQL

**Universidad:** Universidad Técnica Estatal de Quevedo

**Facultad:** Facultad de Ciencias de la Computación

**Carrera:** Software

**Asignatura:** Aplicaciones Distribuidas (ISR-701)

**Nivel y paralelo:** Séptimo nivel, paralelo B

**Período:** SPA 2026-2027

**Docente:** Gleiston C. Guerrero-Ulloa, PhD

**Estudiante:** Washington German Apunte Pazmiño

## Descripción

En este trabajo comparo CockroachDB y Cassandra para analizar sus diferencias y límites en sistemas distribuidos. Para evaluarlo de forma ordenada, uso una tabla comparativa con siete criterios. La idea es tener una referencia clara para decidir cuál de las dos usaría en el Sistema de Registro de Eventos Interculturales (SREI), el PFC de mi equipo.

## Cómo compilar

Para compilar el documento se necesita tener instalado MiKTeX (o TeX Live) con `biber`, y ejecutar estos comandos desde la raíz del repositorio:

```
cd documento
pdflatex TA-IC-02-Apunte
biber TA-IC-02-Apunte
pdflatex TA-IC-02-Apunte
pdflatex TA-IC-02-Apunte
```