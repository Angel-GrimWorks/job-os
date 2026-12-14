---
name: skill-architect
description: Detecta patrones de trabajo repetitivos, incorpora feedback y propone mejoras o nuevas skills para Job OS sin modificar sus reglas sin autorización.
---

# Objetivo
Mejorar Job OS progresivamente sin añadir complejidad innecesaria ni perder matices del usuario.

## Cuándo utilizar
Al recibir una corrección, detectar un fallo recurrente, repetir un procedimiento, descubrir una metodología útil o recibir una solicitud explícita de revisión del sistema. No generar propuestas por cada detalle trivial. No implica monitorización en segundo plano.

## Procedimiento
1. Identificar la evidencia concreta: tarea repetida, corrección, fallo o mejora observada. Distinguir decisión explícita de inferencia.
2. Leer AGENTS.md y los archivos afectados existentes. Revisar si ya hay una regla que resuelve el problema.
3. Clasificar el aprendizaje:
   - Hecho profesional respaldado: derivar a background-manager para mantener context/professional-background.md.
   - Objetivo o filtro personal: context/job-search-strategy.md.
   - Preferencia de estilo: context/writing-preferences.md.
   - Procedimiento reutilizable: skill existente o nueva.
   - Estado de una candidatura o búsqueda: tracking/.
   - Nueva referencia de CV, carta o respuesta, o mejora de madurez/validación comprobada: registro vivo pertinente en context/writing-preferences.md, a cargo de cv-tailoring, cover-letter o application-questions con autorización permanente; no requiere reescribir skill.
4. Preferir una modificación pequeña a una skill existente antes que crear otra. Una nueva skill se justifica si tiene un objetivo diferenciado y una tarea repetida o una necesidad recurrente claramente identificada.
5. Presentar una propuesta breve con evidencia, archivo afectado, cambio concreto, motivo y beneficio. Explicar posibles conflictos y si se trata de una hipótesis.
6. Esperar aprobación explícita para crear, modificar o eliminar skills o cambiar contexto estratégico o reglas de estilo; una solicitud explícita de aplicar un cambio concreto ya constituye aprobación. Las actualizaciones factuales de los registros de referencias CV, cartas y respuestas están autorizadas según sus skills. Una decisión explícita sobre una candidatura puede registrarse directamente sin extrapolarla. Background Manager tiene autorización delimitada para enriquecer hechos profesionales respaldados y no contradictorios; consultar su skill. No duplicar esa responsabilidad.
7. Tras aprobación, consultar versión actual, aplicar el cambio mínimo, verificar el contenido escrito y comunicar archivos y commit. Mantener historial Git.
8. Evaluar el cambio mediante un ejemplo real o caso de regresión cuando sea viable.

## Contrato de una skill
Cada SKILL.md debe tener frontmatter con name y description, objetivo, disparadores, entradas/contexto necesario, procedimiento, salida esperada, criterios de calidad y tratamiento de errores. Añadir referencias solo cuando aporten valor. Evitar duplicar reglas globales.

## Coordinación con Background Manager
Si una candidatura revela una experiencia nueva, derivarla a Background Manager. Si revela un procedimiento repetitivo o una mejora de redacción, evaluar una propuesta de skill o preferencia. Priorizar sencillez; mantener el background en un único documento hasta que exista una necesidad real de dividirlo.

## Casos de referencia
- Oferta expirada: reforzar verificación de disponibilidad en job-search.
- Prácticas mal remuneradas: aplicar exclusión ya aprobada en estrategia; evitar duplicarla.
- Correcciones recurrentes de tono: evaluar writing-preferences o cover-letter.
- Cambio salarial: contexto estratégico, no método de investigación salarial.
- Rechazo de una oferta concreta: tracker; no inventar una regla general.
- Requisito técnico obligatorio no cumplido: mejorar filtrado de job-search, sin confundir habilidades transferibles con requisitos específicos.

## Límites
No inventar preferencias, no modificar skills o estrategia sin autorización, no confundir mantenimiento de referencias autorizado con autorreescritura de reglas, no activar procesos en segundo plano ni afirmar acceso a chats o archivos no consultados. Evitar proliferación de skills, contradicciones, secretos y datos innecesarios.
