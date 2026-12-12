---
titulo: "La puerta a los modelos: LiteLLM, vLLM y las claves virtuales"
curso: "Plataforma agéntica empresarial"
posicion: "Capítulo 05 de 25"
url: https://aaramirez.github.io/plataforma-agentica-empresarial/05-puerta-a-los-modelos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La puerta a los modelos: LiteLLM, vLLM y las claves virtuales

*Los empleados no deben hablar con los proveedores de modelos directamente. Hablan con una puerta propia de la empresa, que les da un alias en lugar de un nombre de proveedor, una clave virtual en lugar de una clave original y una cuota en lugar de un cheque en blanco. Este capítulo arma esa puerta con LiteLLM, la distingue de vLLM y la prueba en tu computadora con un modelo simulado.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/05-puerta-a-los-modelos.html.

## Servidor de inferencia frente a puerta de modelos (*model gateway*): vLLM y LiteLLM

Rubén Aldana, el ingeniero de plataforma, empieza la semana 2 del primer mes con una pregunta de su propia lista: ¿alguien en la empresa necesita **vLLM**, **LiteLLM**, o los dos? La confusión es común porque ambos nombres aparecen juntos en casi todos los artículos sobre plataformas de IA y los dos «sirven modelos». No hacen lo mismo.

> **Imagínalo así.** Piensa en un restaurante con cocina y con recepción. La cocina cocina: tiene los hornos, los cocineros y la capacidad de producir platos por hora. La recepción no cocina nada: toma el pedido, comprueba que el cliente tiene reserva, anota la cuenta, decide a qué cocina mandar el plato (puede haber una propia y una de un proveedor externo) y, si una cocina se incendia, redirige el pedido a otra. Un **servidor de inferencia** es la cocina; una **puerta de modelos** es la recepción. Se puede tener recepción sin cocina propia (todas las cocinas son de terceros), y eso es lo normal al empezar.

Un **servidor de inferencia** (*inference server*) carga los pesos de un modelo en una GPU y genera tokens lo más rápido posible. **vLLM** es el ejemplo más conocido: un proyecto de código abierto con licencia Apache 2.0, nacido en la Universidad de California en Berkeley, que usa técnicas como la atención paginada (*PagedAttention*) y el procesamiento por lotes continuo (*continuous batching*) para atender a muchos usuarios a la vez con una misma GPU, y que ofrece una API compatible con OpenAI. Alternativas: SGLang y llama.cpp. Un servidor de inferencia no sabe quién eres, ni cuánto has gastado, ni a qué grupo perteneces: recibe una petición y devuelve texto.

Una **puerta de modelos** (*model gateway*) está un nivel arriba: recibe peticiones de los clientes, decide si se permiten y las reenvía a **uno de varios destinos**, que pueden ser proveedores externos o un servidor de inferencia propio. **LiteLLM** es el ejemplo de este curso: un proyecto de código abierto que se usa como biblioteca de Python o como servidor (*proxy*), y que ofrece una sola API en formato OpenAI para más de cien proveedores. Alternativas del mercado: Bifrost y agentgateway. Su núcleo tiene licencia MIT y algunas funciones, como el inicio de sesión único para su consola de administración (más allá de un número pequeño de usuarios), la autenticación con JWT (*JSON Web Token*), los registros de auditoría y la rotación automática de claves, requieren una licencia comercial; la [página de la edición empresarial](https://docs.litellm.ai/docs/enterprise) de LiteLLM lista lo que incluye y dice que el inicio de sesión único es gratuito hasta 5 usuarios. Esa frontera entre lo libre y lo pago es justamente lo que enseñó el capítulo 3: se revisa antes de adoptar.

*Diagrama: **Dos piezas distintas.** A la izquierda, los clientes que piden un alias (por ejemplo `model=enterprise-code`). En el centro, la puerta de modelos y las seis cosas que hace: comprobar la clave, traducir el alias a un modelo real, aplicar cuotas y presupuestos, usar un respaldo si algo falla, registrar el consumo y hablar una sola API. A la derecha, los dos destinos posibles: proveedores externos aprobados y, solo si la empresa lo decide, un servidor de inferencia propio como vLLM. La puerta decide a dónde; el servidor ejecuta el modelo.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/05-puerta-a-los-modelos.html#05-diagrama-1))

Tres razones por las que la plataforma empieza por la puerta y no por la inferencia:

- **Control.** Es el único lugar por donde pasan todas las peticiones, así que es el único lugar donde se puede contar, limitar, registrar y cortar. Sin ella, cada herramienta hablaría con su proveedor y habría tantos paneles de consumo como herramientas.
- **Independencia.** Si mañana un proveedor sube precios o falla, la puerta cambia el destino sin que ningún cliente se entere.
- **Costo de partida.** Una puerta es un servicio liviano que corre sin GPU; una inferencia propia exige hardware, personal y mantenimiento. El capítulo 3 ya dijo que alojar modelos no entra sin necesidad demostrada. La última sección de este capítulo muestra cómo se mira esa decisión.

## La API compatible con OpenAI: por qué casi todo habla el mismo idioma

Cuando alguien dice «compatible con OpenAI» no habla de la empresa, sino de un contrato: la forma de la petición y de la respuesta del servicio de chat que OpenAI popularizó. Una petición a `POST /v1/chat/completions` se ve así:

```
{
  "model": "enterprise-code",
  "messages": [
    {"role": "system", "content": "Eres un asistente de código."},
    {"role": "user", "content": "Escribe una función que sume dos números."}
  ],
  "max_tokens": 200
}
```

y la respuesta trae el texto en `choices[0].message.content` y el consumo en `usage`, con tokens de entrada (`prompt_tokens`) y de salida (`completion_tokens`). Hay otros contratos (los proveedores tienen el suyo, y OpenAI ha publicado también otros formatos más nuevos), pero este es el que casi todo el ecosistema entiende: los clientes de código, los chats empresariales, las bibliotecas de Python y JavaScript, y los servidores de inferencia como vLLM.

Eso explica el diseño de la puerta. Como los clientes hablan este idioma, el único dato que cambia entre «hablar con un proveedor» y «hablar con la plataforma» es **la dirección**: en vez de `https://api.proveedor.ejemplo/v1`, el cliente usa `https://llm.empresa.ejemplo/v1`. La puerta traduce, hacia atrás, al formato propio de cada proveedor. Un **token** (*token*), recuerda, es el trozo de texto que cuenta un modelo (una palabra corta o parte de una larga) y la unidad en la que se cobra y se limita todo en este capítulo.

## Alias de modelos: «enterprise-code» y «enterprise-reasoning» en lugar de nombres de proveedor

Si un skill dice «usa el modelo X del proveedor Y», cada vez que ese proveedor retira el modelo hay que editar cada skill, cada agente y cada archivo de configuración. La plataforma evita eso con **alias** (*aliases*): nombres propios de la empresa que describen **para qué sirve** el modelo, no quién lo fabrica.

*Diagrama: **Tres alias, tres usos.** Cada fila une lo que pide el cliente (el alias de la izquierda) con lo que decide la plataforma (a la derecha): a qué modelo apunta, cuánto cuesta por millón de tokens y cuál es su alias de respaldo. Los precios son de ejemplo del curso, no de un proveedor. Cambiar el modelo detrás de un alias es editar una línea de la configuración de la puerta.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/05-puerta-a-los-modelos.html#05-diagrama-2))

La configuración de LiteLLM es un archivo YAML. Esta es una versión mínima de los tres alias de la empresa ficticia; los nombres `proveedor-a/…` son marcadores: ahí va el modelo real que la empresa haya aprobado.

```
# infrastructure/litellm/config.yaml
model_list:
  - model_name: enterprise-fast                  # el alias que piden los clientes
    litellm_params:
      model: proveedor-a/modelo-pequeno          # el modelo real, hoy
      api_key: os.environ/PROVEEDOR_A_KEY        # la clave original vive en una variable de entorno
      input_cost_per_token: 0.0000002            # 0,20 USD por millón
      output_cost_per_token: 0.0000008           # 0,80 USD por millón
  - model_name: enterprise-code
    litellm_params:
      model: proveedor-a/modelo-de-codigo
      api_key: os.environ/PROVEEDOR_A_KEY
      input_cost_per_token: 0.000003             # 3 USD por millón
      output_cost_per_token: 0.000015            # 15 USD por millón
  - model_name: enterprise-reasoning
    litellm_params:
      model: proveedor-b/modelo-de-razonamiento
      api_key: os.environ/PROVEEDOR_B_KEY
      input_cost_per_token: 0.000005             # 5 USD por millón
      output_cost_per_token: 0.000025            # 25 USD por millón

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY      # la clave maestra (master key), la de administración: solo la usa la plataforma
  database_url: os.environ/DATABASE_URL          # PostgreSQL: sin base de datos no hay claves virtuales
```

Línea por línea: `model_name` es lo que ve el cliente; `litellm_params.model` es el destino real; `api_key: os.environ/…` le dice a LiteLLM que lea la clave original de una variable de entorno, de modo que **no está escrita en el archivo** (el capítulo 6 muestra de dónde sale esa variable: una bóveda de secretos); los precios por token permiten que la puerta calcule el costo de cada petición aunque el proveedor no lo informe. Si dos entradas comparten el mismo `model_name`, LiteLLM las trata como un grupo y reparte entre ellas, lo que sirve para tener el mismo alias en dos cuentas o dos regiones.

Un ejemplo de costo con la tabla de precios de la ficha: Adrián pide una revisión de arquitectura a `enterprise-code` con 200.000 tokens de entrada y 40.000 de salida. Cuesta 0,2 × 3 + 0,04 × 15 = 0,60 + 0,60 = **1,20 USD**. Con su presupuesto de 50 USD al mes, le alcanza para unas 40 revisiones así. La misma tarea con `enterprise-fast` costaría 0,2 × 0,20 + 0,04 × 0,80 = 0,07 USD. Esa diferencia, en uno u otro sentido, es lo que hace útil tener alias por uso.

> **Laboratorio interactivo: La puerta en vivo: quién pide, qué alias y cuánto le queda**
>
> Elige un empleado y un alias, ajusta el tamaño de la petición y envía. Mira cuándo la puerta responde y cuándo rechaza: alias fuera de su grupo, presupuesto agotado o demasiadas peticiones por minuto. Activa el proveedor caído y mira entrar el respaldo: solo `enterprise-code` tiene uno declarado (`enterprise-reasoning`), como en la configuración del enrutador de más abajo; los otros alias fallan.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/05-puerta-a-los-modelos.html#05-lab-1

## Claves virtuales (*virtual API keys*) por empleado, equipo y proyecto

La clave original del proveedor es un secreto de alto valor: da acceso a todo, sin límite y sin saber quién la usa. Si cada empleado la tuviera, no habría forma de saber quién gastó qué ni de retirar el acceso de uno sin cambiarla para todos. La puerta resuelve esto con **claves virtuales**: credenciales propias de la plataforma, que empiezan con `sk-`, que **solo funcionan contra la puerta** y que llevan sus propios límites. La clave original queda dentro de la puerta y nadie más la ve.

*Diagrama: **La jerarquía de claves.** Arriba, la clave maestra, que solo usa el equipo de plataforma para administrar. Debajo, un equipo por grupo corporativo (el mismo `grp-…` del capítulo 4), con los modelos y el presupuesto de ese grupo. Dentro de cada equipo, las claves individuales, una por persona, y alguna clave de proyecto con su propio tope. Cada clave lleva dueño, equipo, modelos, presupuesto con ventana y límites por minuto.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/05-puerta-a-los-modelos.html#05-diagrama-3))

Se crean con la API de administración de la puerta, que necesita la clave maestra y una base de datos PostgreSQL donde guardar equipos, claves y gasto. Un ejemplo de alta para Adrián, que es lo que hace el paso 4 del alta del capítulo 4:

```
# Windows
$cuerpo = '{"user_id": "acuellar", "team_id": "grp-ai-piloto", "key_alias": "acuellar-opencode", "models": ["enterprise-fast", "enterprise-code", "enterprise-reasoning"], "max_budget": 50, "budget_duration": "30d", "rpm_limit": 60, "tpm_limit": 200000}'
Invoke-RestMethod -Method Post -Uri https://llm.empresa.ejemplo/key/generate -Headers @{Authorization = "Bearer $env:LITELLM_MASTER_KEY"} -ContentType "application/json" -Body $cuerpo

# macOS y Linux
curl https://llm.empresa.ejemplo/key/generate -H "Authorization: Bearer $LITELLM_MASTER_KEY" -H "Content-Type: application/json" -d '{"user_id": "acuellar", "team_id": "grp-ai-piloto", "key_alias": "acuellar-opencode", "models": ["enterprise-fast", "enterprise-code", "enterprise-reasoning"], "max_budget": 50, "budget_duration": "30d", "rpm_limit": 60, "tpm_limit": 200000}'
```

El cuerpo es el mismo JSON en los dos sistemas: `user_id`, `team_id`, `key_alias`, `models`, `max_budget`, `budget_duration`, `rpm_limit` y `tpm_limit`. El dominio es el del ejemplo y no existe: son comandos para leer, no para pegar tal cual.

La respuesta incluye la clave `sk-…`, que **se muestra una sola vez**: se entrega a Adrián por un canal seguro (el capítulo 7 muestra cómo la guarda el CLI corporativo) y no se vuelve a mostrar. Los campos que importan: `user_id` y `team_id` atan el gasto a una persona y a un grupo; `models` es la lista de alias permitidos; `max_budget` con `budget_duration` es el tope y su ventana; `rpm_limit` y `tpm_limit` son los límites por minuto. Los nombres de los campos son los que documenta LiteLLM para sus claves; conviene confirmarlos con la versión desplegada, porque el proyecto cambia con rapidez.

Hay tres niveles útiles, y se diferencian por el tipo de pregunta que contestan:

| Nivel | Pregunta que responde | Ejemplo |
|---|---|---|
| **Persona** | ¿Cuánto gastó Adrián este mes? | clave `acuellar-opencode`, 50 USD |
| **Equipo** | ¿Cuánto gasta el grupo de atención? | `grp-atencion`, 15 USD por persona |
| **Proyecto o agente** | ¿Cuánto cuesta el agente de atención en total? | clave de servicio de `agente-atencion`, con tope propio |

Los agentes que corren sin una persona delante (el capítulo 11 y el 13) usan **claves de servicio** propias, con dueño humano registrado y tope propio, nunca la clave de una persona.

## Cuotas, límites de tasa (*rate limits*) y presupuestos

Hay tres controles distintos, y se confunden con facilidad porque los tres terminan en un rechazo:

- **Límite de peticiones por minuto** (*requests per minute*, RPM): cuántas llamadas puede hacer una clave. Protege a los proveedores de ráfagas y a la plataforma de un bucle descontrolado.
- **Límite de tokens por minuto** (*tokens per minute*, TPM): cuántos tokens puede mover. Una sola petición con un documento enorme puede pesar más que cien pequeñas.
- **Presupuesto** (*budget*): cuántos dólares puede gastar en una ventana. Protege el bolsillo, no el rendimiento.

Cuando una clave excede alguno de los tres, la puerta rechaza la petición con un error de la API, que el cliente muestra al usuario (un buen cliente dice qué límite se alcanzó). El presupuesto se reinicia con la ventana (`budget_duration`: por ejemplo cada 30 días, o cada mes calendario). Un detalle útil de operar: la puerta comprueba el gasto **acumulado antes** de atender, de modo que la petición que cruza el tope se atiende y la siguiente se rechaza. Por eso el tope real puede excederse en el costo de una petición; para topes duros, se combinan con el límite de tokens por petición.

Matías Ochoa, de FinOps (*financial operations*, la gestión del costo de la nube y de la IA), usa estos controles de dos maneras. Los **topes duros** son los de la tabla de grupos (50, 15, 10, 30 y 100 USD por persona). Las **alertas blandas** avisan antes de llegar: por ejemplo, al 80 % del presupuesto de un grupo. Los presupuestos y los límites por clave y por equipo están en la versión abierta de LiteLLM; la [página de la edición empresarial](https://docs.litellm.ai/docs/enterprise) menciona entre sus funciones a los administradores de equipo y las alertas antes de llegar al tope, así que conviene comprobar en tu versión qué alertas funcionan sin licencia. Mientras tanto, la alerta blanda se puede resolver con una consulta diaria que haga `finops-manager` (el agente de solo lectura del capítulo 13). Una decisión que conviene tomar de antemano: cuando se agota el presupuesto de alguien, ¿qué pasa el día 28? La plataforma puede dejarlo sin servicio hasta el mes siguiente, pedir una ampliación aprobada, o bajarlo a un alias más barato. Lo importante es que sea una regla escrita y no una sorpresa.

La anomalía de tokens del capítulo 15 empieza aquí. Cuando la versión `1.3.0` de `agente-atencion` entre en un bucle de reintentos y cuadruplique su consumo, lo que primero lo delata es la serie de gasto de la clave de servicio del agente; el tope y la alerta son las que dan tiempo para detenerlo antes de que cueste de verdad.

## Respaldo (*fallback*) y enrutado entre modelos autorizados

Los proveedores fallan: devuelven errores de sobrecarga, tardan demasiado o están en mantenimiento. La puerta puede **reintentar** y, si el destino principal sigue fallando, pasar a un **respaldo** (*fallback*): otro alias que sirva para lo mismo. En LiteLLM se declara en la configuración del enrutador:

```
router_settings:
  num_retries: 1                                   # un reintento antes de rendirse
  allowed_fails: 3                                 # fallos antes de sacar un destino de la rotación
  cooldown_time: 30                                # segundos fuera de la rotación
  fallbacks: [{"enterprise-code": ["enterprise-reasoning"]}]
```

Léelo así: si `enterprise-code` falla tras un reintento, la petición pasa a `enterprise-reasoning`. Hay variantes para errores de ventana de contexto excedida y de política de contenido, y una lista por defecto para los alias que no tienen una específica.

*Diagrama: **Respaldo entre modelos.** El cliente pide `enterprise-code`; la puerta comprueba la clave y envía la petición al modelo principal. Si responde con un error de límite, de servidor o por tiempo agotado, la puerta reintenta una vez y, si sigue fallando, pasa al alias de respaldo. Un respaldo solo es válido si ese alias está en la lista de modelos del grupo. Si no, el cliente recibe un error claro.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/05-puerta-a-los-modelos.html#05-diagrama-4))

Hay una trampa del respaldo que merece su propio párrafo: **un respaldo cambia el modelo, y con él el precio, la calidad y el proveedor que ve los datos.** `enterprise-reasoning` cuesta 5 USD por millón de tokens de entrada frente a 3 de `enterprise-code`. Un respaldo silencioso a un alias más caro puede duplicar la factura de una tarde de caída; un respaldo a un proveedor que no pasó la revisión de datos es una fuga. Por eso la regla de la plataforma es **respaldo autorizado**: los destinos de respaldo se escriben de antemano, deben ser alias que el grupo ya tiene permitidos, y el cambio queda en el registro (LiteLLM informa en una cabecera de respuesta qué grupo de modelos atendió). Verifica en tu versión que el respaldo respete la lista de modelos de la clave; si no lo hace, diseña los grupos de modo que todo respaldo sea un alias permitido.

Los límites de tasa, los cortacircuitos y los flujos de reintento del lado de la plataforma completa son el tema del capítulo 19.

## ¿Inferencia propia? Cuándo se justifica alojar modelos (*self-hosting*)

Llega el momento de hablar de vLLM, ahora que se sabe qué hace la puerta. Alojar modelos propios (*self-hosting*) significa comprar o alquilar servidores con GPU, instalar un servidor de inferencia y mantenerlo. Se justifica en cuatro casos:

1. **Datos que no pueden salir** de la red de la empresa, por contrato o por regulación.
2. **Volumen muy alto y estable**, en el que pagar por servidor sale más barato que pagar por token.
3. **Latencia o disponibilidad** que un proveedor no ofrece, por ejemplo en una planta sin internet estable.
4. **Un modelo especializado** que la empresa ajustó y no existe como servicio.

Y tiene costos que no están en la factura de la GPU: personal que lo opere, actualizaciones de modelos que salen cada pocos meses, monitoreo, redundancia y el hecho de que los modelos abiertos que caben en un servidor son distintos de los más grandes que ofrecen los proveedores, con otra calidad en tus tareas. La cuenta básica es una comparación de dos curvas: el costo externo **crece en línea recta** con los tokens (`volumen × precio`), y el costo propio **sube en escalones**: un servidor cuesta lo mismo con poco uso que con mucho, y al llenarse hay que agregar otro.

Con datos ilustrativos del curso: si la empresa usara `enterprise-code` con una mezcla de tres tokens de entrada por cada uno de salida, el precio mezclado sería (3 × 3 + 1 × 15) ÷ 4 = 6 USD por millón de tokens. Imagina un servidor de 3.000 USD al mes que atiende hasta 800 millones de tokens, y 2.500 USD al mes de costo fijo para operarlo (una fracción de una persona, monitoreo, red). Con un solo servidor cuesta 5.500 USD; con dos, 8.500. Esa escalera solo queda por debajo de la recta del proveedor cuando el volumen pasa de unos 1.400 millones de tokens al mes. A su vez, los ocho desarrolladores del piloto, a 50 USD al mes cada uno, gastan como máximo unos 67 millones de tokens (8 × 50 ÷ 6): veinte veces menos. La empresa ficticia, por lo tanto, arranca solo con la puerta. Si algún día cambia de opinión, lo hará por una decisión escrita (un registro de decisión de arquitectura, *architecture decision record*, ADR; capítulo 3), con sus propios números.

> **Laboratorio interactivo: Inferencia propia o externa: dónde se cruzan las curvas**
>
> Mueve el volumen de tokens, el precio externo, el costo del servidor, su capacidad y el costo fijo de operarlo, y mira dónde la escalera de la inferencia propia cruza la recta del proveedor. Los números son ilustrativos: la decisión real exige los tuyos y una prueba de calidad con tus tareas.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/05-puerta-a-los-modelos.html#05-lab-2

## Práctica: levantar LiteLLM con un modelo simulado en Python y llamarlo como si fuera OpenAI

### Práctica (en la terminal): Una puerta de modelos local, sin claves y sin proveedores

Vas a instalar LiteLLM en un entorno virtual, levantar su proxy con tres alias que responden con texto simulado (la opción `mock_response`) y llamarlo con el cliente oficial de OpenAI para ver el alias, el respaldo y el costo calculado. No necesitas cuentas ni claves de ningún proveedor y no sale ningún dato. Necesitas Python 3.10 o más reciente y unos 500 MB de espacio. Probado con LiteLLM 1.113.3. Crea la carpeta y el entorno:

```
# Windows
mkdir $HOME\puerta
cd $HOME\puerta
python -m venv .venv
.venv\Scripts\activate
pip install "litellm[proxy]" openai
$env:PYTHONUTF8 = "1"

# macOS y Linux
mkdir -p ~/puerta
cd ~/puerta
python3 -m venv .venv
source .venv/bin/activate
pip install "litellm[proxy]" openai
export PYTHONUTF8=1
```

La variable `PYTHONUTF8` evita un error de codificación al arrancar en Windows.

1. Guarda este archivo como `litellm.yaml`. Los tres alias apuntan a un modelo inexistente, pero la opción `mock_response` hace que LiteLLM conteste sin llamar a nadie. El alias `enterprise-code` está configurado para fallar con un error de límite, para que veas el respaldo funcionar:

```
model_list:
  - model_name: enterprise-fast
    litellm_params:
      model: openai/modelo-simulado-rapido
      api_key: "sin-clave"
      mock_response: "Resumen listo (respuesta simulada de enterprise-fast)."
      input_cost_per_token: 0.0000002
      output_cost_per_token: 0.0000008
  - model_name: enterprise-code
    litellm_params:
      model: openai/modelo-simulado-codigo
      api_key: "sin-clave"
      mock_response: "litellm.RateLimitError"
      input_cost_per_token: 0.000003
      output_cost_per_token: 0.000015
  - model_name: enterprise-reasoning
    litellm_params:
      model: openai/modelo-simulado-razonamiento
      api_key: "sin-clave"
      mock_response: "Análisis listo (respuesta simulada de enterprise-reasoning)."
      input_cost_per_token: 0.000005
      output_cost_per_token: 0.000025

router_settings:
  num_retries: 1
  fallbacks: [{"enterprise-code": ["enterprise-reasoning"]}]

general_settings:
  master_key: sk-admin-de-prueba
```

2. Arranca la puerta. Déjala corriendo en esta terminal; tarda unos 20 segundos en estar lista y escribe «Application startup complete»:

```
litellm --config litellm.yaml --port 4000
```

3. Abre una **segunda terminal**, entra a la carpeta, activa el entorno (`cd` y `activate`, como arriba) y guarda este cliente como `cliente.py`:

```
"""Llama a la puerta de modelos local con el cliente de OpenAI, como lo haría OpenCode.

Uso: python cliente.py
"""
import sys

from openai import OpenAI

sys.stdout.reconfigure(encoding="utf-8")

cliente = OpenAI(base_url="http://localhost:4000/v1", api_key="sk-admin-de-prueba")

print("Alias que ofrece la puerta:", [m.id for m in cliente.models.list().data])

for alias in ["enterprise-fast", "enterprise-code", "enterprise-reasoning"]:
    bruto = cliente.chat.completions.with_raw_response.create(
        model=alias,
        messages=[{"role": "user", "content": "Escribe una función que sume dos números."}],
    )
    r = bruto.parse()
    h = bruto.headers
    print(f"\nPedí {alias}")
    print("  respuesta:", r.choices[0].message.content)
    print("  atendió el grupo de modelos:", h.get("x-litellm-model-group"))
    print("  costo calculado por la puerta:", h.get("x-litellm-response-cost"), "USD")
    print("  tokens:", r.usage.prompt_tokens, "de entrada,", r.usage.completion_tokens, "de salida")

try:
    cliente.chat.completions.create(model="gpt-cualquiera", messages=[{"role": "user", "content": "hola"}])
except Exception as error:
    print("\nUn alias que no existe:", type(error).__name__, str(error)[:120])

try:
    OpenAI(base_url="http://localhost:4000/v1", api_key="sk-inventada").models.list()
except Exception as error:
    print("Una clave inventada:", type(error).__name__, str(error)[:120])
```

4. Córrelo:

```
# Windows
python cliente.py

# macOS y Linux
python3 cliente.py
```

5. Cuando termines, vuelve a la primera terminal y detén la puerta con Ctrl+C.

**Qué observar:** el cliente usó la biblioteca de OpenAI sin saberlo: solo cambió `base_url`. Pediste `enterprise-code`, pero la respuesta viene de `enterprise-reasoning` y así lo dice la cabecera `x-litellm-model-group`: ese es el respaldo, con otro precio (el costo de 0,00055 USD es el de `enterprise-reasoning` para 10 tokens de entrada y 20 de salida). Un alias inexistente da un error 400 y una clave inventada, un 401: la puerta rechaza antes de llegar a ningún proveedor. El error de la clave dice además que, sin base de datos configurada, la puerta no puede buscar claves virtuales: eso es lo que agrega PostgreSQL en la plataforma real, y por eso aquí solo funciona la clave maestra. Cambia `mock_response` de `enterprise-code` por un texto normal y vuelve a correrlo: el respaldo desaparece.

## El principio

**Los empleados piden un alias; la plataforma decide el modelo, la cuota y el costo.** Ninguna herramienta, skill ni agente conoce al proveedor ni su clave original: conocen un alias y una clave virtual individual que la puerta puede limitar, contar y retirar. En el capítulo 6 se ve qué pasa cuando una herramienta necesita llegar más lejos, a un sistema de la empresa, sin que la clave original llegue nunca al portátil.

## Pruébate

### Pruébate

- **¿Qué hace una puerta de modelos que no hace un servidor de inferencia, y al revés?**
  Respuesta: La puerta decide quién entra, a qué alias se permite, cuánto puede gastar y a dónde va la petición, pero no ejecuta modelos. El servidor de inferencia carga el modelo en la GPU y genera tokens, pero no sabe de empleados, cuotas ni presupuestos.
- **¿Por qué se piden alias como `enterprise-code` en lugar de nombres de modelos de un proveedor?**
  Respuesta: Porque así los skills, agentes y configuraciones no dependen del proveedor: cambiar el modelo detrás del alias es una edición en la puerta, y ningún cliente cambia.
- **Adrián hace una petición a `enterprise-code` con 100.000 tokens de entrada y 10.000 de salida. ¿Cuánto cuesta con los precios del curso?**
  Respuesta: 0,1 × 3 + 0,01 × 15 = 0,30 + 0,15 = 0,45 USD.
- **¿Qué ventaja da una clave virtual individual frente a compartir la clave del proveedor?**
  Respuesta: Atribuye el gasto a una persona, limita sus modelos y su presupuesto, y se puede revocar sin tocar la clave original ni afectar a nadie más.
- **¿En qué se diferencian el límite por minuto y el presupuesto?**
  Respuesta: El límite por minuto (peticiones o tokens) protege el rendimiento y frena ráfagas; el presupuesto limita los dólares gastados en una ventana de tiempo, como 30 días.
- **¿Por qué un respaldo automático puede ser un problema si no está controlado?**
  Respuesta: Porque cambia el modelo y con él el precio, la calidad y el proveedor que ve los datos. Un respaldo debe ser un alias ya autorizado para ese grupo, escrito de antemano y registrado.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué guarda la caché de claves y valores (*KV cache*) de un modelo mientras genera texto, y cómo la organiza la atención paginada (*PagedAttention*) para no desperdiciar memoria de la GPU?
   Pista: busca «vLLM PagedAttention paper KV cache».
2. ¿Cómo parte un tokenizador de tipo BPE (*byte-pair encoding*) un texto en tokens, y por qué el mismo texto cuesta distinto en inglés y en español?
   Pista: busca «tokenizador BPE idiomas número de tokens».
3. ¿Qué cambia en cada paso de generación cuando un servidor usa lotes continuos en lugar de esperar a que termine todo un lote de peticiones?
   Pista: busca «continuous batching LLM inference Orca».
4. ¿Qué es el almacenamiento de prefijos en caché (*prompt caching*) y por qué algunos proveedores cobran menos por la parte repetida de una petición?
   Pista: busca «prompt caching precio tokens en caché».
5. ¿Qué es un código de error HTTP 429 y qué significa la cabecera `Retry-After`?
   Pista: busca «HTTP 429 Retry-After».

## Para saber más

### Para saber más

- [LiteLLM: documentación](https://docs.litellm.ai/) · el proxy, las claves virtuales, los presupuestos y el enrutador, en inglés
- [LiteLLM: edición empresarial](https://docs.litellm.ai/docs/enterprise) · qué incluye la licencia comercial frente a la versión abierta, en inglés
- [vLLM: documentación](https://docs.vllm.ai/) · el servidor de inferencia de código abierto, en inglés
- [OpenAI API: Chat Completions](https://platform.openai.com/docs/api-reference/chat) · el contrato de la API que casi todo el ecosistema imita, en inglés
