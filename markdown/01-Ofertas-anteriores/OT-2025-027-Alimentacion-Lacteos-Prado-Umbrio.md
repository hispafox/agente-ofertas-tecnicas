# Fabricación, trazabilidad y almacén en queserías. OrvaMES y OrvaLog para dos centros de producción

**Oferta técnica**

| Dato | Valor |
|---|---|
| Cliente | Lácteos Prado Umbrío, S. Coop. |
| Sector | Alimentación, industria láctea |
| Referencia | OT-2025-027 |
| Versión del documento | 1.0 |
| Fecha | 30 de junio de 2025 |
| Validez de la oferta | 45 días |
| Elaborado por | Nuria Lasheras, consultora sénior |

## 1. Resumen

Prado Umbrío elabora queso curado y fresco en dos queserías. Las recetas están en un cuaderno, los lotes en Excel y las cámaras de maduración en la memoria de tres personas, una de las cuales se jubila en 2026.

Proponemos OrvaMES 8.1 para recetas, lotes y trazabilidad, y OrvaLog 7.0 para cámaras y expedición, integrados con Sage X3. El plazo completo es de 34 semanas.

## 2. Situación de partida

- 6 líneas: 2 de cuajado y moldeo, 2 de envasado de fresco y 2 de corte y envasado de curado.
- 41 recetas y 118 referencias de venta. La leche varía cada día en grasa y proteína, y el maestro quesero corrige a mano.
- 11 cámaras de maduración con 5.400 ubicaciones, todas en la quesería principal. La segunda envía allí su producción.
- En el último simulacro de retirada se tardó 9 horas en localizar todos los envíos de un lote.
- Sage X3 para pedidos, compras y costes. Laboratorio con su propio sistema (LIMS).
- Campaña alta entre el 15 de octubre y el 5 de enero.

## 3. Solución propuesta

| Módulo | Nombre | Aplicación en Prado Umbrío |
|---|---|---|
| MES-01 | Órdenes y secuenciación | Plan diario por cuba y por línea |
| MES-02 | Captura de planta | Contadores en envasado, declaración manual en cuajado |
| MES-03 | OEE y paradas | Solo en las 4 líneas de envasado |
| MES-05 | Trazabilidad y genealogía | De la cisterna de leche al palé expedido |
| MES-06 | Recetas y lotes | 41 recetas con versión y corrección por grasa y proteína |
| LOG-01 | Maestro y ubicaciones | 11 cámaras, 5.400 ubicaciones |
| LOG-02 | Entradas y recepción | Entrada de piezas a maduración y de producto terminado |
| LOG-03 | Preparación y expedición | Pedidos por ruta |
| LOG-04 | Inventario | Recuento cíclico por cámara |
| LOG-05 | Frío y caducidades | FEFO, temperatura de cámara y tareas de volteo |
| LOG-06 | Radiofrecuencia | 18 terminales |

### 3.1 Corrección de recetas

El laboratorio mide grasa y proteína de cada cisterna. OrvaMES lee el resultado del LIMS por fichero y propone la cantidad de cuajo y de fermento según la regla que el maestro quesero defina. Él confirma o modifica, y queda registrado el motivo. Es una forma de conservar su criterio antes de que se jubile.

### 3.2 Trazabilidad

La genealogía enlaza cisternas, cuba, lote de cuajado, piezas, cámara, corte y palé. Cubre la exigencia de trazabilidad del artículo 18 del Reglamento (CE) 178/2002 y reduce un simulacro de retirada de horas a minutos. Los puntos críticos del plan APPCC se registran como controles de receta.

## 4. Arquitectura e integración

- Un servidor de aplicación y otro de base de datos compartidos por los dos productos, en la quesería principal.
- 2 pasarelas, una por quesería, y enlace entre centros por la VPN existente.
- Sage X3 mediante tablas intermedias en SQL. No es un conector estándar: se desarrolla para el proyecto y lo comparten OrvaMES y OrvaLog.
- Sondas de las 11 cámaras por Modbus TCP.

## 5. Alcance

### 5.1 Incluido

- Análisis, configuración de los 11 módulos, integración, carga de 41 recetas, pruebas y formación.
- 18 terminales, 6 puestos táctiles de acero inoxidable IP66 y 2 pasarelas.

### 5.2 No incluido

- Módulo MES-04: los controles analíticos siguen en el LIMS.
- Mejora de la wifi en las cámaras.
- Cambios en Sage X3, a cargo de su distribuidor.

## 6. Plan de trabajo

| Fase | Contenido | Semanas | Hito |
|---|---|---|---|
| 1 | Análisis en las dos queserías | 1 a 6 | Diseño aprobado |
| 2 | Integración con Sage X3 | 5 a 14 | Órdenes y pedidos en pruebas |
| 3 | Configuración y pruebas de recetas, lotes y trazabilidad, sin tocar producción durante la campaña | 7 a 18 | Pruebas con usuarios superadas |
| 4 | Arranque de OrvaMES en las dos queserías | 19 a 23 | Quesería principal en servicio, semana 20 |
| 5 | Cámaras y expedición | 20 a 32 | Almacén en servicio |
| 6 | Cierre | 33 y 34 | Simulacro de retirada superado |

Con inicio en septiembre de 2025, la quesería principal entraría en servicio en enero de 2026. No recomendamos arrancar en plena campaña.

### 6.1 Esfuerzo

| Fase | Perfil | Jornadas |
|---|---|---|
| Análisis y diseño | Consultor | 22 |
| Configuración de OrvaMES | Consultor | 42 |
| Conexión de 6 líneas | Técnico de campo | 15 |
| Integración con Sage X3 | Desarrollador | 28 |
| Configuración de OrvaLog | Consultor | 59 |
| Pruebas y arranque | Consultor | 28 |
| Formación | Formador | 13 |
| Dirección del proyecto | Jefe de proyecto | 25 |
| Total |  | 232 |

## 7. Riesgos

| Riesgo | Nivel | Qué haremos |
|---|---|---|
| El conocimiento de recetas depende de una persona | Alto | Sesiones con el maestro quesero en las semanas 2 a 8 |
| Conector con Sage X3 sin precedentes | Alto | Prueba de intercambio en la semana 6 |
| Humedad y limpieza con agua a presión | Medio | Equipos IP66 y prueba de un puesto durante un mes |

## 8. Referencias

- Troquelados Valdemira: OrvaMES en 14 líneas, con trazabilidad completa.
- Frigoríficos Nortemar: OrvaLog en dos centros de congelado con 21.000 ubicaciones.

## 9. Valoración económica

| Concepto | Unidades | Precio unitario | Importe |
|---|---|---|---|
| Licencia base OrvaMES (MES-01 y MES-02) | 1 | 20.000,00 € | 20.000,00 € |
| Módulo MES-03 OEE y paradas | 1 | 5.600,00 € | 5.600,00 € |
| Módulo MES-05 Trazabilidad y genealogía | 1 | 8.500,00 € | 8.500,00 € |
| Módulo MES-06 Recetas y lotes | 1 | 9.800,00 € | 9.800,00 € |
| Licencia por línea conectada | 6 | 1.570,00 € | 9.420,00 € |
| Licencia base OrvaLog (LOG-01) | 1 | 17.600,00 € | 17.600,00 € |
| Módulo LOG-02 Entradas y recepción | 1 | 5.300,00 € | 5.300,00 € |
| Módulo LOG-03 Preparación y expedición | 1 | 8.900,00 € | 8.900,00 € |
| Módulo LOG-04 Inventario | 1 | 4.000,00 € | 4.000,00 € |
| Módulo LOG-05 Frío y caducidades | 1 | 6.400,00 € | 6.400,00 € |
| Módulo LOG-06 Radiofrecuencia | 1 | 5.900,00 € | 5.900,00 € |
| Licencia por terminal | 18 | 250,00 € | 4.500,00 € |
| Pasarela de planta | 2 | 1.780,00 € | 3.560,00 € |
| Puesto táctil de acero inoxidable IP66 | 6 | 2.450,00 € | 14.700,00 € |
| Terminal de radiofrecuencia | 18 | 1.020,00 € | 18.360,00 € |
| Servicios de implantación (232 jornadas, según el plan de trabajo) | 1 | 117.095,00 € | 117.095,00 € |
| Total del proyecto, IVA no incluido |  |  | 259.635,00 € |

El mantenimiento anual en nivel Estándar cuesta **19.065,60 €** (el 18 % de 105.920,00 € en licencias) y se factura aparte, por años completos, desde la aceptación definitiva.

Forma de pago: 30 % a la firma, 35 % con la quesería principal en servicio, 25 % con el almacén en servicio y 10 % a la aceptación definitiva.

## Ficha interna de archivo

> Uso interno de Orvantia. Esta ficha se añadió al archivar la oferta y no forma parte del documento entregado al cliente.

| Dato | Valor |
|---|---|
| Resultado | Perdida. Comunicado el 31 de julio de 2025 |
| Importe ofertado | 259.635,00 € |
| Productos | OrvaMES 8.1 y OrvaLog 7.0 |
| Jornadas ofertadas | 232 |
| Motivo del resultado | El plazo. La cooperativa necesitaba trazabilidad antes de una auditoría de cliente en noviembre de 2025 y eligió una herramienta en la nube implantada en 14 semanas, con menos funciones |
| Lo mejor valorado | El registro del criterio del maestro quesero |
| Lecciones | La fecha de la auditoría se mencionó en la segunda reunión y no la recogimos en la oferta. Había que proponer una primera fase de 12 a 14 semanas solo con MES-01, MES-02, MES-05 y MES-06 en la quesería principal, y dejar OrvaLog para después de campaña |
| Reutilizable | Apartados de corrección de recetas y de trazabilidad alimentaria. No reutilizar el plan de trabajo |
| Seguimiento | Volver a contactar en el primer trimestre de 2027 para la parte de almacén, que el adjudicatario no cubre |
