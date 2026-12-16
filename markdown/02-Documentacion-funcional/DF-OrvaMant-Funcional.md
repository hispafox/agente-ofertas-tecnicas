# OrvaMant. Gestión del mantenimiento de activos

**Documentación funcional**

| Dato | Valor |
|---|---|
| Sector | Industria, energía, sanidad, edificios e infraestructuras |
| Referencia | DF-MNT-5.4 |
| Versión del documento | 1.0 |
| Versión del producto | 5.4 |
| Fecha | 20 de abril de 2026 |
| Elaborado por | Equipo de producto OrvaMant |

## 1. Para qué sirve

OrvaMant es un GMAO: organiza el mantenimiento correctivo, el preventivo y el que exige la ley, y guarda el historial de cada equipo. Lo usan plantas industriales, parques de generación, hospitales y empresas que mantienen edificios de terceros.

La primera mejora que nota el cliente es saber qué tiene y en qué estado está. La segunda llega a los seis o nueve meses, cuando hay historial suficiente para decidir qué equipos conviene sustituir y qué revisiones sobran.

### 1.1 Perfiles de usuario

| Perfil | Uso principal |
|---|---|
| Solicitante | Comunica una avería desde la web o escaneando el QR del equipo, sin necesidad de formación |
| Técnico | Recibe órdenes de trabajo en el móvil, imputa horas y repuestos, adjunta fotos, cierra |
| Responsable de mantenimiento | Planifica, asigna, aprueba gastos y revisa indicadores |
| Almacén | Controla repuestos, mínimos y pedidos |
| Contrata externa | Accede solo a sus órdenes y sube partes y certificados |

## 2. Módulos

| Código | Módulo | Resumen | Contratación |
|---|---|---|---|
| MNT-01 | Activos y ubicaciones | Árbol de activos, fichas, documentación, garantías, QR | Base |
| MNT-02 | Correctivo y avisos | Solicitudes, órdenes de trabajo, prioridades, historial | Base |
| MNT-03 | Preventivo y legal | Planes por tiempo, uso o condición. Calendario de inspecciones reglamentarias | Opcional |
| MNT-04 | Repuestos y almacén | Existencias, mínimos, consumos por equipo, propuestas de compra | Opcional |
| MNT-05 | App móvil | Trabajo sin cobertura, fotos, firma, lectura de QR y NFC | Opcional |
| MNT-06 | Condición y predictivo | Lectura de sensores, umbrales y detección de anomalías | Opcional, desde la 5.2 |
| MNT-07 | Contratas y SLA | Contratos, tiempos comprometidos, penalizaciones, certificaciones | Opcional |

### 2.1 MNT-01 Activos y ubicaciones

El árbol admite hasta ocho niveles, del centro o la planta hasta el componente. Cada ficha reúne datos técnicos, manuales, garantía, coste acumulado y criticidad. La criticidad se calcula con una matriz que pondera seguridad, producción, medio ambiente y coste, y sirve para ordenar el trabajo cuando no se llega a todo.

### 2.2 MNT-02 Correctivo y avisos

Una solicitud se convierte en orden de trabajo con un clic y hereda equipo, ubicación y prioridad. El solicitante recibe un aviso cuando se asigna y cuando se cierra. Al cerrar, el técnico registra síntoma, causa y solución con una codificación propia de cada cliente.

### 2.3 MNT-03 Preventivo y legal

Los planes se disparan por calendario, por horas de uso, por ciclos o por condición. Se incluyen plantillas de gamas para baja tensión, climatización, protección contra incendios, aparatos a presión, ascensores y prevención de la legionela. Las plantillas son un punto de partida: el responsable técnico del cliente debe revisarlas y aprobarlas.

### 2.4 MNT-04 Repuestos y almacén

Controla existencias por almacén y por furgoneta. Cuando un repuesto baja del mínimo, genera una propuesta de compra que se envía al ERP.

### 2.5 MNT-05 App móvil

Funciona en iOS 16 o superior y Android 12 o superior. El técnico descarga su jornada por la mañana y puede trabajar todo el día sin cobertura. Al sincronizar, si otra persona ha cambiado la misma orden, la app enseña las dos versiones y pide elegir.

### 2.6 MNT-06 Condición y predictivo

Lee vibración, temperatura, presión o consumo, y trabaja en dos niveles. El primero son umbrales fijos, útiles desde el primer día. El segundo es la detección de anomalías: un modelo aprende el comportamiento normal del equipo y avisa cuando se desvía.

> La detección de anomalías necesita al menos 6 meses de histórico y una lectura cada 10 minutos. Sin esos datos solo se ofertan los umbrales. El sistema avisa de que algo se sale de lo normal, no predice la fecha de la avería.

### 2.7 MNT-07 Contratas y SLA

Para quien subcontrata mantenimiento o lo presta a terceros. Mide tiempos de respuesta y de resolución, calcula penalizaciones y avisa si a un técnico externo le caduca un carné o un seguro.

## 3. Proceso típico de una avería

1. Alguien escanea el QR del equipo y describe el problema, con foto si quiere.
2. El responsable confirma prioridad y asigna. Las urgencias de equipos críticos se asignan solas al técnico de guardia.
3. El técnico la recibe en el móvil, consulta el historial y actúa.
4. Imputa horas y repuestos, codifica la causa y cierra con firma.
5. El coste se acumula en la ficha del equipo y el solicitante recibe el aviso de cierre.

## 4. Indicadores

- MTBF y MTTR por equipo, familia y centro.
- Porcentaje de preventivo realizado en plazo y de inspecciones legales al día.
- Coste de mantenimiento por activo frente a su valor de reposición.
- Órdenes pendientes por antigüedad y por prioridad.
- Cumplimiento de SLA por contrata.

## 5. Qué no cubre

| Necesidad | Respuesta |
|---|---|
| Visualización de modelos BIM (IFC) | No disponible en la 5.4. Se puede enlazar a un visor externo desde la ficha del activo |
| Gestión clínica de electromedicina | Gestiona el mantenimiento de los equipos, no su uso clínico ni la conexión con la historia del paciente |
| Predicción de fecha de fallo | No se ofrece. MNT-06 detecta anomalías |
| Compras y facturación | Genera propuestas. El pedido y la factura siguen en el ERP |
| Gestión energética | La cubre OrvaGrid, que comparte el árbol de activos |

## 6. Qué necesitamos del cliente

- Inventario de activos en Excel, aunque esté incompleto. Si no existe, se presupuesta un levantamiento en campo a razón de unos 90 activos por técnico y día.
- Gamas de preventivo actuales y contratos de mantenimiento vigentes.
- Criterio de codificación de equipos, o acuerdo para adoptar el nuestro.
- Teléfonos o tabletas para los técnicos si se contrata MNT-05.

## 7. Historial de versiones

| Versión | Fecha | Novedades funcionales |
|---|---|---|
| 4.9 | Noviembre de 2022 | Firma en la app móvil |
| 5.0 | Mayo de 2024 | Portal para contratas y módulo MNT-07 |
| 5.2 | Febrero de 2025 | Módulo MNT-06 Condición y predictivo |
| 5.4 | Abril de 2026 | Asignación automática de guardias y árbol común con OrvaGrid |
