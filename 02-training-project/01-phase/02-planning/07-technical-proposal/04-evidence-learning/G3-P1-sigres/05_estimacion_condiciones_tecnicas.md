# A5 · Estimación de condiciones técnicas y capacidad (Variante D)

**Proyecto:** SIGRES — Sistema Integral de Gestión para Restaurantes  
**Parámetros base (Variante D):** `500` usuarios totales · `120` usuarios concurrentes (pico) · `4` sedes · `99,9 %` disponibilidad mensual.

---

## Tabla de parámetros técnicos dimensionados (8 parámetros)

| # | Parámetro técnico | Valor estimado | Supuesto o fórmula aplicada (desde Variante D) | Coherencia con fichas / RNF |
|---|---|---|---|---|
| 1 | **Usuarios totales y concurrentes** | `500` totales (`125`/sede) · `120` concurrentes (`30`/sede) | Distribución uniforme en `4` sedes: `500 ÷ 4 = 125` usuarios registrados/sede (personal + cuentas QR activas) y `120 ÷ 4 = 30` sesiones simultáneas pico/sede. | `FT-SW-01`, `FT-HW-01`, Variante D |
| 2 | **Tasa de peticiones pico (RPS)** | `15 RPS` (pico) / `5 RPS` (promedio) | `120 concurrentes × 2,5 req/min ÷ 60 s = 5 RPS` promedio; con factor de ráfaga `3×` en hora de almuerzo = `15 RPS` pico. | `FT-SW-01` (carga 120 hilos) |
| 3 | **Tiempo de respuesta objetivo** | API $\le 400\text{ ms}$ (p95) · KDS $\le 5\text{ s}$ | Meta de rendimiento para sostener el registro completo de pedido $\le 3\text{ min}$ (`RNF-07`) y entrega de comanda a cocina $\le 5\text{ s}$ (`RNF-17`) vía WebSockets. | `FT-SW-01`, `RNF-07`, `RNF-17` |
| 4 | **Almacenamiento inicial y crecimiento anual** | Inicial: `20 GB` · Crecimiento: `+45 GB/año` · Total 36m: `160 GB SSD NVMe` | Año 0 (SO, contenedores e imágenes menú): `20 GB`. Datos transaccionales (`4 sedes × 250 pedidos/día × 365 días × 4 KB = 1,46 GB/año` + índices/auditoría/logs y retención 30 días de snapshots `~43,5 GB/año`) $\to$ `20 + (45 × 3) = 155 GB` $\to$ volumen aprovisionado `160 GB`. | `FT-SW-02`, `POL-DIS-01` |
| 5 | **Ancho de banda requerido** | `20 Mbps` simétricos/sede · `1 Gbps` en nube | `30 concurrentes/sede × 180 KB/op ÷ 60 s × 8 bits = 0,72 Mbps` base + menú QR con imágenes (`RF16`) + margen `10×` = `20 Mbps` por sede; enlace de nube `1 Gbps`. | `FT-SW-02`, `FT-HW-02` |
| 6 | **Cómputo de aplicación (CPU y RAM)** | `8 vCPU` y `16 GB RAM` (`2` nodos de `4 vCPU / 8 GB`) | `⌈120 concurrentes ÷ 60 sesiones/nodo⌉ = 2` nodos *stateless* activos en paralelo, manteniendo utilización $< 45\%$ en pico. | `FT-SW-02` |
| 7 | **Disponibilidad objetivo y caída máxima** | `99,9 %` mensual ($\le 43,2\text{ min / mes}$) | `30 días × 24 h × 60 min × (1 − 0,999) = 43,2 min/mes` máximo permitido; sostenido mediante 2 nodos app + balanceador + PostgreSQL HA primario/réplica. | `FT-SW-01`, `FT-SW-02`, Variante D |
| 8 | **Copias de seguridad (`RPO` y `RTO`)** | `RPO ≤ 4 h` · `RTO ≤ 30 min` | Archivado incremental WAL cada `4 h` (`RPO`), respaldo completo diario 02:00 a. m. y prueba mensual de restauración en ambiente aislado (`RTO ≤ 30 min`). | `FT-SW-02`, `POL-DIS-02/03` |
