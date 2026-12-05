# B7 · Propuesta Técnica Ajustada (Versión 1.1 · Variante D)

**Proyecto:** SIGRES — Sistema Integral de Gestión para Restaurantes  
**Versión:** `1.1` *(Ajustada tras validación con contraparte)* · **Fecha:** `2026-12-04` · **Autor:** `@julianstivencamargo` (Ficha 3413974)  
**Vigencia de la oferta:** `30` días calendario a partir del `2026-12-04`.

---

## Control de cambios (`v1.0 → v1.1`)

| Versión | Fecha | Origen del cambio | Sección afectada | Cambio realizado (Antes → Después) |
|---|---|---|---|---|
| `1.0` | `2026-12-04` | Emisión inicial | Todas (`§1–§12`) | Versión base de la propuesta técnica para Variante D (`$159.676.000` sin IVA). |
| **`1.1`** | **`2026-12-04`** | **Acta [05_acta_validacion.md](./05_acta_validacion.md) (`S-01`)** | `§4` (*Solución*), `B6` (*ANS*) | Ventana de respaldo automático y mantenimiento: `02:00 a. m.` $\to$ **`03:30 a. m. COT`**. |
| **`1.1`** | **`2026-12-04`** | **Acta [05_acta_validacion.md](./05_acta_validacion.md) (`S-02`)** | `§4`, `§8`, `§10`, `B2` | Respuesta inicial **P1**: `≤ 30 min` $\to$ **`≤ 15 min`**; retención S3: `30` $\to$ **`45 días`** (`+$240.000/año` en nube $\to$ Precio venta Año 1 = **`$159.940.000` sin IVA**). |
| **`1.1`** | **`2026-12-04`** | **Acta [05_acta_validacion.md](./05_acta_validacion.md) (`S-03`)** | `§11` (*Condiciones*), `B6` | Hitos de pago: `40 % / 30 % / 30 %` $\to$ **`30 %` firma / `40 %` Hito H2 / `30 %` Hito H4**. |

---

## 1. Resumen ejecutivo

Propuesta técnica y comercial definitiva (`v1.1`) para el diseño, construcción, suministro de equipamiento e implantación de **SIGRES** en las **4 sedes** del cliente (`500` usuarios registrados, `120` concurrentes en hora pico y disponibilidad del **99,9 % mensual**). Incorpora las mejoras acordadas en el acta de validación (`03:30 a. m.` respaldos, `≤ 15 min` respuesta P1, `45 días` retención S3 y esquema de pagos `30/40/30`).

* **Inversión Año 1 (Precio de venta sin IVA `v1.1`):** **`$159.940.000 COP`** *(bajo el tope de `$160.000.000 COP` de Variante D)*.
* **Plazo total de ejecución:** **`45 días hábiles` (9 semanas)**.

## 2. Entendimiento de la necesidad
*(Se mantiene de v1.0)*: Digitalización integral de las 4 sedes en el flujo **Mesa → Cocina KDS ($\le 5\text{ s}$) → Inventario por Receta → Caja (Pagos mixtos y propina voluntaria) → Menú QR y Reportes Gerenciales**.

## 3. Alcance: inclusiones, exclusiones y supuestos
*(Se mantiene de v1.0)*: Incluye `17` RF, `24` terminales + `4` kits red/UPS, infraestructura DigitalOcean HA, capacitación y soporte 12 meses. Excluye obra civil, internet de sedes, datáfonos externos y facturación electrónica DIAN externa.

## 4. Solución y arquitectura (`v1.1`)
Arquitectura en **3 capas estrictas** sobre [diagrama_despliegue_4sedes.svg](./diagrama_despliegue_4sedes.svg): `4` sedes por `HTTPS/WSS (443)` → Balanceador DigitalOcean TLS 1.3 → `2` nodos NestJS HA (`8 vCPU / 16 GB`) → PostgreSQL Primario+Réplica en VPC privada (`5432`) + **Spaces S3 con snapshots a las `03:30 a. m. COT` y retención de `45 días`** *(ajustado `S-01`, `S-02`)*; se mantiene prohibido el acceso directo desde UI a BD (`S-04` rechazada).

## 5. Especificaciones técnicas
Remite a `G3-P1-sigres`: [01_formato_ficha_tecnica.md](../G3-P1-sigres/01_formato_ficha_tecnica.md), [02_fichas_tecnicas_diligenciadas.md](../G3-P1-sigres/02_fichas_tecnicas_diligenciadas.md), [03_referente_tecnico_normativo.md](../G3-P1-sigres/03_referente_tecnico_normativo.md), [04_dimensionamiento_licencias.md](../G3-P1-sigres/04_dimensionamiento_licencias.md) y [05_estimacion_condiciones_tecnicas.md](../G3-P1-sigres/05_estimacion_condiciones_tecnicas.md).

## 6. Metodología, cronograma, EDT y ruta crítica (`45 días`)
*(Se mantiene de v1.0)*: `10` tareas EDT (`T1`–`T10`) en Scrum, `4` hitos (`H1`–`H4`) y ruta crítica **`T1 → T2 → T3 → T4 → T5 → T7 → T9 → T10`** (`45 días hábiles`, holgura `0`).

## 7. Equipo y roles
*(Se mantiene de v1.0)*: Líder Técnico/Arquitecto, Desarrollador Backend/BD, Desarrollador Frontend/UX y Analista QA/Despliegue.

## 8. Costos y presupuesto (`v1.1`)
Desglose completo con fórmulas vivas en [02_presupuesto_sigres.xlsx](./02_presupuesto_sigres.xlsx) y [02_presupuesto_sigres.md](./02_presupuesto_sigres.md):
* **Subtotal base Año 1 (`v1.1`):** `\$135.900.000 COP` (incluye `+$240.000/año` S3 45 días).
* **Reserva de contingencia (`R1–R4`, `6,99 %`):** `\$9.500.000 COP`.
* **Costo total Año 1 (sin IVA):** `\$145.400.000 COP`.
* **Precio de venta Año 1 (sin IVA, recargo `10 %`):** **`\$159.940.000 COP`** (`\$190.328.600 COP` con IVA 19 %).
* **Operación recurrente Año 2 y Año 3:** `\$32.400.000 COP / año` sin IVA (`\$210.200.000 COP` costo total a 36 meses).

## 9. Matriz de riesgos
*(Se mantiene de v1.0)*: `6` riesgos (`R1`–`R6`), reserva de contingencia `\$9.500.000` (`R1+R2+R3+R4`).

## 10. Garantías y soporte (`v1.1`)
* Garantía `12` meses software/terminales y `24` meses red.
* **ANS actualizado (`B6`):** Disponibilidad `99,9 %` ($\le 43,2\text{ min/mes}$), **respuesta inicial P1 $\le 15\text{ min}$** *(ajustado `S-02`)*, API $\le 400\text{ ms}$, KDS $\le 5\text{ s}$, `RPO ≤ 4 h` (respaldo diario `03:30 a. m.` + WAL cada `4 h` en S3 por `45 días`) y `RTO ≤ 30 min` (rollback ACID, PITR/réplica en caliente y reversión Docker `≤ 5 min`, detallado en [05_acta_validacion.md](./05_acta_validacion.md)).

## 11. Condiciones comerciales, propiedad intelectual y terminación (`v1.1`)
* **Forma de pago ajustada (`S-03`):** **`30 %`** a la firma (`$47.982.000` s/IVA), **`40 %`** al Hito H2 (`$63.976.000` s/IVA) y **`30 %`** al Hito H4 (`$47.982.000` s/IVA).
* **Propiedad intelectual:** Licencia comercial perpetua de uso exclusivo de SIGRES para las `4` sedes (`500` usuarios) bajo Ley 23/1982 y Decisión Andina 351/1993.
* **Causales de terminación:** Incumplimiento grave de ANS no subsanado en 15 días hábiles o mutuo acuerdo por escrito con liquidación de entregables aprobados.

## 12. Vigencia de la oferta y anexos
Oferta válida por **`30` días calendario** desde el `2026-12-04`. Anexos: [01_analisis_comparativo_proveedores.md](./01_analisis_comparativo_proveedores.md), [02_presupuesto_sigres.xlsx](./02_presupuesto_sigres.xlsx), [05_acta_validacion.md](./05_acta_validacion.md), [06_contrato_tdr_ans.md](./06_contrato_tdr_ans.md) y [diagrama_despliegue_4sedes.svg](./diagrama_despliegue_4sedes.svg).
