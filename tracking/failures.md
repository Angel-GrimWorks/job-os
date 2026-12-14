# Registro de fallos y validación

Registrar únicamente fallos observados con evidencia, no riesgos hipotéticos como hechos. La causa es provisional cuando no se ha demostrado. Una regla nueva requiere fallo real o decisión explícita, y aprobación conforme a AGENTS.md. No confundir implementado con probado.

| Fecha | Fallo observado / evidencia | Causa o hipótesis | Regla o solución | Estado |
|---|---|---|---|---|
| 2026-12-14 | job-search conservaba «Aplicar salary-research cuando esté creada» pese a existir la skill | Resto de construcción | Usar skill vigente; limpiar referencias obsoletas | Detectado en auditoría; corrección prevista en consolidación |
| 2026-12-14 | README no distinguía pruebas reales de mera existencia de archivos; anteriormente quedó desactualizado durante construcción | Actualización documental no coordinada | Actualizar README al cerrar fases; separar verificación estructural de ejecución real | Regla aprobada, prueba pendiente |
| 2026-12-14 | Inventario de fuentes job-search contiene URLs calificadas como localizadas sin verificación de acceso o rendimiento demostrada | Registro histórico sin prueba suficiente | Identificar como candidatas a verificar, no afirmar cobertura | Corrección prevista; rendimiento pendiente |
| 2026-12-14 | Referencias de formularios Ruby Labs y Labhouse discrepan sobre uso profesional de PostHog; niveles SQL también difieren | Discrepancia factual, causa desconocida | Conservar versiones y aclarar con usuario; no inflar herramientas | Pendiente de aclaración |
| 2026-12-14 | Análisis de ofertas tiene antecedente de incluir expectativa por defecto, pero versión vigente exige petición expresa | Evolución de instrucciones | Conservar versión vigente y confirmar preferencia antes de cambiar | Pendiente de decisión |

## Pruebas reales
Pendientes: (1) análisis Scopely en chat nuevo, (2) CV para Scopely y, con aprobación expresa, duplicado/edición verificada en Drive, (3) búsqueda limitada a dos familias con intento de abrir reportes individuales Glassdoor. Si oferta cerrada, registrar hallazgo y escoger sustituta con usuario. Por prueba: fecha, chat/tarea, archivos efectivamente leídos, skills aplicadas, fuentes originales y limitaciones, llamadas y tiempo aproximados solo si observables, pasos omitidos, calidad de requisitos/salarios/referencia, escrituras autorizadas y readback, fallos y máximo 3 ajustes propuestos. No simular activación entre chats.
