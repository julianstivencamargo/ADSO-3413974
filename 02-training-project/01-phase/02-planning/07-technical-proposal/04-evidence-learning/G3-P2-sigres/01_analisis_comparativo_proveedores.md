# B1 · Análisis comparativo de proveedores (Variante D)

**Proyecto:** SIGRES — Sistema Integral de Gestión para Restaurantes  
**Parámetros de Variante D:** `500` usuarios totales · `120` concurrentes · `4` sedes · `99,9 %` disponibilidad · TRM `$4.000 COP / USD` · Fecha de consulta: `2026-12-02`.  
**Hoja de cálculo con fórmulas vivas (matrices ponderadas y TCO 36 meses):** [01_comparativo_tco_36m.xlsx](./01_comparativo_tco_36m.xlsx)

---

## 1. Criterios de evaluación ponderados (Suman 100 %)

| # | Criterio | Peso (%) | Qué evalúa |
|---|---|---:|---|
| 1 | **Costo Total de Propiedad (TCO 36 meses)** | `30 %` | Adquisición, licencias/suscripciones, soporte, operación y capacitación a 36 meses. |
| 2 | **Disponibilidad / Garantía (`99,9 %`)** | `25 %` | SLA contractual de nube ($\ge 99,95\%$) o garantía de reposición en hardware. |
| 3 | **Capacidad y Desempeño (`120` concurrentes)** | `20 %` | Recursos CPU/RAM/Red para sostener `15 RPS` pico y KDS $\le 5\text{ s}$. |
| 4 | **Facilidad de operación y soporte en Colombia** | `15 %` | Tiempo de gestión por equipo de 4 personas, facturación y soporte local. |
| 5 | **Seguridad y cumplimiento normativo** | `10 %` | Certificación ISO 27001 / SOC 2, VPC privada y cifrado en reposo/tránsito. |
| — | **TOTAL** | **`100 %`** | — |

---

## 2. Categoría 1 · Infraestructura en la Nube y Base de Datos Gestionada (`FT-SW-02`)

### Alternativas reales evaluadas (consultadas `2026-12-02`)
1. **Alternativa 1 (Recomendada) — DigitalOcean (2 Droplets 4 vCPU/8 GB + Managed PostgreSQL HA + LB + Spaces 250 GB):** Precio predecible sin cargos ocultos de transferencia (`$255 USD/mes` = `$1.020.000 COP/mes`). Fuente: [DigitalOcean Pricing](https://www.digitalocean.com/pricing) (`2026-12-02`).
2. **Alternativa 2 (Mejor descartada) — Amazon Web Services (2 EC2 t3.xlarge + RDS PostgreSQL Multi-AZ + ALB + S3):** Máxima cobertura global y SLA `99,95 %`, pero mayor costo mensual por Multi-AZ y transferencia de salida (`$345 USD/mes` = `$1.380.000 COP/mes`). Fuente: [AWS Pricing Calculator](https://calculator.aws/) (`2026-12-02`).
3. **Alternativa 3 — Google Cloud Platform (2 e2-standard-4 + Cloud SQL HA + Cloud LB):** Excelente red, pero costo superior en Cloud SQL HA y mayor curva de administración IAM (`$360 USD/mes` = `$1.440.000 COP/mes`). Fuente: [GCP Pricing](https://cloud.google.com/pricing) (`2026-12-02`).

### Matriz ponderada (Escala 1 a 5)

| Criterio (Peso) | DigitalOcean | AWS | GCP |
|---|---:|---:|---:|
| TCO 36 meses (`30 %`) | **5,0** (`1,50`) | 3,5 (`1,05`) | 3,2 (`0,96`) |
| Disponibilidad `99,9 %` (`25 %`) | 4,5 (`1,13`) | **5,0** (`1,25`) | **5,0** (`1,25`) |
| Capacidad `120` concurrentes (`20 %`) | 4,5 (`0,90`) | **5,0** (`1,00`) | 4,8 (`0,96`) |
| Facilidad operación (`15 %`) | **5,0** (`0,75`) | 3,8 (`0,57`) | 3,8 (`0,57`) |
| Seguridad / Cumplimiento (`10 %`) | 4,5 (`0,45`) | **5,0** (`0,50`) | **5,0** (`0,50`) |
| **Puntaje Ponderado Total** | **4,73 / 5,00** | **4,37 / 5,00** | **4,24 / 5,00** |

### TCO a 36 meses · Categoría 1 (COP sin IVA)

| Rubro del TCO (36 meses) | Recomendada: DigitalOcean | Mejor descartada: AWS |
|---|---:|---:|
| **1. Adquisición / Aprovisionamiento inicial** (configuración IaC) | \$1.700.000 | \$2.550.000 |
| **2. Licencias / Suscripción IaaS+BD (36 meses)** (`$1.020.000` vs `$1.380.000`/mes) | \$36.720.000 | \$49.680.000 |
| **3. Soporte y monitoreo técnico** (incluido en plan + horas gestión) | \$3.600.000 | \$5.400.000 |
| **4. Operación (egreso de red y snapshots adicionales)** | \$1.800.000 | \$4.200.000 |
| **5. Capacitación del equipo en plataforma** | \$850.000 | \$1.700.000 |
| **TCO TOTAL 36 MESES (Categoría 1)** | **\$44.670.000** | **\$63.530.000** |

---

## 3. Categoría 2 · Hardware de Punto de Venta, KDS y Red por Sede (`FT-HW-01`, `FT-HW-02`)

### Alternativas reales evaluadas (4 sedes: 16 tabletas + 4 POS + 4 KDS + 4 kits red/UPS · `2026-12-02`)
1. **Alternativa 1 (Recomendada) — Compra directa a Distribuidor Mayorista Tecnológico Nacional (Equipos Android/Windows + Red Wi-Fi 6 + UPS):** Propiedad total de los 28 activos desde el día 1 y menor costo a 36 meses. Fuente: [Catálogo Alkosto / Distribuidores Colombia](https://www.alkosto.com/) (`2026-12-02`).
2. **Alternativa 2 (Mejor descartada) — Arrendamiento operativo (*Renting*) tecnológico a 36 meses con reposición:** Cuota mensual por sede sin inversión inicial alta, pero costo acumulado superior al 35 % en 3 años (`$1.450.000/mes` las 4 sedes). Fuente: [Referencias Renting TI Colombia](https://www.rentingcolombia.com/) (`2026-12-02`).
3. **Alternativa 3 — Compra minorista por unidades sueltas sin contrato de garantía corporativa:** Mayor precio unitario y tiempos lentos de garantía por separado. Fuente: [Mercado Libre Colombia](https://www.mercadolibre.com.co/) (`2026-12-02`).

### Matriz ponderada (Escala 1 a 5)

| Criterio (Peso) | Compra Mayorista (Rec.) | Renting 36m (Desc.) | Compra Minorista |
|---|---:|---:|---:|
| TCO 36 meses (`30 %`) | **4,8** (`1,44`) | 3,4 (`1,02`) | 3,8 (`1,14`) |
| Disponibilidad / Garantía (`25 %`) | 4,3 (`1,08`) | **5,0** (`1,25`) | 3,2 (`0,80`) |
| Desempeño en 4 sedes (`20 %`) | **4,8** (`0,96`) | 4,6 (`0,92`) | 4,2 (`0,84`) |
| Facilidad soporte (`15 %`) | 4,4 (`0,66`) | **4,8** (`0,72`) | 3,0 (`0,45`) |
| Seguridad / Cumplimiento (`10 %`) | **4,5** (`0,45`) | 4,5 (`0,45`) | 3,5 (`0,35`) |
| **Puntaje Ponderado Total** | **4,59 / 5,00** | **4,36 / 5,00** | **3,58 / 5,00** |

### TCO a 36 meses · Categoría 2 (COP sin IVA)

| Rubro del TCO (36 meses) | Recomendada: Compra Mayorista | Mejor descartada: Renting 36m |
|---|---:|---:|
| **1. Adquisición** (`24` terminales + `4` kits red/UPS) | \$33.800.000 | \$0 |
| **2. Licencias / Canon de arrendamiento (36 meses)** | \$0 | \$52.200.000 |
| **3. Soporte y mantenimiento preventivo (baterías/limpieza)** | \$3.600.000 | \$1.200.000 |
| **4. Operación (consumibles, soportes VESA y repuestos menores)** | \$2.400.000 | \$1.800.000 |
| **5. Capacitación de uso y cuidado en 4 sedes** | \$1.200.000 | \$1.200.000 |
| **TCO TOTAL 36 MESES (Categoría 2)** | **\$41.000.000** | **\$56.400.000** |

* **Conclusión ejecutiva:** Seleccionar **DigitalOcean** (Cat. 1) + **Compra Mayorista** (Cat. 2) ahorra **`$34.260.000 COP`** a 36 meses frente a las segundas mejores alternativas y mantiene el presupuesto Año 1 dentro del tope de **`$160.000.000 COP`** de la Variante D.
