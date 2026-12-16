# Gestión del mantenimiento hospitalario. OrvaMant en 3 hospitales y 22 centros de salud

**Oferta técnica. Licitación pública**

| Dato | Valor |
|---|---|
| Cliente | Consorcio Hospitalario Vega Norte |
| Sector | Sanidad, administración pública |
| Referencia | OT-2024-022 |
| Versión del documento | 1.0 |
| Fecha | 5 de julio de 2024 |
| Elaborado por | Nuria Lasheras, consultora sénior |

## 1. Objeto y contenido del documento

Memoria técnica para el expediente CHVN-2024/037, «Sistema de gestión del mantenimiento de infraestructuras y equipamiento electromédico». Da respuesta a los criterios sometidos a juicio de valor, con un máximo de 49 puntos.

> Este documento no contiene precios ni datos evaluables mediante fórmula. Esa información va exclusivamente en el sobre correspondiente.

## 2. Comprensión del problema

El Consorcio mantiene unos 48.000 activos con tres herramientas distintas: un GMAO de 2011 en el hospital principal, hojas de cálculo en los otros dos y correo electrónico en los centros de salud. Consecuencia: nadie puede responder de forma rápida a preguntas sencillas, como cuántos respiradores tienen la revisión al día.

| Familia de activos | Unidades | Estado de la información |
|---|---|---|
| Equipos electromédicos | 9.200 | Inventario completo en el GMAO actual y en Excel |
| Climatización y agua | 14.300 | Inventario parcial |
| Instalación eléctrica y grupos | 8.700 | Inventario parcial |
| Protección contra incendios | 10.100 | Inventario de la contrata |
| Ascensores, gases medicinales y otros | 5.700 | Sin inventario fiable |
| Total | 48.000 | 11.000 pendientes de levantar en campo |

## 3. Solución técnica

Proponemos OrvaMant 5.0, publicado en mayo de 2024, instalado en el centro de datos del Consorcio. La elección de una instalación propia y no en la nube responde al apartado 4.2 del pliego.

| Módulo | Nombre | Aplicación |
|---|---|---|
| MNT-01 | Activos y ubicaciones | Árbol de centro, edificio, planta, sala y equipo. Etiqueta QR en cada activo |
| MNT-02 | Correctivo y avisos | El personal sanitario avisa escaneando el QR, sin usuario ni formación |
| MNT-03 | Preventivo y legal | Calendario reglamentario por centro |
| MNT-04 | Repuestos y almacén | 4 almacenes y 9 furgonetas |
| MNT-05 | App móvil | 64 técnicos propios |
| MNT-07 | Contratas y SLA | 11 contratas, con control de tiempos y penalizaciones |

### 3.1 Mantenimiento reglamentario

Cargaremos plantillas de gamas que el responsable técnico del Consorcio revisa y aprueba:

- Instalaciones térmicas: Real Decreto 1027/2007 (RITE).
- Baja tensión en quirófanos y salas de intervención: Real Decreto 842/2002, instrucción ITC-BT-38.
- Protección contra incendios: Real Decreto 513/2017.
- Prevención de la legionelosis: Real Decreto 487/2022.
- Equipos electromédicos: recomendaciones del fabricante y protocolo propio del servicio de electromedicina.

### 3.2 Arquitectura

Servidor de aplicación (8 vCPU, 32 GB RAM) y de base de datos SQL Server (8 vCPU, 32 GB RAM, 500 GB), según nuestra tabla para instalaciones de 20.001 a 100.000 activos. La app accede por la VPN corporativa. Inicio de sesión único con el directorio del Consorcio e integración con SAP S/4HANA para centros de coste, pedidos y materiales.

## 4. Cumplimiento del pliego

| Apartado | Requisito | Respuesta | Observación |
|---|---|---|---|
| 5.1 | Árbol de activos con 6 niveles como mínimo | Cumple | Hasta 8 |
| 5.2 | Aplicación móvil sin conexión | Cumple | iOS y Android |
| 5.3 | Calendario de inspecciones legales con avisos | Cumple | MNT-03 |
| 5.4 | Portal para empresas externas | Cumple | MNT-07 |
| 5.5 | Integración con SAP | Cumple | OData |
| 5.6 | Visualización de modelos BIM en formato IFC | No cumple | Enlace a un visor externo desde la ficha del activo |
| 5.7 | Mantenimiento predictivo con sensores | No cumple en esta versión | Previsto en una versión posterior, sin compromiso contractual |
| 5.8 | Conformidad con el ENS, categoría media | Cumple | Declaración de aplicabilidad para instalación propia |

Los apartados 5.6 y 5.7 figuran en el pliego como valorables, no como obligatorios.

## 5. Migración y levantamiento de inventario

1. Extracción del GMAO de 2011 y de las hojas de cálculo: 37.000 activos.
2. Limpieza y unificación de códigos, con validación de cada jefe de mantenimiento.
3. Levantamiento en campo de 11.000 activos, a unos 90 por técnico y día.
4. Etiquetado QR durante el propio levantamiento, en horario pactado con cada unidad.
5. Carga definitiva e informe de cuadre.

En quirófanos, UCI y urgencias el trabajo se hace acompañado por personal del servicio y fuera de las horas de mayor actividad.

## 6. Plan de trabajo

| Fase | Contenido | Meses | Hito |
|---|---|---|---|
| 1 | Análisis y codificación común | 1 y 2 | Criterio de codificación aprobado |
| 2 | Hospital principal: migración y arranque | 3 a 5 | Primer hospital en servicio |
| 3 | Levantamiento de inventario | 3 a 8 | 11.000 activos etiquetados |
| 4 | Segundo y tercer hospital | 6 a 8 | Tres hospitales en servicio |
| 5 | Centros de salud, en 4 grupos | 8 a 11 | 25 centros en servicio |
| 6 | Contratas, indicadores y recepción | 10 a 12 | Acta de recepción |

### 6.1 Dedicación del equipo

| Fase | Perfil | Jornadas |
|---|---|---|
| Análisis y codificación | Consultor | 18 |
| Configuración y migración | Consultor | 43,5 |
| Integración con SAP | Desarrollador | 12 |
| Levantamiento de inventario en campo | Técnico de campo | 122 |
| Pruebas y arranque en 25 centros | Consultor | 35 |
| Formación | Formador | 25 |
| Dirección del proyecto | Jefe de proyecto | 31 |
| Total |  | 286,5 |

## 7. Formación

Sesiones de 3 horas para técnicos, en grupos de 10. Para el personal sanitario, un cartel junto al QR y un vídeo de 2 minutos. No pediremos a nadie de planta que asista a un curso para poder comunicar una avería.

## 8. Riesgos

| Riesgo | Nivel | Qué haremos |
|---|---|---|
| Acceso a zonas críticas | Alto | Calendario semanal acordado con supervisión de enfermería |
| Códigos duplicados entre hospitales | Alto | Criterio común aprobado antes de migrar |
| Contratas que no usan el portal | Medio | Obligación incluida en los nuevos contratos, a cargo del Consorcio |
| Convivencia de dos sistemas | Bajo | Doble registro limitado a 15 días por hospital |

## Ficha interna de archivo

> Uso interno de Orvantia. Esta ficha se añadió al archivar la oferta y no forma parte del documento entregado al cliente.

| Dato | Valor |
|---|---|
| Resultado | Perdida. Segundos de cinco, con 78,4 puntos frente a 86,1 del adjudicatario |
| Importe ofertado | 286.900,00 € sin IVA. El adjudicatario ofertó 301.500,00 € |
| Productos | OrvaMant 5.0 |
| Jornadas ofertadas | 286,5 |
| Motivo del resultado | 38,5 puntos sobre 49 en juicio de valor. Perdimos 8 puntos por BIM y por predictivo, y el informe técnico señaló la falta de referencias en hospitales |
| Lo mejor valorado | El plan de levantamiento de inventario y el aviso por QR sin usuario |
| Lecciones | No fue el precio. Para hospitales conviene ir con un socio que aporte visor BIM y una referencia sanitaria. El predictivo ya existe desde la versión 5.2 (febrero de 2025), el BIM sigue sin estar disponible en la 5.4 |
| Reutilizable | Plan de levantamiento, listado de normativa y enfoque de formación. No reutilizar el apartado 5.7 del cuadro de cumplimiento, ha quedado antiguo |
