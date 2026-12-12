---
titulo: "OpenCode, LibreChat y la configuración por capas"
curso: "Plataforma agéntica empresarial"
posicion: "Capítulo 07 de 25"
url: https://aaramirez.github.io/plataforma-agentica-empresarial/07-clientes-del-empleado.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# OpenCode, LibreChat y la configuración por capas

*La identidad, la puerta de modelos y las credenciales no sirven de nada si el empleado no tiene una pantalla donde usarlas. Este capítulo conecta dos clientes (un agente de código en la terminal y un chat web) a las dos puertas, ordena la configuración en capas que bajan de la empresa al proyecto, explica por qué lo obligatorio no puede vivir en un archivo del portátil y recorre el CLI corporativo que une todo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/07-clientes-del-empleado.html.

## Un agente de código (OpenCode como ejemplo) y un chat empresarial (LibreChat como ejemplo)

Hasta aquí la plataforma tiene piezas de servidor: una identidad, una puerta de modelos, un broker de credenciales. El empleado, sin embargo, no habla con ninguna de ellas directamente. Habla con un **cliente**: el programa que le da una pantalla, le arma la conversación y llama a las puertas en su nombre. La empresa ficticia usa dos, porque sirven a dos tipos de trabajo distintos.

> **Imagínalo así.** Piensa en una cadena de supermercados. Las bodegas, los camiones y el sistema de inventario son lo que el cliente nunca ve; lo que sí ve son las cajas y las góndolas. Cambiar un precio es una decisión de la central: se actualiza en un sistema y llega a todas las tiendas. Cada tienda puede decorar su entrada y escoger la música, pero no puede decidir que ese día el pan cuesta cero. Los clientes de la plataforma (el agente de código, el chat) son las cajas y las góndolas: tienen preferencias propias, y las reglas del negocio las pone la central.

**OpenCode** es un **agente de código** (*coding agent*): un programa que corre en la terminal del desarrollador, lee y modifica archivos del proyecto, ejecuta comandos y usa un modelo de lenguaje para decidir qué hacer. Es de código abierto (licencia MIT) y se configura con archivos JSON. Alternativas del mercado: Aider y Cline. Es el cliente de `grp-ai-piloto`, el grupo de Adrián. Corre **en el portátil**, junto al código y a los skills instalados, lo que significa que la empresa no controla ese equipo tanto como controla un servidor.

**LibreChat** es un **chat empresarial** (*enterprise chat*): una aplicación web, de código abierto con licencia MIT, parecida a los chats comerciales, que se instala en un servidor y se usa desde el navegador. Permite varios proveedores y puntos de acceso, inicio de sesión corporativo con OpenID Connect (OIDC, capítulo 4), agentes y servidores MCP (*Model Context Protocol*, protocolo de contexto de modelo). Alternativa: AnythingLLM. Es el cliente de quienes no programan: Celia Bastidas lo usa para el agente de atención, Óscar Lizarazo para el de finanzas. Corre **en un servidor de la empresa**, de modo que el administrador sí controla su configuración. Un aviso que repite el principio del capítulo 3: ningún chat de código abierto equivale por sí solo a un producto comercial de nivel empresarial; hay que probar cada función que se necesita (inicio de sesión único, o *single sign-on*, SSO; permisos por grupo; auditoría) en la versión que se despliega.

*Diagrama: **Dos clientes, las mismas dos puertas.** A la izquierda, OpenCode (en el portátil del desarrollador) y LibreChat (en un servidor, usado desde el navegador). Ambos inician sesión con el proveedor de identidad. Hacia la derecha, los dos hablan con la puerta de modelos usando una clave virtual y con la puerta MCP usando un token de herramientas. Como las puertas son las mismas, las reglas (modelos permitidos, presupuestos, permisos por herramienta) se escriben una sola vez, en ellas, y no en cada cliente.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/07-clientes-del-empleado.html#07-diagrama-1))

## Conectar el cliente a la puerta de modelos: proveedor compatible con OpenAI y clave por variable de entorno

Como la puerta habla el idioma compatible con OpenAI (capítulo 5), conectar un cliente se reduce a dos datos: la **dirección** (`https://llm.empresa.ejemplo/v1`) y la **clave** (la virtual del empleado). En OpenCode, un archivo `opencode.json` los declara:

```
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "litellm": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Puerta de modelos de la empresa",
      "options": {
        "baseURL": "https://llm.empresa.ejemplo/v1",
        "apiKey": "{env:LITELLM_API_KEY}"
      },
      "models": {
        "enterprise-code": {"name": "Enterprise Code"},
        "enterprise-fast": {"name": "Enterprise Fast"}
      }
    }
  },
  "model": "litellm/enterprise-code"
}
```

Línea por línea: `$schema` dice contra qué esquema se valida el archivo (la práctica del final lo usa). `provider.litellm` es un nombre elegido por la empresa para el proveedor; que se llame `litellm` es solo una etiqueta, el cliente solo ve una API compatible. `npm` indica el adaptador que habla ese idioma. `options.baseURL` apunta a la puerta, no a un proveedor. `options.apiKey` usa la sintaxis `{env:LITELLM_API_KEY}`, con la que OpenCode lee el valor de una **variable de entorno** al cargar el archivo, de modo que **la clave no está escrita en el archivo**, que se puede compartir, versionar y revisar sin riesgo. `models` lista los alias que el cliente muestra: son los de la empresa, no los de ningún proveedor. Y `model` escoge el alias por defecto, con el formato `proveedor/alias`.

De dónde sale la variable de entorno es una pregunta de diseño que el archivo no responde. Escribirla en un archivo de arranque de la terminal la deja en texto claro y la copia a cada proceso. La alternativa es que el CLI corporativo (última sección) la guarde en el **llavero del sistema operativo** (*keychain*, el almacén cifrado que trae cada sistema) y la entregue solo al proceso del cliente al lanzarlo. La clave virtual se aprovisiona de forma segura, individual, y no se distribuye en archivos compartidos.

Una advertencia de honestidad que vale para todo el capítulo: **los formatos de configuración de los clientes cambian con rapidez**. El esquema público de OpenCode, que la práctica descarga, hoy acepta varias formas de declarar un proveedor o un servidor MCP (una más antigua, que es la de arriba, y una más nueva con otras claves, cuyos nombres cambian), y marca la antigua como obsoleta. Por eso la plataforma no confía en la memoria: **valida cada archivo contra el esquema de la versión desplegada**, como en la práctica. Y la integración entre un cliente y la puerta se prueba con el proveedor compatible con OpenAI, que es lo estable, no con una integración experimental específica.

En LibreChat el equivalente vive en `librechat.yaml`, un archivo del servidor, con un punto de acceso personalizado (*custom endpoint*):

```
endpoints:
  custom:
    - name: "Puerta de modelos"
      apiKey: "user_provided"          # cada persona usa su clave virtual; o una referencia ${...} del servidor
      baseURL: "https://llm.empresa.ejemplo/v1"
      models:
        default: ["enterprise-fast"]
        fetch: false
      titleConvo: true
      titleModel: "enterprise-fast"
```

Aquí hay una decisión que se escribe en un registro de decisión de arquitectura (*architecture decision record*, ADR; capítulo 3). Con `apiKey: user_provided`, LibreChat pide a cada persona su clave virtual y la guarda cifrada: el gasto queda atribuido a cada empleado, pero hay que hacer llegar la clave a cada uno. Con una clave de servicio por grupo (`${LIBRECHAT_GRP_ATENCION_KEY}`, definida en el servidor), el empleado no maneja ninguna clave, pero el gasto se atribuye al grupo y no a la persona, a menos que se pase la identidad por otra vía. No hay una respuesta única: depende de cuánto pese la atribución individual para esa área. El inicio de sesión de LibreChat con el proveedor de identidad se configura aparte, con variables de entorno del servidor (`OPENID_ISSUER`, `OPENID_CLIENT_ID`, `OPENID_CLIENT_SECRET`, entre otras), y usa el flujo del capítulo 4.

## Conectar el cliente a la puerta MCP remota con OAuth

La puerta MCP (capítulo 10) es la de las herramientas de negocio: `ticket_search`, `repository_read` y las demás. Un servidor MCP **remoto** (*remote*) se alcanza por HTTP, no por un proceso local, y se declara con su dirección. Lo importante es la autenticación: no lleva una clave pegada, sino **OAuth** (*Open Authorization*, autorización abierta), con el flujo del capítulo 4.

```
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "empresa-herramientas": {
      "type": "remote",
      "url": "https://mcp.empresa.ejemplo/mcp",
      "enabled": true,
      "oauth": {}
    }
  }
}
```

`"oauth": {}` le dice al cliente que use OAuth con lo que el servidor le anuncie, y `"enabled": true` lo activa al arrancar. Lo que ocurre la primera vez que se usa una herramienta es el flujo de la figura «Inicio de sesión con OpenID Connect, paso a paso» del [capítulo 4](https://aaramirez.github.io/plataforma-agentica-empresarial/04-identidad.html#04-diagrama-1), con otro destino: la puerta MCP. Los participantes son cuatro: la persona, con su navegador; el cliente (OpenCode); la puerta MCP, que protege las herramientas; y el proveedor de identidad, que hace de servidor de autorización. En orden: el cliente llama a la puerta MCP sin token y esta le responde que necesita autorización; el cliente descubre del servidor MCP dónde está su servidor de autorización (el proveedor de identidad); abre el navegador; la persona inicia sesión con su segundo factor y da su consentimiento; y el cliente recibe y guarda un **token de herramientas** cuya audiencia es la puerta MCP, no la de modelos. La renovación es automática, con el token de refresco. Para registrar al cliente ante el proveedor hay dos caminos: el **registro dinámico de clientes** (*dynamic client registration*, [RFC 7591](https://www.rfc-editor.org/rfc/rfc7591)), cómodo pero que muchas empresas deshabilitan por seguridad; y un **cliente preregistrado**, que el equipo de plataforma crea de antemano en el proveedor, sin secreto (un cliente público que usa PKCE, *Proof Key for Code Exchange*, un código de un solo uso que reemplaza al secreto del cliente). El segundo se declara así, con un identificador y un alcance:

```
"oauth": {"clientId": "opencode-empresa", "scope": "mcp:tools"}
```

Dos precauciones. La **audiencia**: el token que el cliente recibe debe ser para la puerta MCP, que **lo comprueba y rechaza los demás** (capítulo 6, el reenvío de tokens está prohibido). Y la **dirección fija**: la puerta MCP de negocio es `https://mcp.empresa.ejemplo/mcp` y la de administración, en otra red y con otras credenciales (capítulo 13), no se configura nunca en el cliente de un empleado. Los nombres exactos de las opciones de OAuth, y los comandos del cliente para iniciar o cerrar una autorización, deben comprobarse contra la versión desplegada, con la práctica de validación y la ayuda del propio programa.

## Configuración por capas: empresa, departamento, proyecto y preferencias permitidas

Una empresa de 800 personas no puede pedir a cada una que arme su archivo. La configuración se organiza en **capas** (*layers*), de la más general a la más específica:

1. **Empresa.** Lo que vale para todos: la dirección de la puerta de modelos, la de la puerta MCP, si se pueden compartir sesiones, la política de telemetría. Algunas claves son **obligatorias** (*enforced*) y ninguna capa inferior las puede cambiar.
2. **Departamento.** Lo que depende del grupo: el modelo por defecto de `grp-ai-piloto` es `enterprise-code`; el de atención, `enterprise-fast`.
3. **Proyecto.** Lo que depende del repositorio: instrucciones propias, comandos, un servidor MCP adicional aprobado.
4. **Preferencias permitidas.** Lo que la persona puede decidir: el tema, los atajos, el nivel de detalle.

La regla de fusión es simple, y aun así la fuente de la mayoría de las sorpresas: se parte de la capa más general y **cada capa más específica pisa a la anterior, salvo en las claves que una capa superior bloqueó**.

*Diagrama: **Cuatro capas y una regla.** De arriba abajo, empresa, departamento, proyecto y preferencias, cada una con ejemplos de las claves que fija. La flecha de la derecha indica que gana lo más cercano a la persona, salvo lo bloqueado arriba: en el ejemplo, la dirección de la puerta de modelos y la de la puerta MCP son de la empresa y no se pueden cambiar. Abajo, el resultado efectivo que ve el cliente.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/07-clientes-del-empleado.html#07-diagrama-2))

El **formato** de estas capas es una propuesta corporativa, no un estándar. Lo que sí existe en los clientes es una mecánica parecida. OpenCode, según su documentación, combina un archivo global en la carpeta del usuario, los archivos `opencode.json` del repositorio y una configuración administrada del sistema que prevalece sobre todas. Esa configuración vive en una carpeta de la máquina que exige permisos de administrador (`/etc/opencode` en Linux, `/Library/Application Support/opencode` en macOS y `%ProgramData%\opencode` en Windows) y puede entregarse con las herramientas de gestión de dispositivos de la empresa. Hay una capa aún más alta: las preferencias administradas de macOS y la clave del registro de Windows (`HKLM\SOFTWARE\Policies\opencode`) que esas herramientas pueden fijar prevalecen incluso sobre esa carpeta. Y un límite que conviene saber: los ajustes solos no impiden que alguien añada proveedores, servidores MCP, agentes o complementos; para restringir eso, la configuración administrada trae políticas (`policies`, más abajo). Así que las capas lógicas de la empresa se traducen a archivos físicos:

| Capa lógica | Dónde vive en el portátil | Quién la escribe | ¿Puede cambiarla la persona? |
|---|---|---|---|
| Empresa, obligatoria | configuración administrada del sistema (carpeta del sistema, preferencias administradas o registro) | gestión de dispositivos o `empresa-ai sync` con permisos de administrador | no, sin permisos de administrador |
| Empresa y departamento, por defecto | archivo global del usuario | `empresa-ai sync` | puede editarlo, pero `sync` lo restaura |
| Proyecto | `opencode.json` del repositorio | el equipo del proyecto, por pull request | según el repositorio |
| Preferencias | una sección o archivo que `sync` no toca | la persona | sí, solo claves permitidas |

> **Laboratorio interactivo: Capas de configuración: cambia un valor en cada capa y mira cuál gana**
>
> Cambia una celda de cualquier capa y mira el valor efectivo y de dónde viene. Prueba el «intento de saltarse las reglas»: la persona escribe en su archivo otra dirección para los modelos y el sistema ignora el cambio porque la empresa la bloqueó. Después desbloquea la clave y mira cómo el mismo cambio sí gana.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/07-clientes-del-empleado.html#07-lab-1

## Lo obligatorio se aplica en el servidor y en la red, no solo en un archivo local

Aquí está la idea más importante del capítulo, y la que más se olvida: **un archivo del portátil es del usuario**. Aunque la configuración administrada requiera permisos de administrador, hay desarrolladores con esos permisos, equipos fuera de la gestión, perfiles nuevos, otras máquinas. Si una regla solo existe como una línea de un archivo local, es una **sugerencia**, no una regla.

Entonces, ¿para qué sirven las capas? Para la **comodidad y la coherencia**: que el cliente arranque ya apuntando a la puerta correcta, con los alias correctos, sin que nadie tenga que saberlo. Lo que **impide** algo es otra cosa, y vive donde el usuario no llega:

- **La puerta de modelos.** Solo acepta claves virtuales válidas, solo atiende los alias que el grupo de esa clave tiene permitidos y aplica presupuestos y límites (capítulo 5). Si alguien edita su archivo para pedir un alias que no es suyo, la puerta lo rechaza.
- **La puerta MCP.** Valida el token, su audiencia y la política de cada llamada (capítulo 10). Un servidor MCP añadido a mano en el cliente no tiene acceso a nada de la empresa, porque lo de la empresa solo se alcanza por esta puerta.
- **La red.** Controla la salida (*egress*): desde los portátiles y servidores de la empresa, el tráfico hacia modelos solo puede ir a `llm.empresa.ejemplo`. Si alguien apunta su cliente a `api.otro-proveedor.ejemplo`, la red lo bloquea. Es el control que cubre el caso del proveedor no aprobado (capítulo 17).

*Diagrama: **Qué pasa cuando alguien edita su archivo.** El portátil tiene un `opencode.json` modificado a mano. ① Apunta a otro proveedor: la red de la empresa lo bloquea, porque la salida solo se permite hacia la puerta. ② Apunta a la puerta con la clave de otra persona o con un alias que su grupo no tiene: la puerta lo rechaza. ③ Usa su propia clave y un alias del grupo: pasa, porque es exactamente lo que se le permite. El archivo local nunca fue lo que decidía.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/07-clientes-del-empleado.html#07-diagrama-3))

Algunos clientes empiezan a ofrecer controles propios de este tipo: por ejemplo, el esquema actual de OpenCode incluye una lista de políticas (`policies`) para permitir o negar proveedores y servidores MCP. Son útiles como una capa más, siempre que se verifiquen en la versión desplegada, pero siguen estando del lado del cliente: no reemplazan a la puerta ni a la red. La regla de diseño es una frase: **si romperla no está bloqueada por un servidor o por la red, no es una regla**.

## Un CLI corporativo: entrar, sincronizar, listar skills y agentes, diagnosticar y lanzar

Entre un portátil y las puertas hay mucho que hacer en secuencia: iniciar sesión, obtener la clave virtual, guardarla bien, bajar la configuración de la empresa, instalar los skills asignados, comprobar firmas, abrir el cliente. Hacerlo a mano es un fracaso asegurado. Un **CLI corporativo** (*corporate CLI*) junta esos pasos en comandos. En la empresa ficticia se llama `empresa-ai`:

| Comando | Qué hace |
|---|---|
| `empresa-ai login` | Inicia sesión con OpenID Connect y segundo factor (*multi-factor authentication*, MFA; capítulo 4); aprovisiona la clave virtual y la guarda en el llavero del sistema |
| `empresa-ai sync` | Baja la configuración de las capas de la empresa y del grupo y los skills asignados, y verifica sus firmas (capítulo 9) |
| `empresa-ai skills list` | Muestra los skills asignados e instalados, con su versión |
| `empresa-ai agents list` | Muestra los agentes asignados a la persona (capítulo 11) |
| `empresa-ai doctor` | Diagnostica las siete piezas: identidad, clave, red, puerta MCP, versión, configuración y firmas |
| `empresa-ai launch` | Abre OpenCode con la clave entregada solo a ese proceso y con todo en orden |

La advertencia del documento de arquitectura es sensata, y se conserva: **antes de construir un CLI propio, evaluar lo que ya existe**. Quizá un script de arranque, la gestión de dispositivos de la empresa o los comandos del propio cliente alcancen. Un CLI propio se justifica si hace algo que nada de eso hace, y lo que aquí lo justifica es aprovisionar la clave de forma segura, sincronizar skills firmados y diagnosticar. Y tiene un costo de mantenimiento: es código de la empresa, con sus versiones y sus errores, y entra al catálogo como cualquier otra pieza, con su decisión escrita. Los nombres de los comandos son los del ejemplo del curso, un diseño propuesto y no un producto instalado.

*Diagrama: **El ciclo del CLI corporativo.** De izquierda a derecha: `login` inicia sesión y guarda la clave; `sync` baja la configuración y los skills firmados; `skills list` y `agents list` muestran lo asignado; `doctor` diagnostica; `launch` abre el cliente. El recuadro inferior recuerda que el CLI es una pieza que debe justificarse frente a lo que ya existe.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/07-clientes-del-empleado.html#07-diagrama-4))

Una sesión típica de Adrián, que usa tres de los comandos, uno por línea:

```
empresa-ai login
empresa-ai sync
empresa-ai skills list
```

Lo que cada comando le muestra, en el mismo orden (salida de ejemplo del CLI propuesto):

```
# salida de empresa-ai login
Abriendo el navegador para iniciar sesión en sso.empresa.ejemplo ...
Sesión iniciada: acuellar (grp-ai-piloto). Clave guardada en el llavero.

# salida de empresa-ai sync
Configuración de la empresa: actualizada (hash 9f3a…)
Skills: 5 instalados, 0 nuevos; 5 firmas verificadas

# salida de empresa-ai skills list
corporate-coding-standards   (versión actual)
architecture-review          1.2.0
code-review                  (versión actual)
unit-testing                 (versión actual)
technical-documentation      (versión actual)
```

El comando que más se usa a los dos meses es `doctor`. El diagnóstico es lo que ahorra los tickets de «no me funciona»: en lugar de una persona que describe un síntoma, un reporte que dice qué pieza falló y qué comando la arregla. Por eso cada comprobación tiene dos partes: una **prueba** y un **remedio**.

> **Laboratorio interactivo: El diagnóstico del CLI: rompe una pieza y mira qué informa doctor**
>
> Elige qué se rompe en el portátil de Adrián (la clave, la red, la versión, la configuración, un skill) y ejecuta el diagnóstico. Fíjate en que cada fallo apunta a una comprobación y trae su remedio, y en que algunos, como el presupuesto agotado, no son un error técnico y lo dicen así.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/07-clientes-del-empleado.html#07-lab-2

> **Un caso real.** Cuando un operador FTTH (*fiber to the home*, fibra hasta el hogar) de la región reparte una herramienta nueva a su personal de oficina, lo habitual es que las primeras semanas de soporte se vayan en tres causas: la VPN (*virtual private network*, red privada virtual) apagada, la sesión vencida y una versión vieja del programa. Ninguna es un fallo del producto, y todas se resuelven en un minuto si alguien sabe cuál es. Esa es la justificación de un comando de diagnóstico: convertir un síntoma («no me funciona») en una causa («tu sesión venció, ejecuta `login`») sin pasar por una mesa de ayuda.

> **En la práctica.** **Dos semanas con el piloto.** Rubén Aldana le entrega `empresa-ai` a los 8 desarrolladores del piloto. A los tres días, uno cambia en su `opencode.json` la dirección de los modelos para probar un proveedor que le gusta; la red lo bloquea y su cliente muestra un error de conexión. El diagnóstico dice «la capa obligatoria no coincide con la de la empresa»; ejecuta `sync` y todo vuelve. Irene Castaño revisa el registro de la red y comprueba que el intento está anotado. No hubo sanción ni sorpresa: el cambio estaba permitido en el archivo y bloqueado en la red, exactamente como se diseñó.

## Práctica: leer y validar un archivo de configuración contra su esquema

### Práctica (en la terminal): Valida un opencode.json contra el esquema oficial y rómpelo a propósito

Vas a escribir un `opencode.json` con la configuración de este capítulo y un programa de Python que lo valida con la biblioteca `jsonschema` contra el esquema que el propio archivo declara en `$schema`. Necesitas Python 3.8 o más reciente y conexión a Internet (el programa descarga el esquema público de `https://opencode.ai/config.json`). No usa claves ni cuentas. Crea la carpeta y el entorno:

```
# Windows
mkdir $HOME\validar
cd $HOME\validar
python -m venv .venv
.venv\Scripts\activate
pip install jsonschema

# macOS y Linux
mkdir -p ~/validar
cd ~/validar
python3 -m venv .venv
source .venv/bin/activate
pip install jsonschema
```

1. Guarda este archivo como `opencode.json`:

```
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "litellm": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Puerta de modelos de la empresa",
      "options": {"baseURL": "https://llm.empresa.ejemplo/v1", "apiKey": "{env:LITELLM_API_KEY}"},
      "models": {
        "enterprise-code": {"name": "Enterprise Code"},
        "enterprise-fast": {"name": "Enterprise Fast"}
      }
    }
  },
  "model": "litellm/enterprise-code",
  "mcp": {
    "empresa-herramientas": {"type": "remote", "url": "https://mcp.empresa.ejemplo/mcp", "enabled": true, "oauth": {}}
  }
}
```

2. Guarda este programa como `validar_opencode.py`:

```
"""Valida un opencode.json contra el esquema publicado por OpenCode.

Uso: python validar_opencode.py opencode.json
"""
import json
import sys
import urllib.request

from jsonschema import Draft202012Validator
from jsonschema.exceptions import best_match

sys.stdout.reconfigure(encoding="utf-8")

ruta = sys.argv[1]
configuracion = json.load(open(ruta, encoding="utf-8"))
url = configuracion["$schema"]                                  # el archivo dice contra qué esquema se valida
esquema = json.load(urllib.request.urlopen(urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0"})))

errores = sorted(Draft202012Validator(esquema).iter_errors(configuracion), key=lambda e: list(e.path))
if not errores:
    print(f"{ruta}: válido contra {url}")
for e in errores:
    e = best_match([e]) if not e.context else best_match(e.context)   # baja al error más específico dentro de un «anyOf»
    donde = "/".join(str(p) for p in e.absolute_path) or "(raíz)"
    print(f"{ruta}: error en {donde}: {e.message[:200]}")
sys.exit(1 if errores else 0)
```

3. Valida el archivo correcto:

```
# Windows
python validar_opencode.py opencode.json

# macOS y Linux
python3 validar_opencode.py opencode.json
```

4. Ahora rómpelo de dos maneras, copiando el archivo y editando la copia. Primero, en `roto1.json`, cambia `"model"` por `"modle"`. Después, en `roto2.json`, cambia `"type": "remote"` por `"type": "remoto"`. Valida cada uno:

```
# Windows
python validar_opencode.py roto1.json
python validar_opencode.py roto2.json

# macOS y Linux
python3 validar_opencode.py roto1.json
python3 validar_opencode.py roto2.json
```

**Qué observar:** el archivo correcto sale «válido» (probado con el esquema vigente de OpenCode en diciembre de 2026; el esquema cambia con las versiones). El primer error dice, con claridad, que la propiedad `modle` no está permitida: el esquema atrapa la errata que un cliente quizá ignoraría en silencio, con la consecuencia de usar el modelo por defecto sin que nadie se entere. El segundo error está en `mcp/empresa-herramientas` y su mensaje es menos claro, porque el esquema acepta varias formas para un servidor MCP y ninguna calza: lo útil es **la ubicación** del error. Fíjate también en que la validación no prueba que la dirección exista ni que la clave sirva: comprueba la forma, no el contenido, por eso `doctor` y la puerta siguen haciendo falta. Prueba cambiar el archivo a la forma nueva del esquema (`providers` en lugar de `provider`) y comprueba si sigue siendo válido: así se detecta qué formas acepta tu versión.

## El principio

**El portátil tiene preferencias; las reglas viven en el servidor.** Los clientes son cómodos y reemplazables: se configuran por capas, se diagnostican con un comando y se validan contra su esquema. Lo que decide qué modelo se usa, qué herramienta se llama y a dónde puede salir el tráfico vive en las puertas y en la red, donde el usuario no llega. Con este capítulo se cierra la parte de acceso. En el capítulo 8 empieza la de capacidades como código: los registros que dicen qué existe en la plataforma y quién lo usa.

## Pruébate

### Pruébate

- **¿Por qué un cliente se conecta a la puerta de modelos solo con una dirección y una clave?**
  Respuesta: Porque la puerta habla la API compatible con OpenAI, que los clientes ya entienden; basta apuntar el cliente a su dirección y darle la clave virtual del empleado.
- **¿Por qué la clave se escribe como `{env:LITELLM_API_KEY}` en lugar de pegarla en el archivo?**
  Respuesta: Para que el archivo pueda compartirse, versionarse y revisarse sin exponer un secreto; la clave se entrega por variable de entorno, idealmente desde el llavero del sistema solo al proceso del cliente.
- **Un departamento fija `model = enterprise-code` y una persona escribe `model = enterprise-fast` en su archivo. ¿Cuál gana si la clave no está bloqueada? ¿Y si la empresa la bloqueó?**
  Respuesta: Si no está bloqueada, gana la más cercana a la persona: `enterprise-fast`. Si la empresa la bloqueó, ninguna capa inferior puede cambiarla y el valor de la empresa prevalece.
- **Un desarrollador edita su configuración para apuntar a un proveedor no aprobado. ¿Qué lo impide realmente?**
  Respuesta: La red de la empresa, que solo permite salida hacia la puerta de modelos. El archivo local nunca fue una barrera: es del usuario.
- **¿Qué dos comprobaciones hace la puerta MCP sobre el token que recibe del cliente, además de la firma?**
  Respuesta: Que el emisor sea el proveedor de identidad esperado y que la audiencia sea la puerta MCP; un token emitido para otra puerta se rechaza, y la política decide después si esa persona puede usar esa herramienta.
- **¿Qué problema resuelve `empresa-ai doctor` y qué dos partes tiene cada comprobación?**
  Respuesta: Convierte un síntoma («no me funciona») en una causa identificable sin una mesa de ayuda. Cada comprobación tiene una prueba y un remedio.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué riesgos concretos abre que cualquiera pueda registrar un cliente OAuth por registro dinámico ([RFC 7591](https://www.rfc-editor.org/rfc/rfc7591)) y cómo los reducen los servidores de autorización?
   Pista: busca «[RFC 7591](https://www.rfc-editor.org/rfc/rfc7591) dynamic client registration security considerations».
2. ¿Qué metadatos publica un servidor protegido con OAuth en `/.well-known/oauth-protected-resource` y para qué los usa un cliente MCP?
   Pista: busca «[RFC 9728](https://www.rfc-editor.org/rfc/rfc9728) protected resource metadata».
3. ¿Qué es el llavero de un sistema operativo (Keychain, Credential Manager, libsecret) y cómo protege un secreto mejor que un archivo?
   Pista: busca «OS keychain secret storage credential manager».
4. ¿Qué es la gestión de dispositivos móviles y de escritorio (MDM) y cómo entrega una configuración obligatoria a cientos de portátiles?
   Pista: busca «Intune MDM configuration profile managed settings».
5. ¿Con qué mecanismos concretos (un proxy de salida, filtros por nombre de dominio o listas de direcciones permitidas) se implementa el control de salida de red y qué límites tiene frente al tráfico cifrado?
   Pista: busca «egress filtering allowlist proxy SNI».

## Para saber más

### Para saber más

- [OpenCode: configuración](https://opencode.ai/docs/config/) · las capas, la sustitución de variables y la configuración administrada, en inglés
- [OpenCode: servidores MCP](https://opencode.ai/docs/mcp-servers/) · servidores remotos y OAuth, en inglés
- [LibreChat: configuración de librechat.yaml](https://www.librechat.ai/docs/configuration/librechat_yaml) · puntos de acceso personalizados y servidores MCP, en inglés
- [MCP: autorización](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization) · cómo un cliente MCP obtiene un token para un servidor remoto, en inglés
