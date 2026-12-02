---
name: abrachat-tools
description: Crea, prueba y publica tools para los asistentes de Abrachat (acciones que el asistente ejecuta en una conversación de WhatsApp, Instagram o web llamando a una API). Usalo cuando alguien pida que su asistente de Abrachat consulte o cargue datos en un sistema externo, conecte una API, o cuando haya que corregir una tool de Abrachat que falla.
---

# Tools para asistentes de Abrachat

Una tool es algo que el asistente puede hacer además de hablar: consultar un stock, crear un pedido, buscar un turno. El asistente decide llamarla en medio de una conversación, le pasa parámetros, la tool llama a una API y le devuelve un resultado que el asistente lee para responder.

Vos escribís un manifiesto en JSON. Abrachat lo valida, lo prueba contra la API real y lo publica en la cuenta. No hay código que desplegar.

## El recorrido

| Paso | Por MCP | Por HTTP |
|---|---|---|
| 1. Revisar el manifiesto | `tool_validate` | `POST https://ai.abrachat.com/api/v1/tools/validate` |
| 2. Guardar el borrador | `tool_save` | `POST https://ai.abrachat.com/api/v1/tools` |
| 3. Probar contra la API real | `tool_test` | `POST https://ai.abrachat.com/api/v1/tools/{slug}/test` |
| 4. Publicar en la cuenta | `tool_publish` | `POST https://ai.abrachat.com/api/v1/tools/{slug}/publish` |
| 5. Encender en un agente | `agent_set_tool` | `POST https://ai.abrachat.com/api/v1/agents/{id}/tools/{slug}/enable` |
| Leer lo que hay | `tool_list`, `tool_get` | `GET https://ai.abrachat.com/api/v1/tools`, `GET https://ai.abrachat.com/api/v1/tools/{slug}` |

- **MCP**: `https://ai.abrachat.com/mcp`. Se conecta con la cuenta (OAuth) o con una API key en `Authorization: Bearer`.
- **HTTP**: API key en `Authorization: Bearer abk_live_…`, con los permisos `tools:read` y `tools:write` (y `agents:write` para el paso 5). Se crea en Configuración, API y webhooks. La referencia completa está en `https://ai.abrachat.com/developers`.
- El slug lleva una barra (`mi-empresa/consultar-stock`): en una URL va codificada como `%2F`.

Reglas del recorrido:

- Guardar no cambia lo que usa el asistente. Cambia recién al publicar.
- Publicar pide una prueba que haya pasado sobre ese mismo borrador. Si guardás de nuevo, hay que volver a probar.
- La prueba hace los pedidos de verdad. Antes de probar una tool que crea, cobra o envía algo, avisale a la persona y usá datos de prueba.
- Si la cuenta ya tiene una clave cargada para la tool, un borrador que la envíe a otro host no se prueba ni se publica por acá (`409 SECRET_DESTINATION_CHANGED`): ese cambio lo hace una persona desde la webapp. Un secreto se usa sólo en la url, los headers o el cuerpo de un `api_call`.
- Publicar por acá deja la tool en la cuenta propia. Ofrecerla a otras cuentas se pide desde la webapp y pasa por una revisión.
- Mostrale a la persona el manifiesto y el resultado de la prueba, y esperá que confirme antes de publicar.

## Antes de escribir

1. Leé la documentación de la API que vas a llamar: URL, método, autenticación, cuerpo, y qué devuelve cuando no encuentra nada o rechaza el pedido.
2. Escribí primero `definition.description`. Si no podés decir en una o dos oraciones cuándo se usa, la tool todavía no está definida.
3. Una tool hace una cosa. Consultar y crear son dos tools.

## El manifiesto

```json
{
  "name": "Consultar stock",
  "description": "Consulta el stock de un producto en el sistema del negocio.",
  "definition": {
    "name": "consultar_stock",
    "description": "Consulta cuántas unidades hay de un producto y su precio. Usala cuando la persona pregunta si hay un producto, cuánto sale o si se puede retirar hoy. Devuelve nombre, unidades y precio, o encontrado en false si el código no existe.",
    "kind": "read",
    "parameters": [
      {
        "name": "codigo",
        "type": "string",
        "description": "Código del producto tal como lo dijo la persona o figura en el catálogo.",
        "required": true
      }
    ],
    "steps": [
      {
        "id": "buscar",
        "name": "Buscar el producto",
        "type": "api_call",
        "apiCall": {
          "url": "{{install_vars.base_url}}/productos/{{input.codigo}}",
          "method": "GET",
          "headers": {
            "Authorization": "Bearer {{install_vars.api_key}}"
          }
        }
      },
      {
        "id": "resumir",
        "name": "Dejar lo que el asistente necesita",
        "type": "transform",
        "transform": {
          "expression": "ctx.steps.buscar.output.data.producto ? { encontrado: true, nombre: ctx.steps.buscar.output.data.producto.nombre, unidades: ctx.steps.buscar.output.data.producto.stock, precio: ctx.steps.buscar.output.data.producto.precio } : { encontrado: false, motivo: 'No hay un producto con ese código.' }"
        }
      }
    ]
  },
  "requires": {
    "variables": [
      {
        "name": "base_url",
        "type": "string",
        "label": "URL de la API",
        "description": "Sin barra al final.",
        "required": true
      },
      {
        "name": "api_key",
        "type": "string",
        "label": "Clave de la API",
        "required": true,
        "secret": true
      }
    ]
  }
}
```

### Campos

| Campo | Qué es |
|---|---|
| `name` | El nombre que ve la gente en la cuenta. De 2 a 80 caracteres. |
| `description` | Texto corto para el listado. Opcional, hasta 500 caracteres. |
| `definition.name` | Cómo la llama el asistente. Minúsculas y guion bajo: `consultar_stock`. No lo cambies después de publicar. |
| `definition.description` | Lo único que el asistente lee para decidir cuándo usarla. Decí qué hace, en qué momento de la conversación corresponde y qué devuelve. |
| `definition.kind` | `read` si sólo consulta, `write` si crea o cambia algo afuera. |
| `definition.parameters` | Lo que el asistente completa al llamarla. Hasta 20. |
| `definition.steps` | Los pasos, en orden. Hasta 30 contando los anidados. |
| `definition.outputTemplate` | Opcional. Lo que se le devuelve al asistente. Sin esto, se devuelve la salida del último paso. |
| `requires.variables` | Valores que cambian por cuenta: la URL base, la clave. Los carga una persona. |

### Parámetros

`{ "name", "type", "description", "required", "enum" }`

- `type`: `string`, `number` o `boolean`. Una lista se pide como `string` con valores separados por coma y se parte en un paso `transform`.
- `description` es obligatoria: de ahí saca el asistente qué poner. Nombrá el formato cuando importa (fecha como AAAA-MM-DD, teléfono sólo con dígitos).
- `enum`: sólo en `string`, cuando la lista de valores es cerrada.
- Pedí sólo lo que la persona puede saber. Un id interno se resuelve con otra tool o con un paso previo.

### Variables de instalación

`{ "name", "type", "label", "description", "required", "secret", "default", "options" }`

- `type`: `string`, `textarea` o `select` (con `options`).
- Todo secreto es una variable con `"secret": true` y sin `default`. Un secreto escrito en un header o en la URL se rechaza.
- El valor lo carga una persona en la cuenta (Tools, Configurar). Para probar, podés pasarlo en `install_variables` del pedido de prueba, o pedirle a la persona que lo cargue si no tenés que verlo. La respuesta de la prueba no muestra los valores secretos.

## Cómo se leen los datos

En los textos (`url`, `headers`, `bodyTemplate`, `template`, `fields`, `outputTemplate`) se usan referencias entre llaves dobles:

| Referencia | Qué trae |
|---|---|
| `{{input.<parametro>}}` | Un parámetro que completó el asistente. |
| `{{install_vars.<variable>}}` | Una variable de instalación. |
| `{{steps.<id>.output}}` | La salida de un paso anterior. Se puede seguir: `{{steps.buscar.output.data.items}}`. |
| `{{_meta.<dato>}}` | Datos de la conversación: `userPhone`, `userName`, `userEmail`, `sessionKey`, `sentAt`, `companyName`, `companyEmail`, `isTestRun`. |
| `{{loop.<itemVar>}}`, `{{loop.index}}` | El elemento actual, adentro de un `foreach`. |

- Una referencia sola (`"{{steps.buscar.output.data}}"`) conserva el tipo: objeto, lista o número. Mezclada con texto, se convierte en texto.
- Se pueden usar bloques de Handlebars: `{{#if input.email}}…{{/if}}`, `{{#each steps.buscar.output.data.items}}{{this.nombre}}{{/each}}`.

En los pasos `transform` y `conditional` se escribe JavaScript sobre `ctx`, sin llaves: `ctx.input.codigo`, `ctx.steps.buscar.output.data`, `ctx.install_vars.base_url`, `ctx._meta.userPhone`.

## Los pasos

Cada paso es `{ "id", "name", "type", "continueOnError", <configuración> }`. El `id` va en minúsculas con guion bajo y es único en toda la tool. Tipos disponibles por acá: `api_call`, `template`, `build_object`, `transform`, `conditional`, `foreach`, `storage`.

### api_call

```json
{ "id": "crear", "name": "Crear el pedido", "type": "api_call",
  "apiCall": { "url": "{{install_vars.base_url}}/pedidos", "method": "POST",
    "headers": { "Authorization": "Bearer {{install_vars.api_key}}" },
    "bodyTemplate": "{\"producto\": \"{{input.codigo}}\", \"cantidad\": {{input.cantidad}}, \"telefono\": \"{{_meta.userPhone}}\"}",
    "timeoutMs": 10000 } }
```

- `url` empieza con `https://` o con una variable que tenga la base. Sólo salen pedidos a direcciones públicas.
- `method`: GET, POST, PUT, PATCH o DELETE. `bodyTemplate` es un texto con el JSON adentro; `Content-Type: application/json` va por defecto.
- Salida: `{ "status", "ok", "data", "headers" }`. `data` es el JSON de la respuesta, o el texto si no era JSON.
- Cualquier respuesta que no sea 2xx hace fallar el paso, y el cuerpo de esa respuesta se pierde. Si la API es tuya, devolvé los rechazos de negocio (no hay stock, falta un dato) con 200 y un campo que lo diga, y dejá los 4xx y 5xx para fallas reales.
- Con `"continueOnError": true` la tool sigue aunque el paso falle, y su salida queda en `null`.

### transform

`{ "transform": { "expression": "<una expresión JavaScript que devuelve un valor>" } }`

Sirve para quedarse con lo que el asistente necesita, renombrar campos, filtrar una lista o armar un mensaje de rechazo. Es una sola expresión, sin acceso a red ni a archivos. Para varias líneas: `(() => { const x = ctx.steps.buscar.output.data; return x.items.slice(0, 5); })()`.

### template

`{ "template": { "template": "Pedido {{steps.crear.output.data.id}} por {{input.cantidad}} unidades." } }`. La salida es el texto.

### build_object

`{ "buildObject": { "fields": [{ "key": "id", "value": "{{steps.crear.output.data.id}}" }] } }`. La salida es el objeto.

### conditional

`{ "conditional": { "condition": "ctx.steps.buscar.output.data.stock > 0", "ifTrue": [pasos], "ifFalse": [pasos] } }`

### foreach

`{ "foreach": { "over": "{{steps.buscar.output.data.items}}", "itemVar": "item", "do": [pasos], "parallel": false } }`. Adentro, el elemento es `{{loop.item}}`.

### storage

Guarda y lee datos de la tool entre conversaciones. `{ "storage": { "operation": "get | set | delete | list", "collection": "pedidos", "key": "{{_meta.userPhone}}", "value": "{{steps.crear.output.data}}", "merge": false } }`. Lo guardado es privado de cada tool.

## Qué hace buena a una tool

1. **Devolvé poco y claro.** El asistente lee toda la salida. Cerrá con un `transform` que deje sólo los campos que va a usar, con nombres que se entiendan solos. Una lista, de hasta 5 o 10 elementos.
2. **Un rechazo es un resultado, no un error.** Si no hay stock o falta un dato, devolvé algo como `{ "ok": false, "motivo": "…" }` con un motivo que el asistente pueda contarle a la persona.
3. **Devolvé lo que hiciste, no lo que te pidieron.** Una tool que crea algo devuelve lo creado (id, nombre, total), para que el asistente lo repase con la persona.
4. **Los límites van en la tool.** Cantidades máximas, formatos y permisos se verifican en un `conditional` o en la API, no se confían a la descripción.
5. **Ante dos coincidencias, devolvé las dos.** Que el asistente pregunte cuál es, en vez de elegir una.
6. **No repitas una acción.** Si la tool crea algo y puede llamarse dos veces en la misma conversación, guardá con `storage` que ya se hizo y devolvé lo ya creado.
7. **No devuelvas datos de otras personas.** La salida termina en una conversación con un cliente.

## Fallas que no dan error

La validación rechaza las cuatro primeras. Conviene conocerlas igual:

- `{{codigo}}` en vez de `{{input.codigo}}`: sale vacío y el pedido se envía sin el dato.
- `{{install_vars.x}}` sin declarar `x` en `requires.variables`: sale vacío. Con una clave, el pedido sale con `Authorization: Bearer ` sin nada, y la API contesta un error de autenticación que no dice por qué.
- Un parámetro de tipo lista u objeto.
- Un `steps.<id>` que no existe.
- Una llave de más (`{{input.email}}}}`) rompe ese texto.
- Un número entre comillas en el `bodyTemplate` llega como texto. Sin comillas, si el asistente no lo completó, el JSON queda inválido: marcá ese parámetro como obligatorio.
- La prueba pasa y en la conversación falla: casi siempre es que no se publicó después del último cambio, o que falta cargar una variable en la cuenta. `tool_get` dice las dos cosas (`has_unpublished_changes`, `variables_pending`).

## Leer las respuestas

- `tool_validate` y `tool_save` devuelven `validation`: `errors` (hay que corregirlos) y `warnings` (conviene). Cada uno trae `path` (dónde está) y `message` (cómo se corrige). Un manifiesto con errores devuelve 422 y no se guarda.
- `tool_test` recibe `{ "params": { … }, "install_variables": { … } }` y devuelve `passed`, `output` (lo que va a leer el asistente), `steps` (salida y error de cada paso) y `can_publish`.
- `tool_publish` devuelve `409 TEST_REQUIRED` si falta la prueba, y al publicar dice si quedó en uso o si faltan variables por cargar.

## Probar bien

Corré al menos tres casos y mirá `output` en cada uno:

1. El caso normal.
2. El caso sin resultado (un código que no existe).
3. El caso con un dato mal formado o faltante.

En los tres, el asistente tiene que poder responderle algo útil a la persona leyendo sólo `output`.

## Lo que hace la persona

- Cargar los valores secretos en la cuenta: Tools, Configurar.
- Confirmar antes de publicar.
- Decidir en qué agentes se enciende.
- Lo que no se arma por acá se agrega desde el editor de la webapp: pasos que usan una credencial guardada, envían un mail, llaman a un modelo, corren código o dejan un formulario para el equipo.

## Lista de cierre

- [ ] `definition.description` dice qué hace, cuándo usarla y qué devuelve.
- [ ] Cada parámetro tiene descripción y los necesarios son obligatorios.
- [ ] Ningún secreto escrito en el manifiesto.
- [ ] El último paso deja sólo lo que el asistente necesita.
- [ ] Los tres casos de prueba devuelven algo que se entiende.
- [ ] La persona vio el manifiesto y la prueba, y confirmó.
- [ ] Publicada, sin variables pendientes, y encendida en el agente que corresponde.
