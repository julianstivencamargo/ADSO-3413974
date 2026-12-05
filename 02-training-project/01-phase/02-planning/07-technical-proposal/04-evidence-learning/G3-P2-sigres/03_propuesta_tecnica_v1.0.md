# B3 · Propuesta Técnica Documentada (Versión 1.0 · Variante D)

**Proyecto:** SIGRES — Sistema Integral de Gestión para Restaurantes  
**Versión:** `1.0` · **Fecha:** `2026-12-04` · **Autor:** `@julianstivencamargo` (Ficha 3413974)  
**Vigencia de la oferta:** `30` días calendario a partir de la fecha de emisión.

---

## 1. Resumen ejecutivo

Presentamos la propuesta técnica y comercial para el diseño, construcción, suministro de equipamiento e implantación de **SIGRES** en las **4 sedes** del cliente, dimensionado para soportar **500 usuarios registrados**, **120 usuarios concurrentes en hora pico** y una disponibilidad objetivo del **99,9 % mensual**. La solución integra los flujos críticos de **Salón (meseros), Cocina (pantallas KDS en tiempo real), Caja (facturación con pagos mixtos y propina voluntaria), Inventario por recetas y Menú QR** bajo una arquitectura web de 3 capas en alta disponibilidad.

* **Inversión Año 1 (Precio de venta sin IVA):** **`$159.676.000 COP`** *(cumple el tope de `$160.000.000 COP` de la Variante D)*.
* **Plazo total de ejecución:** **`45 días hábiles` (9 semanas)** con entregas incrementales cada sprint.

---

## 2. Entendimiento de la necesidad

Actualmente la operación multi-sede enfrenta demoras en la comunicación entre salón y cocina, desactualización de existencias de insumos al despachar platos, fricciones en caja al dividir cuentas o recibir pagos mixtos, y ausencia de visibilidad consolidada de ventas entre las 4 sedes. SIGRES resuelve estos cuellos de botella digitalizando el ciclo completo **Mesa → Cocina ($\le 5\text{ s}$) → Inventario → Caja → Reportes Gerenciales**, garantizando trazabilidad por rol (`5` roles operativos) y cumplimiento estricto de la Ley 1581 de 2012 y Ley 1935 de 2018.

---

## 3. Alcance: inclusiones, exclusiones y supuestos

* **Inclusiones:**
  * Desarrollo e implantación del software SIGRES (`17` requisitos funcionales `RF01–RF17`, `5` roles RBAC).
  * Suministro de `24` terminales (`16` tabletas mesero, `4` POS caja, `4` pantallas KDS) y `4` kits de red Wi-Fi 6 + UPS (`FT-HW-01`, `FT-HW-02`).
  * Aprovisionamiento de infraestructura nube HA en DigitalOcean (`2` nodos app, balanceador TLS 1.3, PostgreSQL HA y respaldos S3).
  * Capacitación operativa para el personal de las 4 sedes y soporte técnico por 12 meses bajo ANS `99,9 %`.
* **Exclusiones:**
  * Obra civil, cableado eléctrico/estructurado y mobiliario en las 4 sedes.
  * Plan mensual de enlace a Internet comercial de cada sede y datáfonos bancarios externos.
  * Integración directa con facturación electrónica DIAN externa (fuera del alcance v1.0).
* **Supuestos:** TRM de referencia `$4.000 COP/USD`; conectividad mínima de `20 Mbps` simétricos provista por el cliente en cada sede; disponibilidad de un representante del cliente para validación al cierre de cada sprint.

---

## 4. Solución y arquitectura (Diagrama de despliegue ajustado)

SIGRES implementa una **arquitectura en 3 capas estrictas** (*Presentación SPA/KDS → Lógica de Negocio NestJS con patrones Strategy y Facade → Datos PostgreSQL 3FN*) sobre una topología en **alta disponibilidad (`99,9 %`)** sin puntos únicos de falla:

![Arquitectura de despliegue 4 sedes](./diagrama_despliegue_4sedes.svg)

* **Nodos Cliente (4 Sedes):** `16` tabletas de salón, `4` POS de caja y `4` pantallas KDS conectados por red local Wi-Fi 6 aislada (VLAN separada para clientes QR) y respaldados por UPS (`≥ 20 min`), comunicándose por **`HTTPS/WSS (puerto 443)`** con TLS 1.3.
* **Nodo Proxy y Balanceador:** Balanceador activo-activo con terminación TLS 1.3 y *healthchecks* cada `10 s`, reenviando por **`HTTP/WS interno (puerto 3000)`** en VPC privada.
* **Nodos Aplicación HA (2 Droplets, `8 vCPU / 16 GB RAM`):** Ejecutan instancias *stateless* de la API NestJS y el Gateway WebSocket KDS (`15 RPS` pico, `≤ 400 ms` p95).
* **Nodo Datos Gestionado:** Clúster PostgreSQL Primario + Réplica con *failover* `< 60 s` en **`TCP/TLS (puerto 5432)`** cerrado a Internet, más almacenamiento S3 para respaldos diarios y WAL cada `4 h`.

---

## 5. Especificaciones técnicas

El detalle completo de especificaciones neutrales, normatividad y capacidad técnica se encuentra en el **Producto 1 (`G3-P1-sigres`)**:
* Plantilla y 4 fichas técnicas medibles sin marcas: [01_formato_ficha_tecnica.md](../G3-P1-sigres/01_formato_ficha_tecnica.md) y [02_fichas_tecnicas_diligenciadas.md](../G3-P1-sigres/02_fichas_tecnicas_diligenciadas.md).
* Referentes legales vigentes (Ley 1581/2012, Decreto 1074/2015, Ley 23/1982, Decisión 351/1993, ISO/IEC 25010, Ley 1935/2018): [03_referente_tecnico_normativo.md](../G3-P1-sigres/03_referente_tecnico_normativo.md).
* Licenciamiento (`7` componentes, `6` dependencias `MIT/Apache`) y capacidad (`8` parámetros): [04_dimensionamiento_licencias.md](../G3-P1-sigres/04_dimensionamiento_licencias.md) y [05_estimacion_condiciones_tecnicas.md](../G3-P1-sigres/05_estimacion_condiciones_tecnicas.md).

---

## 6. Metodología, cronograma, EDT y ruta crítica calculada

El proyecto se ejecuta con **Scrum** en Sprints cortos con validación incremental. La **Estructura de Desglose de Trabajo (EDT)** consta de **10 tareas (`45 días hábiles` = 9 semanas)**:

| ID | Tarea EDT | Duración (días) | Predecesoras | ES | EF | LS | LF | Holgura (días) | ¿Ruta Crítica? |
|---|---|---:|---|---:|---:|---:|---:|---:|---|
| `T1` | Análisis conceptual multi-sede (`RF01–RF17`) | 5 | — | 0 | 5 | 0 | 5 | **0** | **Sí** |
| `T2` | Diseño 3 capas, BD 3FN y seguridad *(Hito H1: Planos aprobados)* | 6 | `T1` | 5 | 11 | 5 | 11 | **0** | **Sí** |
| `T3` | Aprovisionamiento Nube HA + Módulo Auth/RBAC | 5 | `T2` | 11 | 16 | 11 | 16 | **0** | **Sí** |
| `T4` | Módulo Salón, Mesas y Pedidos (`CU-06`) | 7 | `T3` | 16 | 23 | 16 | 23 | **0** | **Sí** |
| `T5` | Módulo Cocina KDS WebSockets (`CU-08`) *(Hito H2: Flujo cocina)* | 6 | `T4` | 23 | 29 | 23 | 29 | **0** | **Sí** |
| `T6` | Módulo Inventario/Recetas y Menú QR (`RF08–11, 16–17`) | 6 | `T3` | 16 | 22 | 29 | 35 | 13 | No |
| `T7` | Módulo Facturación, Pagos Mixtos y Reportes (`CU-12–15`) | 6 | `T5` | 29 | 35 | 29 | 35 | **0** | **Sí** |
| `T8` | Compra y alistamiento hardware `4` sedes (`FT-HW-01/02`) | 10 | `T2` | 11 | 21 | 30 | 40 | 19 | No |
| `T9` | Pruebas integrales, carga (`120` conc.) y seguridad *(Hito H3: QA)* | 5 | `T6`, `T7` | 35 | 40 | 35 | 40 | **0** | **Sí** |
| `T10` | Despliegue 4 sedes y capacitación `500` usuarios *(Hito H4: Cierre)* | 5 | `T8`, `T9` | 40 | 45 | 40 | 45 | **0** | **Sí** |

* **Ruta Crítica calculada:** **`T1 → T2 → T3 → T4 → T5 → T7 → T9 → T10`** (**`45 días hábiles`**, holgura `0`). Cualquier retraso en estas 8 tareas retrasa la entrega final.

---

## 7. Equipo y roles

| Rol en el proyecto | Responsabilidad principal | Dedicación |
|---|---|---|
| **Líder Técnico / Arquitecto** | Diseño 3 capas, infraestructura nube HA, seguridad RBAC y control de calidad. | Tiempo completo |
| **Desarrollador Backend / BD** | API NestJS, WebSockets KDS, modelo PostgreSQL 3FN, respaldos y pruebas de carga. | Tiempo completo |
| **Desarrollador Frontend / UX** | SPA Mesero, pantalla KDS Cocina, módulo Caja y Menú QR accesible. | Tiempo completo |
| **Analista QA / Despliegue** | Pruebas funcionales/seguridad, alistamiento hardware 4 sedes, actas y capacitación. | Tiempo completo |

---

## 8. Costos y presupuesto

El desglose financiero completo con fórmulas vivas se encuentra en [02_presupuesto_sigres.md](./02_presupuesto_sigres.md) y [02_presupuesto_sigres.xlsx](./02_presupuesto_sigres.xlsx):
* **Subtotal costos Año 1 (6 categorías base):** `\$135.660.000 COP`
* **Reserva de contingencia (`R1–R4`, `7,00 %`):** `\$9.500.000 COP`
* **Costo total Año 1 (sin IVA):** `\$145.160.000 COP`
* **Precio de venta Año 1 (sin IVA, recargo `10 %`):** **`\$159.676.000 COP`** (`\$190.014.440 COP` con IVA 19 %).
* **Operación recurrente Año 2 y Año 3:** `\$32.160.000 COP / año` sin IVA (`\$209.480.000 COP` costo total a 36 meses).

---

## 9. Matriz de riesgos (6 riesgos · Anexo B)

| N.º | Riesgo | Causa | Prob. | Impacto (COP) | Valor esperado (COP) | Respuesta | Responsable |
|---|---|---|---:|---:|---:|---|---|
| `R1` | Retraso en entrega o instalación de hardware en 4 sedes | Demoras logísticas de distribuidor mayorista | `20 %` | \$18.000.000 | **\$3.600.000** *(Cubierto)* | **Mitigar:** orden de compra temprana en `T2` y stock de 1 equipo de respaldo. | Analista QA / Despliegue |
| `R2` | Caída de red local o energía en hora pico | Inestabilidad eléctrica o saturación Wi-Fi | `15 %` | \$16.000.000 | **\$2.400.000** *(Cubierto)* | **Mitigar:** UPS de 20 min y VLAN separada en `FT-HW-02`. | Líder Técnico |
| `R3` | Latencia KDS superior a `5 s` con `120` concurrentes | Cuello de botella en consultas o eventos | `15 %` | \$14.000.000 | **\$2.100.000** *(Cubierto)* | **Mitigar:** pruebas de carga k6 en `T9` y caché de menú en memoria. | Desarrollador Backend |
| `R4` | Variación de TRM sobre `\$4.000` en suscripción nube | Volatilidad cambiaria COP/USD | `20 %` | \$7.000.000 | **\$1.400.000** *(Cubierto)* | **Mitigar:** reserva de contingencia cambiaria en Año 1. | Líder Técnico |
| `R5` | Indisponibilidad del proveedor IaaS DigitalOcean | Falla de zona en centro de datos | `5 %` | \$20.000.000 | \$1.000.000 *(No cubierto)* | **Transferir:** SLA contractual `99,95 %` + réplica y snapshots S3. | Proveedor IaaS |
| `R6` | Rotación de personal operativo en 4 sedes | Ingreso de meseros o cajeros nuevos | `10 %` | \$6.000.000 | \$600.000 *(No cubierto)* | **Aceptar:** entrega de guías rápidas y videos de inducción. | Cliente / Administrador |

* **Reserva de contingencia (`R1+R2+R3+R4`):** **`\$9.500.000 COP`** (`7,00 %` del subtotal base).

---

## 10. Garantías y soporte

* **Garantía de software:** `12` meses sobre defectos de funcionamiento respecto a los requisitos aprobados, sin costo adicional.
* **Garantía de hardware:** `12` meses en terminales/baterías (`FT-HW-01`) y `24` meses en equipos de red (`FT-HW-02`).
* **Acuerdo de Niveles de Servicio (ANS):** Disponibilidad mensual `99,9 %` ($\le 43,2\text{ min/mes}$), atención a incidentes críticos P1 en $\le 30\text{ min}$, `RPO ≤ 4 h` y `RTO ≤ 30 min`.

---

## 11. Condiciones comerciales y propiedad intelectual

* **Forma de pago sugerida:** `40 %` a la firma (hito compra hardware + inicio), `30 %` al Hito H2 (flujo cocina operativo), `30 %` contra acta de entrega a satisfacción en las 4 sedes (Hito H4). Pagos mensuales recurrentes de nube y soporte a partir del mes 1 de operación.
* **Propiedad intelectual (Ley 23 de 1982 y Decisión Andina 351 de 1993):** Se otorga al cliente licencia comercial perpetua de uso exclusivo de SIGRES para sus `4` sedes (`500` usuarios internos), respetando las licencias permisivas `MIT/Apache 2.0` de terceros.

---

## 12. Vigencia de la oferta y anexos

* **Vigencia:** Esta propuesta v1.0 tiene validez de **`30` días calendario** a partir del `2026-12-04`.
* **Anexos vinculados:** [01_analisis_comparativo_proveedores.md](./01_analisis_comparativo_proveedores.md) · [02_presupuesto_sigres.xlsx](./02_presupuesto_sigres.xlsx) · [diagrama_despliegue_4sedes.svg](./diagrama_despliegue_4sedes.svg) · Carpetas `G3-P1-sigres`, `G2-P1-sigres` y `G1-P1-sigres`.
