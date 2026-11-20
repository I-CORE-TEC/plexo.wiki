# Equipo del proyecto

> **👥 Quién hace qué**
>
> Esta sección identifica al equipo asignado al proyecto y cómo se organiza el trabajo entre **OSTEL** y el equipo de implementación de **ICORE** sobre la plataforma **PLEXO**.

---

## Equipo ICORE

| Integrante | Rol | Email | Enfoque |
|---|---|---|---|
| 👔 **Matías Abate** | Project Manager | A confirmar | Seguimiento general del proyecto, planificación de versiones, control del paquete de horas, priorización con OSTEL y punto de contacto formal. |
| 🔎 **Matías Fariña** | Analista Funcional | [mfarina@i-core.com.ar](mailto:mfarina@i-core.com.ar) | Relevamiento con los referentes de OSTEL, reglas de negocio, propuestas funcionales, criterios de aceptación y pruebas. |
| 🔎 **Lisandro Lafuente** | Analista Funcional | A confirmar | Relevamiento con los referentes de OSTEL, reglas de negocio, propuestas funcionales, criterios de aceptación y pruebas. |
| 💻 **Pablo Cao** | Desarrollador Sr. | [pablocao@i-core.com.ar](mailto:pablocao@i-core.com.ar) | Implementación y configuración de PLEXO, migración de datos y soporte de entregas. |
| 💻 **Juani Portilla** | Desarrollador Sr. | A confirmar | Implementación y configuración de PLEXO, pruebas automatizadas, despliegues y rendimiento. |

---

## Referentes de OSTEL

> **⚠️ A confirmar en el kick off**
>
> Los referentes se designan en el kick off y se confirman **por email**. Solo las casillas registradas en esta tabla pueden enviar requerimientos y aprobar propuestas, estimaciones y cambios de alcance.

| Rol | Responsabilidad | Nombre | Email |
|---|---|---|---|
| 🔑 **Referente institucional** | Aprobación final, prioridades de negocio y nexo con ICORE | A designar | A designar |
| 👥 **Afiliaciones / Padrón** | Reglas del padrón, altas, bajas, reingresos y cierre mensual | A designar | A designar |
| 📥 **Mesa de Entradas** | Tipos de trámite, circuito de recepción y respuesta al afiliado | A designar | A designar |
| 🩺 **Auditoría Médica** | Criterios de autorización, validaciones y excepciones | A designar | A designar |
| 💵 **Liquidaciones / Tesorería** | Facturación de prestadores, débitos, reintegros y pagos | A designar | A designar |
| ♿ **Integración / Discapacidad** | Prestaciones por discapacidad e integración, documentación y circuito actual | A designar | A designar |
| 📦 **Compras y Suministros** | Pedidos, compras, proveedores e insumos | A designar | A designar |
| 📊 **Estadísticas** | Indicadores y reportes que necesita la gestión | A designar | A designar |
| 🏦 **Administración, Contabilidad y Finanzas** | Circuitos administrativos, contables y financieros | A designar | A designar |
| ⚖️ **Legales** | Temas, reclamos y expedientes legales | A designar | A designar |

---

## Principio de decisión: OSTEL decide, ICORE propone

> **🛑 ICORE no toma ninguna decisión sin el visto bueno previo de OSTEL**
>
> El equipo de ICORE no toma decisiones funcionales, de alcance, de datos ni de prioridad por cuenta propia. Cuando falta una definición, ICORE **propone** una o más alternativas con su impacto, pero **no aplica ninguna** hasta recibir la aprobación por email del referente de OSTEL que corresponda. Mientras tanto, el ítem queda en estado **"En espera de OSTEL"** y los plazos asociados se corren en la misma medida.

Esto aplica, entre otros casos, a:

- La interpretación de códigos, estados o datos del sistema actual.
- Qué hacer con registros inconsistentes del padrón (duplicados, fechas incoherentes, datos faltantes).
- Reglas de negocio no documentadas o con excepciones.
- El orden de prioridad entre requerimientos y módulos.
- Cualquier cambio sobre algo ya aprobado.

## Cómo se toman decisiones

```mermaid
flowchart LR
    C[OSTEL<br/>define prioridades<br/>de negocio] --> E[ICORE<br/>propone alternativas<br/>e impacto]
    E --> R[Referente de OSTEL<br/>elige y aprueba]
    R --> M{¿Hay email<br/>de aprobación?}
    M -- Sí --> D[ICORE<br/>implementa]
    M -- No --> W[En espera de OSTEL<br/>el plazo se corre]
    W --> R
    D --> T[Trazabilidad<br/>en GitHub y en la wiki]

    classDef step fill:#eef2ff,stroke:#4f46e5,color:#1e1b4b
    classDef gate fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef wait fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class C,E,R,D,T step
    class M gate
    class W wait
```

- **OSTEL** define las prioridades de negocio, elige entre las alternativas y valida el resultado esperado.
- **ICORE** propone la solución funcional y técnica más simple dentro de PLEXO, con su impacto en horas y plazos.
- Ninguna decisión tomada en una reunión, llamada o chat se ejecuta hasta tener su **email de confirmación**.
- Cada decisión queda registrada en el Issue de GitHub correspondiente y, cuando aplica, en la minuta publicada en esta wiki.

---

## Matriz de responsabilidades por etapa

Referencia: **R** = realiza · **A** = aprueba · **C** = consultado · **I** = informado

| Etapa | PM | Analistas funcionales | Desarrolladores | Referente institucional | Referentes de área |
|---|:-:|:-:|:-:|:-:|:-:|
| 📧 Recepción del requerimiento | **R** | I | — | I | C |
| 🔎 Análisis y relevamiento | C | **R** | C | I | C |
| 📝 Propuesta de solución | C | **R** | C | **A** | C |
| 🧮 Estimación de horas | **R** | C | C | **A** | I |
| 📆 Planificación de la versión | **R** | C | C | **A** | I |
| 💻 Desarrollo | I | C | **R** | — | — |
| 🧪 Pruebas internas | I | **R** | C | — | — |
| ✅ Validación de OSTEL | C | C | I | **A** | **R** |
| 🎓 Capacitación a usuarios clave | C | **R** | C | I | I |
| 🚀 Despliegue y acta de cierre | **R** | I | **R** | **A** | I |

> **💡 Cada "A" se concreta con un email.** Toda celda marcada como **A** del lado de OSTEL implica una respuesta por email desde una casilla oficial. Ver [Confirmación por email](Metodología#confirmación-por-email).

---

## Responsabilidades compartidas

| Tema | 🏢 **OSTEL** | 🛠️ **Equipo ICORE** |
|---|---|---|
| **Decisiones** | Decide y aprueba por email | Propone alternativas con su impacto; no decide por OSTEL |
| **Prioridades** | Define urgencia e impacto | Ordena y propone la secuencia de implementación |
| **Reglas de negocio** | Aclara casos, excepciones y códigos del sistema actual | Las documenta y valida contra PLEXO |
| **Documentación de origen** | Entrega procesos, normativas, códigos y ejemplos | Analiza lo recibido; no reconstruye lo que no está documentado sin una estimación aprobada |
| **Calidad del dato de origen** | Es responsable de los datos que entrega y decide qué hacer con las inconsistencias | Migra lo que recibe e informa cada inconsistencia detectada |
| **Plazos de respuesta** | Responde dentro de los plazos acordados | Hace visible cada espera en [Pendientes de OSTEL](Pendientes-de-OSTEL) |
| **Confirmaciones** | Responde por email desde las casillas oficiales | Envía cada propuesta, estimación y cierre por email |
| **Validación** | Prueba y aprueba los flujos clave de cada área en el plazo acordado | Prepara entregables y corrige desvíos |
| **Datos y accesos** | Envía archivos, exportaciones, usuarios y accesos por el canal seguro y en fecha | Procesa, migra, configura y resuelve bloqueos |
| **Datos personales** | No envía datos de afiliados por mensajería | Los resguarda y los usa solo para el proyecto |
| **Capacitación** | Designa usuarios clave que replican la capacitación internamente | Capacita a los usuarios clave y entrega material de apoyo |
| **Paquete de horas** | Contrata y renueva el saldo | Informa el consumo y alerta antes de agotarlo |
| **Seguimiento** | Confirma avances y pendientes | Reporta estado, riesgos, esperas y próximos pasos |

---

## Canales de trabajo

| Canal | Para qué se usa |
|---|---|
| 📧 **Email — canal oficial** | Envío de requerimientos, propuestas, estimaciones, aprobaciones, cambios de alcance y actas. **Es el único canal con validez para confirmar.** |
| 🎥 **Reuniones de alineación** | Relevamiento, definiciones funcionales y prioridades. Cada reunión deja una minuta que se confirma por email. |
| 📊 **Revisión de versión** | Mostrar avances y recoger feedback al cierre de cada versión. |
| 🐙 **GitHub** | Issues para seguir cada requerimiento y esta wiki para acuerdos, minutas y documentación. |
| 🔒 **Repositorio seguro de archivos** | Padrones, exportaciones y cualquier archivo con datos personales. |
| 💬 **Mensajería (coordinación)** | Solo para coordinar horarios o avisos rápidos. Nada de lo que se diga por chat se considera acordado hasta confirmarse por email. |

---

## Qué esperar del equipo

> **✅ Compromisos del equipo**
>
> - 📨 **Acuse de recibo** de cada requerimiento dentro de las 24 horas hábiles.
> - 👀 **Visibilidad de avance** por versión, en GitHub y en esta wiki.
> - 🧭 **Alternativas con impacto** ante cada definición faltante, nunca decisiones unilaterales.
> - 📏 **Cambios acotados y trazables**, siempre con confirmación por email.
> - 📋 **Definiciones documentadas** antes de desarrollar temas sensibles.
> - ⏱️ **Consumo de horas informado** al cierre de cada versión.
> - 🚨 **Respuesta ordenada** ante bloqueos, cambios o incidentes.
