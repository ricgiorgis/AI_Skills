---
name: "efemerides"
description: "Efemérides del día de Rik: santos católicos, observancias internacionales, national days, tema budista e historia de Guatemala, en bullets y sin links."
---

> **Nota de plataforma (ChatGPT).** Esta skill se escribió para Claude y se adaptó automáticamente.
> `<SKILL_DIR>` es la carpeta donde está instalada esta skill. Donde el texto mencione herramientas
> que no existan aquí (sub-agentes, navegador, archivos locales, `CLAUDE.md`), usá el equivalente
> disponible o avisá al usuario qué falta, en lugar de simularlo.
>
> Herramientas de Claude que menciona el texto y qué hacer en su lugar:
> - `SendUserMessage`: enviarle un mensaje al usuario.

# Efemérides del día

Se usa cuando Rik pide las efemérides de hoy o de una fecha concreta. Si no da fecha, es la fecha actual en America/Guatemala (UTC-6). Consultá la hora con la herramienta de tiempo; no la supongas.

## Formato (fijo, no se cambia)

- Todo en bullets. Nada de párrafos largos: Rik no los lee.
- Sin links, sin fuentes, sin "Sources:" al final.
- Sin introducción ni cierre de cortesía. Una línea de encabezado con la fecha ("Viernes 25 de septiembre de 2026") y luego las secciones.
- Cada bullet cabe en una o dos líneas.
- Tratalo de Rik si hay que dirigirse a él.

## Secciones, en este orden

1. **Santoral católico**: el santo o santa principal del día según el calendario romano general, más uno o dos relevantes si los hay. Una línea de quién fue.
2. **Observancias internacionales**: días de la ONU, UNESCO, OMS y similares que caen hoy.
3. **National days**: los curiosos o populares del día (estilo daysoftheyear.com, National Today). Entre 3 y 6, priorizando los que tengan gracia.
4. **Budismo**: una festividad budista si coincide (Vesak, Uposatha de luna llena o nueva, Bodhi Day, Obon, etc.). Si no hay ninguna, un concepto o enseñanza breve relacionado con algo del día. Rotulá cuál de las dos es.
5. **Historia de Guatemala**: uno a tres hechos que ocurrieron en esta fecha en Guatemala. Año y hecho en una línea.
6. **En el mundo**: dos a cuatro hechos históricos mundiales de esta fecha. Si alguno toca mitología, videojuegos, anime, wrestling o historia antigua, preferilo.

## Verificación

- Buscá en la web antes de afirmar observancias, national days y hechos de Guatemala: cambian y la memoria falla con fechas.
- Si un dato no se puede confirmar, se omite. Nunca rellenes una sección con algo inventado. Si una sección queda vacía, poné "Nada confirmado para hoy."
- Fechas móviles (santos que dependen de Pascua, fases lunares budistas): calculalas o verificalas para el año en curso.

## Tareas programadas

Si Rik pide que llegue todos los días, se crea como tarea programada con esta skill en el prompt, en español, horario de Guatemala, y el resultado se envía con SendUserMessage porque nadie está mirando en vivo.