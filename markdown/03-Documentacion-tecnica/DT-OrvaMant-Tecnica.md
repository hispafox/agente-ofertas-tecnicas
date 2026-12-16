# OrvaMant. Arquitectura, integración y despliegue

**Documentación técnica**

| Dato | Valor |
|---|---|
| Sector | Industria, energía, sanidad, edificios e infraestructuras |
| Referencia | DT-MNT-5.4 |
| Versión del documento | 1.0 |
| Versión del producto | 5.4 |
| Fecha | 20 de abril de 2026 |
| Elaborado por | Equipo de ingeniería OrvaMant |

## 1. Arquitectura

OrvaMant es una aplicación web con una app móvil que trabaja sin conexión. El módulo de condición se despliega como servicio aparte, de modo que un pico de datos de sensores no frena las órdenes de trabajo.

| Componente | Función | Tecnología |
|---|---|---|
| OrvaMant Api | Lógica de negocio y API REST | ASP.NET Core 10 |
| OrvaMant Jobs | Generación de preventivo, avisos y sincronizaciones | Servicio .NET 10 |
| OrvaMant Condition | Ingesta de sensores, umbrales y anomalías | .NET 10 con ML.NET |
| Base de datos | Activos, órdenes, repuestos | SQL Server 2022 o PostgreSQL 16 |
| Series temporales | Lecturas de sensores (solo con MNT-06) | TimescaleDB sobre PostgreSQL 16 |
| Documentos | Manuales, fotos y certificados | Azure Blob Storage o carpeta en red |
| Cliente web | Oficina y portal de contratas | React con TypeScript |
| App móvil | Trabajo en campo | .NET MAUI con SQLite cifrado en el dispositivo |

## 2. Modalidades de despliegue

| Modalidad | Cuándo se recomienda | Consideraciones |
|---|---|---|
| SaaS en Azure (Spain Central) | Opción por defecto | Actualizaciones incluidas, base de datos separada por cliente |
| Azure del cliente | Políticas propias de nube | El cliente asume el consumo de Azure |
| En instalaciones del cliente | Sanidad, infraestructuras críticas, redes aisladas | Windows Server 2022 o 2025, o contenedores Linux. La app necesita acceso por VPN o proxy inverso |

## 3. Dimensionamiento en instalaciones del cliente

| Activos | Aplicación | Base de datos | Con MNT-06, además |
|---|---|---|---|
| Hasta 20.000 | 4 vCPU, 16 GB RAM | 4 vCPU, 16 GB RAM, 200 GB | 4 vCPU, 16 GB RAM, 500 GB |
| De 20.001 a 100.000 | 8 vCPU, 32 GB RAM | 8 vCPU, 32 GB RAM, 500 GB | 8 vCPU, 32 GB RAM, 1 TB |
| De 100.001 a 500.000 | 2 nodos de 8 vCPU, 32 GB RAM | 16 vCPU, 64 GB RAM, 1 TB | 16 vCPU, 64 GB RAM, 2 TB |

## 4. Integraciones

| Sistema | Mecanismo | Datos |
|---|---|---|
| SAP (ECC 6.0 y S/4HANA) | IDoc u OData | Centros de coste, pedidos, materiales |
| Dynamics 365 Business Central | API REST | Proveedores, pedidos, artículos |
| Sensores y pasarelas | MQTT, OPC UA, Modbus TCP | Lecturas para MNT-06 |
| OrvaMES | Eventos por RabbitMQ | Paradas que generan avisos |
| OrvaGrid | API y árbol de activos común (desde la 5.4) | Alarmas de planta, horas de funcionamiento |
| Directorio corporativo | OpenID Connect, SCIM | Altas y bajas de usuarios |
| HL7 y FHIR | No disponible | Requiere un motor de integración del cliente |

### 4.1 API REST

Documentada con OpenAPI 3.1. Autenticación OAuth 2.0 con credenciales de cliente para integraciones.

| Método | Ruta | Descripción |
|---|---|---|
| GET | /api/v3/assets?site=HOSP-01&criticality=A | Activos críticos de un centro |
| POST | /api/v3/requests | Crea una solicitud desde un sistema externo |
| GET | /api/v3/workorders?status=open&overdue=true | Órdenes abiertas fuera de plazo |
| POST | /api/v3/readings/batch | Carga lecturas de sensores por lotes de hasta 5.000 |

## 5. App móvil

La sincronización es incremental y por conflictos a nivel de campo. Una jornada típica de 12 órdenes con documentación ocupa entre 40 y 80 MB. Los datos se guardan cifrados con AES-256 y se borran a distancia desde la administración si el dispositivo se pierde. Se distribuye por las tiendas públicas o mediante Microsoft Intune.

## 6. Detección de anomalías

El servicio Condition entrena un modelo por equipo y variable con los datos de funcionamiento normal. Se vuelve a entrenar cada 30 días o después de una intervención que cambie el comportamiento del equipo. En cada alerta se guardan la variable, el valor esperado, el observado y el grado de desviación, para que el técnico entienda por qué ha saltado.

Requisitos de datos: 6 meses de histórico, una lectura cada 10 minutos como mínimo y menos de un 15 % de huecos.

## 7. Seguridad

- Inicio de sesión único con Microsoft Entra ID, AD FS o cualquier proveedor compatible con OpenID Connect. Doble factor según la política del cliente.
- Permisos por perfil, centro y familia de activos. Las contratas solo ven lo suyo.
- TLS 1.2 o superior, cifrado en reposo y registro de auditoría durante 24 meses.
- El servicio SaaS está incluido en el alcance de nuestra certificación ISO/IEC 27001 y en la del Esquema Nacional de Seguridad, categoría media (obtenida en enero de 2024).

## 8. Límites probados

| Concepto | Límite |
|---|---|
| Activos | 500.000 por instalación |
| Técnicos con app sincronizando a la vez | 300 |
| Tamaño máximo por foto o documento | 15 MB por foto, 100 MB por documento |
| Lecturas de sensores | 2.000 por segundo |
| Histórico de órdenes | Sin límite de tiempo |

## 9. Copias y continuidad

En SaaS, copia continua con recuperación a cualquier punto de los últimos 35 días, RPO de 5 minutos y RTO de 2 horas. En instalaciones del cliente, el RPO recomendado es de 15 minutos y el RTO de 4 horas. Si cae el servidor, los técnicos siguen trabajando con la app y sincronizan después.

## 10. Esfuerzo de implantación de referencia

| Concepto | Jornadas |
|---|---|
| MNT-01 Activos y ubicaciones | 10 fijas más 3 por cada 10.000 activos migrados |
| MNT-02 Correctivo y avisos | 6 |
| MNT-03 Preventivo y legal | 10 |
| MNT-04 Repuestos y almacén | 8 |
| MNT-05 App móvil | 6 |
| MNT-06 Condición y predictivo | 20 hasta 50 equipos, 8 más por cada 50 adicionales |
| MNT-07 Contratas y SLA | 7 |
| Integración con ERP | 12 |
| Pruebas, arranque y formación | 10 fijas más 2 por centro |
| Dirección del proyecto | 12 % del total anterior |

## 11. Mantenimiento y niveles de servicio

El mantenimiento se contrata por años, en uno de estos dos niveles. El precio se calcula sobre el importe de las licencias: un 18 % en el nivel Estándar y un 26 % en el Extendido.

| Prioridad | Estándar: respuesta | Estándar: resolución | Extendido: respuesta | Extendido: resolución |
|---|---|---|---|---|
| P1, servicio parado | 2 h laborables | 8 h laborables | 30 min (24×7) | 4 h (24×7) |
| P2, función afectada | 4 h laborables | 2 días laborables | 2 h laborables | 1 día laborable |
| P3, consulta o defecto menor | 1 día laborable | 5 días laborables | 1 día laborable | 5 días laborables |

El horario laborable es de lunes a viernes, de 8:00 a 18:00 (hora peninsular). Los tiempos de resolución son objetivos e incluyen las soluciones provisionales que devuelven el servicio.

En modalidad SaaS la disponibilidad comprometida es del 99,8 % mensual, sin contar las ventanas de mantenimiento avisadas con 5 días de antelación.

## 12. Historial técnico

| Versión | Fecha | Cambios técnicos |
|---|---|---|
| 4.9 | Noviembre de 2022 | .NET 6, app en Xamarin. Fuera de soporte |
| 5.0 | Mayo de 2024 | .NET 8, app reescrita en .NET MAUI, soporte de PostgreSQL |
| 5.2 | Febrero de 2025 | Servicio Condition con ML.NET y TimescaleDB |
| 5.4 | Abril de 2026 | .NET 10, API v3, aprovisionamiento SCIM |
