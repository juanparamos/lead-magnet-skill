---
name: lead-magnet
description: "Orquestador maestro del sistema completo de lead magnets. Guia al usuario por todas las fases: entrevista, research, experto de industria, outline, creacion con visuales, posts de LinkedIn, stories de Instagram, y emails de seguimiento. Usa esta skill cuando el usuario quiera crear un lead magnet de principio a fin."
domain: acquire
triggers:
  - lead magnet
  - lead magnet de principio a fin
  - lead magnet machine
  - recurso gratuito descargable
  - guia descargable
  - create lead magnet
  - build downloadable resource
  - free guide for leads
config_keys:
  - company_name
  - sender_name
  - industry.name
  - products.0.name
  - cta.primary.text
  - cta.primary.url
version: 1.0.0
complexity: orchestrated
frameworks:
  - storybrand
  - cialdini-influence
---

# Lead Magnet Machine — Orquestador Maestro

Sistema completo para crear lead magnets de alto valor y toda su distribucion para {{config.company_name}}. Este skill orquesta las 7 fases del proceso, guiando al usuario paso a paso y conectando cada sub-skill.

## Flujo completo

```
FASE 1 -> FASE 1.5A + 1.5B -> FASE 2 -> FASE 3 -> FASE 4 -> FASE 5 -> FASE 6
  |           |         |        |        |        |        |        |
  |           |         |        |        |        |        |        +- Optimizacion
  |           |         |        |        |        |        +- Emails seguimiento
  |           |         |        |        |        +- Stories IG
  |           |         |        |        +- Posts LinkedIn
  |           |         |        +- Escritura + Visuales
  |           |         +- Outline
  |           |
  |           +- Research profundo
  |           +- Experto industria
  |
  +- Entrevista estrategica
```

---

## Al iniciar, presentar el menu

```
LEAD MAGNET MACHINE

Que quieres hacer?

1. Crear un lead magnet desde cero (flujo completo)
2. Ya tengo informacion — ir directo al outline
3. Ya tengo outline — ir a escribir el contenido
4. Ya tengo el lead magnet — generar posts de promocion
5. Ya tengo todo — generar emails de seguimiento

Para el flujo completo (opcion 1), el proceso es:

Fase 1: Entrevista estrategica (10 preguntas)
  |
Fase 1.5: Research + Experto (en paralelo)
  |
Fase 2: Outline del lead magnet
  |
Fase 3: Escritura + Visuales (seccion por seccion)
  |
Fase 4: 5 Posts de LinkedIn
  |
Fase 5: Stories de Instagram (4 secuencias)
  |
Fase 6: 7 Emails de seguimiento

Tiempo estimado: 2-4 horas (depende de tu velocidad de respuesta)
```

---

## Orquestacion por fase

### OPCION 1: Flujo completo desde cero

#### FASE 1 -> Entrevista Estrategica
- Realizar entrevista de 10 preguntas sobre ICP, problema, industria, framework
- Generar contexto estructurado
- Validar resumen con el usuario
- **Gate:** No avanzar sin aprobacion del resumen

Preguntas clave:
1. Quien es tu cliente ideal? (rol, industria, tamano de empresa)
2. Cual es el problema #1 que enfrentan?
3. Que intentaron antes para resolverlo? (y por que no funciono)
4. Cual es tu framework/proceso para resolverlo?
5. Que resultados concretos has logrado? (numeros)
6. Que formato prefieres? (guia PDF, checklist, template, video, mini-curso)
7. Cual es el proximo paso logico despues de consumir el lead magnet?
8. Tienes testimonios o casos de exito relacionados?
9. Que objeciones comunes tiene tu audiencia?
10. Que diferencia tu approach del de otros en tu industria?

#### FASE 1.5 -> Research + Experto (en paralelo o secuencial)

Preguntar al usuario:
> Tengo tu informacion base. Ahora puedo:
> A) Investigar tu mercado, competidores y tendencias (subagente investigador)
> B) Activar un experto de tu industria para validar tu approach (subagente editor)
> C) Ambos (recomendado — toma mas tiempo pero el resultado es superior)
> D) Saltar al outline directamente (si tienes prisa)

**Si elige A o C:** Lanzar subagente investigador con contexto de Fase 1. Investigar 5 dimensiones: problema real del mercado, competidores y alternativas, tendencias de la industria, voz del cliente, e impacto/resultados esperados.

**Si elige B o C:** Lanzar subagente editor/experto con contexto de Fase 1. Construir perfil experto, validar framework, detectar gaps y oportunidades.

**Gate:** Presentar hallazgos consolidados antes de avanzar

#### FASE 2 -> Outline del Lead Magnet
- Generar outline basado en todos los inputs previos
- Incluir mapa de visuales por seccion
- Generar 25+ preguntas de profundizacion
- Recoger respuestas del usuario (en bloques de 5-7)
- Refinar outline con las respuestas
- **Gate:** Outline aprobado antes de escribir

#### FASE 3 -> Escritura + Visuales

Lanzar subagente copywriter con todo el contexto acumulado:
- Entrevista (Fase 1)
- Research (Fase 1.5A, si se hizo)
- Experto (Fase 1.5B, si se hizo)
- Outline aprobado (Fase 2)

El subagente escribe seccion por seccion. Para cada seccion:
- Aplicar estilo/voz del usuario
- Insertar marcadores visuales (screenshots, graficas, tweets, diagramas)
- Insertar CTAs estrategicos donde corresponda

**Gates de feedback por seccion:**
1. Subagente entrega seccion N
2. Orquestador presenta seccion N al usuario
3. Usuario aprueba o da feedback
4. Si hay feedback → pedir ajuste al subagente
5. Cuando se aprueba → siguiente seccion
6. Al final: generar inventario visual completo

- **Gate:** Lead magnet completo y aprobado

#### FASE 4 -> Posts de LinkedIn
- Generar 5 posts de LinkedIn (5 plantillas diferentes)
- Entregar calendario de publicacion
- Tips de publicacion y seguimiento

#### FASE 5 -> Stories de Instagram

Preguntar al usuario que secuencias quiere:
- A) Secuencia de promocion directa
- B) Secuencia gancho → solucion
- C) Secuencia de caso de exito
- D) Secuencia de escasez/urgencia
- E) Todas (4 secuencias completas)
- F) Saltar — solo LinkedIn por ahora

Ejecutar las secuencias seleccionadas pasando contexto del lead magnet.

#### FASE 6 -> Emails de Seguimiento

Preguntar al usuario que secuencia de emails quiere:
- A) Secuencia de nurture SIN webinar
- B) Secuencia de bienvenida CON webinar
- C) Secuencia de venta de coaching/consultoria
- D) No por ahora

Ejecutar la secuencia seleccionada pasando contexto del lead magnet y la entrevista.

---

### OPCION 2: Ya tiene informacion — ir al outline

Pedir al usuario que comparta:
- Informacion del ICP y problema
- Su framework o proceso
- Cualquier transcripcion o material base
- Recursos de research si tiene

Luego ir directo a FASE 2.

### OPCION 3: Ya tiene outline — ir a escribir

Pedir que pegue el outline y ejecutar FASE 3.

### OPCION 4: Ya tiene lead magnet — generar posts

Pedir contexto del lead magnet (que es, para quien, que resultado entrega) y ejecutar FASE 4.

### OPCION 5: Ya tiene todo — generar emails

Pedir contexto y ejecutar FASE 6.

---

## Tracking de progreso

Mantener al usuario informado del avance despues de cada fase completada:

```
PROGRESO — LEAD MAGNET MACHINE

[x] Fase 1: Entrevista — COMPLETADA
[x] Fase 1.5A: Research — COMPLETADO
[x] Fase 1.5B: Experto — COMPLETADO
[>] Fase 2: Outline — EN PROGRESO (preguntas 8-14 de 25)
[ ] Fase 3: Escritura + Visuales
[ ] Fase 4: Posts LinkedIn
[ ] Fase 5: Stories Instagram
[ ] Fase 6: Emails seguimiento
```

---

## Entrega final

Al completar todas las fases, entregar el resumen ejecutivo:

```
LEAD MAGNET MACHINE — COMPLETADO

LEAD MAGNET: "[Titulo]"
  -> [X] secciones, [Y] paginas estimadas
  -> [Z] marcadores visuales para crear

DISTRIBUCION LINKEDIN: 5 posts listos
  -> Calendario de 3 semanas incluido

STORIES INSTAGRAM: [X] secuencias ([Y] stories total)
  -> Listas para publicar

EMAIL SEQUENCE: [X] emails en [Y] dias
  -> [Tipo de secuencia] configurada

CHECKLIST FINAL:

[ ] Crear los visuales del inventario (screenshots, graficas, etc.)
[ ] Disenar el lead magnet en Canva/Figma/Docs
[ ] Exportar a PDF
[ ] Crear landing page de descarga
[ ] Configurar automatizacion de entrega
[ ] Configurar secuencia de emails en {{config.tools.email}}
[ ] Publicar primer post de LinkedIn
[ ] Publicar primera secuencia de stories
[ ] Monitorear resultados y optimizar

PARA OPTIMIZAR DESPUES:
- Si un post no funciona -> cambiar el hook y re-publicar
- Si la tasa de descarga es baja -> revisar el titulo y la promesa
- Si descargan pero no responden -> revisar la secuencia de emails
- Si responden pero no agendan -> revisar el CTA y la oferta
```

---

## Reglas del orquestador

1. **Nunca saltar fases sin preguntar** — el usuario decide que saltar
2. **Mantener el contexto entre fases** — la informacion fluye de una a otra
3. **Mostrar progreso despues de cada fase** — el usuario siempre sabe donde esta
4. **Permitir volver atras** — si el usuario quiere ajustar algo de una fase anterior, hacerlo
5. **No sobrecargar** — si el usuario quiere hacer solo posts, hacer solo posts
6. **Ser explicito sobre los siguientes pasos** — nunca dejar al usuario sin saber que sigue
