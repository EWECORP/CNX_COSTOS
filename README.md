# CONNEXA — Costeo y Valorización con Stock 360

Este proyecto es un borrador sin implementación, confirmado por el usuario el
30/12/2026. Contiene relevamientos históricos, propuestas funcionales y técnicas
y migraciones candidatas que deben revisarse según la evolución de CONNEXA.

El 30/12/2026 el usuario eligió la **alternativa B** de la
[revisión de alcance](docs/12-revision-alcance-stock360-y-conciliacion.md): dos
módulos funcionales. `CNX_COSTOS` se ocupa de Costeo y Valorización con Stock 360;
[CNX_CONCILIACION](../CNX_CONCILIACION/README.md) administra Conciliación de Compras
y Documentos. La operación existente de recepciones y ajustes con PD se conserva.
La separación funcional está confirmada; el diseño detallado y su implementación
siguen pendientes.

## Alcance del proyecto

- Valorización de hechos confirmados por los módulos operativos existentes.
- Kardex, CPP local y consolidado, tránsito, costo de salida y ajustes económicos.
- Cierres y reconstrucción histórica, auditoría y reconciliación de cantidades y valores.
- Stock 360 como vista de cantidades, valores, movimientos, trazabilidad y excepciones.
- Contrato con Conciliación para aplicar resultados aprobados sin repetir cantidades.

La documentación nueva de documentos, matching, reclamos de NC y expediente de
compras hacia SAP se mantiene en `CNX_CONCILIACION`. Los documentos y SQL anteriores
que incluyen esas capacidades se conservan aquí como antecedentes integrales.
La propiedad técnica de la base comercial adoptada se acordará con Pricing/CORE.

## Documentos

- [`docs/01-relevamiento-connexa-desa.md`](docs/01-relevamiento-connexa-desa.md): evidencia comparada de PROD, TEST y DESA. El nombre se conserva por compatibilidad histórica.
- [`docs/02-propuesta-modelo-costos.md`](docs/02-propuesta-modelo-costos.md): arquitectura funcional y técnica propuesta.
- [`docs/03-decisiones-abiertas.md`](docs/03-decisiones-abiertas.md): registro de decisiones funcionales aprobadas y parámetros aún por instrumentar.
- [`docs/04-kardex-valorizado.md`](docs/04-kardex-valorizado.md): brecha actual y estructura mínima del ledger valorizado.
- [`docs/05-documentos-recepcion-y-conciliacion.md`](docs/05-documentos-recepcion-y-conciliacion.md): recepción documental, OCR y conciliación OC-recepción-factura/NC.
- [`docs/06-plan-de-implementacion.md`](docs/06-plan-de-implementacion.md): próximos pasos, entregables, responsables y criterios de salida.
- [`docs/07-gobierno-cambios-base-datos.md`](docs/07-gobierno-cambios-base-datos.md): solicitud, revisión y promoción controlada de cambios Flyway por CORE.
- [`docs/08-especificacion-funcional-cierre-diario.md`](docs/08-especificacion-funcional-cierre-diario.md): comportamiento funcional y criterios de aceptación del cierre diario valorizado.
- [`docs/09-solicitud-core-cierre-diario.md`](docs/09-solicitud-core-cierre-diario.md): solicitud de cambio preparada para CORE y Arquitectura.
- [`docs/10-especificacion-funcional-modelo-integral.md`](docs/10-especificacion-funcional-modelo-integral.md): inventario funcional histórico; el detalle y las migraciones candidatas enumeran 32 tablas.
- [`docs/11-frontera-integracion-sap.md`](docs/11-frontera-integracion-sap.md): responsabilidades de CONNEXA y SAP, contratos mínimos y condición para Accounts Payable.
- [`docs/12-revision-alcance-stock360-y-conciliacion.md`](docs/12-revision-alcance-stock360-y-conciliacion.md): alternativas, recomendación, límites con módulos existentes, Pricing, SGM y SAP, y entregas propuestas.
- [`sql/V20260901180000__create_cost_management_core.sql`](sql/V20260901180000__create_cost_management_core.sql): núcleo Flyway candidato de Cost Management.
- [`sql/V20260901190000__create_cost_management_daily_close.sql`](sql/V20260901190000__create_cost_management_daily_close.sql): cierre diario Flyway candidato.
- [`sql/V20260901200000__create_document_management.sql`](sql/V20260901200000__create_document_management.sql): documentos y OCR Flyway candidato.
- [`sql/V20260901210000__create_accounts_payable_matching.sql`](sql/V20260901210000__create_accounts_payable_matching.sql): factura y conciliación Flyway candidato.
- [`sql/001_cost_management_draft.sql`](sql/001_cost_management_draft.sql): DDL conceptual no ejecutado.

## Reproducibilidad

Los scripts `inspect_*.py` existentes perfilan PROD mediante `PGP_*` y consultan
únicamente metadatos y agregados. La validación comparada adicional utilizó
`PGP_*`, `PGT_*` y `PGD_*`, siempre con sesiones PostgreSQL forzadas a solo
lectura. Las credenciales permanecen en `.env` y no se documentan ni versionan.

## Estado

No hay implementación de este proyecto. La alternativa B está elegida y existe
una carpeta dedicada para cada módulo funcional. Los documentos anteriores registran 23
decisiones conceptuales históricas; su estado no implica ratificación del alcance
reformulado. El relevamiento de agosto/septiembre no certifica los ambientes actuales.

El SQL y el paquete Flyway son antecedentes candidatos, sin cambios en esta
revisión. Se debe detallar el alcance elegido, certificar contratos y datos actuales
y revisar el modelo antes de preparar una entrega para CORE. La conciliación
operativa puede diseñarse independientemente del ERP; su interfaz productiva con
SAP requiere acordar responsabilidades, objetos y contratos específicos.

Ningún archivo de este repositorio autoriza por sí mismo cambios en ambientes de
CONNEXA.

Los cambios de base son ejecutados exclusivamente por el grupo CORE. Este proyecto
documenta la solicitud y prepara el script Flyway; Arquitectura lo revisa y CORE
decide e implementa su promoción escalonada.
