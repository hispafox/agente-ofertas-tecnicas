# Control de producción y trazabilidad en planta. Implantación de OrvaMES en 14 líneas de estampación y soldadura

**Oferta técnica**

| Dato | Valor |
|---|---|
| Cliente | Troquelados Valdemira, S.A. |
| Sector | Industria, automoción |
| Referencia | OT-2023-014 |
| Versión del documento | 2.0 |
| Fecha | 17 de abril de 2023 |
| Validez de la oferta | 60 días |
| Elaborado por | Nuria Lasheras, consultora de industria |

## 1. Resumen

Troquelados Valdemira fabrica piezas estampadas y soldadas para tres fabricantes de automóviles. Hoy la producción se apunta en papel y se graba en SAP a la mañana siguiente, y reconstruir el origen de una pieza reclamada cuesta entre dos y tres días.

Proponemos implantar OrvaMES 7.4 en las 14 líneas de la planta, conectado con SAP, en 26 semanas. Al terminar, el encargado verá el estado de cada línea al momento, el OEE se calculará sin intervención manual y la trazabilidad de una pieza se consultará en menos de un minuto.

## 2. Situación de partida

Estos datos proceden de la visita del 14 de marzo de 2023 y de las dos reuniones posteriores con producción y calidad.

- 9 prensas (de 160 a 800 toneladas) y 5 células de soldadura robotizada, a 3 turnos, con 210 personas.
- SAP ECC 6.0 para órdenes, materiales y costes.
- 11 líneas con PLC Siemens S7-1200 o S7-1500. Las 3 prensas más antiguas no se pudieron abrir durante la visita y su PLC está pendiente de confirmar.
- OEE estimado por la dirección en un 62 %, sin desglose fiable de paradas.
- En 2022, una reclamación por soldadura obligó a revisar 11.400 piezas porque no se pudo acotar el lote. Coste: 84.000 €.

### 2.1 Objetivos acordados

| Objetivo | Hoy | Meta a 12 meses del arranque |
|---|---|---|
| OEE medio de la planta | 62 % (estimado) | 70 % (medido) |
| Tiempo para trazar una pieza | 2 a 3 días | Menos de 1 minuto |
| Grabación manual de partes en SAP | 3,5 horas al día | Ninguna |
| Autocontroles hechos a su hora | Sin dato | 95 % |

## 3. Solución propuesta

| Módulo | Nombre | Aplicación en Valdemira |
|---|---|---|
| MES-01 | Órdenes y secuenciación | Cola por prensa, agrupada por troquel para reducir cambios |
| MES-02 | Captura de planta | Golpes de prensa por contador, piezas soldadas por ciclo de robot |
| MES-03 | OEE y paradas | Árbol de tres niveles: avería, cambio de troquel, falta de material, calidad |
| MES-04 | Calidad en línea | Autocontrol dimensional cada 500 piezas y ensayo de rotura por turno |
| MES-05 | Trazabilidad y genealogía | De la bobina de acero al contenedor de expedición |

La bobina se identifica en la entrada a prensa con su colada. Cada contenedor de piezas estampadas hereda esa colada y, en soldadura, se registra qué contenedores alimentan cada conjunto. Así, ante una reclamación se sabe qué bobinas intervienen, y ante un defecto de una bobina, a qué envíos afecta.

## 4. Arquitectura e integración

- Servidor de aplicación (8 vCPU, 32 GB RAM) y de base de datos (8 vCPU, 64 GB RAM, 1 TB SSD) sobre la plataforma de virtualización del cliente.
- 2 pasarelas, una por nave, con almacenamiento local de hasta 72 horas si se corta la red.
- 14 terminales táctiles de 15 pulgadas, uno por línea.
- Integración con SAP ECC mediante IDoc: entrada de órdenes y materiales, salida de confirmaciones y consumos cada 5 minutos.
- Lectura de PLC por protocolo S7 nativo en 11 líneas.

## 5. Alcance

### 5.1 Incluido

- Análisis, configuración, conexión de las 14 líneas, integración con SAP, pruebas, formación y acompañamiento de dos semanas tras el arranque.
- Suministro de pasarelas y terminales.
- Formación de 12 usuarios de oficina y de 18 operarios formadores, que instruirán al resto de su turno.

### 5.2 No incluido

- Cableado de red en planta y puntos de alimentación de los terminales.
- Cambios en los programas de los PLC. Si hicieran falta, los ejecuta el mantenedor de cada máquina.
- Planificación de capacidad finita.
- Desarrollo en SAP fuera de los IDoc estándar.

### 5.3 Hipótesis

1. Las 3 prensas antiguas disponen de PLC con puerto Ethernet. Si no es así, el trabajo adicional se valora aparte.
2. El maestro de artículos y rutas de SAP está al día antes de la semana 6.
3. Valdemira asigna un responsable de producción con un 40 % de dedicación.

## 6. Plan de trabajo

| Fase | Contenido | Semanas | Hito |
|---|---|---|---|
| 1 | Análisis y diseño | 1 a 5 | Documento de diseño aprobado |
| 2 | Línea piloto: prensa 4 y célula 2 | 6 a 12 | Piloto en producción |
| 3 | Integración completa con SAP | 8 a 14 | Confirmaciones automáticas |
| 4 | Despliegue en el resto de líneas | 13 a 21 | 14 líneas conectadas |
| 5 | Calidad y trazabilidad | 16 a 23 | Simulacro de reclamación superado |
| 6 | Acompañamiento y cierre | 24 a 26 | Aceptación definitiva |

### 6.1 Esfuerzo

| Fase | Perfil | Jornadas |
|---|---|---|
| Análisis y diseño | Consultor | 14 |
| Configuración de módulos | Consultor | 46 |
| Conexión de 14 líneas | Técnico de campo | 35 |
| Integración con SAP | Desarrollador | 15 |
| Pruebas y arranque | Consultor | 12 |
| Formación | Formador | 8 |
| Dirección del proyecto | Jefe de proyecto | 16 |
| Total |  | 146 |

## 7. Riesgos

| Riesgo | Nivel | Qué haremos |
|---|---|---|
| PLC antiguos sin comunicaciones | Medio | Revisión de las 3 prensas en la semana 2, con alternativa de módulo de E/S |
| Maestros de SAP incompletos | Alto | Informe de calidad de datos en la semana 3 |
| Rechazo del operario al terminal | Medio | Operarios formadores de cada turno desde el piloto |
| Coincidencia con lanzamientos de modelo | Bajo | Calendario de paradas pactado con producción |

## 8. Valoración económica

| Concepto | Unidades | Precio unitario | Importe |
|---|---|---|---|
| Licencia base OrvaMES (MES-01 y MES-02) | 1 | 18.500,00 € | 18.500,00 € |
| Módulo MES-03 OEE y paradas | 1 | 5.200,00 € | 5.200,00 € |
| Módulo MES-04 Calidad en línea | 1 | 7.400,00 € | 7.400,00 € |
| Módulo MES-05 Trazabilidad y genealogía | 1 | 7.900,00 € | 7.900,00 € |
| Licencia por línea conectada | 14 | 1.450,00 € | 20.300,00 € |
| Pasarela de planta | 2 | 1.680,00 € | 3.360,00 € |
| Terminal táctil de 15 pulgadas | 14 | 890,00 € | 12.460,00 € |
| Servicios de implantación (146 jornadas, según el plan de trabajo) | 1 | 67.340,00 € | 67.340,00 € |
| Total del proyecto, IVA no incluido |  |  | 142.460,00 € |

El mantenimiento anual en nivel Estándar cuesta **10.674,00 €** (el 18 % de 59.300,00 € en licencias) y se factura aparte, por años completos, desde la aceptación definitiva.

Forma de pago: 30 % a la firma, 30 % con el piloto en producción, 30 % con las 14 líneas conectadas y 10 % a la aceptación definitiva.

## Ficha interna de archivo

> Uso interno de Orvantia. Esta ficha se añadió al archivar la oferta y no forma parte del documento entregado al cliente.

| Dato | Valor |
|---|---|
| Resultado | Ganada el 22 de mayo de 2023 |
| Importe adjudicado | 142.460,00 € |
| Productos | OrvaMES 7.4 |
| Jornadas ofertadas | 146 |
| Jornadas reales | 157 |
| Motivo del resultado | El cliente valoró el piloto temprano y el simulacro de reclamación como criterio de aceptación |
| Desviaciones | 11 jornadas más. Las 3 prensas antiguas tenían PLC S5 sin Ethernet y hubo que instalar módulos de E/S. Se facturaron 6 de las 11 como ampliación |
| Resultado para el cliente | OEE medido del 58 % en el arranque y del 69 % a los 12 meses. Trazabilidad de una pieza en 20 segundos |
| Lecciones | No cerrar una oferta sin el modelo de PLC de todas las máquinas. Medir el OEE real antes de comprometer una meta: el estimado de partida era optimista |
| Reutilizable | Apartados de alcance, riesgos y simulacro de reclamación |
