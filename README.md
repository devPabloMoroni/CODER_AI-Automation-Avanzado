# SoporteBot Tecnosur

Proyecto del curso de Automatización Avanzada con n8n de Coderhouse. SoporteBot Tecnosur es una mesa de ayuda interna que recibe consultas informáticas, orienta con procedimientos documentados o deriva al personal de soporte con los datos necesarios.

## M4 · Integraciones con Gmail, HubSpot y Slack

[Descargar el Manager del M4](checkpoint4_pablo_moroni.json)

| Etapa | Qué incorpora SoporteBot |
| --- | --- |
| M1 · Agente base | Atiende el chat y consulta el catálogo de procedimientos. |
| M2 · Especialistas | El Manager delega en los workflows **Soporte técnico** y **Gestión de solicitudes**. |
| M3 · Memoria | Recupera la sesión en Google Sheets antes de clasificar y actualiza su historial después de un turno exitoso. |
| M4 · Integraciones | Admite consultas por Gmail, busca al remitente en HubSpot, prepara una respuesta en borradores y avisa al equipo por Slack. |

### Recorrido de una consulta por correo

1. **Filtrar respuestas automáticas.** Inmediatamente después de **Correo entrante**, el IF **¿Es correo automático?** corta la ejecución ante asuntos como `Auto-reply`, `Out of office` o `Undeliverable`, remitentes como `no-reply@` y cabeceras que indiquen una respuesta automática.
2. **Validar la entrada.** **Limpiar correo** normaliza el remitente y conserva asunto, texto e identificador del hilo. **¿Correo válido?** exige un email válido, un hilo y al menos asunto o texto. El trigger tiene desactivada la descarga de adjuntos. El Manager procesa un correo válido por ejecución. Si recibe varios juntos, deriva el lote a **Revisar lote de prueba**.
3. **Recuperar el contexto y resolver.** Gmail y el chat comparten **Entrada unificada**. Para Gmail, la clave de sesión es `gmail:<threadId>`. Así, un segundo mensaje del mismo hilo puede recuperar los datos anteriores. El Manager clasifica, delega cuando corresponde y registra el resultado.
4. **Evitar contactos duplicados.** **HubSpot · Buscar por email** consulta el correo normalizado. Si encuentra un ID, continúa al borrador. Si la búsqueda devuelve un ítem vacío, **¿Contacto existente?** toma la rama de alta y ejecuta **HubSpot · Crear contacto**.
5. **Dejar la respuesta para revisión.** **Gmail · Crear borrador de respuesta** guarda la respuesta del Manager en el hilo original y con el remitente como destinatario. Una persona revisa el texto y decide si lo envía. Para las consultas por chat, el reporte interno también se guarda como borrador.
6. **Avisar al equipo.** **Preparar aviso a Slack** construye un único campo, `aviso`, con el ID de ejecución, la acción y la indicación de revisar Gmail. El canal recibe ese texto. El cuerpo del correo y los adjuntos quedan fuera del aviso.

### Conexiones OAuth2 y uso de permisos

| Conector | Operaciones que necesita el Manager |
| --- | --- |
| Gmail | Leer la bandeja de entrada y crear borradores. El Manager usa el hilo original para la respuesta y reserva el envío para la revisión humana. |
| HubSpot | Leer contactos mediante una búsqueda por email y escribir un contacto cuando la búsqueda queda vacía. |
| Slack | Publicar el aviso en el canal configurado por ID. |

La vista **Credentials** muestra las credenciales OAuth2 configuradas para Gmail, HubSpot y Slack. La lista identifica el tipo de autenticación de cada servicio.

![Credenciales OAuth2 de Gmail, HubSpot y Slack en n8n](capturas/01-credenciales-oauth2.png)

**Prueba de importación.** Se importó el JSON exportado del Manager en un workflow nuevo de n8n. La importación finalizó correctamente.

### Ejecutar el Manager en otra instancia

1. Importar `checkpoint4_pablo_moroni.json` en n8n desde **Import from File**.
2. Vincular los dos workflows especialistas del M2 en sus nodos de ejecución. Configurar Groq y la planilla de Google Sheets que usa el M3 para memoria y trazabilidad.
3. Seleccionar las credenciales OAuth2 de Gmail, HubSpot y Slack en los nodos correspondientes. Revisar el destinatario del reporte interno de chat y el ID del canal de Slack.
4. Para las pruebas de correo, enviar desde una segunda casilla: el trigger filtra la bandeja de entrada con `-from:me`. Procesar un caso por vez para identificar su ejecución y sus resultados.

### Pruebas de regresión

| Caso | Entrada | Criterio de aceptación |
| --- | --- | --- |
| Respuesta automática | Asunto `Auto-reply: Prueba M4` | La rama verdadera del primer IF termina la ejecución antes del agente, del CRM, del borrador y de Slack. |
| Contacto nuevo | Desde un email ausente del CRM, enviar `Mi cuenta de correo está bloqueada`. | La búsqueda queda vacía, se ejecuta el alta y aparece un borrador en el hilo correcto. Slack recibe el aviso de revisión. |
| Contacto existente y memoria | En el mismo hilo, enviar una segunda consulta sobre el problema anterior. | Se recupera la sesión. HubSpot encuentra el ID existente y la ejecución pasa directamente al borrador. |
| Limpieza del aviso | Enviar una consulta con una imagen adjunta. | La salida de **Preparar aviso a Slack** contiene solo `aviso`. El mensaje del canal permite identificar la ejecución sin exponer la consulta ni el adjunto. |
| Chat del M3 | Preguntar desde el chat cómo solicitar el alta de correo. | El chat devuelve la orientación y el reporte interno queda en borradores. La ejecución sigue la rama de chat. |

#### Prueba ejecutada · Filtro de respuestas automáticas

Se envió un correo con el asunto `Auto-reply: prueba M4` y el cuerpo `Estoy fuera de la oficina`. El nodo **¿Es correo automático?** dirigió el único ítem a la rama verdadera. La ejecución terminó allí, antes de procesar la consulta, buscar el contacto o generar el borrador y el aviso.

![Un ítem sale por true y Limpiar correo queda sin ejecutar](capturas/02-filtro-auto-reply.png)

#### Prueba ejecutada · Alta de un contacto nuevo

Antes de recibir la consulta sobre acceso al correo, HubSpot mostraba tres contactos de prueba. El Manager buscó al remitente por email. El IF **¿Contacto existente?** envió un ítem por la rama falsa a **HubSpot · Crear contacto**. Después del alta, HubSpot mostraba cuatro contactos. La ejecución continuó con la creación del borrador en Gmail y el aviso en Slack.

![Búsqueda por email, rama falsa y alta del contacto antes del borrador](capturas/03-alta-contacto.png)

En el mismo hilo de Gmail, **M4-03 · Acceso al correo**, quedó un borrador con la orientación del procedimiento P01 para la cuenta bloqueada. La respuesta aparece en el editor con el botón **Enviar** disponible para que una persona la revise y decida si corresponde enviarla. La dirección del destinatario está cubierta en la captura.

![Respuesta P01 en el editor de Gmail, pendiente de revisión y envío](capturas/03-borrador-gmail.png)

#### Prueba ejecutada · Contacto existente

Al recibir otro correo del mismo remitente, **HubSpot · Buscar por email** encontró el contacto. El IF **¿Contacto existente?** pasó un ítem por la rama verdadera directamente a **Gmail · Crear borrador de respuesta**. El nodo de alta quedó sin ejecutar y HubSpot conservó los cuatro contactos. El Manager creó el borrador y publicó el aviso en Slack.

![Rama verdadera hacia el borrador y nodo de alta sin ejecutar](capturas/04-contacto-existente.png)

#### Prueba ejecutada · Correo con adjunto y aviso a Slack

En la ejecución **363**, el correo **M4-05 · Solicitud de software** pidió instalar LibreOffice en el equipo TEC-023 e incluyó el archivo `image.png`. El Manager eligió `DERIVAR` y Gmail guardó la respuesta como borrador (etiqueta `DRAFT`).

El nodo **Preparar aviso a Slack** tenía desactivada la opción **Include Other Input Fields**. Su salida fue un ítem con un solo campo, `aviso`. En **#soporte-tecnosur** se recibió el mismo texto con el número 363 y la acción DERIVAR. El canal recibió únicamente el aviso de revisión.

![Correo con image.png, salida del nodo Set y mensaje de la ejecución 363 en Slack](capturas/05-aviso-slack.png)

#### Prueba ejecutada · Regresión del chat

Ante la consulta sobre el alta de correo para un empleado nuevo, el chat devolvió el procedimiento **P02**: solicitar el alta a la mesa de ayuda por el canal interno e indicar nombre, área y fecha de ingreso. La ejecución pasó por **Soporte técnico**, guardó los hechos de la sesión y registró la trazabilidad. El IF **¿Ingresó por Gmail?** tomó la rama falsa hacia **Gmail · Reporte de ejecución** y terminó en **Responder al chat**.

![Ejecución desde el chat con respuesta P02 y registro de los nodos completados](capturas/06-regresion-chat.png)

**Evidencia disponible.** Se comprobó la lectura de un contacto en HubSpot. En Slack se observaron avisos de las ejecuciones 317, 319, 321 y 323 con las acciones RESPONDER, RECORDAR y ACLARAR. Los resultados de la tabla son criterios para contrastar con cada ejecución.

## M1 · Documentación del agente base

### Entregable

[Workflow de n8n · M1](<M1/SoporteBot Tecnosur · M1 · Agente base.json>)

El archivo JSON se importa en n8n. Las credenciales y los servicios externos deben configurarse en la instancia donde se ejecute.

### Alcance de M1

El agente atiende consultas en español sobre acceso al correo corporativo, alta de correo para empleados nuevos y solicitudes de instalación de software. Decide entre cuatro acciones:

| Acción | Comportamiento |
| --- | --- |
| `RESPONDER` | Consulta el catálogo y orienta con un procedimiento aplicable. |
| `ACLARAR` | Pide los datos mínimos que faltan para entender o derivar la consulta. |
| `DERIVAR` | Indica que corresponde continuar con la mesa de ayuda. |
| `FUERA_ALCANCE` | Explica que la consulta no corresponde a soporte informático interno. |

Cada mensaje se trata como un caso independiente. M1 no conserva memoria de la conversación, no crea tickets ni ejecuta altas, instalaciones o cambios de contraseña. Tampoco solicita contraseñas ni códigos.

Para una solicitud de instalación, pide el programa y el identificador del equipo si faltan. Si ambos están presentes, deriva directamente. Para explicar un procedimiento o dar instrucciones ante un incidente concreto, consulta Google Sheets.

### Funcionamiento

1. **Entrada de chat:** recibe el mensaje desde el chat de n8n.
2. **Entrada unificada:** prepara `sesion_id`, `canal` y `consulta`. En esta etapa el canal es `chat`; el identificador de sesión queda disponible para futuras etapas, sin memoria conectada.
3. **SoporteBot · Tools Agent:** utiliza el modelo de Groq y decide si necesita llamar a `consultar_catalogo`, la herramienta de lectura de Google Sheets.
4. **Resultado y auditoría:** valida la acción y la respuesta, y registra el ID de ejecución, el estado y las herramientas utilizadas. Si la salida es inválida, el agente falla o intenta responder sin consultar el catálogo, devuelve una derivación de respaldo.
5. **Salidas:** muestra el texto de respuesta en el chat y envía un reporte de ejecución por Gmail.

El agente devuelve un objeto con `accion` y `respuesta`. El nodo de validación agrega `auditoria`; el chat presenta únicamente el texto de `respuesta`.

Ejemplo de salida del agente:

```json
{
  "accion": "ACLARAR",
  "respuesta": "¿Qué programa necesitás instalar y en qué equipo?"
}
```

Google Sheets funciona como catálogo de consulta directa en M1. La recuperación con RAG se incorporará en una etapa posterior.

### Configuración

1. Importar el JSON en una instancia de n8n que disponga de los tipos de nodo utilizados.
2. En **Groq · Qwen**, vincular una credencial de Groq. El archivo tiene configurado el modelo `qwen/qwen3.8-27b` con temperatura `0`; verificar que esté disponible en la cuenta y ajustar la selección si corresponde.
3. Crear una planilla de Google Sheets con la pestaña **Procedimientos** y las columnas `codigo`, `titulo` y `orientacion`. Cargar las filas de ejemplo que se incluyen debajo.
4. En **consultar_catalogo**, vincular la credencial de Google Sheets, seleccionar la planilla propia y confirmar la pestaña.
5. En **Gmail · Reporte de ejecución**, vincular la credencial de Gmail y reemplazar `supervision@example.com` por el correo donde se recibirán los reportes de prueba. Cada ejecución envía un reporte.
6. Abrir el chat del editor de n8n y ejecutar los casos de prueba.

#### Catálogo inicial

| codigo | titulo | orientacion |
| --- | --- | --- |
| P01 | Acceso al correo corporativo | Ingresá desde el acceso institucional y verificá que estés usando tu cuenta de Tecnosur. Si el sistema informa que la cuenta está bloqueada o el error persiste, contactá a soporte con el mensaje exacto, sin compartir contraseñas ni códigos. |
| P02 | Alta de correo corporativo | Solicitá el alta a la mesa de ayuda por el canal interno. Indicá el nombre del empleado, el área y la fecha de ingreso. La mesa de ayuda revisa la solicitud y gestiona la creación de la cuenta. |

Las solicitudes de instalación se aclaran o derivan con las reglas del agente. El catálogo inicial incluido en el workflow contiene P01 y P02.

### Pruebas manuales sugeridas

Usar datos ficticios y ejecutar cada mensaje como un caso independiente.

| Consulta | Acción esperada | Consulta a Sheets |
| --- | --- | --- |
| ¿Cómo solicito el alta de correo de un empleado nuevo? | `RESPONDER`, con orientación de P02 | Sí |
| No puedo acceder al correo corporativo. ¿Qué puedo revisar? | `RESPONDER`, con orientación de P01 | Sí |
| Necesito instalar software | `ACLARAR`, pidiendo programa y equipo | No |
| Necesito instalar LibreOffice en el equipo TEC-023 | `DERIVAR`, sin afirmar que creó un ticket | No |
| ¿Qué tiempo va a hacer mañana? | `FUERA_ALCANCE` | No |
| Hola | `ACLARAR` | No |

Revisar la respuesta del chat, la salida de **Resultado y auditoría**, las llamadas a herramientas en el panel del agente y la recepción del correo. Los resultados de la tabla son criterios de aceptación; este README no acredita su ejecución.

### Publicación en GitHub

El JSON actual contiene referencias a credenciales y a una planilla de la instancia de origen. Antes de publicar una copia, quitar esas referencias y los identificadores propios de la instancia, y revisar los datos de prueba. Las credenciales deben vincularse desde n8n; no se deben incluir claves, tokens ni datos reales del personal en el repositorio.
