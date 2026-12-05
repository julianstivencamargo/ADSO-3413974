# B6 · Lista de verificación de contrato, Términos de Referencia y ANS (Variante D)

**Proyecto:** SIGRES — Sistema Integral de Gestión para Restaurantes  
**Versión alineada:** Propuesta `v1.1` (`2026-12-04`) tras Acta de Validación (`B5`).

---

## 1. Lista de verificación para elaboración del contrato (14 elementos)

| # | Elemento contractual obligatorio | Estado | Sección / Documento donde se cumple |
|---|---|---|---|
| 1 | **Partes contratantes** (Proponente `@julianstivencamargo` / Cliente 4 sedes) | Cumple | Encabezado de `03_propuesta_tecnica_v1.0.md` y `07_propuesta_tecnica_v1.1.md` |
| 2 | **Objeto del contrato** (desarrollo, suministro HW e implantación SIGRES) | Cumple | Sección 1 (*Resumen ejecutivo*) y Sección 3 (*Alcance*) |
| 3 | **Alcance detallado** (inclusiones, exclusiones y supuestos) | Cumple | Sección 3 de la Propuesta `v1.1` |
| 4 | **Valor total del contrato** (`$159.940.000` sin IVA Año 1 + `$32.400.000/año` op.) | Cumple | Sección 8 de la Propuesta `v1.1` y [02_presupuesto_sigres.xlsx](./02_presupuesto_sigres.xlsx) |
| 5 | **Forma e hitos de pago** (`30 %` firma, `40 %` Hito H2, `30 %` Hito H4) | Cumple | Sección 11 de la Propuesta `v1.1` (ajustado según `S-03`) |
| 6 | **Plazo de ejecución y cronograma** (`45 días hábiles` / 10 tareas EDT) | Cumple | Sección 6 de la Propuesta `v1.1` |
| 7 | **Entregables formales** (software, 24 terminales, 4 kits red/UPS, manuales) | Cumple | Sección 3, 4 y 5 + `G3-P1 A2` |
| 8 | **Criterios de aceptación** (pruebas 120 concurrentes, KDS $\le 5\text{ s}$, 17 RF) | Cumple | `FT-SW-01` (`G3-P1 A2`) y Hito H3 (`T9`) |
| 9 | **Garantías** (`12` meses SW y terminales HW; `24` meses equipos de red) | Cumple | Sección 10 de la Propuesta `v1.1` |
| 10 | **Propiedad intelectual y titularidad** (Ley 23/1982 y Decisión 351/1993) | Cumple | Sección 11 de la Propuesta `v1.1` y `G3-P1 A4` |
| 11 | **Confidencialidad y protección de datos** (Ley 1581/2012 y Decreto 1074/2015) | Cumple | `G3-P1 A3` y `G2-P2 05_politicas_seguridad.md` |
| 12 | **Acuerdos de Niveles de Servicio (ANS)** (`99,9 %`, P1 `≤ 15 min`, RPO/RTO) | Cumple | Sección 10 de Propuesta `v1.1` y Sección 3 de este archivo |
| 13 | **Causales de terminación y resolución de controversias** | Cumple | Sección 11 de la Propuesta `v1.1` (incumplimiento grave o mutuo acuerdo) |
| 14 | **Vigencia de la oferta y duración contractual** (`30` días oferta; `12/36` meses) | Cumple | Sección 12 de la Propuesta `v1.1` |

---

## 2. Matriz de cumplimiento de Términos de Referencia (7 requisitos TdR)

| ID TdR | Requisito de los Términos de Referencia (Variante D) | Cumplimiento | Evidencia verificable |
|---|---|---|---|
| `TdR-01` | Soportar `500` usuarios totales y `120` concurrentes en `4` sedes sin degradación. | **Cumple** | `FT-SW-01/02` (`G3-P1 A2`), `2` nodos app `8 vCPU/16 GB` y prueba k6 en `T9`. |
| `TdR-02` | Garantizar disponibilidad mensual mínima del `99,9 %`. | **Cumple** | Arquitectura HA activo-activo + PostgreSQL Primario/Réplica (`diagrama_despliegue_4sedes.svg`). |
| `TdR-03` | No superar el tope presupuestal del primer año de `\$160.000.000 COP` (sin IVA). | **Cumple** | Precio de venta `v1.1` = **`\$159.940.000 COP`** ([02_presupuesto_sigres.xlsx](./02_presupuesto_sigres.xlsx)). |
| `TdR-04` | Especificaciones técnicas de hardware y software sin exigir marcas comerciales. | **Cumple** | `FT-SW-01/02` y `FT-HW-01/02` redactadas 100 % con métricas neutrales. |
| `TdR-05` | Cumplimiento legal colombiano (Ley 1581/2012, Ley 23/1982, Decisión 351, Ley 1935/2018). | **Cumple** | `03_referente_tecnico_normativo.md` (`G3-P1 A3`) con fuentes oficiales verificadas. |
| `TdR-06` | Respaldos automáticos fuera de horario de cierre y retención mínima de 45 días (`S-02`). | **Cumple** | Ventana `03:30 a. m. COT`, WAL cada `4 h` y retención S3 `45 días` en Propuesta `v1.1`. |
| `TdR-07` | Respuesta a incidentes críticos P1 en `≤ 15 min` (`S-02`). | **Cumple** | Tabla de ANS (Sección 3) y acta de validación (`B5`). |

---

## 3. Acuerdo de Niveles de Servicio (ANS · 5 métricas medibles)

| # | Métrica ANS | Valor comprometido | Ventana de medición | Fuente de medición | Compensación por incumplimiento |
|---|---|---|---|---|---|
| 1 | **Disponibilidad mensual del sistema** | $\ge 99,9\%$ ($\le 43,2\text{ min/mes}$ caída) | Mensual (`24×7`, excluyendo mantenimientos programados `03:30–04:30 a. m.`) | Logs de *healthcheck* del Balanceador DigitalOcean y monitor externo | Crédito del `5 %` sobre la mensualidad de soporte por cada `0,1 %` por debajo de `99,9 %` (tope `20 %`). |
| 2 | **Tiempo de respuesta inicial incidente P1** *(caída caja/KDS)* | $\le 15\text{ minutos}$ *(ajustado `S-02`)* | `07:00 a. m. – 01:30 a. m.` (lunes a domingo) | Ticket con marca de tiempo en mesa de ayuda y registro de atención | Crédito del `3 %` de la mensualidad de soporte por cada incidente P1 atendido fuera de tiempo. |
| 3 | **Tiempo de respuesta API / Despacho KDS** | API p95 $\le 400\text{ ms}$ · KDS $\le 5\text{ s}$ | Mensual bajo operación normal hasta `120` concurrentes | Telemetría APM de NestJS y logs de confirmación WebSocket | Diagnóstico y optimización prioritaria en $\le 48\text{ h}$ sin costo adicional para el cliente. |
| 4 | **Objetivo de Punto de Recuperación (`RPO`)** | $\le 4\text{ horas}$ | Diario (respaldo completo `03:30 a. m.` + WAL cada `4 h`, retención `45 días`) | Reporte automático de ejecución de snapshots S3 y WAL | Revisión inmediata de replicación y crédito del `5 %` si se pierde ventana mayor a `4 h`. |
| 5 | **Objetivo de Tiempo de Recuperación (`RTO`)** | $\le 30\text{ minutos}$ | Ante falla mayor de nodo primario | Acta de incidente y prueba mensual de restauración en ambiente aislado | Crédito del `10 %` sobre la mensualidad de soporte si la restauración supera `30 min`. |
