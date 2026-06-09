# 🧪 Cross-Browser Testing — Urban Routes

**TripleTen QA Engineering Bootcamp**
👤 Luis Manco

[![Manual Testing](https://img.shields.io/badge/Manual-Web%20Testing-2E5FA3?style=flat-square)](.)
[![Cross-Browser](https://img.shields.io/badge/Cross--Browser-Chrome%20%7C%20Firefox-43B02A?style=flat-square)](.)
[![Status](https://img.shields.io/badge/Status-Complete-green?style=flat-square)](.)
[![Bugs](https://img.shields.io/badge/Bugs%20Filed-28-red?style=flat-square)](.)
[![Jira](https://img.shields.io/badge/Tracked%20in-Jira-0052CC?style=flat-square&logo=jira)](.)

🇺🇸 [English](#-english) · 🇪🇸 [Español](#-español)

---

## 🇺🇸 English

### Project Description

This project covers testing across four distinct areas of **Urban Routes**: UI design validation, payment flows, booking button logic, and rental logic. Executed across two browser environments with different screen resolutions, producing 28 bug reports filed in Jira.

This is the first project with a **cross-browser dimension** — the same checklists were run in Chrome 800×600 and Firefox 1920×1080, and several bugs were environment-specific.

### Test Environments

| # | Browser | Resolution | Notes |
|---|---|---|---|
| Env 1 | Google Chrome | 800 × 600 | Responsive layout at smaller viewport |
| Env 2 | Mozilla Firefox | 1920 × 1080 | Full desktop resolution |

### Results Summary

| Area | Total Items | ✅ Passed | ❌ Failed | ⏭️ Skipped |
|---|---|---|---|---|
| 1. UI Design Checklist | 15 × 2 browsers | 17 | 13 | 0 |
| 2. Payment Method & Add Card | 30 | 15 | 15 | 0 |
| 3. Reserve Button — Test Cases | 12 | 7 | 3 | 2 |
| 4. Rental Logic — Test Cases | 8 | 4 | 3 | 1 |
| **Total** | **65** | **43** | **34** | **3** |

**Overall pass rate: 66%** · **28 bug reports filed in Jira**

### Bug Reports by Area

| Area | Bug IDs | Count |
|---|---|---|
| UI / Design | URD-1 · URDT-2 · URDT-4 · URDT-5 · URDT-6 · URDT-7 · URDT-8 | 7 |
| Payment Method & Add Card | MDPAT-1 through MDPAT-16 (selected) | 15 |
| Reserve Button & Rental Logic | PBR-1 · PBR-2 · PBR-3 · LDR-1 · LDR-2 · LDR-3 | 6 |
| **Total** | | **28** |

### Cross-Browser Findings

Some defects were **environment-specific**, demonstrating the value of cross-browser testing:

| Bug | Chrome 800×600 | Firefox 1920×1080 |
|---|---|---|
| URD-1 — Map not centered | ❌ Failed | ✅ Passed |
| URDT-2 — Buttons misaligned | ❌ Failed | ✅ Passed |
| URDT-4 through URDT-8 | ❌ Failed | ❌ Failed (both) |

> URD-1 and URDT-2 are **rendering bugs specific to the 800×600 viewport**, not functional defects.

### Skipped Cases — Justification

| TC | Reason |
|---|---|
| p-11 (Reserve) | Deleting addresses removes the booking form entirely — the Book button cannot be tested |
| p-12 (Reserve) | Same root cause as p-11 |
| p-8 (Rental) | Same root cause — form disappears when addresses are deleted |

### Project Files

| File | Description |
|---|---|
| `test-cases/sprint3_urban_routes_bilingual.xlsx` | Full workbook: Index · Design Checklist · Payment Checklist · Reserve Button TCs · Rental Logic TCs — bilingual EN/ES |
| `evidence/bug-reports/` | Jira bug report exports covering all 28 defects across 4 testing areas |

### Skills Demonstrated

- ✅ Cross-browser testing with documented environment-specific findings
- ✅ Checklist-based UI/design validation
- ✅ Boundary value analysis applied to payment card fields
- ✅ Functional test case design and execution
- ✅ Professional Jira bug filing (28 reports with IDs)
- ✅ Skipped test case justification

### Tools Used

| Tool | Purpose |
|---|---|
| Google Chrome 800×600 | Test environment 1 |
| Mozilla Firefox 1920×1080 | Test environment 2 |
| Jira | Bug tracking and reporting |
| Google Sheets / Excel | Test documentation |
| Urban Routes (web app) | Application under test |

---

## 🇪🇸 Español

### Descripción del Proyecto

Este proyecto cubre las pruebas en cuatro áreas distintas de **Urban Routes**: validación de diseño UI, flujos de pago, lógica del botón de reserva y lógica de alquiler. Ejecutado en dos entornos de navegador con diferentes resoluciones de pantalla, produciendo 28 informes de error registrados en Jira.

Este es el primer proyecto con **dimensión cross-browser** — los mismos checklists se ejecutaron en Chrome 800×600 y Firefox 1920×1080, y varios errores fueron específicos de un entorno.

### Entornos de Prueba

| # | Navegador | Resolución | Notas |
|---|---|---|---|
| Entorno 1 | Google Chrome | 800 × 600 | Diseño responsivo en viewport pequeño |
| Entorno 2 | Mozilla Firefox | 1920 × 1080 | Resolución de escritorio completa |

### Resumen de Resultados

| Área | Total de ítems | ✅ Aprobados | ❌ Fallidos | ⏭️ Omitidos |
|---|---|---|---|---|
| 1. Checklist de Diseño UI | 15 × 2 navegadores | 17 | 13 | 0 |
| 2. Método de Pago y Agregar Tarjeta | 30 | 15 | 15 | 0 |
| 3. Botón Reservar — Casos de prueba | 12 | 7 | 3 | 2 |
| 4. Lógica de Reserva — Casos de prueba | 8 | 4 | 3 | 1 |
| **Total** | **65** | **43** | **34** | **3** |

**Tasa de aprobación general: 66%** · **28 informes de error registrados en Jira**

### Informes de Error por Área

| Área | IDs de error | Cantidad |
|---|---|---|
| UI / Diseño | URD-1 · URDT-2 · URDT-4 · URDT-5 · URDT-6 · URDT-7 · URDT-8 | 7 |
| Método de Pago y Agregar Tarjeta | MDPAT-1 al MDPAT-16 (seleccionados) | 15 |
| Botón Reservar y Lógica de Alquiler | PBR-1 · PBR-2 · PBR-3 · LDR-1 · LDR-2 · LDR-3 | 6 |
| **Total** | | **28** |

### Hallazgos Cross-Browser

Algunos defectos fueron **específicos del entorno**, demostrando el valor de las pruebas en múltiples navegadores:

| Error | Chrome 800×600 | Firefox 1920×1080 |
|---|---|---|
| URD-1 — Mapa no centrado | ❌ Fallido | ✅ Aprobado |
| URDT-2 — Botones desalineados | ❌ Fallido | ✅ Aprobado |
| URDT-4 al URDT-8 | ❌ Fallido | ❌ Fallido (ambos) |

> URD-1 y URDT-2 son **errores de renderizado específicos del viewport 800×600**, no defectos funcionales.

### Casos Omitidos — Justificación

| Caso | Motivo |
|---|---|
| p-11 (Reservar) | Al borrar las direcciones desaparece el formulario completo — el botón Reservar no puede probarse |
| p-12 (Reservar) | Misma causa raíz que p-11 |
| p-8 (Alquiler) | Misma causa raíz — el formulario desaparece al borrar las direcciones |

### Archivos del Proyecto

| Archivo | Descripción |
|---|---|
| `test-cases/sprint3_urban_routes_bilingual.xlsx` | Libro completo: Índice · Checklist Diseño · Checklist Pagos · Casos Botón Reservar · Casos Lógica Reserva — bilingüe EN/ES |
| `evidence/bug-reports/` | Exportaciones de Jira con los 28 informes de error |

### Habilidades Demostradas

- ✅ Pruebas cross-browser con hallazgos específicos por entorno documentados
- ✅ Validación de diseño UI basada en checklists
- ✅ Análisis de valores límite aplicado a campos de tarjeta de pago
- ✅ Diseño y ejecución de casos de prueba funcionales
- ✅ Registro profesional de bugs en Jira (28 reportes con IDs)
- ✅ Justificación técnica de casos omitidos

---

> 📚 Project developed as part of the **TripleTen QA Engineering Bootcamp**
