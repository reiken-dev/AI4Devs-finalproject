> Registro del uso de IA en E-Cuidadores. Los prompts son extractos literales del historial de trabajo (se conservan tal como se escribieron; «[…]» marca un recorte). No incluyen claves ni datos personales.

## Índice

1. [Descripción general del producto](#1-descripción-general-del-producto)
2. [Arquitectura del sistema](#2-arquitectura-del-sistema)
3. [Modelo de datos](#3-modelo-de-datos)
4. [Especificación de la API](#4-especificación-de-la-api)
5. [Historias de usuario](#5-historias-de-usuario)
6. [Tickets de trabajo](#6-tickets-de-trabajo)
7. [Pull requests](#7-pull-requests)

## Herramientas y modelos

| Herramienta / modelo | Uso |
|---|---|
| Claude Code (terminal) con Claude Sonnet 5.5 | Análisis, PRD, backlog, implementación, pruebas, revisión, despliegue y documentación |
| MCP de Atlassian (Jira) | Épicas, historias y estados del proyecto `ECU` |
| GitHub CLI desde Claude Code | Ramas y pull requests |

| Fase | Cómo se usó la IA |
|---|---|
| Análisis | Mapa del repositorio, entrevista de producto, alcance y PRD |
| Diseño | Modelo de datos, permisos y planes previos a programar |
| Implementación | Historias de la épica de conexión de servicios |
| Pruebas | Pruebas unitarias, SQL y de extremo a extremo; revisión adversarial |
| Despliegue | Guías de GitHub, Vercel, Supabase, dominio y correo |
| Mantenimiento | Diagnóstico y corrección de fallos vistos al usar la app |

## Contexto avanzado

- `CLAUDE.md` y `AGENTS.md`: reglas del proyecto (secretos, base de datos, verificación, proceso).
- Skills propias: `/priority-ticket` (toma el ticket prioritario de Jira y arranca en modo plan) y `/commit`.
- Subagente `adversarial-reviewer`: revisa cada pull request con el objetivo de refutarlo, en solo lectura.
- Modo plan antes de cambios grandes y servidor MCP de Atlassian (`.mcp.json`).
- Flujo: ticket en Jira → plan aprobado → rama → implementación y pruebas → pull request → revisión adversarial → fusión por el autor.

## Prompts clave (resumen)

1. Mapa del estado real del repositorio.
2. Entrevista de producto escéptica para definir la idea.
3. Alcance del MVP recortando con justificación.
4. Revisión adversarial del PRD.
5. Montar el proceso Jira + GitHub tomando como referencia otro proyecto.

---

## 1. Descripción general del producto

**Prompt 1:**
> Antes de nada, léete el repo y devuélveme el estado real del proyecto: qué capabilities ya existen (auth…) y un diagrama rápido del modelo de datos actual (entidades y relaciones, en Mermaid). No propongas cambios todavía; solo quiero el mapa de lo que hay.

**Prompt 2:**
> […] necesito que te conviertas en un productor partner escéptico y me generes una idea difusa para este sistema E-Cuidadores […] Antes de proponer nada hazme las 5 preguntas que mas reducirían la incertidumbre sobre el problema, los usuarios y el alcance. No asumas; pregunta. […] quédate a nivel de producto: nada de modelo de datos, esquema, estados internos, endpoints […]

**Prompt 3:**
> Con mis respuestas, propón el alcance de un MVP: problema, usuarios, propuesta de valor, alcance (in) y NO-alcance (out). Sé agresivo recortando: es un MVP, no el producto final. Justifica cada exclusión.

**Revisión del PRD:**
> […] ahora cambia de sombrero: sé un revisor de producto adversarial. Lee el PRD que acabas de escribir y atácalo. ¿Qué requisitos son ambiguos o no testables? ¿Qué supuesto, si es falso, tumba el MVP entero? ¿Dónde hay scope creep escondido? ¿Qué métrica de éxito no se puede medir de verdad? Prioriza por riesgo.

**Criterio humano:** el autor aportó el problema desde su experiencia cercana y excluyó gastos y acompañamiento emocional. Después amplió el alcance del PRD para incluir lo ya desarrollado. Para el curso se redujo a cuatro funcionalidades imprescindibles.

## 2. Arquitectura del Sistema

### **2.1. Diagrama de arquitectura:**
La arquitectura base venía de la plantilla y se completó historia por historia. El diagrama del `readme.md` lo generó Claude a partir del código.

### **2.2. Descripción de componentes principales:**
Ver el prompt 1 de la sección 1.

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**
Ver el prompt 1 de la sección 1.

### **2.4. Infraestructura y despliegue**

**Prompt 1:**
> sube este proyecto a github, la información es: […]

**Prompt 2:**
> el proyecto ya tiene base de datos, ya hemos dejado en donde todas las tarjetas, esta publicado y tenemos el dominio andando. analizalo y dime que se necesita para que salga a producción real.

**Prompt 3:**
> a ver, por el momento no me quiero meter con los cobros. solo quiero probar end to end de la aplicacion pero en produccion, sin tener que estar levantando el server local.

**Criterio humano:** la primera activación de cuentas reales en producción dejaba a quien se registraba sin poder crear su círculo, con textos que no correspondían. Lo detectó la revisión adversarial; se revirtió y se volvió a activar con los textos corregidos.

### **2.5. Seguridad**
Se trabajó con reglas permanentes en `CLAUDE.md`, por ejemplo: «No cambies `supabase/*.sql` ni las reglas RLS sin confirmación explícita» y «Datos de salud […]: no los escribas en logs, analítica ni URLs».

### **2.6. Tests**

**Prompt 1:**
> dale con la recomendacion, app abrio bien, corre la verificacion completa y has el commiy y el pr

**Criterio humano:** las pruebas manuales del autor encontraron fallos que las automáticas no veían, como el enlace de confirmación:
> […] me llego el correo a mi gmail personal (lo abri en otro navegador). El correo me mostro un boton para confirmar y un link. presione el boton y al ir me decia que el link ya no era valido […]

La solución fue verificar el enlace en el servidor con `token_hash`.

## 3. Modelo de Datos

**Prompt 1:** el prompt 1 de la sección 1 (diagrama Mermaid del modelo existente).

**Criterio humano:** los cambios de esquema se ejecutan a mano en Supabase, en archivos nuevos y con confirmación. Al cerrar una cuenta, el autor decidió anonimizar las anotaciones en vez de borrarlas.

## 4. Especificación de la API
Se generó al preparar esta entrega, a partir de las rutas y funciones SQL existentes.

## 5. Historias de Usuario

**Prompt 1:**
> quiero manejar este proyecto aprovechando todas las caracteristicas que me ofresca claude y github en cuanto al manejo de las historias de usuarios, epicas, etc. que posibilidades me ofrecen estas herramienta? […]

**Prompt 2:**
> usemos la maquinaria del flowsync pero para E-cuidadores. Quiero usar jira […]

**Criterio humano:** el autor revisó el backlog antes de subirlo y se fijó que los tickets solo se crean o editan con su confirmación, y que solo él los mueve a `Done`.

## 6. Tickets de Trabajo
Los tickets salen del backlog (`docs/backlog/`) y de Jira. Se trabajan con la skill `/priority-ticket`.

## 7. Pull Requests
Se completará en la entrega final.

## Ajustes humanos sobre el resultado de la IA

- Definición del problema, los usuarios y las exclusiones.
- Pruebas manuales con cuentas y correos reales, que llevaron a corregir el enlace de acceso.
- Decisiones de producto: sin tiempo real, acceso directo por invitación, anonimizar al cerrar cuenta y dejar los cobros para después.
- Configuración de los paneles (Supabase, Resend, Vercel, dominio) y manejo de las claves por el autor.
- Fusión de cada pull request y cierre de cada ticket.
