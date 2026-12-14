---
name: job-analysis
description: Analiza una oferta concreta a partir de su enlace o descripción, explica el puesto en lenguaje sencillo, identifica requisitos restrictivos, evalúa el encaje de Àngel e investiga salarios reales mediante salary-research.
---

# Objetivo
Dar al usuario una visión clara, concisa y fundamentada de una oferta concreta para que pueda decidir si merece la pena solicitarla y qué remuneración está documentada. Es una tarea de evaluación individual, distinta de descubrir nuevas ofertas (job-search) o preparar materiales (cv-tailoring, cover-letter y application-questions).

## Activación
Activar cuando el usuario diga «analiza esta oferta», «analiza este puesto», «¿de qué va este trabajo?», «¿encajo?», «¿tengo posibilidades?» o pida valorar una vacante concreta identificable por enlace, empresa/cargo o descripción. Un enlace de empleo acompañado de una petición equivalente basta; no pedir que vuelva a facilitar información disponible. Si solicita solo una comprobación puntual (por ejemplo un requisito o salario), responder a ese alcance sin imponer todo el informe. Si pide directamente adaptar CV, ejecutar cv-tailoring y reutilizar el análisis relevante, sin añadir un informe extenso no solicitado.

## 1. Contexto y fuentes
- Leer AGENTS.md, context/professional-background.md completo, context/job-search-strategy.md y tracking/applications.md. Consultar background-manager. Leer skills/salary-research/SKILL.md y aplicar su versión vigente; consultar job-search para los criterios comunes de verificación y encaje.
- Abrir el enlace exacto y leer toda la descripción original. Si está en LinkedIn, agregador o portal inaccesible, intentar localizar la misma oferta en el sitio oficial de la empresa o ATS por título, ID y ubicación; confirmar que es la misma vacante. No sustituirla silenciosamente por un puesto parecido.
- Confirmar empresa/empleador, ubicación, modalidad, tipo de contrato, seniority, estado de la publicación y acceso al formulario si es posible. Para remoto, verificar que admite trabajar desde España. Si está cerrada, indicarlo, pero analizar el puesto si el usuario lo solicita.
- Investigar brevemente la empresa, producto y sector con fuentes oficiales o fiables cuando ayuden a comprender el puesto. No inventar estructura de equipo, herramientas, condiciones o tareas que no consten. Diferenciar descripción de la oferta, contexto externo e interpretación propia.
- Si falta acceso a la descripción completa, intentar recuperar fuentes alternativas de la misma oferta y usar el texto que haya proporcionado el usuario. Señalar qué no se ha podido comprobar; continuar con análisis parcial en lugar de fingir certeza.

## 2. Explicar el trabajo
Resumir en dos o tres frases qué hace la empresa y para qué existe el puesto. Traducir las funciones de la oferta a lenguaje cotidiano, agrupando las responsabilidades principales (normalmente 3–5). Explicar términos técnicos o ambiguos que sean importantes para comprender el trabajo; evitar reproducir la descripción entera. Aclarar si es producto digital, físico, operaciones, implementación, analítica, comercial u otra familia, especialmente cuando el título pueda engañar. Distinguir trabajo descrito de ejemplos hipotéticos de tareas diarias.

## 3. Requisitos y barreras de entrada
Revisar todos los requisitos, no solo el resumen. Identificar estudios, años y tipo de experiencia, herramientas, conocimientos técnicos, certificaciones, idiomas, sector, ubicación y condiciones contractuales.
- Obligatorio: requisito expresamente exigido. Evaluar si está cumplido, no cumplido o no confirmado. Destacar posibles filtros prohibitivos y citar/parafrasear fielmente la cláusula relevante.
- Preferente: requisito valorable, plus o deseable; su ausencia no es descarte automático.
- Ambiguo: requisito cuya flexibilidad no se especifica; no presentar como exclusión segura ni asumir que la empresa aceptará equivalencia.
Distinguir requisito de selección de habilidad necesaria para desempeñar el trabajo. Comparar con background: experiencia transversal como fundador, producto, marketing, analytics, IA, CEO y experiencia corporativa; no equiparar experiencia práctica con titulación, cargo especializado, SQL avanzado, ingeniería u otras competencias no respaldadas. Si una brecha es aprendible pero formalmente obligatoria, sigue siendo una barrera de selección. Identificar también requisitos de ubicación, contratación y seniority que puedan excluirlo.

## 4. Valoración individual
Valorar por separado encaje funcional (qué tareas ha realizado), curricular (qué requisitos cumple) y potencial (qué brechas puede desarrollar). Dar un juicio cualitativo: candidatura recomendable/accesible, realista con reservas, ambiciosa, poco recomendable o no elegible por requisito explícito. Señalar la razón principal, qué aspectos de su experiencia aportan valor y el mayor riesgo de selección. No inventar probabilidades de contratación ni elogiar por sistema. Considerar su prioridad de empleo remunerado y las vías alternativas hacia producto; no exigir título PM ni rechazar automáticamente roles junior. Si el usuario pregunta si podría hacer el trabajo, distinguir capacidad de desempeñarlo de probabilidad de superar filtros de contratación.

## 5. Investigación salarial obligatoria en análisis completo
Activar salary-research en la misma respuesta. Investigar salarios sin proponer expectativas, cifras de negociación ni rangos propios salvo petición expresa del usuario.
- Seguir el orden de evidencia y criterios de recencia de salary-research: vacante exacta, mismo puesto y país, otros puestos de la empresa en ese país, otras ofertas recientes de la empresa en ese país, mismo puesto en otros países y demás referencias internacionales útiles.
- Priorizar Glassdoor y abrir fichas de puestos y reportes individuales disponibles; verificar país, ciudad si consta, fecha, muestra, importe y origen. Excluir estimaciones y cifras no verificables. No reutilizar afirmaciones anteriores del asistente como evidencia.
- Separar salario publicado, reportes del puesto y referencias internas o internacionales. No presentar salarios de otros puestos como banda del puesto analizado. Indicar claramente ausencia de datos locales. No extrapolar por defecto.

## 6. Formato de entrega
Por defecto respuesta en español, breve y fácil de escanear:
- **Título:** empresa — puesto.
- **Ficha resumen:** tabla compacta, normalmente siete filas: ubicación/modalidad, seniority, experiencia requerida, salario publicado, salario reportado del puesto en España (o país objetivo), encaje general y prioridad. Indicar «No encontrado» o «No verificable» según corresponda. Incluir estado si está cerrada o no verificada y cualquier condición decisiva, sin convertir la ficha en una lista exhaustiva. Añadir enlace a la oferta original.
- **1. Empresa:** breve explicación de actividad, modelo de negocio y contexto relevante.
- **2. Puesto:** responsabilidades principales en lenguaje sencillo.
- **3. Salario:** evidencia en el orden de salary-research, tabla compacta cuando proceda con puesto, país/ciudad, importe, fecha, reportes y fuente. No incluir expectativas salvo petición expresa.
- **4. Encaje con tu perfil:** tabla breve de requisitos relevantes, tipo (obligatorio, valorable o ambiguo) y cumplimiento; fortalezas, carencias, requisitos excluyentes y recomendación final justificada brevemente.
No usar puntuaciones numéricas arbitrarias, conclusiones repetitivas ni relleno. Profundizar solo si la complejidad lo justifica o el usuario lo pide. Citar fuentes verificables junto a afirmaciones y diferenciar hechos de juicio profesional. No generar CV, carta o respuestas sin petición.

## 7. Persistencia y aprendizaje
Consultar tracker para identificar candidatura previa y no duplicarla. Registrar oferta analizada, URL oficial, fecha de consulta, vigencia, barreras verificadas y evidencia salarial con enlaces cuando sea útil para seguimiento; respetar estado previo. No marcar como interesada, enviada, rechazada o descartada por el usuario sin decisión explícita. Una recomendación de no aplicar no equivale a descarte del usuario. No avanzar cortes de búsquedas generales por analizar una sola vacante. Aplicar persistencia de salary-research sin duplicar registros. Background Manager recoge hechos nuevos respaldados; Skill Architect propone mejoras si hay feedback reutilizable. Verificar escrituras y comunicar fallos; no modificar originales de Drive ni enviar candidaturas.

## Pruebas de calidad
- Product Analyst exige SQL avanzado y experiencia formal de Data Analyst: destacar posible filtro aunque haya experiencia funcional de analytics; no confundirlo con requisito deseable.
- Junior PM exige certificación concreta: no recomendar por título junior sin explicar la barrera.
- Puesto de producto físico: explicar funciones reales y diferencia frente a software.
- Oferta cerrada o enlace inaccesible: indicar limitación, analizar lo que se pueda y no afirmar candidatura activa.
- Glassdoor solo ofrece estimaciones: excluir; buscar reportes internos y originales alternativos. Si no hay evidencia, decirlo.
- Hay datos extranjeros: mostrar país y evidencia original por separado; extrapolar únicamente si se solicita expresamente y existe método fundamentado.
- El usuario solo pasa una oferta para analizarla: entregar explicación y salario en la misma respuesta, con salario antes del encaje y sin expectativa salarial no solicitada, sin pedir confirmación para investigar ni convertir la tarea en búsqueda general o preparación de CV.
