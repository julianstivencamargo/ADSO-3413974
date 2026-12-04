# A4 · Dimensionamiento de licencias e inventario de dependencias (Variante D)

**Proyecto:** SIGRES — Sistema Integral de Gestión para Restaurantes  
**Parámetros de entrada (Variante D):** `500` usuarios totales · `120` usuarios concurrentes · `4` sedes · `99,9 %` disponibilidad · TRM: `$4.000 COP / USD` (valores sin IVA).

---

## 1. Dimensionamiento de licencias por componente (7 componentes)

| # | Componente | Tipo de licencia | Modelo de cobro | Cantidad calculada (fórmula desde Variante D) | Costo (COP sin IVA) y periodo | Obligación de cumplimiento |
|---|---|---|---|---|---|---|
| 1 | **Sistema Operativo Servidores** (Ubuntu Server 24.04 LTS) | Open Source (`GPLv2` / varias) | Gratuita | `2 nodos app + 1 balanceador = 3` instancias (`99,9 %` HA) | `$0` · Mensual | Conservar avisos de copyright; si se modifica y redistribuye el kernel, liberar parches bajo GPLv2. |
| 2 | **Base de Datos Gestionada** (PostgreSQL 16 HA) | Open Source (`PostgreSQL License`, permisiva) + servicio gestionado | Suscripción por clúster | `1 primario + 1 réplica = 2` nodos BD (soporta `500` usuarios y `99,9 %`) | `$560.000 / mes` (`$140 USD × 4.000`) · `$6.720.000 / año` | Conservar aviso de licencia PostgreSQL; pago de suscripción mensual del servicio gestionado. |
| 3 | **Lenguaje y Framework** (TypeScript + Node.js 20 LTS + NestJS) | Open Source (`Apache 2.0` / `MIT`) | Gratuita | `2 nodos app + 4 equipos dev = 6` entornos | `$0` · Permanente | Incluir texto de licencia MIT/Apache 2.0 y atribuciones en carpeta de licencias del software. |
| 4 | **Proxy Inverso y TLS** (Nginx + Let's Encrypt ACME) | Open Source (`BSD-2-Clause`) + ACME gratuita | Gratuita | `1` balanceador + `4` subdominios/sedes (`4` sedes) | `$0` · Mensual | Mantener aviso BSD-2-Clause en documentación; renovación automática TLS cada 90 días. |
| 5 | **Cómputo en la Nube / Hosting** (2 VPS 4 vCPU / 8 GB + Balanceador + S3) | Comercial (`Suscripción IaaS`) | Suscripción por nodo | `⌈120 concurrentes / 60 por nodo⌉ = 2` nodos app + `1` LB + `200 GB` backup | `$460.000 / mes` (`$115 USD × 4.000`) · `$5.520.000 / año` | Pago mensual al proveedor IaaS y cumplimiento de términos de uso aceptable. |
| 6 | **Control de Versiones y CI/CD** (GitHub Team privado) | Comercial SaaS (`Suscripción nominal`) | Nominal (por desarrollador) | `4 integrantes del equipo = 4` asientos nominales | `$64.000 / mes` (`4 × $4 USD × 4.000`) · `$768.000 / año` | Respetar cupo de usuarios nominales, confidencialidad de repositorios y secretos CI. |
| 7 | **Herramientas de Diseño UI y Ofimática** (Figma Pro + Suite) | Comercial SaaS (`Suscripción nominal`) | Nominal (por diseñador) | `2` diseñadores UI/UX activos durante construcción | `$96.000 / mes` (`2 × $12 USD × 4.000`) · `$1.152.000 / año` | Prohibido compartir cuentas entre múltiples usuarios; uso comercial restringido a los titulares. |

* **Subtotal recurrente de licencias y nube (Año 1):** `$1.180.000 COP / mes` = **`$14.160.000 COP / año`** (sin IVA).
* **Nota de reemplazo (Anexo D):** En caso de requerir sustituir una librería propietaria o incompatible en desarrollo, el costo se estima con la fórmula `Horas de desarrollo × Tarifa/hora` (ej. `24 h × $85.000 = $2.040.000 COP`), razón por la cual se evita cualquier dependencia GPL restrictiva desde el inicio.

---

## 2. Inventario de dependencias clave del código (6 dependencias)

| # | Paquete / Librería | Propósito en SIGRES | Licencia | ¿Compatible con uso comercial? | Alerta / Obligación de cumplimiento |
|---|---|---|---|---|---|
| 1 | `@nestjs/core` y `@nestjs/common` | Framework API REST y módulos (`G2-P1`) | `MIT` | Sí (permisiva) | Sin alerta. Incluir aviso de copyright MIT en `THIRD_PARTY_NOTICES.txt`. |
| 2 | `typeorm` o `prisma` (`@prisma/client`) | ORM y acceso tipado a PostgreSQL (`G2-P1`) | `MIT` / `Apache 2.0` | Sí (permisiva) | Sin alerta. Conservar archivo `LICENSE` Apache/MIT y `NOTICE`. |
| 3 | `socket.io` | Canal WebSocket tiempo real para KDS (`RNF-17`) | `MIT` | Sí (permisiva) | Sin alerta. Mantener atribución MIT en compilación frontend/backend. |
| 4 | `argon2` | Hash criptográfico con sal para contraseñas (`POL-CON-01`) | `MIT` / `Apache 2.0` | Sí (permisiva) | Sin alerta. Verificar binarios nativos compilados en contenedor Linux x86_64. |
| 5 | `jsonwebtoken` | Emisión y verificación de tokens JWT (`RNF-02`) | `MIT` | Sí (permisiva) | Sin alerta. Mantener clave secreta fuera del código fuente. |
| 6 | `pdfkit` | Generación de tirillas/facturas y reportes PDF (`RF12`, `RF15`) | `MIT` | Sí (permisiva) | Sin alerta. Ninguna dependencia en el inventario usa `GPL` o `AGPL` (cero riesgo de contagio copyleft). |

---

## 3. Decisión y justificación de la licencia del software propio (SIGRES)

* **Licencia seleccionada para SIGRES (`FT-SW-01`):** **Licencia Comercial Propietaria por Sedes (Uso Exclusivo del Cliente — 4 Sedes)**.
* **Justificación técnica y legal (Ley 23 de 1982 y Decisión Andina 351 de 1993):**
  1. **Protección del modelo de negocio:** El restaurante contratante paga por el desarrollo e implantación a medida para sus **4 sedes**; una licencia libre permisiva (`MIT`) o copyleft (`GPL`) obligaría o permitiría a terceros redistribuir gratis el sistema a restaurantes competidores.
  2. **Compatibilidad total con dependencias:** Como todas las librerías inventariadas son permisivas (`MIT`, `Apache 2.0`, `BSD`, `PostgreSQL`), el código propio de SIGRES puede licenciarse comercialmente sin infringir cláusulas copyleft.
  3. **Alcance claro:** Se entrega derecho de uso perpetuo para las `4` sedes (`500` usuarios internos), entregando binarios/contenedores + respaldo de código en custodia según contrato (`B6`), reteniendo el equipo desarrollador la titularidad base salvo cesión expresa pactada.
