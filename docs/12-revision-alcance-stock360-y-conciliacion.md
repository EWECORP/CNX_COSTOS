# Revisión de alcance: valorización, Stock 360 y conciliación

Fecha: 2026-12-30. Estado: alternativa B elegida por el usuario; el detalle funcional y técnico continúa en definición. La elección no constituye aprobación de un modelo físico ni autorización de despliegue.

## Decisión confirmada y proyectos

El usuario elige la **alternativa B: dos módulos funcionales** y solicita una
carpeta dedicada para el segundo módulo:

- `CNX_COSTOS`: Costeo y Valorización con Stock 360.
- [CNX_CONCILIACION](../../CNX_CONCILIACION/README.md): Conciliación de Compras y Documentos.

La documentación nueva de conciliación se mantiene en el proyecto dedicado. Este
documento conserva el análisis de alternativas y las fronteras compartidas. La
operación de recepción física y ajustes con PD permanece en el módulo existente.
Cantidad de servicios, bases y despliegues, contratos y primer alcance de
implementación siguen pendientes.

## 1. Punto de partida confirmado

El usuario confirma que `CNX_COSTOS` es un borrador sin implementación. Sus documentos y SQL se pueden reformular; las referencias históricas a decisiones aprobadas no se consideran ratificación del nuevo alcance.

El objetivo planteado es que CONNEXA sustituya a SGM como autoridad de la gestión valorizada de las transacciones. Stock 360 se concibe inicialmente como visibilidad y control de todo el stock y sus movimientos, con cantidades, valores y trazabilidad.

El usuario confirma además que CONNEXA ya dispone de un módulo que registra ajustes de stock y recepciones con PD. Esa operación permanece en el módulo existente. Este proyecto debe recibir sus hechos confirmados y sus correcciones, sin crear otra recepción ni otro circuito de ajustes físicos.

Este análisis contrasta documentación local. No certifica el estado actual de bases, APIs, productores, consumidores ni despliegues. Los relevamientos de agosto/septiembre son antecedentes, no una medición vigente.

## 2. Cambios que afectan al borrador

| Evidencia | Consecuencia para la reformulación |
|---|---|
| Operación existente de recepciones y ajustes, confirmada por el usuario | Integrarse con esa operación y reutilizar identidades; evitar otro dueño de cantidades o documentos físicos |
| Revisión de Pricing del 30/12: compra disponible, base comercial adoptada e inventario son conceptos distintos | La decisión comercial de adoptar/postergar un costo no debe modificar la valuación de existencias ni el costo de ventas histórico |
| Documentación de stock de noviembre: saldo corriente y proyecciones, con dependencia transitoria de cortes SGM | Una foto diaria no alcanza para explicar el movimiento valorizado completo ni habilita por sí sola el reemplazo de SGM |
| PDD distingue publicación, preparación, despacho y recepción | El valor en tránsito debe seguir hechos físicos confirmados; un viaje aprobado o enviado no equivale a mercadería despachada |
| El borrador ya separa costos, documentos y matching en tres esquemas | Es posible reutilizar la separación conceptual y revisar las entidades, sin conservar obligatoriamente las 32 tablas candidatas |

## 3. Alternativas

| Alternativa | Ventajas | Costos y riesgos | Evaluación |
|---|---|---|---|
| A. Un módulo único para costos, Stock 360, documentos, conciliación e interfaces | Un recorrido visible de punta a punta y menor separación inicial | Acopla reglas de valorización con expedientes, reclamos y contratos SAP; dificulta priorizar y asignar responsables | Viable con límites internos estrictos, pero el alcance se vuelve difícil de gobernar |
| B. Dos módulos funcionales: Costeo y Valorización con Stock 360; Conciliación de Compras y Documentos | Cada módulo tiene una responsabilidad y un circuito de aprobación claros; permite entregas separadas y trazabilidad compartida | Requiere contratos explícitos y estados que permitan seguir diferencias entre ambos | Elegida por el usuario el 30/12/2026 |
| C. Tres módulos independientes: Costos, Stock 360 y Conciliación | Independencia de equipos y evolución de la experiencia 360 | Añade coordinación y puede duplicar posiciones o cálculos si Stock 360 se convierte en otro motor | Conservar Stock 360 como vista lógica; evaluar independencia técnica si su escala y consumidores lo justifican |

La separación funcional no fija cantidad de microservicios, repositorios, bases ni despliegues. Puede implementarse inicialmente en el framework existente con componentes separados. Una interfaz Stock 360 puede ser visible en el menú como módulo aunque consuma servicios de varios dominios.

## 4. Distribución de responsabilidades de referencia

| Capacidad | Responsable propuesto | Límite |
|---|---|---|
| OC, recepción física, conteo, ajuste y decomiso | Módulos operativos existentes, según cada proceso | Registran y autorizan el hecho físico; conservan cantidades, UOM, motivos y documentos |
| Saldo físico y movimientos operativos | Stock Management / propietario operativo a certificar | Una única autoridad para cantidades; las copias de lectura no originan movimientos |
| Valorización de inventario y salidas | Costeo y Valorización | Una única autoridad operativa de valor; aplica políticas y preserva el costo de cada evento |
| Stock 360 | Vista integrada de consulta y control | Explica cantidades, valores, estados y discrepancias; las acciones operativas se ejecutan en el módulo propietario |
| Conciliación OC–recepción–factura/remito/NC/ND | Conciliación de Compras y Documentos | Resuelve asignaciones, tolerancias, excepciones, aprobaciones y reclamos; no altera cantidades recibidas |
| Evidencia documental y OCR | Capacidad documental reutilizable; inicialmente vinculada a Conciliación | Una corrección OCR no equivale a una recepción, un costo aprobado ni un registro SAP |
| Impacto en SAP | Cada módulo origina sus hechos; adaptadores realizan el intercambio | Conciliación sigue el expediente de compra; Valorización origina los ajustes de valor que correspondan. La integración transversal conserva entregas, respuestas y referencias |
| Contabilidad oficial, proveedores, impuestos y pagos | SAP para DIARCO, sujeto a confirmar el contrato futuro | La autoridad operativa de CONNEXA se reconcilia con el registro oficial del ERP |
| Base comercial adoptada | Decisión de Comercial; registro técnico único a acordar con Pricing/CORE | No duplicar una base central en Pricing y otra en Costos |

## 5. Módulo Costeo y Valorización

Recibe hechos de compras/recepciones, ventas, transferencias, inventarios, ajustes, mermas, devoluciones y transformaciones, en la medida en que se incorporen al alcance. Conserva cantidad espejo para calcular y reconciliar el valor, sin sustituir el stock físico propietario.

Capacidades a conservar del borrador:

- Kardex valorizado con documentos, líneas, fecha efectiva y fecha de registro.
- CPP local y posición consolidada, con tratamiento explícito de tránsito.
- Costo provisional al confirmar la recepción y ajuste posterior según conciliación aprobada.
- Componentes de valor y políticas versionadas de capitalización, impuestos, descuentos y acuerdos.
- Costo de venta congelado en la salida y ajustes posteriores identificables.
- Reversas y reconstrucción controlada, sin editar los importes históricos publicados.
- Cierre diario operativo valorizado, controles y diferencias.
- Identidades estables, deduplicación, concurrencia, auditoría y publicación confiable.

La recepción no debe quedar confirmada silenciosamente sin efecto valorizado. Antes de implementar hay que certificar si el módulo existente permite una confirmación coordinada con Valorización o requiere un estado explícito de pendiente/excepción y recuperación. No se presupone una única transacción de base entre servicios distintos.

El stock negativo y la ausencia de costo deben quedar visibles. Un evento físico confirmado pendiente de valorizar no se oculta: afecta la completitud informada en Stock 360 y los controles de cierre.

## 6. Stock 360

Es la visión completa del artículo en la red: dónde está, cuánto hay, cuánto vale, qué lo explica y qué queda pendiente.

| Vista | Contenido propuesto |
|---|---|
| Posición actual y cierre | Cantidad física, unidad, valor operativo, CPP, provisionalidad y fecha/corte de cada dato |
| Estado del stock | Disponible, reservado, bloqueado y tránsito cuando existan fuentes y definiciones certificadas |
| Movimientos | Recepciones, ventas, transferencias, devoluciones, inventarios, ajustes y mermas, con impacto en cantidad y valor |
| Trazabilidad | Operación original → movimiento → valorización → conciliación/documento → referencia SAP cuando corresponda |
| Excepciones | Movimientos sin valorizar, stock negativo, costos faltantes, diferencias físicas/económicas, eventos atrasados e interfaces rechazadas |
| Histórico | Evolución, cierres y versiones; explicación de ajustes tardíos y diferencias entre cortes |

Lotes, vencimientos, ubicación y estados detallados son extensiones sujetas a la cobertura del módulo propietario; no se promete que estén disponibles hoy.

Pendientes de compra, reservas y transferencias planificadas son contexto operativo, no existencias adicionales. No se suman como stock físico ni se les asigna valor de inventario por el solo hecho de aparecer en Stock 360. Las categorías de estado deben evitar doble cómputo y declarar reglas de agregación.

Si cantidad y valor tienen cortes diferentes, la pantalla lo debe advertir. No se presenta como posición consistente el resultado de multiplicar un saldo reciente por un costo de otro corte sin explicar esa diferencia.

Las acciones de resolver un ajuste o corregir una recepción navegan al módulo existente y respetan sus permisos. La primera versión de Stock 360 no agrega comandos de operación física.

## 7. Módulo Conciliación de Compras y Documentos

La conciliación documental y económica es distinta de la recepción física con PD. Trabaja sobre lo que ya se recibió y lo que el proveedor documenta o factura.

Incluye:

- Documentos originales, deduplicación, extracción y validación.
- Relación por línea entre OC, remito, recepción, factura y NC/ND, incluyendo parciales y múltiples documentos.
- Diferencias de cantidad, precio, descuentos, cargos e impuestos; tolerancias versionadas.
- Asignación y aprobación de diferencias, con responsables y segregación de funciones.
- Solicitud y seguimiento de NC y vinculación con el comprobante recibido.
- Emisión de un resultado aprobado para ajustar el costo en Valorización, sin repetir el movimiento físico.
- Expediente de preparación, envío y seguimiento de compras hacia SAP mediante el adaptador acordado.

No crea una cuenta corriente paralela ni realiza pagos. Se recomienda revisar el nombre funcional `accounts_payable` del borrador: «Conciliación de Compras y Documentos» describe mejor la responsabilidad propuesta. La denominación física se decide al rediseñar el modelo.

La aprobación del match, la aplicación del ajuste en Valorización, el envío técnico y la aceptación funcional en SAP tienen estados diferentes. Si falla SAP, se conserva la recepción y la evidencia; no se revierte automáticamente el hecho físico ni se declara el documento contabilizado.

El momento y objeto de impacto en SAP quedan abiertos: recepción, factura, NC, costo vendido o ajuste pueden requerir contratos distintos. No se decide aquí si SAP recibe cada movimiento o agregados, ni qué objeto contable representa cada uno.

## 8. Flujo ilustrativo

```mermaid
flowchart TD
    O[OC y condiciones de compra] --> R[Recepción física en módulo existente con PD]
    R --> S[Stock operativo]
    R --> V[Valorización provisional]
    O --> C[Conciliación de Compras y Documentos]
    R --> C
    D[Factura, remito, NC o ND] --> C
    C --> A[Resultado de conciliación aprobado]
    A --> J[Ajuste de valor sin repetir unidades]
    J --> V
    A --> I[Adaptador SAP: contrato por definir]
    V --> I
    I --> E[Acuse, resultado funcional y referencia SAP]
    S --> X[Stock 360]
    V --> X
    C --> X
    E --> X
```

Las flechas hacia el adaptador representan hechos candidatos; no autorizan publicar dos veces el mismo efecto. Los contratos deben asignar un emisor y un propósito a cada mensaje.

Ejemplo simplificado: recepción de 100 unidades con valor provisional $10.000. La factura aprobada determina $10.500 capitalizables. Conciliación solicita un ajuste de $500; Valorización lo aplica una vez y conserva 100 unidades recibidas. Si hubo ventas, se distribuye el efecto según la política aprobada entre inventario remanente y costo vendido. Stock 360 permite explicar el cambio y consultar el estado SAP por separado.

## 9. Frontera con Pricing

La revisión reciente de Pricing exige distinguir:

| Concepto | Autoridad / decisión |
|---|---|
| Precio Neto de Compra resuelto | Procurement: listas, descuentos y vigencia elegidos para el contexto |
| Costo de inventario y salidas | Valorización: hechos reales y políticas económicas aplicadas |
| Costo Comercial Base adoptado | Comercial decide adoptar, postergar o no adoptar; un único registro técnico compartido |
| Precio de venta | Pricing: propuesta, ajustes comerciales, aprobación y publicación |

Ejemplo: compra disponible a 110 y base adoptada de Pricing a 100. Comercial puede postergar la adopción. La recepción y el costo económico siguen sus condiciones reales; esa postergación no los rebaja a 100.

Ubicación propuesta para discutir: Valorización conserva la autoridad de inventario; la base adoptada puede ser un componente comercial delimitado del proyecto o pertenecer a Pricing. La ubicación debe resolverse antes del diseño físico. No es condición para construir el ledger que todo Pricing esté implementado, ni debe obligarse a Pricing a esperar el reemplazo integral de SGM.

## 10. Sustitución gradual de SGM

El objetivo requiere transferir autoridad, no sólo mostrar datos SGM dentro de CONNEXA.

1. Inventariar todos los tipos de transacción y sus productores actuales: recepción, venta, devolución, transferencia, inventario, ajuste, merma y otros hechos relevantes.
2. Certificar IDs, líneas, unidad/factor, fechas, orden, reversas y relaciones documentales de cada productor existente.
3. Acordar alcance, saldos físicos y valores de apertura, pendientes, tránsito y documentos abiertos. No intentar deducir todo el histórico desde la última foto diaria.
4. Ejecutar Valorización en sombra; comparar cantidades y valores con referencias conciliadas y explicar las diferencias de política.
5. Fijar un corte explícito por proceso/compañía/sitio/universo. Definir una única autoridad para cantidades y otra para valor en ese alcance, evitando superposición entre cargas SGM y operaciones propias.
6. Cambiar consumidores y canales de integración del alcance migrado. Los retornos de SGM deben reconocer hechos ya originados en CONNEXA para no registrarlos de nuevo.
7. Conservar consulta, seguimiento y conciliación de operaciones previas al corte. El cierre de interfaces transitorias se decide con esa evidencia.

Un snapshot SGM posterior al corte no puede sobrescribir silenciosamente un saldo ya gobernado por movimientos CONNEXA. Tampoco se deben sumar esos movimientos sobre una foto que ya los contiene.

La recuperación debe definir cómo continuar con operaciones y mensajes pendientes si se pausa la activación. No consiste en borrar el ledger ni en reactivar simultáneamente dos escritores.

## 11. Entregas propuestas

| Entrega | Resultado verificable |
|---|---|
| 0. Redefinición y contratos actuales | Mapa de responsabilidades, catálogo de eventos, alcance de Stock 360 y matriz de autoridad por etapa |
| 1. Recorrido mínimo integrado | Recepción existente → costo provisional → documento conciliado → ajuste de valor → consulta 360, con interfaz SAP simulada |
| 2. Cobertura de movimientos y apertura | Saldos certificados, ventas, transferencias, devoluciones, ajustes y mermas del universo piloto; tránsito y negativos explicables |
| 3. Control y cierre | Reconstrucción, cierre diario, excepciones y modo sombra consistente |
| 4. Circuito documental y SAP | Parciales, tolerancias, reclamos/NC, envío, resultado funcional, referencias y reconciliación de los objetos acordados |
| 5. Corte gradual | Autoridad CONNEXA para un universo completo, consumidores alineados y operaciones previas conciliadas |

Se pueden desarrollar componentes en paralelo, pero el corte requiere cubrir todos los tipos de movimiento del universo elegido. Una prueba aislada de recepción no certifica la autonomía de una sucursal.

## 12. Qué reutilizar y qué reformular

| Reutilizar como base | Revisar antes de implementar |
|---|---|
| Ledger, componentes, posiciones, tránsito y cierre versionado | Contratos reales y coordinación con los módulos actuales |
| Documentos, asignaciones de match, excepciones y aprobaciones | Responsabilidad de la capacidad documental existente y modelo operativo de conciliación |
| Idempotencia, auditoría y evidencia de reversas/reconstrucción | Modelo físico, nombres, precisión e índices conforme a volúmenes actuales |
| Separación inventario / costo comercial / resultados | Base comercial adoptada y relación con el nuevo Pricing |
| Principios de interfaces trazables | Contratos SAP y retirada de dependencia SGM por proceso |

Las cuatro migraciones y sus copias empaquetadas siguen siendo antecedentes candidatos. No se ejecutan ni se renuevan sus checksums como parte de este análisis. La descomposición de tablas se resolverá a partir del nuevo alcance; no es un objetivo conservar su cantidad.

## 13. Decisiones pendientes para cerrar el nuevo alcance

- La separación en dos módulos y Stock 360 como vista integrada están confirmados; definir responsables y detalle de cada entrega.
- Identificar el nombre, APIs y eventos del módulo existente de recepciones/ajustes con PD, y qué estados representan efectos físicos definitivos.
- Delimitar «todas las transacciones»: este análisis propone cubrir mercaderías y sus efectos económicos; caja, tesorería, pagos y contabilidad general requieren otro alcance si también se pretenden centralizar.
- Elegir un primer universo y catálogo completo de movimientos; confirmar cobertura de BRIDGE y WMS.
- Resolver el propietario técnico del registro de base comercial adoptada con Pricing/CORE.
- Definir con Finanzas las diferencias aceptables entre valorización operativa y contabilidad oficial y el mecanismo para conciliarlas.
- Acordar los primeros objetos y momentos de impacto SAP, y la gestión de documentos/rechazos abiertos en el corte.
- Relevar contratos, datos, volúmenes, estado técnico y responsables actuales antes de producir un nuevo diseño físico.

## 14. Fuentes consultadas

- [Borrador de modelo de costos](02-propuesta-modelo-costos.md).
- [Documentos y conciliación del borrador](05-documentos-recepcion-y-conciliacion.md).
- [Frontera con el sistema contable](11-frontera-integracion-sap.md).
- [Revisión de Pricing para bloque 2, 30/12/2026](../../CNX_PRECIOS/docs/10-revision-direccionamiento-bloque-2.md).
- [Propuesta de saldo y proyecciones de Stock Management, 25/11/2026](../../FORECAST/documentacion/PROPUESTA_MODELO_STOCK_BACK_20261125.md).
- [Contrato propuesto del puente PDD, 24/11/2026](../../PDD/documentacion/23_especificacion_funcional_api_puente_connexa_sgm_valkimia_20261124.md).
- Confirmaciones del usuario en esta conversación: ausencia de implementación de `CNX_COSTOS`, alcance de Stock 360 y módulo existente de ajustes/recepciones con PD.
