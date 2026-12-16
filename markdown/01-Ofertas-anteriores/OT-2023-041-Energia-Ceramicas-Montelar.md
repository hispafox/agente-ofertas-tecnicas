# Sistema de gestión energética. OrvaGrid como soporte de la certificación ISO 50001

**Oferta técnica**

| Dato | Valor |
|---|---|
| Cliente | Cerámicas Montelar, S.L. |
| Sector | Energía, industria cerámica |
| Referencia | OT-2023-041 |
| Versión del documento | 1.0 |
| Fecha | 27 de noviembre de 2023 |
| Validez de la oferta | 45 días |
| Elaborado por | Carlos Adell, consultor de energía |

## 1. Resumen

En 2022 la energía costó a Cerámicas Montelar 11,4 millones de euros, más que su plantilla. La dirección quiere certificarse en ISO 50001 durante 2024 y, sobre todo, saber qué hornos y qué referencias consumen más de lo razonable.

Ofrecemos OrvaGrid 5.6 con 96 puntos de medida entre gas, electricidad y vapor, líneas base por proceso y comprobación automática de facturas. El plazo es de 18 semanas, con los primeros datos en pantalla en la semana 7.

## 2. Situación de partida

- Dos naves en la provincia de Castellón: 3 hornos de rodillos, 2 atomizadores, 6 prensas y cogeneración de 4,2 MW.
- 4 contadores de compañía y 61 analizadores ya instalados, de tres marcas, que nadie lee de forma centralizada.
- Faltan 31 equipos de medida para poder separar el consumo por proceso.
- Dynamics 365 Business Central como ERP, con la producción diaria por horno y referencia.
- Auditoría energética de 2020 realizada según el Real Decreto 56/2016, con 14 medidas propuestas. Cinco se ejecutaron y de ninguna se conoce el ahorro real.

## 3. Qué necesita Montelar

| N.º | Necesidad | Módulo |
|---|---|---|
| N1 | Ver consumo de gas y electricidad por proceso, con detalle de 15 minutos | GRD-01, GRD-02 |
| N2 | Indicador de kWh por metro cuadrado, por horno y por referencia | GRD-03 |
| N3 | Línea base que tenga en cuenta producción y temperatura exterior | GRD-03 |
| N4 | Comprobar facturas de gas y electricidad | GRD-04 |
| N5 | Evidencias para el auditor de ISO 50001 | GRD-03, GRD-06 |
| N6 | Cálculo de emisiones de alcance 1 y 2 | GRD-06 |

## 4. Solución propuesta

### 4.1 Medida

Se aprovechan los 61 analizadores existentes por Modbus TCP y RTU. Los 31 nuevos se reparten así: 18 eléctricos en prensas y atomizadores, 9 de gas en quemadores con salida de pulsos y 4 de vapor. Los contadores de compañía se leen por IEC 60870-5-102.

Dos pasarelas, una por nave, recogen los datos cada minuto y los conservan hasta 30 días si falla la comunicación.

### 4.2 Líneas base

Definiremos una línea base por horno y por atomizador, y una general de planta. Como variables probaremos metros cuadrados producidos, espesor medio, temperatura exterior y porcentaje de paradas. Solo se acepta un modelo con un R² igual o superior a 0,80. Si alguno no llega, lo diremos y propondremos qué medir para mejorarlo.

### 4.3 Facturas

OrvaGrid reproduce cada factura de electricidad a partir de la curva cuarto-horaria y la de gas a partir del volumen y el poder calorífico. La comprobación de gas es una novedad de la versión 5.6, publicada este mismo mes.

### 4.4 Modalidad

Servicio en nuestra nube de Azure, en la Unión Europea, con actualizaciones incluidas. Montelar solo instala las dos pasarelas.

## 5. Alcance

### 5.1 Incluido

- Suministro e instalación de 31 equipos de medida a través de un instalador eléctrico autorizado subcontratado.
- Configuración de 96 puntos, árbol energético, alarmas, líneas base e informes.
- Integración con Business Central para leer la producción diaria.
- Dos sesiones de trabajo con el consultor de ISO 50001 que contrate Montelar.

### 5.2 No incluido

- Consultoría de implantación de la norma y auditoría de certificación.
- Obra civil y modificaciones en tuberías de gas más allá de la conexión de pulsos.
- Control de hornos o de la cogeneración. El sistema mide, no actúa.

## 6. Plan de trabajo

| Fase | Contenido | Semanas | Hito |
|---|---|---|---|
| 1 | Replanteo y diseño del árbol energético | 1 a 3 | Lista de puntos aprobada |
| 2 | Instalación de equipos, en paradas programadas | 4 a 9 | 96 puntos comunicando |
| 3 | Monitorización y alarmas | 6 a 10 | Primeros datos, semana 7 |
| 4 | Líneas base e indicadores | 10 a 15 | Modelos aprobados |
| 5 | Facturas, informes y formación | 12 a 17 | Primer cierre mensual |
| 6 | Cierre | 18 | Aceptación |

### 6.1 Esfuerzo

| Fase | Perfil | Jornadas |
|---|---|---|
| Replanteo y diseño | Consultor | 8 |
| Configuración de módulos y líneas base | Consultor | 30 |
| Puesta en marcha de 96 puntos de medida | Técnico de campo | 14,5 |
| Integración con Business Central | Desarrollador | 10 |
| Pruebas y primer cierre mensual | Consultor | 7 |
| Formación | Formador | 5 |
| Dirección del proyecto | Jefe de proyecto | 9 |
| Total |  | 83,5 |

## 7. Riesgos

| Riesgo | Nivel | Qué haremos |
|---|---|---|
| Las paradas de horno se retrasan | Alto | El 70 % de los equipos se monta sin parar producción. Los otros se agrupan en dos paradas |
| Analizadores antiguos sin mapa de registros | Medio | Tenemos 2 de las 3 marcas en la biblioteca. La tercera se prueba en la semana 1 |
| Línea base con mal ajuste | Medio | Histórico de 12 meses de facturas y producción desde el primer día |

## 8. Valoración económica

| Concepto | Unidades | Precio unitario | Importe |
|---|---|---|---|
| Licencia base OrvaGrid (GRD-01) | 1 | 9.800,00 € | 9.800,00 € |
| Módulo GRD-02 Monitorización energética | 1 | 5.400,00 € | 5.400,00 € |
| Módulo GRD-03 Líneas base e indicadores | 1 | 6.900,00 € | 6.900,00 € |
| Módulo GRD-04 Factura y contratos | 1 | 4.600,00 € | 4.600,00 € |
| Módulo GRD-06 Informes y huella | 1 | 3.200,00 € | 3.200,00 € |
| Licencia por punto de medida | 96 | 45,00 € | 4.320,00 € |
| Pasarela de campo | 2 | 1.480,00 € | 2.960,00 € |
| Equipo de medida | 31 | 310,00 € | 9.610,00 € |
| Instalación por equipo, con instalador autorizado | 31 | 185,00 € | 5.735,00 € |
| Servicios de implantación (83,5 jornadas, según el plan de trabajo) | 1 | 38.840,00 € | 38.840,00 € |
| Total del proyecto, IVA no incluido |  |  | 91.365,00 € |

El mantenimiento anual en nivel Estándar cuesta **6.159,60 €** (el 18 % de 34.220,00 € en licencias) y se factura aparte, por años completos, desde la aceptación definitiva.

Forma de pago: 40 % a la firma, 40 % con los 96 puntos comunicando y 20 % a la aceptación.

### 8.1 Retorno estimado

No prometemos un porcentaje de ahorro, porque depende de las decisiones que tome Montelar con los datos. Como orden de magnitud, reducir un 1 % el gasto energético de 2022 equivale a 114.000 € al año.

## Ficha interna de archivo

> Uso interno de Orvantia. Esta ficha se añadió al archivar la oferta y no forma parte del documento entregado al cliente.

| Dato | Valor |
|---|---|
| Resultado | Ganada el 12 de enero de 2024 |
| Importe adjudicado | 91.365,00 € |
| Productos | OrvaGrid 5.6 |
| Jornadas ofertadas | 83,5 |
| Jornadas reales | 81 |
| Motivo del resultado | Fuimos los únicos que no comprometimos un porcentaje de ahorro. El director financiero lo citó como la razón para elegirnos |
| Desviaciones | Ninguna relevante. Entrega en la semana 18 |
| Resultado para el cliente | Certificación ISO 50001 en noviembre de 2024. Ahorro del 4,1 % en el primer año, verificado por su auditor. Factura de gas con un error de 23.600 € detectada en el segundo mes |
| Lecciones | Expresar el retorno como valor de un punto porcentual funciona mejor que prometer un ahorro. Probar los analizadores de marca desconocida en la primera semana evitó un retraso |
| Reutilizable | Tabla de necesidades frente a módulos, criterio de R² mínimo y apartado de retorno |
