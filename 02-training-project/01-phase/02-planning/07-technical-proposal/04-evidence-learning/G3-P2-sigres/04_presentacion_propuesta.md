# B4 · Presentación a la contraparte y guion de negociación (Variante D)

**Proyecto:** SIGRES — Sistema Integral de Gestión para Restaurantes  
**Formato:** 10 diapositivas estructuradas + guion de 10 minutos · **Fecha:** `2026-12-04`

---

## 1. Propósito y estrategia de negociación

* **Objetivo:** Aprobar la propuesta técnica y comercial de SIGRES para las **4 sedes** (`500` usuarios, `120` concurrentes, `99,9 %` disponibilidad) respetando el tope presupuestal de `$160.000.000 COP`.
* **Posición ideal:** Precio de venta Año 1 de **`$159.676.000 COP` (sin IVA)** con recargo comercial del `10 %`, pago `40 % / 30 % / 30 %` y plazo de `45 días hábiles` (9 semanas).
* **Posición mínima aceptable:** **`$152.418.000 COP` (sin IVA)** reduciendo el margen comercial al `5 %` (sin recortar pruebas de carga, respaldos ni seguridad).
* **MAAN (Mejor Alternativa a un Acuerdo Negociado):** Si el cliente no puede asumir la inversión total en un solo año, proponer despliegue por fases (2 sedes en Fase 1 + 2 sedes en Fase 2) o migrar el hardware a modalidad *Renting* manteniendo el mismo software SIGRES.

---

## 2. Estructura de 10 diapositivas (Orden de interés del cliente)

| Diap. | Título | Mensaje clave y guion (10 min total) |
|---|---|---|
| **1** | **Portada y Propósito** | Presentación formal de SIGRES Multi-Sede (`4` sedes, `500` usuarios, `99,9 %` HA) y agenda de la reunión. *(0:30 min)* |
| **2** | **El Problema Actual** | Demoras entre mesa y cocina, descuadre de insumos sin recetas, errores al dividir cuentas y cero consolidación en las 4 sedes. *(1:00 min)* |
| **3** | **Beneficios para el Negocio** | Comandas en cocina en $\le 5\text{ s}$, descuento automático por receta, pagos mixtos sin fricción y control gerencial en tiempo real. *(1:00 min)* |
| **4** | **Nuestra Solución (SIGRES)** | Flujo unificado Salón (`CU-06`) → KDS Cocina (`CU-08`) → Inventario (`RF10`) → Caja (`CU-12`) → QR Clientes (`RF16/17`). *(1:00 min)* |
| **5** | **Arquitectura HA (`99,9 %`)** | Balanceador TLS 1.3, `2` nodos de aplicación activos y PostgreSQL Primario+Réplica en VPC privada (`diagrama_despliegue_4sedes.svg`). *(1:00 min)* |
| **6** | **Equipamiento y Proveedores** | Comparativa real (DigitalOcean vs AWS/GCP; Compra Mayorista vs Renting) con ahorro de `$34,26M` a 36 meses. *(1:00 min)* |
| **7** | **Inversión y Presupuesto (Año 1 y 36m)** | Año 1: `$159.676.000` sin IVA (debajo del tope `$160M`); operación Año 2 y 3: `$32.160.000/año`; `40 % / 30 % / 30 %`. *(1:30 min)* |
| **8** | **Cronograma y Ruta Crítica (`45 días`)** | EDT de 10 tareas en 9 semanas, 4 hitos verificables (`H1`–`H4`) y ruta crítica clara. *(1:00 min)* |
| **9** | **Gestión de Riesgos y ANS** | `6` riesgos con reserva de `$9.500.000` (`7,00 %`) y ANS garantizado (`99,9 %`, P1 $\le 30\text{ min}$, `RPO ≤ 4 h`, `RTO ≤ 30 min`). *(1:00 min)* |
| **10** | **Siguientes Pasos y Cierre** | Validación de sugerencias en acta, firma de contrato y arranque de `T1` (análisis multi-sede). *(1:00 min)* |

---

## 3. Objeciones anticipadas y respuestas preparadas (4 objeciones)

| # | Objeción esperada del cliente | Respuesta preparada (técnica y comercial) |
|---|---|---|
| **1** | *«El precio (`$159,67M`) está muy cerca del tope de `$160M`; si le sumamos IVA se pasa».* | El Anexo A fija el tope de `$160M` antes de IVA, y nuestro precio sin IVA (`$159,67M`) lo respeta incluyendo el `100 %` del hardware de las 4 sedes (`$33,8M`), que pasa a ser propiedad del restaurante desde el día 1. |
| **2** | *«¿Por qué comprar 2 servidores nube y base de datos HA en vez de 1 solo servidor barato?»* | Un solo servidor no cumple la disponibilidad del `99,9 %` ($\le 43,2\text{ min/mes}$); si falla en hora pico de almuerzo, las 4 sedes se detienen. Con DigitalOcean HA + Réplica el *failover* toma $< 60\text{ s}$. |
| **3** | *«¿Qué pasa si se cae el Internet en una sede en pleno sábado?»* | El kit `FT-HW-02` incluye UPS de `20 min` ante cortes eléctricos; adicionalmente podemos evaluar en el acta reforzar la contingencia operativa o usar respaldo móvil 4G/LTE del cliente. |
| **4** | *«¿Podemos exigir iPads o una marca específica de servidor para no tener problemas?»* | Por buenas prácticas y normativa neutral (Colombia Compra Eficiente), especificamos requisitos medibles ($\ge 4\text{ GB RAM}$, `Wi-Fi 5/6`, `IP52` en cocina) que garantizan desempeño sin amarrar al restaurante a sobrecostos de marca. |
