# OSTEL — Centro de Control del Proyecto

> **📌 Espacio único de seguimiento**
>
> Toda la información del proyecto de implementación de **PLEXO** en **OSTEL**, en un solo lugar: alcance, equipo, metodología, iniciativas y pendientes. Mantenido por el equipo de **ICORE**, accesible para OSTEL.

---

## Estado del proyecto

| | |
|---|---|
| 🟡 **Estado actual** | **Inicio — Kick off.** Alineación de objetivos, equipo y forma de trabajo. |
| 🏁 **Próximo hito** | [Kick Off](Kick-Off) y confirmación por email de los acuerdos y de los 10 puntos críticos. |
| 📅 **Última actualización** | 20 de noviembre de 2026 — documentación viva, se actualiza al cierre de cada versión. |

---

## Accesos principales

| Sección | Para qué sirve |
|---|---|
| 🏁 [**Kick Off**](Kick-Off) | Objetivos, diagnóstico, alcance y definiciones críticas para arrancar |
| 👥 [**Equipo**](Equipo) | Quién es quién, cómo se toman decisiones y quién aprueba cada etapa |
| ⚙️ [**Metodología**](Metodología) | Paquete de horas, etapas, confirmación por email y reglas de trabajo |
| 🧩 [**Iniciativas**](Iniciativas) | Los nueve módulos con su estado y el acceso a su documentación funcional |
| ⏳ [**Pendientes de OSTEL**](Pendientes-de-OSTEL) | Información y confirmaciones que el proyecto espera de OSTEL |

---

## Flujo operativo

```mermaid
flowchart LR
    A([Requerimiento<br/>por email]) --> B[Validar alcance]
    B --> C[Confirmar<br/>por email]
    C --> D[Priorizar y<br/>asignar a versión]
    D --> E[Ejecutar<br/>con trazabilidad]
    E --> F[Validar con<br/>pruebas y evidencia]
    F --> G([Cerrar versión<br/>con acta])

    classDef step fill:#eef2ff,stroke:#4f46e5,color:#1e1b4b
    classDef start fill:#ddd6fe,stroke:#7c3aed,color:#2e1065
    class B,C,D,E,F step
    class A,G start
```

1. **Registrar** el requerimiento recibido por email y validar alcance.
2. **Confirmar** propuesta y estimación por email.
3. **Priorizar** y asignar a la versión correspondiente.
4. **Ejecutar** el desarrollo con trazabilidad en GitHub.
5. **Validar** con pruebas funcionales y evidencia.
6. **Cerrar** la versión con acta y reporte de consumo.

---

## Qué revisar según tu rol

**Referente de OSTEL**

| Para qué | Ir a |
|---|---|
| Alinear objetivos y alcance | [Kick Off](Kick-Off) |
| Saber quién es quién | [Equipo](Equipo) |
| Saber cómo aprobar | [Metodología → Confirmación por email](Metodología#confirmación-por-email) |
| Ver qué información falta enviar | [Pendientes de OSTEL](Pendientes-de-OSTEL) |

**Equipo ICORE**

| Para qué | Ir a |
|---|---|
| Etapas y documentos de cada requerimiento | [Metodología](Metodología) |
| Responsabilidades por etapa | [Equipo → Matriz de responsabilidades](Equipo#matriz-de-responsabilidades-por-etapa) |
| Documentación funcional por módulo | [Iniciativas](Iniciativas) |

---

> **💡 Si recién empezás:** [Kick Off](Kick-Off) → [Equipo](Equipo) → [Metodología](Metodología). Tres páginas y tenés el contexto completo para participar.
