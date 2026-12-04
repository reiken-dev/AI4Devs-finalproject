## Índice

0. [Ficha del proyecto](#0-ficha-del-proyecto)
1. [Descripción general del producto](#1-descripción-general-del-producto)
2. [Arquitectura del sistema](#2-arquitectura-del-sistema)
3. [Modelo de datos](#3-modelo-de-datos)
4. [Especificación de la API](#4-especificación-de-la-api)
5. [Historias de usuario](#5-historias-de-usuario)
6. [Tickets de trabajo](#6-tickets-de-trabajo)
7. [Pull requests](#7-pull-requests)

---

## 0. Ficha del proyecto

### **0.1. Tu nombre completo:**
Jorge Carmona

### **0.2. Nombre del proyecto:**
E-Cuidadores

### **0.3. Descripción breve del proyecto:**
Aplicación web para que los hermanos y familiares que cuidan a una persona compartan un mismo registro de medicinas, tomas, citas y novedades, y lleguen a cada consulta médica con la misma información.

### **0.4. URL del proyecto:**
https://e-cuidadores.com (en pruebas: todavía no se aceptan pagos).

### 0.5. URL o archivo comprimido del repositorio
La rama de esta entrega, enviada en el formulario del curso. Este repositorio contiene **solo documentación**: el código no se incluye porque la licencia de la plantilla de partida no permite publicarlo.

**Punto de partida:** el proyecto se construye sobre una plantilla comercial de aplicación web (landing, onboarding, páginas legales y una demostración con datos en el navegador), usada bajo su licencia. El trabajo del curso es convertirla en un producto que varias personas usen juntas: alcance, cuentas, base de datos con permisos, invitaciones, sincronización y pruebas.

---

## 1. Descripción general del producto

### **1.1. Objetivo:**

**Problema.** Cuando varias personas de una familia cuidan a alguien, la información que importa queda repartida en la memoria de cada una, en libretas y en chats. Quien lleva al paciente a la consulta no sabe qué pasó con los demás, nadie tiene certeza de si una medicina se tomó, y una dosis puede repetirse.

**Para quién.**
- **Organizador (usuario principal):** hijo o hija de 20 a 50 años que coordina el cuidado de su madre o padre.
- **Familiar invitado:** hermano, sobrino u otro integrante que anota y consulta.
- **Persona cuidada (opcional):** confirma sus propias tomas en una vista simple.

**Qué introduce el usuario:** el perfil de la persona cuidada, sus medicinas y horarios, la confirmación (u omisión con motivo) de cada toma, las citas y las notas de la bitácora.

**Qué le devuelve el sistema:** qué toma sigue, qué se dio, quién la registró y a qué hora, lo que anotaron los demás y una hoja resumen para llevar al médico.

**Propuesta de valor:** «Llega a cada consulta sabiendo lo mismo que el resto de la familia, y deja de preguntarte si se tomó la medicina».

### **1.2. Características y funcionalidades principales:**

**Must-have (alcance del MVP del curso)**

| # | Funcionalidad | Qué hace |
|---|---|---|
| F1 | Círculo familiar | Cuenta propia, creación del círculo de la persona cuidada e invitación a hermanos por enlace que vence y se puede revocar (hasta 12 personas). |
| F2 | Medicinas y tomas | Alta de medicinas con horarios y frecuencia. Cada toma queda como dada u omitida con motivo, con autor y hora. No se duplica. |
| F3 | Citas y bitácora compartidas | Citas con lugar, acompañante y resultado. Notas de síntomas, ánimo y comida. Todo el círculo ve lo mismo. |
| F4 | Resumen para el médico | Hoja imprimible con alergias, medicinas y tomas registradas. No diagnostica ni interpreta. |

**Flujo principal (de extremo a extremo):** crear el círculo → invitar a un hermano → registrar una medicina → confirmar la toma → el hermano la ve → generar el resumen para la consulta.

**Should-have (opcionales):** modo simple para la persona cuidada y vista semanal del círculo.

**Fuera del alcance:** gastos y compras entre cuidadores, acompañamiento emocional, orientación clínica, adjuntar documentos, varios pacientes por cuenta y cobros en línea (quedan para después del curso).

**Estado actual.** F1 a F4 tienen código. La sincronización entre dos cuentas se probó contra un Supabase real. Falta completar la prueba de punta a punta en producción.

### **1.3. Diseño y experiencia de usuario:**

Recorrido: landing → cinco preguntas de bienvenida con una muestra del resultado → crear cuenta → crear el círculo → «Hoy» (próxima toma) → medicinas, citas, bitácora y familia → resumen para el médico.

Criterios de diseño: pensado para el teléfono, texto de 16 px o más, botones principales de 56 px, objetivos táctiles de 44 px o más, foco visible, respeto del movimiento reducido y textos sin culpa.

Capturas del sitio publicado (4 de diciembre de 2026), con datos ficticios:

<img src="docs/entrega-1/01-inicio.png" width="200" alt="Página de inicio">
<img src="docs/entrega-1/02-onboarding.png" width="200" alt="Primera pregunta de bienvenida">
<img src="docs/entrega-1/03-medicina.png" width="200" alt="Registro de la primera medicina">
<img src="docs/entrega-1/04-vista-previa.png" width="200" alt="Muestra de la próxima toma">
<img src="docs/entrega-1/05-entrar.png" width="200" alt="Entrar o crear cuenta">

### **1.4. Instrucciones de instalación:**

Los pasos se ejecutan sobre el repositorio del código (no incluido aquí).

Requisitos: Node 22.18 o superior (se usa Node 24) y, para cuentas reales, un proyecto de Supabase.

1. `npm ci`
2. Copiar `.env.example` a `.env.local` y completar los valores propios. Nunca se suben al repositorio.
3. En el editor SQL de Supabase, ejecutar en orden: `schema.sql`, `retencion.sql`, `permisos-service-role.sql`, `datos-reales.sql`, `invitaciones.sql`, `invitaciones-ajustes.sql`, `vigencia-y-correo.sql`, `cron-retencion.sql` y `cerrar-cuenta.sql` (carpeta `supabase/`).
4. `npm run dev` y abrir http://localhost:3000

Sin Supabase (`conexiones.supabase = false` en `lib/marca.ts`) la aplicación funciona como demostración con datos de ejemplo en el navegador.

---

## 2. Arquitectura del Sistema

### **2.1. Diagrama de arquitectura:**

```mermaid
flowchart LR
  U[Cuidadores<br/>navegador móvil] -->|HTTPS| N
  subgraph Vercel
    N[Next.js 16<br/>páginas y componentes React]
    S[Servidor: proxy, Server Actions<br/>y rutas /auth y /api]
  end
  N --> S
  U -->|clave pública + sesión<br/>lectura y escritura con RLS| DB[(Supabase<br/>PostgreSQL)]
  U --> A[Supabase Auth]
  S --> A
  S -->|clave de servicio<br/>solo en el servidor| DB
  S --> R[Resend<br/>correos]
  A -->|SMTP| R
  H[Hotmart<br/>fuera del MVP] -.->|webhook| S
```

**Patrón:** monolito modular con Next.js (frontend y backend en un repositorio) sobre un backend como servicio (Supabase). Las reglas de acceso viven en la base de datos con seguridad por fila (RLS).

**Por qué:** una sola persona puede construirlo y mantenerlo; no hay un servidor propio de API que operar; y el aislamiento entre familias no depende de que cada pantalla recuerde filtrar.

**Beneficios:** un solo lenguaje (TypeScript), despliegue automático y permisos comprobables con pruebas SQL.

**Sacrificios:** dependencia de Supabase y Vercel; parte de la lógica queda en SQL y es más difícil de depurar; la sincronización es por consulta periódica (cada 30 s), no en tiempo real; si dos personas editan el mismo registro a la vez, gana la última.

### **2.2. Descripción de componentes principales:**

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| Interfaz | React 19, Tailwind CSS 4, Radix, Motion | Pantallas (`components/app/screens`) y formularios |
| Estado y sincronización | `lib/store.ts`, `lib/datos/` | Modo demostración o remoto, cola de escrituras y sondeo |
| Servidor | Next.js 16 (App Router, Server Actions) | Sesión, invitaciones, cierre de cuenta y webhooks |
| Autenticación | Supabase Auth y `@supabase/ssr` | Registro, confirmación de correo y cookies de sesión |
| Base de datos | PostgreSQL en Supabase | Datos, RLS, funciones y triggers |
| Correos | Resend | Correos de acceso y de servicio |
| Lógica de dominio | `lib/schedule.ts`, `lib/summary.ts` | Horarios de tomas y resumen para el médico |

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**

```
app/            Rutas de Next.js: landing, onboarding, entrar, app, unirme, legales
  api/          Rutas de servidor (cron, baja, webhook)
  auth/         Vuelta de los enlaces de correo
components/     Componentes de la landing, el onboarding y la app
lib/            Lógica de dominio y adaptadores (datos, Supabase, correos), con sus pruebas
supabase/       SQL por migraciones, plantillas de correo y pruebas SQL
e2e/            Recorridos con Playwright
docs/           PRD, historias de usuario y guías de conexión
.claude/        Skills y subagente de revisión usados con Claude Code
proxy.ts        Renueva las cookies de sesión
```

La lógica pura va en `lib/` para poder probarla sin navegador; la autorización se decide en el servidor y en la base de datos, no en la interfaz.

### **2.4. Infraestructura y despliegue**

```mermaid
flowchart LR
  D[Rama feat/ECU-n] --> PR[Pull request en GitHub]
  PR --> M[main]
  M --> V[Vercel: build y publicación<br/>e-cuidadores.com]
  V --> SB[(Supabase)]
  V --> RS[Resend]
```

- Cada historia se desarrolla en una rama y entra a `main` por pull request. Vercel publica `main`.
- La base de datos se actualiza ejecutando a mano un SQL nuevo; los ya aplicados no se editan.
- Vercel Cron llama una vez al día a la ruta de retención (`vercel.json`).

### **2.5. Seguridad**

- **RLS en todas las tablas expuestas.** Cada familia solo ve su círculo.
- **Atribución fijada por la base de datos.** Un trigger escribe el autor de cada toma y nota a partir de la sesión; el navegador no puede firmar a nombre de otro.
- **Claves de servidor fuera del cliente.** `SUPABASE_SERVICE_ROLE_KEY` y los demás secretos nunca llevan `NEXT_PUBLIC_`.
- **Operaciones sensibles solo en el servidor:** altas de miembros, invitaciones y cierre de cuenta usan funciones que solo ejecuta `service_role`.
- **Sesión validada con `getUser()`**, redirecciones solo a rutas internas y política de seguridad de contenido (CSP).
- **Datos de salud** fuera de registros, analítica y URL.
- **Consentimientos separados** y guardados con la versión del texto.
- **Webhooks y cron** comparan el secreto en tiempo constante y son idempotentes.

### **2.6. Tests**

| Tipo | Herramienta | Qué cubre |
|---|---|---|
| Unitarias | Vitest | Horarios de tomas, resumen, invitaciones, sesión, adaptadores de datos |
| Integración | Vitest + PGlite (PostgreSQL en memoria) | Permisos RLS, invitaciones, vigencia y cierre de cuenta sobre el SQL real |
| De extremo a extremo | Playwright + axe | Recorrido principal en móvil y escritorio, accesibilidad y objetivos táctiles |

Última ejecución completa registrada (28-11-2026, en modo demostración): 652 pruebas unitarias e integración y 81 de extremo a extremo. Pendiente: pruebas de extremo a extremo de las pantallas internas con cuentas reales.

---

## 3. Modelo de Datos

### **3.1. Diagrama del modelo de datos:**

```mermaid
erDiagram
  auth_users ||--o{ circles : "crea"
  auth_users ||--o{ members : "es"
  circles ||--o{ members : "tiene"
  circles ||--o{ meds : "tiene"
  meds ||--o{ dose_logs : "registra"
  circles ||--o{ appointments : "tiene"
  circles ||--o{ notes : "tiene"
  circles ||--o{ invitations : "emite"
  auth_users ||--o| subscriptions : "tiene"
  auth_users ||--o{ consents : "otorga"

  auth_users { uuid id PK }
  circles {
    uuid id PK
    uuid created_by FK
    text patient_name
    int patient_age
    text_array allergies
    text timezone
  }
  members {
    uuid circle_id PK, FK
    uuid user_id PK, FK
    text name
    text role
    timestamptz last_seen_at
  }
  meds {
    uuid id PK
    uuid circle_id FK
    text name
    text dose
    text_array times
    jsonb freq
    boolean paused
  }
  dose_logs {
    uuid id PK
    uuid circle_id FK
    uuid med_id FK
    date dose_date UK
    text dose_time UK
    uuid given_by FK
    text given_by_name
    text skipped_reason
    boolean given_by_self
  }
  appointments {
    uuid id PK
    uuid circle_id FK
    text title
    date appt_date
    text appt_time
    uuid attendee_id FK
    text status
    text result
  }
  notes {
    uuid id PK
    uuid circle_id FK
    uuid author_id FK
    text kind
    text body
    timestamptz created_at
  }
  invitations {
    uuid id PK
    uuid circle_id FK
    text code UK
    timestamptz expires_at
    timestamptz revoked_at
  }
  subscriptions {
    uuid user_id PK, FK
    text status
    text plan
    timestamptz current_period_end
  }
  consents {
    bigint id PK
    uuid user_id FK
    text purpose
    text text_version
    timestamptz given_at
  }
```

### **3.2. Descripción de entidades principales:**

| Entidad | Atributos y restricciones principales | Relaciones |
|---|---|---|
| `circles` | `id` PK; `patient_name` obligatorio (1 a 80); `patient_age` entre 1 y 120; `relation`, `allergies[]`, `conditions[]`, médico y contacto de emergencia; `timezone` en la que se leen los horarios; `questions` (hasta 2000) | `created_by` → usuario (queda nulo si se borra). Una persona cuidada por círculo |
| `members` | PK compuesta (`circle_id`, `user_id`); `name` obligatorio; `role`; `last_seen_at` | N a N entre usuarios y círculos; en la práctica, un círculo por cuenta |
| `meds` | `name` obligatorio; `dose`; `times[]` de 1 a 12; `freq` (diaria, días de la semana o cada N días); `paused`; `start_at`, `schedule_from`; único (`circle_id`, `id`) | Pertenece a un círculo; `giver_id` → usuario |
| `dose_logs` | Única por (`med_id`, `dose_date`, `dose_time`); `skipped_reason` en `rechazo`, `olvido`, `ausente`, `suspendida`, `otro`; `given_by_name` obligatorio | FK compuesta (`circle_id`, `med_id`) → `meds`: nunca cruza familias |
| `appointments` | `title` obligatorio; fecha y hora; `status` en `pendiente`, `atendida`, `cancelada`; `result` (hasta 700) | Pertenece a un círculo; `attendee_id` → usuario |
| `notes` | `kind` en `sintoma`, `animo`, `comida`, `otra`; `body` de 1 a 600; `author_name` | Pertenece a un círculo; solo su autor la edita o borra |
| `invitations` | `code` único con formato `XXXX-XXXX`; vence a los 7 días; `revoked_at` | Pertenece a un círculo; solo la ve quien lo creó |
| `subscriptions` | `status` y `plan` con valores cerrados; la escribe solo el servidor | Una por usuario. El acceso de escritura del círculo depende de la del organizador |
| `consents` | `purpose` en `terms_privacy_adult`, `health_data`, `analytics`, `marketing`; solo se agregan filas | Del usuario |

Al borrar un círculo se borran en cascada sus datos, y un círculo sin miembros se elimina. Tablas de apoyo fuera del diagrama: `payment_events`, `pending_purchases`, `correo_bajas` y `correo_envios`.

---

## 4. Especificación de la API

La app no expone una API REST propia para sus datos: el navegador usa la API de Supabase (protegida por RLS) y Server Actions de Next.js para las operaciones de servidor (unirse, invitar, cerrar cuenta). Estos son los tres puntos principales del flujo.

```yaml
openapi: 3.0.3
info: { title: E-Cuidadores, version: 0.1.0 }
components:
  securitySchemes:
    apikey: { type: apiKey, in: header, name: apikey }
    sesion: { type: http, scheme: bearer, bearerFormat: JWT }
paths:
  /auth/callback:
    get:
      summary: Confirma el correo o el enlace de acceso y abre la sesión (aplicación)
      parameters:
        - { name: token_hash, in: query, schema: { type: string, maxLength: 200 } }
        - { name: type, in: query, schema: { type: string, enum: [email, signup, magiclink, recovery, email_change] } }
        - { name: code, in: query, schema: { type: string } }
        - { name: next, in: query, description: Ruta interna de destino, schema: { type: string } }
      responses:
        '307':
          description: Redirige a la ruta pedida, a /aceptar (faltan consentimientos) o a /entrar?error=...
  /rest/v1/rpc/registrar_dosis:
    post:
      summary: Registra una toma dada u omitida (Supabase)
      security: [ { apikey: [], sesion: [] } ]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [c, m, d, t]
              properties:
                c: { type: string, format: uuid, description: Círculo }
                m: { type: string, format: uuid, description: Medicina }
                d: { type: string, format: date }
                t: { type: string, example: '08:00' }
                skipped: { type: string, nullable: true, enum: [rechazo, olvido, ausente, suspendida, otro] }
                by_self: { type: boolean }
      responses:
        '204': { description: Registrada. El autor lo fija la base de datos }
        '401': { description: Sin sesión }
        '403': { description: No es miembro o el círculo no está activo }
  /rest/v1/notes:
    post:
      summary: Agrega una nota a la bitácora (Supabase)
      security: [ { apikey: [], sesion: [] } ]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [circle_id, kind, body, author_id, author_name]
              properties:
                circle_id: { type: string, format: uuid }
                kind: { type: string, enum: [sintoma, animo, comida, otra] }
                body: { type: string, minLength: 1, maxLength: 600 }
                author_id: { type: string, format: uuid }
                author_name: { type: string, description: La base lo reemplaza por el nombre del miembro }
      responses:
        '201': { description: Creada }
        '403': { description: Rechazada por RLS }
```

Ejemplo (datos ficticios):

```json
{ "c": "11111111-1111-1111-1111-111111111111", "m": "22222222-2222-2222-2222-222222222222",
  "d": "2026-12-04", "t": "08:00", "skipped": null, "by_self": false }
```

---

## 5. Historias de Usuario

**Historia de Usuario 1 — Invitar a un hermano con un enlace (F1)**

*Como* organizador del círculo, *quiero* invitar a mis hermanos con un enlace, *para* que vean y anoten en el mismo círculo sin pagar.

Criterios de aceptación:
- El enlace `/unirme/<código>` vence a los 7 días y se puede revocar.
- Quien lo abre crea su cuenta y entra al círculo; máximo 12 miembros.
- El alta la hace el servidor; el navegador no puede agregar miembros.
- El mensaje de invitación no lleva datos de salud.

**Historia de Usuario 2 — Confirmar una toma (F2)**

*Como* familiar que está con la persona cuidada, *quiero* registrar si tomó su medicina, *para* que nadie repita la dosis ni suponga que se dio.

Criterios de aceptación:
- Puedo marcarla como dada, u omitida con un motivo.
- Queda con quién la registró y a qué hora.
- La misma toma (medicina, día y hora) no se guarda dos veces; vale el último registro.
- Puedo deshacer un registro hecho por error.
- Si no se pudo guardar, la app me lo dice.

**Historia de Usuario 3 — Ver lo que anotan los demás (F3)**

*Como* hermano que comparte el cuidado, *quiero* ver lo que anotan los demás, *para* coordinarnos sin llamarnos.

Criterios de aceptación:
- La app se actualiza al abrir, al volver a la pestaña y cada 30 s mientras está visible.
- No pisa lo que estoy escribiendo.
- Un cambio de una cuenta aparece en otra en unos 30 s.

---

## 6. Tickets de Trabajo

**Ticket 1 — Backend: sesión real con cuentas de Supabase (ECU-2)**

- **Objetivo:** que `/app` solo sea accesible con una sesión válida.
- **Tareas:** instalar `@supabase/supabase-js` y `@supabase/ssr`; clientes de navegador, servidor y servicio (`lib/supabase/`); `proxy.ts` para renovar cookies; `sesionDelServidor()` en `lib/sesion.ts`; ruta `/auth/callback` con verificación por `token_hash`; registro de consentimientos.
- **Criterios de aceptación:** sin sesión, `/app` redirige a `/entrar`; sin Supabase sigue la demostración con su aviso; ninguna clave de servicio llega al cliente.
- **Pruebas:** unitarias de sesión, guard y callback (tipo inválido, token largo, destino externo).
- **Riesgos:** el enlace PKCE solo abre en el mismo navegador; por eso las plantillas de correo usan `token_hash`.

**Ticket 2 — Frontend: ver los cambios de los demás (ECU-10)**

- **Objetivo:** que cada miembro vea lo que anotan los otros sin recargar a mano.
- **Tareas:** sondeo en `lib/store.ts` al volver a la pestaña, al recuperar la conexión y cada 30 s con la pestaña visible; no sondear con escrituras sin enviar; no repintar si nada cambió.
- **Criterios de aceptación:** el cambio aparece en menos de unos 30 s con dos cuentas; sin lecturas con la pestaña oculta; un formulario abierto no pierde lo escrito.
- **Pruebas:** unitarias del almacén remoto y prueba manual con dos cuentas.
- **Límite:** sin tiempo real; en edición simultánea gana la última escritura.

**Ticket 3 — Base de datos: invitaciones al círculo (ECU-9)**

- **Objetivo:** guardar invitaciones y unir miembros sin permitir escrituras desde el navegador.
- **Tareas:** migración nueva `supabase/invitaciones.sql` con la tabla `invitations` (código único, vencimiento, revocación), RLS de lectura solo para el creador del círculo y las funciones `crear_invitacion`, `revocar_invitacion` y `unirse_con_codigo`, ejecutables solo por `service_role`. Ajustes posteriores en `invitaciones-ajustes.sql` (candado por usuario y suscripción vigente).
- **Criterios de aceptación:** un código vencido o revocado no se distingue de uno inexistente; no se supera el tope de 12; una cuenta no queda en dos círculos; el script es idempotente.
- **Pruebas:** `supabase/sql.test.ts` sobre PostgreSQL en memoria, con roles `anon`, `authenticated` y `service_role`.

---

## 7. Pull Requests

No se exige en la Entrega 1. Se documentarán tres en la entrega final.

---

## Stack tecnológico

Next.js 16 (Turbopack, React Compiler), React 19, TypeScript 6, Tailwind CSS 4, Supabase (Auth y PostgreSQL), Resend, Vercel, Vitest, PGlite, Playwright y axe.

## Uso de IA en el ciclo de vida

Análisis, diseño, implementación, pruebas, despliegue y mantenimiento. El detalle está en [prompts.md](./prompts.md).
