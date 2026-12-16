# OrvaMES. Ejecución y control de la fabricación

**Documentación funcional**

| Dato | Valor |
|---|---|
| Sector | Industria manufacturera, automoción, metal, alimentación |
| Referencia | DF-MES-8.2 |
| Versión del documento | 1.2 |
| Versión del producto | 8.2 |
| Fecha | 9 de marzo de 2026 |
| Elaborado por | Equipo de producto OrvaMES |

## 1. Para qué sirve

OrvaMES conecta el ERP con lo que ocurre en la planta. Recibe las órdenes de fabricación, las reparte por línea, recoge de las máquinas y de los operarios lo que se ha producido, y devuelve al ERP cantidades, tiempos, mermas y consumos de material.

Lo suelen comprar fábricas que hoy apuntan la producción en partes de papel o en Excel y se enteran al día siguiente de lo que pasó en el turno. Con OrvaMES, el encargado ve la parada mientras ocurre y calidad puede reconstruir qué materia prima lleva una pieza concreta en menos de un minuto.

### 1.1 Perfiles de usuario

| Perfil | Qué hace en OrvaMES | Dónde trabaja |
|---|---|---|
| Operario | Abre y cierra órdenes, declara producción, justifica paradas, registra autocontroles | Terminal de planta |
| Encargado de turno | Sigue el estado de las líneas, reasigna órdenes, valida partes | Terminal o web |
| Planificador | Ordena la secuencia de cada línea y consulta el avance | Web |
| Técnico de calidad | Define pautas de control, bloquea lotes, investiga reclamaciones | Web |
| Dirección de planta | Consulta OEE, mermas y cumplimiento del plan | Web |
| Administrador | Gestiona usuarios, líneas, turnos y maestros | Web |

## 2. Módulos

Los módulos MES-01 y MES-02 forman la base y van siempre incluidos. Los demás se contratan por separado y se pueden añadir más adelante sin reinstalar.

| Código | Módulo | Resumen | Contratación |
|---|---|---|---|
| MES-01 | Órdenes y secuenciación | Órdenes del ERP, asignación a línea, orden de ejecución | Base |
| MES-02 | Captura de planta | Contadores de máquina, declaraciones de operario, consumos | Base |
| MES-03 | OEE y paradas | Disponibilidad, rendimiento, calidad y árbol de causas | Opcional |
| MES-04 | Calidad en línea | Pautas de control, autocontrol, gráficos SPC, bloqueos | Opcional |
| MES-05 | Trazabilidad y genealogía | Lotes, números de serie, árbol de componentes, búsqueda inversa | Opcional |
| MES-06 | Recetas y lotes | Fórmulas con versiones, pesadas, ajuste por lote | Opcional, desde la 8.0 |
| MES-07 | Documentación en puesto | Planos, instrucciones y vídeos en el terminal, con acuse de lectura | Opcional, desde la 8.1 |

### 2.1 MES-01 Órdenes y secuenciación

Las órdenes llegan del ERP con su artículo, cantidad, ruta y fecha. El planificador las arrastra sobre un tablero por línea y OrvaMES avisa si falta utillaje, material o personal cualificado. Si la orden cambia en el ERP después de lanzada, el sistema muestra la diferencia y pide confirmación antes de aplicarla.

La secuencia la decide una persona. OrvaMES agrupa por familia o por utillaje para reducir cambios, pero no calcula un plan de capacidad finita.

### 2.2 MES-02 Captura de planta

Las cantidades entran por tres vías: contador de máquina, declaración del operario en el terminal o lectura de código de barras. Cada línea puede combinar las tres. Cuando el contador y la declaración difieren más del umbral configurado (un 2 % por defecto), el encargado recibe un aviso para revisarlo antes de cerrar el turno.

### 2.3 MES-03 OEE y paradas

El OEE se calcula por línea, turno, artículo y orden, con la fórmula habitual: disponibilidad × rendimiento × calidad. Las microparadas (menos de 2 minutos, configurable) se contabilizan aparte porque suelen esconder la mitad de la pérdida de rendimiento. El árbol de causas tiene hasta cuatro niveles y cada planta define el suyo.

### 2.4 MES-04 Calidad en línea

Calidad define qué se mide, cada cuánto y con qué tolerancia. El terminal pide el autocontrol cuando toca y no deja continuar la orden si el control es obligatorio y está pendiente. Los gráficos de control incluyen Xbarra-R, individuos y p, con cálculo de Cp y Cpk. Los equipos de medida con salida digital se conectan por puerto serie o por OPC UA.

### 2.5 MES-05 Trazabilidad y genealogía

Cada unidad o lote guarda las materias primas que contiene, la máquina, el turno, los parámetros registrados y los controles superados. La búsqueda funciona en los dos sentidos: de la pieza a sus componentes y del lote de materia prima a todos los envíos que lo contienen. Esta segunda es la que se usa en una retirada de producto.

### 2.6 MES-06 Recetas y lotes

Pensado para alimentación, química y cosmética. Las recetas tienen versiones y flujo de aprobación. En la pesada, el terminal lee la báscula, comprueba el lote del ingrediente y aplica tolerancias. Permite corregir la cantidad de un ingrediente según su riqueza o humedad, y registra quién lo hizo.

### 2.7 MES-07 Documentación en puesto

Al abrir la orden, el terminal muestra la documentación vigente del artículo y la operación. Si una instrucción cambia, el operario confirma que la ha leído antes de seguir.

## 3. Proceso típico de un turno

1. El ERP libera la orden y OrvaMES la coloca en la cola de la línea.
2. El operario se identifica en el terminal, abre la orden y confirma utillaje y material.
3. La máquina empieza a contar piezas. Las paradas se abren solas y el operario elige la causa.
4. El terminal solicita los autocontroles según la pauta. Un resultado fuera de tolerancia bloquea el lote y avisa a calidad.
5. Al terminar, el operario declara buenas, rechazadas y sobrantes.
6. El encargado valida el turno y OrvaMES envía al ERP producción, consumos y tiempos.

## 4. Informes e indicadores

- OEE por línea, turno, artículo y periodo, con desglose de las seis grandes pérdidas.
- Pareto de paradas por causa, por minutos y por número de veces.
- Cumplimiento del plan: cantidad y fecha prevista frente a real.
- Mermas y rechazos por motivo, en unidades y en coste si el ERP envía el coste estándar.
- Informe de trazabilidad de un lote o número de serie, en PDF.

Todos los informes se exportan a Excel. Para análisis propios existe un modelo de datos de solo lectura que se conecta con Power BI.

## 5. Qué no cubre

Conviene aclararlo antes de ofertar, porque son las dudas que más se repiten en las reuniones de toma de requisitos.

| Necesidad | Respuesta |
|---|---|
| Planificación de capacidad finita (APS) | No incluida. Se integra con un APS externo que entregue la secuencia por la API |
| Mantenimiento de máquinas | Lo cubre OrvaMant. Una parada en OrvaMES puede abrir un aviso allí |
| Gestión de almacén | Lo cubre OrvaLog. OrvaMES solo controla el material a pie de línea |
| Control de proceso (SCADA) | No sustituye al SCADA. Lee datos y puede descargar consignas de receta, pero no gobierna la máquina |
| Control de presencia y nóminas | No incluido. Se importa el calendario de turnos |
| Validación GxP farmacéutica | No existe paquete de validación. No debe ofertarse para procesos sujetos a 21 CFR Parte 11 o al Anexo 11 |

## 6. Qué necesitamos del cliente

- Maestro de artículos, rutas y listas de materiales depurado en el ERP. Es la causa más habitual de retrasos.
- Inventario de máquinas con marca y modelo de PLC, año y disponibilidad de puerto de red.
- Una persona de producción con dedicación de al menos el 40 % durante la implantación.
- Red de planta con cobertura en los puntos donde se instalen terminales.

## 7. Historial de versiones

| Versión | Fecha | Novedades funcionales |
|---|---|---|
| 7.4 | Marzo de 2023 | Búsqueda inversa de lotes y nuevo árbol de paradas |
| 8.0 | Febrero de 2024 | Módulo MES-06 Recetas y lotes |
| 8.1 | Octubre de 2024 | Módulo MES-07 Documentación en puesto |
| 8.2 | Marzo de 2026 | Tablero de secuencia rehecho y avisos automáticos a OrvaMant |
