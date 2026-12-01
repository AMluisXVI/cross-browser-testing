<div align="center">

<img src=".github/readme/header.svg" width="100%" alt="Cross-Browser Testing — Urban Routes"/>

[![Cross-Browser](https://img.shields.io/badge/Cross--Browser-Chrome%20%7C%20Firefox-43B02A?style=flat-square&labelColor=000000)](.) [![Status](https://img.shields.io/badge/Status-Complete-3fb950?style=flat-square&labelColor=000000)](.) [![Bugs Found](https://img.shields.io/badge/Bugs%20Found-28-ff5f56?style=flat-square&labelColor=000000)](.) [![Jira](https://img.shields.io/badge/Tracked%20in-Jira-0052CC?style=flat-square&logo=jira&logoColor=0052CC&labelColor=000000)](.)

</div>

🇺🇸 [English](#-english) · 🇪🇸 [Español](#-español)

<a id="-at-a-glance--en-resumen"></a>
<img src=".github/readme/s01.svg" width="100%" alt="At a glance · En resumen"/>

| Field · Campo | Detail · Detalle |
|---|---|
| **Type · Tipo** | Manual cross-browser and functional testing · Pruebas manuales cross-browser y funcionales |
| **Context · Contexto** | TripleTen QA Engineering bootcamp, Sprint 3 |
| **Tools · Herramientas** | Chrome 800×600, Firefox 1920×1080, DevTools, Jira, Excel |
| **Scope · Alcance** | 65 test items, 80 executions in 2 environments · 65 ítems, 80 ejecuciones en 2 entornos |
| **Result · Resultado** | 28 bugs reported in Jira · 28 bugs reportados en Jira |
| **Skills · Habilidades** | UI checklists, cross-browser comparison, boundary values, bug reporting · Checklists de UI, comparación entre navegadores, valores límite, reporte de bugs |

<a id="-english"></a>
<img src=".github/readme/s02.svg" width="100%" alt="English"/>


### The Problem

**Urban Routes** had UI bugs that only appeared in specific browser + resolution combinations — and nobody knew because they only tested in one environment.

The map looked perfectly centered in Firefox at 1920×1080. In Chrome at 800×600, it was completely off. Buttons that aligned perfectly on a developer's full-HD monitor were overlapping on a smaller viewport. Payment flows that worked in one browser crashed in another.

These aren't functional bugs — they're **environment-specific defects** that silently ship to users if you only test one setup. The problem: which bugs belong to which environment, and how do you catch them before users do?

### Why This Matters

This was the first project in the bootcamp with a cross-browser dimension. Running the same 65 checks across two environments revealed that **some bugs only exist in one environment**:

| Bug | Chrome 800×600 | Firefox 1920×1080 |
|---|---|---|
| Map not centered | ❌ Failed | ✅ Passed |
| Buttons misaligned | ❌ Failed | ✅ Passed |

If this project had been tested in only one browser, **2 UI bugs would have shipped to production unnoticed**. That's the business value of cross-browser testing: catching bugs that your primary testing environment never sees.

### The Approach — Scope & Cuts

I ran **65 test items across 4 functional areas** in two browser environments:

| Area | Items | Chrome 800×600 | Firefox 1920×1080 |
|---|---|---|---|
| 1. UI Design Checklist | 15 × 2 | 17/30 passed | (combined across both) |
| 2. Payment Method & Add Card | 30 | 15/30 passed |
| 3. Reserve Button | 12 | 7/12 passed | 2 skipped |
| 4. Rental Logic | 8 | 4/8 passed | 1 skipped |
| **Total** | **65** | **28 bugs filed** | |

**Pass rate: 56%** (43 of 77 executed checks) — 28 bug reports in Jira.

**What was cut:**
- No automation — cross-browser visual validation needs human eyes, not scripts
- No mobile — the project was web-only, mobile came later
- No performance testing — scope was functional + visual, not load

> 65 items, 2 environments, 28 bugs. If that feels like a lot of bugs for a small project, it is — and that's exactly why this testing mattered.

### Tools — Chosen by Need

| Tool | Why, Not Just What |
|---|---|
| **Chrome 800×600** | Simulates a smaller viewport — catches responsive layout failures that desktop-only testing misses |
| **Firefox 1920×1080** | Full desktop baseline — the environment developers used during implementation |
| **Jira** | Chosen because the team used it. 28 bugs tracked with IDs, environment, steps to reproduce |
| **Excel / Google Sheets** | Portable, reviewable, bilingual (EN/ES). Zero config |

Two browsers, two resolutions, deliberately different. Not random choices — **each environment was chosen to reveal a different class of defect**.

### How It Was Broken Down

4 independent checklist sessions, each run twice (once per browser/environment):

1. **UI Design Validation** (15 items × 2 browsers) — 7 bugs found, 2 environment-specific
2. **Payment Method & Add Card** (30 items) — 15 bugs, the highest density area
3. **Reserve Button Logic** (12 items, 2 skipped) — 3 bugs, 2 cases blocked by pre-existing defect
4. **Rental Logic** (8 items, 1 skipped) — 3 bugs, 1 case blocked

Each session was **completable in one sitting per environment**. Running the same checklist twice (once per browser) revealed which bugs were functional vs. environment-specific.

**3 cases were skipped** because a pre-existing bug (form disappears when addresses are deleted) made them untestable. Documented and justified — not ignored.

### The Results

| Metric | Value |
|---|---|
| Test items | 65 (80 executions across 2 environments) |
| ✅ Passed | 43 |
| ❌ Failed | 34 |
| ⏭️ Skipped | 3 |
| **Pass rate (executed)** | **56%** (43 of 77) |
| **Bug reports filed** | **28** |

**28 Bugs by area:**

| Area | Bugs | Top Severity |
|---|---|---|
| UI / Design | 7 | Environment-specific rendering failures |
| Payment Method & Add Card | 15 | Functional — price calculations, field validation |
| Reserve Button | 3 | Functional + pre-existing blocker |
| Rental Logic | 3 | Functional |

All 28 bugs documented in `evidence/bug-reports/` with steps to reproduce, environment details, and Jira IDs.

<a id="-español"></a>
<img src=".github/readme/s03.svg" width="100%" alt="Español"/>


### El Problema

**Urban Routes** tenía bugs de UI que solo aparecían en combinaciones específicas de navegador + resolución — y nadie lo sabía porque solo probaban en un entorno.

El mapa se veía perfectamente centrado en Firefox a 1920×1080. En Chrome a 800×600 estaba completamente descentrado. Botones que se alineaban perfectamente en el monitor full-HD del desarrollador se superponían en un viewport más pequeño. Flujos de pago que funcionaban en un navegador fallaban en otro.

Estos no son bugs funcionales — son **defectos específicos del entorno** que llegan silenciosamente a producción si solo probás en una configuración. El problema: qué bugs pertenecen a cada entorno, y cómo los atrapás antes que los usuarios.

### Por Qué Importa

Este fue el primer proyecto del bootcamp con dimensión cross-browser. Ejecutar los mismos 65 checks en dos entornos reveló que **algunos bugs solo existen en un entorno**:

| Bug | Chrome 800×600 | Firefox 1920×1080 |
|---|---|---|
| Mapa no centrado | ❌ Fallido | ✅ Aprobado |
| Botones desalineados | ❌ Fallido | ✅ Aprobado |

Si este proyecto se hubiera probado en un solo navegador, **2 bugs de UI habrían llegado a producción sin ser detectados**. Ese es el valor de negocio de las pruebas cross-browser: atrapar bugs que tu entorno de pruebas principal nunca ve.

### El Enfoque — Alcance y Recortes

Ejecuté **65 ítems en 4 áreas funcionales** en dos entornos de navegador:

| Área | Ítems | Chrome 800×600 | Firefox 1920×1080 |
|---|---|---|---|
| 1. Checklist de Diseño UI | 15 × 2 | 17/30 aprobados | (combinado) |
| 2. Método de Pago y Agregar Tarjeta | 30 | 15/30 aprobados |
| 3. Botón Reservar | 12 | 7/12 aprobados | 2 omitidos |
| 4. Lógica de Reserva | 8 | 4/8 aprobados | 1 omitido |
| **Total** | **65** | **28 bugs reportados** | |

**Tasa de aprobación: 56%** (43 de 77 comprobaciones ejecutadas) — 28 reportes en Jira.

**Lo que se recortó:**
- Sin automatización — la validación visual cross-browser necesita ojos humanos, no scripts
- Sin mobile — el proyecto era web, mobile vino después
- Sin pruebas de rendimiento — el alcance fue funcional + visual

> 65 ítems, 2 entornos, 28 bugs. Si parece un montón de bugs para un proyecto chico, lo es — y es exactamente por eso que estas pruebas importaban.

### Stack — Elegido por Necesidad

| Herramienta | Por Qué, No Solo Qué |
|---|---|
| **Chrome 800×600** | Simula un viewport chico — atrapa fallos de diseño responsivo que el escritorio no muestra |
| **Firefox 1920×1080** | Línea base de escritorio completa — el entorno que usaron los desarrolladores |
| **Jira** | El equipo ya lo usaba. 28 bugs con IDs, entorno, pasos de reproducción |
| **Excel / Google Sheets** | Portable, revisable, bilingüe (EN/ES). Sin configuración |

Dos navegadores, dos resoluciones, deliberadamente diferentes. No son elecciones al azar — **cada entorno fue elegido para revelar una clase distinta de defecto**.

### Cómo se Fragmentó

4 sesiones de checklist independientes, cada una ejecutada dos veces (una por entorno):

1. **Validación de Diseño UI** (15 ítems × 2 navegadores) — 7 bugs, 2 específicos de entorno
2. **Método de Pago y Agregar Tarjeta** (30 ítems) — 15 bugs, el área con mayor densidad
3. **Lógica del Botón Reservar** (12 ítems, 2 omitidos) — 3 bugs, 2 bloqueados por defecto preexistente
4. **Lógica de Alquiler** (8 ítems, 1 omitido) — 3 bugs, 1 caso bloqueado

Cada sesión era **completable en una sentada por entorno**. Ejecutar el mismo checklist dos veces (una por navegador) reveló qué bugs eran funcionales vs. específicos del entorno.

**3 casos se omitieron** porque un bug preexistente (el formulario desaparece al borrar direcciones) los hizo no probables. Documentados y justificados — no ignorados.

### Los Resultados

| Métrica | Valor |
|---|---|
| Ítems de prueba | 65 (80 ejecuciones en 2 entornos) |
| ✅ Aprobados | 43 |
| ❌ Fallidos | 34 |
| ⏭️ Omitidos | 3 |
| **Tasa de aprobación (ejecutados)** | **56%** (43 de 77) |
| **Reportes de error** | **28** |

**28 Bugs por área:**

| Área | Bugs | Severidad principal |
|---|---|---|
| UI / Diseño | 7 | Fallos de renderizado específicos de entorno |
| Método de Pago y Agregar Tarjeta | 15 | Funcionales — cálculos, validación de campos |
| Botón Reservar | 3 | Funcionales + bloqueador preexistente |
| Lógica de Alquiler | 3 | Funcionales |

Los 28 bugs documentados en `evidence/bug-reports/` con pasos de reproducción, detalles del entorno e IDs de Jira.

<a id="-deliverables--entregables"></a>
<img src=".github/readme/s04.svg" width="100%" alt="Deliverables · Entregables"/>


| File · Archivo | What it contains · Qué contiene |
|---|---|
| [`test-cases/sprint3_urban_routes_bilingual.xlsx`](test-cases/sprint3_urban_routes_bilingual.xlsx) | Bilingual workbook: checklists, test cases and execution summary · Libro bilingüe: checklists, casos y resumen de ejecución |
| [`evidence/bug-reports/Urban routes pruebas de diseño.doc`](evidence/bug-reports/Urban%20routes%20pruebas%20de%20dise%C3%B1o.doc) | UI design bugs · Bugs de diseño de UI |
| [`evidence/bug-reports/Método de pago-Agregar tarjeta.doc`](evidence/bug-reports/M%C3%A9todo%20de%20pago-Agregar%20tarjeta.doc) | Payment method and add card bugs · Bugs de método de pago y agregar tarjeta |
| [`evidence/bug-reports/pruebas botón Reservar.doc`](evidence/bug-reports/pruebas%20bot%C3%B3n%20Reservar.doc) | Reserve button bugs · Bugs del botón Reservar |
| [`evidence/bug-reports/Logica de reserva.doc`](evidence/bug-reports/Logica%20de%20reserva.doc) | Rental logic bugs · Bugs de la lógica de reserva |

<br>

<div align="center">

<a href="https://github.com/AMluisXVI"><img src="https://img.shields.io/badge/MORE_PROJECTS-000000?style=flat-square&logo=github&logoColor=e6edf3"/></a>
<a href="https://amluisxvi.github.io"><img src="https://img.shields.io/badge/PORTFOLIO-000000?style=flat-square&logo=googlechrome&logoColor=ffb86c"/></a>
<a href="https://www.linkedin.com/in/amluis16/"><img src="https://img.shields.io/badge/LINKEDIN-000000?style=flat-square&logo=linkedin&logoColor=58a6ff"/></a>

<br><br>
<img src=".github/readme/footer.svg" width="100%"/>

</div>
