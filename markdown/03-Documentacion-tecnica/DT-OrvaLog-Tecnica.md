# OrvaLog. Arquitectura, integración y despliegue

**Documentación técnica**

| Dato | Valor |
|---|---|
| Sector | Logística, distribución, frío, alimentación, comercio |
| Referencia | DT-LOG-7.2 |
| Versión del documento | 1.0 |
| Versión del producto | 7.2 |
| Fecha | 6 de julio de 2026 |
| Elaborado por | Equipo de ingeniería OrvaLog |

## 1. Arquitectura

En un almacén, un segundo de espera por lectura son horas de trabajo al cabo del mes. El servicio que atiende a los terminales está separado del resto para que un informe pesado o una carga del ERP no lo frenen.

| Componente | Función | Tecnología |
|---|---|---|
| OrvaLog Floor | Tareas y confirmaciones de terminales y voz | ASP.NET Core 10 con SignalR |
| OrvaLog Api | Lógica de negocio, administración e integraciones | ASP.NET Core 10 |
| OrvaLog Engine | Oleadas, recorridos, reposición | Servicio .NET 10 |
| OrvaLog Link | Conexión con sistemas WCS de automatización | Servicio .NET 10, un proceso por automatismo |
| Bus de mensajes | Comunicación entre servicios | RabbitMQ 4 |
| Base de datos | Existencias, tareas, histórico | SQL Server 2022 |
| Terminales | Aplicación de radiofrecuencia y voz | App Android 12 o superior |
| Cliente web | Oficina | React con TypeScript |

## 2. Modalidades de despliegue

Lo habitual es un servidor en el propio centro o en el centro de datos del cliente, porque el almacén no puede parar si cae internet. El despliegue en Azure (Spain Central) es viable con doble línea de comunicaciones y se desaconseja cuando existe LOG-08.

> La versión 7.2 no trabaja sin conexión en el terminal. Si se pierde la wifi, la tarea en curso se conserva 10 minutos y se reanuda al volver. Por eso el estudio de cobertura es un requisito y no una recomendación.

## 3. Dimensionamiento

| Terminales a la vez | Aplicación | Base de datos | Disco |
|---|---|---|---|
| Hasta 40 | 4 vCPU, 16 GB RAM | 4 vCPU, 32 GB RAM | 300 GB SSD |
| De 41 a 120 | 8 vCPU, 32 GB RAM | 8 vCPU, 64 GB RAM | 1 TB SSD |
| De 121 a 250 | 2 nodos de 8 vCPU, 32 GB RAM | 16 vCPU, 128 GB RAM | 2 TB NVMe |

## 4. Integraciones

| Sistema | Mecanismo | Datos |
|---|---|---|
| SAP (ECC 6.0 y S/4HANA) | IDoc u OData | Artículos, pedidos, entregas, existencias |
| Dynamics 365 Business Central | API REST | Artículos, pedidos, recepciones, envíos |
| Otros ERP | Tablas intermedias en SQL o CSV por SFTP | Según análisis |
| EDI | Ficheros DESADV y ORDERS a través del proveedor EDI del cliente | Avisos de entrega, pedidos |
| TMS | API REST o CSV | Rutas, horas de salida, vehículos |
| WCS | TCP, OPC UA o API REST del fabricante | Órdenes de movimiento y confirmaciones |
| Sondas de temperatura | Modbus TCP o MQTT | Temperatura por cámara |
| OrvaMES | Eventos por el bus | Entradas de producción, peticiones de material |

### 4.1 API REST

| Método | Ruta | Descripción |
|---|---|---|
| GET | /api/v3/stock?sku=10452&status=available | Existencias disponibles de un artículo |
| POST | /api/v3/orders | Alta de pedido |
| GET | /api/v3/lots/{lot}/shipments | Envíos que contienen un lote |
| POST | /api/v3/receipts/{id}/lines | Líneas recibidas de una entrega |

## 5. Equipamiento compatible

| Elemento | Requisito |
|---|---|
| Terminales | Android 12 o superior, lector 2D. Con Android Enterprise para gestionarlos a distancia |
| Congelado | Equipos con pantalla y batería calefactadas, certificados hasta -30 °C, protección IP65 |
| Impresoras | Lenguaje ZPL |
| Voz | Auriculares Bluetooth con cancelación de ruido, sin marca obligatoria |
| Wifi | Wi-Fi 5 o 6, itinerancia rápida 802.11r, -67 dBm como mínimo en cualquier ubicación |

## 6. Seguridad

- Usuarios de oficina con OpenID Connect y Microsoft Entra ID. Operarios con código personal o tarjeta.
- Permisos por almacén, zona y tipo de operación. Los ajustes de inventario por encima de un importe requieren segunda aprobación.
- TLS 1.2 o superior, cifrado en reposo y auditoría de movimientos durante 5 años.
- Separación de datos por depositante en operadores que almacenan para terceros.

## 7. Límites probados

| Concepto | Límite |
|---|---|
| Ubicaciones por centro | 150.000 |
| Centros por instalación | 12 |
| Terminales a la vez | 250 |
| Líneas de pedido al día por centro | 40.000 |
| Respuesta a una lectura | Menos de 300 ms en el 95 % de los casos |

## 8. Copias y continuidad

Con un nodo, RPO de 15 minutos y RTO de 4 horas. Con dos nodos y grupo de disponibilidad, RPO prácticamente nulo y RTO de 15 minutos. Se entrega además un procedimiento en papel para las primeras horas de una caída, con listados de ubicación que se generan cada noche.

## 9. Esfuerzo de implantación de referencia

| Concepto | Jornadas |
|---|---|
| LOG-01 Maestro y ubicaciones | 10 |
| LOG-02 Entradas y recepción | 8 |
| LOG-03 Preparación y expedición | 14 |
| LOG-04 Inventario | 6 |
| LOG-05 Frío y caducidades | 9 |
| LOG-06 Radiofrecuencia y voz | 8 fijas más 0,2 por terminal |
| LOG-07 Muelles y transporte | 9 |
| LOG-08 Automatización | 25 por cada automatismo |
| Integración con SAP | 15 |
| Integración con Business Central | 12 |
| Integración con otros ERP | 20 |
| Centro adicional con la misma configuración | 40 % de los módulos |
| Pruebas, arranque y formación | 15 fijas más 8 por centro |
| Dirección del proyecto | 12 % del total anterior |

## 10. Mantenimiento y niveles de servicio

El mantenimiento se contrata por años, en uno de estos dos niveles. El precio se calcula sobre el importe de las licencias: un 18 % en el nivel Estándar y un 26 % en el Extendido.

| Prioridad | Estándar: respuesta | Estándar: resolución | Extendido: respuesta | Extendido: resolución |
|---|---|---|---|---|
| P1, servicio parado | 2 h laborables | 8 h laborables | 30 min (24×7) | 4 h (24×7) |
| P2, función afectada | 4 h laborables | 2 días laborables | 2 h laborables | 1 día laborable |
| P3, consulta o defecto menor | 1 día laborable | 5 días laborables | 1 día laborable | 5 días laborables |

El horario laborable es de lunes a viernes, de 8:00 a 18:00 (hora peninsular). Los tiempos de resolución son objetivos e incluyen las soluciones provisionales que devuelven el servicio.

Para almacenes con turno de noche recomendamos el nivel Extendido.

## 11. Historial técnico

| Versión | Fecha | Cambios técnicos |
|---|---|---|
| 6.4 | Febrero de 2023 | .NET 6, terminales Windows CE retirados. Fuera de soporte |
| 7.0 | Mayo de 2024 | .NET 8, OrvaLog Link, entorno de ensayo |
| 7.1 | Septiembre de 2025 | Reconocimiento de voz en el propio terminal |
| 7.2 | Julio de 2026 | .NET 10, API v3, RabbitMQ 4 |
