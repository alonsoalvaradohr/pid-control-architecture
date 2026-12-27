# PID Control Architecture

**Control PID 2-DOF · diseño y validación computacional**

**Estado:** Dossier publicado; Gate 4 en revisión y aprobación humana pendiente. · `TATTO-05`

[Atlas de ingeniería visual](https://github.com/alonsoalvaradohr/engineering-visual-atlas) · [Objetivo](GOAL.md) · [Plan](PLAN.md)

![Comparativa de validación PID](figures/validation_pid_benchmarks.png)

[Dossier PDF](main.pdf) · [Arquitectura vectorial PID](figures/tikz/master_pid_architecture.pdf) · [Fuente del dossier](main.tex)

## 1. Alcance

Dossier técnico completo, autocontenido y verificable sobre la arquitectura universal de control PID 2-DOF, filtro derivativo causal, anti-windup por *back-calculation*, discretización bilineal de Tustin, sintonización analítica (Ziegler–Nichols, Tyreus–Luyben, IMC, SIMC) y validación cruzada en Python (`DOP853` + Tustin) y MATLAB núcleo R2026b (`ode45` + Tustin).

## 2. Estándares Aplicados

- **Motor documental:** LuaLaTeX modular (`main.tex` → `main.pdf`) con patrón `wrapper + body` y embebido ISO 32000-1 (`embedfile` con preservación literal de `_`).
- **Síntesis gráfica:** TikZ `standalone` monocromático y ortogonal Manhattan (`figures/tikz/master_pid_architecture.pdf`) con capas PGF aisladas (`chassis`, `background`, `main`, `foreground`), más figura editorial 300 dpi (`figures/validation_pid_benchmarks.png`).
- **Validación computacional:** Scripts ejecutables en `simulations/python/` y `simulations/matlab/` (sin *toolboxes* opcionales), correspondencia 1:1 con Tablas 4.1–4.4 del dossier.
- **Rigor paramétrico:** Formulación 100 % simbólica/agnóstica en teoría y figuras canónicas; valores concretos confinados a `simulations/` y Capítulo 4.

## 3. Estructura del Proyecto

```text
05_diagrama_control_pid/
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

---

**Licencia:** [licencia publicada del Atlas (CERN-OHL-S-2.0)](https://github.com/alonsoalvaradohr/engineering-visual-atlas/blob/main/LICENSE). Este repositorio independiente no incorpora actualmente un archivo `LICENSE` propio; el enlace no amplía por sí mismo los permisos de reutilización.
