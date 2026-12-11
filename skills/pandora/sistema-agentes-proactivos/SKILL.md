---
name: sistema-agentes-proactivos
description: Use when designing proactive agent systems in Hermes.
version: 1.0.0
author: Pandora
license: MIT
metadata:
  hermes:
    tags: [agentes, proactividad, grill-me, goal, arquitectura]
---

# Sistema de agentes proactivos

Adapta el paquete `sistema-agentes-proactivos.zip` proporcionado por el usuario a Hermes. Construye sistemas documentales portables para procesos concretos: cerebro/instrucciones, conexiones y conocimiento; combina `grill-me` y un contrato de objetivo verificable. No afirmes que el paquete reproduce un video no consultado.

## When to Use

Úsala para diseñar o configurar un sistema de agentes proactivos, construir su estructura portable o adaptar el paquete original a Hermes.

## Dependencias y contexto

Carga `pandora/agent-operations/grill-me` y `autonomous-ai-agents/hermes-agent`. Revisa contexto y artefactos existentes autorizados antes de preguntar. Identifica el perfil activo y rutas reales; no modifiques otros perfiles. Para conectores o programación consulta skills y documentación aplicables y verifica capacidades locales. Distingue permitido, configurado y probado.

## 1. Entrevista: grill-me

Haz exactamente **una pregunta de alto valor por turno**, no un cuestionario por rondas. Refleja brevemente la implicación y, cuando aporte valor, una respuesta recomendada etiquetada; espera respuesta. Si ya existe un encargo definido, confirma solo decisiones materiales pendientes, no repitas lo conocido. Separa hechos con fuente, decisiones, hipótesis y pendientes. Acepta que el usuario deje algo pendiente; no fuerces preguntas irrelevantes.

Resuelve según dependencias: proceso, beneficiario y resultado; entradas y fuentes autorizadas; frecuencia o evento y zona horaria; salidas y criterios; plataforma y portabilidad deseada; almacenamiento y permisos; contexto estable y datos de cada ciclo; herramientas/conexiones y acceso comprobado; presupuesto; autonomía, aprobación y acciones prohibidas; excepciones, privacidad, duplicados, escalación, interrupción y recuperación. Diferencia diseñar una automatización de activarla. Para Bizbrain aplica el reparto de responsabilidades y reglas de proactividad de `hermes-agent` cuando correspondan.

Resume decisiones y pendientes y solicita confirmación antes de construir el sistema concreto. Si la tarea es solo crear esta skill, no inicies entrevistas ni crees un sistema de cliente automáticamente.

## 2. Contrato GOAL y compatibilidad con /goal

Formula un contrato: objetivo, alcance, exclusiones, ruta destino aprobada, entradas autorizadas, entregables, verificación observable, riesgos, límites, presupuesto, condiciones de parada, aprobación y pendientes. Si falta una decisión material, detente y pregunta; no inventes datos. No confundas el contrato de texto con un objetivo activo.

`/goal` es un comando de sesión, no de shell ni una herramienta que debas fingir haber ejecutado. Puede iniciar trabajo inmediatamente y reemplazar un objetivo existente. No lo actives durante la entrevista: una continuación automática no sustituye la respuesta humana. Tras confirmar el diseño, si el usuario solicita un objetivo activo, verifica soporte en la superficie y estado del objetivo existente; solicita confirmación antes de reemplazarlo. Si no puedes operar el comando de sesión, proporciona el bloque `/goal` listo para enviar y explica que aún no está activo. Si no se requiere objetivo activo, ejecuta el contrato con herramientas disponibles sin afirmar que activaste `/goal`.

Verifica comandos en la instalación presente: no inventes flags ni asumas que variantes de otra versión funcionan. Un objetivo activo no es un cron, un disparador ni garantía de éxito; comprueba resultados reales. No añadas gates de shell sin inspección y autorización explícita de comandos. Ante falta de aprobación, espera al usuario; la persistencia del objetivo no es permiso.

## 3. Construcción: inspeccionar → actuar → validar

Comprueba destino, colisiones y permisos antes de escribir; no sobrescribas contenido no relacionado. Con autorización para construir el sistema, crea esta estructura en el destino acordado; adapta nombres solo si se acordó y usa enlaces relativos reales:

```text
<proyecto>/
├── agent.md
├── manual/
│   ├── memoria.md
│   └── contexto/{01-negocio.md,02-marca-y-estilo.md,03-operacion-y-reglas.md}
├── proyecto/
│   ├── proyecto.md
│   └── <primera-iteracion>/
│       ├── datos-brutos/
│       └── resultados/materiales-finales/
└── habilidad/<proceso>/SKILL.md
```

Si el repositorio no conserva directorios vacíos, documenta cómo crearlos o usa marcadores inocuos aprobados. Usa `templates/guia-archivos.md` para contenido mínimo y marcadores pendientes. Usa hechos con origen, fecha o referencia cuando corresponda. Nunca incluyas credenciales o datos sensibles innecesarios. La memoria del proyecto solo registra decisiones/preferencias confirmadas, con acceso autorizado, minimización y retención acordada; no copies secretos ni datos de clientes entre proyectos. No deduzcas que la memoria portable reemplaza la memoria interna de Hermes.

`agent.md` es una especificación portable, **no** se carga automáticamente solo por existir. Indica que debe leerse al iniciar y verifica su lectura. Si se desea carga automática en Hermes, investiga los mecanismos vigentes de archivos de contexto (`AGENTS.md` u otros), ruta y alcance; implementa solo con autorización y sin afirmar que documentos ejecutan herramientas por sí mismos. `habilidad/<proceso>/SKILL.md` es un borrador portable, no necesariamente una skill instalada; regístrala mediante `skill_manage` solo si se pide o autoriza y tras verificar colisiones. No la declares probada antes de una primera iteración.

Para conexiones incluye checklist de permisos mínimos y prueba segura; nunca conectes cuentas, programes cron, actives triggers, envíes mensajes, publiques, gastes dinero o alteres producción sin autorización separada. Acceso a un directorio no es permiso para usar todos sus archivos o compartirlos. La proactividad requiere mecanismo de ejecución real y autorización: un prompt no vigila nada por sí mismo.

## 4. Verificación y entrega

Comprueba archivos, sintaxis de frontmatter, rutas y referencias internas, correspondencia con lo acordado, pendientes y controles de aprobación. Ejecuta una prueba inocua con datos sintéticos de principio a fin si se autorizó construir un sistema concreto y la prueba cabe en el alcance; verifica resultados reales y ausencia de efectos externos. De no poder hacerla, declara la limitación. Comprueba conexiones y programación por separado; no confundas archivos creados con agente autónomo operativo. La portabilidad depende de capacidades, permisos y pruebas en destino: nunca prometas 100% sin prueba.

Entrega ubicación y árbol, qué está configurado frente a pendiente, pruebas y resultados, y autorizaciones necesarias. No cierres como operativo si no se ha probado. Refina la habilidad de proceso después de una iteración real aprobada.
