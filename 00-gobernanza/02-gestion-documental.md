# Gestión documental

## 0. Control documental

| Campo | Valor |
|---|---|
| Código | GOV-02 |
| Versión | 1.0.0 |
| Estado | Aprobado |
| Fecha | 23/12/2026 |
| Fecha de aprobación | 23/12/2026 |
| Clasificación | Uso interno |
| Documento rector | GOV-01 |
| Decisión asociada | DI-09 |

## 1. Propósito

Establecer las convenciones, estándares y procedimientos para la creación, organización, mantenimiento, revisión y evolución de los documentos del repositorio `asbel-mata-perfil`.

## 2. Principios de gestión documental

La gestión documental se fundamenta en los principios PD-01 a PD-09 establecidos en GOV-01 y en los siguientes criterios operativos:

- Fuente única de información.
- Separación de responsabilidades documentales.
- Simplicidad y mantenibilidad.
- Trazabilidad bidireccional.
- Conservación de las respuestas originales.
- Control de versiones.
- Validación progresiva.
- Minimización de datos personales.

## 3. Convenciones de nomenclatura

### 3.1. Carpetas

- Utilizar letras minúsculas.
- Separar palabras mediante guiones.
- Evitar espacios, tildes y caracteres especiales.
- Utilizar prefijos numéricos de dos dígitos cuando exista un orden lógico.

Ejemplo: `04-levantamiento/01-cuestionarios/`

### 3.2. Archivos

- Utilizar nombres descriptivos y estables.
- Emplear minúsculas y guiones.
- Utilizar la extensión `.md` para documentos Markdown.
- No incorporar el número de versión en el nombre del archivo.
- Evitar sufijos como `final`, `definitivo`, `nuevo` o `copia`.

Ejemplo: `01-ficha-biografica-asbel-mata.md`

### 3.3. Documentos de levantamiento

Los cuestionarios, respuestas y entrevistas utilizarán su identificador como prefijo.

- `cue-001-experiencias-personales.md`
- `res-001-experiencias-personales.md`
- `cue-002-valores-y-principios.md`
- `res-002-valores-y-principios.md`
- `int-001-entrevista-biografica.md`

## 4. Identificadores documentales

Cada elemento documental deberá contar con un identificador único y estable dentro de su categoría.

| Prefijo | Categoría | Ejemplo |
|---|---|---|
| GOV | Gobernanza | GOV-01 |
| DI | Decisiones | DI-09 |
| PD | Principios documentales | PD-01 |
| IDN | Identidad | IDN-01 |
| BIO | Componentes biográficos | BIO-02.07 |
| PERF | Componentes del perfil | PERF-01 |
| CUE | Cuestionarios | CUE-001 |
| RES | Respuestas | RES-001 |
| INT | Entrevistas | INT-001 |
| FTE | Fuentes | FTE-01 |
| EVI | Evidencias | EVI-BIO-08.01 |
| OBS | Observaciones | OBS-BIO-01 |
| AM | Acciones de mejora | AM-BIO-01 |
| MP | Mejoras del perfil | MP-01 |
| VAL | Validaciones | VAL-001 |
| ENT | Entregables | ENT-01 |
| PLT | Plantillas | PLT-01 |

### 4.1. Reglas de identificación

- Los identificadores no deberán reutilizarse.
- No deberán modificarse por cambios de ubicación o nombre de archivo.
- Se conservarán los identificadores previamente establecidos.
- Los componentes podrán utilizar numeración jerárquica.
- La numeración no representa necesariamente prioridad.
- Los elementos descartados conservarán su identificador y estado histórico.

## 5. Estructura estándar de documentos

Los documentos principales deberán contener, según corresponda:

1. Título.
2. Control documental.
3. Propósito.
4. Alcance.
5. Contenido principal.
6. Fuentes y evidencias.
7. Observaciones pendientes.
8. Documentos relacionados.
9. Control de cambios.

La estructura podrá simplificarse según la naturaleza del documento.

### 5.1. Control documental

| Campo | Obligatoriedad |
|---|---|
| Código | Obligatorio |
| Versión | Obligatorio |
| Estado | Obligatorio |
| Fecha de creación | Obligatorio |
| Fecha de actualización | Cuando corresponda |
| Fecha de aprobación | Cuando corresponda |
| Clasificación | Obligatorio |
| Responsable | Cuando corresponda |
| Decisión asociada | Cuando corresponda |

Se utilizará una tabla Markdown como formato estándar de control documental.

## 6. Versionamiento documental

Se aplicará un esquema de versionamiento semántico adaptado a documentos: `MAJOR.MINOR.PATCH`.

| Componente | Aplicación | Ejemplo |
|---|---|---|
| MAJOR | Cambio sustancial del alcance, estructura conceptual o interpretación consolidada. | 1.0.0 → 2.0.0 |
| MINOR | Incorporación de información, componentes o evidencias sin alterar el propósito principal. | 1.0.0 → 1.1.0 |
| PATCH | Correcciones menores de redacción, formato o referencias que no modifican el significado. | 1.0.0 → 1.0.1 |

### 6.1. Reglas de versionamiento

- Las versiones `0.x.x` podrán utilizarse durante la elaboración inicial.
- La versión `1.0.0` representa la primera versión consolidada.
- Una versión consolidada puede contener observaciones pendientes.
- El número de versión no sustituye el estado documental.
- Los cambios deberán registrarse en el historial del documento.
- Git conservará el historial de modificaciones.
- No se crearán copias independientes por cada versión.

## 7. Estados documentales

| Estado | Descripción |
|---|---|
| Borrador | Documento en elaboración. |
| Propuesto | Documento presentado para revisión. |
| En revisión | Documento sometido a evaluación. |
| Aprobado | Documento aceptado para su versión y alcance. |
| Obsoleto | Documento sustituido o que ha perdido vigencia. |

### 7.1. Estados de validación de información

La aprobación de un documento no implica que toda su información esté verificada.

| Estado | Descripción |
|---|---|
| Pendiente | Información aún no contrastada. |
| Confirmado | Información ratificada por la fuente correspondiente. |
| Verificado | Información contrastada mediante evidencia adecuada. |
| En observación | Información incompleta, inconsistente o ambigua. |
| Descartado | Información retirada por falta de sustento o corrección posterior. |

## 8. Naturaleza de la información

| Código | Tipo | Descripción |
|---|---|---|
| HE | Hecho | Acontecimiento o dato susceptible de comprobación. |
| DE | Declaración | Información expresada directamente por una persona. |
| IN | Interpretación | Análisis derivado de información disponible. |
| HI | Hipótesis | Suposición pendiente de contrastación. |

Una interpretación no deberá presentarse como un hecho.

Las hipótesis relacionadas con características personales, valores o liderazgo deberán contar con sustento identificable y mantenerse como provisionales hasta su validación.

## 9. Gestión de fuentes

Cada fuente deberá registrarse en `05-registros/01-registro-de-fuentes.md`.

### 9.1. Tipos de fuentes

| Código | Tipo |
|---|---|
| TF-01 | Declaración directa de Asbel Mata. |
| TF-02 | Documento personal o profesional. |
| TF-03 | Registro institucional u oficial. |
| TF-04 | Declaración de terceros. |
| TF-05 | Registro fotográfico o audiovisual. |
| TF-06 | Publicación o fuente abierta. |

### 9.2. Información mínima

- Identificador.
- Denominación.
- Tipo de fuente.
- Origen.
- Fecha de emisión o declaración, si se conoce.
- Fecha de obtención.
- Ubicación o referencia.
- Clasificación de privacidad.
- Observaciones.

El tipo de fuente no determina automáticamente su confiabilidad. Su valor dependerá de la afirmación que se pretenda sustentar.

## 10. Gestión de evidencias

Las evidencias deberán registrarse en `05-registros/02-registro-de-evidencias.md`.

Cada evidencia deberá identificar:

- Código.
- Descripción.
- Fuente asociada.
- Componente documental relacionado.
- Ubicación de almacenamiento.
- Estado de verificación.
- Restricciones de acceso.
- Observaciones.

### 10.1. Almacenamiento

Los documentos originales que contengan información personal o privada deberán conservarse en un almacenamiento externo de acceso restringido.

El repositorio contendrá únicamente las referencias y extractos necesarios y autorizados.

No deberán incorporarse documentos de identidad, certificados completos, conversaciones privadas, datos de contacto u otros archivos sensibles sin una justificación y autorización específicas.

## 11. Gestión del levantamiento de información

El levantamiento se organizará mediante cuestionarios, respuestas y entrevistas.

### 11.1. Cuestionarios

Cada cuestionario deberá identificar:

- Código.
- Objetivo.
- Componentes relacionados.
- Fecha de elaboración.
- Preguntas identificadas individualmente.
- Estado de aplicación.

Ejemplo de pregunta: `CUE-001-P03`.

### 11.2. Respuestas

Las respuestas deberán conservar:

- Identificador.
- Cuestionario asociado.
- Pregunta relacionada.
- Fecha de respuesta.
- Fuente.
- Medio de obtención.
- Respuesta original autorizada.
- Aclaraciones posteriores.
- Observaciones.

Ejemplo de respuesta: `RES-001-P03`.

### 11.3. Conservación de respuestas originales

Las respuestas originales no deberán sobrescribirse para incorporar interpretaciones o aclaraciones.

Las correcciones de transcripción deberán quedar registradas.

Las aclaraciones posteriores deberán identificarse y vincularse con la respuesta correspondiente.

La conservación estará sujeta a las autorizaciones y obligaciones de protección de datos aplicables.

## 12. Gestión de observaciones

Las observaciones deberán registrarse en `05-registros/03-registro-de-observaciones.md`.

### 12.1. Tipos de observaciones

| Código | Tipo |
|---|---|
| TO-01 | Información faltante. |
| TO-02 | Inconsistencia. |
| TO-03 | Ambigüedad. |
| TO-04 | Evidencia pendiente. |
| TO-05 | Validación pendiente. |
| TO-06 | Corrección documental. |

### 12.2. Estados

- Pendiente.
- En atención.
- Resuelta.
- Cerrada.
- Descartada.

Una observación resuelta podrá cerrarse cuando se haya registrado su resultado y actualizado el documento correspondiente.

### 12.3. Información mínima

- Identificador.
- Componente afectado.
- Descripción.
- Tipo.
- Acción requerida.
- Estado.
- Fecha de registro.
- Resultado de atención.
- Evidencia o referencia de cierre.

## 13. Gestión de mejoras

Las mejoras deberán registrarse en `05-registros/04-registro-de-mejoras.md`.

Se distinguirán de las observaciones:

- Una observación identifica una brecha, inconsistencia o necesidad de validación.
- Una mejora propone ampliar, profundizar u optimizar la documentación existente.

Las mejoras deberán identificar su objetivo, alcance, componentes relacionados, prioridad, estado y versión objetivo, cuando corresponda.

## 14. Trazabilidad documental

La trazabilidad deberá permitir identificar el origen de las afirmaciones relevantes y los documentos derivados de una fuente.

Ejemplo de relación:

`CUE-001-P03 → RES-001-P03 → FTE-02 → BIO-02.07 → PERF-AM-001`

Cuando exista evidencia adicional, se incorporará su identificador a la relación.

La matriz de trazabilidad deberá mantenerse en `05-registros/05-matriz-de-trazabilidad.md`.

## 15. Clasificación y privacidad

| Clasificación | Descripción |
|---|---|
| Pública | Información autorizada para difusión pública. |
| Uso interno | Información destinada al trabajo documental autorizado. |
| Restringida | Información personal o privada con acceso limitado. |

La clasificación predeterminada será de uso interno.

La información restringida deberá almacenarse fuera del repositorio cuando no sea necesario incorporarla.

La visibilidad privada del repositorio y las reglas de `.gitignore` no sustituyen los controles de acceso, las autorizaciones ni las medidas de seguridad.

## 16. Flujo de trabajo documental

El flujo general comprenderá:

1. Identificación de la necesidad documental.
2. Levantamiento de información.
3. Registro de fuentes y evidencias.
4. Elaboración o actualización del documento.
5. Identificación de observaciones.
6. Revisión.
7. Validación y aprobación.
8. Registro de cambios.
9. Incorporación al repositorio.

Las observaciones pendientes no impedirán necesariamente aprobar una versión preliminar o consolidada, siempre que sus limitaciones sean explícitas.

## 17. Control de versiones mediante Git

### 17.1. Ramas

| Rama | Propósito |
|---|---|
| `main` | Documentación consolidada y aceptada para incorporación. |
| `docs/*` | Elaboración o ampliación documental. |
| `fix/*` | Correcciones documentales. |

El uso de ramas adicionales será opcional para cambios menores.

### 17.2. Convención de commits

Se utilizará el formato: `tipo(alcance): descripción`.

| Tipo | Aplicación |
|---|---|
| docs | Creación o actualización documental. |
| fix | Corrección de información o referencias. |
| chore | Mantenimiento del repositorio. |
| refactor | Reorganización sin alterar el significado. |

Ejemplos:

- `docs(gobernanza): aprobar gestión documental GOV-02`
- `docs(biografia): incorporar respuestas BIO-02.07`
- `fix(biografia): corregir fecha de formación académica`
- `docs(registros): actualizar observaciones pendientes`

## 18. Gestión de cambios

Cada documento principal deberá mantener un historial de cambios.

El archivo raíz `CHANGELOG.md` registrará los cambios relevantes del repositorio en su conjunto.

No será necesario registrar en el CHANGELOG cada corrección menor de formato.

## 19. Responsabilidades

| Rol | Responsabilidad |
|---|---|
| Responsable documental | Organizar, consolidar y mantener la documentación. |
| Fuente principal | Proporcionar y aclarar información personal y profesional. |
| Revisor | Evaluar consistencia, claridad y trazabilidad. |
| Aprobador | Autorizar la consolidación de versiones según sus competencias. |

Una persona podrá asumir más de un rol.

La aprobación documental no sustituye el consentimiento de Asbel para utilizar o divulgar su información personal.

## 20. Criterios de cumplimiento

Un documento cumple el estándar de gestión documental cuando:

- Posee un identificador estable.
- Utiliza la nomenclatura establecida.
- Cuenta con control documental.
- Identifica las fuentes relevantes.
- Registra las observaciones pendientes.
- Distingue hechos, declaraciones e interpretaciones.
- Respeta las restricciones de privacidad.
- Mantiene trazabilidad suficiente.
- Registra sus cambios y estado de aprobación.

## 21. Documentos relacionados

- GOV-01 — Propósito y alcance.
- GOV-03 — Registro de decisiones.
- Registro de fuentes.
- Registro de evidencias.
- Registro de observaciones.
- Registro de mejoras.
- Matriz de trazabilidad.
- Plantillas documentales.

## 22. Control de cambios

| Versión | Fecha | Descripción |
|---|---|---|
| 1.0.0 | 23/12/2026 | Elaboración y aprobación de la primera versión de gestión documental. |
