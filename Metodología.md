# Metodología de Trabajo

> **⚙️ Modelo de consumo de horas**
>
> El equipo de ICORE trabaja bajo un **paquete de horas** que OSTEL contrata al inicio o cuando lo necesita. Toda actividad —desde la reunión inicial hasta el despliegue— descuenta horas del saldo. Cada requerimiento sigue un flujo formal con etapas, documentación y trazabilidad. **Toda confirmación se realiza por email** y **ICORE no toma ninguna decisión sin el visto bueno previo de OSTEL**.

---

## Visión general

```mermaid
flowchart LR
    R[Requerimiento<br/>por email] --> A[Análisis]
    A --> P[Propuesta]
    P --> C{Confirmación<br/>por email}
    C -- Sí --> E[Estimación]
    E --> D[Documentación]
    D --> Pr[Presentación]
    Pr --> Ap{¿Aprueba<br/>por email?}
    Ap -- Sí --> Dev[Desarrollo]
    Dev --> Pb[Pruebas]
    Pb --> Cap[Capacitación]
    Cap --> Dep[Despliegue]

    classDef step fill:#eef2ff,stroke:#4f46e5,color:#1e1b4b
    classDef gate fill:#fef3c7,stroke:#d97706,color:#78350f
    class R,A,P,E,D,Pr,Dev,Pb,Cap,Dep step
    class C,Ap gate
```

---

## Paquete de horas

| | |
|---|---|
| 📦 **Contratación** | OSTEL contrata un paquete de horas al inicio o cuando lo necesita. |
| 🔢 **Descuento** | El saldo se descuenta según el tipo de actividad realizada. |
| 📈 **Reporte** | El equipo informa el consumo por email al cierre de cada etapa o versión. |
| 🔔 **Alerta de saldo** | Cuando el saldo está por agotarse, se notifica por email para renovar o repriorizar. |

### Tipos de actividad que consumen horas

| Actividad | Descripción |
|---|---|
| 🗣️ **Reunión** | Llamadas, videollamadas o encuentros presenciales de seguimiento o relevamiento |
| 🔎 **Análisis** | Estudio del requerimiento, relevamiento con referentes y revisión de impacto técnico y funcional |
| 🗃️ **Datos y migración** | Revisión, depuración e importación de padrones y archivos del sistema actual |
| 💻 **Desarrollo** | Implementación y configuración de funcionalidades en PLEXO, correcciones y mejoras |
| 🧪 **Pruebas** | Testing funcional, regresión y validación por parte del equipo |
| 🎓 **Capacitación** | Entrenamiento a los usuarios clave de OSTEL sobre nuevas funcionalidades |
| 🚀 **Despliegue** | Puesta en producción, configuración y verificación post-deploy |

---

## Herramientas de trabajo

El proyecto se apoya en **tres herramientas**: GitHub Issues para gestionar, esta wiki para documentar y el email como canal oficial de confirmación.

### GitHub Issues — gestión de requerimientos

**Repositorio:** [I-CORE-TEC/plexo](https://github.com/I-CORE-TEC/plexo)

Cada requerimiento se registra como un **Issue** y se sigue en un **tablero de GitHub Projects**, que centraliza el estado de todos los ítems activos.

| Tipo de ítem | Se crea como |
|---|---|
| 💡 Requerimiento nuevo | Issue con label `requerimiento` |
| 🐞 Bug o corrección | Issue con label `bug` |
| 🧪 Documentación de pruebas | Issue con label `testing` |
| ☑️ Tarea interna | Issue con label `task` |
| ⏳ Bloqueado por definición o información de OSTEL | Label adicional `espera-ostel` |

Además, cada Issue lleva el label del módulo al que pertenece:

| Módulo | Label |
|---|---|
| M1 — Padrón, Afiliaciones y Aportes | `m1-padron` |
| M2 — Mesa de Entradas (ticketera) | `m2-mesa-entradas` |
| M3 — Auditoría Médica y Autorizaciones | `m3-autorizaciones` |
| M4 — Liquidaciones y Reintegros | `m4-liquidaciones` |
| M5 — Integración / Discapacidad | `m5-discapacidad` |
| M6 — Compras y Suministros | `m6-compras` |
| M7 — Estadísticas | `m7-estadisticas` |
| M8 — Administración, Contabilidad y Finanzas | `m8-administracion` |
| M9 — Legales | `m9-legales` |

**Ciclo de vida de un Issue (columnas del tablero)**

```
Backlog → En análisis → Estimado → Aprobado
      → En desarrollo → En pruebas → Pendiente de validación de OSTEL → Cerrado

En cualquier etapa: → En espera de OSTEL (con fecha de pedido)
```

- Al recibir un requerimiento por email, se abre el Issue y se asigna al analista responsable.
- La **estimación** de horas se registra en un campo del tablero y como comentario del Issue.
- La **aprobación** de OSTEL llega **por email**; el PM deja constancia en el Issue (fecha, remitente y asunto del email).
- Cuando un Issue pasa a **"En espera de OSTEL"**, se registra qué se pidió, a quién y en qué fecha, y se suma a [Pendientes de OSTEL](Pendientes-de-OSTEL).
- Al **cerrar** el Issue se indica el consumo real de horas.

### Wiki — documentación

**URL:** [github.com/I-CORE-TEC/plexo/wiki](https://github.com/I-CORE-TEC/plexo/wiki)

Punto de acceso centralizado para toda la documentación del proyecto.

| Contenido publicado | Descripción |
|---|---|
| 📝 **Minutas de reunión** | Resumen de cada reunión: acuerdos, responsables y fechas |
| 📆 **Definiciones de versión** | Objetivo, alcance e ítems comprometidos por iteración |
| 🧩 **Documentación funcional** | Acceso a flujos, pantallas y reglas de negocio de cada iniciativa, desde [Iniciativas](Iniciativas) |
| ⏳ **Pendientes de OSTEL** | Información y confirmaciones en espera, con fecha de pedido y días transcurridos |
| 📄 **Actas de cierre** | Confirmación de despliegue y cierre de cada ciclo |

> **💡 Regla de oro:** todo documento que requiera validación o referencia futura se publica en esta wiki, y su aprobación se confirma por email.

### Email — canal oficial

El email es el **único canal válido para confirmar**. Ver el detalle en [Confirmación por email](#confirmación-por-email).

| Se usa para | Quién envía |
|---|---|
| Enviar un requerimiento | Referente de OSTEL |
| Acusar recibo | PM de ICORE |
| Enviar propuesta, estimación o minuta | PM / Analista de ICORE |
| Aprobar o rechazar | Referente institucional de OSTEL |
| Informar consumo, esperas y alertas de saldo | PM de ICORE |

---

## Confirmación por email

> **🛑 Sin email de confirmación, no hay acuerdo**
>
> Reuniones, llamadas y chats sirven para conversar y aclarar. **Lo que vale es el email.** Ninguna propuesta, estimación, cambio de alcance o despliegue avanza sin su confirmación escrita.

### Qué se confirma por email

| Momento | Qué se confirma | Quién confirma |
|---|---|---|
| 🏁 Kick off | Acuerdos, referentes y casillas oficiales | Referente institucional |
| 📝 Cada reunión | Minuta: acuerdos, responsables y fechas | Referente que participó |
| 🧭 Definición faltante | La alternativa elegida entre las propuestas por ICORE | Referente del área o institucional |
| 📋 Propuesta | Que la solución propuesta responde a la necesidad | Referente institucional |
| 🧮 Estimación | Horas estimadas y descuento del saldo | Referente institucional |
| 📆 Versión | Alcance comprometido de la versión | Referente institucional |
| 🔄 Cambio de alcance | Nuevo análisis y estimación | Referente institucional |
| ✅ Validación | Resultado de las pruebas de cada flujo | Referente del área |
| 🚀 Despliegue | Ventana de despliegue y acta de cierre | Referente institucional |

### Cómo se arma cada email

- **Asunto con formato fijo:** `[OSTEL] <Tipo> — #<número de Issue> <título>`
  Ejemplos: `[OSTEL] Aprobación de estimación — #12 Importación del padrón` · `[OSTEL] Minuta — Kick off`
- **Destinatarios:** el referente que debe confirmar, con copia al PM de ICORE y a las casillas oficiales acordadas.
- **Cuerpo:** qué se pide confirmar, enlace a la página de la wiki o al Issue, y fecha esperada de respuesta.
- **Sin datos personales:** los emails no llevan padrones ni datos de afiliados adjuntos; esos archivos van por el repositorio seguro.

### Qué cuenta como confirmación válida

1. Una **respuesta explícita** al email ("Apruebo", "Confirmado", "No apruebo porque…").
2. Enviada desde una **casilla oficial** registrada en [Equipo](Equipo#referentes-de-ostel).
3. Que responda **sobre el mismo hilo** del pedido, para mantener la trazabilidad.

> **⚠️ El silencio no es aprobación**
>
> Si no hay respuesta, se aplica el [esquema de escalamiento](#plazos-de-respuesta-y-escalamiento). Mientras tanto, el ítem queda **"En espera de OSTEL"**, no consume horas de desarrollo y los plazos asociados se corren.

### Modelos de email

**Acuse de recibo**

```text
Asunto: [OSTEL] Acuse de recibo — #<n> <título>

Hola <nombre>:
Recibimos el requerimiento "<título>". Quedó registrado como #<n>
y está asignado a <analista> para su análisis.
Te avisamos por este mismo hilo cuando tengamos la propuesta.

Saludos,
<PM> — ICORE
```

**Pedido de definición (alternativas)**

```text
Asunto: [OSTEL] Definición requerida — #<n> <título>

Hola <nombre>:
Para avanzar con "<título>" necesitamos que nos indiquen cómo seguir:
- Opción A: <descripción> — impacto: <horas / plazo>
- Opción B: <descripción> — impacto: <horas / plazo>
Hasta recibir su respuesta por este hilo, el ítem queda en espera
y no se avanza con ninguna de las opciones.
Fecha esperada de respuesta: <fecha>.

Saludos,
<PM> — ICORE
```

**Pedido de aprobación**

```text
Asunto: [OSTEL] Aprobación de estimación — #<n> <título>

Hola <nombre>:
Te compartimos la propuesta y la estimación de "<título>":
- Documento: <enlace a la wiki>
- Estimación: <rango> horas (saldo actual: <horas> horas)
Necesitamos tu confirmación por este hilo antes del <fecha>
para incluirlo en la próxima versión.

Saludos,
<PM> — ICORE
```

**Respuesta de OSTEL**

```text
Asunto: RE: [OSTEL] Aprobación de estimación — #<n> <título>

Apruebo la propuesta y la estimación de <rango> horas para "<título>".

<nombre> — <rol> — OSTEL
```

---

## Plazos, dependencias y responsabilidades

> **📌 Por qué existe esta sección**
>
> El avance del proyecto depende tanto del trabajo de ICORE como de las definiciones, la documentación y las validaciones de OSTEL. Estas reglas dejan claro qué le corresponde a cada parte y cómo impactan las esperas en los plazos.

### Plazos de respuesta y escalamiento

| Días hábiles sin respuesta de OSTEL | Qué pasa |
|:-:|---|
| **Día 0** | El pedido sale por email con fecha esperada de respuesta. El Issue pasa a "En espera de OSTEL" y se agrega a [Pendientes de OSTEL](Pendientes-de-OSTEL). |
| **3** | El PM reenvía el pedido por el mismo hilo. |
| **5** | El PM escala el pedido al referente institucional. |
| **10** | El ítem sale de la versión en curso y vuelve al backlog. Se replanifica cuando llegue la respuesta, según la capacidad disponible en ese momento. |

### Dependencias de OSTEL

1. **Las demoras corren los plazos.** Toda entrega que dependa de información, documentación, accesos o confirmaciones de OSTEL se corre en la misma cantidad de días que demore esa dependencia.
2. **Las esperas son visibles.** Cada pedido pendiente figura en [Pendientes de OSTEL](Pendientes-de-OSTEL) con su fecha de pedido, responsable y días transcurridos.
3. **El informe de cierre de cada versión** detalla, junto al consumo de horas, los días de espera atribuibles a dependencias de OSTEL.
4. **Accesos, usuarios y ambientes** que deba proveer OSTEL se entregan en la fecha comprometida; si no, aplica la regla 1.

### Documentación y datos

1. **La documentación de origen la entrega OSTEL.** Procesos, normativas, códigos, circuitos y ejemplos son responsabilidad de OSTEL. Si hay que relevar algo que no está documentado, ese relevamiento es una actividad que consume horas y requiere estimación aprobada.
2. **La calidad del dato de origen es responsabilidad de OSTEL.** ICORE migra la información tal como la recibe, informa cada inconsistencia detectada y aplica el tratamiento que OSTEL decida por email.
3. **Lo que no está en la documentación aprobada está fuera de alcance**, aunque se haya mencionado en una reunión.
4. **Un cambio sobre una definición ya aprobada es un cambio de alcance**, sin importar su tamaño: inicia un nuevo ciclo de análisis, estimación y confirmación.

### Bug o cambio

| Es un **bug** cuando… | Es un **cambio** cuando… |
|---|---|
| La funcionalidad no cumple un criterio de aceptación aprobado por OSTEL. | Se pide algo distinto, adicional o que no estaba en los criterios de aceptación aprobados. |
| Se corrige dentro de las horas ya estimadas. | Sigue el ciclo completo y consume horas nuevas. |

### Validación de entregas

1. OSTEL valida cada entrega dentro de los **5 días hábiles** posteriores a su presentación.
2. Si la validación no llega en ese plazo, el ítem queda **"Pendiente de validación de OSTEL"**: las horas consumidas se informan igual y el equipo continúa con los siguientes ítems de la versión.
3. Las observaciones que lleguen después de ese plazo se registran como un **ítem nuevo** y se planifican en una próxima versión.

### Garantía post-despliegue

Los bugs detectados dentro de los **30 días corridos** posteriores al despliegue de una funcionalidad se corrigen sin consumo de horas. Pasado ese plazo, toda corrección consume horas del paquete.

### Capacitación

ICORE capacita a los **usuarios clave** designados por OSTEL y entrega material de apoyo. Los usuarios clave son responsables de replicar la capacitación dentro de su área. Las capacitaciones adicionales se estiman y consumen horas.

---

## Flujo de trabajo

```mermaid
flowchart TD
    A([Nuevo requerimiento por email]) --> B["ANÁLISIS<br/>(equipo ICORE)"]
    B --> Q{¿Falta alguna<br/>definición?}
    Q -- SÍ --> W["ICORE propone alternativas<br/>En espera de OSTEL"]
    W --> B
    Q -- NO --> C["PROPUESTA<br/>(a OSTEL)"]
    C --> D{¿OSTEL confirma<br/>por email?}
    D -- SÍ --> E[ESTIMACIÓN DE HORAS]
    D -- NO --> Z1([Ajuste o descarte])
    E --> F["DOCUMENTACIÓN<br/>(funcional y técnica)"]
    F --> G["PRESENTACIÓN<br/>(a OSTEL)"]
    G --> H{¿OSTEL aprueba<br/>por email?}
    H -- SÍ --> P["PLANIFICACIÓN DE LA VERSIÓN<br/>(prioridad, capacidad y alcance)"]
    H -- NO --> Z2([Revisión de propuesta])
    P --> I[DESARROLLO]
    I --> J[PRUEBAS]
    J --> V["VALIDACIÓN DE OSTEL<br/>(5 días hábiles)"]
    V --> K["CAPACITACIÓN<br/>(si aplica)"]
    K --> L[DESPLIEGUE]
    L --> M([Cierre del ciclo<br/>con acta por email])

    classDef step fill:#eef2ff,stroke:#4f46e5,color:#1e1b4b
    classDef gate fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef end1 fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef cancel fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class B,C,E,F,G,P,I,J,V,K,L step
    class Q,D,H gate
    class A,M end1
    class Z1,Z2,W cancel
```

> **📝 Importante:** una vez aprobado, el requerimiento **no entra automáticamente en desarrollo**. Primero se incorpora al backlog priorizado y se confirma en la **planificación de la versión** según prioridad, capacidad del equipo, dependencias y compromisos ya asumidos.

---

## Etapas en detalle

<details>
<summary><strong>1 — Recepción del requerimiento</strong></summary>

- OSTEL envía el requerimiento **por email** desde una casilla oficial.
- El equipo acusa recibo por el mismo hilo **dentro de las 24 horas hábiles**.
- Se crea un **Issue en GitHub** con título, descripción completa, label `requerimiento` y label del módulo.
- Se asigna un analista responsable y el Issue pasa a **"En análisis"**.

</details>

<details>
<summary><strong>2 — Análisis</strong></summary>

- El equipo estudia el requerimiento: impacto funcional, técnico, sobre los datos y sobre procesos existentes.
- Se identifican dudas o ambigüedades y se piden aclaraciones por email al referente del área.
- Si falta una definición, ICORE propone alternativas con su impacto y **espera la decisión de OSTEL por email**; no avanza con ninguna por su cuenta.
- El analista puede convocar las reuniones que considere necesarias hasta tener una comprensión **completa y concreta** del requerimiento. Cada reunión consume horas del paquete y deja minuta.
- Si el requerimiento depende de documentación o archivos pendientes de OSTEL, pasa a **"En espera de OSTEL"** hasta recibirlos.

> ℹ️ Consume horas desde que comienza el análisis.

</details>

<details>
<summary><strong>3 — Propuesta</strong></summary>

- El equipo redacta una propuesta de solución con el alcance definido: flujos, pantallas y reglas de negocio.
- Se agenda una reunión breve para presentarla y luego se envía por email.
- OSTEL puede **aceptar, pedir ajustes o descartar** el requerimiento, siempre respondiendo por email.

</details>

<details>
<summary><strong>4 — Estimación</strong></summary>

- Con la propuesta confirmada, el equipo estima las horas por etapa: análisis, desarrollo, pruebas, despliegue y capacitación.
- La estimación se presenta como **rango** (ej.: 8–12 horas) para contemplar variabilidad.
- Se verifica que haya saldo suficiente o se solicita renovación del paquete.
- La estimación se registra en el Issue y se envía por email para su aprobación.

</details>

<details>
<summary><strong>5 — Documentación</strong></summary>

Se genera la documentación técnica y funcional del requerimiento:

- Descripción del problema y solución propuesta
- Flujos y pantallas
- Reglas de negocio
- Criterios de aceptación
- Alcance y exclusiones
- Estimación de horas por etapa

La documentación queda accesible desde [Iniciativas](Iniciativas) para todo el equipo.

</details>

<details>
<summary><strong>6 — Presentación y aprobación</strong></summary>

- Se presenta la documentación a OSTEL en una reunión formal.
- La **minuta** (acuerdos, responsables, fecha) se publica en esta wiki y se envía por email.
- El referente institucional confirma **por email** su aprobación.
- El PM deja constancia de la aprobación en el Issue y lo pasa a **"Aprobado"**.

> ⚠️ **Sin email de aprobación, no se inicia el desarrollo.**

</details>

<details>
<summary><strong>7 — Planificación de la versión</strong></summary>

- El requerimiento aprobado se incorpora al backlog priorizado.
- En la planificación de la próxima versión se evalúa: prioridad, capacidad del equipo, dependencias y compromisos ya asumidos.
- El alcance de la versión se envía por email y se confirma antes de empezar.

> ℹ️ El backlog no es FIFO: se prioriza por impacto y dependencias.

</details>

<details>
<summary><strong>8 — Desarrollo</strong></summary>

- El equipo implementa la solución en PLEXO según lo documentado y aprobado.
- Se registran las horas consumidas por tarea.
- El Issue avanza a **"En desarrollo"**.

> ⚠️ **Cambios de alcance durante el desarrollo requieren un nuevo ciclo de análisis, estimación y confirmación por email.**

</details>

<details>
<summary><strong>9 — Pruebas y validación</strong></summary>

- El equipo realiza pruebas **funcionales y de regresión**, con datos de prueba (nunca con datos reales de afiliados fuera del ambiente acordado).
- Se documenta el resultado por criterio de aceptación y se publica en esta wiki.
- El referente del área valida los flujos clave y confirma el resultado por email dentro de los **5 días hábiles**.
- Si hay observaciones dentro de los criterios aprobados, se corrigen y se vuelven a probar dentro del bloque de horas estimado (salvo que el volumen lo supere).

</details>

<details>
<summary><strong>10 — Capacitación</strong></summary>

- Se realiza solo cuando la funcionalidad lo requiere, a los usuarios clave designados por OSTEL.
- Puede ser presencial, por videollamada o mediante documentación de usuario.
- Se agenda por email con anticipación y consume horas del paquete.

</details>

<details>
<summary><strong>11 — Despliegue</strong></summary>

- La ventana de despliegue se acuerda por email.
- El equipo despliega en el entorno productivo y verifica el funcionamiento post-deploy.
- El **acta de cierre** se publica en esta wiki y se envía por email para su confirmación.
- El Issue se cierra en GitHub con el consumo real de horas registrado.
- Desde el despliegue corren los **30 días corridos** de garantía.

</details>

---

## Documentación producida en cada etapa

| Etapa | Documento generado | Dónde se publica | Confirmación por email |
|---|---|---|:-:|
| Recepción | Issue creado + acuse de recibo | GitHub (Issue) + email | — |
| Análisis | Notas de relevamiento / pedidos de definición | GitHub (Issue) + email | ✔️ si hay definiciones |
| Propuesta | Propuesta de solución | GitHub (Issue) + email | ✔️ |
| Estimación | Estimación de horas por etapa | GitHub (Issue) + email | ✔️ |
| Documentación | Documento funcional y técnico | **Wiki → Iniciativas** | — |
| Presentación | Minuta de reunión | **Wiki** + email | ✔️ |
| Planificación | Definición de la versión | **Wiki** + email | ✔️ |
| Pruebas | Reporte de pruebas por criterio | **Wiki** + email | ✔️ |
| Despliegue | Acta de cierre del ciclo | **Wiki** + email | ✔️ |

---

## Reglas generales

> **🛑 Reglas que no se negocian**
>
> 1. **OSTEL decide, ICORE propone.** ICORE no toma ninguna decisión funcional, de alcance, de datos ni de prioridad sin el visto bueno previo de OSTEL por email.
> 2. **Toda confirmación es por email.** Acuerdos, aprobaciones y cambios valen solo si se confirman por email desde una casilla oficial. Reuniones, llamadas y chats no tienen validez contractual.
> 3. **Sin aprobación no hay desarrollo.** El equipo no inicia el desarrollo sin el email de aprobación de OSTEL.
> 4. **Las esperas corren los plazos.** Toda demora en información, documentación, accesos o validaciones de OSTEL corre las entregas en la misma medida.
> 5. **Cambios de alcance reinician el ciclo.** Si OSTEL pide cambios sobre un requerimiento ya aprobado, se genera un nuevo ciclo de análisis, estimación y confirmación.
> 6. **Toda actividad se registra.** Reuniones, análisis, desarrollo, pruebas y despliegue siempre generan un registro de horas consumidas.
> 7. **Transparencia en el consumo.** OSTEL puede pedir su saldo y el detalle de consumo en cualquier momento.
> 8. **Datos personales protegidos.** Los datos de afiliados se intercambian solo por el repositorio seguro acordado y nunca se publican en Issues, en esta wiki ni por mensajería (Ley 25.326).

---

## Planificación por versiones

El trabajo se organiza en **versiones**: iteraciones de duración variable que agrupan un conjunto de requerimientos priorizados y aprobados.

| | |
|---|---|
| ⏲️ **Duración variable** | Se acuerda con OSTEL según la complejidad del alcance de cada versión. |
| 🎯 **Alcance definido** | Al comenzar la versión se define qué ítems del backlog se comprometen y se confirma por email. |
| 🔒 **Foco protegido** | Durante la versión el equipo trabaja únicamente sobre los ítems comprometidos. Los cambios se tratan en la siguiente versión. |
| 📊 **Revisión al cierre** | Reunión final con OSTEL para presentar lo entregado, validar resultados y planificar el siguiente ciclo. |
| 🔢 **Consumo informado** | Al cierre de cada versión se informa por email el consumo real de horas y los días de espera por dependencias de OSTEL. |
| 🔗 **Trazabilidad** | La definición y el estado de cada versión se publican en esta wiki y se siguen en el tablero de **GitHub Projects**. |
