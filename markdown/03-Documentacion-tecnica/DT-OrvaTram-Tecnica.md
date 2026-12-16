# OrvaTram. Arquitectura, interoperabilidad y seguridad

**Documentación técnica**

| Dato | Valor |
|---|---|
| Sector | Administración local, organismos públicos, universidades |
| Referencia | DT-TRM-3.5 |
| Versión del documento | 1.0 |
| Versión del producto | 3.5 |
| Fecha | 7 de septiembre de 2026 |
| Elaborado por | Equipo de ingeniería OrvaTram |

## 1. Arquitectura

La sede que ve el ciudadano y la aplicación que usan los empleados son dos publicaciones distintas, en zonas de red separadas. Un pico de visitas el último día de plazo de una subvención no afecta a quien está tramitando.

| Componente | Función | Tecnología |
|---|---|---|
| OrvaTram Sede | Portal público, formularios, carpeta ciudadana | ASP.NET Core 10, React |
| OrvaTram Gestión | Aplicación interna de registro y tramitación | ASP.NET Core 10, React |
| OrvaTram Flow | Motor de procedimientos y plazos | Servicio .NET 10 |
| OrvaTram Interop | Conexión con servicios comunes del Estado | Servicio .NET 10 |
| OrvaTram Sign | Firma, sellado y validación | Servicio .NET 10, formatos PAdES y XAdES |
| Base de datos | Expedientes, registro, auditoría | PostgreSQL 16 o SQL Server 2022 |
| Gestor documental | Documentos y metadatos ENI | Azure Blob Storage con inmutabilidad, o almacenamiento S3 compatible |

## 2. Modalidades de despliegue

| Modalidad | Cuándo se recomienda | Consideraciones |
|---|---|---|
| SaaS en Azure (Spain Central) | Ayuntamientos sin equipo de sistemas | Dentro del alcance de nuestra certificación ENS categoría media |
| Nube o centro de datos de la diputación | Servicio compartido por varios municipios | Una instalación, datos separados por entidad |
| En instalaciones de la entidad | Entidades con centro de datos propio | La entidad debe acreditar su propia conformidad con el ENS |

## 3. Dimensionamiento en instalaciones de la entidad

| Empleados | Aplicación | Base de datos | Documentos, crecimiento anual |
|---|---|---|---|
| Hasta 300 | 2 nodos de 4 vCPU, 16 GB RAM | 4 vCPU, 32 GB RAM | 400 GB |
| De 301 a 1.000 | 2 nodos de 8 vCPU, 32 GB RAM | 8 vCPU, 64 GB RAM | 1,2 TB |
| De 1.001 a 2.500 | 4 nodos de 8 vCPU, 32 GB RAM | 16 vCPU, 128 GB RAM | 3 TB |

## 4. Interoperabilidad con servicios comunes

| Servicio | Uso | Estado |
|---|---|---|
| Cl@ve | Identificación de ciudadanos | Integrado |
| @firma y TS@ | Validación de certificados y sellado de tiempo | Integrado |
| SIR (SICRES 4.0) | Intercambio de asientos registrales | Integrado |
| Notifica y DEHú | Puesta a disposición de notificaciones | Integrado |
| Plataforma de Intermediación de Datos | Verificación de datos sin pedir documentos | Integrado, hay que autorizar cada consulta |
| DIR3 | Directorio de unidades orgánicas | Integrado, actualización diaria |
| Apodera | Registro de apoderamientos | Integrado |
| InSide y Archive | Intercambio y archivo de expedientes ENI | Exportación compatible |
| Pasarela de pago | Pago de tasas | Mediante la pasarela contratada por la entidad |

> El plazo de alta en estos servicios no depende de Orvantia. En proyectos anteriores ha tardado entre 3 y 10 semanas.

## 5. Otras integraciones

- Contabilidad, padrón y tributos: servicios web REST o SOAP del fabricante correspondiente. Cada conexión se analiza y se presupuesta por separado.
- Directorio de empleados: Microsoft Entra ID o Active Directory.
- Cuadro de mando: vistas de solo lectura para Power BI.

### 5.1 API REST

| Método | Ruta | Descripción |
|---|---|---|
| GET | /api/v2/cases/{id} | Datos y estado de un expediente |
| POST | /api/v2/registry/entries | Crea un asiento de entrada |
| GET | /api/v2/cases?unit=URB&dueInDays=5 | Expedientes de una unidad que vencen en 5 días |
| GET | /api/v2/documents/{csv} | Documento por su código seguro de verificación |

## 6. Migración de datos

La migración se hace en tres cargas: una de prueba, otra de validación con usuarios y la definitiva en un fin de semana. Se trasladan asientos de registro, expedientes abiertos y terceros. Los expedientes cerrados se cargan en el archivo en modo consulta, sin convertirlos en procedimientos activos.

Se entrega un informe de cuadre con el número de asientos, expedientes y documentos en origen y destino, y la huella digital de cada documento migrado.

## 7. Seguridad

- Conforme con el Esquema Nacional de Seguridad (Real Decreto 311/2022) y el de Interoperabilidad (Real Decreto 4/2010).
- Empleados con doble factor mediante Microsoft Entra ID o certificado.
- TLS 1.2 o superior, cifrado en reposo y separación de redes entre sede y gestión.
- Registro de actividad según el perfil de la entidad, conservado un mínimo de 2 años. Incluye consultas, no solo cambios.
- Tratamiento de datos personales con contrato de encargado según el artículo 28 del RGPD. Los datos no salen de la Unión Europea.

## 8. Límites probados

| Concepto | Límite |
|---|---|
| Empleados | 2.500 |
| Expedientes nuevos al año | 400.000 |
| Tamaño por documento | 100 MB |
| Solicitudes simultáneas en sede | 1.500 |
| Firmas en un lote del portafirmas | 200 |

## 9. Copias y continuidad

En SaaS, disponibilidad comprometida del 99,8 % mensual, RPO de 5 minutos y RTO de 2 horas. Si la sede no está disponible, se publica el aviso de incidencia técnica que permite a la entidad ampliar plazos según el artículo 32.4 de la Ley 39/2015.

## 10. Esfuerzo de implantación de referencia

| Concepto | Jornadas |
|---|---|
| TRM-01 Registro electrónico | 14 |
| TRM-02 Expedientes y flujos | 18 fijas más 1,5 por procedimiento modelado |
| TRM-03 Sede electrónica | 15 |
| TRM-04 Firma y portafirmas | 8 |
| TRM-05 Notificaciones | 9 |
| TRM-06 Órganos colegiados | 10 |
| TRM-07 Archivo electrónico | 14 |
| Migración de datos | Entre 20 y 40, según el origen |
| Integración con un sistema municipal | 10 por sistema |
| Pruebas, arranque y formación | 10 fijas más 1 por cada 15 empleados |
| Dirección del proyecto | 12 % del total anterior |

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
| 3.0 | Enero de 2023 | .NET 6. Fuera de soporte |
| 3.2 | Junio de 2024 | .NET 8, PostgreSQL como opción, SICRES 4.0 |
| 3.4 | Septiembre de 2025 | Gestor documental con inmutabilidad |
| 3.5 | Septiembre de 2026 | .NET 10, API v2, lotes de hasta 200 firmas |
