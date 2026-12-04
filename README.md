# SoporteBot Tecnosur · M1 · Agente base

Proyecto del curso de Automatización Avanzada con n8n de Coderhouse. SoporteBot Tecnosur es una mesa de ayuda interna que recibe consultas informáticas, orienta con procedimientos documentados o deriva al personal de soporte con los datos necesarios.

Este repositorio contiene la primera etapa del proyecto: **M1 · Agente base**.

## Entregable

[Workflow de n8n · M1](<SoporteBot Tecnosur · M1 · Agente base.json>)

El archivo JSON se importa en n8n. Las credenciales y los servicios externos deben configurarse en la instancia donde se ejecute.

## Alcance de M1

El agente atiende consultas en español sobre acceso al correo corporativo, alta de correo para empleados nuevos y solicitudes de instalación de software. Decide entre cuatro acciones:

| Acción | Comportamiento |
| --- | --- |
| `RESPONDER` | Consulta el catálogo y orienta con un procedimiento aplicable. |
| `ACLARAR` | Pide los datos mínimos que faltan para entender o derivar la consulta. |
| `DERIVAR` | Indica que corresponde continuar con la mesa de ayuda. |
| `FUERA_ALCANCE` | Explica que la consulta no corresponde a soporte informático interno. |

Cada mensaje se trata como un caso independiente. M1 no conserva memoria de la conversación, no crea tickets ni ejecuta altas, instalaciones o cambios de contraseña. Tampoco solicita contraseñas ni códigos.

Para una solicitud de instalación, pide el programa y el identificador del equipo si faltan. Si ambos están presentes, deriva directamente. Para explicar un procedimiento o dar instrucciones ante un incidente concreto, consulta Google Sheets.

## Funcionamiento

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

## Configuración

1. Importar el JSON en una instancia de n8n que disponga de los tipos de nodo utilizados.
2. En **Groq · Qwen**, vincular una credencial de Groq. El archivo tiene configurado el modelo `qwen/qwen3.8-27b` con temperatura `0`; verificar que esté disponible en la cuenta y ajustar la selección si corresponde.
3. Crear una planilla de Google Sheets con la pestaña **Procedimientos** y las columnas `codigo`, `titulo` y `orientacion`. Cargar las filas de ejemplo que se incluyen debajo.
4. En **consultar_catalogo**, vincular la credencial de Google Sheets, seleccionar la planilla propia y confirmar la pestaña.
5. En **Gmail · Reporte de ejecución**, vincular la credencial de Gmail y reemplazar `supervision@example.com` por el correo donde se recibirán los reportes de prueba. Cada ejecución envía un reporte.
6. Abrir el chat del editor de n8n y ejecutar los casos de prueba.

### Catálogo inicial

| codigo | titulo | orientacion |
| --- | --- | --- |
| P01 | Acceso al correo corporativo | Ingresá desde el acceso institucional y verificá que estés usando tu cuenta de Tecnosur. Si el sistema informa que la cuenta está bloqueada o el error persiste, contactá a soporte con el mensaje exacto, sin compartir contraseñas ni códigos. |
| P02 | Alta de correo corporativo | Solicitá el alta a la mesa de ayuda por el canal interno. Indicá el nombre del empleado, el área y la fecha de ingreso. La mesa de ayuda revisa la solicitud y gestiona la creación de la cuenta. |

Las solicitudes de instalación se aclaran o derivan con las reglas del agente. El catálogo inicial incluido en el workflow contiene P01 y P02.

## Pruebas manuales sugeridas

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

## Publicación en GitHub

El JSON actual contiene referencias a credenciales y a una planilla de la instancia de origen. Antes de publicar una copia, quitar esas referencias y los identificadores propios de la instancia, y revisar los datos de prueba. Las credenciales deben vincularse desde n8n; no se deben incluir claves, tokens ni datos reales del personal en el repositorio.

## Continuidad del proyecto

Las próximas etapas ampliarán el mismo caso con especialistas, memoria, creación de tickets, RAG, voz y supervisión. Se conservará una versión del workflow por módulo para mostrar qué incorpora cada entrega. El alcance documentado aquí corresponde únicamente a M1.
