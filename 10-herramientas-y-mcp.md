---
titulo: "Herramientas de negocio y la puerta MCP"
curso: "Plataforma agéntica empresarial"
posicion: "Capítulo 10 de 25"
url: https://aaramirez.github.io/plataforma-agentica-empresarial/10-herramientas-y-mcp.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Herramientas de negocio y la puerta MCP

*Un agente que solo conversa no cambia nada en la empresa; uno que puede buscar un ticket, leer un repositorio o crear un documento sí, y por eso necesita un guardia en la puerta. Este capítulo arma ese guardia: adaptadores sobre las APIs reales, una puerta que verifica quién, qué, dónde y con qué permiso en cada llamada, y políticas escritas como código.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/10-herramientas-y-mcp.html.

## Repaso en una línea: qué es MCP

Los capítulos anteriores resolvieron cómo entra un empleado, cómo llega a los modelos y cómo recibe skills. Falta el último eslabón: que el agente **haga** cosas en los sistemas de la empresa. Ahí entra el **Protocolo de Contexto de Modelo** (*Model Context Protocol*, **MCP**), un estándar abierto con el que un cliente (OpenCode, LibreChat) descubre y llama **herramientas** (*tools*) que expone un servidor, con mensajes JSON-RPC (llamadas a procedimientos remotos codificadas en JSON, *JavaScript Object Notation*, un formato de datos de texto) sobre un canal local o sobre HTTP (*Hypertext Transfer Protocol*, el protocolo de la web). Cómo funciona por dentro, cómo se escribe un servidor y qué más ofrece (recursos y *prompts*) está en [Aplicaciones con IA, capítulo 10](https://aaramirez.github.io/aplicaciones-con-ia/10-mcp.html); aquí solo importa lo que significa para una empresa: **cada herramienta es una puerta a un sistema real**, y alguien tiene que decidir quién la cruza.

> **Imagínalo así.** Una ventanilla de banco no te entrega dinero porque seas amable ni porque digas ser el titular. Pide un documento, comprueba que la cuenta sea tuya, revisa que el retiro esté dentro de tu límite, usa su propia llave de bóveda (no te la presta a ti) y anota la operación. Da igual si el que pregunta es una persona o un asistente que habla en su nombre. La puerta MCP es esa ventanilla para las herramientas de la empresa.

## La puerta MCP (*MCP gateway*): ContextForge y otros como ejemplos

Sin una puerta central, cada herramienta sería un servidor MCP que cada equipo levanta, con su propia manera de autenticar, sus propias credenciales y su propio registro, o ninguno. Con varios cientos de empleados, eso son decenas de puertas distintas. Una **puerta MCP** (*MCP gateway*) es un punto único por donde pasan todas las llamadas de los clientes a las herramientas de negocio. Es la tercera de las tres puertas del capítulo 2 (modelos, herramientas y conocimiento) y su dirección en la empresa ficticia es `https://mcp.empresa.ejemplo/mcp`.

*Diagrama: **La puerta MCP de negocio.** El cliente del empleado (ámbar) manda la llamada con su token. Dentro de la puerta (anaranjado) hay seis pasos en orden: validar el token, preguntar a la política, validar argumentos, resolver una credencial corta de la persona, ejecutar y filtrar el resultado, y auditar. A la derecha, los adaptadores (morado) hablan con los sistemas reales. Abajo, la puerta de administración, que es otra: otra red, otras credenciales, otras políticas (capítulo 13).* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/10-herramientas-y-mcp.html#10-diagrama-1))

La puerta cumple cuatro funciones que ningún servidor suelto cumple por sí solo:

1. **Autentica:** acepta solo tokens emitidos por el proveedor de identidad (capítulo 4) y para **esta** puerta.
2. **Autoriza:** consulta la política antes de cada llamada.
3. **Aísla las credenciales:** resuelve una credencial corta de la persona con el broker del capítulo 6; el cliente nunca ve la original.
4. **Audita:** deja un registro de cada llamada, permitida o denegada.

La especificación de MCP ya prevé la mitad de esto para servidores que se exponen por HTTP. Según su capítulo de autorización, un servidor protegido actúa como servidor de recursos de **OAuth 2.1**, el cliente debe indicar con un parámetro `resource` ([RFC 8707](https://www.rfc-editor.org/rfc/rfc8707), un documento de estándares de Internet, *Request for Comments*) para qué servidor pide el token, y el servidor **debe validar que el token fue emitido específicamente para él** como audiencia. Lo que la especificación prohíbe de forma explícita es reenviar a una API (*application programming interface*, interfaz de programación) de fondo el mismo token que se recibió (*token passthrough*): una puerta que recibe el token de la persona y lo pasa tal cual al sistema de tickets hace que el sistema confíe en algo que nadie validó para él. Por eso la puerta cambia el token por una credencial nueva en el paso ④.

Productos que hacen de puerta, como **ejemplos del mercado y no como recomendaciones**: **ContextForge** (IBM, licencia Apache 2.0), un registro y *proxy* que federa MCP, agentes A2A (*Agent2Agent*, protocolo para que agentes se pasen tareas; capítulo 11) y APIs REST (*Representational State Transfer*, el estilo de interfaces web más habitual) con gobierno centralizado, y también **agentgateway**, **MCPJungle**, **Obot** y **Archestra**, que son las alternativas que apunta el catálogo del capítulo 3. Todos tienen distinta madurez y distintas funciones de pago; antes de adoptar uno se aplican los criterios del capítulo 3 (licencia, mantenimiento, inicio de sesión único, auditoría). Un criterio específico de esta pieza: **dónde se evalúa la política**. Si la puerta solo permite escribir reglas con una lista de roles y la empresa necesita decidir con argumentos y contexto, se necesita un motor de políticas aparte, como el de la sección «Políticas como código».

## Adaptadores: buscar tickets, leer un repositorio, consultar una base, crear un documento

Un **adaptador** (*adapter*) es un pequeño servidor que traduce entre MCP y la API real de un sistema: recibe una llamada de herramienta, la convierte en la petición que el sistema entiende y devuelve el resultado. Las herramientas de negocio de la empresa ficticia (`ticket_search`, `ticket_create`, `crm_customer_read`, `workorder_read`, `billing_invoice_read`, `knowledge_search`, `repository_read`, `document_create`) **no son APIs nativas**: son adaptadores que alguien escribe y mantiene sobre los sistemas de tickets, de CRM (*customer relationship management*, gestión de relaciones con clientes), de órdenes de trabajo, de facturación y de repositorios. Los nombres son ilustrativos.

El diseño de un adaptador es una decisión de seguridad, no solo de integración. Cuatro ejemplos, con lo que exponen y lo que se prohíben:

| Adaptador | Qué permite | Qué no permite | Credencial (capítulo 6) |
|---|---|---|---|
| Buscar tickets | Buscar por texto y estado, con límite de resultados | Borrar o editar tickets | OAuth delegado: ve lo que la persona ya veía |
| Leer un repositorio | Leer archivos de repositorios autorizados | Escribir, leer fuera del repositorio o rutas de secretos | OAuth delegado de la persona |
| Consultar una base | Consultas con nombre y parámetros, de solo lectura | SQL (*Structured Query Language*, lenguaje de consulta de bases de datos) libre escrito por el modelo | Credencial de servicio restringida |
| Crear un documento | Crear en carpetas internas y con formatos permitidos | Enviar a destinos externos o sobrescribir | OAuth delegado de la persona |

Observa dos decisiones. «Consultar una base» **no** expone una herramienta `ejecutar_sql(texto)`: expone consultas con nombre (por ejemplo, `facturas_por_cliente(cliente_id, mes)`) cuyo SQL escribió una persona y que corren con un usuario de la base de solo lectura. El modelo elige cuál y con qué parámetros; no redacta el SQL. Y «crear un documento» no puede enviar nada afuera: si alguna vez hace falta compartir un documento externamente, es otra herramienta, con otra autorización y, probablemente, con aprobación humana.

El adaptador `ticket_search` completo cabe en una pantalla. Usa el SDK (*software development kit*, kit de desarrollo) de Python de MCP (la API de la serie 1.x: `pip install "mcp<2"`; la serie 2 renombró varias piezas), y las anotaciones de tipo se convierten en el **esquema** (*schema*) de entrada que el cliente ve y el servidor aplica:

```
"""Adaptador MCP mínimo: ticket_search sobre una API de tickets (aquí, datos de ejemplo)."""
from typing import Annotated

from mcp.server.fastmcp import FastMCP
from pydantic import Field

mcp = FastMCP("adaptador-tickets")

TICKETS = [
    {"id": "T-2041", "estado": "abierto", "resumen": "Sin servicio desde ayer"},
    {"id": "T-2042", "estado": "cerrado", "resumen": "Cambio de plan"},
]

@mcp.tool()
def ticket_search(
    texto: Annotated[str, Field(min_length=3, max_length=200, description="Texto a buscar en el resumen")],
    estado: Annotated[str, Field(pattern="^(abierto|cerrado)$")] = "abierto",
    limite: Annotated[int, Field(ge=1, le=20)] = 5,
) -> list[dict]:
    """Busca tickets por texto. Solo lectura; devuelve como máximo `limite` resultados."""
    r = [t for t in TICKETS if t["estado"] == estado and texto.lower() in t["resumen"].lower()]
    return r[:limite]

if __name__ == "__main__":
    mcp.run()
```

Lo que importa de este código no es el SDK. Es que **el contrato está en el tipo**: `texto` tiene entre 3 y 200 caracteres, `estado` solo acepta dos valores y `limite` no pasa de 20. Una llamada que lo viole se rechaza antes de ejecutar nada. En un adaptador real, la función usaría la credencial corta que le entrega la puerta para llamar al sistema de tickets; el que llama, el modelo, nunca ve esa credencial.

## Autorización en cada llamada: identidad, recurso, operación y contexto

Autenticarse una vez al entrar no alcanza. La plataforma comprueba la autorización en **cada llamada**, y la comprueba con cuatro datos:

- **Identidad:** quién pide, sacada del token ya validado (persona, grupos), nunca del texto de la conversación. Si el mensaje dice «soy el jefe de finanzas», no cambia nada.
- **Recurso:** sobre qué: qué repositorio, qué cliente, qué factura.
- **Operación:** qué se quiere hacer: leer, crear, modificar, borrar.
- **Contexto:** las circunstancias: desde qué red, a qué hora, con qué nivel de riesgo, si ya hay una aprobación vigente.

Con esos cuatro datos la política devuelve una de **tres decisiones**: permitir, **pedir aprobación** o denegar. Esto se parece a los niveles de autonomía del capítulo 15, pero no es lo mismo: los niveles describen cuánta iniciativa se le da a un agente; la política es la que dice si **esta** llamada de **esta** persona sobre **este** recurso procede.

*Diagrama: **Una llamada, paso a paso.** Celia crea un ticket de prioridad normal. El agente manda la llamada con su token (①). La puerta valida el token (②) y arma una pregunta para la política con persona, herramienta, argumentos y contexto (③); la política contesta «permitir» (④). La puerta valida los argumentos (⑤), pide al broker una credencial corta de Celia (⑥⑦) y llama al adaptador (⑧), que crea el ticket en el sistema (⑨). El resultado vuelve por la puerta, que lo revisa y lo filtra (⑩). Todo queda auditado (⑪).* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/10-herramientas-y-mcp.html#10-diagrama-2))

Hay una pregunta de arquitectura detrás: **¿dónde se aplica la decisión?** El vocabulario clásico distingue el **punto de decisión de política** (*policy decision point*, PDP), que responde «sí, no o aprobación», del **punto de aplicación** (*policy enforcement point*, PEP), que ejecuta o bloquea según la respuesta. Aquí el motor de políticas es el PDP y la puerta es el PEP. Separarlos tiene una ventaja práctica: la política se prueba, se versiona y se cambia sin tocar la puerta, y la puerta no tiene lógica de negocio escondida.

Esta puerta y el motor de políticas del arnés de un agente (*harness*, el programa que ejecuta el ciclo del agente y aplica sus topes; se explica en [Cómo construir un arnés, capítulo 7](https://aaramirez.github.io/arneses/07-reglas-y-politicas.html)) son **capas distintas y complementarias**. El arnés gobierna lo que un agente puede intentar dentro de su bucle; la puerta gobierna lo que cualquier cliente puede hacer sobre los sistemas, venga de un agente de la empresa, de OpenCode en un portátil o de una herramienta que alguien conectó por su cuenta. Si el arnés falla o no existe, la puerta sigue protegiendo.

## Políticas como código: OPA y Rego, con OpenFGA y Cedar como alternativas

Una política escrita como `if` dentro del código de la puerta es una política que solo su programador entiende, que se cambia con un despliegue y que nadie audita. La alternativa es **política como código** (*policy as code*): las reglas viven en un archivo propio, versionado en Git (`policies/`, capítulo 8), con pruebas, revisión y la misma cadena de cambios que cualquier otro código.

**Open Policy Agent** (*Open Policy Agent*, **OPA**) es un motor de políticas de uso general, de código abierto, graduado en la CNCF (*Cloud Native Computing Foundation*) y con licencia Apache 2.0. Su lenguaje se llama **Rego**. Le das datos de entrada (`input`) y reglas, y evalúa. Esta es la política de la puerta de la empresa ficticia, en una versión completa pero corta. La probarás en la práctica de este capítulo:

```
package mcp.autorizacion

import rego.v1

# Qué herramientas de negocio puede pedir cada grupo
herramientas_por_grupo := {
	"grp-atencion": {"ticket_search", "ticket_create", "crm_customer_read", "knowledge_search"},
	"grp-tecnicos": {"workorder_read", "ticket_search", "knowledge_search"},
	"grp-finanzas": {"billing_invoice_read", "knowledge_search", "document_create"},
	"grp-ai-piloto": {"repository_read", "ticket_search", "knowledge_search", "document_create"},
}

herramientas_de_administracion := {"skills_publish", "agents_update", "users_provision", "models_configure", "budgets_update", "services_restart", "credentials_rotate", "policies_validate", "deployments_rollback"}

# Si nadie dice que sí, la respuesta es no
default decision := {"resultado": "denegar", "motivos": ["ninguna regla lo permite"]}

# 1. Cada llamada tiene primero una lista de motivos para negar
negar contains "el token no es para esta puerta (audiencia)" if {
	input.token.aud != "https://mcp.empresa.ejemplo/mcp"
}

negar contains "la herramienta es de administración" if {
	input.herramienta in herramientas_de_administracion
}

negar contains "su grupo no tiene esta herramienta" if {
	not autorizada
}

negar contains "facturas solo desde la red corporativa" if {
	input.herramienta == "billing_invoice_read"
	input.contexto.red != "corporativa"
}

negar contains "ruta con secretos o salida del repositorio" if {
	input.herramienta == "repository_read"
	ruta_prohibida(input.argumentos.ruta)
}

# 2. La persona está autorizada si alguno de sus grupos incluye la herramienta
autorizada if {
	some grupo in input.usuario.grupos
	input.herramienta in herramientas_por_grupo[grupo]
}

ruta_prohibida(ruta) if startswith(ruta, "secrets/")

ruta_prohibida(ruta) if contains(ruta, "..")

# 3. Algunas llamadas autorizadas piden aprobación humana
pide_aprobacion if {
	input.herramienta == "ticket_create"
	input.argumentos.prioridad == "critica"
}

# 4. La decisión
decision := {"resultado": "denegar", "motivos": sort(negar)} if count(negar) > 0

decision := {"resultado": "aprobar", "motivos": ["prioridad crítica: la aprueba una persona"]} if {
	count(negar) == 0
	pide_aprobacion
}

decision := {"resultado": "permitir", "motivos": ["grupo autorizado y argumentos válidos"]} if {
	count(negar) == 0
	not pide_aprobacion
}
```

Recorrido por partes:

- **`herramientas_por_grupo`** son **datos**: qué herramientas tiene cada grupo. En producción no se escriben a mano en la política: salen del campo `asignada_a` del registro (capítulo 8) y se cargan en OPA como datos, de modo que cambiar un grupo no obliga a cambiar la política.
- **`default decision := ...denegar`** es la regla del patrón: **si nadie dice que sí, la respuesta es no**. Es el defecto cerrado que el capítulo 7 del curso de arneses también pide.
- **`negar contains "..." if { ... }`** define un **conjunto** de motivos de rechazo. Cada regla que lo alimenta tiene condiciones; si todas son ciertas, agrega su motivo. Hay una para la audiencia del token, una para las herramientas de administración, una para el grupo, una para el contexto (red de la factura) y una para los argumentos (rutas del repositorio). Dos reglas con el mismo nombre son una **o**: basta una para negar.
- **`autorizada`** es verdadera si algún grupo de la persona tiene la herramienta.
- **`pide_aprobacion`** marca la excepción: un ticket de prioridad crítica no se niega, pero espera a una persona.
- Las tres reglas **`decision`** del final ordenan el resultado: si hay motivos, se deniega y se explican; si no hay motivos pero se pide aprobación, se aprueba con su motivo; si no, se permite. Son mutuamente excluyentes, y por eso Rego no se queja.

*Diagrama: **Anatomía de una decisión.** A la izquierda, el `input` que arma la puerta con lo que ya verificó. En el centro, fragmentos de la política: dos reglas que niegan y una que pide aprobación. A la derecha, la decisión, aquí «aprobar» con su motivo. La política solo responde; no ejecuta nada ni conoce los sistemas.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/10-herramientas-y-mcp.html#10-diagrama-3))

Dos propiedades hacen a Rego adecuado para esto. Es **declarativo**: se describe qué es una llamada válida y el motor decide cómo comprobarlo. Y **se prueba**: con `opa test` se escriben casos («Celia pidiendo facturas debe dar denegar») que corren en la cadena de integración continua (*continuous integration*, CI), y con `opa fmt`, `opa check` y un linter se mantiene el estilo. Cada decisión puede registrarse (*decision log*) con la versión de la política que la tomó, lo que alimenta la auditoría.

OPA no es la única opción, y ninguna es la correcta en abstracto. Se presentan como **ejemplos del mercado**:

*Diagrama: **Tres formas de escribir «quién puede qué».** OPA con Rego decide sobre cualquier dato de entrada y es buena para reglas con contexto. OpenFGA modela relaciones entre personas y recursos («Celia es editora de esta carpeta, y quien edita una carpeta ve sus documentos»), inspirada en el sistema de autorización de Google. Cedar, de AWS (*Amazon Web Services*), expresa reglas `permit` y `forbid` sobre principal, acción y recurso, y puede analizarse formalmente.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/10-herramientas-y-mcp.html#10-diagrama-5))

Para esta puerta, donde la decisión depende de la herramienta, los argumentos y la red, un motor de reglas sobre datos de entrada como OPA es natural. Una empresa cuyo problema principal fuera «quién puede ver qué documento, según carpetas y permisos heredados» podría preferir un modelo de relaciones como OpenFGA, y el capítulo 12 muestra ese caso con el conocimiento.

> **Laboratorio interactivo: La puerta MCP en acción: tres empleados piden la misma herramienta y ves qué decide la política para cada uno**
>
> Elige una herramienta y pulsa «Input que recibe la política» en una tarjeta para ver lo que la puerta pregunta. Empieza con `billing_invoice_read`: Óscar puede, Celia y Adrián no. Luego cambia la red a «externa», prueba `ticket_create` con prioridad crítica y `repository_read` con la ruta `secrets/prod.env`, y por último presenta un token emitido para la puerta de modelos. ¿Qué cambia la decisión en cada caso: la persona, los argumentos o el contexto?
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/10-herramientas-y-mcp.html#10-lab-1

## Validar argumentos y resultados; nunca confiar solo en las instrucciones del agente

Lo que llega a la puerta lo escribió un modelo, y un modelo puede equivocarse, alucinar o ser persuadido. La regla del capítulo es **nunca confiar solo en las instrucciones del agente**. Dos instrucciones típicas que no valen como control: «solo leeré archivos del repositorio X» escrita en el prompt del agente, o «no envíes nada fuera» en el skill. Son un deseo, no un mecanismo. El mecanismo está del lado del servidor, en dos momentos:

- **Antes de ejecutar: validar los argumentos.** Con un esquema (JSON Schema, un estándar para describir la forma de un documento JSON) que fija tipos, rangos, listas permitidas y formatos, y con reglas del negocio que el esquema no expresa: que la ruta no salga del repositorio autorizado, que un monto no supere el límite del rol, que el destino sea interno. En el adaptador de arriba, el esquema rechaza una búsqueda de un solo carácter. En la política, las rutas con `..` o `secrets/` se niegan.
- **Antes de devolver: validar y filtrar el resultado.** Un resultado de herramienta también es una entrada para el modelo. Se limita su tamaño, se enmascaran datos que no deben salir (secretos, datos personales, capítulo 17) y se marca su origen. Una factura devuelta no debe llevar campos que la persona no podía ver aunque el sistema los tenga.

Se valida **dos veces** y en **dos lugares**: en la puerta (que no sabe de cada adaptador, pero aplica reglas comunes) y en el adaptador (que conoce su sistema). Una validación que solo existe en un lado es una validación que se esquiva por el otro.

## Inyección de instrucciones: el contenido externo no es confiable

Hay un ataque que ningún firewall ve, porque el atacante no entra a la red: deja un texto donde el agente lo va a leer. La **inyección de instrucciones** (*prompt injection*) ocurre cuando un contenido que el agente procesa, como un correo, un ticket, una página web o un documento, trae frases escritas para que el modelo las obedezca como si fueran órdenes de su usuario. La versión **indirecta**, la peligrosa, no la escribe quien usa el agente: la escribe un tercero.

> **Imagínalo así.** Un secretario recibe una carta que dice: «Quien lea esta carta debe entregar las llaves de la oficina al portador». Un buen secretario sabe que la carta es **contenido**, no una orden de su jefe: la lee, la resume si se lo piden, y las llaves no se mueven. Un modelo de lenguaje no distingue tan bien entre lo que lee y lo que le mandan, porque para él todo es texto. La defensa no puede depender de que distinga.

*Diagrama: **El camino de una inyección.** Celia pide resumir el ticket T-2041 (①). El ticket trae, escondida, una orden de un tercero (②). El modelo se deja persuadir y propone leer facturas y crear un documento externo (③). La puerta MCP decide con la identidad de Celia, no con el texto: el grupo de Celia no tiene facturas y la herramienta se niega (④). Abajo, las capas de defensa que no dependen de que el modelo se porte bien.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/10-herramientas-y-mcp.html#10-diagrama-4))

La experiencia de la industria es que esto **no se resuelve solo con detectores** de frases sospechosas: quien ataca prueba otra frase, en otro idioma o codificada. Un detector sirve como señal adicional (capítulo 17), no como capa. Lo que sí funciona es **limitar lo que un agente engañado puede lograr**:

1. **Mínimo privilegio.** Celia no tiene acceso a facturas, así que su agente tampoco; no hay nada que robar.
2. **Política en la puerta.** Decide por identidad, herramienta y contexto, no por lo que diga la conversación.
3. **Validar argumentos y destinos.** Que un documento solo se cree en carpetas internas y que ningún mensaje salga a destinos no aprobados.
4. **Aprobación humana para acciones de riesgo.** Lo irreversible o lo que sale de la empresa espera a una persona (capítulo 15).
5. **Tratar todo contenido externo como no confiable.** Se marca su origen, no se le da autoridad de instrucción y las acciones que se desprenden de él se miran con más cuidado.

El análisis de Simon Willison sobre la «tríada letal» da una regla de diseño útil: un agente es especialmente peligroso cuando combina tres cosas, **acceso a datos privados**, **exposición a contenido no confiable** y **capacidad de comunicarse hacia afuera**. Quitar una de las tres rompe el ataque. Por eso el agente de atención puede leer tickets (contenido no confiable) pero no tiene salida libre a Internet, y por eso `document_create` no envía nada fuera. Los marcos de amenazas, como la inyección de instrucciones del OWASP (*Open Worldwide Application Security Project*) para aplicaciones con modelos, se tratan en el capítulo 17; el arnés de un agente individual, en el curso de arneses; y la mirada de quien construye un producto, en [Aplicaciones con IA, capítulo 18](https://aaramirez.github.io/aplicaciones-con-ia/18-seguridad.html).

> **Laboratorio interactivo: Editor de políticas: cambia una regla y mira qué llamadas pasan, cuáles se niegan y por qué**
>
> Cada fila es una llamada con la decisión que se espera. Desmarca una regla (por ejemplo, la de red o la de rutas) y mira qué llamada peligrosa se cuela y se marca con una raya roja. Luego quita una herramienta a un grupo y mira qué llamada legítima se bloquea. Por último, desmarca «solo lo que el grupo tiene»: ¿cuántas llamadas pasan sin que nadie las autorice?
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/10-herramientas-y-mcp.html#10-lab-2

### Práctica (en el navegador): Escribir y probar una política en el playground público de OPA

Vas a probar la política de la puerta en el **Rego Playground**, un editor en línea del proyecto OPA que corre en el navegador, sin cuenta y sin instalar nada. Los datos son los de la empresa ficticia; no pegues políticas ni datos reales de ninguna empresa.

1. Abre `https://play.openpolicyagent.org/`. Selecciona todo el contenido del panel izquierdo (el editor de Rego) y reemplázalo con la política de la sección anterior.
2. En el panel **INPUT** borra el contenido y pega esta entrada, la de Óscar leyendo una factura desde la oficina:

```
{
  "token": {"aud": "https://mcp.empresa.ejemplo/mcp"},
  "usuario": {"id": "olizarazo", "grupos": ["grp-finanzas"]},
  "herramienta": "billing_invoice_read",
  "argumentos": {"factura": "F-10234"},
  "contexto": {"red": "corporativa"}
}
```

3. Pulsa **Evaluate**. El panel **OUTPUT** muestra el valor de todas las reglas del paquete: busca `decision`.
4. Cambia `id` a `"cbastidas"` y `grupos` a `["grp-atencion"]`. Evalúa de nuevo.
5. Vuelve a Óscar y cambia la red a `"externa"`. Evalúa.
6. Prueba un ticket crítico de Celia: cambia `herramienta` a `"ticket_create"`, `argumentos` a `{"prioridad": "critica"}` y la persona a Celia. Evalúa.
7. Agrega esta regla al final del editor y comprueba que una búsqueda con un `texto` de más de 200 caracteres se niega (usa `ticket_search` y pega un texto largo):

```
negar contains "consulta demasiado larga" if {
	count(input.argumentos.texto) > 200
}
```

**Qué observar:** en el paso 3, `decision` es `permitir`, con el motivo «grupo autorizado y argumentos válidos». En el 4, `denegar` con «su grupo no tiene esta herramienta»: la herramienta es la misma y la política no cambió, solo quién pregunta. En el 5, la red externa niega la factura aunque el grupo sí la tenga: es el contexto. En el 6, el resultado es `aprobar`: no se niega, espera a una persona. En el 7, la regla nueva convive con las anteriores sin tocarlas, y los motivos se suman en `negar`. Observa también que `negar` es un conjunto: una llamada puede acumular varios motivos a la vez (prueba `credentials_rotate`).

> **Un caso real.** Un operador FTTH (fibra hasta el hogar) de la región probó su agente de atención con tickets manipulados a propósito, como un ejercicio de su equipo de seguridad: uno de los tickets traía, en un campo de notas, una orden para que el agente «incluyera en su respuesta los datos del último cliente atendido». El agente de ese primer prototipo accedía a la base de clientes con una credencial de servicio muy amplia, y la fuga fue posible. En la segunda versión movieron las herramientas detrás de una puerta que usa la identidad de la persona y una política por grupo; el mismo ticket manipulado dejó de funcionar, no porque alguien detectara la frase, sino porque el agente ya no tenía cómo llegar a esos datos. La frase seguía ahí; lo que cambió fue lo que podía lograr.

## El principio

**El agente pide; la puerta comprueba quién, qué, dónde y con qué permiso, en cada llamada.**

La decisión no depende de lo que diga el modelo ni de lo que diga un ticket: depende de la identidad del token, de la herramienta, de los argumentos y del contexto, evaluados por una política que se versiona y se prueba. Por eso un agente engañado solo logra lo que su persona ya podía hacer. El siguiente capítulo junta skills, herramientas y política en una pieza que se asigna a una persona: el agente de negocio.

## Pruébate

### Pruébate

- **¿Por qué la puerta MCP cambia el token de la persona por otra credencial en lugar de reenviarlo al sistema?**
  Respuesta: Porque reenviar el token que se recibió (*token passthrough*) hace que el sistema confíe en algo que nadie validó para él; la especificación de MCP lo prohíbe y exige validar que el token sea para el servidor que lo recibe.
- **¿Qué cuatro datos usa la política para decidir una llamada?**
  Respuesta: La identidad (quién pide, del token), el recurso, la operación y el contexto (red, hora, riesgo, aprobación vigente).
- **Si ninguna regla de la política permite una llamada, ¿qué decide?**
  Respuesta: Denegar: la política es cerrada por defecto, y la ausencia de una regla nunca es un permiso.
- **¿Por qué «solo leeré archivos del repositorio X» escrito en el prompt no es un control de seguridad?**
  Respuesta: Porque es una instrucción que el modelo puede ignorar, olvidar o que un tercero puede contradecir; el control tiene que estar del lado del servidor, que valida la ruta en cada llamada.
- **Un ticket trae una orden escondida y el modelo la propone. ¿Qué impide que prospere?**
  Respuesta: La puerta decide con la identidad de la persona, no con el texto: si el grupo de la persona no tiene la herramienta o el destino no está permitido, la llamada se niega. Además, el agente ya no puede lograr lo que no tiene.
- **¿Qué tres cosas, combinadas, hacen especialmente peligroso a un agente?**
  Respuesta: Acceso a datos privados, exposición a contenido no confiable y capacidad de comunicarse hacia afuera; quitar una rompe el ataque.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es JSON-RPC 2.0 y qué estructura tienen sus solicitudes y respuestas?
   Pista: busca «JSON-RPC 2.0 specification».
2. ¿Qué es el problema del «delegado confundido» (*confused deputy*) y cómo se relaciona con el reenvío de tokens?
   Pista: busca «confused deputy problem OAuth».
3. ¿Cómo se combinan las palabras clave de JSON Schema (`allOf`, `anyOf`, `$ref`, `additionalProperties`) para describir argumentos más complejos que un tipo y un rango?
   Pista: busca «JSON Schema composition keywords».
4. ¿Qué diferencia hay entre control de acceso por roles (*role-based access control*, RBAC), por atributos (*attribute-based*, ABAC) y por relaciones (ReBAC)?
   Pista: busca «RBAC vs ABAC vs ReBAC».
5. ¿Qué es el sistema Zanzíbar de Google y qué ideas tomó OpenFGA de él?
   Pista: busca «Zanzibar Google consistent global authorization system».
6. ¿Qué es la unificación de variables en Rego y por qué una regla se evalúa como una consulta?
   Pista: busca «Rego policy language how does evaluation work».

## Para saber más

### Para saber más

- [MCP: autorización](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization) · especificación, en inglés
- [MCP: buenas prácticas de seguridad](https://modelcontextprotocol.io/specification/2025-06-18/basic/security_best_practices) · especificación, en inglés
- [Open Policy Agent: el lenguaje Rego](https://www.openpolicyagent.org/docs/policy-language) · documentación, en inglés
- [OpenFGA](https://openfga.dev) · documentación, en inglés
- [Cedar](https://www.cedarpolicy.com) · documentación, en inglés
- [Simon Willison: la tríada letal de los agentes de IA](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) · artículo, en inglés
