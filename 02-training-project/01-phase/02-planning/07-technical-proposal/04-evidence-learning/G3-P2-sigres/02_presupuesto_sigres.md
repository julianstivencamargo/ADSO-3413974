# B2 · Presupuesto de software y hardware (Variante D)

**Proyecto:** SIGRES — Sistema Integral de Gestión para Restaurantes  
**Libro de cálculo con fórmulas vivas:** [02_presupuesto_sigres.xlsx](./02_presupuesto_sigres.xlsx) *(4 hojas: `Parametros_y_Riesgos`, `Presupuesto_Ano1`, `Resumen_SW_HW`, `Flujo_36_Meses`)*  
**Convenciones (Anexo D):** Valores en pesos colombianos (`COP`), TRM `$4.000 COP/USD`, IVA `19 %` aplicado al final sobre el total con contingencia, y precio de venta calculado con **recargo sobre el costo del `10 %`** (`Costo × 1,10`).

---

## 1. Presupuesto detallado Año 1 (6 categorías · Trazabilidad a nodos)

| Categoría | Rubro | SW / HW | Directo / Indirecto | Único / Recurrente | Nodo / Componente en diagrama | Total Año 1 (COP) |
|---|---|---|---|---|---|---:|
| **1. Talento Humano** | Análisis, diseño, desarrollo y pruebas SIGRES (`750 h × $85.000`) | Software | Directo | Único | `Nodo App HA (NestJS + SPA)` | \$63.750.000 |
| **2. Licencias y Herr.** | GitHub Team (`4` dev) + Figma Pro (`2` diseño) × 12 meses | Software | Indirecto | Recurrente (12m) | `Transversal (CI/CD y Diseño)` | \$1.920.000 |
| **3. Hardware e Infra.** | `16` tabletas + `4` POS + `4` KDS en 4 sedes (`FT-HW-01`) | Hardware | Directo | Único | `Nodo Cliente (4 Sedes)` | \$28.000.000 |
| **3. Hardware e Infra.** | `4` kits Red Wi-Fi 6 + Switch + UPS por sede (`FT-HW-02`) | Hardware | Directo | Único | `Red Local 4 Sedes` | \$5.800.000 |
| **4. Nube y Operación** | DigitalOcean `2` Droplets + BD HA + LB + S3 `45 días` (`v1.1`) × 12m | Software | Directo | Recurrente (12m) | `Nodo Proxy LB + App HA + Datos` | \$12.480.000 |
| **5. Capacitación y Sop.** | Despliegue en 4 sedes y capacitación `500` usuarios (`70 h × $85.000`) | Software | Directo | Único | `Transversal (4 Sedes)` | \$5.950.000 |
| **5. Capacitación y Sop.** | Soporte técnico y mantenimiento ANS `99,9 %` × 12m | Software | Directo | Recurrente (12m) | `Nodo App HA + Datos` | \$18.000.000 |
| **Subtotal Base** | **Subtotal costos Año 1 (sin contingencia ni IVA)** | — | — | — | — | **\$135.900.000** |
| **6. Contingencia** | Reserva de riesgos cubiertos (`R1+R2+R3+R4`, `6,99 %` del subtotal) | Transversal | Indirecto | Único | `Transversal (Gestión Riesgos)` | \$9.500.000 |
| **Costo Total s/IVA** | **Costo total Año 1 (con contingencia, sin IVA)** | — | — | — | — | **\$145.400.000** |
| **IVA Costo (19 %)** | `19 %` sobre subtotal + contingencia (`$145.400.000 × 0,19`) | — | — | — | — | \$27.626.000 |
| **Costo Total c/IVA** | Total costos con IVA | — | — | — | — | \$173.026.000 |
| **Utilidad (10 %)** | Recargo comercial sobre el costo (`$145.400.000 × 10 %`) | — | — | — | — | \$14.540.000 |
| **Precio Venta s/IVA** | **Precio de venta Año 1 sin IVA** (`Costo × 1,10`) | — | — | — | — | **\$159.940.000** |
| **Precio Venta c/IVA** | Precio de venta Año 1 con IVA (`19 %`) | — | — | — | — | \$190.328.600 |

* **Control frente al tope de Variante D (`$160.000.000`):** Incluso tras incorporar el ajuste `S-02` del Acta de Validación (`+$240.000/año` por retención S3 de 45 días), el precio de venta Año 1 sin IVA (`$159.940.000`) **respeta el tope de `$160.000.000 COP`** con un margen de `$60.000` bajo el techo presupuestal.

---

## 2. Separación Software vs. Hardware y Flujo a 36 meses (sin IVA)

* **Software y servicios (Cat. 1, 2, 4, 5):** `\$102.100.000` (`70,22 %`)
* **Hardware e infraestructura local (Cat. 3):** `\$33.800.000` (`23,25 %`)
* **Contingencia de riesgos (Cat. 6):** `\$9.500.000` (`6,53 %`)

| Concepto | Año 1 | Año 2 | Año 3 | Total 36 meses (COP) |
|---|---:|---:|---:|---:|
| Inversión única (Desarrollo + HW + Despliegue) | \$103.500.000 | \$0 | \$0 | \$103.500.000 |
| Nube HA + BD Gestionada (DigitalOcean `v1.1`) | \$12.480.000 | \$12.480.000 | \$12.480.000 | \$37.440.000 |
| Licencias herramientas dev/diseño | \$1.920.000 | \$1.920.000 | \$1.920.000 | \$5.760.000 |
| Soporte y mantenimiento (`ANS 99,9 %`) | \$18.000.000 | \$18.000.000 | \$18.000.000 | \$54.000.000 |
| Contingencia de riesgos (Año 1) | \$9.500.000 | \$0 | \$0 | \$9.500.000 |
| **Total costo proyectado (sin IVA)** | **\$145.400.000** | **\$32.400.000** | **\$32.400.000** | **\$210.200.000** |
