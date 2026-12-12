---
titulo: "Operaciones como skills: los runbooks que ejecuta un agente"
curso: "Plataforma agéntica empresarial"
posicion: "Capítulo 14 de 25"
url: https://aaramirez.github.io/plataforma-agentica-empresarial/14-operaciones-como-skills.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Operaciones como skills: los runbooks que ejecuta un agente

*Una operación que solo existe en la cabeza de alguien, o en una página de wiki que cada quien interpreta a su manera, no la puede ejecutar un agente con seguridad. Escrita como skill, con precondiciones, herramientas permitidas, verificación, errores, escalamiento y vuelta atrás, se vuelve un procedimiento que se prueba, se versiona y se ejecuta igual cada vez.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/14-operaciones-como-skills.html.

## Del runbook en una wiki al skill operativo

Un **runbook** (*runbook*, manual operativo) es la receta escrita de una operación repetible: dar de alta a un empleado, rotar una clave, reiniciar un servicio. Casi toda empresa los tiene, y casi todos viven en una wiki, como prosa. Funcionan mientras los lea una persona que ya sabe de qué se trata: quien lee «borra la clave vieja» entiende, sin que nadie se lo diga, que antes debe asegurarse de que la nueva ya funciona.

> **Imagínalo así.** Piensa en la diferencia entre una receta de la abuela y la lista de comprobación de un piloto antes del despegue. La receta dice «agrega sal al gusto» y confía en el cocinero. La lista de comprobación dice qué se verifica, en qué orden, qué hacer si una luz no se enciende y a quién llamar. A un agente de IA hay que darle la lista, no la receta: no tiene el «gusto» que da la experiencia, y es capaz de ejecutar con total aplomo un paso mal entendido.

El capítulo 13 presentó a los **agentes administrativos** (*management agents*) y a la puerta por la que administran. Este capítulo responde la pregunta siguiente: ¿qué hacen exactamente cuando administran? La respuesta de la plataforma es el principio de **operaciones como skills** (*operations as skills*): cada procedimiento de operación se escribe como un skill, con la misma disciplina que un skill de negocio (capítulo 9): vive en Git, tiene versión y dueño, pasa por evaluación y se publica por la misma cadena. Lo que cambia es el contenido. Un skill de negocio enseña a hacer bien una tarea; un **skill operativo** (*operational skill*) enseña a cambiar la plataforma sin romperla.

*Diagrama: **Del runbook en la wiki al skill operativo.** A la izquierda, un runbook típico: cinco pasos en texto libre, sin condiciones de partida, sin forma de saber si salió bien y con un último paso que no se puede deshacer. A la derecha, el mismo procedimiento reescrito: cada parte responde por escrito una pregunta que antes quedaba en la cabeza de quien lo ejecutaba, y el paso irreversible lleva aprobación explícita.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/14-operaciones-como-skills.html#14-diagrama-1))

Escribirlo así tiene tres ventajas que no dependen de los agentes. Primero, **obliga a decidir**: al llenar «criterio de éxito» alguien descubre que nadie había acordado cuál era. Segundo, **se puede probar**: un skill operativo se ejecuta en un entorno de pruebas (capítulo 19) y se evalúa (capítulo 20) antes de que toque producción. Tercero, **sirve a las personas**: el mismo archivo es el manual de un administrador humano a las tres de la mañana y la instrucción de un agente.

Una advertencia sobre el formato. El formato de ficha que se usa en este capítulo (`owner_agent`, `max_autonomy`, `tools_allowed`, `rollback`) es un **formato corporativo propuesto**, no un estándar. El formato abierto de skills (*Agent Skills*) define un archivo `SKILL.md` con nombre y descripción, y un cuerpo de instrucciones; los campos operativos de abajo son una extensión que esta plataforma agrega y que valida su propia cadena de publicación.

## La anatomía de un skill operativo

Un skill operativo tiene nueve partes. Ninguna es opcional, porque cada una cierra una forma concreta de fallar.

*Diagrama: **Las nueve partes de un skill operativo.** A la izquierda, el archivo, de arriba abajo; a la derecha, la pregunta que responde cada parte. Los colores agrupan lo que responde por el skill (azul), lo que se comprueba y ejecuta (verde), lo que se limita (violeta) y lo que se decide con personas (naranja).* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/14-operaciones-como-skills.html#14-diagrama-2))

1. **Ficha**: nombre, versión, agente dueño y **nivel máximo de autonomía** (el capítulo 15 explica los niveles). Dice quién responde y hasta dónde llega el skill.
2. **Precondiciones** (*preconditions*): condiciones que se **comprueban** antes de empezar, no que se suponen. «No hay un incidente abierto», «la clave actual está activa», «hay una aprobación vigente».
3. **Entradas** (*inputs*): los datos que recibe, cada uno con una regla de validación. Un nombre de secreto escrito con un error de dedo no puede apuntar a la credencial equivocada.
4. **Herramientas permitidas** (*allowed tools*): la lista cerrada de herramientas que puede invocar. Todo lo demás está prohibido para este skill, aunque el agente tenga permiso de usarlo en otro (mínimo privilegio, capítulo 13).
5. **Pasos**: en orden, y cada uno con su **verificación**: cómo se comprueba, mirando el estado real, que el paso quedó hecho.
6. **Criterio de éxito** (*success criteria*): una condición medible que dice cuándo terminó. Si no se puede medir, no es un criterio.
7. **Errores** (*error handling*): qué pasa si un paso falla. Se distingue el fallo transitorio (un tiempo de espera de red: se reintenta un número limitado de veces) del persistente (se vuelve atrás o se escala).
8. **Escalamiento** (*escalation*): a quién se avisa y con qué evidencia: el registro de la ejecución y el estado en que quedó todo.
9. **Vuelta atrás** (*rollback*): cómo se deshace cada paso reversible y, con la misma honestidad, qué no se puede deshacer.

Conviene separar dos cosas: **declarar** la lista y **hacerla cumplir**. Que el skill diga «solo tres herramientas» no es suficiente. La puerta de administración (capítulo 13) y la política (capítulo 10) son quienes comprueban, en cada llamada, que el agente que ejecuta este skill sólo usa esas herramientas. El skill declara; la puerta hace cumplir. Un texto en un archivo es una intención; el control está en otro lado.

### Un revisor automático para los skills operativos

Como el formato es estructurado, se puede revisar con una máquina antes de que una persona lo lea. La cadena de publicación (capítulo 9) corre una revisión parecida a esta: ¿están las secciones? ¿cada paso dice cómo se verifica? ¿las herramientas de los pasos están en la lista permitida? ¿un paso irreversible tiene aprobación?

### Práctica (en la terminal): Escribe un linter de runbooks y rómpelo a propósito

Vas a escribir un skill operativo completo y un revisor de 30 líneas. Necesitas Python 3.9 o superior. El revisor usa una biblioteca pública (PyYAML) que se instala en un entorno virtual, sin tocar el resto de tu máquina. No se conecta a nada y no necesita cuentas ni claves.

Crea una carpeta nueva y dentro guarda este archivo como `credential-rotation.yml`:

```
name: credential-rotation
version: 1.0.0
owner_agent: security-manager
max_autonomy: L3
preconditions:
  - no_open_incidents
  - current_key_active
  - approval_valid
inputs:
  secret_path: "^providers/[a-z-]+$"
  provider_alias: "^enterprise-[a-z]+$"
tools_allowed:
  - credentials_rotate
  - policies_validate
steps:
  - id: validate_policy
    tool: policies_validate
    verify: policy_allows
  - id: create_v2
    tool: credentials_rotate
    args: {phase: create}
    verify: new_version_exists
  - id: canary
    tool: credentials_rotate
    args: {phase: canary, traffic_pct: 5}
    verify: error_rate_below_1pct
  - id: cutover
    tool: credentials_rotate
    args: {phase: cutover}
    verify: traffic_on_new_key
  - id: observe
    wait: 15m
    verify: errors_not_higher
  - id: revoke_v1
    tool: credentials_rotate
    args: {phase: revoke}
    irreversible: true
    verify: old_key_rejected
success:
  - requests_with_new_key_gt_0
  - old_key_requests_eq_0
on_error:
  transient: retry(2)
  persistent: rollback_or_escalate
escalate_to: security-oncall
approval:
  step: revoke_v1
  required: explicit
rollback:
  cutover: back_to_v1
  create_v2: delete_v2
```

Guarda este otro como `lint_runbook.py`:

```
import sys
import yaml

REQUERIDAS = ["name", "version", "owner_agent", "max_autonomy", "preconditions",
              "inputs", "tools_allowed", "steps", "success", "on_error",
              "escalate_to", "rollback"]

doc = yaml.safe_load(open(sys.argv[1], encoding="utf-8"))
errores = []

for clave in REQUERIDAS:
    if clave not in doc:
        errores.append(f"falta la sección «{clave}»")

permitidas = set(doc.get("tools_allowed", []))
hay_irreversible = False
for paso in doc.get("steps", []):
    pid = paso.get("id", "?")
    if "verify" not in paso:
        errores.append(f"el paso {pid} no dice cómo se verifica")
    tool = paso.get("tool")
    if tool and tool not in permitidas:
        errores.append(f"el paso {pid} usa {tool}, que no está en tools_allowed")
    if paso.get("irreversible"):
        hay_irreversible = True
        if doc.get("approval", {}).get("step") != pid:
            errores.append(f"el paso {pid} es irreversible y no tiene aprobación explícita")

if errores:
    print(f"{sys.argv[1]}: NO se puede publicar")
    for e in errores:
        print("  -", e)
    sys.exit(1)
print(f"{sys.argv[1]}: completo ({len(doc['steps'])} pasos, irreversible: {hay_irreversible})")
```

Prepara el entorno y revisa el skill:

```
# Windows
python -m venv .venv
.venv\Scripts\activate
pip install pyyaml
python lint_runbook.py credential-rotation.yml

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
pip install pyyaml
python lint_runbook.py credential-rotation.yml
```

Ahora rómpelo, de a uno por vez, y vuelve a correr el revisor:

1. Borra la sección `rollback` completa.
2. Cambia `tool: credentials_rotate` del paso `canary` por `tool: services_restart`.
3. Borra el bloque `approval` (las tres últimas líneas antes de `rollback`).
4. Borra la línea `verify:` del paso `observe`.

**Qué observar:** cada cambio produce un mensaje distinto, y ninguno lo detecta un lector distraído: el skill «se ve bien». Un revisor automático convierte el contrato de las nueve partes en una puerta de la cadena de publicación. Fíjate en lo que **no** comprueba: no sabe si los pasos son sensatos. Eso lo cubren la evaluación y la revisión humana, por eso son puertas distintas.

## Los doce skills operativos de la plataforma

El curso propone doce procedimientos que conviene tener como skills. Se reparten entre los cuatro agentes del equipo inicial (capítulo 13), de modo que cada skill tiene un solo agente dueño y cada agente un humano responsable.

| Procedimiento | Skill | Agente dueño |
|---|---|---|
| Alta de empleado | `employee-onboarding` | `security-manager` |
| Baja de empleado | `employee-offboarding` | `security-manager` |
| Rotar credenciales | `credential-rotation` | `security-manager` |
| Incidente de seguridad | `security-incident-response` | `security-manager` |
| Incorporar un modelo | `model-onboarding` | `platform-manager` |
| Recuperar un servicio | `service-recovery` | `platform-manager` |
| Actualizar infraestructura | `infrastructure-upgrade` | `platform-manager` |
| Reporte mensual de salud | `platform-health-report` | `platform-manager` |
| Volver atrás un despliegue | `deployment-rollback` | `platform-manager` |
| Publicar un skill | `skill-release-management` | `capability-manager` |
| Crear un agente | `agent-provisioning` | `capability-manager` |
| Investigar un costo anómalo | `cost-anomaly-investigation` | `finops-manager` |

*Diagrama: **Los doce skills, por agente dueño.** Cada columna es un agente administrativo con su humano responsable; cada recuadro, un skill con el nivel máximo de autonomía que se le permite. Los recuadros rosados tienen al menos un paso que no se puede deshacer y por eso exigen aprobación explícita. Es una propuesta de reparto para la empresa ficticia, no una regla.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/14-operaciones-como-skills.html#14-diagrama-3))

No hace falta escribir los doce el primer día. La hoja de ruta (capítulo 24) los va agregando junto con cada servicio nuevo: el primer agente que se crea es el de FinOps, de solo lectura (capítulo 13), y su primer skill es `cost-anomaly-investigation`, que solo investiga. El que más se parece a lo que el empleado ve en el primer hito es `employee-onboarding`, y el que más cuidado exige es `employee-offboarding`, porque revoca identidad, claves virtuales, conexiones y sesiones, y deja intacta la auditoría.

## Acciones irreversibles: aprobación explícita

Casi toda operación mezcla pasos que se pueden deshacer con pasos que no. Crear una clave nueva se puede deshacer borrándola; cambiar el tráfico, volviendo al destino anterior. **Revocar** la clave vieja, no: una vez revocada, no hay botón para resucitarla. Lo mismo ocurre con borrar datos, rotar una clave de cifrado sin conservar la anterior, o aplicar una migración de base de datos sin vuelta.

La regla de la plataforma es simple: **una operación que un agente no puede deshacer, un agente no la ejecuta sin aprobación**. Por eso el skill marca el paso con `irreversible: true` y declara en `approval` cuál es. Tres detalles del diseño importan:

- La aprobación es **del paso**, no del skill completo. Quien aprueba la rotación (el primer sí) autoriza crear, probar y pasar el tráfico, que se pueden deshacer. Para revocar, el ejecutor vuelve a pedir un sí, ahora con evidencia fresca: la clave nueva lleva quince minutos sirviendo sin errores.
- Se **retrasa lo irreversible lo más posible**. En el ejemplo, la revocación va al final y detrás de una espera de observación. Si algo sale mal antes, todo lo anterior se deshace y la clave vieja sigue ahí.
- La aprobación está **atada a parámetros, identidad y vencimiento** (capítulo 15): un «sí» no se puede reutilizar para otra clave ni al día siguiente.

El detector de runbooks incompletos del laboratorio siguiente lo muestra desde el otro lado: qué pasa cuando a un skill se le quita una parte.

> **Laboratorio interactivo: Detector de runbooks incompletos**
>
> Desmarca una sección del skill `credential-rotation` y mira a la derecha cómo queda el archivo y qué riesgo concreto aparece. Las nueve partes son obligatorias, y la aprobación del paso irreversible también: sin cualquiera de ellas, el revisor automático no deja publicar. Prueba quitar solo la aprobación, o solo la vuelta atrás, y piensa en qué momento del incidente notarías la falta.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/14-operaciones-como-skills.html#14-lab-1

## Idempotencia: ejecutar dos veces no hace daño

Los pasos de una operación fallan: se corta la red, el servicio tarda, el agente se queda sin presupuesto a mitad de camino. Cuando eso pasa, alguien (una persona, un reintento automático, otro agente) vuelve a ejecutar el skill. Si el skill no está preparado, la segunda ejecución repite lo ya hecho: crea otra clave, pasa otra vez el tráfico, duplica un alta. A eso se opone la **idempotencia** (*idempotency*): una operación es idempotente si ejecutarla una vez o varias deja el sistema en el mismo estado.

> **Imagínalo así.** El botón de un ascensor es idempotente: apretar el «3» cinco veces lleva al mismo piso que apretarlo una vez. El botón de «pedir una pizza» no lo es: cinco pulsaciones, cinco pizzas. Un skill operativo debe parecerse al ascensor.

Se logra con dos prácticas que el skill escribe en cada paso:

1. **Mirar el estado real antes de actuar** (*check before act*). El paso «crear la versión 2» no crea nada si la versión 2 ya existe. Esto es mejor que llevar la cuenta de «ya hice el paso 1» en la memoria del agente, porque el estado real es la única fuente fiable: la memoria puede perderse y el sistema no miente.
2. **Una clave de ejecución** (*idempotency key*) que identifica la operación: por ejemplo `rotar:proveedor-razonamiento:2026-12-12`. Si llega una segunda petición con la misma clave, el ejecutor la reconoce como la misma operación y la **reanuda** en lugar de empezar otra. Es la misma técnica que usan las API de pagos para que un reintento no cobre dos veces.

*Diagrama: **Una rotación que falla en la verificación y se vuelve a ejecutar.** La primera ejecución completa los pasos 1 y 2 y se detiene en el 3. En la segunda ejecución, sin idempotencia, se repite todo: otra clave huérfana, otro cambio de tráfico y ningún conocimiento del estado. Con idempotencia, los pasos 1 y 2 se omiten porque el estado real ya los cumple, y la ejecución reanuda donde se quedó.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/14-operaciones-como-skills.html#14-diagrama-4))

Atención con el alcance: la idempotencia de **un runbook** es esta, la de cada paso de un skill que se puede reintentar. La de los flujos durables de toda la plataforma (reintentos limitados, duplicados en eventos, Temporal) la trata el capítulo 19. Aquí interesa la parte que escribe quien redacta el skill.

### Práctica (en la terminal): Ejecuta dos veces una rotación y compara con y sin idempotencia

Vas a simular una bóveda de secretos con un archivo JSON y una rotación de tres pasos que falla a mitad de camino. Solo usa Python estándar, sin instalar nada y sin conectarse a ninguna parte. Guarda este archivo como `rotar.py`:

```
import json
import pathlib
import sys

ESTADO = pathlib.Path("boveda.json")
args = sys.argv[1:]
idem = "--sin-idempotencia" not in args
falla = int(args[args.index("--falla-en") + 1]) if "--falla-en" in args else 0
s = json.loads(ESTADO.read_text()) if ESTADO.exists() else {"claves": ["v1"], "trafico": "v1", "cambios": 0}

def guardar():
    ESTADO.write_text(json.dumps(s))

def paso(n, nombre, ya_hecho, hacer):
    if idem and ya_hecho():
        print(f"{n}. {nombre}: ya estaba hecho, se omite")
        return
    if n == falla:
        print(f"{n}. {nombre}: FALLA")
        guardar()
        sys.exit(1)
    hacer()
    guardar()
    print(f"{n}. {nombre}: hecho")

def crear():
    s["claves"].append(f"v{len(s['claves']) + 1}")

def pasar():
    s["trafico"] = s["claves"][-1]
    s["cambios"] += 1

paso(1, "crear la clave nueva", lambda: len(s["claves"]) > 1, crear)
paso(2, "pasar el tráfico", lambda: s["trafico"] == s["claves"][-1], pasar)
paso(3, "verificar", lambda: False, lambda: None)
print("estado final:", json.dumps(s))
```

Primero, con idempotencia: falla en el paso 3 y se ejecuta otra vez.

```
# Windows
python rotar.py --falla-en 3
python rotar.py
Remove-Item boveda.json

# macOS y Linux
python3 rotar.py --falla-en 3
python3 rotar.py
rm boveda.json
```

Después, sin idempotencia: misma falla, misma segunda ejecución.

```
# Windows
python rotar.py --sin-idempotencia --falla-en 3
python rotar.py --sin-idempotencia
Remove-Item boveda.json

# macOS y Linux
python3 rotar.py --sin-idempotencia --falla-en 3
python3 rotar.py --sin-idempotencia
rm boveda.json
```

**Qué observar:** en el primer caso la segunda ejecución imprime «ya estaba hecho, se omite» para los pasos 1 y 2 y el estado final tiene dos claves (`v1`, `v2`) y un solo cambio de tráfico. En el segundo aparece `v3`, hay dos cambios de tráfico y una clave que nadie usa. En producción, esa clave huérfana es una credencial viva que nadie vigila. Mira también la línea `lambda: False` del paso 3: «verificar» no tiene estado que consultar, así que siempre se ejecuta, y eso está bien: no cambia nada.

## Ejemplo completo: rotar una credencial sin cortar el servicio

La plataforma de la empresa ficticia guarda en la bóveda (capítulo 6) la credencial del proveedor que respalda el alias `enterprise-reasoning`, el que usan los agentes administrativos y el equipo de finanzas (capítulo 5). Cada cierto tiempo hay que rotarla, y no se puede cortar el servicio: los agentes administrativos la usan todo el día. El skill `credential-rotation` del linter de arriba es exactamente ese procedimiento. Dueño: `security-manager`, cuya persona responsable es Irene Castaño. Nivel máximo: L3, ejecutar con aprobación.

La idea de fondo es el **cambio sin corte**: durante unos minutos conviven dos credenciales válidas, y el tráfico pasa de una a otra gradualmente. Solo cuando la nueva demostró que funciona se revoca la vieja.

*Diagrama: **La rotación de una credencial, de punta a punta.** El agente de seguridad propone; la puerta de administración valida con la política y pide aprobación a una persona; a partir de ahí el ejecutor, un flujo determinista, hace los cambios: crea la versión 2 en la bóveda, la prueba con poco tráfico en la puerta de modelos, pasa todo el tráfico y observa quince minutos. Antes del paso irreversible vuelve a pedir un sí. Cada paso queda en la auditoría. Los nombres de los participantes son los del ejemplo; las herramientas son las de administración de la plataforma.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/14-operaciones-como-skills.html#14-diagrama-5))

Recorrido paso a paso, con lo que podría salir mal:

- **Propone (①).** El agente `security-manager` activa el skill por un calendario o a petición de Irene. Su primera acción no cambia nada: pide a la puerta de administración que valide la operación.
- **Valida (②) y pide aprobación (③).** La política decide, con identidad, recurso, operación y contexto, si esta operación se puede intentar. Como el skill está en L3, no ejecuta: pide a Irene una aprobación con parámetros concretos y dos horas de vigencia.
- **Crea (⑤) y prueba (⑥ y ⑦).** El ejecutor crea la versión 2 de la clave en la bóveda con `credentials_rotate`. La versión 1 sigue activa. En la fase *canary* (la prueba con poco tráfico), la puerta de modelos lee la versión 2 del secreto desde la bóveda y le manda un 5 % del tráfico. Si hay errores, vuelve atrás: borra la versión 2 y no ha pasado nada.
- **Hace el corte (⑧) y observa (⑨).** En la fase de corte, la puerta lee la versión 2 para todo el tráfico, y el ejecutor espera quince minutos comparando la tasa de errores con la de antes del cambio.
- **Revoca la vieja (⑩ a ⑫).** Antes del paso irreversible, pide la segunda aprobación. Con la sí, revoca la versión 1.
- **Cierra (⑬).** Informa el resultado y deja el registro completo.

Un detalle importante: quien hace los cambios **no es el agente**. El agente razona, propone y observa; el ejecutor aplica pasos deterministas con la aprobación en la mano. Si el agente se confundiera a mitad del procedimiento, lo único que puede hacer es pedir un paso que la política puede negar. Esto es lo que el capítulo 15 formaliza como «proponer, aprobar y ejecutar».

Ahora ejecútalo tú, y rómpelo.

> **Laboratorio interactivo: Ejecuta un runbook: avanza, falla y mira cómo escala o vuelve atrás**
>
> Ejecuta la rotación de siete etapas: los seis pasos del skill (el primero comprueba las precondiciones y valida la política) y el cierre con auditoría. Provoca una falla en el paso que quieras, transitoria o persistente, y elige si el runbook ante una falla persistente deshace lo hecho o pausa y escala. Apaga la aprobación de Irene y mira dónde se detiene. Desactiva la idempotencia, provoca una falla persistente con «pausa y escala» y ejecuta dos veces: aparecen las claves huérfanas.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/14-operaciones-como-skills.html#14-lab-2

> **Un caso real.** Un operador de servicios por suscripción de la región tenía como runbook de rotación de claves una página de wiki de doce pasos. En una rotación, la persona de guardia saltó un paso de verificación porque «siempre funciona»; la clave nueva tenía un permiso de menos y los agentes de atención empezaron a recibir errores. Como la vieja ya estaba revocada, no hubo vuelta atrás y la recuperación tomó horas. Al reescribir el runbook como skill operativo agregaron una precondición («la clave nueva pasa una llamada de prueba») y una espera de observación antes de la revocación. La lección no fue «el humano se equivocó», sino que el procedimiento permitía el error.

> **En la práctica.** Los runbooks como código tienen precedente en la operación de sistemas: los libros de **ingeniería de confiabilidad de sitios** (*Site Reliability Engineering*, SRE) de Google describen guías de actuación para quien está de guardia y recomiendan que sean precisas, verificables y que se automaticen de a poco. La novedad con agentes no es el runbook, sino quién lo ejecuta y por lo tanto el cuidado extra: la lista cerrada de herramientas, la aprobación en lo irreversible y el ejecutor determinista.

## El principio

**Una operación que un agente no puede deshacer, un agente no la ejecuta sin aprobación.**

Un paso sin vuelta atrás es el que más cuidado exige, porque ya no admite corrección, solo reparación. Por eso el skill lo marca, lo deja al final y detrás de una espera, y pide un sí con evidencia fresca justo antes de ejecutarlo.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre un runbook de wiki y un skill operativo?**
  Respuesta: El skill declara por escrito, en una estructura que una máquina puede revisar, las precondiciones, las herramientas permitidas, la verificación de cada paso, el manejo de errores, el escalamiento y la vuelta atrás; el runbook de wiki depende de que quien lo lee sepa interpretar lo que falta.
- **¿Por qué la lista de herramientas permitidas del skill no basta por sí sola para limitar al agente?**
  Respuesta: Porque es texto: declara la intención. Quien la hace cumplir es la puerta de administración con la política, que comprueba cada llamada.
- **¿Qué se aprueba en la rotación de ejemplo, y por qué se pide una segunda aprobación?**
  Respuesta: La primera autoriza los pasos reversibles (crear, probar, pasar el tráfico); la segunda, el paso irreversible de revocar la clave vieja, con evidencia fresca de que la nueva funciona.
- **¿Cómo logra un paso ser idempotente?**
  Respuesta: Consultando el estado real antes de actuar y usando una clave de ejecución para reconocer que una petición repetida es la misma operación.
- **Si una rotación falla en el paso 3 y se vuelve a ejecutar sin idempotencia, ¿qué queda en la bóveda?**
  Respuesta: Una clave nueva de más sin dueño, además de un segundo cambio de tráfico: una credencial viva que nadie vigila.
- **¿Por qué se pone la acción irreversible al final y detrás de una espera?**
  Respuesta: Para que cualquier fallo anterior se pueda deshacer: mientras la clave vieja siga viva, siempre hay camino de vuelta.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un «tiempo de espera» (*timeout*) y por qué una llamada que expira no significa necesariamente que la operación no se ejecutó?
   Pista: busca «timeout ambiguous failure idempotent retry».
2. ¿Qué es un despliegue «canario» (*canary release*) y por qué se llama así?
   Pista: busca «canary deployment origin».
3. ¿Qué es el retroceso exponencial (*exponential backoff*) al reintentar y por qué se le añade un poco de azar (*jitter*)?
   Pista: busca «exponential backoff and jitter».
4. ¿Qué dice la ley de «mínimo privilegio» de Saltzer y Schroeder y de dónde viene?

## Para saber más

### Para saber más

- [Agent Skills: la especificación](https://agentskills.io/specification) · documentación, en inglés
- [Site Reliability Engineering: el libro](https://sre.google/sre-book/table-of-contents/) · libro en línea, en inglés
- [Idempotent requests](https://docs.stripe.com/api/idempotent_requests) · documentación de una API de pagos, en inglés
- [Cambios en producción (DevOps)](https://aaramirez.github.io/devops/11-cambios-en-produccion.html) · otro curso de la biblioteca
