---
name: indice
description: "Índice de los 49 formularios de Gananciales, regímenes económicos y parejas de hecho — Escritos de trámite, Comunicaciones y cartas y Actas, estatutos y escrituras. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Gananciales, regímenes económicos y parejas de hecho — Escritos de trámite, Comunicaciones y cartas y Actas, estatutos y escrituras: índice de formularios

> Plugin `formularios-gananciales-y-parejas-de-hecho-escritos-y-documentos` · 49 formularios · normativa revisada el 25-11-2026.

## Qué es

Para la economía de la familia: capitulaciones matrimoniales, régimen de gananciales y de separación de bienes, inventario y liquidación de la sociedad de gananciales, compensación económica, parejas de hecho y estables (también forales) y donaciones entre cónyuges.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-gananciales-y-parejas-de-hecho-escritos-y-documentos:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-gananciales-y-parejas-de-hecho`: Demandas y solicitudes y Contestaciones y oposiciones
- `formularios-gananciales-y-parejas-de-hecho-contratos`: Contratos y pactos

### Estatutos, actas, certificaciones y escrituras (21)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0012 | Acta final de mediación familiar con acuerdo de una pareja de hecho con hijos menores | `acta-final-mediacion-familiar-acuerdo-pareja-hecho-civ-0012` |
| CIV-0065 | Escritura de capitulaciones posteriores al matrimonio que adoptan la sociedad de gananciales | `escritura-capitulaciones-posteriores-matrimonio-civ-0065` |
| CIV-0133 | Escritura de aportación de un bien a la sociedad de gananciales | `escritura-aportacion-bien-sociedad-gananciales-civ-0133` |
| CIV-0134 | Escritura de cese de proindivisión y adjudicación entre cónyuges en separación de bienes | `escritura-cese-proindivision-adjudicacion-entre-civ-0134` |
| CIV-0197 | Escritura de extinción de pareja de hecho según el Derecho vasco | `escritura-extincion-pareja-hecho-segun-derecho-vasco-civ-0197` |
| CIV-0198 | Escritura de constitución de pareja de hecho según el Derecho vasco | `escritura-constitucion-pareja-hecho-segun-derecho-vasco-civ-0198` |
| CIV-0199 | Escritura de constitución de unión de hecho según el Derecho de Madrid | `escritura-constitucion-union-hecho-segun-derecho-madrid-civ-0199` |
| CIV-0200 | Escritura de constitución de pareja de hecho según el Derecho de Extremadura | `escritura-constitucion-pareja-hecho-segun-derecho-civ-0200` |
| CIV-0201 | Escritura de constitución de pareja de hecho según el Derecho de Canarias | `escritura-constitucion-pareja-hecho-segun-derecho-civ-0201` |
| CIV-0202 | Escritura de constitución de pareja estable según el Derecho de Asturias | `escritura-constitucion-pareja-estable-segun-derecho-civ-0202` |
| CIV-0203 | Escritura de constitución de pareja de hecho según el Derecho de Andalucía | `escritura-constitucion-pareja-hecho-segun-derecho-civ-0203` |
| CIV-0204 | Escritura de constitución de pareja estable no casada según el Derecho aragonés | `escritura-constitucion-pareja-estable-no-casada-segun-civ-0204` |
| CIV-0205 | Escritura de constitución de unión de hecho según el Derecho valenciano | `escritura-constitucion-union-hecho-segun-derecho-civ-0205` |
| CIV-0206 | Escritura de extinción de pareja estable según el Derecho catalán | `escritura-extincion-pareja-estable-segun-derecho-civ-0206` |
| CIV-0207 | Escritura de constitución de pareja estable según el Derecho catalán | `escritura-constitucion-pareja-estable-segun-derecho-civ-0207` |
| CIV-0208 | Escritura de capítulos matrimoniales según el Derecho catalán | `escritura-capitulos-matrimoniales-segun-derecho-catalan-civ-0208` |
| CIV-0209 | Escritura de capítulos matrimoniales según el Derecho aragonés | `escritura-capitulos-matrimoniales-segun-derecho-civ-0209` |
| CIV-0212 | Escritura de capitulaciones matrimoniales con régimen de participación | `escritura-capitulaciones-matrimoniales-regimen-civ-0212` |
| CIV-0216 | Escritura de capitulaciones matrimoniales con reconciliación de los cónyuges | `escritura-capitulaciones-matrimoniales-reconciliacion-civ-0216` |
| CIV-0221 | Escritura de poder para vender bienes gananciales | `escritura-poder-vender-bienes-gananciales-civ-0221` |
| CIV-0225 | Escritura de ratificación de la venta de bienes gananciales | `escritura-ratificacion-venta-bienes-gananciales-civ-0225` |
### Comunicaciones, requerimientos y cartas (14)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0076 | Solicitud de inventario en la liquidación del régimen económico matrimonial (Derecho catalán) | `solicitud-inventario-liquidacion-regimen-economico-civ-0076` |
| CIV-0106 | Solicitud de liquidación del régimen de participación y propuesta de liquidación (Derecho catalán) | `solicitud-liquidacion-regimen-participacion-propuesta-civ-0106` |
| CIV-0238 | Solicitud de inventario en la liquidación del régimen matrimonial (comunicación foral vasca) | `solicitud-inventario-liquidacion-regimen-matrimonial-civ-0238` |
| CIV-0242 | Solicitud y propuesta de liquidación del régimen matrimonial por un cónyuge (foral vasca) | `solicitud-propuesta-liquidacion-regimen-matrimonial-civ-0242` |
| CIV-0243 | Solicitud de inventario en la liquidación de la sociedad de conquistas (Derecho foral navarro) | `solicitud-inventario-liquidacion-sociedad-conquistas-civ-0243` |
| CIV-0244 | Solicitud y propuesta de liquidación del régimen matrimonial por un cónyuge (conquistas, Navarra) | `solicitud-propuesta-liquidacion-regimen-matrimonial-civ-0244` |
| CIV-0245 | Solicitud y propuesta de liquidación del régimen matrimonial por un cónyuge (Derecho foral aragonés) | `solicitud-propuesta-liquidacion-regimen-matrimonial-civ-0245` |
| CIV-0259 | Solicitud de liquidación del régimen económico matrimonial por uno de los cónyuges | `solicitud-liquidacion-regimen-economico-matrimonial-civ-0259` |
| CIV-0308 | Solicitud de liquidación del régimen económico matrimonial de participación | `solicitud-liquidacion-regimen-economico-matrimonial-civ-0308` |
| CIV-0312 | Solicitud de liquidación de la sociedad de gananciales con propuesta de liquidación | `solicitud-liquidacion-sociedad-gananciales-propuesta-civ-0312` |
| CIV-0314 | Solicitud de formar inventario para liquidar el régimen económico matrimonial | `solicitud-formar-inventario-liquidar-regimen-economico-civ-0314` |
| CIV-2230 | Solicitud de medida cautelar previa de alimentos para el hijo menor tras romperse la pareja de hecho | `solicitud-medida-cautelar-previa-alimentos-hijo-menor-civ-2230` |
| CIV-2231 | Solicitud por otrosí de medida cautelar sobre la custodia del hijo tras romperse la pareja de hecho | `solicitud-otrosi-medida-cautelar-sobre-custodia-hijo-civ-2231` |
| CIV-2256 | Solicitud de un cónyuge para liquidar judicialmente la sociedad de gananciales | `solicitud-conyuge-liquidar-judicialmente-sociedad-civ-2256` |
### Escritos de trámite y otros (14)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0087 | Liquidación del régimen económico-matrimonial de mutuo acuerdo (solicitud) | `liquidacion-regimen-economico-matrimonial-mutuo-civ-0087` |
| CIV-0107 | Propuesta de inventario para reclamar la compensación por razón de trabajo (Derecho catalán) | `propuesta-inventario-reclamar-compensacion-razon-civ-0107` |
| CIV-0132 | Nota de inscripción registral de la compraventa para la sociedad de gananciales | `nota-inscripcion-registral-compraventa-sociedad-civ-0132` |
| CIV-0256 | Propuesta de liquidación del régimen económico matrimonial de participación | `propuesta-liquidacion-regimen-economico-matrimonial-civ-0256` |
| CIV-0282 | Cuaderno particional de la sociedad de gananciales disuelta, elaborado por el contador-partidor | `cuaderno-particional-sociedad-gananciales-disuelta-civ-0282` |
| CIV-0315 | Formación de inventario sin controversia (acta) | `formacion-inventario-sin-controversia-acta-civ-0315` |
| CIV-0365 | Capitulaciones matrimoniales posteriores al matrimonio que modifican el régimen económico (Bizkaia) | `capitulaciones-matrimoniales-posteriores-matrimonio-civ-0365` |
| CIV-0366 | Capitulaciones matrimoniales otorgadas ante notario antes del matrimonio | `capitulaciones-matrimoniales-otorgadas-ante-notario-civ-0366` |
| CIV-2261 | Propuesta de liquidación de los gananciales que acompaña a la solicitud de liquidación | `propuesta-liquidacion-gananciales-acompana-solicitud-civ-2261` |
| CIV-2262 | Propuesta de inventario de los gananciales que acompaña a la solicitud de formación de inventario | `propuesta-inventario-gananciales-acompana-solicitud-civ-2262` |
| CIV-2265 | Otrosí de la demanda matrimonial que pide la formación de inventario de la comunidad | `otrosi-demanda-matrimonial-pide-formacion-inventario-civ-2265` |
| CIV-2303 | Capitulaciones tras el matrimonio que sustituyen el régimen por el de comunidad universal de bienes | `capitulaciones-tras-matrimonio-sustituyen-regimen-civ-2303` |
| CIV-2304 | Capitulaciones que cambian el régimen y disuelven la sociedad de gananciales sin liquidarla | `capitulaciones-cambian-regimen-disuelven-sociedad-civ-2304` |
| CIV-2308 | Capitulaciones que cambian el régimen y disuelven y liquidan la sociedad de gananciales | `capitulaciones-cambian-regimen-disuelven-liquidan-civ-2308` |
