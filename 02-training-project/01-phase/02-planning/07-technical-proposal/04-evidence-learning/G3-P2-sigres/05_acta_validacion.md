# B5 · Acta de validación con contraparte, sugerencias y ajustes (Variante D)

**Proyecto:** SIGRES — Sistema Integral de Gestión para Restaurantes  
**Fecha de reunión:** `2026-12-04` *(anterior a la entrega límite del `2026-12-05 06:00 a. m.`)*  
**Medio:** Sesión de revisión técnica y simulación de negociación  
**Participantes:**
* **Proponente / Autor:** `@julianstivencamargo` (Equipo SIGRES, Ficha 3413974)
* **Contraparte (Rol: Representante Cliente Restaurante 4 Sedes):** `@TheKelex` *(contraparte distinta al autor)*

---

## 1. Sugerencias y objeciones convertidas en requisito verificable (4 sugerencias)

| ID | Sugerencia / Objeción de la contraparte | Requisito verificable resultante | Clasificación | Prioridad | Justificación y efecto en costo / plazo |
|---|---|---|---|---|---|
| `S-01` | *«Los fines de semana cerramos caja hasta la 01:30 a. m.; hacer el respaldo a las 02:00 a. m. está muy encima».* | Ejecutar el respaldo automático completo diario a las **`03:30 a. m. COT`** (fuera de todo turno operativo). | **Aceptada** | Alta | Garantiza cero degradación en cierre nocturno. **Efecto:** `$0` costo · `0 días` plazo. |
| `S-02` | *«En hora pico del sábado, 30 min de respuesta para un fallo P1 en caja/KDS es mucho, y 30 días de backup se quedan cortos».* | Reducir tiempo de respuesta inicial **P1** de `≤ 30 min` a **`≤ 15 min`** y ampliar retención de snapshots S3 de `30` a **`45 días`**. | **Aceptada** | Alta | Protege continuidad del servicio (`99,9 %`) y auditoría mensual. **Efecto:** `+$240.000/año` en S3 (`$20.000/mes`); precio venta pasa a `$159.940.000` (aún bajo tope `$160M`). |
| `S-03` | *«El anticipo inicial del 40 % es alto para la firma; preferimos pagar más contra avances entregados».* | Ajustar esquema de hitos de pago de `40 % / 30 % / 30 %` a **`30 %` firma / `40 %` Hito H2 (Cocina operativa) / `30 %` Hito H4 (Entrega 4 sedes)**. | **Negociada** | Media | Equilibra flujo de caja del cliente manteniendo liquidez para compra de hardware en `T8`. **Efecto:** `$0` costo · `0 días` plazo. |
| `S-04` | *«¿Por qué no conectar las pantallas de reportes directamente a la base de datos PostgreSQL desde las sedes para que cargue más rápido?»* | No aplica (se mantiene consulta exclusiva vía API NestJS + RBAC). | **Rechazada** | Baja | **Argumento técnico:** Abrir el puerto `5432` a Internet rompe la arquitectura en 3 capas (`G2-P1 A4`), permite eludir el control por rol (`RNF-02`) y viola `POL-CON-02` y la Ley 1581 de 2012. |

---

## 2. Tabla de parámetros técnicos modificados (Antes vs. Después)

| # | Parámetro técnico | Antes (`v1.0`) | Después (`v1.1`) | Motivo | Impacto cuantificado (Costo / Plazo / Riesgo) | Dónde se reflejó |
|---|---|---|---|---|---|---|
| **1** | **Ventana de respaldo completo diario** | `02:00 a. m. COT` | **`03:30 a. m. COT`** | Evitar cruce con cierres de fin de semana (`S-01`) | **Costo:** `$0` · **Plazo:** `0 días` · **Riesgo:** Reduce riesgo de bloqueo en cierre de caja | Propuesta `v1.1` (§4), ANS (`B6`) |
| **2** | **Respuesta inicial P1 y Retención S3** | P1 `≤ 30 min` · Retención `30 días` | **P1 `≤ 15 min` · Retención `45 días`** | Mayor continuidad en hora pico (`S-02`) | **Costo:** `+$240.000/año` S3 (`+$264.000` en venta = `$159.940.000 < $160M`) · **Plazo:** `0 días` · **Riesgo:** Mitiga pérdida histórica | Presupuesto `B2` (nota v1.1), Propuesta `v1.1` (§4, §8, §10), ANS (`B6`) |
| **3** | **Esquema comercial de hitos de pago** | `40 % / 30 % / 30 %` | **`30 % / 40 % / 30 %`** | Acuerdo financiero (`S-03`) | **Costo:** `$0` · **Plazo:** `0 días` · **Riesgo:** Sin impacto crítico | Propuesta `v1.1` (§11) y Contrato (`B6`) |

---

## 3. Método de respaldo y garantía de recuperación (Rollback)

A solicitud expresa de la contraparte (`@TheKelex`), se deja declarado en el acta el mecanismo técnico de respaldo y las garantías de recuperación ante fallos o errores operativos:

1. **Método de respaldo (3 niveles):**
   * **Respaldo completo diario:** Snapshot y volcado lógico cifrado (`AES-256`) ejecutado automáticamente a las **`03:30 a. m. COT`** (fuera de turno operativo) hacia almacenamiento externo **DigitalOcean Spaces (S3)** con retención de **`45 días`** (`S-01`, `S-02`).
   * **Respaldo incremental continuo (`WAL` / *Point-in-Time Recovery*):** Envío continuo de registros de transacciones (*Write-Ahead Logging*) cada **`4 horas`** hacia Spaces S3, complementado con replicación hacia el nodo **PostgreSQL Réplica** dentro de la VPC privada.
   * **Prueba de integridad:** Ejecución de una prueba mensual de restauración en ambiente aislado para verificar que los respaldos son recuperables.
2. **Garantía de recuperación ante error (*Rollback*):**
   * **Rollback transaccional (ACID):** Las operaciones críticas (comandas, descuento de inventario por receta, pagos mixtos y cierre de caja) se ejecutan como transacciones atómicas en PostgreSQL; ante cualquier error, la base de datos revierte automáticamente sin dejar registros incompletos.
   * **Rollback de datos (`PITR` / Promoción de réplica):** Ante un error lógico masivo o falla de nodo primario, se ejecuta restauración puntual (*Point-in-Time Recovery*) o promoción inmediata de la réplica, garantizando **`RPO ≤ 4 horas`** y **`RTO ≤ 30 minutos`** según el ANS (`B6`).
   * **Rollback de despliegue (aplicación):** Los `2` nodos NestJS operan con imágenes Docker versionadas detrás del Balanceador, permitiendo revertir a la versión estable anterior en **`≤ 5 minutos`**.
   * **Respaldo contractual en ANS (`B6`):** El incumplimiento de `RPO > 4 h` otorga crédito del `5 %` y `RTO > 30 min` otorga crédito del `10 %` sobre la mensualidad de soporte, sin costo adicional para el cliente.

---

## 4. Confirmación escrita de validación

* **Validado por Contraparte (`@TheKelex`):** *«Confirmo las 4 variables del acta (`S-01` a `S-04`), el horario de respaldos (`03:30 a. m. COT`) me parece correcto para un restaurante, y dejo constancia de la declaración del método de respaldo y garantía de recuperación de la información en caso de error (rollback)».* — Fecha: `2026-12-04`.
* **Firmado por Autor (`@julianstivencamargo`):** `2026-12-04`.

---

## 5. Anexo: Evidencia fotográfica de la reunión

![Evidencia de reunión de validación técnica entre @julianstivencamargo y @TheKelex](./evidencia_reunion_contraparte.jpg)

*Sesión presencial de revisión y validación de la propuesta SIGRES (Variante D) entre `@julianstivencamargo` y `@TheKelex` (`2026-12-04`).*
