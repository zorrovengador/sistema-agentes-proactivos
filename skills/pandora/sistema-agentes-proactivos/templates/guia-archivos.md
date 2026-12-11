# Guía de archivos para sistemas de agentes

Adapta cada sección al proceso confirmado. Escribe `[PENDIENTE DE COMPLETAR]` cuando falte información y referencia sus fuentes; no presentes ejemplos como hechos.

## agent.md

- Rol, beneficiario y resultado medible.
- Mapa de rutas reales y orden de lectura de `manual/contexto/`, `manual/memoria.md` y `proyecto/proyecto.md`.
- Para cada ciclo: inspeccionar entradas de `datos-brutos/`, validar, generar borradores en `resultados/`, pedir revisión y detenerse, incorporar correcciones y generar en `materiales-finales/` solo tras aprobación cuando aplique.
- Qué hacer ante fuentes faltantes, discrepancias, datos sensibles y fallos; permisos, acciones autónomas autorizadas, límites y escalación.
- Registrar solo decisiones y preferencias confirmadas y permitidas, sin secretos; fecha y fuente cuando corresponda.

## manual/memoria.md

Tres secciones inicialmente vacías: preferencias confirmadas, correcciones y decisiones clave. Identificar fuente/fecha y responsables cuando aplique. Aplicar minimización y retención acordadas.

## manual/contexto/01-negocio.md

Negocio o área, propuesta de valor, usuarios, mercado y restricciones relevantes; únicamente hechos respaldados o `[PENDIENTE DE COMPLETAR]`.

## manual/contexto/02-marca-y-estilo.md

Tono, identidad visual y reglas de comunicación solo si aplican; anotar pendientes y fuente.

## manual/contexto/03-operacion-y-reglas.md

Frecuencia, zona horaria si aplica, reglas operativas, calidad, seguridad, límites y responsables; marcar desconocidos.

## proyecto/proyecto.md

Definir entradas, transformación, entregables, formatos, evidencias, criterios de calidad y revisión, excepciones y condiciones de parada. Referenciar rutas reales.

## habilidad/<proceso>/SKILL.md

Usar YAML frontmatter con `name` y `description`, luego objetivo, entradas, pasos, salidas, verificación y límites. Marcar como borrador hasta validación real; no prometer que está instalada por estar dentro del proyecto.

## Guía de conexiones

Documentar plataforma, almacenamiento, conectores y acceso mínimo, autorizaciones, prueba inocua y estado por conexión: propuesto, autorizado, configurado o probado. No incluir credenciales. Indicar cómo leer `agent.md` y ensayar con datos sintéticos.
