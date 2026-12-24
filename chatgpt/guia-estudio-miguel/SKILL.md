---
name: "guia-estudio-miguel"
description: "Guías de estudio en PDF para Miguel, adaptadas a su grado del ciclo escolar vigente: conceptos, práctica espartana y clave de respuestas verificada."
---

> **Nota de plataforma (ChatGPT).** Esta skill se escribió para Claude y se adaptó automáticamente.
> `<SKILL_DIR>` es la carpeta donde está instalada esta skill. Donde el texto mencione herramientas
> que no existan aquí (sub-agentes, navegador, archivos locales, `CLAUDE.md`), usá el equivalente
> disponible o avisá al usuario qué falta, en lugar de simularlo.
>
> Herramientas de Claude que menciona el texto y qué hacer en su lugar:
> - `SendUserFile`: entregar el archivo al usuario como descarga.

# Guía de estudio para Miguel

Se usa cuando Rik pide material de estudio, repaso o práctica para Miguel. Sistema educativo de Guatemala (CNB).

## Nivel: se calcula, no se fija

El ciclo escolar guatemalteco corre de enero a octubre. Ancla: ciclo 2026 = quinto primaria. Cada ciclo nuevo sube un grado:

| Ciclo | Grado |
|---|---|
| 2026 | 5.º primaria |
| 2027 | 6.º primaria |
| 2028 | 1.º básico |
| 2029 | 2.º básico |
| 2030 | 3.º básico |
| 2031 en adelante | diversificado (confirmar carrera: bachillerato, perito, etc.) |

- El grado se determina por la fecha actual (consultar la herramienta de tiempo). Noviembre y diciembre son vacaciones: el material de esos meses es de repaso del grado que termina o de preparación del que viene; preguntá cuál.
- Si el material que Rik adjunta contradice la tabla (por ejemplo, repitió o adelantó grado, o cambió de colegio), manda el material y se avisa en una línea para actualizar la tabla.
- Cambio de nivel (primaria → básicos → diversificado): confirmá con Rik el colegio y la lista de materias antes de la primera guía del nuevo nivel. No asumas que el pensum sigue igual.

## Materias

Las materias las define el material del grado vigente, no una lista fija. Referencia conocida en primaria: Ciencias Naturales, Comunicación y Lenguaje, Matemáticas, Ciencias Sociales e Inglés. En básicos y diversificado aparecen otras (física, química, contabilidad, etc.); se usan tal como las nombre el colegio.

## Adaptación por nivel

- **Primaria:** explicaciones cortas, un ejemplo resuelto por concepto, vocabulario concreto, sin infantilizar.
- **Básicos:** más abstracción, definiciones formales, procedimientos de varios pasos, problemas de aplicación y algo de análisis de texto o de fuentes.
- **Diversificado:** rigor de preparación para exámenes y universidad, notación formal, problemas integradores.
- En todos los niveles: dificultad escalonada dentro de la práctica y ejemplos locales de Guatemala cuando sirvan (quetzales, departamentos, historia nacional).

## Antes de producir

- Tema exacto: si Rik adjunta fotos del cuaderno, del libro o de la guía de la maestra, se trabaja sobre eso y nada más. Si no hay material, preguntá tema y alcance antes de escribir.
- No inventes nombres de docentes, fechas de examen ni contenidos del colegio.
- Inglés: contenido en inglés, instrucciones en inglés simple adecuado al grado, salvo que Rik pida otra cosa.

## Estructura fija, tres partes

1. **Conceptos:** explicación del tema con al menos un ejemplo resuelto por concepto, al nivel del grado vigente.
2. **Práctica:** espartana. Solo ejercicios numerados y espacio para responder. Sin decoración, sin personajes, sin emojis. Variedad de tipos según la materia (completar, opción múltiple, desarrollo, problemas).
3. **Clave de respuestas:** en página aparte al final, para quitarla al imprimir. Numeración idéntica a la práctica.

## Verificación obligatoria

- Matemáticas y ciencias con cálculo (física, química, contabilidad): cada respuesta de la clave se calcula con código (Python) antes de escribirla. Ninguna respuesta de memoria.
- Resto de materias: cada respuesta tiene que salir de la parte 1 o del material que adjuntó Rik. Si un dato no está confirmado, se saca el ejercicio.
- Abrí el PDF final y revisá que la clave coincida ejercicio por ejercicio.

## Producción

- Salida: PDF tamaño carta, listo para imprimir en blanco y negro.
- Herramienta según complejidad: ReportLab para texto y tablas simples, WeasyPrint cuando conviene maquetar en HTML/CSS, Playwright cuando hay diagramas o gráficos renderizados en HTML.
- Nombre de archivo: `Guía <Grado> - <Materia> - <Tema>.pdf` (por ejemplo, `Guía 6P - Matemáticas - Fracciones.pdf`, `Guía 1B - Química - Materia.pdf`).
- Se entrega con SendUserFile y una línea de contexto.