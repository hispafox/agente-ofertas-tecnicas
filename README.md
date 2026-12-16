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

## Qué hay en el repositorio

| Archivo o carpeta | Para qué sirve |
|---|---|
| `habilidad-ofertas-tecnicas-orvantia.zip` | Habilidad para el agente, con los 20 documentos dentro |
| `instrucciones-agente.txt` | Texto para el campo «Instrucciones» del agente |
| `01-Ofertas-anteriores`, `02-Documentacion-funcional`, `03-Documentacion-tecnica` | Los 20 documentos en Word |
| `markdown` | Los mismos 20 documentos en texto |
| `04-Requisitos-de-prueba` | 8 peticiones de clientes para probar el agente. Pega cada archivo entero en el chat, en una conversación nueva. `00-guia-de-correccion.txt` dice qué debería detectar en cada una |

## Cómo montar el agente en Copilot

Estos pasos son para Agent Builder, en la pestaña **Configurar**. No hace falta poder subir documentos sueltos.

1. Descarga `habilidad-ofertas-tecnicas-orvantia.zip` e `instrucciones-agente.txt`.
2. En **Habilidades**, pulsa **Agregar** y sube el `.zip` tal cual, sin descomprimirlo.
3. Copia todo el contenido de `instrucciones-agente.txt` en el campo **Instrucciones**. Ocupa menos de los 8.000 caracteres que admite.
4. Puedes dejar **Conocimiento** vacío. Añadir la URL de este repositorio no estropea nada, pero tampoco hace falta: la habilidad ya lleva los documentos y Copilot solo encuentra las páginas web que Bing tiene indexadas.
5. Apaga **Búsqueda en la Web**, para que no mezcle datos de otros fabricantes.

Para comprobar que funciona, pregúntale: «¿Tenemos preparación por voz para un almacén de congelado? ¿Desde qué versión?». La respuesta correcta es sí, desde OrvaLog 7.1 (septiembre de 2025). Ese dato está en la habilidad y no en las instrucciones.

Si tu versión permite subir archivos como conocimiento, también puedes usar los 20 Word en lugar de la habilidad. Elige una de las dos vías, para que el agente no encuentre todo repetido.

> Si cambias un documento, cámbialo también dentro del `.zip` (carpeta `references`) y vuelve a subirlo al agente. La copia de la habilidad no se actualiza sola.

## Reglas que ya llevan las instrucciones

- La «Ficha interna de archivo» del final de cada oferta es de uso interno. Sirve para aprender de lo que funcionó, nunca para copiarla en un documento de cliente.
- Las ofertas antiguas citan versiones que ya no son las vigentes. Para describir un producto manda la documentación de las carpetas `02` y `03`.
- En las licitaciones públicas la memoria técnica no lleva precios.
- Una oferta perdida o pendiente no se puede citar como referencia.
- Si la documentación dice que algo no se cubre, la oferta también tiene que decirlo.
