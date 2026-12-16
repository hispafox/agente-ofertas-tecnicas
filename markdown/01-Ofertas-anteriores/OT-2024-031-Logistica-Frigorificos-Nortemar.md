# Gestión de almacenes de congelado. OrvaLog en dos centros de distribución

**Oferta técnica**

| Dato | Valor |
|---|---|
| Cliente | Frigoríficos Nortemar, S.A. |
| Sector | Logística, distribución de alimentos congelados |
| Referencia | OT-2024-031 |
| Versión del documento | 3.0 |
| Fecha | 23 de septiembre de 2024 |
| Validez de la oferta | 60 días |
| Elaborado por | Íñigo Beltza, responsable de logística |

## 1. Resumen

Nortemar prepara 9.800 líneas de pedido al día a -22 °C con listados en papel. Cada error obliga a un segundo viaje y cada minuto de búsqueda es un minuto más de una persona en el congelador.

Ofrecemos OrvaLog 7.0 en los dos centros, con terminales preparados para congelado e integración con Business Central. El centro principal arranca en la semana 20 y el segundo en la 28. La preparación por voz, que Nortemar pidió en la primera reunión, se plantea como segunda fase por los motivos del apartado 3.

## 2. Situación de partida

| Dato | Centro principal | Segundo centro |
|---|---|---|
| Ubicaciones | 14.200 | 6.800 |
| Temperatura | -22 °C y antecámara a 2 °C | -22 °C |
| Líneas de pedido al día | 7.100 | 2.700 |
| Operarios por turno | 24 | 9 |
| Turnos | 3 | 2 |
| Muelles | 12 | 5 |

- Errores de preparación: 6,4 por cada mil líneas, según las devoluciones de 2023.
- Merma por caducidad: 212.000 € en 2023. El stock se sirve por antigüedad de entrada, no por fecha de caducidad.
- Inventario anual con el almacén parado dos días.
- Business Central gestiona pedidos y compras, pero no conoce la ubicación de cada palé.

## 3. Solución propuesta

| Módulo | Nombre | Aplicación en Nortemar |
|---|---|---|
| LOG-01 | Maestro y ubicaciones | Zonas por rotación y por cliente |
| LOG-02 | Entradas y recepción | Lectura de SSCC, lote y caducidad. Control de temperatura del camión |
| LOG-03 | Preparación y expedición | Oleadas por ruta, con los palés pesados en la base |
| LOG-04 | Inventario | Recuento cíclico en lugar del inventario a almacén parado |
| LOG-05 | Frío y caducidades | FEFO con vida útil mínima por cliente y control de tiempo en antecámara |
| LOG-06 | Radiofrecuencia | 55 terminales |
| LOG-07 | Muelles y transporte | Cita previa para 17 muelles |

### 3.1 Preparación por voz

OrvaLog 7.0 no incluye voz. Está en desarrollo para la siguiente versión menor. Como no queremos que el proyecto dependa de una función sin publicar, planteamos arrancar con terminal de muñeca y lector de anillo, que ya deja las manos bastante libres, y valorar la voz cuando esté disponible y la hayamos probado en su cámara.

### 3.2 Control de temperatura

Las sondas actuales se leen por Modbus TCP y OrvaLog conserva el registro por cámara. Facilita las evidencias que pide el Reglamento (CE) 37/2005 sobre control de temperaturas en ultracongelados. Los registradores homologados siguen siendo los de Nortemar.

## 4. Arquitectura e integración

- Servidor de aplicación (8 vCPU, 32 GB RAM) y de base de datos (8 vCPU, 64 GB RAM, 1 TB SSD) en el centro principal, con 55 terminales simultáneos como máximo.
- El segundo centro trabaja contra ese servidor por doble línea de comunicaciones: fibra y 4G de respaldo.
- Business Central por API REST: artículos, pedidos, recepciones y envíos.
- Nivel mínimo de wifi de -67 dBm en toda la cámara, medido con las estanterías llenas.

## 5. Alcance

### 5.1 Incluido

- Estudio de cobertura wifi en los dos centros.
- Configuración, integración, pruebas, formación y tres semanas de acompañamiento, también en turno de noche.
- 38 terminales para congelado, 17 estándar y 9 impresoras de etiquetas.

### 5.2 No incluido

- Puntos de acceso wifi y su instalación. El estudio indicará cuántos hacen falta.
- Planificación de rutas de reparto.
- Medición de artículos sin ficha logística. Nortemar estima unos 300.
- Preparación por voz.

## 6. Plan de trabajo

| Fase | Contenido | Semanas | Hito |
|---|---|---|---|
| 1 | Análisis, estudio wifi y reglas de ubicación | 1 a 6 | Diseño aprobado |
| 2 | Configuración e integración | 5 a 14 | Entorno de ensayo con datos reales |
| 3 | Pruebas con usuarios y formación | 14 a 19 | Simulacro de un día completo |
| 4 | Arranque del centro principal | 20 a 23 | Centro principal en servicio |
| 5 | Segundo centro | 22 a 29 | Segundo centro en servicio, semana 28 |
| 6 | Cierre | 30 | Aceptación definitiva |

No se arranca entre el 15 de noviembre y el 7 de enero, por la campaña de Navidad.

### 6.1 Esfuerzo

| Fase | Perfil | Jornadas |
|---|---|---|
| Análisis y diseño | Consultor | 16 |
| Configuración del centro principal | Consultor | 59 |
| Integración con Business Central | Desarrollador | 12 |
| Segundo centro | Consultor | 30 |
| Pruebas y arranque | Consultor | 19 |
| Formación | Formador | 12 |
| Dirección del proyecto | Jefe de proyecto | 18 |
| Total |  | 166 |

## 7. Riesgos

| Riesgo | Nivel | Qué haremos |
|---|---|---|
| Cobertura wifi en cámara | Alto | Estudio en la semana 2 con estanterías llenas |
| Fichas de artículo sin peso ni medidas | Alto | Listado en la semana 1 y medición a cargo de Nortemar antes de la 10 |
| Arranque con caída de productividad | Medio | Refuerzo de 4 personas los primeros 10 días, a cargo de Nortemar |
| Baterías de terminal a -22 °C | Medio | Batería calefactada y una de repuesto por equipo |

## 8. Valoración económica

| Concepto | Unidades | Precio unitario | Importe |
|---|---|---|---|
| Licencia base OrvaLog (LOG-01) | 1 | 16.900,00 € | 16.900,00 € |
| Módulo LOG-02 Entradas y recepción | 1 | 5.100,00 € | 5.100,00 € |
| Módulo LOG-03 Preparación y expedición | 1 | 8.600,00 € | 8.600,00 € |
| Módulo LOG-04 Inventario | 1 | 3.900,00 € | 3.900,00 € |
| Módulo LOG-05 Frío y caducidades | 1 | 6.200,00 € | 6.200,00 € |
| Módulo LOG-06 Radiofrecuencia | 1 | 5.700,00 € | 5.700,00 € |
| Módulo LOG-07 Muelles y transporte | 1 | 5.300,00 € | 5.300,00 € |
| Centro adicional | 1 | 9.500,00 € | 9.500,00 € |
| Licencia por terminal | 55 | 240,00 € | 13.200,00 € |
| Terminal para congelado, con batería calefactada | 38 | 2.350,00 € | 89.300,00 € |
| Terminal estándar | 17 | 980,00 € | 16.660,00 € |
| Impresora de etiquetas | 9 | 1.150,00 € | 10.350,00 € |
| Estudio de cobertura wifi, por centro | 2 | 2.100,00 € | 4.200,00 € |
| Servicios de implantación (166 jornadas, según el plan de trabajo) | 1 | 82.500,00 € | 82.500,00 € |
| Total del proyecto, IVA no incluido |  |  | 277.410,00 € |

El mantenimiento anual en nivel Extendido cuesta **19.344,00 €** (el 26 % de 74.400,00 € en licencias) y se factura aparte, por años completos, desde la aceptación definitiva.

Recomendamos el nivel Extendido porque el centro principal trabaja de noche. Forma de pago: 30 % a la firma, 30 % con el simulacro superado, 30 % con el centro principal en servicio y 10 % a la aceptación definitiva.

## Ficha interna de archivo

> Uso interno de Orvantia. Esta ficha se añadió al archivar la oferta y no forma parte del documento entregado al cliente.

| Dato | Valor |
|---|---|
| Resultado | Ganada el 28 de octubre de 2024 |
| Importe adjudicado | 277.410,00 € |
| Productos | OrvaLog 7.0 |
| Jornadas ofertadas | 166 |
| Jornadas reales | 172 |
| Motivo del resultado | El competidor prometió voz desde el primer día y no pudo enseñarla funcionando. Decir que no la teníamos nos dio credibilidad |
| Desviaciones | 6 jornadas más, por 480 artículos sin medidas frente a los 300 previstos |
| Resultado para el cliente | Errores de 6,4 a 1,1 por cada mil líneas y merma por caducidad un 58 % menor a los 12 meses |
| Lecciones | Exigir el maestro de artículos antes de ofertar. El simulacro de un día completo detectó dos fallos de configuración que habrían parado el arranque |
| Reutilizable | Tabla de situación de partida, apartado de función no disponible y fechas bloqueadas por campaña. La voz ya existe desde la versión 7.1 (septiembre de 2025) |
