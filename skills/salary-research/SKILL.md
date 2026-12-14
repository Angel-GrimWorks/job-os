---
name: salary-research
description: Investiga remuneraciones reales de ofertas y empresas, priorizando bandas publicadas y salarios reportados en Glassdoor; excluye estimaciones y distingue evidencia directa de referencias comparables.
---

# Objetivo
Averiguar qué remuneración ofrece una vacante o qué salarios han sido reportados en la empresa y ubicación relevantes. Proporcionar evidencia útil para decidir si solicitarla sin recomendar expectativas salariales salvo petición expresa. Si no existen datos suficientemente respaldados, decirlo. No inventar una banda para completar la respuesta.

## Activación y entradas
Cuando el usuario pregunta por salarios, prepara una candidatura o cuando job-search o job-analysis necesitan comprobar remuneración. Leer AGENTS.md, context/job-search-strategy.md y la oferta original; consultar tracking/applications.md si ya existe un registro. Usar el background únicamente para comparar nivel y funciones, no para calcular un salario supuesto. Extraer empresa real, cargo, seniority, ubicación, modalidad, empleador legal si se conoce, contrato y moneda. Si es headhunting y el cliente no se identifica, no atribuir salarios de la agencia al empleador desconocido.

## 1. Jerarquía de evidencia
Investigar y presentar en este orden, priorizando Barcelona dentro de España cuando sea pertinente:
A. Remuneración publicada por empresa o recruiter autorizado para la vacante exacta; verificar a qué ubicación aplica.
B. Salarios efectivamente reportados del mismo puesto, empresa y país objetivo; priorizar Glassdoor y misma ciudad/nivel.
C. Salarios reportados de otros puestos de la misma empresa y país, priorizando niveles comparables, también superiores e inferiores.
D. Salarios publicados en otras ofertas recientes de la misma empresa y país.
E. Salarios publicados o reportados del mismo puesto en la misma empresa en otros países.
F. Otras referencias salariales internas internacionales si aportan valor.
Si no hay evidencia válida, indicar no encontrado o no verificable. No sustituir datos de empresa por referencias genéricas de mercado salvo petición expresa. Investigar activamente A–D para una oferta concreta; ampliar a E–F cuando aporten contexto. Para tandas, ajustar profundidad sin excluir ofertas por falta de salario.

## 1b. Recencia
Priorizar reportes individuales y ofertas de los últimos 12 meses respecto a la fecha de consulta. Si son insuficientes, ampliar progresivamente a 24 y hasta 36 meses, identificando datos antiguos. Excluir datos más antiguos por defecto; solo incluirlos si el usuario los solicita o existe una razón excepcional explícita, separados del resto. Usar fecha del reporte individual o publicación original, no fecha de actualización de la página ni indexación. Si falta fecha, indicar «fecha no verificable», no tratar como reciente y no usar como referencia principal. No ocultar la falta de datos recientes con cifras antiguas.

## 2. Búsqueda
1. Abrir la oferta original, la página de empleo y los anuncios oficiales equivalentes. Buscar salary, compensation, pay range, remuneration, salario, sueldo, banda salarial, gross annual/monthly, base, OTE, equity. Comprobar si otra publicación de la misma vacante incluye la banda.
2. Buscar Glassdoor por nombre exacto de empresa y variantes, cargo, ubicación, país y títulos equivalentes. Ejemplos adaptables:
   - site:glassdoor.com/Salary "[empresa]" "[cargo]" "[ciudad]"
   - site:glassdoor.es/Sueldo "[empresa]" "[cargo]" Barcelona
   - "[empresa]" salaries "[ciudad]" Glassdoor
   - "[empresa]" "[cargo]" salary Spain
   - "[empresa]" "[cargo]" salario Barcelona
   - "[empresa]" "[cargo]" compensation site:jobs.ashbyhq.com
3. Buscar también la página de salarios de la empresa por ubicación y puestos relacionados, incluidos niveles inferiores y superiores, incluso cuando haya datos exactos; probar nombres legales/marca, sin mezclar subsidiarias o mercados sin comprobar identidad.
4. Buscar otras ofertas recientes de la misma empresa en el país objetivo con remuneración explícita, comprobando fecha original y fuente. Complementar con Levels.fyi, Indeed, portales especializados de transparencia y publicaciones de recruiters si contienen reportes reales identificables o bandas publicadas. Una encuesta o estadística oficial puede servir de contexto separado si se solicita; no convertirla en dato de empresa. No usar JobLeads ni agregadores de estimaciones para sustituir evidencia original.
5. Abrir las fuentes originales, confirmar cifra, metodología, ubicación, periodo, tipo de remuneración, número de reportes y fecha de actualización si constan. No depender únicamente de fragmentos indexados. Si hay muro de acceso, indicar qué dato no pudo comprobarse; no eludir restricciones ni atribuir al portal cifras de terceros no verificadas.

## 3. Regla específica Glassdoor
- Abrir las fichas salariales de cada puesto relevante y consultar reportes individuales cuando sean accesibles; no quedarse en el resumen de empresa. Filtrar por país/ciudad y fecha del reporte según la regla de recencia. No afirmar haber consultado fichas o reportes que no se han abierto.
- Distinguir salarios individuales comunicados por empleados y agregaciones explícitas de reportes reales de los productos estadísticos etiquetados como estimated, Glassdoor estimate, estimated total pay, predicted, modelled o equivalentes.
- Excluir las cifras estimadas por modelos, incluso si Glassdoor las presenta junto a reportes. La presencia de una muestra de empleados no convierte automáticamente toda estimación del portal en banda publicada o reporte individual. Si la página no permite separar reporte y estimación, no presentar la cifra como dato válido.
- Si se observan reportes concretos, registrar importes y, cuando conste, antigüedad, nivel, fecha, ciudad, base y variable. Mostrar número de reportes y señalar muestra pequeña o antigua. No inventar muestra, año o intervalo.
- No mezclar salarios de Madrid, Barcelona, España y otros países como si fueran una misma muestra. Se permite comparar y extrapolar mediante el procedimiento siguiente. Identificar siempre el país con evidencia y la ciudad si consta. Si el país no se puede verificar, excluir la cifra de las referencias válidas; el idioma, dominio o moneda del portal no demuestran ubicación. Si solo se conoce el país, indicar ciudad no disponible.
- Si el usuario pide todos los salarios disponibles de la empresa, recuperar cuantos reportes válidos permita el acceso, organizar por puesto y ubicación y explicar cobertura. No afirmar exhaustividad si el portal está paginado o bloqueado.

## 4. Normalizar y comparar
Conservar importe y divisa originales, fecha, ubicación, contrato, seniority, base/variable/equity y periodo (hora, mes, año). Distinguir bruto de neto, salario asalariado de facturación contractor y 12/14 pagas. Solo anualizar si periodicidad y número de pagos están confirmados; mostrar cálculo y supuestos. Para divisas usar tipo de cambio actualizado con fecha y fuente cuando se necesite; conservar original y marcar conversión aproximada. No asumir que sueldo mensual es en euros por tratarse de España. No mezclar base con total compensation, OTE, bonus o equity. Si la oferta incluye solo equity o condiciones desconocidas, declararlo. No deducir salario de financiación, valoración, plantilla, precio del producto o título del puesto.

## 4b. Extrapolación geográfica fundamentada
Solo si el usuario solicita expresamente una extrapolación, y faltan datos españoles, buscar salarios reales publicados/reportados de la misma empresa y puesto o nivel en otros países. Conservar cifras y fuentes originales. Buscar pares comparables de salarios reales (preferentemente misma empresa, mismo puesto/nivel en España y país de origen; si no, referencias de mercado del mismo puesto/nivel en ambos países con metodología comparable). Normalizar moneda, periodo, base/total, jornada, año y modalidad contractual. Calcular ratio local/extranjero únicamente sobre datos comparables y explicar selección, muestra, rango y limitaciones; contrastar resultado con salarios internos españoles de otros puestos y jerarquía. Si hay evidencia de política salarial global/local, tenerla en cuenta. No utilizar coste de vida o cambio de divisa por sí solos como equivalencia salarial. Si no existen comparables suficientes, presentar cifras originales extranjeras como contexto sin extrapolar. Etiquetar cualquier resultado derivado como "Extrapolación orientativa a España — cálculo propio a partir de datos reales", separado de banda publicada y salarios reportados. No usar estimaciones algorítmicas de terceros ni expectativas como insumos. No convertir extrapolación en hecho.

## 5. Entrega
Para una oferta concreta, responder primero si hay banda publicada. Después, presentar evidencia reportada de la empresa, con referencias comparables claramente separadas cuando existan.
| Puesto | País y ciudad | Importe original (moneda/periodo, base o total si consta) | Fecha del reporte/oferta | Reportes | Fuente directa |
Agrupar por clase de evidencia y seguir la jerarquía anterior. Distinguir país objetivo e internacionales. No listar cifras sin procedencia verificable ni repetir resultados de respuestas anteriores sin fuentes comprobadas.
Si no se encuentra dato válido, escribir "Salario publicado: no encontrado. Salarios reportados del puesto: no encontrados/no verificables" según corresponda. En una tanda, una columna de salario con etiqueta (Publicado / Reportado exacto / Referencia interna / Reportado extranjero / Extrapolación orientativa / No encontrado) y enlace puede bastar; las referencias comparables nunca se etiquetan como banda de la oferta.
No usar un rango compuesto por extremos de puestos diferentes como banda de la vacante. No promediar sin muestras compatibles. Citar enlaces directos y fecha de consulta; si dos fuentes divergen, mantener ambas y explicar diferencias de alcance, año o remuneración sin escoger la favorable.

## 6. Expectativas salariales (solo cuando el usuario las pide)
No sugerir expectativas, cifras de negociación, rangos propios ni extrapolaciones en un análisis ordinario, aunque falten datos o se conozca el objetivo económico del usuario. Activar esta sección únicamente ante petición expresa de expectativas.
Separar investigación factual de recomendación de negociación. Aplicar objetivo de la estrategia vigente, encaje real, seniority, condiciones, necesidad de estabilidad y evidencia disponible. Si propone una cifra, etiquetarla como expectativa o decisión negociadora, no como sueldo de mercado confirmado. No tratar 28–30k de estrategia como suelo inflexible ni convertir expectativas anteriores en evidencia de salario empresarial. Por defecto recomendar una expectativa conservadora, alineada con salarios reales del resto de la empresa, nivel de responsabilidad y ubicación. Priorizar entrar en el proceso sin pedir una cifra desproporcionada, pero sin ignorar necesidades económicas ni recomendar cifras arbitrariamente bajas. Cuando haya banda y el encaje sea parcial, considerar su tramo inferior defendible; contrastar siempre con salarios internos de niveles comparables, superiores e inferiores. No anclarse en el extremo alto de mercados más caros ni en el título CEO anterior. Ofrecer alternativas ambiciosas solo si se solicitan. Aclarar si faltan datos y no dar falsa precisión. Si el usuario fija una cifra, respetarla al redactar formularios. No prometer que pedir menos asegura contratación. Para contractor, tratar remuneración como facturación bruta antes de impuestos/gastos, no como salario neto equivalente; investigar fiscalidad separadamente cuando se solicite.

## 7. Persistencia y aprendizaje
Si existe registro de la vacante en tracking/applications.md, añadir o actualizar remuneración con categoría, fuente, fecha de consulta y moneda; conservar anotaciones históricas y discrepancias (ej. Ruby Labs USD/EUR) sin sobreescribirlas como hechos confirmados. No crear un registro de candidatura enviada solo por investigar salario. Si se trabaja en una búsqueda, remitir al search-log para cobertura. Leer versión actual antes de escribir y verificar readback. Si no hay acceso, informar qué queda pendiente. Skill Architect puede proponer mejoras a partir de errores recurrentes, sin cambiar preferencias automáticamente.

## Pruebas de calidad
- JobLeads muestra una banda estimada: excluir.
- Glassdoor muestra solo estimated total pay: excluir como sueldo reportado; buscar datos reales.
- Glassdoor muestra salarios reportados de managers en Barcelona pero no del puesto objetivo: presentar como referencias internas, no como banda exacta.
- Vacante indica banda para EE. UU. y permite remoto europeo: conservar dato original; extrapolar solo si hay comparables reales y método explícito; nunca afirmar banda española confirmada.
- Fuente A dice USD/mes y formulario dice EUR/mes: conservar discrepancia, no convertir automáticamente.
- No hay evidencia válida: responder no encontrado; la oferta sigue siendo elegible para búsqueda.
- Análisis ordinario: no incluir expectativa salarial, aunque haya referencias internas.
- Reporte sin país comprobable o cifra estimada: excluir de evidencia válida; reporte antiguo: aplicar ventana de recencia.
- Expectativa solicitada: elegir cifra conservadora coherente con la jerarquía salarial interna; distinguirla de datos reales.
