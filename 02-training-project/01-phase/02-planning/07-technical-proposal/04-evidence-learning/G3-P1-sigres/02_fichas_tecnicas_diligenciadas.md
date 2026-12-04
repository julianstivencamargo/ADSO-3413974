# A2 · Fichas técnicas diligenciadas (Variante D)

**Proyecto:** SIGRES — Sistema Integral de Gestión para Restaurantes  
**Parámetros de Variante D:** 500 usuarios totales · 120 usuarios concurrentes (pico) · 4 sedes · 99,9 % disponibilidad mensual · Tope año 1: \$160.000.000 COP.  
**Regla de neutralidad:** Ninguna ficha exige marca o modelo comercial; todos los requisitos son medibles con valor, unidad y método de verificación.

---

## Ficha 1 (`FT-SW-01`) · Software propio: Plataforma Web y API SIGRES

| Campo | Especificación |
|---|---|
| **1. Código de ficha** | `FT-SW-01` |
| **2. Nombre del elemento** | Plataforma Integral de Gestión para Restaurantes SIGRES (Backend API + SPA Web + KDS) |
| **3. Categoría** | Software propio |
| **4. Descripción técnica** | Sistema transaccional multi-sede en arquitectura de 3 capas estrictas para toma de pedidos, despacho en tiempo real a cocina (KDS), control de inventario por receta, facturación con pagos mixtos y consulta QR. |
| **5. Edición / Arquitectura** | Aplicación web SPA HTML5/TypeScript y API REST/WebSocket en contenedores Linux x86_64 |
| **6. Cantidad y unidad** | `1` plataforma centralizada multi-sede (desplegada para `4` sedes) |
| **8. Normas aplicables** | ISO/IEC 25010, Ley 1581 de 2012 (habeas data), Ley 23 de 1982, TLS 1.3, WCAG 2.1 AA |
| **9. Compatibilidad** | Navegadores web estándar HTML5/ES2022/WebSockets, motor relacional compatible con PostgreSQL 16+, HTTPS/WSS puerto 443, JSON UTF-8 |
| **10. Disponibilidad** | `99,9 %` mensual ($\le 43,8\text{ min/mes}$ de inactividad) mediante ejecución en doble instancia *stateless* |
| **11. Garantía y soporte** | Garantía de corrección de defectos por `12` meses; soporte N1/N2/N3 según ANS |
| **12. Condiciones operación** | Contenedores Docker con variables de entorno cifradas y registro de logs estructurados |
| **13. Trazabilidad** | Atiende `RF01`–`RF17` y `RNF-02`, `RNF-06`, `RNF-07`, `RNF-11`, `RNF-17`, `RNF-19` para `500` usuarios / `120` concurrentes |

### 7. Características técnicas medibles (`FT-SW-01`)

| # | Atributo | Valor requerido | Unidad | Método de verificación |
|---|---|---|---|---|
| 1 | Usuarios concurrentes soportados | $\ge 120$ | sesiones simultáneas | Prueba de carga con herramienta k6/JMeter simulando 120 hilos activos |
| 2 | Latencia API REST (percentil 95) | $\le 400$ | milisegundos (`ms`) | Registro de telemetría HTTP bajo carga pico de 120 usuarios |
| 3 | Latencia de despacho a KDS (`RNF-17`) | $\le 5$ | segundos (`s`) | Medición de marca de tiempo entre confirmación del mesero y renderizado en cocina |
| 4 | Tiempo de registro de pedido (`RNF-07`) | $\le 180$ | segundos (`s`) | Prueba funcional cronometrada de flujo completo en salón (`CU-06`) |
| 5 | Seguridad de credenciales | `Argon2id` o `bcrypt` ($\ge 12$ rondas) | algoritmo + sal única | Inspección de código fuente y muestreo de columna `usuario.hash_contrasena` |
| 6 | Cifrado de transporte | `TLS 1.3` obligatorio | protocolo | Escaneo SSL/TLS externo sobre el endpoint público puerto `443` |
| 7 | Tasa de error bajo pico | $< 0,5$ | porcentaje (`%`) | Reporte de respuestas HTTP `5xx` durante prueba de estrés de 30 minutos |

---

## Ficha 2 (`FT-SW-02`) · Servicio de Nube: Cómputo Alta Disponibilidad y Base de Datos Gestionada

| Campo | Especificación |
|---|---|
| **1. Código de ficha** | `FT-SW-02` |
| **2. Nombre del elemento** | Infraestructura de Servidores Virtuales (VPS) + Servicio Gestionado de Base de Datos Relacional |
| **3. Categoría** | Software / Servicio de nube |
| **4. Descripción técnica** | Entorno de ejecución en la nube compuesto por balanceador TLS, 2 nodos de aplicación en alta disponibilidad y 1 clúster primario/réplica de PostgreSQL en red privada para atender las 4 sedes. |
| **5. Edición / Arquitectura** | Máquinas virtuales Linux LTS 64 bits + Motor PostgreSQL 16 gestionado |
| **6. Cantidad y unidad** | `2` nodos de aplicación + `1` servicio de base de datos con réplica + `1` almacenamiento de respaldos |
| **8. Normas aplicables** | ISO/IEC 27001:2022 (seguridad en la nube), SOC 2 Tipo II del proveedor, Ley 1581 de 2012 |
| **9. Compatibilidad** | Docker Engine 24+, Nginx, protocolo TCP/5432 en VPC privada, protocolo S3 para respaldos |
| **10. Disponibilidad** | SLA contractual del proveedor $\ge 99,95\%$ mensual para sostener el `99,9 %` de la Variante D |
| **11. Garantía y soporte** | Mesa de ayuda 24/7 del proveedor IaaS + monitoreo automático de salud cada 60 s |
| **12. Condiciones operación** | Puerto `5432` bloqueado a Internet; acceso SSH solo mediante llave pública |
| **13. Trazabilidad** | Materializa la vista de despliegue `A6` y políticas `POL-DIS-01/02/03` (`G2-P2`) |

### 7. Características técnicas medibles (`FT-SW-02`)

| # | Atributo | Valor requerido | Unidad | Método de verificación |
|---|---|---|---|---|
| 1 | Capacidad de procesamiento (vCPU) | $\ge 8$ (4 vCPU × 2 nodos app) | núcleos virtuales (`vCPU`) | Lectura de `lscpu` en consola de cada nodo |
| 2 | Memoria RAM total en aplicación | $\ge 16$ (8 GB × 2 nodos app) | gigabytes (`GB`) | Ejecución de `free -m` en los nodos de aplicación |
| 3 | Almacenamiento SSD NVMe | $\ge 160$ | gigabytes (`GB`) | Verificación de volumen montado con `df -h` |
| 4 | Ancho de banda de red | $\ge 1$ | gigabit por segundo (`Gbps`) | Contrato de instancia y prueba `iperf3` interna |
| 5 | Acuerdo de disponibilidad (SLA) | $\ge 99,95$ | porcentaje (`%`) mensual | Documento público de SLA del proveedor de nube |
| 6 | Frecuencia de respaldo automático | Cada `24` (completo) / `4` (WAL) | horas (`h`) | Registro de *snapshots* automáticos y acta mensual de restauración |
| 7 | Tiempo de recuperación objetivo (RTO) | $\le 30$ | minutos (`min`) | Simulacro cronometrado de restauración en ambiente de pruebas |

---

## Ficha 3 (`FT-HW-01`) · Hardware Cliente: Terminales POS, Tabletas de Salón y Pantallas KDS

| Campo | Especificación |
|---|---|
| **1. Código de ficha** | `FT-HW-01` |
| **2. Nombre del elemento** | Dispositivos Operativos de Punto de Venta (Caja), Tabletas para Meseros y Monitores KDS |
| **3. Categoría** | Hardware cliente |
| **4. Descripción técnica** | Equipamiento físico por sede para que los roles `Mesero`, `Cajero` y `Cocinero` operen SIGRES sin cuellos de botella en horas pico. |
| **5. Edición / Arquitectura** | Tabletas táctiles multiplataforma (meseros), terminales todo-en-uno táctiles (caja) y monitores comerciales de pared (cocina) sin exigencia de marca |
| **6. Cantidad y unidad** | `24` equipos en total para las `4` sedes (`16` tabletas mesero [4/sede] + `4` terminales POS caja [1/sede] + `4` pantallas KDS [1/sede]) |
| **8. Normas aplicables** | Certificación eléctrica RETIE / UL, grado de protección mínimo IP52 en cocina (resistencia a salpicaduras y grasa) |
| **9. Compatibilidad** | Conectividad Wi-Fi 802.11ac/ax (5 GHz) y Ethernet RJ45 (caja/KDS), soporte navegador web moderno TLS 1.3 |
| **10. Disponibilidad** | Operación continua de `14` horas diarias por sede; batería en tabletas para turno completo sin recarga intermedia |
| **11. Garantía y soporte** | Garantía de fábrica mínima de `12` meses con reposición ante falla de fábrica |
| **12. Condiciones operación** | Soporte de montaje VESA para pantallas KDS en pared de cocina (temperatura ambiente hasta `40 °C`) |
| **13. Trazabilidad** | Soporta `120` usuarios concurrentes y pantallas `CU-06`, `CU-08` y `CU-12` en las `4` sedes |

### 7. Características técnicas medibles (`FT-HW-01`)

| # | Atributo | Valor requerido | Unidad | Método de verificación |
|---|---|---|---|---|
| 1 | Memoria RAM mínima por equipo | $\ge 4$ (tabletas) / $\ge 8$ (POS caja) | gigabytes (`GB`) | Inspección de ficha del fabricante y ajustes del sistema |
| 2 | Tamaño de pantalla táctil | $\ge 10$ (tabletas) / $\ge 15$ (POS) / $\ge 21,5$ (KDS) | pulgadas (`"`) | Medición diagonal física y ficha técnica del proveedor |
| 3 | Autonomía de batería (tabletas) | $\ge 8$ | horas (`h`) continuas | Prueba de descarga con pantalla activa al 70 % de brillo |
| 4 | Conectividad inalámbrica | Banda dual `2,4 / 5 GHz` (`Wi-Fi 5/6`) | estándar IEEE `802.11ac/ax` | Prueba de enlace en canal 5 GHz dentro del salón |
| 5 | Protección ambiental en KDS cocina | $\ge \text{IP52}$ o carcasa sellada | grado IP | Certificado de especificaciones físicas del monitor |
| 6 | Tiempo de arranque del terminal | $\le 30$ | segundos (`s`) | Cronometraje desde encendido hasta carga de la SPA SIGRES |

---

## Ficha 4 (`FT-HW-02`) · Infraestructura de Red y Respaldo Eléctrico por Sede

| Campo | Especificación |
|---|---|
| **1. Código de ficha** | `FT-HW-02` |
| **2. Nombre del elemento** | Enrutador/Firewall Empresarial Wi-Fi 6 + Switch PoE y Sistema de Alimentación Ininterrumpida (UPS) |
| **3. Categoría** | Infraestructura de red |
| **4. Descripción técnica** | Equipamiento de red local y protección eléctrica por sede para evitar desconexiones de las tabletas de meseros o pérdida de señal KDS ante microcortes de energía. |
| **5. Edición / Arquitectura** | Punto de acceso empresarial Wi-Fi 6 + Switch Gigabit + UPS interactiva/en línea con regulación AVR |
| **6. Cantidad y unidad** | `4` kits completos (`1` router/AP Wi-Fi 6 + `1` switch Gigabit + `1` UPS por cada una de las `4` sedes) |
| **8. Normas aplicables** | IEEE 802.11ax (Wi-Fi 6), WPA3-Enterprise/Personal, IEEE 802.3af/at (PoE), RETIE |
| **9. Compatibilidad** | Puertos RJ45 `10/100/1000 Mbps`, VLAN separada para red operativa vs. red pública de clientes QR |
| **10. Disponibilidad** | Autonomía eléctrica de respaldo $\ge 20\text{ min}$ para sostener router, caja y KDS ante corte eléctrico |
| **11. Garantía y soporte** | Garantía mínima de `24` meses en hardware de red y `12` meses en baterías de UPS |
| **12. Condiciones operación** | Instalación en gabinete ventilado en cada sede con polo a tierra verificado |
| **13. Trazabilidad** | Garantiza `RNF-17` (comanda $\le 5\text{ s}$) y disponibilidad `99,9 %` de la Variante D en las `4` sedes |

### 7. Características técnicas medibles (`FT-HW-02`)

| # | Atributo | Valor requerido | Unidad | Método de verificación |
|---|---|---|---|---|
| 1 | Clientes Wi-Fi simultáneos por AP | $\ge 50$ (cubre 30+ dispositivos/sede con holgura) | dispositivos | Prueba de estrés Wi-Fi y hoja técnica del punto de acceso |
| 2 | Velocidad de puertos cableados | `1000` (`1 Gbps`) | megabits por segundo (`Mbps`) | Verificación de enlace Ethernet en caja y monitor KDS |
| 3 | Potencia de respaldo UPS | $\ge 1000$ / `600` | `VA` / vatios (`W`) | Etiqueta de especificaciones del fabricante |
| 4 | Autonomía ante corte eléctrico | $\ge 20$ | minutos (`min`) a carga de caja+AP+KDS | Prueba real desconectando la acometida eléctrica de la UPS |
| 5 | Aislamiento de red QR invitados | $\ge 2$ VLANs o SSIDs aislados | redes lógicas | Prueba de ping desde red QR hacia red operativa (debe bloquearse) |
| 6 | Cifrado inalámbrico mínimo | `WPA2/WPA3-AES` | protocolo | Inspección de configuración de seguridad del punto de acceso |
