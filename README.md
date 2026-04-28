# 🦞 Agente de Onboarding con OpenClaw

## Visión General

Este proyecto define la arquitectura y flujo de trabajo de un agente autónomo de onboarding
construido sobre [OpenClaw](https://openclaw.ai), una plataforma open-source de agentes de IA
que se ejecuta localmente y se conecta a plataformas de mensajería como Slack.

El agente guía a nuevos empleados a través de su proceso de incorporación de forma
conversacional, proactiva y personalizada según el rol.

---

## Diagrama de Arquitectura

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        OPENCLAW RUNTIME (Self-Hosted)                       │
│                                                                             │
│  ┌───────────────┐    ┌──────────────────┐    ┌─────────────────────────┐   │
│  │   HEARTBEAT   │───▶│  MOTOR DE AGENTE │───▶│   PROVEEDOR LLM        │   │
│  │    LOOP       │    │  (Orquestador)   │◀───│  (DeepSeek/OpenAI/     │   │
│  │               │    │                  │    │   Anthropic/Local)      │   │
│  │ • Cron jobs   │    │ • Contexto       │    └─────────────────────────┘   │
│  │ • Recordat.   │    │ • Memoria        │                                  │
│  │ • Seguimiento │    │ • Decisiones     │    ┌─────────────────────────┐   │
│  └───────────────┘    │ • Enrutamiento   │───▶│   MEMORIA PERSISTENTE  │   │
│                       └──────┬───────────┘    │                         │   │
│                              │                │ • Progreso empleado     │   │
│                              │                │ • Historial de chat     │   │
│                              │                │ • Estado del cronograma │   │
│                              ▼                └─────────────────────────┘   │
│                    ┌─────────────────────┐                                  │
│                    │      SKILLS         │                                  │
│                    │   (Habilidades)     │                                  │
│                    └─────────┬───────────┘                                  │
│           ┌──────────┬──────┴──────┬──────────┬──────────┐                  │
│           ▼          ▼             ▼          ▼          ▼                  │
│  ┌──────────┐ ┌───────────┐ ┌──────────┐ ┌────────┐ ┌────────────┐        │
│  │Cronograma│ │ Guía de   │ │Evaluación│ │Escalado│ │Notificación│        │
│  │Generator │ │ Progreso  │ │& Feedback│ │& Routing│ │& Reminders │        │
│  │          │ │           │ │          │ │        │ │            │        │
│  │Genera el │ │Guía paso  │ │Evalúa    │ │Redirige│ │Envía       │        │
│  │plan de   │ │a paso al  │ │comprensión│ │a humanos│ │recordatorios│       │
│  │onboarding│ │empleado   │ │y progreso│ │cuando  │ │proactivos  │        │
│  │por rol   │ │en cada    │ │mediante  │ │necesario│ │sobre tareas│        │
│  │          │ │actividad  │ │conversac.│ │        │ │pendientes  │        │
│  └──────────┘ └───────────┘ └──────────┘ └────────┘ └────────────┘        │
│                                                                             │
└──────────────────────────────────┬──────────────────────────────────────────┘
                                   │
                          ┌────────┴────────┐
                          │  CANAL: SLACK   │
                          │  (Adaptador)    │
                          └────────┬────────┘
                                   │
                    ┌──────────────┼──────────────┐
                    ▼              ▼              ▼
             ┌───────────┐ ┌───────────┐ ┌───────────────┐
             │  Nuevo    │ │  Manager  │ │  HR / People  │
             │  Empleado │ │  del área │ │  Operations   │
             └───────────┘ └───────────┘ └───────────────┘
```

---

## Flujo de Trabajo Detallado

```
┌─────────────────────────────────────────────────────────────────────┐
│                    FLUJO DEL AGENTE DE ONBOARDING                   │
└─────────────────────────────────────────────────────────────────────┘

 FASE 0: CONFIGURACIÓN (Pre-onboarding)
 ═══════════════════════════════════════

 HR/Admin registra nuevo empleado
         │
         ▼
 ┌───────────────────────────────┐
 │  Datos de entrada:            │
 │  • Nombre del empleado        │
 │  • Rol / Puesto               │
 │  • Fecha de inicio            │
 │  • Manager asignado           │
 │  • Slack ID (o email)         │
 └───────────────┬───────────────┘
                 │
                 ▼
 ┌───────────────────────────────┐
 │  El agente selecciona la      │
 │  BASE DE CONOCIMIENTO         │
 │  correspondiente al rol       │
 │  (ver sección de configs)     │
 └───────────────┬───────────────┘
                 │
                 ▼
 ┌───────────────────────────────┐
 │  SKILL: Cronograma Generator  │
 │                               │
 │  Genera plan personalizado:   │
 │  • Semana 1: Orientación      │
 │  • Semana 2: Herramientas     │
 │  • Semana 3: Inmersión        │
 │  • Semana 4: Autonomía        │
 │  (duración configurable)      │
 └───────────────┬───────────────┘
                 │
                 ▼

 FASE 1: PRIMER CONTACTO (Día 1)
 ════════════════════════════════

 ┌───────────────────────────────┐
 │  El agente INICIA conversación│
 │  en Slack con el empleado:    │
 │                               │
 │  "¡Hola [Nombre]! 👋         │
 │   Soy tu asistente de        │
 │   onboarding. Voy a          │
 │   acompañarte durante tus    │
 │   primeras semanas como       │
 │   [Rol]. Te preparé un plan  │
 │   personalizado..."          │
 └───────────────┬───────────────┘
                 │
                 ▼
 ┌───────────────────────────────┐
 │  Presenta el cronograma       │
 │  completo y pide confirmación │
 │  o ajustes al empleado        │
 └───────────────┬───────────────┘
                 │
                 ▼

 FASE 2: EJECUCIÓN DIARIA (Semanas 1-N)
 ═══════════════════════════════════════

         ┌──────────────────┐
         │  HEARTBEAT LOOP  │◀─────────────────────────┐
         │  (cada mañana)   │                           │
         └────────┬─────────┘                           │
                  │                                     │
                  ▼                                     │
    ┌─────────────────────────────┐                     │
    │  ¿Hay actividades para hoy? │                     │
    └──────┬──────────────┬───────┘                     │
           │              │                             │
          SÍ             NO                             │
           │              │                             │
           ▼              ▼                             │
  ┌──────────────┐  ┌──────────────┐                    │
  │ Envía mensaje│  │ Mensaje de   │                    │
  │ con tareas   │  │ ánimo o tip  │                    │
  │ del día      │  │ del día      │                    │
  └──────┬───────┘  └──────────────┘                    │
         │                                              │
         ▼                                              │
  ┌──────────────────────────────────┐                  │
  │  LOOP DE INTERACCIÓN             │                  │
  │                                  │                  │
  │  Empleado puede:                 │                  │
  │  • Preguntar dudas               │                  │
  │  • Marcar tarea completa         │                  │
  │  • Pedir ayuda                   │                  │
  │  • Solicitar accesos             │                  │
  └──────────────┬───────────────────┘                  │
                 │                                      │
    ┌────────────┼────────────┬──────────┐              │
    ▼            ▼            ▼          ▼              │
 ┌────────┐ ┌────────┐ ┌─────────┐ ┌─────────┐         │
 │Escalado│ │ Guía   │ │Evaluac. │ │Progreso │         │
 │        │ │        │ │         │ │         │         │
 │Redirige│ │Responde│ │Actualiza│ │Marca    │         │
 │a humano│ │dudas   │ │progreso │ │completo │         │
 │para    │ │con base│ │y evalúa │ │y avanza │         │
 │accesos │ │de      │ │compren- │ │al       │         │
 │y datos │ │conoci- │ │sión     │ │siguiente│         │
 │sensib. │ │miento  │ │         │ │paso     │         │
 └────────┘ └────────┘ └─────────┘ └─────────┘         │
                                                        │
  ┌──────────────────────────────────┐                  │
  │  Fin del día → Resumen diario   │                  │
  │  + preview de mañana            │──────────────────┘
  └──────────────────────────────────┘


 FASE 3: CIERRE DE ONBOARDING
 ═════════════════════════════

  ┌────────────────────────────────┐
  │  Todas las actividades         │
  │  completadas                   │
  └───────────────┬────────────────┘
                  │
                  ▼
  ┌────────────────────────────────┐
  │  SKILL: Evaluación Final       │
  │                                │
  │  • Resumen de progreso         │
  │  • Áreas donde hubo dudas     │
  │  • Recomendaciones             │
  │  • Feedback del empleado       │
  └───────────────┬────────────────┘
                  │
                  ▼
  ┌────────────────────────────────┐
  │  Notifica al Manager:          │
  │                                │
  │  "El onboarding de [Nombre]   │
  │   ha finalizado. Resumen:     │
  │   ✅ 28/30 actividades         │
  │   ⚠️ Necesita refuerzo en X   │
  │   📊 Reporte completo adjunto" │
  └────────────────────────────────┘
```

---

## Estructura de la Base de Conocimiento (Configurable por Rol)

```
knowledge-bases/
│
├── _shared/                          # Conocimiento común a todos los roles
│   ├── company-culture.md            # Cultura, valores, misión
│   ├── organizational-chart.md       # Estructura organizacional
│   ├── tools-and-platforms.md        # Herramientas generales (email, calendar, etc.)
│   ├── policies.md                   # Políticas generales (vacaciones, horarios, etc.)
│   ├── contacts-directory.md         # A quién contactar para qué
│   └── faq.md                        # Preguntas frecuentes generales
│
├── engineering/
│   ├── onboarding-config.yaml        # Configuración: duración, fases, actividades
│   ├── dev-environment-setup.md      # Setup del entorno de desarrollo
│   ├── git-workflow.md               # Flujo de trabajo con Git
│   ├── architecture-overview.md      # Arquitectura del sistema
│   ├── coding-standards.md           # Estándares de código
│   ├── ci-cd-pipeline.md             # Pipeline de CI/CD
│   └── access-requests.md            # Cómo pedir accesos (sin credenciales)
│
├── design/
│   ├── onboarding-config.yaml
│   ├── design-system.md
│   ├── tools-figma-setup.md
│   ├── brand-guidelines.md
│   └── review-process.md
│
├── sales/
│   ├── onboarding-config.yaml
│   ├── crm-guide.md
│   ├── sales-playbook.md
│   ├── product-knowledge.md
│   └── territory-mapping.md
│
└── [nuevo-rol]/                      # Fácilmente extensible
    ├── onboarding-config.yaml
    └── *.md
```

### Ejemplo de `onboarding-config.yaml`

```yaml
role: engineering
display_name: "Ingeniero de Software"
duration_weeks: 4
manager_slack_channel: "#eng-managers"

phases:
  - name: "Orientación General"
    week: 1
    days:
      - day: 1
        activities:
          - title: "Bienvenida y presentación del equipo"
            type: meeting
            description: "Conocer al equipo y al manager directo"
            duration: "1h"
          - title: "Revisar cultura y valores de la empresa"
            type: reading
            resource: "_shared/company-culture.md"
            duration: "30min"
          - title: "Configurar email y calendario"
            type: task
            description: "Configurar cuentas corporativas"
            contact_for_help: "IT Support (#it-support)"
      - day: 2
        activities:
          - title: "Setup del entorno de desarrollo"
            type: task
            resource: "engineering/dev-environment-setup.md"
            duration: "3h"
            contact_for_help: "DevOps (#devops-help)"
          - title: "Revisar flujo de Git"
            type: reading
            resource: "engineering/git-workflow.md"
            duration: "1h"

  - name: "Inmersión Técnica"
    week: 2
    days:
      - day: 1
        activities:
          - title: "Arquitectura del sistema"
            type: reading
            resource: "engineering/architecture-overview.md"
            duration: "2h"
            evaluation:
              type: conversational
              questions:
                - "¿Puedes explicarme los componentes principales del sistema?"
                - "¿Cómo se comunican los microservicios entre sí?"

  - name: "Práctica Guiada"
    week: 3
    # ...

  - name: "Autonomía"
    week: 4
    # ...

escalation_contacts:
  accesos_sistemas: { name: "IT Support", channel: "#it-support" }
  dudas_tecnicas: { name: "Tech Lead", channel: "#eng-leads" }
  temas_hr: { name: "People Ops", channel: "#people-ops" }
  emergencias: { name: "Manager directo", notify: true }
```

---

## Diagrama de Interacción: Manejo de Solicitudes Sensibles

```
  Empleado pregunta:
  "¿Cuáles son las credenciales de producción?"
         │
         ▼
  ┌──────────────────────────────┐
  │  Agente detecta solicitud    │
  │  de datos sensibles          │
  └──────────────┬───────────────┘
                 │
                 ▼
  ┌──────────────────────────────┐
  │  ❌ NO proporciona datos      │
  │                              │
  │  ✅ Responde:                 │
  │  "No tengo acceso a          │
  │   credenciales, pero puedo   │
  │   ayudarte. Para accesos de  │
  │   producción, contacta a     │
  │   [DevOps Lead] en           │
  │   #devops-help o levanta un  │
  │   ticket en [URL del ITSM]"  │
  └──────────────────────────────┘
```

---

## Diagrama de Componentes OpenClaw

```
  ┌─────────────────────────────────────────────────────────┐
  │                   OPENCLAW INSTANCE                      │
  │                                                         │
  │  ┌─────────────────────────────────────────────────┐    │
  │  │              WORKSPACE DEL AGENTE                │    │
  │  │                                                  │    │
  │  │  📁 skills/                                      │    │
  │  │  ├── onboarding-scheduler/                       │    │
  │  │  │   ├── SKILL.md          # Descripción         │    │
  │  │  │   └── generate-plan.py  # Lógica              │    │
  │  │  ├── progress-tracker/                           │    │
  │  │  │   ├── SKILL.md                                │    │
  │  │  │   └── track.py                                │    │
  │  │  ├── knowledge-query/                            │    │
  │  │  │   ├── SKILL.md                                │    │
  │  │  │   └── query.py                                │    │
  │  │  ├── slack-notifier/                             │    │
  │  │  │   ├── SKILL.md                                │    │
  │  │  │   └── notify.py                               │    │
  │  │  └── evaluation-engine/                          │    │
  │  │      ├── SKILL.md                                │    │
  │  │      └── evaluate.py                             │    │
  │  │                                                  │    │
  │  │  📁 knowledge-bases/        # Bases configurables│    │
  │  │  📁 state/                  # Estado persistente │    │
  │  │  📄 persona.md              # Personalidad       │    │
  │  │  📄 config.yaml             # Config general     │    │
  │  └─────────────────────────────────────────────────┘    │
  │                                                         │
  │  ┌──────────┐  ┌──────────┐  ┌──────────────────────┐   │
  │  │  Slack   │  │  LLM     │  │  Heartbeat / Cron    │   │
  │  │  Channel │  │  Gateway  │  │  (Tareas proactivas) │   │
  │  └──────────┘  └──────────┘  └──────────────────────┘   │
  └─────────────────────────────────────────────────────────┘
```

---

## Resumen de Principios de Diseño

| Principio                | Implementación                                                                         |
| ------------------------ | -------------------------------------------------------------------------------------- |
| **Configurable por rol** | Cada rol tiene su propia carpeta en `knowledge-bases/` con un `onboarding-config.yaml` |
| **Proactivo**            | El heartbeat loop de OpenClaw inicia conversaciones y envía recordatorios              |
| **Sin datos sensibles**  | El agente nunca almacena ni transmite credenciales; solo redirige a contactos          |
| **Conversacional**       | Usa el LLM para interacciones naturales, evaluaciones y resolución de dudas            |
| **Escalable**            | Agregar un nuevo rol = crear una nueva carpeta con config y documentos                 |
| **Observable**           | El manager recibe reportes de progreso y alertas cuando hay bloqueos                   |

---

## Próximos Pasos

1. **Definir los roles iniciales** — ¿Qué puestos necesitan onboarding primero?
2. **Crear las bases de conocimiento** — Documentar el contenido de cada rol
3. **Escribir los Skills de OpenClaw** — Implementar la lógica de cada habilidad
4. **Configurar el canal de Slack** — Conectar OpenClaw con el workspace de Slack
5. **Instalar OpenClaw localmente** — Seguir la [guía de instalación](https://openclaw.ai)
6. **Probar con un onboarding piloto** — Validar el flujo con un caso real
