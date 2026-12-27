<div align="center">

# PID Control Architecture
### Arquitectura universal PID de 2 grados de libertad con anti-windup

[![Dossier](https://img.shields.io/badge/Dossier-26_paginas-005596?style=for-the-badge)](main.pdf)
[![LaTeX](https://img.shields.io/badge/LaTeX-TikZ-479A5F?style=for-the-badge&logo=latex)](figures/tikz/master_pid_architecture.tex)
[![Python](https://img.shields.io/badge/Validacion-Python-3776AB?style=for-the-badge&logo=python)](simulations/python/)
[![MATLAB](https://img.shields.io/badge/Validacion-MATLAB-E1672A?style=for-the-badge)](simulations/matlab/)
[![Estado](https://img.shields.io/badge/Revision-final_pendiente-64748B?style=for-the-badge)](PLAN.md)

**De la formulación continua y discreta al control de plantas con saturación, perturbaciones y ruido de medición.**

[Atlas de ingeniería](https://github.com/alonsoalvaradohr/engineering-visual-atlas) · [Objetivo](GOAL.md) · [Plan](PLAN.md) · [Dossier completo](main.pdf)

</div>

---

## Vista previa del esquema maestro

<div align="center">

[![Arquitectura universal PID 2-DOF con filtro causal, anti-windup, saturación y planta genérica: Figura 3.1 original](docs/visual/main-p19-figure-3-1.png)](main.pdf#page=19)

*Figura 3.1, página 19 de 26 del dossier compilado original.*

[PDF vectorial](figures/tikz/master_pid_architecture.pdf) · [Fuente TikZ](figures/tikz/master_pid_architecture.tex)

</div>

## Arquitectura funcional

El esquema maestro integra consigna, ponderación de referencia, acción proporcional, integral y derivativa filtrada, saturación del actuador, planta, sensor y realimentación de anti-windup. El diagrama siguiente es únicamente un mapa de navegación conceptual; las ecuaciones exactas y las convenciones de signo están en la Figura 3.1.

~~~mermaid
flowchart LR
    R["Consigna"] --> PID["PID 2-DOF: P, I, D filtrada"]
    PID --> S["Saturación del actuador"]
    S --> P["Planta"]
    P --> M["Sensor + ruido"]
    M --> PID
    S --> AW["Anti-windup: diferencia entre entrada y salida de saturación"]
    PID --> AW
    AW --> PID
    classDef c fill:#1e293b,stroke:#3b82f6,color:#f8fafc
    classDef p fill:#0f172a,stroke:#10b981,color:#f8fafc
    classDef a fill:#312e81,stroke:#a855f7,color:#f8fafc
    class PID c
    class S,P,M p
    class AW a
~~~

---

## Validación computacional documentada

<div align="center">

[![Figura 4.1 original: ensayos del controlador PID 2-DOF sobre cuatro plantas](figures/validation_pid_benchmarks.png)](main.pdf#page=21)

*Figura 4.1, página 21 de 26: evidencia gráfica publicada del dossier.*

</div>

| Motor | Fuente | Métricas publicadas |
| :--- | :--- | :--- |
| Python | [Simulación](simulations/python/validate_pid_agnostic.py) | [JSON](simulations/python/results_metrics.json) |
| MATLAB | [Simulación](simulations/matlab/validate_pid_agnostic.m) | [JSON](simulations/matlab/results_metrics_matlab.json) |

No se ejecutaron simulaciones nuevas ni se modificaron los resultados técnicos para esta portada.

## 1. Alcance

Dossier técnico completo, autocontenido y verificable sobre la arquitectura universal de control PID 2-DOF, filtro derivativo causal, anti-windup por *back-calculation*, discretización bilineal de Tustin, sintonización analítica (Ziegler–Nichols, Tyreus–Luyben, IMC, SIMC) y validación cruzada en Python (`DOP853` + Tustin) y MATLAB núcleo R2026b (`ode45` + Tustin).

## 2. Estándares Aplicados

- **Motor documental:** LuaLaTeX modular (`main.tex` → `main.pdf`) con patrón `wrapper + body` y embebido ISO 32000-1 (`embedfile` con preservación literal de `_`).
- **Síntesis gráfica:** TikZ `standalone` monocromático y ortogonal Manhattan (`figures/tikz/master_pid_architecture.pdf`) con capas PGF aisladas (`chassis`, `background`, `main`, `foreground`), más figura editorial 300 dpi (`figures/validation_pid_benchmarks.png`).
- **Validación computacional:** Scripts ejecutables en `simulations/python/` y `simulations/matlab/` (sin *toolboxes* opcionales), correspondencia 1:1 con Tablas 4.1–4.4 del dossier.
- **Rigor paramétrico:** Formulación 100 % simbólica/agnóstica en teoría y figuras canónicas; valores concretos confinados a `simulations/` y Capítulo 4.

## 3. Estructura del Proyecto

```text
pid-control-architecture/
├── README.md          # Esta ficha del proyecto
├── GOAL.md            # Meta, criterios verificables y restricciones
├── PLAN.md            # Plan táctico de capítulos y Phase Gates
├── KnowledgeBase/     # 12 fuentes primarias verificadas y síntesis teórica
├── preamble/          # Preámbulos modulares LaTeX (packages, tikz_styles, macros)
├── chapters/          # Capítulos 1–4 (patrón wrapper + body)
├── appendices/        # Apéndice A y modelos embebidos ISO 32000-1
├── figures/           # Figura editorial y subcarpeta tikz/ standalone
├── simulations/       # Gemelos digitales verificables (matlab/, python/)
└── attachments/       # Directorio reservado para entregables consolidados
```

## Reproducción

Compilar `main.tex` desde la raíz con LuaLaTeX y ejecutar los modelos independientes en `simulations/python/` y `simulations/matlab/` conforme al plan. La aceptación final exige regenerar y comparar resultados y adjuntos del dossier; un PDF publicado no es certificación.


## Estado y continuidad

- [x] Dossier compilado y publicado (26 páginas).
- [x] Arquitectura y gráfica de validación originales visibles en la portada.
- [ ] Gate 4 y aprobación humana final pendientes.

<details>
<summary>Procedencia del esquema maestro</summary>

Rasterización de la página física 19 de main.pdf, a 180 dpi. SHA-256 del PDF original: 83100b63e34d00e4335ffe8854eedf478c33dadbd78d8bbae8b89e72412ee9b5. La Figura 4.1 usa el PNG original de validación del repositorio. No se modificaron ecuaciones, simulaciones, fuentes ni PDF.

</details>

---

## Contribuciones y comunidad

[Guía de contribución](CONTRIBUTING.md) · [Código de conducta](CODE_OF_CONDUCT.md) · [Citación del repositorio](CITATION.cff)

Las sugerencias y revisiones documentadas son bienvenidas mediante issues y pull requests. No se considera aceptado un cambio hasta satisfacer los criterios del proyecto.


**Referencias técnicas:** [catálogo de fuentes primarias](KnowledgeBase/CATALOG_PRIMARY_SOURCES.md) y [plan de validación](PLAN.md). Los estándares descritos son los documentados en el proyecto, no una certificación independiente.


## Licencia y citación

[Licencia CERN-OHL-S-2.0 del proyecto de referencia original](https://github.com/alonsoalvaradohr/linear-regulated-power-supply/blob/v1.0.0/LICENSE). Este repositorio independiente no incorpora actualmente un archivo LICENSE propio; el enlace no amplía por sí mismo los permisos de reutilización.

<div align="center">
<sub>Alonso Alvarado Hernández · Ingeniería, documentación y reproducibilidad.</sub>
</div>
