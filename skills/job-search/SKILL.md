---
name: job-search
description: Descubre y verifica oportunidades profesionales nuevas para Àngel, cubriendo puestos junior, producto, estrategia, operaciones, growth, analytics y cofundador según la estrategia vigente; evita duplicados y registra cobertura.
---

# Objetivo
Encontrar oportunidades accionables y de encaje real, no maximizar el número bruto de enlaces. Priorizar la entrada remunerada al mercado y mantener caminos alternativos hacia producto. Esta skill implementa context/job-search-strategy.md; no modifica los objetivos por sí misma.

## Activación y entradas
Al pedir una búsqueda, una tanda nueva, ampliación de familias o revisión de ofertas pendientes. Leer AGENTS.md, context/professional-background.md completo, context/job-search-strategy.md, tracking/applications.md y tracking/search-log.md. Consultar background-manager; usar salary-research cuando exista. Si falta acceso, indicar qué no pudo verificarse. En una búsqueda general cubrir todas las familias prioritarias, más vías secundarias y cofounder; si el usuario limita el alcance, respetarlo.

## 1. Planificar cobertura
- Elegir ventana y ubicación según estrategia. Primera búsqueda estructurada: 30 días, ampliable a 60 para fuentes/familias con poca cobertura. Después usar cortes por fuente y familia del log, con solapamiento orientativo de 7 días para indexación tardía; deduplicar. No usar la última fecha global como frontera si una familia quedó sin buscar.
- Buscar en inglés y español, con variantes de títulos del catálogo. Separar Barcelona/alrededores y remoto elegible desde España. No limitar consultas a nombres junior: revisar requisitos reales. Hacer una pasada específica de junior/associate y otra de puestos generalistas y experiencia equivalente.
- Priorizar familias sin resultados recientes; no abandonar una familia por falta de resultados en un único portal. Usar al menos un canal generalista, uno especializado/ecosistema y búsqueda directa de empresas cuando sea viable. Para alcance general, incluir pasada de cofundador.
- Plan flexible: aproximadamente mitad candidaturas accesibles, resto realistas y ambiciosas según estrategia; no inventar resultados para cumplir cuotas.

## 2. Fuentes y descubrimiento
Inventario inicial (14/12/2026). Los enlaces marcados comprobados se localizaron durante investigación documental; eso no demuestra rendimiento ni disponibilidad de cada vacante. Candidatos por probar se validan en cada sesión. No asumir acceso a cuentas privadas, no eludir login o restricciones. Los agregadores sirven para descubrimiento, no para verificar vigencia o sueldo.

| Canal | Fuente | Uso | Estado inicial |
|---|---|---|---|
| Generalista | LinkedIn Jobs, Indeed España, InfoJobs | Junior, analytics, corporate, operaciones, producto | Candidatos por probar en sesión; LinkedIn privado no conectado |
| Startups locales | https://www.barcinno.com/jobs/ | Barcelona, startups y scaleups; incluye agregación | Localizado |
| Startups locales | https://wellfound.com/browse/tech-job-locations/barcelona | Founding roles, producto, growth, startup | Localizado |
| Startups locales | https://app.ceeve.ai/jobs/startup-jobs-barcelona | Descubrir empresas y comparar con páginas originales | Localizado |
| Startups Europa | https://www.ycombinator.com/jobs/location/europe | Startups YC, producto y generalistas; comprobar España | Localizado |
| Startups Europa | https://www.sesamers.com/jobs/ | Growth, operaciones, producto | Localizado |
| Startups Europa | Welcome to the Jungle (welcometothejungle.com), EU-Startups Jobs, JobFluent | Producto, junior, business ops, startups | WTTJ localizado por anuncio Papaya; resto por probar |
| Producto | https://workinproduct.eu/jobs/remote | Producto, analytics, product marketing; revisar sesgo senior | Localizado |
| Remoto | https://workremotely.eu/remote-jobs/spain/product | Descubrimiento con filtro España | Localizado |
| Remoto | https://role-sense.com/jobs/product-management/es | Descubrimiento por país y función | Localizado |
| Remoto | https://remotelyscaled.com/jobs/region/europe/product/ | Producto europeo; ruido senior/técnico | Localizado |
| VC portfolios | https://tractionjobs.com/ ; https://jobalfred.com/jobs/vc-backed-europe/ | Descubrir participadas y sus puestos | Localizados; no usar estimaciones |
| Financiación | https://signedandwired.com/jobs/europe | Señales de contratación en startups financiadas | Localizado; verificar financiación y oferta originales |
| Ecosistema local | Tech Barcelona, Barcelona Activa, ACCIÓ, SeedRocket, Itnig, Norrsken Barcelona | Directorios, eventos, portfolio, empresas y convocatorias; no asumir que poseen bolsa activa | Candidatos por probar |
| Fondos / estudios | K Fund, Nauta, Samaipata, JME, Kibo, Encomenda, Antai, Nuclio | Portfolio y career pages de participadas; founding roles | Candidatos por probar |
| Cofounder matching | https://www.ycombinator.com/cofounder-matching | Encontrar socios; requiere perfil/cuenta para oportunidades privadas | Plataforma localizada; no acceso privado |
| Cofounder / venture building | Antler, Entrepreneur First, EWOR, venture studios, comunidades locales | Socio fundador, EIR, programas; revisar requisitos, dedicación y financiación | Candidatos por probar |

### Búsqueda directa (fuente preferida de verificación)
- Career pages de empresas conocidas y nuevas descubiertas: Ashby, Greenhouse, Lever, Teamtailor, Factorial, Workday, SmartRecruiters, Breezy, JOIN, WTTJ ATS y páginas propias.
- Buscar en dominios ATS por familia y geografía; no confundir un dominio ATS con bolsa central exhaustiva. Ejemplos adaptables:
  - site:jobs.ashbyhq.com ("product manager" OR "product owner" OR "product operations") (Barcelona OR Spain OR Europe)
  - site:job-boards.greenhouse.io ("associate product analyst" OR "junior product manager" OR "business analyst") (Barcelona OR Spain)
  - site:jobs.lever.co ("founder's associate" OR "chief of staff" OR "business operations") (Barcelona OR Spain OR remote)
  - ("product specialist" OR "product coordinator" OR "growth associate") Barcelona careers
  - ("buscamos cofundador" OR "business co-founder" OR "product co-founder") (Barcelona OR Spain OR Europe)
- Dividir consultas largas si buscador ignora operadores; usar filtros de fecha como descubrimiento, no prueba de fecha original. Probar sin junior y con equivalentes españoles. Abrir resultados y career board de empresa para detectar vacantes no indexadas.
- Si existen feeds públicos oficiales de ATS y herramienta compatible, pueden complementar discovery; comprobar documentación y permisos, no inventar endpoints ni afirmar cobertura exhaustiva. No desarrollar scrapers o automatizaciones sin autorización.
- Para Founder/CEO Office y strategy buscar explícitamente en portfolios VC, startups financiadas y career pages; para analytics/corporate, añadir portales españoles; para cofounder, incluir comunidades y estudios, distinguiendo anuncio público de matching privado.

## 3. Deduplicar temprano
Normalizar empresa, título, ubicación, ID oficial y URL canónica (quitar tracking, conservar parámetros necesarios). Comparar applications.md antes de análisis profundo. Mismo proceso en LinkedIn y web corporativa es una oferta. Una vacante nueva distinta en empresa previa puede interesar. Excluir ya enviada, rechazada, descartada o pendiente conocida del listado de nuevas; no reintroducir como nuevo por republicación. Si hay cambio material o el usuario solicita revisar pendientes, mostrar en sección separada. No asumir envío por CV.

## 4. Verificar anuncio y elegibilidad
Por cada candidato abrir anuncio original y leer descripción completa. Registrar URL, empresa, título, localización, fecha publicada si consta, fecha de consulta, tipo de contratación y seniority real. Confirmar que figura en board vigente y existe enlace/formulario de solicitud accesible; no enviar, no crear cuenta. Distinguir:
- Verificada: anuncio oficial accesible y vía de solicitud comprobada; fecha y elegibilidad claras o indicadas como desconocidas según evidencia.
- No verificada: bloqueo, login, texto incompleto, fecha/ubicación crítica desconocida o formulario no comprobable; separar de recomendaciones principales.
- Cerrada: retirada, anuncio marcado cerrado o formulario deshabilitado. No confundir cierre de anuncio con rechazo personal.
No afirmar que una oferta está activa por aparecer en Google o portal agregado. Para remoto, confirmar permiso de residencia laboral en España con anuncio o política oficial aplicable; EMEA/Europe por sí solos no bastan. Fecha first seen o republicación no equivale a publicación original; si desconocida no inventarla.

## 5. Evaluar encaje real
Leer todos los must-have y nice-to-have, incluidos educación, años específicos, herramientas, certificaciones, sector, idioma, residencia/contrato. Comparar con background y discrepancias. Separar:
- Funcional: evidencia concreta de funciones similares.
- Curricular: requisitos formales satisfechos, equivalentes admitidos, desconocidos o no cumplidos.
- Potencial: brechas aprendibles; nunca convertirlo en cumplimiento actual.
Clasificar conservadora (requisitos accesibles y evidencia fuerte), realista (experiencia transferible admisible y brechas no obligatorias), ambiciosa (requisitos compatibles pero mayor exigencia/competencia). Son categorías cualitativas, no probabilidades. Si requisito obligatorio no cumplido, descartar de lista principal; no salvar con palabras clave o solo por ser junior. Si requisito ambiguo decisivo, separar como pendiente. No exigir trayectoria lineal donde el anuncio acepta otras. Priorizar perfiles que valoran emprendimiento, ejecución, generalistas y casos prácticos.
Cofounder: verificar rol, socio/equipo, fase, responsabilidades, dedicación, ubicación, condiciones económicas, equity y contacto si constan. Separar oportunidades sin remuneración confirmada/solo equity de empleo remunerado; no asumir sueldo por financiación, no contactar ni comprometer nada.

## 6. Salario
Aplicar salary-research cuando esté creada; mientras tanto, buscar banda publicada original o salarios reportados de empresa/puesto/ubicación (Glassdoor prioritario). No utilizar estimaciones de agregadores ni confundir expectativas de candidaturas previas con sueldo. Indicar fuente, moneda, periodo y alcance; si no hay evidencia, 'No encontrado'. No excluir por ausencia de datos.

## 7. Entrega al usuario
Ordenar por utilidad real y objetivo, no solo cercanía al título PM. Para cada recomendación: empresa, puesto, enlace oficial, ubicación/modalidad, fecha si conocida, categoría de encaje, razón concreta (funcional y curricular), brecha relevante, salario y fuente o no encontrado. Incluir variedad junior/associate y otras vías si hay evidencia. Separar cofounder exploratorio y pendientes de verificación; no rellenar cupos. Resumir alcance, fuentes no accesibles, familias sin resultado y límites. No repetir ofertas previas salvo revisión solicitada.

## 8. Persistencia y aprendizaje
Actualizar tracker con candidatos nuevos y estados verificados, indicando fecha, fuente y evidencia; no marcarlos enviados o seleccionados sin decisión del usuario. Registrar descartes relevantes y duplicados sin saturar tracker con resultados irrelevantes. Actualizar search-log con fecha, ventana, consultas/fuentes, familias cubiertas, fallos, resultados y siguiente corte; no avanzar corte de fuentes no revisadas. Verificar escritura en GitHub. Si falla, comunicar cambios no guardados. Background Manager recoge hechos nuevos respaldados; Skill Architect propone mejoras si detecta patrones (p. ej. fuente con ruido, términos nuevos, fallos de verificación). No cambiar estrategia o skills automáticamente. No ejecutar búsquedas en segundo plano.

## Calidad / prueba de regresión
Antes de entregar, comprobar que ninguna vacante conocida se presenta como nueva, ninguna descartada por formación/SQL/KNIME/CS específico reaparece sin cambio, ninguna práctica se ofrece como empleo, ninguna oferta cerrada se etiqueta activa, y ningún remoto genérico se declara elegible sin respaldo. Si no hay candidatos verificados, decirlo y explicar cobertura. La primera búsqueda real servirá para medir rendimiento de fuentes y ajustar la skill con aprobación.
