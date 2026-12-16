# OrvaAqua. Arquitectura, comunicaciones y seguridad

**Documentación técnica**

| Dato | Valor |
|---|---|
| Sector | Ciclo del agua, ayuntamientos, mancomunidades, operadores |
| Referencia | DT-AQU-4.3 |
| Versión del documento | 1.0 |
| Versión del producto | 4.3 |
| Fecha | 15 de junio de 2026 |
| Elaborado por | Equipo de ingeniería OrvaAqua |

## 1. Arquitectura

OrvaAqua se organiza en tres capas: estación remota, centro de control y acceso de usuarios. La lógica que no puede fallar (llenar un depósito, proteger una bomba) vive en el PLC de la estación y no depende del servidor.

| Componente | Función | Tecnología |
|---|---|---|
| Estación remota | Automatismo local y comunicaciones | PLC o RTU del integrador, no incluido en el software |
| OrvaAqua Front | Comunicación con las estaciones y envío de maniobras | Servicio .NET 10, en dos nodos activo y reserva |
| OrvaAqua Api | Lógica de negocio y API REST | ASP.NET Core 10 |
| OrvaAqua Calc | Balance, caudal nocturno, horarios de bombeo | Servicio .NET 10 |
| OrvaAqua Alert | Alarmas, guardias, notificaciones, SMS y llamadas | Servicio .NET 10 |
| Base de datos | Configuración, alarmas y auditoría | SQL Server 2022 |
| Históricos | Series temporales de señales | TimescaleDB sobre PostgreSQL 16 |
| Cliente web y app | Operación y consulta | React con TypeScript, .NET MAUI |

## 2. Comunicaciones con las estaciones

| Protocolo | Uso | Soporte |
|---|---|---|
| IEC 60870-5-104 | Recomendado para estaciones nuevas | Nativo, lectura y maniobra, con sello de tiempo en origen |
| DNP3 | RTU existentes | Nativo, lectura y maniobra |
| Modbus TCP | PLC sencillos y analizadores | Nativo, sin sello de tiempo en origen |
| OPC UA | SCADA de plantas de tratamiento | Nativo |
| MQTT | Sensores autónomos a batería | Nativo, solo lectura |

| Medio | Ciclo habitual | Cuándo usarlo |
|---|---|---|
| 4G con APN privada | 15 a 60 segundos | Primera opción si la cobertura supera -100 dBm de RSRP |
| LTE-M o NB-IoT | 15 minutos | Sensores a batería y arquetas |
| Radio UHF en banda libre o con licencia | 1 a 5 minutos | Estaciones sin cobertura y con visión directa a un repetidor |
| Satélite | 15 minutos | Último recurso, por el coste mensual |

> La cobertura se mide en campo, estación por estación, antes de fijar el plazo. Los mapas de los operadores no sirven para esto.

## 3. Modalidades de despliegue

En servidores del cliente o en un centro de datos con conexión privada. También en Azure (Spain Central), con una VPN hacia la APN de las estaciones. Para maniobra a distancia recomendamos que el Front esté en dos nodos con sistemas de alimentación independientes.

## 4. Dimensionamiento

| Estaciones | Front (por nodo) | Aplicación | Bases de datos |
|---|---|---|---|
| Hasta 75 | 2 vCPU, 8 GB RAM | 4 vCPU, 16 GB RAM | 4 vCPU, 32 GB RAM, 500 GB |
| De 76 a 250 | 4 vCPU, 8 GB RAM | 8 vCPU, 32 GB RAM | 8 vCPU, 64 GB RAM, 1 TB |
| De 251 a 600 | 8 vCPU, 16 GB RAM | 2 nodos de 8 vCPU, 32 GB RAM | 16 vCPU, 128 GB RAM, 3 TB |

## 5. Integraciones

- Programa de abonados: importación de consumos por CSV, SFTP o API.
- SIG: capas WMS y WFS para ver la red sobre el mapa, e importación de sectores en GeoPackage o Shapefile.
- OrvaMant: una alarma puede abrir una orden de trabajo.
- OrvaGrid: envío de consumos eléctricos de los bombeos.
- Laboratorio: importación de analíticas en CSV.

### 5.1 API REST

| Método | Ruta | Descripción |
|---|---|---|
| GET | /api/v1/stations?municipality=12&status=offline | Estaciones sin comunicación de un municipio |
| GET | /api/v1/sectors/{id}/night-flow?days=30 | Caudal mínimo nocturno del último mes |
| GET | /api/v1/alarms?priority=1&acknowledged=false | Alarmas críticas sin reconocer |
| POST | /api/v1/consumptions/import | Carga de consumos facturados |

La API no expone maniobras. Solo se pueden ejecutar desde el cliente web o la app, con usuario identificado.

## 6. Seguridad

El agua es un servicio esencial y las maniobras tienen efecto físico, así que las medidas van más allá de las del resto de la gama.

- Doble factor obligatorio para cualquier usuario con permiso de maniobra.
- Doble confirmación de cada maniobra y registro de auditoría inalterable, conservado 5 años.
- Red de estaciones separada de la de oficina según el modelo de zonas y conductos de IEC 62443.
- TLS 1.2 o superior en todo acceso de usuario. Las comunicaciones con estaciones viajan por APN privada o VPN IPsec.
- Arquitectura alineada con el Esquema Nacional de Seguridad (Real Decreto 311/2022), categoría media. La declaración de aplicabilidad se entrega con el proyecto.

## 7. Límites probados

| Concepto | Límite |
|---|---|
| Estaciones remotas | 600 |
| Señales | 50.000 |
| Ciclo mínimo de consulta | 15 segundos |
| Tiempo de maniobra, de clic a confirmación de estado | Menos de 5 segundos por 4G |
| Históricos en línea | 5 años |

## 8. Copias y continuidad

RPO de 5 minutos y RTO de 1 hora. El paso del Front principal al de reserva es automático y tarda menos de 60 segundos. Las estaciones con IEC 60870-5-104 o DNP3 guardan los eventos durante el corte y los envían con su hora original.

## 9. Esfuerzo de implantación de referencia

| Concepto | Jornadas |
|---|---|
| AQU-01 Telecontrol de instalaciones | 12 fijas más 0,75 por estación |
| AQU-02 Alarmas y guardias | 6 |
| AQU-03 Sectores y balance hídrico | 14 |
| AQU-04 Calidad del agua | 8 |
| AQU-05 Bombeos y consumo energético | 10 |
| AQU-06 Informes y cuadro de mando | 6 |
| Medida de cobertura y replanteo en campo | 1 por cada 6 estaciones |
| Pruebas, arranque y formación | Entre 15 y 20 |
| Dirección del proyecto | 12 % del total anterior |

La instrumentación, los cuadros eléctricos, los PLC y su montaje no están incluidos en estas jornadas.

## 10. Mantenimiento y niveles de servicio

El mantenimiento se contrata por años, en uno de estos dos niveles. El precio se calcula sobre el importe de las licencias: un 18 % en el nivel Estándar y un 26 % en el Extendido.

| Prioridad | Estándar: respuesta | Estándar: resolución | Extendido: respuesta | Extendido: resolución |
|---|---|---|---|---|
| P1, servicio parado | 2 h laborables | 8 h laborables | 30 min (24×7) | 4 h (24×7) |
| P2, función afectada | 4 h laborables | 2 días laborables | 2 h laborables | 1 día laborable |
| P3, consulta o defecto menor | 1 día laborable | 5 días laborables | 1 día laborable | 5 días laborables |

El horario laborable es de lunes a viernes, de 8:00 a 18:00 (hora peninsular). Los tiempos de resolución son objetivos e incluyen las soluciones provisionales que devuelven el servicio.

Para explotaciones con maniobra a distancia recomendamos el nivel Extendido.

## 11. Historial técnico

| Versión | Fecha | Cambios técnicos |
|---|---|---|
| 3.8 | Abril de 2022 | .NET Framework 4.8. Fuera de soporte |
| 4.0 | Octubre de 2023 | Paso a .NET 6, históricos en TimescaleDB |
| 4.2 | Marzo de 2025 | .NET 8, Front en dos nodos, DNP3 |
| 4.3 | Junio de 2026 | .NET 10, doble factor obligatorio para maniobra |
