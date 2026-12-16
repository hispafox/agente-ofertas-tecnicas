# OrvaGrid. Gestión energética y supervisión de plantas renovables

**Documentación funcional**

| Dato | Valor |
|---|---|
| Sector | Energía, renovables, industria electrointensiva, grandes edificios |
| Referencia | DF-GRD-6.1 |
| Versión del documento | 1.1 |
| Versión del producto | 6.1 |
| Fecha | 11 de mayo de 2026 |
| Elaborado por | Equipo de producto OrvaGrid |

## 1. Para qué sirve

OrvaGrid reúne en un solo sitio los datos de energía de una empresa: contadores de compañía, analizadores propios, inversores, aerogeneradores, gas, vapor y agua. Con eso responde a dos preguntas distintas según quién lo use.

Al consumidor le dice dónde se va la energía, si la factura es correcta y si las medidas de ahorro funcionan. Al productor renovable le dice cuánto debería estar generando cada planta, cuánto genera de verdad y qué equipo explica la diferencia.

### 1.1 Perfiles de usuario

| Perfil | Uso principal |
|---|---|
| Responsable de energía | Líneas base, indicadores, seguimiento de medidas de ahorro, auditorías |
| Compras o administración | Validación de facturas y simulación de contratos |
| Operador de planta renovable | Supervisión en tiempo real, alarmas, disponibilidad |
| Gestor de activos | Producción, ratio de rendimiento (PR), pérdidas, informes a inversores |
| Dirección | Cuadro de mando de coste, consumo y emisiones |

## 2. Módulos

| Código | Módulo | Resumen | Contratación |
|---|---|---|---|
| GRD-01 | Telemedida y puntos de medida | Lectura de contadores y analizadores, validación y estimación de huecos | Base |
| GRD-02 | Monitorización energética | Consumos por zona, proceso o equipo, alarmas y comparativas | Opcional |
| GRD-03 | Líneas base e indicadores | Gestión energética según ISO 50001 | Opcional |
| GRD-04 | Factura y contratos | Comprobación de facturas, ajuste de potencias, simulación de tarifas | Opcional |
| GRD-05 | Plantas renovables | Supervisión de fotovoltaica y eólica, producción esperada y pérdidas | Opcional, desde la 6.0 |
| GRD-06 | Informes y huella | Informes programados y emisiones de alcance 1 y 2 | Opcional |

### 2.1 GRD-01 Telemedida y puntos de medida

Lee contadores de compañía y equipos propios, detecta huecos y valores imposibles, y propone una estimación marcada como tal. Un dato estimado nunca se confunde con uno medido: aparece con otro color en los gráficos y se identifica en las exportaciones.

### 2.2 GRD-02 Monitorización energética

Organiza los consumos en un árbol (centro, nave, línea, equipo) y permite crear puntos calculados, como el consumo de una nave menos el de su alumbrado. Las alarmas saltan por umbral, por consumo fuera de horario o por desviación respecto a la semana tipo.

### 2.3 GRD-03 Líneas base e indicadores

Calcula la línea base energética con regresión frente a las variables que explican el consumo: toneladas producidas, grados día, horas de funcionamiento. Muestra el ajuste del modelo (R²) para saber si la línea base es fiable. Las medidas de ahorro se registran con su inversión y OrvaGrid compara el consumo real con el que habría habido sin ellas.

Da soporte a la certificación ISO 50001 y a las auditorías energéticas del Real Decreto 56/2016. La herramienta aporta evidencias: el sistema de gestión lo tiene que implantar la organización.

### 2.4 GRD-04 Factura y contratos

Reproduce la factura eléctrica a partir de la curva cuarto-horaria y señala diferencias en energía, potencia, excesos y reactiva. Con doce meses de datos propone potencias contratadas por periodo. En gas comprueba término fijo, variable y poder calorífico.

### 2.5 GRD-05 Plantas renovables

En fotovoltaica calcula la producción esperada con irradiancia y temperatura de módulo, y reparte la diferencia entre indisponibilidad, suciedad, limitaciones de red y degradación. En eólica compara cada aerogenerador con su curva de potencia. El operador ve el estado de todas las plantas en un mapa y la lista de alarmas ordenada por energía perdida.

> GRD-05 es de solo lectura. No envía consignas a inversores ni aerogeneradores y no sustituye al centro de control que exige el operador del sistema. Si el cliente necesita telemando, hay que incluir a un tercero.

### 2.6 GRD-06 Informes y huella

Genera informes en PDF y Excel y los envía por correo con la periodicidad elegida. Calcula emisiones de alcance 1 y 2 con factores que se actualizan cada año y conserva los factores usados en ejercicios anteriores.

## 3. Procesos habituales

### 3.1 Cierre energético mensual

1. OrvaGrid comprueba que todas las curvas del mes están completas y lista los huecos.
2. El responsable acepta o corrige las estimaciones.
3. Se validan las facturas recibidas frente a la curva medida.
4. Se recalculan los indicadores y la desviación respecto a la línea base.
5. Sale el informe mensual para dirección y para cada centro de coste.

### 3.2 Seguimiento diario de una planta renovable

1. A primera hora, el operador revisa la producción de ayer frente a la esperada.
2. Ordena las plantas por energía perdida y abre la de mayor desviación.
3. Localiza el inversor, la rama o el aerogenerador responsable.
4. Si hace falta intervenir, crea la orden de trabajo en OrvaMant sin salir de la pantalla.

## 4. Qué no cubre

| Necesidad | Respuesta |
|---|---|
| Facturación a clientes finales de una comercializadora | No incluida. OrvaGrid valida facturas recibidas, no emite |
| Ofertas al mercado eléctrico y previsión de precios | No incluidas. Exporta previsiones de producción de terceros y datos reales |
| Telemando de plantas | No incluido, ver GRD-05 |
| Protocolo IEC 61850 en subestaciones | No soportado. Se accede a los datos a través de una RTU por IEC 60870-5-104 |
| Mantenimiento de los equipos | Lo cubre OrvaMant |

## 5. Qué necesitamos del cliente

- Listado de contadores y analizadores con modelo, ubicación y forma de comunicación.
- Autorización de acceso a los contadores de compañía y los CUPS de cada suministro.
- Doce meses de facturas y, para GRD-03, de datos de producción.
- En plantas renovables, permiso del fabricante o del mantenedor para leer el SCADA. Este trámite puede tardar semanas, conviene iniciarlo al firmar.

## 6. Historial de versiones

| Versión | Fecha | Novedades funcionales |
|---|---|---|
| 5.3 | Septiembre de 2022 | Simulación de tarifas |
| 5.6 | Noviembre de 2023 | Regresión con varias variables en GRD-03 y validación de facturas de gas |
| 6.0 | Enero de 2025 | Módulo GRD-05 Plantas renovables |
| 6.1 | Mayo de 2026 | Pérdidas por suciedad, órdenes directas a OrvaMant |
