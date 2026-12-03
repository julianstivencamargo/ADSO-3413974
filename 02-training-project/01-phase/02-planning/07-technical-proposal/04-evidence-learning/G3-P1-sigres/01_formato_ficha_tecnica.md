# A1 · Formato propio de ficha técnica (Plantilla estándar SIGRES)

**Proyecto:** SIGRES — Sistema Integral de Gestión para Restaurantes (Variante D)  
**Estándares de referencia:** Basado en lineamientos de **Colombia Compra Eficiente** (especificación técnica neutral sin exigencia de marca) e **ISO/IEC 25010** (características medibles de calidad de producto software).  
**Cantidad de campos:** 13 campos estructurados ($\ge 12$ exigidos por rúbrica C1).

---

## Estructura de la plantilla oficial

| # | Campo | Descripción / Regla de diligenciamiento |
|---|---|---|
| 1 | **Código de ficha** | Identificador único (`FT-SW-01`, `FT-HW-01`, etc.). |
| 2 | **Nombre del elemento** | Denominación genérica del software, servicio o hardware (sin marca comercial). |
| 3 | **Categoría** | Clasificación: `Software propio`, `Software / Servicio de nube`, `Hardware cliente` o `Infraestructura de red`. |
| 4 | **Descripción técnica** | Función que cumple dentro de la arquitectura SIGRES (nodos y capas de G2). |
| 5 | **Edición / Arquitectura de referencia** | Tipo de distribución o arquitectura soportada (ej. Linux x86_64 LTS, contenedor Docker, navegador HTML5). |
| 6 | **Cantidad y unidad de medida** | Número exacto de unidades requeridas según la Variante D (ej. `4 sedes`, `2 nodos`, `16 terminales`). |
| 7 | **Características técnicas medibles** | Mínimo 6 atributos expresados con **Valor + Unidad + Método de verificación** (prohibido usar adjetivos vagos como «rápido» o «potente»). |
| 8 | **Normas y estándares aplicables** | Normativa legal o técnica que debe cumplir el elemento (ej. ISO/IEC 25010, TLS 1.3, Ley 1581, IEEE 802.11ax). |
| 9 | **Compatibilidad e interoperabilidad** | Protocolos, puertos, formatos y sistemas con los que debe integrarse (`HTTPS/WSS 443`, `PostgreSQL 16`, `JSON`). |
| 10 | **Disponibilidad y redundancia** | Nivel de servicio mínimo exigido por la Variante D (`99,9 % mensual`) y mecanismo de tolerancia a fallos. |
| 11 | **Garantía y soporte** | Tiempo mínimo de garantía, ventanas de mantenimiento y nivel de respuesta requerido. |
| 12 | **Condiciones de instalación y operación** | Requisitos eléctricos, ambientales, de red o de contenedores para su puesta en marcha. |
| 13 | **Observaciones y trazabilidad** | Relación con requisitos de SIGRES (`RF`/`RNF`) y parámetros de la Variante D (`500` usuarios, `120` concurrentes, `4` sedes). |
