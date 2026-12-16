# Documentos para un agente de ofertas técnicas

Base de conocimiento de ejemplo para practicar con un agente de Copilot que redacta ofertas técnicas. Contiene 8 ofertas anteriores y la documentación funcional y técnica de 6 productos de software.

> **Todo es ficticio.** Orvantia Sistemas, sus productos, sus clientes, las personas, los importes y los resultados son inventados. Las normas y los protocolos citados (leyes, reales decretos, ISO, IEC) sí existen, pero su aplicación en los textos es de ejemplo y no sirve como asesoramiento.

## Ofertas anteriores

| Oferta | Sector | Productos | Resultado |
|---|---|---|---|
| OT-2023-014 Troquelados Valdemira | Automoción | OrvaMES | Ganada |
| OT-2023-041 Cerámicas Montelar | Energía, cerámica | OrvaGrid | Ganada |
| OT-2024-005 Mancomunidad del Alto Berella | Agua, licitación pública | OrvaAqua | Ganada |
| OT-2024-022 Consorcio Hospitalario Vega Norte | Sanidad, licitación pública | OrvaMant | Perdida |
| OT-2024-031 Frigoríficos Nortemar | Logística de congelado | OrvaLog | Ganada |
| OT-2025-012 Heliovega Renovables | Energía, renovables | OrvaGrid y OrvaMant | Ganada |
| OT-2025-027 Lácteos Prado Umbrío | Alimentación | OrvaMES y OrvaLog | Perdida |
| OT-2026-019 Ayuntamiento de Valdorrego | Administración local, licitación pública | OrvaTram | Pendiente |

## Productos

Cada uno tiene un documento funcional (qué hace, qué no cubre, qué necesita del cliente) y uno técnico (arquitectura, integraciones, límites, esfuerzo de implantación, niveles de servicio).

| Producto | Qué es | Versión vigente |
|---|---|---|
| OrvaMES | Ejecución y control de la fabricación | 8.2 |
| OrvaMant | Gestión del mantenimiento de activos | 5.4 |
| OrvaGrid | Gestión energética y supervisión de renovables | 6.1 |
| OrvaAqua | Telecontrol y gestión de redes de agua | 4.3 |
| OrvaLog | Gestión de almacenes | 7.2 |
| OrvaTram | Tramitación electrónica | 3.5 |

## Cómo usarlo en el agente

1. Descarga el repositorio (Code > Download ZIP) y descomprímelo.
2. Sube al agente los 20 Word de las carpetas `01`, `02` y `03`, o déjalos en una biblioteca de SharePoint y conecta esa biblioteca.
3. La carpeta `markdown` tiene el mismo contenido en texto. Usa una versión o la otra, no las dos, para que el agente no encuentre todo repetido.

## Qué conviene decirle al agente en sus instrucciones

- La «Ficha interna de archivo» del final de cada oferta es de uso interno. Sirve para aprender de lo que funcionó, nunca para copiarla en un documento de cliente.
- Las ofertas antiguas citan versiones que ya no son las vigentes. Para describir un producto manda la documentación de las carpetas `02` y `03`.
- En las licitaciones públicas la memoria técnica no lleva precios.
- Una oferta perdida o pendiente no se puede citar como referencia.
- Si la documentación dice que algo no se cubre, la oferta también tiene que decirlo.
