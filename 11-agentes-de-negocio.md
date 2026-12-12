---
titulo: "Agentes de negocio: composición, manifiesto y asignación por rol"
curso: "Plataforma agéntica empresarial"
posicion: "Capítulo 11 de 25"
url: https://aaramirez.github.io/plataforma-agentica-empresarial/11-agentes-de-negocio.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Agentes de negocio: composición, manifiesto y asignación por rol

*Un agente no es una conversación guardada: es una receta con dueño. Dice qué modelo usa, qué skills trae, qué herramientas puede pedir, cuánto puede gastar y a quién se le entrega. Este capítulo escribe esa receta, la valida contra los registros y la asigna a los empleados de la empresa ficticia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/11-agentes-de-negocio.html.

## Agentes de negocio frente a agentes administrativos

Hasta aquí la plataforma de la empresa ficticia tiene piezas sueltas: una puerta a los modelos (capítulo 5), skills firmados (capítulo 9) y una puerta de herramientas que decide llamada por llamada (capítulo 10). Falta lo que las junta para que Celia Bastidas, supervisora del centro de atención, abra LibreChat y encuentre algo que ya sabe atender un reclamo. Ese algo es un **agente** (*agent*): un modelo de lenguaje que, dentro de un ciclo, decide qué herramienta pedir, lee el resultado y sigue hasta terminar la tarea o toparse con un límite.

> **Imagínalo así.** Piensa en el puesto de «cajero» de un banco. El puesto no es la persona: es una descripción que dice qué ventanilla ocupa, qué operaciones puede hacer, hasta qué monto sin pedir firma y a quién reporta. Quien se sienta ahí cambia, el puesto sigue. Un agente de la plataforma es ese puesto escrito: cualquiera que reciba el agente recibe también todo lo que el puesto permite y todo lo que prohíbe.

La plataforma distingue dos familias, y no se mezclan. Los **agentes de negocio** (*business agents*) trabajan para un empleado: atienden reclamos, resumen órdenes de trabajo, concilian facturas, escriben código. Los **agentes administrativos** (*management agents*) trabajan para la plataforma: publican skills, vigilan costos, rotan credenciales. Los primeros se explican en este capítulo; los segundos, con su identidad de servicio y su puerta separada, en el capítulo 13.

*Diagrama: **Dos familias de agentes, dos mundos separados.** Las dos columnas comparan, fila por fila, para quién trabaja cada agente, con qué identidad, por qué puerta (las puertas MCP, de *Model Context Protocol*, son las que reciben las llamadas a herramientas; capítulo 10), qué herramientas ve, quién es su dueño humano y quién confirma. El agente de negocio actúa con la identidad de la persona que lo usa; el administrativo, con una identidad de servicio propia. Lo que uno puede hacer nunca se hereda al otro.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/11-agentes-de-negocio.html#11-diagrama-1))

La diferencia de fondo es de quién es la autoridad. Un agente de negocio nunca tiene más poder que la persona que lo usa: si Óscar no puede abrir la ficha de contacto de un cliente en el CRM (*customer relationship management*, el sistema donde se guardan los datos de los clientes), su agente tampoco. Un agente administrativo, en cambio, tiene permisos propios, porque no actúa en nombre de nadie, y por eso mismo sus permisos son mínimos y están separados. Mezclarlos, por ejemplo con un agente de atención que también pueda reiniciar servicios «por si acaso», es la forma más rápida de convertir un error de redacción en un incidente.

## El manifiesto de un agente: modelo, skills, herramientas, permisos, disparadores y límites

El **manifiesto** (*manifest*) es el archivo que declara el agente. Vive en el repositorio de la plataforma, junto a los demás artefactos de negocio (`business/agents/`, capítulo 8), y el registro de agentes lo publica con versión, como cualquier otra capacidad. Es un **formato corporativo propuesto, no un estándar**: cada herramienta del mercado tiene su propio formato de agente, y la plataforma traduce el manifiesto a cada una. Este es el de `agente-atencion`, versión `1.2.0`:

```
agent:
  id: agente-atencion
  version: 1.2.0
  type: business
  owner: cbastidas
  channel: librechat
  assigned_to: [grp-atencion]
  model: enterprise-fast
  skills: [ticket-triage, refund-policy-guide]
  tools: [ticket_search, ticket_create, crm_customer_read, knowledge_search]
  confirm: [ticket_create]
  triggers: [user_message]
  limits:
    max_steps: 12
    max_seconds: 90
    max_tool_calls: 20
    max_cost_usd: 0.05
```

Se lee línea por línea:

- `id` y `version`: el nombre estable del agente y su versión semántica (*semantic versioning*: tres números, mayor.menor.parche). Un cambio de instrucciones o de herramientas es una versión nueva; la `1.2.0` sigue existiendo cuando sale la `1.3.0`, y por eso se puede volver a ella.
- `owner`: una persona, no un equipo ni un correo compartido. `cbastidas` responde por lo que el agente hace y decide cuándo cambiarlo. El dueño de agente (*Agent Owner*) es un rol del modelo operativo (capítulo 25).
- `assigned_to`: los grupos corporativos que reciben el agente. Son los del capítulo 4: la pertenencia a `grp-atencion` es lo que hace que el agente aparezca en el cliente de Celia.
- `model`: un **alias** del capítulo 5, nunca el nombre de un proveedor. La plataforma comprueba que los grupos del agente tengan ese alias autorizado.
- `skills`: los procedimientos que el agente puede cargar. `ticket-triage` clasifica y registra un reclamo, y depende de `ticket_search` y `ticket_create`; el registro lo resuelve a la versión `1.1.0` para `agente-atencion` `1.2.0`; `refund-policy-guide` consulta la política antes de prometer un reembolso.
- `tools`: las herramientas de negocio que puede pedir a la puerta MCP del capítulo 10. Aquí solo se declaran; quién las puede usar de verdad lo decide la política de la puerta en cada llamada.
- `confirm`: las herramientas que escriben (`ticket_create`) y que, por eso, requieren que la persona confirme antes de ejecutarse.
- `triggers`: qué lo pone en marcha. `user_message` significa que solo responde cuando alguien le escribe; un agente puede tener también un horario o un evento, pero cada disparador automático agrega riesgo y se justifica aparte.
- `limits`: el sobre dentro del que corre, que es el tema de la siguiente sección.

*Diagrama: **El manifiesto declara; los registros dicen si es válido.** A la izquierda, el YAML de `agente-atencion`; a la derecha, cada campo conectado con el registro que lo comprueba: los grupos corporativos, el registro de modelos, el de skills, el de herramientas y el arnés (*harness*, el programa que ejecuta el ciclo del agente y cuenta sus límites). Si un campo apunta a algo que no existe o que el grupo no tiene, el manifiesto se rechaza antes de publicarse.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/11-agentes-de-negocio.html#11-diagrama-2))

Dos reglas de coherencia convierten el manifiesto en algo más que documentación. La primera: cada skill declara qué herramientas necesita, y el manifiesto debe incluirlas todas; un skill de triage sin `ticket_create` fallaría a la mitad de una tarea. La segunda: toda herramienta que escribe debe aparecer en `confirm`. Ambas se verifican en la cadena de publicación, no a ojo.

### Práctica (en la terminal): Validar el manifiesto de un agente contra el esquema y el registro

Vas a escribir el manifiesto de `agente-atencion` y un validador pequeño en Python que lo comprueba contra un registro de juguete (modelos, herramientas, skills y grupos) y calcula su costo máximo por ejecución. No usa red ni claves. Crea una carpeta y un entorno virtual:

```
# Windows
mkdir agentes-practica
cd agentes-practica
python -m venv .venv
.venv\Scripts\activate
pip install pyyaml jsonschema

# macOS y Linux
mkdir agentes-practica
cd agentes-practica
python3 -m venv .venv
source .venv/bin/activate
pip install pyyaml jsonschema
```

1. Guarda el manifiesto de arriba como `agente-atencion.yaml`, en esa carpeta.
2. Guarda este programa como `validar_agente.py`:

```
"""Valida el manifiesto de un agente de negocio contra el esquema y contra un registro de ejemplo."""
import sys
import yaml
from jsonschema import Draft202012Validator

# Un registro de juguete: lo que en la plataforma vive en el plano de control (capitulo 8).
MODELOS = {  # USD por millon de tokens (entrada, salida), precios del curso
    "enterprise-fast": (0.20, 0.80),
    "enterprise-code": (3.00, 15.00),
    "enterprise-reasoning": (5.00, 25.00),
}
HERRAMIENTAS = {  # nombre: "read" o "write"
    "ticket_search": "read", "ticket_create": "write", "crm_customer_read": "read",
    "workorder_read": "read", "billing_invoice_read": "read", "knowledge_search": "read",
    "repository_read": "read", "document_create": "write",
}
SKILLS = {  # nombre: herramientas que necesita para funcionar
    "ticket-triage": ["ticket_search", "ticket_create"],
    "refund-policy-guide": ["knowledge_search"],
    "workorder-summary": ["workorder_read"],
    "invoice-reconciliation": ["billing_invoice_read", "document_create"],
}
GRUPOS = {  # grupo: modelos autorizados
    "grp-atencion": ["enterprise-fast"],
    "grp-tecnicos": ["enterprise-fast"],
    "grp-finanzas": ["enterprise-fast", "enterprise-reasoning"],
}
TOKENS_ENTRADA, TOKENS_SALIDA = 6000, 800  # por paso, cifras ilustrativas

ESQUEMA = {
    "type": "object", "required": ["agent"],
    "properties": {"agent": {
        "type": "object", "additionalProperties": False,
        "required": ["id", "version", "type", "owner", "assigned_to", "model", "skills", "tools", "limits"],
        "properties": {
            "id": {"type": "string", "pattern": "^[a-z][a-z0-9-]{2,40}$"},
            "version": {"type": "string", "pattern": "^\\d+\\.\\d+\\.\\d+$"},
            "type": {"enum": ["business"]},
            "owner": {"type": "string", "minLength": 3},
            "channel": {"type": "string"},
            "assigned_to": {"type": "array", "minItems": 1, "items": {"type": "string"}},
            "model": {"type": "string"},
            "skills": {"type": "array", "items": {"type": "string"}},
            "tools": {"type": "array", "items": {"type": "string"}},
            "confirm": {"type": "array", "items": {"type": "string"}},
            "triggers": {"type": "array", "items": {"type": "string"}},
            "limits": {
                "type": "object", "additionalProperties": False,
                "required": ["max_steps", "max_seconds", "max_tool_calls", "max_cost_usd"],
                "properties": {
                    "max_steps": {"type": "integer", "minimum": 1, "maximum": 50},
                    "max_seconds": {"type": "integer", "minimum": 5, "maximum": 600},
                    "max_tool_calls": {"type": "integer", "minimum": 0, "maximum": 100},
                    "max_cost_usd": {"type": "number", "exclusiveMinimum": 0, "maximum": 5},
                },
            },
        },
    }},
}

manifiesto = yaml.safe_load(open(sys.argv[1], encoding="utf-8"))
errores = [f"esquema: {'/'.join(map(str, e.path)) or '(raiz)'}: {e.message}"
           for e in Draft202012Validator(ESQUEMA).iter_errors(manifiesto)]

if not errores:
    a = manifiesto["agent"]
    if a["model"] not in MODELOS:
        errores.append(f"el modelo {a['model']} no existe en el registro")
    for g in a["assigned_to"]:
        if g not in GRUPOS:
            errores.append(f"el grupo {g} no existe")
        elif a["model"] not in GRUPOS[g]:
            errores.append(f"el grupo {g} no tiene autorizado el modelo {a['model']}")
    for t in a["tools"]:
        if t not in HERRAMIENTAS:
            errores.append(f"la herramienta {t} no esta en el registro")
        elif HERRAMIENTAS[t] == "write" and t not in a.get("confirm", []):
            errores.append(f"{t} escribe y no esta en confirm: el usuario debe confirmarla")
    for s in a["skills"]:
        if s not in SKILLS:
            errores.append(f"el skill {s} no esta en el registro")
            continue
        for t in SKILLS[s]:
            if t not in a["tools"]:
                errores.append(f"el skill {s} necesita {t} y el agente no la tiene")
    paso_entrada, paso_salida = MODELOS[a["model"]] if a["model"] in MODELOS else (0, 0)
    por_paso = (TOKENS_ENTRADA * paso_entrada + TOKENS_SALIDA * paso_salida) / 1_000_000
    tope_pasos = a["limits"]["max_steps"] * por_paso
    tope = min(tope_pasos, a["limits"]["max_cost_usd"])
    print(f"{a['id']} {a['version']}: costo por paso = {por_paso:.5f} USD")
    print(f"  tope por pasos = {tope_pasos:.4f} USD | tope declarado = {a['limits']['max_cost_usd']:.4f} USD")
    print(f"  costo maximo de una ejecucion = {tope:.4f} USD")

if errores:
    print(f"\nRECHAZADO: {len(errores)} problema(s)")
    for e in errores:
        print(" -", e)
    sys.exit(1)
print("\nACEPTADO: el manifiesto cumple el esquema y el registro")
```

3. Córrelo contra el manifiesto:

```
# Windows
python validar_agente.py agente-atencion.yaml

# macOS y Linux
python3 validar_agente.py agente-atencion.yaml
```

4. Rómpelo a propósito, uno por uno, y vuelve a correrlo: cambia `model` a `enterprise-reasoning`; quita `ticket_create` de `tools` y de `confirm`; deja `ticket_create` en `tools` pero vacía `confirm`; sube `max_steps` a 80.

**Qué observar:** el manifiesto válido cuesta como máximo 0,0221 USD por ejecución: 12 pasos de 0,00184 USD cada uno, por debajo del tope declarado de 0,05. Con `enterprise-reasoning` el validador lo rechaza porque `grp-atencion` no tiene ese alias, y calcula que 12 pasos costarían 0,60 USD, así que el tope de 0,05 pasaría a ser el que corta. Si quitas `ticket_create`, el error es del skill `ticket-triage`, que la necesita. Si vacías `confirm`, falla la regla de las herramientas que escriben. Con 80 pasos, el esquema rechaza el valor antes de mirar el registro. Los precios y los 6.000 tokens de entrada por paso son cifras ilustrativas del curso.

> **Laboratorio interactivo: Compositor de agentes: arma un agente con piezas del registro y mira sus permisos efectivos y su costo máximo**
>
> Carga `agente-atencion` y cambia una pieza a la vez: el modelo, un skill, una herramienta, el grupo. Fíjate en tres cosas: los errores que impiden publicar, las herramientas que se tachan porque la política del grupo no las permite, y la barra de costo. Después carga `agente-finanzas`, cámbiale el grupo a `grp-atencion` y mira qué se rompe. ¿Qué límite corta primero en cada caso, el de pasos o el de costo?
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/11-agentes-de-negocio.html#11-lab-1

## Límites: pasos, tiempo, llamadas a herramientas y costo

Un agente decide solo cuántas veces vuelve a llamar al modelo. Esa libertad es lo que lo hace útil y también lo que lo hace peligroso: un error de redacción en un skill, una herramienta que responde mal o una instrucción ambigua pueden dejarlo dando vueltas. Los **límites** (*limits*) son el seguro. Son cuatro y los cuenta el arnés, no el modelo:

- **pasos** (`max_steps`): cuántas veces se llama al modelo en una ejecución;
- **tiempo** (`max_seconds`): cuánto reloj puede pasar desde el primer mensaje;
- **llamadas a herramientas** (`max_tool_calls`): cuántas veces puede tocar un sistema de negocio;
- **costo** (`max_cost_usd`): cuánto puede gastar, calculado con los precios del alias (capítulo 5).

*Diagrama: **Cada ejecución corre dentro de un sobre con cuatro límites.** A la izquierda, el ciclo del agente: el modelo decide qué herramienta pedir, el arnés la llama y el resultado vuelve al contexto. A la derecha, los cuatro contadores de una ejecución en curso. Abajo, qué pasa cuando cualquiera llega a su límite: el arnés detiene la ejecución aunque el modelo quiera seguir, devuelve lo que alcanzó a hacer y deja el motivo en el registro.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/11-agentes-de-negocio.html#11-diagrama-3))

Los cuatro límites no son redundantes: cada uno atrapa un fallo distinto. El de pasos corta los ciclos de razonamiento; el de llamadas corta un bucle que golpea a un sistema externo aunque cada paso sea barato; el de tiempo protege la experiencia de la persona que espera; el de costo es el último seguro cuando los demás están mal calibrados. Con los precios del curso, un paso de `enterprise-fast` (6.000 tokens de entrada y 800 de salida, cifras ilustrativas) cuesta 0,00184 USD, y uno de `enterprise-reasoning`, 0,05 USD: veintisiete veces más. El mismo `max_steps: 12` protege muy distinto según el modelo, y por eso el tope de costo se declara aparte.

Al cortarse, la ejecución no debe terminar en silencio. El arnés le dice a la persona qué alcanzó a hacer y qué límite se alcanzó, y el registro de auditoría guarda la versión del agente. Así el dueño ve que `agente-atencion 1.2.0` llegó al tope de llamadas en una fracción de las ejecuciones (digamos, el 3 %, una cifra ilustrativa) y decide si subirlo o arreglar el skill que lo provoca.

Un límite por ejecución tiene un hueco que conviene conocer. Si la versión `1.3.0` del agente de atención entra en un bucle de reintentos al buscar tickets, cada ejecución puede quedar dentro de sus topes y aun así el consumo de tokens de toda el área se cuadruplica. Los límites contienen el daño de una ejecución; el que detecta la deriva entre miles de ejecuciones es el agente de FinOps y la observabilidad (capítulos 13 y 18), y el que la corrige es una vuelta atrás aprobada (capítulo 15). El arnés que aplica cada tope dentro de la ejecución se explica en [Cómo construir un arnés](https://aaramirez.github.io/arneses/temario.html).

## Asignar por rol: el agente de atención, el de técnicos y el de finanzas de la empresa ficticia

Un agente no se instala persona por persona: se asigna a un **grupo corporativo** (*corporate group*), el mismo mecanismo del capítulo 4 que ya decide qué modelos y skills recibe un empleado. La plataforma de la empresa ficticia arranca con cuatro agentes de negocio:

*Diagrama: **Un grupo corporativo recibe un agente, y el agente trae sus piezas.** Cada fila une un grupo con el agente que recibe, su cliente y su alias de modelo, y con sus herramientas de negocio. Las que llevan asterisco escriben y por eso la persona las confirma. Los técnicos de Germán Toledo reciben `agente-tecnicos`; el equipo de Óscar Lizarazo, `agente-finanzas`; el piloto de Adrián Cuéllar, el agente de código en OpenCode.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/11-agentes-de-negocio.html#11-diagrama-4))

Tres detalles de la figura importan más que el resto:

1. **El modelo sigue al rol.** Atención y técnicos usan `enterprise-fast`: resumir un historial y clasificar un reclamo no necesita razonar mucho, y con 15 y 10 USD de presupuesto mensual por persona (capítulo 5) un modelo caro agotaría la cuota en pocos días. Finanzas usa `enterprise-reasoning` porque conciliar facturas exige comparar y explicar diferencias; su grupo tiene los dos alias, y 30 USD al mes por persona.
2. **Las herramientas siguen al dato.** `agente-finanzas` lee facturación, no tickets; `agente-tecnicos` lee órdenes de trabajo, no facturación. Declarar de menos es seguro; declarar de más es una decisión que alguien tiene que firmar.
3. **El cliente es una decisión aparte.** Los tres primeros viven en LibreChat, el chat empresarial, y el de código en OpenCode (capítulo 7). El agente es el mismo artefacto del registro; el cliente solo lo muestra.

Esta asignación es la que el laboratorio siguiente deja mover: el grupo manda, y todo lo demás sale de él.

> **Laboratorio interactivo: Un rol, tres agentes: cambia el grupo de un empleado y mira qué agentes recibe y cuáles pierde**
>
> Elige a Celia y pásala a otra área con el segundo botón: pierde `agente-atencion` y recibe el del grupo nuevo, con sus modelos. Después marca dos grupos a la vez y mira qué modelos puede pedir. Con Valeria, mira qué da `grp-plataforma-admin` y qué no. ¿Qué pasa con la persona a la que le quitas todos los grupos?
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/11-agentes-de-negocio.html#11-lab-2

### Permisos efectivos

Que `agente-finanzas` declare `crm_customer_read` no significa que Óscar pueda leer el CRM por medio del agente. En cada llamada, la puerta MCP del capítulo 10 comprueba dos cosas: que la herramienta esté en el manifiesto del agente, y que la política permita esa herramienta a la persona que lo usa. Lo que queda disponible es la intersección.

*Diagrama: **Permisos efectivos = lo que declara el agente ∩ lo que permite la política.** A la izquierda, lo que declara `agente-finanzas`; a la derecha, lo que la política permite a Óscar por su grupo. En el centro, lo que de verdad puede hacer. `crm_customer_read` se pierde porque finanzas no ve datos de contacto; a la derecha no sobra ninguna herramienta, porque el agente ya declara todo lo que el grupo permite. Ninguno de los dos permisos alcanza solo.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/11-agentes-de-negocio.html#11-diagrama-5))

Esta intersección es lo que impide dos errores opuestos. Un agente demasiado permisivo no puede dar a nadie más de lo que esa persona ya tenía. Una persona con muchos permisos no los trae a un agente estrecho: con `agente-atencion`, Celia no puede consultar facturas, aunque su cargo lo permitiera en otra herramienta.

## Entornos de ejecución de agentes (LangGraph, PydanticAI) y constructores visuales, como ejemplos

El manifiesto dice *qué* es el agente; un **entorno de ejecución** (*agent runtime*) es el programa que lo hace correr: mantiene el ciclo, guarda el estado y llama a la puerta de modelos y a la de herramientas. Hay tres caminos, y la plataforma no obliga a elegir uno solo:

- **El cliente mismo.** OpenCode permite definir agentes propios con un archivo Markdown y una ficha (descripción, modo, modelo, permisos y un máximo de pasos), y LibreChat trae su propia función de agentes. Para el piloto es lo más barato: el cliente ya existe y el manifiesto se traduce a su formato.
- **Una biblioteca de agentes.** [LangGraph](https://langchain-ai.github.io/langgraph/), de licencia MIT, modela el agente como un grafo con estado que puede pausarse y retomarse; [PydanticAI](https://ai.pydantic.dev/), también MIT, apuesta por agentes con tipos estrictos y salidas validadas. Se justifican cuando el agente corre en un servidor, con disparadores automáticos o con flujos largos.
- **Un constructor visual.** [Langflow](https://github.com/langflow-ai/langflow) (MIT) arma flujos arrastrando bloques. Sirve para prototipar con un área, pero un flujo dibujado a mano que nadie versiona viola el principio de agentes como código: si se usa, su exportación entra al repositorio como cualquier otro manifiesto.

Son ejemplos del mercado, no recomendaciones; sus licencias y funciones cambian, y conviene revisarlas con el criterio del capítulo 3 antes de adoptar. Una sola regla se mantiene en los tres caminos: el entorno de ejecución no es la frontera de seguridad. Los límites, las credenciales y las políticas viven en el arnés y en las puertas, no en la biblioteca que ejecuta el ciclo.

## Interoperabilidad entre agentes (A2A): solo cuando hay necesidad real

El **protocolo A2A** (*Agent2Agent*) es una especificación abierta, con licencia Apache-2.0, para que agentes hechos por equipos o proveedores distintos se descubran y se pasen tareas. Tiene sentido cuando un agente de una empresa tiene que hablar con el de otra, o con uno de un proveedor que la plataforma no controla.

Dentro de la plataforma de la empresa ficticia no hace falta. Los cuatro agentes de negocio no se llaman entre sí: cada uno atiende a su rol, con su manifiesto y su política. Agregar un protocolo entre agentes antes de tener esa necesidad suma una superficie nueva de identidad, de autorización y de costo (cada salto es otra llamada que alguien paga), a cambio de un beneficio que nadie pidió. Es la misma regla del capítulo 3: lo que no se introduce sin necesidad demostrada, no se introduce. Si un día un caso real lo pide, la puerta de agentes entra por una decisión escrita, con su registro de decisión de arquitectura (*architecture decision record*, ADR), como cualquier otra pieza.

La separación de funciones entre el modelo y el MCP sigue siendo la que se vio en el capítulo 10: A2A conversa entre agentes y MCP conecta a un agente con herramientas; una cosa no sustituye a la otra.

## El arnés que gobierna cada ejecución está en Cómo construir un arnés

Este capítulo declaró el agente. Lo que lo gobierna mientras corre (el ciclo con sus topes, el motor de políticas por llamada, los validadores de entradas y salidas, la pausa para pedir confirmación a una persona) es un componente de software que merece su propio curso, [Cómo construir un arnés](https://aaramirez.github.io/arneses/temario.html). La plataforma lo usa sin repetirlo: cada campo de `limits` y de `confirm` del manifiesto es una instrucción para ese arnés.

> **Un caso real.** Un operador FTTH de la región armó su primer agente de atención como una conversación guardada en una herramienta de chat: un texto largo de instrucciones, copiado a mano por cada supervisor. Cuando cambió la política de reembolsos, tres supervisores actualizaron el texto y dos no. Durante semanas, el mismo reclamo se resolvía de dos maneras según quién lo atendiera. Al pasar el agente a un manifiesto versionado con dueño, la política dejó de estar en cada copia: vivía en un skill con versión, y el cambio llegaba a todos a la vez, con registro de quién lo aprobó.

> **En la práctica.** **Celia recibe su agente.** Rubén Aldana publica `agente-atencion 1.2.0` en el registro y lo asigna a `grp-atencion`. Celia no instala nada: en su próxima sincronización, el agente aparece en LibreChat. Ella le pide resumir un reclamo por cobro duplicado; el agente busca el ticket, consulta la política de reembolsos y propone crear un ticket para finanzas. Ese último paso escribe, así que LibreChat le pide a Celia que confirme. Cuando Óscar abre su propio chat, ve `agente-finanzas`, no el de atención. Ninguno de los dos pidió permiso a nadie: el grupo ya lo decía.

## El principio

**Un agente es una composición declarada, versionada y con dueño, no una conversación guardada.**

Quien recibe el agente recibe también sus límites, y cualquier cambio queda en una versión que se puede revisar y deshacer. Por eso el puesto sigue siendo el mismo aunque cambien las personas que lo ocupan.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre un agente de negocio y uno administrativo?**
  Respuesta: El de negocio trabaja para un empleado, con la identidad de esa persona y por la puerta de negocio; no puede tener más poder que ella. El administrativo trabaja para la plataforma, con identidad de servicio propia y por la puerta de administración.
- **¿Por qué el manifiesto declara `model: enterprise-fast` y no el nombre de un proveedor?**
  Respuesta: Porque la plataforma decide qué modelo hay detrás del alias, su cuota y su costo (capítulo 5); cambiar de proveedor no obliga a tocar el manifiesto de ningún agente.
- **Un manifiesto declara `ticket_create` en `tools` pero no en `confirm`. ¿Por qué lo rechaza la validación?**
  Respuesta: Porque `ticket_create` escribe y toda herramienta que escribe debe ir en `confirm`: la persona tiene que confirmarla antes de que se ejecute.
- **¿Qué cuatro límites tiene una ejecución y qué fallo atrapa cada uno?**
  Respuesta: Pasos (ciclos de razonamiento), tiempo (la espera de la persona), llamadas a herramientas (golpes repetidos a un sistema) y costo (el último seguro cuando los demás están mal calibrados).
- **Óscar usa `agente-finanzas`, que declara `crm_customer_read`, pero su grupo no puede leer el CRM. ¿Qué pasa?**
  Respuesta: La puerta lo niega en cada llamada: el permiso efectivo es la intersección entre lo que declara el agente y lo que la política permite a la persona.
- **¿Por qué no hace falta A2A entre los cuatro agentes de negocio de la empresa ficticia?**
  Respuesta: Porque ninguno necesita pedirle tareas a otro: cada uno atiende a su rol. Agregarlo suma superficie de identidad, autorización y costo sin una necesidad demostrada.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el versionado semántico (*semantic versioning*) y qué cambio justifica subir el número mayor, el menor o el parche de un agente?
   Pista: busca «semver.org».
2. ¿Qué es un esquema JSON (*JSON Schema*) y cómo valida un archivo YAML?
   Pista: busca «JSON Schema validation YAML».
3. ¿Qué guarda un punto de control (*checkpoint*) de LangGraph y cómo se retoma un agente desde él?
   Pista: busca «LangGraph persistence checkpoints».
4. ¿Qué es un *token* en un modelo de lenguaje y por qué el costo se mide por millón de ellos?
   Pista: busca «tokenization LLM pricing per million tokens».
5. ¿Cómo se aplica el mínimo privilegio a un agente: cómo se parte un permiso amplio en permisos por tarea y cómo se detectan los que sobran?
   Pista: busca «least privilege AI agents tool permissions».

## Para saber más

### Para saber más

- [OpenCode: agents](https://opencode.ai/docs/agents/) · documentación de los agentes del cliente, en inglés
- [LangGraph](https://langchain-ai.github.io/langgraph/) · documentación del entorno de agentes, en inglés
- [PydanticAI](https://ai.pydantic.dev/) · documentación, en inglés
- [Agent2Agent (A2A) Protocol](https://a2a-protocol.org/latest/) · la especificación abierta, en inglés
- [Cómo construir un arnés](https://aaramirez.github.io/arneses/temario.html) · el curso que explica el arnés de cada ejecución
