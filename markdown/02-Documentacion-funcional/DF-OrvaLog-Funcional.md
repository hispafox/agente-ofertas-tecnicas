# OrvaLog. Gestión de almacenes y centros de distribución

**Documentación funcional**

| Dato | Valor |
|---|---|
| Sector | Logística, distribución, frío, alimentación, comercio |
| Referencia | DF-LOG-7.2 |
| Versión del documento | 1.0 |
| Versión del producto | 7.2 |
| Fecha | 6 de julio de 2026 |
| Elaborado por | Equipo de producto OrvaLog |

## 1. Para qué sirve

OrvaLog dirige el trabajo del almacén: dice dónde colocar cada palé, en qué orden preparar los pedidos y qué debe salir por cada muelle. El operario recibe la siguiente tarea en el terminal y confirma cada movimiento con una lectura.

Encaja en almacenes de entre 2.000 y 150.000 ubicaciones que ya no caben en el módulo de stock del ERP. Los de frío y alimentación son su terreno más trabajado, porque la caducidad y la temperatura influyen en cada decisión.

### 1.1 Perfiles de usuario

| Perfil | Uso principal |
|---|---|
| Operario | Recepción, ubicación, preparación y carga con terminal o voz |
| Jefe de almacén | Reparte trabajo, libera oleadas, resuelve incidencias |
| Administrativo de tráfico | Cita de muelles, documentación de carga |
| Control de inventario | Recuentos, ajustes, bloqueos |
| Calidad | Temperaturas, lotes retenidos, retiradas |

## 2. Módulos

| Código | Módulo | Resumen | Contratación |
|---|---|---|---|
| LOG-01 | Maestro y ubicaciones | Plano del almacén, zonas, reglas de ubicación | Base |
| LOG-02 | Entradas y recepción | Avisos de entrega, recepción, etiquetado, control de calidad | Opcional |
| LOG-03 | Preparación y expedición | Oleadas, recorridos, agrupación, carga | Opcional |
| LOG-04 | Inventario | Recuento cíclico y anual, ajustes | Opcional |
| LOG-05 | Frío y caducidades | FEFO, zonas de temperatura, tiempos máximos fuera de cámara | Opcional |
| LOG-06 | Radiofrecuencia y voz | Terminales y preparación por voz | Opcional, voz desde la 7.1 |
| LOG-07 | Muelles y transporte | Cita previa, asignación de muelle, documentación | Opcional |
| LOG-08 | Automatización | Conexión con transelevadores, lanzaderas, AMR y clasificadores | Opcional, desde la 7.0 |

### 2.1 LOG-01 Maestro y ubicaciones

Describe el almacén por zonas, pasillos, alturas y huecos, con peso y volumen admitidos. Las reglas de ubicación combinan rotación, temperatura, familia e incompatibilidades, y se pueden probar en un entorno de ensayo con los datos reales antes de activarlas.

### 2.2 LOG-02 Entradas y recepción

Lee el aviso de entrega del proveedor y etiquetas GS1-128 con SSCC. Compara lo recibido con el pedido, pide lote y caducidad, e imprime etiquetas si el palé llega sin ellas. La mercancía pendiente de control queda bloqueada y no se puede preparar.

### 2.3 LOG-03 Preparación y expedición

Agrupa pedidos por ruta, hora de salida o zona. Admite preparación por pedido, por lote de pedidos y en dos pasos. El recorrido se calcula para caminar menos, teniendo en cuenta el peso, de forma que lo pesado queda en la base del palé.

### 2.4 LOG-04 Inventario

El recuento cíclico se reparte durante el año y se mezcla con el trabajo normal. Las ubicaciones con más movimientos o con diferencias recientes se cuentan más veces. Muchos clientes dejan de parar el almacén para el inventario anual, siempre que su auditor lo acepte.

### 2.5 LOG-05 Frío y caducidades

Aplica FEFO, es decir, primero sale lo que antes caduca, con vida útil mínima por cliente. Controla el tiempo que un palé pasa fuera de cámara y avisa antes de superar el máximo. Registra las temperaturas de las cámaras si tienen sonda conectada.

### 2.6 LOG-06 Radiofrecuencia y voz

Interfaz pensada para guantes y pantallas pequeñas. La preparación por voz libera las manos y funciona en español, portugués, francés y árabe. Se entrena con cada operario en unos 20 minutos.

### 2.7 LOG-07 Muelles y transporte

El transportista reserva hora en un portal. OrvaLog asigna muelle, ordena la carga según el reparto y emite albaranes y carta de porte.

### 2.8 LOG-08 Automatización

Intercambia órdenes y confirmaciones con el sistema de control del fabricante (WCS). Cada automatismo requiere su propio análisis: no hay dos iguales, ni siquiera del mismo fabricante.

## 3. Proceso típico de un pedido

1. El pedido entra desde el ERP con ruta y hora límite.
2. El jefe de almacén libera la oleada. OrvaLog reserva existencias por FEFO o FIFO y reparte tareas por zona.
3. Se reponen los huecos de preparación que se quedarían cortos.
4. El operario prepara guiado por el terminal o por voz, y confirma cada línea.
5. El palé se etiqueta con SSCC y va a la playa de su muelle.
6. Se confirma la carga leyendo cada palé y se envía la expedición al ERP.

## 4. Indicadores

- Líneas preparadas por hora y por operario.
- Errores de preparación por cada mil líneas.
- Ocupación por zona y por temperatura.
- Exactitud de inventario, en ubicaciones y en valor.
- Pedidos servidos completos y a tiempo.
- Merma por caducidad.

## 5. Qué no cubre

| Necesidad | Respuesta |
|---|---|
| Planificación de rutas de reparto (TMS) | No incluida. Recibe las rutas del TMS o del ERP |
| Facturación a depositantes en operadores 3PL | No incluida. Exporta la actividad por depositante para facturar fuera |
| Aduanas e impuestos especiales | No incluidos |
| Gestión de stock de fabricación a pie de línea | Lo cubre OrvaMES |
| Suministro de terminales, impresoras y wifi | Se oferta como partida separada o lo aporta el cliente |

## 6. Qué necesitamos del cliente

- Maestro de artículos con medidas, peso, unidades por caja y por palé. Si faltan, hay que medir, y eso lleva semanas.
- Plano del almacén acotado y criterio de numeración de huecos.
- Histórico de pedidos de 12 meses para configurar zonas y oleadas.
- Estudio de cobertura wifi. En cámaras de congelado es obligatorio hacerlo con las estanterías llenas.

## 7. Historial de versiones

| Versión | Fecha | Novedades funcionales |
|---|---|---|
| 6.4 | Febrero de 2023 | Recuento cíclico por riesgo |
| 7.0 | Mayo de 2024 | Módulo LOG-08 Automatización y entorno de ensayo |
| 7.1 | Septiembre de 2025 | Preparación por voz |
| 7.2 | Julio de 2026 | Portal de cita previa rehecho y cuarta lengua en voz |
