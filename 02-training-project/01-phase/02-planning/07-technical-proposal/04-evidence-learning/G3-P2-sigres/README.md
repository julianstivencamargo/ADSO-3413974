# G3 · Propuesta técnica · README de entrega

## 1. Identificación

| Campo | Valor |
|---|---|
| Producto | P2 Propuesta técnica y validación |
| Usuario de GitHub del autor | `julianstivencamargo` |
| Ficha | 3413974 |
| Variante del escenario asignada (A, B, C o D) | `D` (`500` usuarios totales, `120` concurrentes, `4` sedes, `99,9 %` disponibilidad, tope año 1: `$160.000.000 COP`) |
| Caso de estudio (nombre del proyecto de mi fork) | SIGRES — Sistema Integral de Gestión para Restaurantes |
| Fecha de la última actualización | `2026-12-03` |
| Plazo de entrega | A más tardar el sábado 5 de diciembre de 2026 a las 6:00 a. m. |

## 2. Qué reutilicé de mi trabajo del año

| Artefacto de este producto | Archivo de origen en mi fork (ruta) | Cómo lo reutilicé |
|---|---|---|
| Especificaciones técnicas (`B1` proveedores) | [02_fichas_tecnicas_diligenciadas.md](../G3-P1-sigres/02_fichas_tecnicas_diligenciadas.md) | Tomé las cantidades de cómputo HA (`FT-SW-02`) y los `28` equipos/kits de hardware (`FT-HW-01`, `FT-HW-02`) para cotizar alternativas reales y calcular el TCO a 36 meses. |

Si algún artefacto no existe en mi fork, indicar de dónde tomé el punto de partida: El análisis comparativo de proveedores (`B1`) se construyó desde cero con cotizaciones públicas vigentes al `2026-12-02`.

## 3. Qué ajusté o construí desde cero

| Artefacto | Qué cambié o construí | Por qué (necesidad del caso o criterio de la rúbrica) |
|---|---|---|
| `B1` Análisis comparativo de proveedores | Evalué 2 categorías × 3 alternativas reales con 5 criterios ponderados (`100 %`) y TCO completo a 36 meses. | Cumplir criterio B1 eligiendo la combinación más eficiente dentro del tope `$160.000.000` de Variante D. |

## 4. Enlaces a los entregables

- [x] B1. Análisis comparativo de proveedores (2 categorías, 3 alternativas cada una): [01_analisis_comparativo_proveedores.md](./01_analisis_comparativo_proveedores.md) · [Fórmulas TCO 36m](./01_comparativo_tco_36m.xlsx)
- [ ] B2. Presupuesto de software y hardware *(Commit 2 · 2026-12-03)*
- [ ] B3. Propuesta técnica versión 1.0 *(Commit 2 · 2026-12-03)*
- [ ] B4. Presentación a la contraparte *(Commit 3 · 2026-12-04)*
- [ ] B5. Acta de validación *(Commit 3 · 2026-12-04)*
- [ ] B6. Lista de verificación para contrato, términos de referencia y ANS *(Commit 3 · 2026-12-04)*
- [ ] B7. Propuesta ajustada versión 1.1 con control de cambios *(Commit 3 · 2026-12-04)*

## 5. Autoevaluación de mínimos (marca solo lo que verificaste)

| Mínimo | Mi conteo |
|---|---|
| [P2] Alternativas por categoría / criterios que suman 100 % | `3` / `sí` |
| [P2] Riesgos en la matriz (6 o más) / tareas de la EDT (10 o más) | *Pendiente Commit 2* |
| [P2] Sugerencias clasificadas (4 o más) / ajustes de parámetros (2 o más) | *Pendiente Commit 3* |
| [P2] Fecha del acta de validación (anterior a la entrega) | *Pendiente Commit 3* |
| Mis hojas de cálculo usan fórmulas | *Pendiente Commit 2* |

## 6. Historial de trabajo

| Fecha | Qué hice ese día | Commits |
|---|---|---|
| `2026-12-03` | Análisis comparativo de proveedores y TCO 36 meses con 57 fórmulas vivas (`B1`) para Variante D. | Commit 1 (`G3-P2`) |

## 7. Fuentes consultadas

| Fuente (nombre y enlace) | Fecha de consulta | Para qué la usé |
|---|---|---|
| DigitalOcean Pricing (`https://www.digitalocean.com/pricing`) | `2026-12-02` | Costo real de cómputo HA y PostgreSQL gestionado (`B1`). |
| AWS Calculator (`https://calculator.aws/`) y GCP Pricing (`https://cloud.google.com/pricing`) | `2026-12-02` | Comparativa de alternativas nube descartadas (`B1`). |
| Alkosto / Mercado Libre / Renting Colombia | `2026-12-02` | Referencia de hardware POS, tabletas, KDS, red y renting (`B1`). |

## 8. Uso de herramientas de IA (declaración)

| Herramienta | Para qué la usé | Qué parte del producto | Cómo verifiqué el resultado |
|---|---|---|---|
| Antigravity (asistente IA) | Estructurar la matriz comparativa ponderada y las tablas de TCO a 36 meses. | `B1` | Verifiqué manualmente que los pesos sumaran `100 %`, los 5 rubros del TCO estuvieran completos y las URLs/precios correspondieran a Variante D. |

## 9. Declaración de autoría

Declaro que este producto es de mi autoría, que lo elaboré reutilizando y ajustando el trabajo que realicé durante el año en mi fork, que las fuentes están citadas, que los usos de IA están declarados arriba y que puedo explicar cada decisión y cada cálculo en la verificación oral del sábado 5 de diciembre de 2026. Si trabajé con compañeros de equipo, lo indico aquí: el caso base SIGRES es del equipo formativo; el análisis comparativo y cálculos son trabajo individual de `@julianstivencamargo`.

Declaro además que no incluí datos personales reales ni documentos reales de terceros en este repositorio público.

Usuario de GitHub: `@julianstivencamargo` · Fecha: `2026-12-03`
