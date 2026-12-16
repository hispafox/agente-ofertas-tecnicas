# OrvaGrid. Arquitectura, integración y despliegue

**Documentación técnica**

| Dato | Valor |
|---|---|
| Sector | Energía, renovables, industria electrointensiva, grandes edificios |
| Referencia | DT-GRD-6.1 |
| Versión del documento | 1.0 |
| Versión del producto | 6.1 |
| Fecha | 11 de mayo de 2026 |
| Elaborado por | Equipo de ingeniería OrvaGrid |

## 1. Arquitectura

El volumen manda en el diseño: una planta fotovoltaica mediana genera más lecturas en un día que pedidos hace una empresa en un año. Por eso los datos de configuración van en una base relacional y las medidas en una base de series temporales.

| Componente | Función | Tecnología |
|---|---|---|
| OrvaGrid Collector | Lectura en campo y almacenamiento local de hasta 30 días | Servicio .NET 10 en pasarela industrial (Linux) |
| OrvaGrid Meter | Llamada a contadores de compañía | Servicio .NET 10 |
| OrvaGrid Api | Lógica de negocio y API REST | ASP.NET Core 10 |
| OrvaGrid Calc | Puntos calculados, líneas base, producción esperada | Servicio .NET 10 |
| Configuración | Árbol de puntos, usuarios, contratos | SQL Server 2022 o PostgreSQL 16 |
| Series temporales | Medidas y agregados | TimescaleDB sobre PostgreSQL 16 |
| Cliente web | Todos los perfiles | React con TypeScript |

## 2. Protocolos de campo

| Protocolo | Equipos | Soporte |
|---|---|---|
| IEC 60870-5-102 | Contadores de compañía y fiscales | Nativo, por IP o módem 4G |
| IEC 60870-5-104 | RTU y subestaciones | Nativo, solo lectura |
| Modbus TCP y RTU | Analizadores, inversores, estaciones meteorológicas | Nativo, con biblioteca de 140 mapas de registros |
| OPC UA | SCADA de planta y de aerogeneradores | Nativo |
| MQTT | Sensores y pasarelas de terceros | Nativo |
| Pulsos | Contadores de gas y agua | Con módulo de entradas digitales |
| IEC 61850 | Subestaciones | No soportado |

## 3. Modalidades de despliegue

La opción por defecto es SaaS en Azure (Spain Central), con la pasarela en casa del cliente. También se instala en la nube o en los servidores del cliente sobre contenedores Linux o Windows Server 2022 o superior. La pasarela inicia siempre la conexión hacia el servidor por el puerto 8883 (MQTT sobre TLS) o 443.

## 4. Dimensionamiento en instalaciones del cliente

| Puntos de medida | Aplicación | Series temporales | Disco para 24 meses |
|---|---|---|---|
| Hasta 500 | 4 vCPU, 16 GB RAM | 4 vCPU, 16 GB RAM | 300 GB |
| De 501 a 5.000 | 8 vCPU, 32 GB RAM | 8 vCPU, 64 GB RAM | 2 TB |
| De 5.001 a 20.000 | 2 nodos de 8 vCPU, 32 GB RAM | 16 vCPU, 128 GB RAM | 6 TB |

La pasarela estándar atiende 250 puntos con lectura cada minuto u 80 puntos con lectura cada 10 segundos.

## 5. Resolución y conservación de datos

| Tipo de dato | Resolución mínima | Conservación |
|---|---|---|
| Monitorización (GRD-02) | 1 minuto | 24 meses en bruto |
| Plantas renovables (GRD-05) | 10 segundos | 24 meses en bruto |
| Curva de compañía | 15 minutos | 10 años |
| Agregados horarios y diarios | 1 hora | 10 años |

## 6. Integraciones

| Sistema | Mecanismo | Datos |
|---|---|---|
| ERP | API REST o CSV por SFTP | Producción, centros de coste, facturas |
| OrvaMES | API REST | Unidades o toneladas por línea y turno |
| OrvaMant | API y árbol de activos común (desde la 6.1) | Órdenes de trabajo desde alarmas |
| Power BI | Vistas de solo lectura | Agregados e indicadores |
| Estaciones meteorológicas y datos de satélite | Modbus TCP o API del proveedor | Irradiancia, temperatura, viento |

### 6.1 API REST

| Método | Ruta | Descripción |
|---|---|---|
| GET | /api/v2/points/{id}/readings?from=&to=&res=15m | Serie de un punto con la resolución pedida |
| POST | /api/v2/production | Carga de producción para líneas base |
| GET | /api/v2/plants/{id}/losses?date=2026-05-01 | Reparto de pérdidas de una planta |
| GET | /api/v2/baselines/{id} | Modelo, variables y R² de una línea base |

## 7. Seguridad

- OpenID Connect con Microsoft Entra ID u otro proveedor. Permisos por centro, planta y tipo de dato.
- Cada pasarela tiene su propio certificado y se puede revocar sin afectar al resto.
- TLS 1.2 o superior, cifrado en reposo y auditoría durante 24 meses.
- Las conexiones de campo son de solo lectura por diseño: el Collector no implementa funciones de escritura en ningún protocolo.
- El servicio SaaS está dentro del alcance de la certificación ISO/IEC 27001 de Orvantia.

## 8. Límites probados

| Concepto | Límite |
|---|---|
| Puntos de medida por instalación | 20.000 |
| Plantas renovables | 150 |
| Lecturas almacenadas por segundo | 25.000 |
| Usuarios conectados a la vez | 250 |
| Respuesta de un gráfico anual por horas | Menos de 2 segundos |

## 9. Copias y continuidad

RPO de 5 minutos y RTO de 2 horas en SaaS, con disponibilidad comprometida del 99,8 % mensual. Si se corta la comunicación, la pasarela guarda hasta 30 días de datos y los envía en orden al reconectar. Los contadores de compañía conservan su propia curva, así que el hueco se recupera con una nueva llamada.

## 10. Esfuerzo de implantación de referencia

| Concepto | Jornadas |
|---|---|
| GRD-01 Telemedida y puntos de medida | 8 fijas más 1 por cada 15 puntos |
| GRD-02 Monitorización energética | 8 |
| GRD-03 Líneas base e indicadores | 12 |
| GRD-04 Factura y contratos | 10 |
| GRD-05 Plantas renovables | 14 fijas más 4 por planta |
| GRD-06 Informes y huella | 8 |
| Integración con ERP | 10 |
| Pruebas, arranque y formación | Entre 10 y 15 |
| Dirección del proyecto | 12 % del total anterior |

La instalación eléctrica de analizadores y transformadores de intensidad no está incluida. La ejecuta un instalador autorizado, del cliente o subcontratado.

## 11. Mantenimiento y niveles de servicio

El mantenimiento se contrata por años, en uno de estos dos niveles. El precio se calcula sobre el importe de las licencias: un 18 % en el nivel Estándar y un 26 % en el Extendido.

| Prioridad | Estándar: respuesta | Estándar: resolución | Extendido: respuesta | Extendido: resolución |
|---|---|---|---|---|
| P1, servicio parado | 2 h laborables | 8 h laborables | 30 min (24×7) | 4 h (24×7) |
| P2, función afectada | 4 h laborables | 2 días laborables | 2 h laborables | 1 día laborable |
| P3, consulta o defecto menor | 1 día laborable | 5 días laborables | 1 día laborable | 5 días laborables |

El horario laborable es de lunes a viernes, de 8:00 a 18:00 (hora peninsular). Los tiempos de resolución son objetivos e incluyen las soluciones provisionales que devuelven el servicio.

## 12. Historial técnico

| Versión | Fecha | Cambios técnicos |
|---|---|---|
| 5.3 | Septiembre de 2022 | .NET 6, medidas en SQL Server. Fuera de soporte |
| 5.6 | Noviembre de 2023 | Migración de medidas a TimescaleDB |
| 6.0 | Enero de 2025 | .NET 8, lectura cada 10 segundos, OPC UA para aerogeneradores |
| 6.1 | Mayo de 2026 | .NET 10, API v2, certificado propio por pasarela |
