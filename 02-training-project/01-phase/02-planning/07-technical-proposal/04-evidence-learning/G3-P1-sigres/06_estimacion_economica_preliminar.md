# A6 · Estimación preliminar de condiciones económicas (Variante D)

**Proyecto:** SIGRES — Sistema Integral de Gestión para Restaurantes  
**Hoja de cálculo con fórmulas vivas:** [06_estimacion_economica_preliminar.xlsx](./06_estimacion_economica_preliminar.xlsx) *(4 hojas: `Parametros_D`, `Esfuerzo_Desarrollo`, `Proyeccion_12_36m`, `Supuestos_Exclusiones`)*  
**Método de estimación declarado:** **Estimación Ascendente por Estructura de Desglose de Trabajo (WBS/EDT)** (`horas por módulo × tarifa de $85.000 COP/hora`), clasificando costos **directos e indirectos** y **únicos y recurrentes** a 12 y 36 meses.  
**Rango de error preliminar:** **`-10 %` a `+25 %`** (rango presupuestario estándar PMI en fase de planeación).

---

## 1. Esfuerzo de desarrollo e implantación (10 ítems · Directo · Pago único)

| ID | Ítem de esfuerzo | Clasificación | Horas | Tarifa (COP/h) | Subtotal (COP) | Fórmula `.xlsx` |
|---|---|---|---:|---:|---:|---|
| `E-01` | Análisis conceptual y levantamiento multi-sede (`RF01–RF17`) | Directo | 60 | \$85.000 | \$5.100.000 | `=D2*E2` |
| `E-02` | Diseño arquitectura 3 capas, BD 3FN y seguridad | Directo | 70 | \$85.000 | \$5.950.000 | `=D3*E3` |
| `E-03` | Módulo Seguridad, Autenticación JWT y 5 Roles (RBAC) | Directo | 60 | \$85.000 | \$5.100.000 | `=D4*E4` |
| `E-04` | Módulo Salón, Mesas y Toma de Pedidos (`CU-06`) | Directo | 110 | \$85.000 | \$9.350.000 | `=D5*E5` |
| `E-05` | Módulo Cocina KDS WebSockets en tiempo real (`CU-08`) | Directo | 100 | \$85.000 | \$8.500.000 | `=D6*E6` |
| `E-06` | Módulo Catálogo, Recetas e Inventario (`RF08–RF11`) | Directo | 90 | \$85.000 | \$7.650.000 | `=D7*E7` |
| `E-07` | Módulo Facturación, Pagos Mixtos y Propinas (`CU-12–14`) | Directo | 110 | \$85.000 | \$9.350.000 | `=D8*E8` |
| `E-08` | Módulo Menú QR, Consumo y Reportes Gerenciales (`RF15–17`) | Directo | 70 | \$85.000 | \$5.950.000 | `=D9*E9` |
| `E-09` | Pruebas integrales, carga (`120` concurrentes) y seguridad | Directo | 80 | \$85.000 | \$6.800.000 | `=D10*E10` |
| `E-10` | Despliegue 4 sedes, migración y capacitación (`500` usuarios) | Directo | 70 | \$85.000 | \$5.950.000 | `=D11*E11` |
| **TOTAL** | **Total esfuerzo de desarrollo e implantación** | **Directo** | **820** | — | **\$69.700.000** | `=SUM(F2:F11)` |

---

## 2. Proyección económica preliminar a 12 y 36 meses (COP sin IVA)

| Concepto | Directo / Indirecto | Único / Recurrente | Base / Mes | Total 12 meses | Total 36 meses |
|---|---|---|---:|---:|---:|
| Desarrollo e implantación SIGRES (`E-01` a `E-10`) | Directo | Único | \$69.700.000 | \$69.700.000 | \$69.700.000 |
| Hardware 4 sedes (`16` tabletas + `4` POS + `4` KDS + `4` red/UPS) | Directo | Único | \$33.800.000 | \$33.800.000 | \$33.800.000 |
| Infraestructura nube HA + BD Gestionada PostgreSQL | Directo | Recurrente (Mensual) | \$1.020.000 | \$12.240.000 | \$36.720.000 |
| Herramientas desarrollo y diseño (GitHub Team + Figma) | Indirecto | Recurrente (Mensual) | \$160.000 | \$1.920.000 | \$5.760.000 |
| Soporte y mantenimiento continuo (ANS `99,9 %`) | Directo | Recurrente (Mensual) | \$1.500.000 | \$18.000.000 | \$54.000.000 |
| **Subtotal preliminar (sin IVA)** | **Directo + Indirecto** | **Total** | — | **\$135.660.000** | **\$199.980.000** |
| *Rango de error inferior (`-10 %`)* | *Control PMI* | *Rango* | — | *\$122.094.000* | *\$179.982.000* |
| *Rango de error superior (`+25 %`)* | *Control PMI* | *Rango* | — | *\$169.575.000* | *\$249.975.000* |
| *IVA de referencia (`19 %`)* | *Impuesto* | *Referencia* | — | *\$25.775.400* | *\$37.996.200* |
| *Total preliminar con IVA (referencia)* | *Total* | *Con IVA* | — | *\$161.435.400* | *\$237.976.200* |

* **Control frente al tope de Variante D (`$160.000.000` año 1):** El subtotal preliminar sin IVA del primer año (`$135.660.000`) deja un margen de **`$24.340.000 COP`** para cubrir la reserva de contingencia de riesgos y utilidad en `G3-P2 (B2)`.

---

## 3. Supuestos y exclusiones declaradas

* **Supuestos:**
  1. TRM fija de referencia de `$4.000 COP/USD` según Anexo A de `Rubricas_G3.md`.
  2. Tarifa promedio de `$85.000 COP/hora` incluye carga prestacional del equipo de 4 desarrolladores.
  3. Rango de error preliminar de `-10 %` a `+25 %`, refinado posteriormente en el presupuesto definitivo `B2`.
* **Exclusiones:**
  1. No incluye adecuaciones eléctricas, cableado estructurado de obra civil ni mobiliario en las 4 sedes.
  2. No incluye el plan mensual de internet comercial de cada sede ni datáfonos bancarios externos.
  3. No incluye integración con facturación electrónica DIAN externa (fuera del alcance del SRS v1.0).
