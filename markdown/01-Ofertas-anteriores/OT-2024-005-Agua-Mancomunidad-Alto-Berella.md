# Telecontrol y reducción de pérdidas en la red de abastecimiento. OrvaAqua en 64 instalaciones de 17 municipios

**Oferta técnica. Licitación pública**

| Dato | Valor |
|---|---|
| Cliente | Mancomunidad de Aguas del Alto Berella |
| Sector | Ciclo del agua, administración pública |
| Referencia | OT-2024-005 |
| Versión del documento | 1.0 |
| Fecha | 12 de febrero de 2024 |
| Elaborado por | Íñigo Beltza, responsable de infraestructuras |

## 1. Objeto y contenido del documento

Esta memoria responde al criterio de juicio de valor del expediente MAB-2023/118, «Suministro e implantación de un sistema de telecontrol y balance hídrico». Sigue el orden del apartado 7 del pliego de prescripciones técnicas para facilitar su valoración.

> Este documento no contiene precios ni datos evaluables mediante fórmula (precio, ampliación de garantía, reducción de plazo). Esa información va exclusivamente en el sobre correspondiente.

## 2. Comprensión del problema

La Mancomunidad abastece a 43.000 habitantes con un equipo de 11 personas. El 34 % del agua que entra en la red no llega a facturarse. Los depósitos se comprueban en persona, con una ruta que ocupa a dos operarios tres mañanas por semana, y las averías se conocen cuando llama un vecino.

| Tipo de instalación | Unidades | Situación actual |
|---|---|---|
| Depósitos | 28 | 9 con boya y aviso por SMS, el resto sin señal |
| Bombeos | 19 | Automatismo local, sin comunicación |
| Captaciones | 11 | Contador de lectura manual |
| Estaciones de tratamiento | 6 | Dos con SCADA propio aislado |
| Total | 64 |  |

El proyecto se enmarca en las ayudas para la digitalización del ciclo del agua, por lo que la justificación documental y el cumplimiento de plazos pesan tanto como la solución técnica.

## 3. Solución técnica

### 3.1 Estaciones remotas

Las 64 instalaciones se equipan con una RTU que comunica por IEC 60870-5-104 y guarda los eventos con su hora cuando pierde la conexión. El automatismo local sigue gobernando la instalación en todo momento: si cae el centro de control, los depósitos se siguen llenando.

Los trabajos de campo (cuadros, instrumentación y montaje) los realiza Automatismos Cierzo, S.L., empresa subcontratada e identificada en el sobre administrativo.

### 3.2 Comunicaciones

Red principal 4G con APN privada. En las estaciones donde la medida en campo dé una señal inferior a -100 dBm, se instalará radio UHF con repetidor. Esta memoria supone un máximo de 4 estaciones por radio.

### 3.3 Centro de control

OrvaAqua 4.0 en el centro de datos de la Mancomunidad, con una máquina virtual para comunicaciones, otra de aplicación y otra de base de datos, sobre dos servidores físicos con conmutación de la propia plataforma de virtualización.

### 3.4 Módulos

| Módulo | Nombre | Aplicación |
|---|---|---|
| AQU-01 | Telecontrol de instalaciones | 64 sinópticos, maniobra en bombeos y 22 válvulas motorizadas |
| AQU-02 | Alarmas y guardias | Sustituye al teléfono de guardia actual |
| AQU-03 | Sectores y balance hídrico | 31 sectores con caudalímetro de entrada |
| AQU-04 | Calidad del agua | Cloro en continuo en 28 depósitos y fichero de carga para SINAC |
| AQU-05 | Bombeos y consumo energético | Seguimiento de kWh por metro cúbico en 19 bombeos |
| AQU-06 | Informes y cuadro de mando | Informe mensual para cada uno de los 17 ayuntamientos |

## 4. Cumplimiento del pliego

| Apartado | Requisito | Respuesta | Observación |
|---|---|---|---|
| 7.1 | Protocolo abierto y normalizado con las estaciones | Cumple | IEC 60870-5-104 |
| 7.2 | Funcionamiento autónomo de la estación sin comunicación | Cumple | Lógica en la RTU |
| 7.3 | Doble confirmación en maniobras | Cumple | Con registro de auditoría |
| 7.4 | Cálculo diario de caudal mínimo nocturno por sector | Cumple | AQU-03 |
| 7.5 | Adaptación al Real Decreto 3/2023 | Cumple | Disponible desde la versión 4.0 |
| 7.6 | Envío de datos a SINAC | Cumple en parte | Se genera el fichero de carga. El envío lo hace la Mancomunidad |
| 7.7 | Exportación a modelo hidráulico | Cumple | CSV por sector para EPANET |
| 7.8 | Medidas del Esquema Nacional de Seguridad | Cumple | Categoría media, con declaración de aplicabilidad |

## 5. Organización y plan de trabajo

El plazo es el máximo del pliego, 10 meses. Se trabaja por grupos de municipios para que los primeros entren en servicio en el quinto mes.

| Fase | Contenido | Meses | Entregable |
|---|---|---|---|
| 1 | Replanteo y medida de cobertura en las 64 estaciones | 1 y 2 | Informe por estación |
| 2 | Centro de control y 10 estaciones piloto | 2 a 4 | Acta de pruebas en fábrica |
| 3 | Grupo A: 7 municipios, 27 estaciones | 4 a 6 | Acta de puesta en servicio |
| 4 | Grupo B: 10 municipios, 27 estaciones | 6 a 8 | Acta de puesta en servicio |
| 5 | Sectores, balance y calidad | 7 a 9 | Primer balance completo |
| 6 | Formación, documentación y recepción | 10 | Acta de recepción |

### 5.1 Dedicación del equipo

| Fase | Perfil | Jornadas |
|---|---|---|
| Medida de cobertura y replanteo | Técnico de campo | 11 |
| Centro de control y módulos funcionales | Consultor | 56 |
| Integración de 64 estaciones | Técnico de campo | 48 |
| Pruebas y puesta en servicio | Consultor | 12 |
| Formación | Formador | 6 |
| Dirección del proyecto | Jefe de proyecto | 16 |
| Total |  | 149 |

Estas jornadas corresponden al personal propio de Orvantia. La dedicación de la empresa de montaje se detalla en su plan de trabajo, anexo 3.

## 6. Formación

- Operadores de red: 3 sesiones de 4 horas, con maniobras reales sobre las estaciones piloto.
- Responsables de explotación: 2 sesiones de 4 horas sobre balance, sectores e informes.
- Ayuntamientos: sesión de 90 minutos en línea, que queda grabada.

## 7. Riesgos

| Riesgo | Nivel | Qué haremos |
|---|---|---|
| Cobertura insuficiente | Alto | Medida en campo en los dos primeros meses y solución por radio ya diseñada |
| Permisos de paso en captaciones | Medio | Lista de parcelas en la primera semana para que la tramite la Mancomunidad |
| Consumos facturados incompletos | Medio | Primer balance con los 12 municipios que ya tienen lectura digital |
| Invierno en instalaciones de montaña | Bajo | Las 9 estaciones por encima de 1.200 metros se montan antes de noviembre |

## Ficha interna de archivo

> Uso interno de Orvantia. Esta ficha se añadió al archivar la oferta y no forma parte del documento entregado al cliente.

| Dato | Valor |
|---|---|
| Resultado | Ganada. Adjudicación el 9 de abril de 2024, con 91,3 puntos sobre 100 (43 de 45 en juicio de valor) |
| Importe adjudicado | 612.400,00 € sin IVA, de los que 431.000,00 € corresponden a instrumentación y montaje subcontratados |
| Productos | OrvaAqua 4.0 |
| Jornadas ofertadas | 149 |
| Jornadas reales | 161 |
| Motivo del resultado | La mesa destacó el plan por grupos de municipios y la claridad del cuadro de cumplimiento, incluido el «cumple en parte» de SINAC |
| Desviaciones | 5 semanas de retraso. Hubo 7 estaciones sin cobertura 4G frente a las 4 previstas y se necesitó un segundo repetidor. La Mancomunidad concedió prórroga |
| Resultado para el cliente | Agua no registrada del 34 % al 26 % en el primer año de servicio |
| Lecciones | Reconocer un cumplimiento parcial no resta tanto como se teme y evita un problema en la recepción. Pedir las medidas de cobertura antes de ofertar, o limitar por escrito el número de estaciones por radio |
| Reutilizable | Cuadro de cumplimiento del pliego, aviso sobre separación de sobres y plan por grupos |
