# G3 · Propuesta técnica · README de entrega

## 1. Identificación

| Campo | Valor |
|---|---|
| Producto | P1 Especificaciones técnicas |
| Usuario de GitHub del autor | `julianstivencamargo` |
| Ficha | 3413974 |
| Variante del escenario asignada (A, B, C o D) | `D` (`500` usuarios totales, `120` concurrentes, `4` sedes, `99,9 %` disponibilidad, tope año 1: `$160.000.000 COP`) |
| Caso de estudio (nombre del proyecto de mi fork) | SIGRES — Sistema Integral de Gestión para Restaurantes |
| Fecha de la última actualización | `2026-12-03` |
| Plazo de entrega | A más tardar el sábado 5 de diciembre de 2026 a las 6:00 a. m. |

## 2. Qué reutilicé de mi trabajo del año

| Artefacto de este producto | Archivo de origen en mi fork (ruta) | Cómo lo reutilicé |
|---|---|---|
| Especificación de plataforma y nodos (`A1`, `A2`, `A5`) | [01_ficha_interpretacion_plataforma.md](../../../06-architecture/04-evidence-learning/G2-P1-sigres/01_ficha_interpretacion_plataforma.md) y [05_vista_despliegue.md](../../../06-architecture/04-evidence-learning/G2-P1-sigres/05_vista_despliegue.md) | Tomé el stack base (TypeScript/NestJS + PostgreSQL + Nginx) y lo escalé a las condiciones de **Variante D** (`4` sedes, `120` concurrentes y alta disponibilidad `99,9 %`). |
| Requisitos y políticas de seguridad (`A3`) | [03_matriz_requisito_caso_uso.md](../../../../01-analysis/03-conceptual-model/04-evidence-learning/G1-P1-sigres/03_matriz_requisito_caso_uso.md) y [05_politicas_seguridad.md](../../../06-architecture/04-evidence-learning/G2-P2-sigres/05_politicas_seguridad.md) | Mapeé los `17 RF` y `POL-CON-01/03` directamente contra la Ley 1581 de 2012, Decreto 1074 de 2015, Ley 23 de 1982 y Ley 1935 de 2018. |

Si algún artefacto no existe en mi fork, indicar de dónde tomé el punto de partida: El formato de ficha técnica (`A1`), el dimensionamiento de licencias (`A4`) y la hoja de cálculo económica (`A6`) se construyeron desde cero siguiendo `Rubricas_G3.md`.

## 3. Qué ajusté o construí desde cero

| Artefacto | Qué cambié o construí | Por qué (necesidad del caso o criterio de la rúbrica) |
|---|---|---|
| `A1` Formato de ficha técnica | Construí una plantilla propia de 13 campos basada en Colombia Compra Eficiente e ISO/IEC 25010. | Cumplir criterio C1 ($\ge 12$ campos con valor, unidad y método de verificación, sin exigir marcas). |
| `A2` Fichas técnicas | Diligencié 4 fichas (`FT-SW-01` propio, `FT-SW-02` nube HA, `FT-HW-01` 24 terminales, `FT-HW-02` 4 kits red/UPS). | Pasar de 1 servidor pyme (G2) a la escala real de **Variante D** (`4` sedes, `120` concurrentes, `99,9 %`). |
| `A3` Referente técnico | Levanté 5 referentes normativos vigentes con enlace oficial y fecha de consulta (`2026-12-02`), separados de la normativa interna. | Cumplir criterio C3 (Ley 1581, Decreto 1074, Ley 23, Decisión 351, ISO/IEC 25010 y Ley 1935). |
| `A4` Licencias y dependencias | Dimensioné 7 componentes con fórmulas desde Variante D, 6 dependencias `MIT/Apache` y licencia comercial propietaria para SIGRES. | Cumplir criterio C4 evitando riesgos de contagio copyleft (`GPL`). |
| `A5` Condiciones técnicas | Calculé 6 parámetros de capacidad (RPS, 160 GB NVMe, ancho de banda, 8 vCPU/16 GB, caída $\le 43,2\text{ min/mes}$, RPO/RTO). | Sustentar técnicamente el `99,9 %` de disponibilidad y `RNF-17` ($\le 5\text{ s}$). |
| `A6` Estimación económica | Creé libro `.xlsx` con fórmulas vivas a 12 y 36 meses bajo estimación ascendente WBS (`$135.660.000` año 1 sin IVA). | Cumplir criterio C6 respetando el tope de `$160.000.000` de Variante D. |

## 4. Enlaces a los entregables

- [x] A1. Formato de ficha técnica: [01_formato_ficha_tecnica.md](./01_formato_ficha_tecnica.md)
- [x] A2. Fichas técnicas diligenciadas (4 o más): [02_fichas_tecnicas_diligenciadas.md](./02_fichas_tecnicas_diligenciadas.md)
- [x] A3. Referente técnico (5 referentes con fecha y enlace de verificación): [03_referente_tecnico_normativo.md](./03_referente_tecnico_normativo.md)
- [x] A4. Dimensionamiento de licencias e inventario de dependencias: [04_dimensionamiento_licencias.md](./04_dimensionamiento_licencias.md)
- [x] A5. Estimación de condiciones técnicas (8 parámetros): [05_estimacion_condiciones_tecnicas.md](./05_estimacion_condiciones_tecnicas.md)
- [x] A6. Estimación preliminar de condiciones económicas (hoja de cálculo con 48 fórmulas vivas): [06_estimacion_economica_preliminar.xlsx](./06_estimacion_economica_preliminar.xlsx) · [Resumen](./06_estimacion_economica_preliminar.md)

## 5. Autoevaluación de mínimos (marca solo lo que verificaste)

| Mínimo | Mi conteo |
|---|---|
| [P1] Fichas diligenciadas / características medibles por ficha | `4` fichas / `6 a 7` por ficha |
| [P1] Referentes técnicos (4 o más) / incluyen Ley 1581 de 2012, Ley 23 de 1982, Decisión Andina 351 y un estándar | `5` / `sí` |
| [P1] Componentes de licencias / dependencias inventariadas | `7` / `6` |
| Mis hojas de cálculo usan fórmulas | `sí` |

## 6. Historial de trabajo

| Fecha | Qué hice ese día | Commits |
|---|---|---|
| `2026-12-02` | Construcción de formato propio (`A1`) y 4 fichas técnicas Variante D (`A2`). | [`81ee4f2`](https://github.com/julianstivencamargo/ADSO-3413974/commit/81ee4f2) |
| `2026-12-03` | Levantamiento de 5 referentes legales verificados (`A3`), licenciamiento (`A4`) y neutralidad de marcas en `A2`. | Commit 2 (`G3-P1`) |
| `2026-12-03` | Estimación de capacidad (`A5`, 8 parámetros), Excel con 48 fórmulas vivas 12/36 meses (`A6`) y cierre README. | Commit 3 (`G3-P1`) |

## 7. Fuentes consultadas

| Fuente (nombre y enlace) | Fecha de consulta | Para qué la usé |
|---|---|---|
| Función Pública — Ley 1581/2012 (`https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981`) y Decreto 1074/2015 | `2026-12-02` | Verificar obligaciones de autorización y tratamiento de datos personales (`A3`). |
| Dirección Nacional de Derecho de Autor — Ley 23/1982 y Decisión Andina 351/1993 (`https://www.derechodeautor.gov.co`) | `2026-12-02` | Fundamentar propiedad intelectual del software y licenciamiento (`A3`, `A4`). |
| ISO/IEC 25010:2023 (`https://www.iso.org/standard/78176.html`) | `2026-12-02` | Definir características medibles de calidad y confiabilidad (`A1`, `A3`). |
| Secretaría del Senado — Ley 1935/2018 y Ley 1273/2009 (`http://www.secretariasenado.gov.co`) | `2026-12-02` | Validar regla legal de propina voluntaria en restaurantes y seguridad informática (`A3`). |

## 8. Uso de herramientas de IA (declaración)

| Herramienta | Para qué la usé | Qué parte del producto | Cómo verifiqué el resultado |
|---|---|---|---|
| Antigravity (asistente IA) | Estructurar las tablas técnicas de `A1`–`A5` y generar el libro Excel `.xlsx` con fórmulas XML vivas (`A6`). | `A1`, `A2`, `A4`, `A6` | Verifiqué manualmente que cada ficha tuviera $\ge 6$ métricas sin marcas, comprobé las 5 URLs normativas oficiales y validé todas las fórmulas Excel (`SUM`, multiplicaciones, tope Variante D). |

## 9. Declaración de autoría

Declaro que este producto es de mi autoría, que lo elaboré reutilizando y ajustando el trabajo que realicé durante el año en mi fork, que las fuentes están citadas, que los usos de IA están declarados arriba y que puedo explicar cada decisión y cada cálculo en la verificación oral del sábado 5 de diciembre de 2026. Si trabajé con compañeros de equipo, lo indico aquí: el caso base SIGRES es del equipo formativo; todos los cálculos, fichas, referentes y hojas de cálculo de la Variante D son trabajo individual de `@julianstivencamargo`.

Declaro además que no incluí datos personales reales ni documentos reales de terceros en este repositorio público.

Usuario de GitHub: `@julianstivencamargo` · Fecha: `2026-12-03`
