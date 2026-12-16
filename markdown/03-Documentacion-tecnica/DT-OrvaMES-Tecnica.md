# OrvaMES. Arquitectura, integración y despliegue

**Documentación técnica**

| Dato | Valor |
|---|---|
| Sector | Industria manufacturera, automoción, metal, alimentación |
| Referencia | DT-MES-8.2 |
| Versión del documento | 1.1 |
| Versión del producto | 8.2 |
| Fecha | 9 de marzo de 2026 |
| Elaborado por | Equipo de ingeniería OrvaMES |

## 1. Arquitectura

OrvaMES separa lo que tiene que funcionar pegado a la máquina de lo que puede vivir en un servidor central. La pasarela de planta lee los PLC y guarda los datos en local si se corta la red. El servidor aplica la lógica de negocio, habla con el ERP y sirve la web.

| Componente | Función | Tecnología |
|---|---|---|
| OrvaMES Gateway | Lectura de máquinas y almacenamiento local de hasta 72 h sin conexión | Servicio .NET 10 (Windows o Linux) |
| OrvaMES Api | Lógica de negocio y API REST | ASP.NET Core 10 |
| OrvaMES Worker | Cálculo de OEE, cierres de turno e integraciones | Servicio .NET 10 |
| Bus de mensajes | Comunicación entre pasarela, API y procesos | RabbitMQ 4 |
| Base de datos | Datos operativos e históricos | SQL Server 2022 Standard o Enterprise |
| Cliente web | Oficina y administración | React con TypeScript |
| Terminal de planta | Interfaz táctil para el operario | Navegador en modo quiosco (Windows 11 IoT o Android 12 o superior) |

La pasarela y el servidor se comunican siempre desde la planta hacia fuera. No hay que abrir puertos de entrada en la red industrial.

## 2. Modalidades de despliegue

### 2.1 En las instalaciones del cliente

Servidores con Windows Server 2022 o 2025, físicos o virtuales. Es la opción recomendada cuando la planta necesita seguir produciendo sin conexión a internet durante más de 72 horas.

### 2.2 En Azure

API y procesos en Azure App Service, base de datos en Azure SQL Managed Instance y bus en una máquina virtual. La región por defecto es Spain Central. La pasarela se queda siempre en planta.

### 2.3 Mixta

Una pasarela y un servidor local por planta, con consolidación de indicadores en Azure. Tiene sentido a partir de tres plantas.

## 3. Dimensionamiento

| Líneas | Servidor de aplicación | Servidor de base de datos | Pasarelas |
|---|---|---|---|
| Hasta 10 | 4 vCPU, 16 GB RAM | 4 vCPU, 32 GB RAM, 500 GB SSD | 1 |
| De 11 a 30 | 8 vCPU, 32 GB RAM | 8 vCPU, 64 GB RAM, 1 TB SSD | 2 o 3 |
| De 31 a 60 | 2 nodos de 8 vCPU, 32 GB RAM | 16 vCPU, 128 GB RAM, 2 TB SSD | 4 a 6 |

Cada pasarela atiende hasta 12 líneas con un ciclo de lectura de 1 segundo.

## 4. Conexión con máquinas

| Protocolo | Uso habitual | Soporte |
|---|---|---|
| OPC UA | Máquinas nuevas y SCADA | Nativo, con certificados |
| Siemens S7 | S7-1200 y S7-1500 | Nativo |
| Modbus TCP | Analizadores, variadores, básculas | Nativo |
| MQTT | Sensores y dispositivos IoT | Nativo |
| EtherNet/IP, PROFINET, otros | Rockwell, Omron y similares | A través de un servidor OPC UA de terceros, no incluido |
| Sin comunicaciones | PLC antiguos (S5 y equivalentes) o máquinas sin PLC | Módulo de E/S externo con señal de ciclo, se presupuesta aparte |

> Antes de cerrar una oferta hay que confirmar el modelo de PLC máquina a máquina. Un PLC sin puerto Ethernet añade entre 1 y 4 jornadas, según haya que instalar un módulo de E/S o un convertidor.

## 5. Integración con ERP y otros sistemas

| Sistema | Mecanismo | Datos |
|---|---|---|
| SAP ECC 6.0 | IDoc sobre RFC | Órdenes, confirmaciones, consumos |
| SAP S/4HANA | OData o IDoc | Órdenes, confirmaciones, consumos, lotes |
| Dynamics 365 Business Central | API REST | Órdenes, consumos, producción |
| Otros ERP | Tablas intermedias en SQL o ficheros CSV por SFTP | Según análisis |
| OrvaMant y OrvaLog | Eventos por el bus de mensajes | Avisos de avería, peticiones de material |

### 5.1 API REST

La API está documentada con OpenAPI 3.1 y versionada en la ruta. Ejemplos de uso frecuente:

| Método | Ruta | Descripción |
|---|---|---|
| GET | /api/v2/orders?line=L04&status=running | Órdenes en curso en una línea |
| POST | /api/v2/orders/{id}/declarations | Declara producción buena y rechazada |
| GET | /api/v2/oee?line=L04&from=2026-03-01&to=2026-03-31 | OEE de un periodo |
| GET | /api/v2/lots/{code}/genealogy?direction=forward | Destinos de un lote de materia prima |

## 6. Seguridad

- Autenticación por OpenID Connect con Microsoft Entra ID o AD FS. Los operarios entran con tarjeta o PIN en el terminal.
- Permisos por perfil y por planta. Un usuario puede ser administrador en una y lector en otra.
- TLS 1.2 o superior en todas las comunicaciones y cifrado en reposo de la base de datos (TDE).
- Registro de auditoría de altas, cambios y bajas, con valor anterior y posterior, conservado 24 meses.
- La pasarela se instala en una zona separada entre la red industrial y la de oficina, siguiendo el modelo de zonas y conductos de IEC 62443.

## 7. Límites probados

| Concepto | Límite |
|---|---|
| Líneas por instalación | 60 |
| Señales por pasarela | 1.200 por segundo sostenidas |
| Operarios conectados a la vez | 400 |
| Datos en línea | 36 meses. Los anteriores pasan a un archivo consultable |
| Búsqueda de genealogía | Menos de 5 segundos con 50 millones de unidades |

## 8. Copias y continuidad

Copia completa diaria y registro de transacciones cada 15 minutos, lo que deja un RPO de 15 minutos. El RTO es de 4 horas con un solo nodo y de 30 minutos con dos nodos y SQL Server en grupo de disponibilidad. Durante una caída del servidor, la pasarela sigue leyendo máquinas y reenvía los datos al recuperar la conexión.

## 9. Esfuerzo de implantación de referencia

Jornadas de 8 horas para una planta. Sirven para una primera estimación y se ajustan en el análisis.

| Concepto | Jornadas |
|---|---|
| MES-01 Órdenes y secuenciación | 12 |
| MES-02 Captura de planta | 10 fijas más 2,5 por línea conectada |
| MES-03 OEE y paradas | 8 |
| MES-04 Calidad en línea | 14 |
| MES-05 Trazabilidad y genealogía | 16 |
| MES-06 Recetas y lotes | 18 |
| MES-07 Documentación en puesto | 8 |
| Integración con SAP | 15 |
| Integración con Business Central | 12 |
| Integración con otros ERP | 20 |
| Pruebas, arranque y formación | Entre 15 y 25 |
| Dirección del proyecto | 12 % del total anterior |

## 10. Mantenimiento y niveles de servicio

El mantenimiento se contrata por años, en uno de estos dos niveles. El precio se calcula sobre el importe de las licencias: un 18 % en el nivel Estándar y un 26 % en el Extendido.

| Prioridad | Estándar: respuesta | Estándar: resolución | Extendido: respuesta | Extendido: resolución |
|---|---|---|---|---|
| P1, servicio parado | 2 h laborables | 8 h laborables | 30 min (24×7) | 4 h (24×7) |
| P2, función afectada | 4 h laborables | 2 días laborables | 2 h laborables | 1 día laborable |
| P3, consulta o defecto menor | 1 día laborable | 5 días laborables | 1 día laborable | 5 días laborables |

El horario laborable es de lunes a viernes, de 8:00 a 18:00 (hora peninsular). Los tiempos de resolución son objetivos e incluyen las soluciones provisionales que devuelven el servicio.

Cada año se publica al menos una versión menor. Se da soporte a la versión vigente y a las dos anteriores.

## 11. Historial técnico

| Versión | Fecha | Cambios técnicos |
|---|---|---|
| 7.4 | Marzo de 2023 | .NET 6, SQL Server 2019. Fuera de soporte |
| 8.0 | Febrero de 2024 | .NET 8, pasarela también en Linux |
| 8.1 | Octubre de 2024 | Conector OData para SAP S/4HANA |
| 8.2 | Marzo de 2026 | .NET 10, RabbitMQ 4, API v2. La API v1 se retira en marzo de 2027 |
