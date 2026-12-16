# Plataforma de administración electrónica. OrvaTram para el Ayuntamiento de Valdorrego de la Sierra

**Oferta técnica. Licitación pública**

| Dato | Valor |
|---|---|
| Cliente | Ayuntamiento de Valdorrego de la Sierra |
| Sector | Administración local |
| Referencia | OT-2026-019 |
| Versión del documento | 1.0 |
| Fecha | 5 de octubre de 2026 |
| Elaborado por | Aitana Roldós, responsable de administraciones públicas |

## 1. Objeto y contenido del documento

Memoria técnica para el expediente VAL-SER-2026/22, «Plataforma integrada de tramitación electrónica en modalidad de servicio». Responde a los criterios de juicio de valor del anexo IV del pliego, con un máximo de 40 puntos.

> Este documento no contiene precios ni datos evaluables mediante fórmula. Esa información va exclusivamente en el sobre correspondiente.

## 2. Comprensión del problema

Valdorrego tiene 38.500 habitantes y 290 empleados municipales. Su plataforma actual data de 2016, el contrato vence en marzo de 2028 y el fabricante ha anunciado que no la adaptará a más cambios normativos. Los trámites entran por la sede, pero buena parte acaba imprimiéndose porque el flujo interno no está completo.

| Dato | Valor |
|---|---|
| Asientos de registro al año | 47.000, el 61 % electrónicos |
| Expedientes abiertos al año | 12.400 |
| Procedimientos que se quieren digitalizar | 46 |
| Datos a migrar | 312.000 asientos y 84.000 expedientes |
| Sistemas con los que debe convivir | Contabilidad, padrón y gestión tributaria |

En las entrevistas previas publicadas en la consulta al mercado, urbanismo y personal señalaron el mismo problema: no saben qué vence esta semana sin revisar los expedientes de uno en uno.

## 3. Solución técnica

OrvaTram 3.5 en modalidad de servicio, alojado en Azure, región Spain Central, dentro del alcance de nuestra certificación del Esquema Nacional de Seguridad en categoría media.

| Módulo | Nombre | Aplicación en Valdorrego |
|---|---|---|
| TRM-01 | Registro electrónico | 3 oficinas de atención e intercambio por SIR |
| TRM-02 | Expedientes y flujos | 46 procedimientos: 34 adaptados de nuestro catálogo y 12 propios |
| TRM-03 | Sede electrónica | En castellano e inglés, con nivel AA de accesibilidad |
| TRM-04 | Firma y portafirmas | 38 firmantes, también desde el móvil |
| TRM-05 | Notificaciones | Electrónica por Notifica y en papel para quien no esté obligado |
| TRM-06 | Órganos colegiados | Pleno, junta de gobierno y 5 comisiones |
| TRM-07 | Archivo electrónico | Índice electrónico y calendario de conservación |

### 3.1 La bandeja por vencimiento

Es la respuesta directa a lo que pidieron urbanismo y personal. Cada tramitador ve sus expedientes ordenados por fecha límite, calculada con el calendario de inhábiles del municipio. Los que se acercan al silencio administrativo aparecen arriba y avisan también a la jefatura.

### 3.2 Servicios comunes del Estado

Integración con Cl@ve, @firma, SIR, Notifica, Plataforma de Intermediación de Datos, DIR3 y Apodera. El ayuntamiento ya está dado de alta en todos salvo en la Plataforma de Intermediación, cuya autorización hay que solicitar al inicio.

### 3.3 Sistemas municipales

| Sistema | Datos | Mecanismo |
|---|---|---|
| Contabilidad | Terceros, retenciones de crédito, estado de facturas | Servicio web del fabricante |
| Padrón | Consulta de empadronamiento y convivencia | Servicio web del fabricante |
| Gestión tributaria | Liquidaciones de tasas y estado del pago | Servicio web y pasarela actual |

## 4. Cumplimiento del pliego

| Apartado | Requisito | Respuesta | Observación |
|---|---|---|---|
| 3.1 | Certificación ENS de categoría media del servicio | Cumple | Certificado en el sobre administrativo |
| 3.2 | Datos alojados en la Unión Europea | Cumple | España |
| 3.3 | Editor de procedimientos sin programar | Cumple | TRM-02 |
| 3.4 | Intercambio registral SICRES 4.0 | Cumple | Integrado con SIR |
| 3.5 | Accesibilidad según el Real Decreto 1112/2018 | Cumple | WCAG 2.1, nivel AA |
| 3.6 | Videoacta de plenos | Cumple en parte | Se enlaza la grabación del sistema actual. No incluye grabación |
| 3.7 | Devolución de los datos al terminar el contrato | Cumple | Formato de intercambio del ENI, en 30 días |
| 3.8 | Disponibilidad mensual mínima del 99,5 % | Cumple | Compromiso del 99,8 % |

## 5. Migración

1. Carga de prueba en el mes 2, para medir calidad y duración.
2. Carga de validación en el mes 5, revisada por 6 usuarios de distintas áreas.
3. Carga definitiva en un fin de semana sin vencimiento de plazos de convocatorias.

Se migran todos los asientos, los expedientes abiertos como activos y los cerrados en modo consulta. El informe de cuadre compara número de asientos, expedientes y documentos, y la huella digital de cada fichero.

## 6. Plan de trabajo

El plazo es el del pliego, 11 meses. Registro y sede se adelantan al sexto mes para que el cambio más visible no coincida con el de tramitación.

| Fase | Contenido | Meses | Hito |
|---|---|---|---|
| 1 | Análisis, altas en servicios y carga de prueba | 1 y 2 | Plan definitivo aprobado |
| 2 | Registro, firma, notificaciones y sede | 2 a 6 | Registro y sede en servicio |
| 3 | Primer grupo: 20 procedimientos | 4 a 7 | Urbanismo, personal y subvenciones |
| 4 | Segundo grupo: 26 procedimientos | 7 a 10 | 46 procedimientos en servicio |
| 5 | Órganos colegiados y archivo | 8 a 10 | Primer pleno con OrvaTram |
| 6 | Recepción | 11 | Acta de recepción |

### 6.1 Dedicación del equipo

| Fase | Perfil | Jornadas |
|---|---|---|
| Análisis y diseño | Consultor | 24 |
| Modelado de 46 procedimientos | Consultor | 69 |
| Configuración del resto de módulos | Consultor | 64 |
| Migración de datos | Desarrollador | 32 |
| Integración con 3 sistemas municipales | Desarrollador | 30 |
| Pruebas y arranque | Consultor | 17 |
| Formación | Formador | 12 |
| Dirección del proyecto | Jefe de proyecto | 30 |
| Total |  | 278 |

## 7. Formación y acompañamiento al cambio

- 20 personas de referencia, dos por área, que participan desde las pruebas.
- Sesiones de 2 horas por procedimiento y no por módulo. A quien tramita licencias se le enseña a tramitar una licencia.
- Guías de una página para la oficina de atención.
- Dos personas de Orvantia en el ayuntamiento durante las dos semanas siguientes a cada arranque.

## 8. Riesgos

| Riesgo | Nivel | Qué haremos |
|---|---|---|
| Calidad de los datos del proveedor saliente | Alto | Carga de prueba en el mes 2 y petición formal de datos el primer día |
| Autorización en la Plataforma de Intermediación | Medio | Solicitud en la primera semana. Mientras tanto se aporta el documento |
| Servicios web de terceros sin documentar | Medio | Reunión con los 3 fabricantes en el primer mes |
| Elecciones municipales de mayo de 2027 | Medio | Ningún arranque en las 4 semanas anteriores ni posteriores |

## Ficha interna de archivo

> Uso interno de Orvantia. Esta ficha se añadió al archivar la oferta y no forma parte del documento entregado al cliente.

| Dato | Valor |
|---|---|
| Resultado | Pendiente. Abierto el sobre técnico el 19 de noviembre de 2026, con 34,5 puntos sobre 40 (la mejor de cuatro ofertas). Falta la valoración económica |
| Importe ofertado | 198.700,00 € de implantación y 41.200,00 € al año de servicio, sin IVA |
| Productos | OrvaTram 3.5 |
| Jornadas ofertadas | 278 |
| Puntos perdidos | 3 por videoacta y 2,5 por falta de detalle en el plan de devolución del servicio |
| Lecciones hasta ahora | Citar las entrevistas publicadas en la consulta al mercado gustó a la mesa. El plan de devolución necesita un apartado propio y no una línea en una tabla |
| Reutilizable | Formación por procedimiento y plan de migración en tres cargas. No citar como referencia hasta que se adjudique |
