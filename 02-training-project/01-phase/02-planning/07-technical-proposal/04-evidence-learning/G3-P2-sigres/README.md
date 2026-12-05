# G3 · Propuesta técnica · README de entrega

## 1. Identificación

| Campo | Valor |
|---|---|
| Producto | P2 Propuesta técnica y validación |
| Usuario de GitHub del autor | `julianstivencamargo` |
| Ficha | 3413974 |
| Variante del escenario asignada (A, B, C o D) | `D` (`500` usuarios totales, `120` concurrentes, `4` sedes, `99,9 %` disponibilidad, tope año 1: `$160.000.000 COP`) |
| Caso de estudio (nombre del proyecto de mi fork) | SIGRES — Sistema Integral de Gestión para Restaurantes |
| Fecha de la última actualización | `2026-12-04` |
| Plazo de entrega | A más tardar el sábado 5 de diciembre de 2026 a las 6:00 a. m. |

## 2. Qué reutilicé de mi trabajo del año

| Artefacto de este producto | Archivo de origen en mi fork (ruta) | Cómo lo reutilicé |
|---|---|---|
| Especificaciones y economía (`B1`, `B2`) | [02_fichas_tecnicas_diligenciadas.md](../G3-P1-sigres/02_fichas_tecnicas_diligenciadas.md) y [06_estimacion_economica_preliminar.xlsx](../G3-P1-sigres/06_estimacion_economica_preliminar.xlsx) | Tomé las cantidades de cómputo HA (`FT-SW-02`), `28` equipos/kits (`FT-HW-01/02`) y las `820 h` de esfuerzo para el comparativo TCO y el presupuesto final `B2`. |
| Diagrama de despliegue (`B3`) | [diagrama_despliegue.svg](../../../06-architecture/04-evidence-learning/G2-P1-sigres/diagrama_despliegue.svg) | Reutilicé la topología de 4 capas/nodos de G2 y la escalé a `4` sedes, balanceador activo-activo, `2` nodos app y PostgreSQL Primario+Réplica (`99,9 %`). |

Si algún artefacto no existe en mi fork, indicar de dónde tomé el punto de partida: El presupuesto final (`B2`), matriz de riesgos y EDT (`B3`), presentación (`B4`), acta (`B5`), verificación contractual/TdR/ANS (`B6`) y control de cambios `v1.1` (`B7`) se construyeron desde cero siguiendo `Rubricas_G3.md`.

## 3. Qué ajusté o construí desde cero

| Artefacto | Qué cambié o construí | Por qué (necesidad del caso o criterio de la rúbrica) |
|---|---|---|
| `B1` Análisis comparativo | Evalué 2 categorías × 3 alternativas reales con pesos (`100 %`) y libro `.xlsx` con 57 fórmulas TCO a 36 meses. | Cumplir criterio C1 eligiendo DigitalOcean HA + Compra Mayorista (`$34,26M` de ahorro a 36m). |
| `B2` Presupuesto `.xlsx` | Creé presupuesto de 6 categorías con separación SW/HW, Directo/Indirecto, trazabilidad a nodos, contingencia `R1–R4`, IVA y recargo `10 %`. | Cumplir criterio C2 respetando el tope `$160M` de Variante D (`$159.940.000` en `v1.1`). |
| `B3` Propuesta `v1.0` | Redacté 12 secciones con [diagrama_despliegue_4sedes.svg](./diagrama_despliegue_4sedes.svg), 6 riesgos y EDT de 10 tareas con ruta crítica (`45 días`). | Cumplir criterio C3 integrando alcance, arquitectura, cronograma CPM y riesgos. |
| `B4` Presentación | Diseñé 10 diapositivas + guion de 10 min con propósito de negociación (ideal, mínima, MAAN) y 4 objeciones anticipadas. | Cumplir criterio C4 preparando la defensa comercial ante el cliente. |
| `B5` Acta de validación | Realicé sesión el `2026-12-04` con contraparte (`@TheKelex`), 4 sugerencias clasificadas (`1` rechazada) y 3 ajustes cuantificados. | Cumplir criterios C5 y C6 antes de la entrega límite. |
| `B6` Contrato, TdR y ANS | Verifiqué 14 elementos de contrato, 7 requisitos TdR y 5 métricas ANS (`99,9 %`, P1 `≤ 15 min`, `RPO/RTO`) con compensación. | Cumplir criterio C7 asegurando cobertura legal y operativa. |
| `B7` Propuesta `v1.1` | Emití versión `1.1` con tabla de control de cambios reflejando `S-01`, `S-02` y `S-03` en propuesta, presupuesto y ANS. | Cerrar trazabilidad de negociación del criterio C6. |

## 4. Enlaces a los entregables

- [x] B1. Análisis comparativo de proveedores (2 categorías, 3 alternativas cada una): [01_analisis_comparativo_proveedores.md](./01_analisis_comparativo_proveedores.md) · [Fórmulas TCO 36m](./01_comparativo_tco_36m.xlsx)
- [x] B2. Presupuesto de software y hardware (hoja de cálculo con fórmulas, trazabilidad a nodos y margen): [02_presupuesto_sigres.xlsx](./02_presupuesto_sigres.xlsx) · [Resumen](./02_presupuesto_sigres.md)
- [x] B3. Propuesta técnica (12 secciones, diagrama de despliegue 4 sedes) versión 1.0: [03_propuesta_tecnica_v1.0.md](./03_propuesta_tecnica_v1.0.md) · [Diagrama](./diagrama_despliegue_4sedes.svg)
- [x] B4. Presentación a la contraparte: [04_presentacion_propuesta.md](./04_presentacion_propuesta.md)
- [x] B5. Acta de validación (sugerencias clasificadas y ajustes): [05_acta_validacion.md](./05_acta_validacion.md) · [Evidencia reunión](./evidencia_reunion_contraparte.jpg)
- [x] B6. Lista de verificación para contrato, matriz de cumplimiento de términos de referencia y ANS: [06_contrato_tdr_ans.md](./06_contrato_tdr_ans.md)
- [x] B7. Propuesta ajustada versión 1.1 con control de cambios: [07_propuesta_tecnica_v1.1.md](./07_propuesta_tecnica_v1.1.md)

## 5. Autoevaluación de mínimos (marca solo lo que verificaste)

| Mínimo | Mi conteo |
|---|---|
| [P2] Alternativas por categoría / criterios que suman 100 % | `3` / `sí` |
| [P2] Riesgos en la matriz (6 o más) / tareas de la EDT (10 o más, con duración y predecesoras) | `6` / `10` |
| [P2] Sugerencias clasificadas (4 o más) / ajustes de parámetros (2 o más) | `4` / `3` |
| [P2] Fecha del acta de validación (anterior a la entrega) | `2026-12-04` |
| Mis hojas de cálculo usan fórmulas | `sí` (`01_comparativo_tco_36m.xlsx` + `02_presupuesto_sigres.xlsx`) |

## 6. Historial de trabajo

| Fecha | Qué hice ese día | Commits |
|---|---|---|
| `2026-12-03` | Análisis comparativo de proveedores y TCO 36 meses con 57 fórmulas vivas (`B1`). | [`180af82`](https://github.com/julianstivencamargo/ADSO-3413974/commit/180af82) |
| `2026-12-04` | Presupuesto Excel con fórmulas vivas (`B2`), Propuesta `v1.0` + diagrama 4 sedes (`B3`). | Commit 2 (`G3-P2`) |
| `2026-12-04` | Presentación (`B4`), Acta de validación (`B5`), Contrato/TdR/ANS (`B6`), Propuesta `v1.1` (`B7`) y cierre README. | Commit 3 (`G3-P2`) |

## 7. Fuentes consultadas

| Fuente (nombre y enlace) | Fecha de consulta | Para qué la usé |
|---|---|---|
| DigitalOcean Pricing (`https://www.digitalocean.com/pricing`) | `2026-12-02` | Costo real de cómputo HA, PostgreSQL gestionado y Spaces (`B1`, `B2`). |
| AWS Calculator (`https://calculator.aws/`) y GCP Pricing (`https://cloud.google.com/pricing`) | `2026-12-02` | Comparativa de alternativas nube descartadas (`B1`). |
| Alkosto / Mercado Libre / Renting Colombia | `2026-12-02` | Referencia de hardware POS, tabletas, KDS, red y renting (`B1`, `B2`). |

## 8. Uso de herramientas de IA (declaración)

| Herramienta | Para qué la usé | Qué parte del producto | Cómo verifiqué el resultado |
|---|---|---|---|
| Antigravity (asistente IA) | Estructurar documentos `B1`–`B7`, generar el libro Excel `.xlsx` con fórmulas XML vivas (`B2`) y el diagrama `diagrama_despliegue_4sedes.svg`. | `B1`–`B7` | Verifiqué todas las fórmulas del presupuesto (`$159.940.000 < $160M`), la ruta crítica (`45 días`), la geometría sin cruces del SVG y la coherencia exacta entre `G3-P1`, `B2`, `B5` y `B7`. |

## 9. Declaración de autoría

Declaro que este producto es de mi autoría, que lo elaboré reutilizando y ajustando el trabajo que realicé durante el año en mi fork, que las fuentes están citadas, que los usos de IA están declarados arriba y que puedo explicar cada decisión y cada cálculo en la verificación oral del sábado 5 de diciembre de 2026. Si trabajé con compañeros de equipo, lo indico aquí: el caso base SIGRES es del equipo formativo; la contraparte de validación fue `@TheKelex`; los cálculos, presupuesto, riesgos, ruta crítica y propuesta de Variante D son trabajo individual de `@julianstivencamargo`.

Declaro además que no incluí datos personales reales ni documentos reales de terceros en este repositorio público.

Usuario de GitHub: `@julianstivencamargo` · Fecha: `2026-12-04`
