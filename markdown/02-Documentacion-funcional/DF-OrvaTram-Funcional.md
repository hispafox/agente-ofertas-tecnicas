# OrvaTram. Tramitación y administración electrónica

**Documentación funcional**

| Dato | Valor |
|---|---|
| Sector | Administración local, organismos públicos, universidades |
| Referencia | DF-TRM-3.5 |
| Versión del documento | 1.0 |
| Versión del producto | 3.5 |
| Fecha | 7 de septiembre de 2026 |
| Elaborado por | Equipo de producto OrvaTram |

## 1. Para qué sirve

OrvaTram lleva un expediente desde que el ciudadano presenta la solicitud hasta que se archiva. Incluye registro, tramitación, firma, notificación, sede electrónica y archivo, con los requisitos de las leyes 39/2015 y 40/2015.

Está dimensionado para ayuntamientos de entre 5.000 y 150.000 habitantes, diputaciones y organismos con una plantilla de hasta 2.500 personas. Lo que más valoran los funcionarios no es la sede: es abrir un expediente por la mañana y ver qué tienen pendiente y qué plazo vence.

### 1.1 Perfiles de usuario

| Perfil | Uso principal |
|---|---|
| Ciudadano o empresa | Presenta solicitudes, consulta sus expedientes, recibe notificaciones |
| Oficina de atención | Registro presencial, digitalización, ayuda a personas sin medios electrónicos |
| Tramitador | Gestiona expedientes, pide informes, redacta resoluciones |
| Firmante | Firma desde el portafirmas, también en el móvil |
| Secretaría | Órganos colegiados, libros de actas y resoluciones |
| Archivo | Transferencias, calendario de conservación |

## 2. Módulos

| Código | Módulo | Resumen | Contratación |
|---|---|---|---|
| TRM-01 | Registro electrónico | Entrada y salida, digitalización, intercambio con otras administraciones | Base |
| TRM-02 | Expedientes y flujos | Catálogo de procedimientos, plazos, plantillas | Base |
| TRM-03 | Sede electrónica | Trámites, carpeta ciudadana, tablón de anuncios | Opcional |
| TRM-04 | Firma y portafirmas | Firma de empleado, sello de órgano, flujos de firma | Opcional |
| TRM-05 | Notificaciones | Notificación electrónica y en papel, control de plazos | Opcional |
| TRM-06 | Órganos colegiados | Convocatorias, actas, votaciones, certificados | Opcional |
| TRM-07 | Archivo electrónico | Índice electrónico, transferencias, conservación | Opcional |

### 2.1 TRM-01 Registro electrónico

Cada asiento recibe número, fecha y hora oficial, y un justificante firmado. La digitalización genera copia auténtica con los metadatos del Esquema Nacional de Interoperabilidad. Los asientos dirigidos a otra administración se envían por SIR.

### 2.2 TRM-02 Expedientes y flujos

Los procedimientos se diseñan en un editor gráfico: fases, responsables, plazos, documentos y condiciones. Se entregan 60 procedimientos tipo de administración local (licencias, padrón, subvenciones, personal, contratación menor, entre otros) que se adaptan a la ordenanza de cada entidad.

El tramitador trabaja con una bandeja ordenada por vencimiento. El sistema calcula plazos con el calendario de días inhábiles del municipio y avisa antes de que opere el silencio administrativo.

### 2.3 TRM-03 Sede electrónica

Catálogo de trámites, formularios guiados, carpeta ciudadana, tablón, verificación de documentos por código seguro y registro de apoderamientos. Cumple el Real Decreto 1112/2018 de accesibilidad con el nivel AA de WCAG 2.1. Se entrega en castellano y en otra lengua oficial o extranjera a elegir.

### 2.4 TRM-04 Firma y portafirmas

Firma con certificado de empleado público, sello electrónico y código seguro de verificación. El portafirmas admite firma en cadena o en paralelo, delegaciones por ausencia y firma desde el móvil.

### 2.5 TRM-05 Notificaciones

Pone la notificación a disposición en la sede y en la Dirección Electrónica Habilitada única a través de Notifica. Quien no esté obligado a relacionarse por medios electrónicos puede recibirla en papel. Controla los 10 días naturales tras los que una notificación electrónica sin abrir se entiende rechazada.

### 2.6 TRM-06 Órganos colegiados

Prepara pleno, junta de gobierno y comisiones: orden del día, documentación, asistencia, votación y acta. Enlaza el punto del acta con la grabación de la sesión si existe videoacta de un tercero.

### 2.7 TRM-07 Archivo electrónico

Al cerrar un expediente se forma el índice electrónico firmado y se aplica el calendario de conservación. Permite transferir a un archivo externo en el formato de intercambio del ENI.

## 3. Recorrido de una solicitud

1. La ciudadana entra en la sede con Cl@ve y rellena el formulario. Sus datos ya conocidos aparecen cargados.
2. El registro emite el justificante y abre el expediente en el área responsable.
3. El tramitador comprueba los datos. Las consultas a otras administraciones se hacen por la Plataforma de Intermediación y no se piden papeles a la interesada.
4. Se solicitan los informes internos y se prepara la propuesta de resolución con plantilla.
5. El órgano competente firma en el portafirmas.
6. Se notifica, se controla el plazo y el expediente pasa al archivo.

## 4. Qué no cubre

| Necesidad | Respuesta |
|---|---|
| Contabilidad y presupuesto | No incluida. Integración por servicios web con el programa del ayuntamiento |
| Padrón de habitantes | No incluido. Consulta de datos por servicio web |
| Gestión tributaria y recaudación | No incluida. Intercambio de datos y pago mediante pasarela |
| Licitación pública | No incluida. Enlaza con la Plataforma de Contratación del Sector Público |
| Grabación de plenos (videoacta) | No incluida. Se integra con productos de terceros |
| Redacción de ordenanzas o asesoría jurídica | No la prestamos |

## 5. Qué necesitamos del cliente

- Inventario de procedimientos, aunque sea una lista en Excel, y decisión sobre cuáles se tramitan primero.
- Una persona de secretaría y otra de informática con capacidad de decisión.
- Altas en los servicios comunes del Estado (Cl@ve, Notifica, SIR, Plataforma de Intermediación). Las solicita la propia entidad y conviene iniciarlas el primer día.
- Certificados de sede, de sello y de empleado público.
- Acceso a los datos del sistema anterior si hay migración.

## 6. Historial de versiones

| Versión | Fecha | Novedades funcionales |
|---|---|---|
| 3.0 | Enero de 2023 | Editor gráfico de procedimientos |
| 3.2 | Junio de 2024 | Módulo TRM-06 rehecho y firma desde el móvil |
| 3.4 | Septiembre de 2025 | Carpeta ciudadana con datos precargados |
| 3.5 | Septiembre de 2026 | Bandeja por vencimiento y 15 procedimientos tipo nuevos, hasta 60 |
