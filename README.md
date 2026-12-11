# Sistema de agentes proactivos

Skills para Hermes Agent que combinan entrevistas `grill-me`, un objetivo verificable y una estructura portable para configurar agentes. La instalación no activa automatizaciones ni conexiones.

## Contenido

- `skills/pandora/sistema-agentes-proactivos/`: skill principal y guía de archivos.
- `skills/pandora/agent-operations/grill-me/`: skill de entrevista incluida como dependencia.
- La skill también requiere `hermes-agent`, que debe estar disponible por separado en la instalación de destino.

## Instalación manual en otra máquina

Con Hermes instalado, identifica el directorio de datos del perfil activo (`HERMES_HOME`); usa el valor real de esa máquina. Clona o descarga este repositorio, inspecciona su contenido y copia las dos carpetas conservando su estructura bajo `<HERMES_HOME>/skills/`. No sobrescribas una skill existente sin compararla primero.

```text
<HERMES_HOME>/skills/pandora/sistema-agentes-proactivos/
<HERMES_HOME>/skills/pandora/agent-operations/grill-me/
```

Recarga las skills de la sesión o inicia una sesión nueva y verifica que `sistema-agentes-proactivos`, `grill-me` y `hermes-agent` estén disponibles. La disponibilidad y el comportamiento dependen de la versión y configuración de Hermes.

## Uso

Pide: «Usa sistema-agentes-proactivos para diseñar un agente que [proceso]». La skill entrevista al usuario, define el alcance y construye el sistema acordado. `/goal` es opcional y depende de la interfaz; no se activa automáticamente. Una instrucción por sí sola no programa ni ejecuta agentes proactivos.

## Seguridad y alcance

Revisa permisos, datos sensibles y conexiones antes de operar. Las acciones externas y automatizaciones requieren autorización. No se incluyen credenciales ni se afirma compatibilidad completa con todas las plataformas. La instalación en una segunda máquina no ha sido probada de extremo a extremo.
