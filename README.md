# 🎓 Sistema Difuso para Evaluación de Prioridad de Beca

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)
![Scikit-Fuzzy](https://img.shields.io/badge/Scikit--Fuzzy-0.5-purple)
![NumPy](https://img.shields.io/badge/NumPy-1.26-013243?logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.2-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.9-11557c)

Proyecto de laboratorio del curso de **Sistemas Inteligentes** (Tercera Unidad) — **Escuela Profesional de Ingeniería de Sistemas, Universidad César Vallejo**.  
Implementa un sistema experto basado en **Lógica Difusa (Inferencia de Mamdani)** con Python y `scikit-fuzzy` para evaluar y recomendar la prioridad de asignación de becas universitarias.

---

## 📋 Descripción del Caso y Variables Lingüísticas

El comité universitario requiere apoyar la toma de decisiones evaluando múltiples dimensiones del estudiante en lugar de aplicar cortes binarios rígidos.

| Variable | Tipo | Universo de Discurso | Conjuntos Difusos | Funciones de Pertenencia |
| :--- | :---: | :---: | :--- | :--- |
| **`promedio`** | Entrada | `[0, 20]` | `bajo`, `medio`, `alto` | Trapezoidal y Triangular |
| **`asistencia`** | Entrada | `[0, 100]` | `baja`, `media`, `alta` | Trapezoidal y Triangular |
| **`participacion`** | Entrada | `[0, 10]` | `baja`, `media`, `alta` | Trapezoidal y Triangular |
| **`situacion_economica`** *(MIT)* | Entrada | `[0, 10]` | `baja`, `media`, `alta` | Trapezoidal y Triangular |
| **`prioridad_beca`** | Salida | `[0, 100]` | `baja`, `media`, `alta` | Trapezoidal y Triangular |

---

## ⚙️ Arquitectura del Sistema Difuso

1. **Fuzzificación:** Conversión de métricas exactas del estudiante mediante `fuzz.interp_membership`.
2. **Base de Conocimiento:** 10 reglas difusas base (`ctrl.Rule`) ampliadas a **15 reglas** con el criterio socioeconómico.
3. **Motor de Inferencia:** Evaluación tipo Mamdani mediante `ctrl.ControlSystem`.
4. **Defuzzificación:** Cálculo del centroide (`ControlSystemSimulation`) para obtener el puntaje final (`0` a `100`).

---

## 📊 Resultados Obtenidos (Comparativa Difusa vs. Regla Rígida)

| Promedio | Asistencia | Participación | Score Difuso | Categoría Difusa | Regla Rígida Clásica |
| :---: | :---: | :---: | :---: | :--- | :--- |
| `19` | `95` | `9` | `85.95` | Alta prioridad | Alta prioridad |
| `16` | `85` | `7` | `69.14` | Prioridad media | Alta prioridad |
| `13` | `78` | `6` | `55.00` | Prioridad media | No alta prioridad |
| `18` | `70` | `5` | `83.92` | Alta prioridad | No alta prioridad |
| `9` | `45` | `2` | `19.31` | Baja prioridad | No alta prioridad |

---

## 🏆 Reto MIT: Impacto de la Situación Económica

Se incorporó la variable `situacion_economica` (`0` = extrema necesidad, `10` = alta solvencia) con 5 reglas adicionales para evaluar equidad en la asignación:

- **Equidad técnica:** Dos estudiantes con idéntico perfil académico (`16, 85, 7`) pasan de empatar en `69.14` a diferenciarse según su necesidad financiera (`~76.8` para vulnerabilidad alta vs. `~54.2` para solvencia alta).
- **Justificación ética:** Combina el mérito académico con la justicia distributiva, evitando que la falta de recursos económicos excluya a estudiantes con alto potencial.

---

## 🚀 Ejecución Local

```bash
pip install numpy matplotlib scikit-fuzzy pandas
jupyter notebook Laboratorio_Sistema_Difuso_Becas.ipynb
