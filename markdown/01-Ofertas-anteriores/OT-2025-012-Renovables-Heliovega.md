# Supervisión y mantenimiento de la cartera renovable. OrvaGrid y OrvaMant en 11 plantas fotovoltaicas y eólicas

**Oferta técnica**

| Dato | Valor |
|---|---|
| Cliente | Heliovega Renovables, S.A. |
| Sector | Energía, generación renovable |
| Referencia | OT-2025-012 |
| Versión del documento | 2.0 |
| Fecha | 7 de abril de 2025 |
| Validez de la oferta | 45 días |
| Elaborado por | Carlos Adell, responsable de energía |

## 1. Resumen

Heliovega explota 260 MW repartidos en 9 plantas fotovoltaicas y 2 parques eólicos, comprados a cuatro promotores distintos. Cada uno llegó con su SCADA, sus informes y su forma de medir la disponibilidad. Comparar dos plantas exige hoy una semana de hojas de cálculo.

Proponemos una supervisión única con OrvaGrid 6.0 y un mantenimiento común con OrvaMant 5.2, conectados entre sí. El proyecto dura 32 semanas y las tres primeras plantas están en servicio en la semana 12.

## 2. Situación de partida

| Grupo de plantas | Plantas | Potencia | Sistema actual |
|---|---|---|---|
| Fotovoltaica, lote 1 | 4 | 78 MWp | SCADA con OPC UA |
| Fotovoltaica, lote 2 | 3 | 61 MWp | Registrador del fabricante, Modbus TCP |
| Fotovoltaica, lote 3 | 2 | 47 MWp | SCADA con OPC UA |
| Parques eólicos | 2 | 74 MW, 22 aerogeneradores | SCADA del fabricante |
| Total | 11 | 260 MW |  |

- Dos empresas de mantenimiento que entregan partes en PDF.
- 8.600 equipos en tres inventarios con codificación diferente.
- Tres años de datos de SCADA cada 10 minutos en los parques eólicos.
- Las plantas están adscritas a un centro de control externo, que seguirá prestando ese servicio.

## 3. Solución propuesta

| Módulo | Nombre | Aplicación en Heliovega |
|---|---|---|
| GRD-01 | Telemedida y puntos de medida | 11 contadores de frontera y 49 puntos auxiliares |
| GRD-05 | Plantas renovables | Producción esperada, pérdidas y alarmas ordenadas por energía |
| GRD-06 | Informes y huella | Informe mensual por planta y por sociedad |
| MNT-01 | Activos y ubicaciones | Inventario único con codificación común |
| MNT-02 | Correctivo y avisos | Órdenes para las dos empresas de mantenimiento |
| MNT-03 | Preventivo y legal | Planes por fabricante y revisiones reglamentarias |
| MNT-05 | App móvil | 26 técnicos de campo, con trabajo sin cobertura |
| MNT-06 | Condición y predictivo | 22 aerogeneradores y 18 transformadores |

### 3.1 Producción esperada y pérdidas

En fotovoltaica se calcula con irradiancia y temperatura de módulo, y la diferencia se reparte entre indisponibilidad, limitaciones de red y degradación. En eólica cada máquina se compara con su curva de potencia contractual.

### 3.2 Detección de anomalías

Los 22 aerogeneradores tienen histórico suficiente (36 meses, cada 10 minutos) para entrenar modelos desde el primer día, sobre temperatura de multiplicadora, rodamientos y generador. Los 18 transformadores arrancan solo con umbrales, porque sus sondas se instalan con este proyecto. El sistema avisa de un comportamiento anormal, no anuncia la fecha de una avería.

### 3.3 Conexión entre los dos productos

Una alarma de OrvaGrid abrirá una orden en OrvaMant con planta, equipo y energía perdida. Las versiones actuales no comparten el árbol de activos, así que incluimos 8 jornadas para desarrollar la correspondencia entre ambos.

## 4. Arquitectura

- Servicio en nuestra nube de Azure, región Spain Central.
- 13 pasarelas: una por planta y una adicional en las dos fotovoltaicas más grandes. Conservan 30 días de datos si se corta la comunicación.
- Lectura cada 10 segundos en inversores y cada 10 minutos en las variables de condición.
- Los datos de subestación se leen de la RTU por IEC 60870-5-104. OrvaGrid no habla IEC 61850.
- Todas las conexiones de campo son de solo lectura.

## 5. Alcance

### 5.1 Incluido

- Conexión de las 11 plantas, configuración, unificación de los inventarios, pruebas, formación y cuatro semanas de acompañamiento.
- Suministro de las pasarelas.

### 5.2 No incluido

- Telemando de plantas y servicio de centro de control.
- Ofertas al mercado y previsión de producción.
- Sondas de los 18 transformadores, que compra Heliovega.
- Licencias o autorizaciones que el fabricante de los aerogeneradores pueda exigir para leer su SCADA.

## 6. Plan de trabajo

| Fase | Contenido | Semanas | Hito |
|---|---|---|---|
| 1 | Análisis, codificación común y permisos de acceso | 1 a 5 | Codificación aprobada |
| 2 | Primeras 3 plantas fotovoltaicas | 6 a 12 | 3 plantas en servicio |
| 3 | OrvaMant: inventario, planes y app | 8 a 18 | Primera empresa de mantenimiento en la app |
| 4 | Resto de fotovoltaicas | 12 a 20 | 9 plantas en servicio |
| 5 | Parques eólicos y detección de anomalías | 18 a 28 | 11 plantas en servicio |
| 6 | Acompañamiento y cierre | 29 a 32 | Aceptación definitiva |

### 6.1 Esfuerzo

| Fase | Perfil | Jornadas |
|---|---|---|
| Análisis y codificación | Consultor | 18 |
| Configuración de OrvaGrid | Consultor | 26 |
| Conexión de 11 plantas | Técnico de campo | 44 |
| Configuración de OrvaMant y modelos | Consultor | 45 |
| Conexión entre OrvaGrid y OrvaMant | Desarrollador | 8 |
| Pruebas y arranque | Consultor | 30 |
| Formación | Formador | 14 |
| Dirección del proyecto | Jefe de proyecto | 22 |
| Total |  | 207 |

## 7. Riesgos

| Riesgo | Nivel | Qué haremos |
|---|---|---|
| El fabricante limita el acceso al SCADA eólico | Alto | Solicitud formal en la semana 1. Las eólicas van al final del plan |
| Inventarios con equipos duplicados | Medio | Cruce por número de serie antes de cargar |
| Dos empresas de mantenimiento con métodos distintos | Medio | Arranque escalonado, primero la que lleva más plantas |

## 8. Referencia

Cerámicas Montelar: OrvaGrid con 96 puntos de medida en dos naves industriales, en servicio desde 2024. Es un proyecto de consumo y no de generación, pero usa la misma telemedida y la misma base de datos de series temporales. GRD-05 es un módulo de enero de 2025 y Heliovega sería una de sus primeras instalaciones de este tamaño.

## 9. Valoración económica

| Concepto | Unidades | Precio unitario | Importe |
|---|---|---|---|
| Licencia base OrvaGrid (GRD-01) | 1 | 10.600,00 € | 10.600,00 € |
| Módulo GRD-05 Plantas renovables | 1 | 14.800,00 € | 14.800,00 € |
| Licencia por planta | 11 | 1.900,00 € | 20.900,00 € |
| Módulo GRD-06 Informes y huella | 1 | 3.500,00 € | 3.500,00 € |
| Licencia base OrvaMant (MNT-01 y MNT-02) | 1 | 11.900,00 € | 11.900,00 € |
| Módulo MNT-03 Preventivo y legal | 1 | 4.700,00 € | 4.700,00 € |
| Módulo MNT-05 App móvil | 1 | 3.900,00 € | 3.900,00 € |
| Módulo MNT-06 Condición y predictivo | 1 | 12.500,00 € | 12.500,00 € |
| Pasarela de campo | 13 | 1.560,00 € | 20.280,00 € |
| Servicios de implantación (207 jornadas, según el plan de trabajo) | 1 | 102.770,00 € | 102.770,00 € |
| Descuento por contratación conjunta (6 %) |  |  | -12.351,00 € |
| Total del proyecto, IVA no incluido |  |  | 193.499,00 € |

El mantenimiento anual en nivel Extendido cuesta **21.528,00 €** (el 26 % de 82.800,00 € en licencias) y se factura aparte, por años completos, desde la aceptación definitiva.

Forma de pago: 25 % a la firma, 25 % con 3 plantas en servicio, 25 % con 9 plantas, 15 % con 11 plantas y 10 % a la aceptación definitiva.

## Ficha interna de archivo

> Uso interno de Orvantia. Esta ficha se añadió al archivar la oferta y no forma parte del documento entregado al cliente.

| Dato | Valor |
|---|---|
| Resultado | Ganada el 19 de mayo de 2025 |
| Importe adjudicado | 193.499,00 € |
| Productos | OrvaGrid 6.0 y OrvaMant 5.2 |
| Jornadas ofertadas | 207 |
| Jornadas reales | 214 |
| Motivo del resultado | Supervisión y mantenimiento con un solo proveedor. Reconocimos que GRD-05 era reciente y ofrecimos 3 plantas en la semana 12 como prueba |
| Desviaciones | El fabricante de los aerogeneradores tardó 7 semanas en autorizar el acceso al SCADA. Las plantas eólicas entraron en la semana 34 |
| Resultado para el cliente | Disponibilidad medida con el mismo criterio en las 11 plantas. Dos anomalías en multiplicadora detectadas antes de la parada |
| Lecciones | Pedir el permiso de acceso al SCADA antes de firmar, si el cliente lo acepta. Colocar lo incierto al final del plan salvó los hitos de pago |
| Reutilizable | Plan escalonado y redacción del apartado de anomalías. Las 8 jornadas de conexión ya no hacen falta: desde OrvaGrid 6.1 y OrvaMant 5.4 el árbol de activos es común |
