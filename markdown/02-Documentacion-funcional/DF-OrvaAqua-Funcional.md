# OrvaAqua. Telecontrol y gestión de redes de agua

**Documentación funcional**

| Dato | Valor |
|---|---|
| Sector | Ciclo del agua, ayuntamientos, mancomunidades, operadores |
| Referencia | DF-AQU-4.3 |
| Versión del documento | 1.0 |
| Versión del producto | 4.3 |
| Fecha | 15 de junio de 2026 |
| Elaborado por | Equipo de producto OrvaAqua |

## 1. Para qué sirve

OrvaAqua supervisa y maniobra a distancia depósitos, bombeos, captaciones y estaciones de tratamiento, y ayuda a localizar el agua que se pierde por el camino. Está pensado para operadores pequeños y medianos: un equipo de ocho personas puede llevar con él las instalaciones de veinte municipios.

En la mayoría de los proyectos el ahorro viene de dos sitios. Se hacen menos desplazamientos para comprobar cosas que ahora se ven en pantalla, y las fugas se detectan en días porque el caudal nocturno de un sector sube y salta el aviso.

### 1.1 Perfiles de usuario

| Perfil | Uso principal |
|---|---|
| Operador de red | Vigila instalaciones, atiende alarmas, ejecuta maniobras |
| Técnico de guardia | Recibe alarmas en el móvil, las reconoce y consulta el estado desde casa |
| Responsable de explotación | Balance hídrico, sectores, consumo de bombeos |
| Calidad del agua | Cloro, pH, turbidez, seguimiento de analíticas |
| Ayuntamiento o gerencia | Cuadro de mando e informes |

## 2. Módulos

| Código | Módulo | Resumen | Contratación |
|---|---|---|---|
| AQU-01 | Telecontrol de instalaciones | Sinópticos, históricos, maniobras a distancia | Base |
| AQU-02 | Alarmas y guardias | Prioridades, escalado, calendario de guardias | Opcional |
| AQU-03 | Sectores y balance hídrico | Caudal mínimo nocturno, agua no registrada, fugas | Opcional |
| AQU-04 | Calidad del agua | Control en continuo y registro de analíticas | Opcional |
| AQU-05 | Bombeos y consumo energético | Horarios de bombeo según tarifa, rendimiento de equipos | Opcional |
| AQU-06 | Informes y cuadro de mando | Informes programados y vista por municipio | Opcional |

### 2.1 AQU-01 Telecontrol de instalaciones

Cada instalación tiene su sinóptico con niveles, caudales, presiones y estado de los equipos. Las maniobras (arrancar una bomba, cerrar una válvula) piden doble confirmación y dejan registro de quién, cuándo y desde dónde. Si la estación pierde la comunicación, la pantalla muestra el último dato con su hora y lo marca como no actualizado.

El automatismo local manda siempre. Si se pierde el enlace con el centro de control, el PLC de la estación sigue llenando el depósito por su cuenta.

### 2.2 AQU-02 Alarmas y guardias

Las alarmas tienen tres prioridades y se envían por notificación, SMS o llamada automática. Si el técnico de guardia no la reconoce en el tiempo fijado, pasa al siguiente de la lista. El calendario de guardias se gestiona en la misma herramienta.

### 2.3 AQU-03 Sectores y balance hídrico

Divide la red en sectores con caudalímetro de entrada. Cada madrugada calcula el caudal mínimo nocturno y lo compara con su histórico. El balance enfrenta agua captada, tratada, suministrada y registrada, y da el porcentaje de agua no registrada por municipio y por sector.

> El balance necesita los consumos facturados. Se importan del programa de abonados del cliente, normalmente cada dos o tres meses, así que el agua no registrada se conoce con ese retraso. El caudal nocturno, en cambio, es diario.

### 2.4 AQU-04 Calidad del agua

Registra cloro residual, pH, conductividad y turbidez en continuo, y guarda los resultados de laboratorio. Vigila los valores paramétricos del Real Decreto 3/2023 y prepara el fichero de carga para SINAC. El envío a SINAC lo realiza el gestor del abastecimiento, OrvaAqua no lo transmite de forma automática.

### 2.5 AQU-05 Bombeos y consumo energético

Propone horarios de bombeo para llenar los depósitos en las horas más baratas respetando niveles mínimos de garantía. Calcula kWh por metro cúbico en cada bombeo y avisa cuando el rendimiento de un grupo cae.

### 2.6 AQU-06 Informes y cuadro de mando

Vista resumida por municipio, pensada para quien no opera la red. Los informes mensuales se generan solos y se publican en un área privada para cada ayuntamiento.

## 3. Procesos habituales

### 3.1 Atención de una alarma fuera de horario

1. El nivel de un depósito baja del mínimo a las 3:12 y se genera una alarma de prioridad 1.
2. El técnico de guardia recibe la notificación y la reconoce en el móvil.
3. Revisa el sinóptico: la bomba está parada por disparo térmico.
4. Rearma a distancia si el procedimiento lo permite, o se desplaza.
5. La alarma se cierra con la causa anotada y queda en el informe del mes.

### 3.2 Localización de una fuga

1. El caudal nocturno de un sector pasa de 4 a 7 m³/h durante dos noches seguidas.
2. OrvaAqua avisa al responsable de explotación y estima la pérdida diaria.
3. El equipo acota la zona cerrando válvulas y acude con el correlador.
4. Tras la reparación se comprueba que el caudal nocturno vuelve a su valor normal.

## 4. Qué no cubre

| Necesidad | Respuesta |
|---|---|
| Telelectura de contadores domiciliarios | No incluida. Se importan los datos agregados de la plataforma que tenga el cliente |
| Facturación y gestión de abonados | No incluida |
| Simulación hidráulica | No incluida. Exporta consumos por sector en CSV para usarlos en EPANET |
| Envío automático a SINAC | No. Genera el fichero de carga |
| Mantenimiento de instalaciones | Lo cubre OrvaMant |
| Suministro de automatismos e instrumentación | No es software. Se subcontrata a un integrador y se oferta como partida separada |

## 5. Qué necesitamos del cliente

- Relación de instalaciones con coordenadas, suministro eléctrico y automatismo existente.
- Medida de cobertura 4G en cada estación. Sin ella no se puede cerrar el sistema de comunicaciones.
- Planos de la red y definición de sectores, si existen.
- Consumos facturados de los dos últimos años para el balance inicial.

## 6. Historial de versiones

| Versión | Fecha | Novedades funcionales |
|---|---|---|
| 3.8 | Abril de 2022 | Calendario de guardias |
| 4.0 | Octubre de 2023 | Balance hídrico por sector y adaptación al Real Decreto 3/2023 |
| 4.2 | Marzo de 2025 | Propuesta de horarios de bombeo según tarifa |
| 4.3 | Junio de 2026 | Área privada por ayuntamiento y avisos por llamada |
