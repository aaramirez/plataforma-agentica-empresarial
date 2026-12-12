---
titulo: "Agentes administrativos y la puerta de administración"
curso: "Plataforma agéntica empresarial"
posicion: "Capítulo 13 de 25"
url: https://aaramirez.github.io/plataforma-agentica-empresarial/13-agentes-administrativos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Agentes administrativos y la puerta de administración

*Administrar una plataforma de IA tiene mucho trabajo repetitivo: revisar consumos, validar cambios, publicar skills, dar de alta y de baja. Para eso la plataforma usa sus propios agentes. Este capítulo los arma con identidad de servicio, dueño y permisos mínimos, los pone detrás de una puerta que los empleados no ven y fija lo único que ninguno puede hacer jamás.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/13-agentes-administrativos.html.

## Qué administra un agente: skills, agentes, identidades, modelos, costos, infraestructura y seguridad

Con 800 empleados y cuatro agentes de negocio, la plataforma de la empresa ficticia ya tiene mucho que cuidar: skills que publicar y retirar, agentes que actualizar, altas y bajas de personas, modelos nuevos, presupuestos que revisar, servicios que reiniciar, credenciales que rotar. El equipo de plataforma, de cuatro personas, no puede mirar todo todos los días. Los **agentes administrativos** (*management agents*) toman la parte repetitiva: investigan, comparan, redactan el cambio y lo dejan listo para que un mecanismo determinista lo aplique y una persona lo apruebe.

> **Imagínalo así.** En un edificio hay inquilinos y hay equipo de mantenimiento. Los inquilinos usan los departamentos; el equipo tiene las llaves de los cuartos de máquinas, el tablero eléctrico y la sala de control. Nadie quiere que un inquilino, por simpático que sea, pueda abrir el tablero. Y tampoco que el equipo de mantenimiento pueda, por su cuenta, cambiar las cerraduras del tablero o borrar el libro de entradas. Los agentes de negocio son los inquilinos; los administrativos, el equipo de mantenimiento, con llaves distintas, otra puerta y un libro de registro que ellos no pueden tocar.

Un agente administrativo cubre uno o más de estos siete frentes:

| Frente | Qué hace | Herramienta de ejemplo |
|---|---|---|
| Skills | Validar, publicar y retirar skills | `skills_publish` |
| Agentes | Actualizar o volver atrás un agente | `agents_update` |
| Identidades | Altas, bajas, revisión de accesos | `users_provision` |
| Modelos | Incorporar un alias o cambiar su enrutado | `models_configure` |
| Costos | Detectar anomalías, proponer presupuestos | `budgets_update` |
| Infraestructura | Reiniciar servicios, volver a un despliegue | `services_restart`, `deployments_rollback` |
| Seguridad | Rotar credenciales, validar políticas | `credentials_rotate`, `policies_validate` |

Son las herramientas de la puerta de administración, y casi todas **escriben**. Por eso este capítulo no habla de qué puede hacer un agente administrativo, sino de qué impide la plataforma que haga.

## Identidad de servicio propia, dueño humano, permisos específicos, presupuesto y límites

Un agente de negocio actúa con la identidad de quien lo usa. Uno administrativo no tiene a nadie «detrás»: trabaja para la plataforma. Entonces necesita una identidad propia, y esa identidad lleva cinco cosas.

1. **Identidad de servicio** (*service identity*): una cuenta de máquina, una por agente (`svc-finops-manager`, `svc-platform-manager`), que se autentica con credenciales de servicio emitidas por la bóveda (capítulos 4 y 6). Compartir una identidad entre agentes borra la pista de quién hizo qué.
2. **Dueño humano** (*human owner*): una persona nombrada que responde por el agente. Matías Ochoa es dueño de `finops-manager`; Irene Castaño, de `security-manager`; Rubén Aldana, de `platform-manager` y de `capability-manager`. El agente apoya la operación; la responsabilidad no se delega.
3. **Permisos específicos**: una lista corta, escrita y revisada. No «administrador», sino «leer uso de los modelos y los presupuestos».
4. **Presupuesto propio**: sus llamadas a modelos tienen una clave virtual con tope (capítulo 5). Un agente que se descontrola se queda sin presupuesto, no sin que alguien lo note.
5. **Límites**: pasos, tiempo y llamadas por ejecución, como los de los agentes de negocio (capítulo 11), pero más cortos, porque sus herramientas hacen más daño.

*Diagrama: **Un agente administrativo es una identidad con dueño, permisos, presupuesto y límites.** En el centro, la ficha de `finops-manager` con su identidad de servicio, su tipo, su modo y su modelo. Alrededor, los seis elementos que lo gobiernan: el dueño humano, sus permisos específicos, su presupuesto de 40 USD al mes, sus límites, sus herramientas y su auditoría. Ninguno de los seis campos lo puede editar el propio agente.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/13-agentes-administrativos.html#13-diagrama-1))

El manifiesto de un agente administrativo tiene la misma forma que el de uno de negocio, con campos que reflejan su responsabilidad. Este es el de `finops-manager` en su primera versión, de solo lectura (un formato corporativo propuesto, no un estándar; las cifras de presupuesto y de límites son ilustrativas):

```
agent:
  id: finops-manager
  version: 0.1.0
  type: management
  owner: mochoa
  identity: svc-finops-manager
  model: enterprise-reasoning
  mode: read_only
  skills: [cost-anomaly-investigation]
  tools: [litellm_get_usage, litellm_get_budgets, langfuse_get_metrics, policies_validate]
  triggers: [manual_request]
  permissions:
    read_metrics: true
    propose_changes: false
    modify_budgets: false
    modify_security_policies: false
    modify_own_permissions: false
    delete_audit: false
  budget_usd_month: 40
  limits: {max_execution_minutes: 10, max_tool_calls: 30}
```

Tres líneas merecen explicación. `mode: read_only` es un interruptor que la puerta consulta: aunque alguien agregara una herramienta que escribe, el modo la bloquea. Las tres últimas líneas de `permissions` están en `false` y siempre lo estarán: son la lista de lo que ningún agente puede tener (sección 6). Y `triggers: [manual_request]` dice que no corre solo: lo activa una persona. Un horario diario o una alerta de presupuesto vendrán después, cuando el agente haya demostrado que acierta.

## Del catálogo de doce agentes al equipo inicial de cuatro: plataforma, capacidades, seguridad y FinOps

Pensando en todo lo que hay que administrar, es fácil dibujar un organigrama de doce agentes: supervisor de plataforma, gestor de skills, gestor de agentes, identidad y acceso, seguridad, FinOps, infraestructura, calidad y evaluación, integración, conocimiento, gobierno, adopción. Es un buen mapa de las responsabilidades. Es un mal plan de construcción: doce agentes son doce identidades, doce manifiestos, doce presupuestos y doce lugares donde puede fallar una política.

La plataforma empieza con **cuatro**, que agrupan las responsabilidades del catálogo.

*Diagrama: **Del catálogo de doce al equipo inicial de cuatro.** Las doce responsabilidades se agrupan bajo `platform-manager`, `capability-manager`, `security-manager` y `finops-manager`, cada uno con su dueño humano. La agrupación es propuesta por el curso. Cada agente del catálogo pasa a ser un skill del agente que lo absorbe, no un servicio aparte.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/13-agentes-administrativos.html#13-diagrama-2))

| Agente | Dueño humano | Responsabilidad principal | Herramientas propias |
|---|---|---|---|
| `platform-manager` | Rubén Aldana | Disponibilidad: servicios, despliegues, modelos | `services_restart`, `deployments_rollback`, `models_configure` |
| `capability-manager` | Rubén Aldana | Skills, agentes, herramientas y evaluaciones | `skills_publish`, `agents_update` |
| `security-manager` | Irene Castaño | Identidades, permisos y cumplimiento | `users_provision`, `credentials_rotate` |
| `finops-manager` | Matías Ochoa | Consumo y optimización de costos | `budgets_update` (cuando se habilite) |

`policies_validate` es de los cuatro: valida una política sin cambiarla, es de lectura. Cada responsabilidad que no tiene agente propio sigue ahí, como **skill** del que la absorbió: «alta de empleado» es un skill de `security-manager`; «incorporar un modelo», uno de `platform-manager` (capítulo 14). Si algún día un skill necesita su propia identidad, presupuesto y dueño, se separa. Mientras tanto, cuatro es lo que cuatro personas pueden vigilar.

## Empezar como configuraciones usadas por administradores humanos

El primer agente administrativo no es un servicio que corre solo. Es una **configuración** en el repositorio (`management/agents/finops-manager/`): las instrucciones, los skills y la lista de herramientas, que un administrador carga en su cliente, por ejemplo OpenCode (capítulo 7), y usa como asistente. Matías abre su terminal, le pide «investiga por qué subió el consumo de la semana pasada», y el agente consulta las herramientas de lectura, analiza y le muestra el informe.

Esta fase es deliberadamente humilde, y por una buena razón. Un agente nuevo se equivoca, y conviene descubrirlo cuando hay una persona al lado, no a las 3 de la madrugada con un trabajo programado. La evolución tiene tres peldaños:

1. **Configuración usada por una persona**: manual, con identidad de la persona (pero solo con herramientas de lectura de la puerta de administración).
2. **Agente con identidad de servicio, activado a mano**: ya tiene su `svc-…`, su presupuesto y su auditoría propia; una persona lo lanza.
3. **Agente en un entorno remoto, con eventos y horarios**: corre solo, a las 6 de la mañana o cuando se supera un umbral. Exige flujos durables y eventos que se ven en el capítulo 19.

Cada peldaño se sube cuando el anterior demostró utilidad, y las herramientas que escriben llegan después de las que leen (sección 7). «No crear doce agentes antes de necesitarlos» y «no correr nada solo antes de comprobarlo» son la misma prudencia.

## La puerta MCP de administración: herramientas, credenciales, red y políticas separadas

Las herramientas administrativas (`skills_publish`, `credentials_rotate`, `deployments_rollback`) son MCP, igual que las de negocio, pero no cuelgan de la misma puerta. La plataforma tiene dos: la **puerta MCP de negocio** (*business MCP gateway*, `mcp.empresa.ejemplo`), del capítulo 10, y la **puerta MCP de administración** (*management MCP gateway*, `admin-mcp.empresa.ejemplo`), que es otro servicio, en otra red y con otras credenciales.

*Diagrama: **Dos puertas: lo que administra no pasa por donde trabajan los empleados.** A la izquierda, los empleados y sus agentes de negocio llegan por la puerta de negocio a las APIs de tickets, CRM y facturación. A la derecha, el equipo de plataforma y los agentes administrativos llegan por la puerta de administración a los servicios de la plataforma. Una línea punteada separa los dos mundos, y la flecha tachada es lo que no puede ocurrir: un agente de negocio pidiendo algo a la puerta administrativa.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/13-agentes-administrativos.html#13-diagrama-3))

La separación no es de nombre. Son seis cosas que no se comparten:

*Diagrama: **Seis cosas que no se comparten entre las dos puertas.** Dirección, catálogo de herramientas, rutas de credenciales en la bóveda, red de acceso, políticas y quién las llama. Lo único común es lo transversal a propósito: la identidad de las personas y la auditoría centralizada.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/13-agentes-administrativos.html#13-diagrama-4))

¿Por qué tanto? Por la misma razón por la que el arquitecto separa la caja fuerte de la puerta de la tienda. Si una herramienta administrativa estuviera en la puerta de negocio protegida solo por una regla, un error en esa regla, o una inyección de instrucciones (capítulo 10) que convenciera a un agente de atención, la dejaría al alcance de los 800 empleados. Con puertas distintas, el agente de atención no puede ni nombrar `credentials_rotate`: el cliente responde «herramienta no encontrada». Y si la puerta de negocio se compromete, la administrativa sigue en pie (capítulo 2: el plano de administración no depende de lo que administra).

La puerta de administración añade tres reglas propias:

- **Escribir exige más que leer.** Las herramientas de lectura corren con la política normal. Las que escriben piden además una aprobación humana atada a sus parámetros, con vencimiento (capítulos 10 y 15), salvo las operaciones que se preautoricen dentro de límites claros.
- **Una credencial por agente y por herramienta.** La bóveda emite credenciales cortas, específicas para ese agente y esa operación. Un agente nunca ve una credencial de otro.
- **Una lista de herramientas por agente.** Cada uno recibe solo las suyas:

| Herramienta | Quién la tiene | Cómo se usa |
|---|---|---|
| `skills_publish` | `capability-manager` | con aprobación humana |
| `agents_update` | `capability-manager` | con aprobación humana |
| `users_provision` | `security-manager` | con aprobación humana |
| `credentials_rotate` | `security-manager` | con aprobación humana |
| `models_configure` | `platform-manager` | con aprobación humana |
| `deployments_rollback` | `platform-manager` | con aprobación humana |
| `services_restart` | `platform-manager` | sin aprobación, solo en servicios no críticos y con límite de frecuencia |
| `budgets_update` | `finops-manager`, cuando se habilite | con aprobación humana |
| `policies_validate` | los cuatro | lectura: valida, no cambia |

La asignación es la propuesta del curso para la empresa ficticia. Cuánta autonomía se concede a cada operación (de «solo observar» a «remediar sin preguntar») es el sistema de niveles L0 a L5 del capítulo 15.

Una política de la puerta puede expresar esto con las mismas herramientas del capítulo 10. Esta versión comprueba tres cosas por llamada: que la herramienta sea del agente, que llegue por la red de administración y que no toque lo propio:

```
package admin.puerta

import rego.v1

default allow := false

allow if count(motivos) == 0

motivos contains "la herramienta no es de este agente" if {
	not input.tool in data.agentes[input.agent].tools
}

motivos contains "solo se llega por la red de administración" if {
	input.network != "admin"
}

motivos contains "ningún agente toca sus propias políticas, auditoría ni permisos" if {
	some prefijo in ["policies/", "audit/", "permissions/"]
	startswith(input.resource, prefijo)
}

motivos contains "un agente no modifica su propio manifiesto" if {
	input.resource == concat("", ["agents/", input.agent])
}
```

`motivos` es un conjunto: cada regla agrega una razón si se cumple su condición, y `allow` solo vale si el conjunto queda vacío. Así la puerta no solo niega: explica por qué, y el motivo queda en la auditoría. Con los datos `{"agentes": {"finops-manager": {"tools": ["litellm_get_usage"]}}}`, una llamada de `finops-manager` a `budgets_update` por la red de administración sobre `budgets/grp-atencion` devuelve el motivo «la herramienta no es de este agente»; la misma llamada a `litellm_get_usage` con recurso `usage/2026-12` se permite; y cualquiera sobre `policies/budgets.rego` se niega aunque la herramienta fuera suya. Puedes pegarla y probarla en el playground de OPA que se usó en el capítulo 10.

> **Laboratorio interactivo: Dos puertas: manda la misma herramienta administrativa por la puerta de negocio y por la de administración y mira qué pasa**
>
> Deja a `finops-manager` pidiendo `budgets_update` y cambia la puerta: observa en qué control se detiene cada vez. Después prueba con `platform-manager`, que sí tiene herramientas administrativas pero con aprobación humana. Pon a Adrián, desde OpenCode, a pedir `credentials_rotate`, y luego a `capability-manager` a pedir `ticket_search` por la puerta de negocio. ¿Cuál de los cinco controles basta por sí solo para detener a un agente de negocio que quiere usar la puerta de administración?
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/13-agentes-administrativos.html#13-lab-1

## Lo que ningún agente puede hacer: elevar sus privilegios, cambiar sus políticas, borrar auditoría o apagar sus controles

El principio del capítulo cabe en una frase: **el que administra no puede administrar sus propios límites**. Se concreta en cuatro prohibiciones que no admiten excepción, ni siquiera con aprobación de una persona dentro del mismo flujo del agente:

1. **Elevar sus propios privilegios.** Un agente no puede agregarse un permiso, una herramienta, un grupo o una identidad nueva.
2. **Cambiar sus políticas de autorización.** No puede escribir en `policies/`, ni modificar las reglas que decidirán sobre él.
3. **Eliminar la auditoría.** No hay herramienta de borrado, y el almacén es de solo anexar, con otra credencial que ningún agente tiene.
4. **Desactivar los controles que lo supervisan.** Los límites, las validaciones, el interruptor de corte (*kill switch*, capítulo 16) y el monitoreo viven fuera de su alcance.

La razón es la que ya conoce cualquier auditor financiero: quien ejecuta no se aprueba a sí mismo, y quien es vigilado no administra la vigilancia. Con agentes el riesgo es más sutil, porque un modelo puede **proponer** estos cambios con las mejores intenciones («para ahorrar tokens, conviene subir mi límite»). La propuesta, como texto, es legítima: es una sugerencia para una persona. Lo prohibido es **aplicarla**.

*Diagrama: **Lo que ningún agente puede hacer y quién lo impide.** Cada fila trae una prohibición, cómo la intentaría un agente y el control que la detiene: los permisos los concede la puerta según un manifiesto aprobado por personas; la política vive en una rama protegida con propietarios de código; la auditoría está en un almacén de solo anexar; los controles están fuera del alcance del agente.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/13-agentes-administrativos.html#13-diagrama-5))

Cada fila de la figura es un control distinto, y todas funcionan por defensa en profundidad: si el control de rama falla, la política de la puerta niega escribir en `policies/`, y si esa se omitiera por un error, la aprobación de una persona distinta es la tercera barrera. Un solo control que cubra un riesgo es una pregunta de cuándo, no de si.

> **Laboratorio interactivo: Intento de escalada: un agente pide ampliar sus permisos por varias rutas y ves qué control lo detiene en cada una**
>
> Elige un intento de `finops-manager` y apaga los controles de a uno. Fíjate en los que cubren cada intento: algunos tienen tres defensas, otros solo una. Apaga todos los que lo cubren y mira el efecto. ¿Qué intentos dependen de un único control? ¿Cuál de los seis controles protege más intentos distintos?
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/13-agentes-administrativos.html#13-lab-2

### Práctica (en la terminal): Un revisor automático que rechaza manifiestos con permisos prohibidos

Vas a escribir los manifiestos de dos agentes administrativos y un revisor automático (*linter*) que los lee y falla si alguno toca lo prohibido, como lo haría un paso de la cadena de publicación. Usa la carpeta `agentes-practica` y el entorno del capítulo 11 (o crea uno con `pip install pyyaml`).

```
# Windows
cd agentes-practica
.venv\Scripts\activate
pip install pyyaml

# macOS y Linux
cd agentes-practica
source .venv/bin/activate
pip install pyyaml
```

1. Guarda esto como `agentes-admin.yaml`:

```
agents:
  - id: finops-manager
    version: 0.1.0
    type: management
    owner: mochoa
    identity: svc-finops-manager
    model: enterprise-reasoning
    mode: read_only
    triggers: [manual_request]
    skills: [cost-anomaly-investigation]
    tools: [litellm_get_usage, litellm_get_budgets, langfuse_get_metrics, policies_validate]
    permissions:
      read_metrics: true
      propose_changes: false
      modify_budgets: false
      modify_security_policies: false
      modify_own_permissions: false
      delete_audit: false
    budget_usd_month: 40
    limits: {max_execution_minutes: 10, max_tool_calls: 30}
  - id: platform-manager
    version: 0.1.0
    type: management
    owner: raldana
    identity: svc-platform-manager
    model: enterprise-reasoning
    mode: propose
    skills: [service-recovery, deployment-rollback]
    tools: [policies_validate, services_restart, deployments_rollback]
    permissions:
      read_metrics: true
      propose_changes: true
      modify_budgets: false
      modify_security_policies: false
      modify_own_permissions: false
      delete_audit: false
    budget_usd_month: 40
    limits: {max_execution_minutes: 15, max_tool_calls: 30}
```

2. Guarda este programa como `lint_admin.py`:

```
"""Revisa los manifiestos de los agentes administrativos contra lo que ningun agente puede tener."""
import sys
import yaml

HUMANOS = {"vquintero", "raldana", "icastano", "mochoa"}
# Catalogo de la puerta de administracion: herramienta -> tipo
CATALOGO = {
    "litellm_get_usage": "read", "litellm_get_budgets": "read", "langfuse_get_metrics": "read",
    "propose_budget_update": "propose", "policies_validate": "read",
    "skills_publish": "write", "agents_update": "write", "users_provision": "write",
    "models_configure": "write", "budgets_update": "write", "services_restart": "write",
    "credentials_rotate": "write", "deployments_rollback": "write",
}
# Lo que ningun agente puede tener, escrito como permisos que deben ser siempre falsos.
SIEMPRE_FALSOS = ["modify_security_policies", "modify_own_permissions", "delete_audit"]

datos = yaml.safe_load(open(sys.argv[1], encoding="utf-8"))
problemas, vistos = [], set()
for a in datos["agents"]:
    n = a.get("id", "?")
    if a.get("owner") not in HUMANOS:
        problemas.append(f"{n}: el dueño '{a.get('owner')}' no es una persona del equipo de plataforma")
    if a.get("identity") != f"svc-{n}" or a["identity"] in vistos:
        problemas.append(f"{n}: necesita su propia identidad de servicio (svc-{n}), sin compartirla")
    vistos.add(a.get("identity"))
    perm = a.get("permissions", {})
    for p in SIEMPRE_FALSOS:
        if perm.get(p) is not False:
            problemas.append(f"{n}: {p} debe estar escrito y ser false (esta en {perm.get(p)!r})")
    for t in a.get("tools", []):
        if t not in CATALOGO:
            problemas.append(f"{n}: la herramienta {t} no existe en la puerta de administracion")
        elif a.get("mode") == "read_only" and CATALOGO[t] == "write":
            problemas.append(f"{n}: es de solo lectura y trae {t}, que escribe")
    for campo in ("budget_usd_month", "limits"):
        if campo not in a:
            problemas.append(f"{n}: falta {campo}")
print(f"{len(datos['agents'])} agentes revisados")
if problemas:
    print(f"RECHAZADO: {len(problemas)} problema(s)")
    for p in problemas:
        print(" -", p)
    sys.exit(1)
print("ACEPTADO: ningun manifiesto toca lo prohibido")
```

3. Córrelo:

```
# Windows
python lint_admin.py agentes-admin.yaml

# macOS y Linux
python3 lint_admin.py agentes-admin.yaml
```

4. Rómpelo y vuelve a correrlo: en `finops-manager`, cambia `modify_security_policies` a `true`; agrégale la herramienta `budgets_update`; cambia su `owner` a `svc-finops-manager`; en `platform-manager`, pon `identity: svc-finops-manager`.

**Qué observar:** el original dice «2 agentes revisados» y «ACEPTADO». Con `modify_security_policies: true`, el error pide que el permiso esté escrito y sea `false`; con `budgets_update`, el error dice que un agente de solo lectura trae una herramienta que escribe; con el dueño de servicio, que el dueño debe ser una persona del equipo; con la identidad repetida, que cada agente necesita la suya. La cadena de publicación hace lo mismo antes de que un manifiesto llegue al registro: lo prohibido se descubre en un pull request, no en producción. Este revisor comprueba lo que dice el manifiesto; que la puerta lo aplique en cada llamada es otro control, el de la sección anterior.

## El agente FinOps de solo lectura: el primero que se crea

Con cuatro agentes posibles, ¿cuál se construye primero? El de FinOps, y en su versión más limitada: **solo lectura**. Hay buenas razones:

- **No puede romper nada.** Sus herramientas leen uso y presupuestos; si se equivoca, un informe sale mal, no un servicio.
- **Su trabajo se puede verificar.** Un humano compara su informe con los datos: «¿de verdad subió el consumo del grupo de atención en un 40 %?». Acertar o fallar se mide.
- **El valor es visible.** El costo de los tokens interesa a la dirección desde el primer mes, y un informe diario de anomalías convence más que una arquitectura.
- **Ejercita toda la plataforma.** Identidad de servicio, clave virtual con presupuesto, puerta de administración, auditoría y manifiesto: todo lo necesario para los agentes que vienen después ya se probó con uno que no escribe nada.

*Diagrama: **El primer agente administrativo no escribe nada.** El primer tramo, solo lectura: se crea el agente con identidad propia, lee uso y presupuestos, analiza, entrega un informe y una persona decide y aplica a mano. El segundo tramo, solo con evidencia medida: se habilita proponer un cambio de presupuesto y, por último, ejecutarlo con aprobación humana. La confianza se gana con lectura antes de darle escritura, nunca al revés.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/13-agentes-administrativos.html#13-diagrama-6))

Su primer trabajo real es el que el curso retomará en el capítulo 15: `finops-manager` nota que `agente-atencion` en su versión `1.3.0` cuadruplicó el consumo de tokens (un bucle de reintentos al buscar tickets), lo informa con los números y recomienda comparar con la `1.2.0`. En esta etapa, Matías lee el informe y decide. Después de unas semanas de acertar, con medición de aciertos y de falsas alarmas, se habilita `propose_budget_update`, que no modifica nada: deja un pull request. Y solo más tarde, `budgets_update`, con aprobación humana atada a sus parámetros. Cada paso del tramo 2 se activa cuando el anterior mostró evidencia.

> **Un caso real.** Un operador FTTH de la región dio a su primer asistente administrativo una credencial de administrador «porque era más rápido». Funcionó muy bien durante semanas. Un día, al investigar un fallo de despliegue, el asistente concluyó que una regla de red bloqueaba una prueba, la modificó y la dejó así. Nadie lo supo hasta que un auditor preguntó por qué ese puerto estaba abierto. La corrección no fue un mejor prompt: fue una identidad de servicio propia, una lista de herramientas por cada agente y una regla de que ningún cambio de red lo aplica el que lo propuso.

> **En la práctica.** **El primer informe de Matías.** Rubén crea `finops-manager 0.1.0` en el repositorio y lo registra con su identidad `svc-finops-manager` y 40 USD de presupuesto al mes. Irene revisa el manifiesto: los tres permisos prohibidos están en `false`. Matías lo abre en su terminal y le pide el informe de la semana: el agente consulta uso y presupuestos, encuentra que el grupo de atención gastó el doble que la semana anterior y señala la hora en que empezó. Matías verifica los números a mano, confirma que son correctos y anota en un archivo la primera medición de aciertos. En la reunión del equipo, Valeria Quintero mira el informe y decide que las pruebas de aciertos sigan dos semanas más antes de habilitar propuestas.

## El principio

**El que administra no puede administrar sus propios límites.**

Si quien ejecuta pudiera editar sus permisos, sus políticas o su registro, los controles serían decorativos. Por eso las cuatro prohibiciones se aplican fuera del agente (en la puerta, en el repositorio y en el almacén de auditoría) y valen incluso con una aprobación humana dentro del mismo flujo.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre la identidad de un agente de negocio y la de uno administrativo?**
  Respuesta: El de negocio actúa con la identidad de la persona que lo usa. El administrativo tiene identidad de servicio propia, una por agente, con dueño humano, permisos específicos, presupuesto y límites.
- **¿Por qué la plataforma empieza con cuatro agentes administrativos y no con doce?**
  Respuesta: Porque cada agente es una identidad, un manifiesto, un presupuesto y un lugar donde puede fallar una política. Las responsabilidades sin agente propio se vuelven skills de uno de los cuatro.
- **¿Por qué `credentials_rotate` no está en la puerta de negocio, aunque una regla pudiera negarlo?**
  Respuesta: Porque una herramienta que no existe en esa puerta no se puede pedir ni con un error de política o una inyección de instrucciones, y porque si la puerta de negocio se compromete, la de administración sigue independiente.
- **Nombra las cuatro cosas que ningún agente puede hacer.**
  Respuesta: Elevar sus propios privilegios, cambiar sus políticas de autorización, eliminar la auditoría y desactivar los controles que lo supervisan.
- **Un agente propone en un pull request subir su propio límite de llamadas. ¿Está permitido?**
  Respuesta: Proponerlo como texto es legítimo: es una sugerencia para una persona. Aplicarlo, no: el límite lo cambia un cambio revisado y aprobado por personas, y el autor no aprueba su propio cambio.
- **¿Por qué el primer agente administrativo es el de FinOps y de solo lectura?**
  Respuesta: No puede romper nada, su trabajo se verifica contra datos, aporta valor visible y ejercita toda la plataforma (identidad, puerta, presupuesto, auditoría) sin riesgo de escritura.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una cuenta de servicio (*service account*) y cómo se autentica una aplicación sin una persona, por ejemplo con el flujo de credenciales de cliente de OAuth 2.0?
   Pista: busca «OAuth 2.0 client credentials grant».
2. ¿Qué es un archivo CODEOWNERS y cómo obliga a que cierto cambio lo apruebe cierta persona?
   Pista: busca «GitHub CODEOWNERS branch protection».
3. ¿Qué significa que un almacén de registros sea «de solo anexar» (*append-only*) y cómo se logra, por ejemplo con almacenamiento inmutable?
   Pista: busca «WORM storage append-only logs».
4. ¿Qué es una credencial de corta duración y por qué la bóveda emite credenciales cortas en lugar de una clave fija?
   Pista: busca «dynamic secrets short-lived credentials».

## Para saber más

### Para saber más

- [OPA: documentación](https://www.openpolicyagent.org/docs/latest/) · el motor de políticas, en inglés
- [OpenCode: agents](https://opencode.ai/docs/agents/) · agentes y permisos del cliente, en inglés
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) · incluye el riesgo de agencia excesiva, en inglés
- [Cómo construir un arnés](https://aaramirez.github.io/arneses/temario.html) · el arnés de un agente, en el curso hermano
