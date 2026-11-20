# Iniciativas

> **🧩 Mapa de módulos y acceso a la documentación funcional**
>
> OSTEL pidió **nueve módulos** sobre PLEXO. Cada uno tiene su estado, su documento funcional y el acceso directo a sus Issues en GitHub. Lo que no figura en el documento funcional aprobado de un módulo está fuera de su alcance.

> **⚠️ Estado de la documentación**
>
> Los módulos **1 a 4** tienen documentación funcional **parcial**, con validaciones pendientes de OSTEL. Los módulos **5 a 9** todavía **no tienen documentación**: hasta recibirla no se pueden analizar, proponer ni estimar. Ver [Pendientes de OSTEL](Pendientes-de-OSTEL).

---

## Resumen

| # | Módulo | Estado | Documento funcional | Issues | Pendientes de OSTEL |
|:-:|---|---|---|---|---|
| 1 | 👥 **Padrón, Afiliaciones y Aportes** | 🟠 Documentación parcial — validación pendiente | Pendiente de publicación | [Ver Issues](https://github.com/I-CORE-TEC/plexo/issues?q=label%3Am1-padron) | [Ver](Pendientes-de-OSTEL#m1--padrón-afiliaciones-y-aportes) |
| 2 | 🎫 **Mesa de Entradas** | 🟠 Documentación parcial — validación pendiente | Pendiente de publicación | [Ver Issues](https://github.com/I-CORE-TEC/plexo/issues?q=label%3Am2-mesa-entradas) | [Ver](Pendientes-de-OSTEL#m2--mesa-de-entradas) |
| 3 | 🩺 **Auditoría Médica** | 🟠 Documentación parcial — validación pendiente | Pendiente de publicación | [Ver Issues](https://github.com/I-CORE-TEC/plexo/issues?q=label%3Am3-autorizaciones) | [Ver](Pendientes-de-OSTEL#m3--auditoría-médica-y-autorizaciones) |
| 4 | 💵 **Liquidaciones y Reintegros** | 🟠 Documentación parcial — validación pendiente | Pendiente de publicación | [Ver Issues](https://github.com/I-CORE-TEC/plexo/issues?q=label%3Am4-liquidaciones) | [Ver](Pendientes-de-OSTEL#m4--liquidaciones-y-reintegros) |
| 5 | ♿ **Integración / Discapacidad** | 🔴 Sin documentación | Pendiente de OSTEL | [Ver Issues](https://github.com/I-CORE-TEC/plexo/issues?q=label%3Am5-discapacidad) | [Ver](Pendientes-de-OSTEL#m5--integración--discapacidad) |
| 6 | 📦 **Compras y Suministros** | 🔴 Sin documentación | Pendiente de OSTEL | [Ver Issues](https://github.com/I-CORE-TEC/plexo/issues?q=label%3Am6-compras) | [Ver](Pendientes-de-OSTEL#m6--compras-y-suministros) |
| 7 | 📊 **Estadísticas** | 🔴 Sin documentación | Pendiente de OSTEL | [Ver Issues](https://github.com/I-CORE-TEC/plexo/issues?q=label%3Am7-estadisticas) | [Ver](Pendientes-de-OSTEL#m7--estadísticas) |
| 8 | 🏦 **Administración, Contabilidad y Finanzas** | 🔴 Sin documentación | Pendiente de OSTEL | [Ver Issues](https://github.com/I-CORE-TEC/plexo/issues?q=label%3Am8-administracion) | [Ver](Pendientes-de-OSTEL#m8--administración-contabilidad-y-finanzas) |
| 9 | ⚖️ **Legales** | 🔴 Sin documentación | Pendiente de OSTEL | [Ver Issues](https://github.com/I-CORE-TEC/plexo/issues?q=label%3Am9-legales) | [Ver](Pendientes-de-OSTEL#m9--legales) |

**Estados posibles de un módulo:** 🔴 Sin documentación → 🟠 Documentación parcial → 🟡 Propuesta presentada → 🔵 Aprobada por email → 🟣 En desarrollo → 🟢 Desplegada.

---

## Módulos con documentación parcial

### M1 — Padrón, Afiliaciones y Aportes

**Objetivo:** que el padrón deje de ser una foto mensual y pase a ser un historial de movimientos con fecha de vigencia.

- Alta, baja, reingreso, cambio de empresa y cambio de condición laboral como movimientos registrados.
- Grupo familiar y vínculo con el titular.
- Circuito de Futuros Afiliados, cierre mensual y alta efectiva.
- Importación del padrón actual y proceso de bajas.

**Pendiente:** validación de OSTEL y diccionario de datos del sistema actual.

### M2 — Mesa de Entradas

**Objetivo:** una puerta única de entrada y salida para todos los trámites, con estado, responsable y tiempos.

- Registro de trámites como tickets con estados (Recibido, En análisis, Pendiente de información, Escalado, Resuelto, Cerrado, Reabierto).
- Bandejas por área y escalamiento.
- Trámites de afiliados y soporte de uso de PLEXO sobre el mismo motor, en bandejas separadas.
- Cerrar un ticket no ejecuta operaciones: la decisión de fondo se toma en Auditoría Médica (autorizar) y en Liquidaciones (pagar).

**Pendiente:** validación de OSTEL.

### M3 — Auditoría Médica

**Objetivo:** que cada pedido de autorización muestre en qué área está, quién lo resolvió y por qué.

- Prácticas, internaciones, medicamentos de alto costo y prótesis.
- Paso por Auditoría Administrativa, Auditoría Médica, Servicio Social y Gerencia.
- Validaciones de cobertura contra el padrón (M1).
- Las autorizaciones vinculadas a discapacidad se coordinan con M5.

**Pendiente:** validación de OSTEL.

### M4 — Liquidaciones y Reintegros

**Objetivo:** ordenar el recorrido desde el pedido o la factura hasta el pago, con documentación y validaciones en cada paso.

- Recepción de facturas de prestadores y débitos.
- Reintegros a afiliados con su documentación, aprobación y pase a pago.
- El pase a pago y los registros contables se coordinan con M8.

**Pendiente:** validación de OSTEL.

---

## Módulos sin documentación

El alcance de estos módulos se define cuando OSTEL entregue su documentación: procesos actuales, normativa aplicable, formularios, reportes que se usan hoy y ejemplos reales (sin datos personales). Hasta entonces, la descripción es solo orientativa.

| # | Módulo | Descripción orientativa |
|:-:|---|---|
| 5 | ♿ **Integración / Discapacidad** | Prestaciones por discapacidad e integración escolar, con su documentación respaldatoria y su relación con la Superintendencia (SUR). |
| 6 | 📦 **Compras y Suministros** | Pedidos, compras, proveedores e insumos de la obra social. |
| 7 | 📊 **Estadísticas** | Indicadores y reportes de gestión sobre los datos de los demás módulos. |
| 8 | 🏦 **Administración, Contabilidad y Finanzas** | Circuitos administrativos, contables y financieros, incluidos recaudación, pagos, retenciones y conciliación bancaria. |
| 9 | ⚖️ **Legales** | Seguimiento de temas, reclamos y expedientes legales de la obra social. |

---

## Fuera del alcance actual

Estos temas no están incluidos en ningún módulo. Se revisan si aparecen al relevar los módulos 5 a 9, y en ese caso se estiman aparte:

- Intercambio en línea con ARCA, ANSES y la Superintendencia de Servicios de Salud.
- Portal del afiliado y portal de prestadores.
- Base de conocimiento, bots y WhatsApp Business.
- Lectura automática de documentos (OCR).

---

> **📝 Cómo se actualiza esta página**
>
> Cuando OSTEL aprueba por email el documento funcional de un módulo, se publica el enlace en la columna **Documento funcional** y el estado pasa a 🔵 **Aprobada por email**. Cada versión posterior del documento se publica con su número de versión; la versión vigente es la última aprobada.
