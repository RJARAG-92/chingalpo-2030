# REG-05 — Matriz de trazabilidad documental

| Campo | Valor |
|---|---|
| Código | REG-05 |
| Versión | 1.0.0 |
| Estado | Propuesta para ratificación |
| Fecha | 23/12/2026 |
| Clasificación | Uso interno |
| Documento rector | GOV-02 |
| Decisión asociada | DI-13; DI-14 (propuesta) |

## 1. Propósito

Relacionar antecedentes, fuentes, evidencias, observaciones y componentes documentales. Evitar replicar el contenido y los estados de los registros especializados. La trazabilidad acredita localización y relación documental, no la veracidad de un dato ni una cualidad personal.

## 2. Niveles y reglas

- **Histórico (H):** línea base hasta el 23/12/2026, conforme a DI-13. Se aceptan referencias agregadas a FTE y componentes; no se reconstruyen identificadores CUE o RES inexistentes.
- **Prospectivo (P):** levantamientos nuevos conforme a LEV-01. Registrar una fuente específica, pregunta y respuesta cuando corresponda, evidencia pertinente, destino y referencia de validación/observación.
- Conservar códigos existentes; no asignar un código adicional a cada relación.
- Dirección: la relación se lee desde el origen al destino. Los códigos REL clasifican relaciones, no registros.
- Consultar estados vigentes exclusivamente en REG-01 a REG-04 y, cuando esté implementado, REP-11. Una relación con una evidencia identificada no acredita su existencia ni contenido.

| Tipo | Lectura de origen a destino |
|---|---|
| REL-01 | Proviene de: el elemento derivado remite a su antecedente o fuente. |
| REL-02 | Sustenta: el origen es material de soporte del destino, sujeto a contraste. |
| REL-03 | Complementa: el origen añade información pertinente al destino. |
| REL-04 | Requiere aclaración: el origen remite a una observación o pregunta. |
| REL-05 | Requiere validación: el origen remite a evidencia o verificación pendiente. |
| REL-06 | Actualiza: el origen contiene información que modifica el destino con control de cambios. |

## 3. Trazabilidad histórica: componentes biográficos

Cada fila conserva las fuentes declaradas en BIO-AM-001 y agrupa evidencias y observaciones según el componente registrado. FTE-04 no representa una consulta oficial efectuada, y FTE-05 es un identificador reservado sin fuente efectiva.

| Origen BIO | Destino / referencia (REL-01) | Evidencias a contrastar (REL-05) | Observaciones (REL-04/05) | Nivel |
|---|---|---|---|---|
| BIO-01 | IDN-01, IDN-02 | EVI-BIO-01.01 | OBS-BIO-01 | H |
| BIO-02 | FTE-02, FTE-03, FTE-04 | EVI-BIO-02.01, EVI-BIO-02.02 | OBS-BIO-10, OBS-BIO-11, OBS-BIO-12, OBS-BIO-13, OBS-BIO-14, OBS-BIO-33, OBS-BIO-34, OBS-BIO-35, OBS-BIO-36, OBS-BIO-37 | H |
| BIO-03 | FTE-01, FTE-02 | EVI-BIO-03.01 | OBS-BIO-06.01, OBS-BIO-06.02 | H |
| BIO-04 | FTE-01, FTE-02 | EVI-BIO-04.01 | OBS-BIO-02, OBS-BIO-03, OBS-BIO-06.01, OBS-BIO-06.02, OBS-BIO-07 | H |
| BIO-05 | FTE-01, FTE-02, FTE-03 | EVI-BIO-05.01, EVI-BIO-05.02 | OBS-BIO-04, OBS-BIO-05, OBS-BIO-09 | H |
| BIO-06 | FTE-01 | EVI-BIO-06.01 | OBS-BIO-08 | H |
| BIO-07 | FTE-02, FTE-03 | EVI-BIO-07.01, EVI-BIO-07.02, EVI-BIO-07.03 | OBS-BIO-15, OBS-BIO-18, OBS-BIO-19, OBS-BIO-20 | H |
| BIO-08 | FTE-02, FTE-03 | EVI-BIO-08.01, EVI-BIO-08.02, EVI-BIO-08.03, EVI-BIO-08.04, EVI-BIO-08.05, EVI-BIO-08.06, EVI-BIO-08.07, EVI-BIO-08.08, EVI-BIO-08.09 | OBS-BIO-16, OBS-BIO-17, OBS-BIO-21, OBS-BIO-22, OBS-BIO-23, OBS-BIO-24, OBS-BIO-25, OBS-BIO-26, OBS-BIO-27, OBS-BIO-28, OBS-BIO-29, OBS-BIO-30, OBS-BIO-31, OBS-BIO-32 | H |
| BIO-09 | FTE-01, FTE-02, FTE-03 | — | OBS-BIO-34, OBS-BIO-35, OBS-BIO-36, OBS-BIO-37 | H |
| BIO-10 | FTE-01, FTE-02, FTE-03 | — | OBS-BIO-36, OBS-BIO-37 | H |


Las validaciones adicionales aún sin código se consultan en REG-03 §3. La ausencia de una referencia en una fila no implica ausencia de observaciones futuras.

## 4. Trazabilidad histórica: dimensiones del perfil integral

Se conserva íntegra la matriz de PERF-AM-001 v1.0.0. Las referencias a entrevistas pendientes son necesidades de levantamiento, no entrevistas realizadas. Las relaciones no permiten inferir estilo de liderazgo, personalidad o coherencia de valores.

| Origen | Referencia principal histórica | Relación | Nivel |
|---|---|---|---|
| PERF-01 | IDN-01, BIO-01, BIO-02 | REL-01 | H |
| PERF-02 | BIO-03, BIO-04 | REL-01 | H |
| PERF-03 | BIO-05, BIO-06 | REL-01 | H |
| PERF-04 | BIO-02.05, BIO-02.06 | REL-01 | H |
| PERF-05 | BIO-08 | REL-01 | H |
| PERF-06 | BIO-07 | REL-01 | H |
| PERF-07 | BIO-02.07, entrevistas pendientes | REL-01; REL-05 cuando aplique | H |
| PERF-08 | BIO-09, PERF-AM-002 | REL-01 | H |
| PERF-09 | BIO-06, BIO-08.03, entrevistas pendientes | REL-01; REL-05 cuando aplique | H |
| PERF-10 | Entrevistas pendientes | REL-01; REL-05 cuando aplique | H |
| PERF-11 | Entrevistas pendientes | REL-01; REL-05 cuando aplique | H |
| PERF-12 | BIO-02.07, BIO-10.07 | REL-01 | H |
| PERF-13 | BIO-06, BIO-09.05, entrevistas pendientes | REL-01; REL-05 cuando aplique | H |
| PERF-14 | BIO-10 | REL-01 | H |
| PERF-15 | Evidencias y validaciones transversales | REL-01; REL-05 cuando aplique | H |


## 5. Trazabilidad histórica: valores y principios

Se conservan las ocho relaciones de PERF-AM-002. Las hipótesis de coherencia entre valores y acciones se mantienen allí como hipótesis, no como demostraciones.

| Origen | Referencia principal | Relación | Nivel |
|---|---|---|---|
| VP-01 | BIO-09.01 | REL-01 | H |
| VP-02 | BIO-09.02 | REL-01 | H |
| VP-03 | BIO-09.03 | REL-01 | H |
| VP-04 | BIO-09.04 | REL-01 | H |
| VP-05 | BIO-09.05 | REL-01 | H |
| VP-06 | BIO-09.06 | REL-01 | H |
| VP-07 | BIO-02.07 | REL-01 | H |
| VP-08 | BIO-09.07 | REL-01 | H |


Especial atención: VP-02 remite a OBS-BIO-34; VP-07 a OBS-BIO-35; VP-05 a OBS-BIO-36 y OBS-BIO-37. Las declaraciones o interpretaciones siguen sujetas a ratificación.

## 6. Relación con mejoras

Las mejoras se relacionan con los componentes indicados en REG-04; no cambian su estado ni implican ejecución.

| Origen | Destino | Relación | Nivel |
|---|---|---|---|
| AM-BIO-01 | BIO-07 | REL-03 | H |
| AM-BIO-02 | BIO-07 | REL-03 | H |
| AM-BIO-03 | BIO-07 | REL-03 | H |
| AM-BIO-04 | BIO-07 | REL-03 | H |
| AM-BIO-05 | BIO-07 | REL-03 | H |
| AM-BIO-06 | Transversal | REL-03 | H |
| MP-01 | PERF-07 | REL-03 | H |
| MP-02 | PERF-08 | REL-03 | H |
| MP-03 | PERF-09 | REL-03 | H |
| MP-04 | PERF-10 | REL-03 | H |
| MP-05 | PERF-11 | REL-03 | H |
| MP-06 | PERF-12 | REL-03 | H |
| MP-07 | PERF-13 | REL-03 | H |
| MP-08 | PERF-14 | REL-03 | H |
| MP-09 | PERF-06 | REL-03 | H |
| MP-10 | PERF-15 | REL-03 | H |


## 7. Plantilla prospectiva

Sin registros prospectivos incorporados a esta versión.

| Origen (FTE, CUE-P, RES-P, INT u otro código existente) | Destino BIO/PERF/VP | Tipo REL | EVI vinculada (si aplica) | OBS/validación (si aplica) | Nivel |
|---|---|---|---|---|---|

Registrar únicamente relaciones reales, utilizando los códigos de pregunta y respuesta completos conforme a LEV-01. Actualizar la matriz cuando se incorpore información o se revise un vínculo; documentar cambios en Git. No guardar originales sensibles en Git.

## 8. Criterios de cierre técnico

| Código | Criterio |
|---|---|
| MIG-61 | Centralizar la matriz en REG-05. |
| MIG-62 | Distinguir trazabilidad histórica y prospectiva. |
| MIG-63 | Preservar identificadores existentes. |
| MIG-64 | No crear identificadores redundantes para vínculos. |
| MIG-65 | Clasificar relaciones con REL-01 a REL-06. |
| MIG-66 | No duplicar contenido o estados de registros especializados. |
| MIG-67 | Sustituir inventarios BIO/PERF por referencias tras verificar conservación. |
| MIG-68 | Distinguir trazabilidad de validación; respetar privacidad y consentimiento. |

Verificación técnica: 5 fuentes históricas (incluye FTE-05 reservado), 20 referencias de evidencia, 38 observaciones (6 cerradas históricamente, 32 pendientes), 6 AM-BIO y 10 MP conservados; 15 referencias PERF y 8 VP trasladadas. No hubo auditoría externa ni validación personal. El cierre de REP-10 queda sujeto a ratificación de DI-14.

## 9. Documentos relacionados

- [REG-01](01-registro-de-fuentes.md)
- [REG-02](02-registro-de-evidencias.md)
- [REG-03](03-registro-de-observaciones.md)
- [REG-04](04-registro-de-mejoras.md)
- [BIO-AM-001](../02-biografia/01-ficha-biografica-asbel-mata.md)
- [PERF-AM-001](../03-perfil/01-perfil-integral-asbel-mata.md)
- [PERF-AM-002](../03-perfil/02-valores-y-principios.md)
- [LEV-01](../04-levantamiento/README.md)
- [GOV-03](../00-gobernanza/03-registro-de-decisiones.md)

## 10. Control de cambios

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0.0 | 23/12/2026 | Matriz inicial histórica y estructura prospectiva; pendiente de ratificación. |
