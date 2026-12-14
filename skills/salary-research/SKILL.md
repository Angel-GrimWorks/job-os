---
name: salary-research
description: Investiga remuneraciones reales de ofertas y empresas, priorizando bandas publicadas y salarios reportados en Glassdoor; excluye estimaciones y distingue evidencia directa de referencias comparables.
---

# Objetivo
Averiguar qué remuneración ofrece una vacante o qué salarios han sido reportados en la empresa y ubicación relevantes. Proporcionar evidencia útil para decidir si solicitarla y preparar expectativas salariales. Si no existen datos suficientemente respaldados, decirlo. No inventar una banda para completar la respuesta.

## Activación y entradas
Cuando el usuario pregunta por salarios, prepara una candidatura o cuando job-search necesita comprobar remuneración. Leer AGENTS.md, context/job-search-strategy.md y la oferta original; consultar tracking/applications.md si ya existe un registro. Usar el background únicamente para comparar nivel y funciones, no para calcular un salario supuesto. Extraer empresa real, cargo, seniority, ubicación, modalidad, empleador legal si se conoce, contrato y moneda. Si es headhunting y el cliente no se identifica, no atribuir salarios de la agencia al empleador desconocido.

## 1. Jerarquía de evidencia
A. Banda o remuneración publicada para la vacante exacta por empresa o recruiter autorizado: evidencia directa de la oferta, sin garantía de que sea la remuneración final. Confirmar texto original y ubicación a la que aplica.
B. Sueldos efectivamente reportados por empleados/candidatos de la misma empresa, puesto, nivel y ubicación: Glassdoor es el portal prioritario de investigación de salarios reportados. No confundir un reporte con una oferta vigente.
C. Sueldos reportados de la misma empresa y ubicación en puestos comparables o de otros niveles: referencias internas, nunca banda de la vacante. Mostrar diferencias y número de reportes.
D. Sueldos reportados del mismo puesto en otras empresas de la misma ubicación: referencia de mercado independiente, solo cuando aporte valor o el usuario lo pida. No convertirlos en salario esperado de la empresa.
E. Datos insuficientes: no encontrado o no verificable.

Priorizar evidencia directa aunque exista una referencia Glassdoor. Para una búsqueda específica, investigar A y B antes de ampliar a C; D es opcional, no sustituye A/B. Para una tanda de ofertas, hacer comprobación proporcionada de A/B y, si es viable, C; no retrasar ni excluir candidaturas porque no haya salario.

## 2. Búsqueda
1. Abrir la oferta original, la página de empleo y los anuncios oficiales equivalentes. Buscar salary, compensation, pay range, remuneration, salario, sueldo, banda salarial, gross annual/monthly, base, OTE, equity. Comprobar si otra publicación de la misma vacante incluye la banda.
2. Buscar Glassdoor por nombre exacto de empresa y variantes, cargo, ubicación, país y títulos equivalentes. Ejemplos adaptables:
   - site:glassdoor.com/Salary "[empresa]" "[cargo]" "[ciudad]"
   - site:glassdoor.es/Sueldo "[empresa]" "[cargo]" Barcelona
   - "[empresa]" salaries "[ciudad]" Glassdoor
   - "[empresa]" "[cargo]" salary Spain
   - "[empresa]" "[cargo]" salario Barcelona
   - "[empresa]" "[cargo]" compensation site:jobs.ashbyhq.com
3. Si no hay datos exactos, buscar página de salarios de la empresa por ubicación y puestos relacionados; probar nombres legales/marca, sin mezclar subsidiarias o mercados sin comprobar identidad.
4. Complementar con Levels.fyi, Indeed, portales especializados de transparencia y publicaciones de recruiters si contienen reportes reales identificables o bandas publicadas. Una encuesta o estadística oficial puede servir de contexto separado si se solicita; no convertirla en dato de empresa. No usar JobLeads ni agregadores de estimaciones para sustituir evidencia original.
5. Abrir las fuentes originales, confirmar cifra, metodología, ubicación, periodo, tipo de remuneración, número de reportes y fecha de actualización si constan. No depender únicamente de fragmentos indexados. Si hay muro de acceso, indicar qué dato no pudo comprobarse; no eludir restricciones ni atribuir al portal cifras de terceros no verificadas.

## 3. Regla específica Glassdoor
- Distinguir salarios individuales comunicados por empleados y agregaciones explícitas de reportes reales de los productos estadísticos etiquetados como estimated, Glassdoor estimate, estimated total pay, predicted, modelled o equivalentes.
- Excluir las cifras estimadas por modelos, incluso si Glassdoor las presenta junto a reportes. La presencia de una muestra de empleados no convierte automáticamente toda estimación del portal en banda publicada o reporte individual. Si la página no permite separar reporte y estimación, no presentar la cifra como dato válido.
- Si se observan reportes concretos, registrar importes y, cuando conste, antigüedad, nivel, fecha, ciudad, base y variable. Mostrar número de reportes y señalar muestra pequeña o antigua. No inventar muestra, año o intervalo.
- No mezclar salarios de Madrid, Barcelona, España y otros países como si fueran una misma muestra. Si la ubicación exacta no está disponible, presentar España u otra ubicación únicamente como contexto explícito y justificar relevancia.
- Si el usuario pide todos los salarios disponibles de la empresa, recuperar cuantos reportes válidos permita el acceso, organizar por puesto y ubicación y explicar cobertura. No afirmar exhaustividad si el portal está paginado o bloqueado.

## 4. Normalizar y comparar
Conservar importe y divisa originales, fecha, ubicación, contrato, seniority, base/variable/equity y periodo (hora, mes, año). Distinguir bruto de neto, salario asalariado de facturación contractor y 12/14 pagas. Solo anualizar si periodicidad y número de pagos están confirmados; mostrar cálculo y supuestos. Para divisas usar tipo de cambio actualizado con fecha y fuente cuando se necesite; conservar original y marcar conversión aproximada. No asumir que sueldo mensual es en euros por tratarse de España. No mezclar base con total compensation, OTE, bonus o equity. Si la oferta incluye solo equity o condiciones desconocidas, declararlo. No deducir salario de financiación, valoración, plantilla, precio del producto o título del puesto.

## 5. Entrega
Para una oferta concreta, responder primero si hay banda publicada. Después, presentar evidencia reportada de la empresa, con referencias comparables claramente separadas cuando existan.
| Tipo de evidencia | Empresa / cargo / ubicación | Importe original | Base o total / periodo | Muestra y fecha si constan | Fuente |
Si no se encuentra dato válido, escribir "Salario publicado: no encontrado. Salarios reportados del puesto: no encontrados/no verificables" según corresponda. En una tanda, una columna de salario con etiqueta (Publicado / Reportado exacto / Referencia interna / No encontrado) y enlace puede bastar; las referencias comparables nunca se etiquetan como banda de la oferta.
No usar un rango compuesto por extremos de puestos diferentes como banda de la vacante. No promediar sin muestras compatibles. Citar enlaces directos y fecha de consulta; si dos fuentes divergen, mantener ambas y explicar diferencias de alcance, año o remuneración sin escoger la favorable.

## 6. Expectativas salariales (solo cuando el usuario las pide)
Separar investigación factual de recomendación de negociación. Aplicar objetivo de la estrategia vigente, encaje real, seniority, condiciones, necesidad de estabilidad y evidencia disponible. Si propone una cifra, etiquetarla como expectativa o decisión negociadora, no como sueldo de mercado confirmado. No tratar 28–30k de estrategia como suelo inflexible ni convertir expectativas anteriores en evidencia de salario empresarial. Distinguir escenarios conservador y ambicioso cuando ayude, y aclarar si faltan datos. Si el usuario fija una cifra, respetarla al redactar formularios. No prometer que pedir menos asegura contratación. Para contractor, tratar remuneración como facturación bruta antes de impuestos/gastos, no como salario neto equivalente; investigar fiscalidad separadamente cuando se solicite.

## 7. Persistencia y aprendizaje
Si existe registro de la vacante en tracking/applications.md, añadir o actualizar remuneración con categoría, fuente, fecha de consulta y moneda; conservar anotaciones históricas y discrepancias (ej. Ruby Labs USD/EUR) sin sobreescribirlas como hechos confirmados. No crear un registro de candidatura enviada solo por investigar salario. Si se trabaja en una búsqueda, remitir al search-log para cobertura. Leer versión actual antes de escribir y verificar readback. Si no hay acceso, informar qué queda pendiente. Skill Architect puede proponer mejoras a partir de errores recurrentes, sin cambiar preferencias automáticamente.

## Pruebas de calidad
- JobLeads muestra una banda estimada: excluir.
- Glassdoor muestra solo estimated total pay: excluir como sueldo reportado; buscar datos reales.
- Glassdoor muestra salarios reportados de managers en Barcelona pero no del puesto objetivo: presentar como referencias internas, no como banda exacta.
- Vacante indica banda para EE. UU. y permite remoto europeo: no trasladar banda a España sin confirmación.
- Fuente A dice USD/mes y formulario dice EUR/mes: conservar discrepancia, no convertir automáticamente.
- No hay evidencia válida: responder no encontrado; la oferta sigue siendo elegible para búsqueda.
