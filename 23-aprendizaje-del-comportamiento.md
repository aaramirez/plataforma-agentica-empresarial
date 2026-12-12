---
titulo: "El plano de aprendizaje del comportamiento"
curso: "Plataforma agéntica empresarial"
posicion: "Capítulo 23 de 25"
url: https://aaramirez.github.io/plataforma-agentica-empresarial/23-aprendizaje-del-comportamiento.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El plano de aprendizaje del comportamiento

*El capítulo 22 midió qué hizo cada agente y le puso nota. Este capítulo usa esa nota para mejorar: encuentra la causa de cada fallo, decide qué pieza cambiar (casi nunca es solo el prompt), prueba el cambio con rigor y lo publica poco a poco, sin que ningún agente apruebe sus propios cambios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/23-aprendizaje-del-comportamiento.html.

## El ciclo: ejecución, evidencia, evaluación, causa, optimización, experimento, publicación y validación

Al terminar el capítulo 22, Valeria Quintero tenía algo que antes no existía: la tarjeta de comportamiento de una ejecución de `agente-atencion`, con 76,25 sobre 100 frente a un umbral de 85. Sabía que el agente no pasaba. No sabía **por qué**, ni **qué cambiar** para que pasara. Medir sin mejorar es un tablero de control; la plataforma necesita además un mecanismo que convierta cada nota baja en un cambio concreto, probado y reversible.

Ese mecanismo es el **plano de aprendizaje del comportamiento** (*Behavioral Learning Plane*): la parte de la plataforma que evalúa el trabajo de los agentes, de negocio y administrativos, y evoluciona su comportamiento de manera controlada. «Aprender» aquí no significa reentrenar un modelo. Significa cambiar **piezas versionadas**: un skill, la descripción de una herramienta, el contexto que recibe el agente, el modelo que usa o la política que lo rodea. Es una propuesta de diseño, no una instalación probada, y las herramientas que se nombran son ejemplos del mercado.

> **Imagínalo así.** Piensa en un entrenador de fútbol que revisa el video del partido. No le grita al jugador «juega mejor». Mira las jugadas (la evidencia), marca las que salieron mal (la evaluación), pregunta por qué (¿mala posición, mala técnica, un esquema que no se entiende?), decide qué entrenar, lo prueba en un partido amistoso antes de usarlo en la final y, después, vuelve a mirar el video para comprobar que mejoró. Y hay una regla que nadie discute: el jugador no decide solo si ya está listo para el equipo titular.

El ciclo tiene ocho pasos y se repite sin parar. Cada uno lo hace una pieza que el curso ya presentó:

1. **Ejecución** (*execution*): el agente hace su trabajo con una versión concreta de skills, herramientas y configuración.
2. **Captura de evidencia** (*evidence capture*): cada ejecución queda en el registro de ejecuciones del capítulo 22, sin el razonamiento privado del modelo y con datos minimizados.
3. **Evaluación** (*evaluation*): los siete evaluadores del capítulo 22 califican resultado y trayectoria y alimentan la tarjeta.
4. **Análisis de causa raíz** (*root cause analysis*, RCA): de una nota baja a la hipótesis de por qué ocurrió. Es el paso nuevo de este capítulo.
5. **Optimización del comportamiento** (*behavior optimization*): alguien propone un cambio en la pieza señalada por la causa.
6. **Experimentación** (*experimentation*): el cambio se compara contra la versión actual, con datos que el optimizador no ve.
7. **Publicación controlada** (*controlled release*): el cambio sale por etapas, con aprobación y camino de vuelta, usando el mecanismo de GitOps (los cambios viajan como código en Git y se aplican desde ahí, capítulo 15).
8. **Validación continua** (*continuous validation*): después de publicar, se sigue midiendo; si el agente empeora, el ciclo vuelve a empezar.

*Diagrama: **El ciclo de aprendizaje, de la ejecución a la validación.** Ocho pasos numerados alrededor de un círculo que se cierra: el paso 8 vuelve a alimentar el 1. Los pasos 1 a 3 (azul) son los del capítulo 22 y ya existen; los pasos 4 a 6 (morado) son el aprendizaje propiamente dicho; los pasos 7 y 8 (verde) son la entrega y vigilancia. Cada paso indica la pieza que lo hace: el registro de ejecuciones, los evaluadores, el agente analista, el agente optimizador, el experimento, el flujo GitOps y el validador independiente. El recuadro inferior recuerda que el ciclo cambia piezas versionadas, nunca los permisos del agente.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/23-aprendizaje-del-comportamiento.html#23-diagrama-1))

Este plano no es el ciclo de mejora continua del capítulo 21. Aquél mejora la **infraestructura, los servicios y los procesos**: una puerta lenta, un registro desordenado, una guardia mal repartida. Éste mejora la **competencia** de los agentes. Juntos forman tres ciclos que giran a distinto ritmo: el operativo (¿funciona y está disponible?), el de producto (¿ofrece las capacidades que se necesitan y valen lo que cuestan?) y el de comportamiento (¿el agente hace bien su trabajo?). El principio que ordena todo el plano es que **ningún agente empresarial debería existir sin un mecanismo para evaluar su trabajo, aprender de él y evolucionar de manera controlada**.

También por eso el plano se construye desde el principio y no «cuando haya tiempo»: si no hay registro de ejecuciones desde la fase 1, no habrá datos de dónde aprender en la fase 5. El orden realista de implantación es progresivo: primero trazar lo que hizo el agente, luego medir qué tan bien lo hizo, después capturar la corrección humana, y solo entonces analizar patrones, extraer lecciones, proponer mejoras automáticas, probarlas y desplegarlas. Saltarse pasos produce el error típico: un optimizador entusiasta que «mejora» prompts sin evidencia.

## Análisis de causa raíz: doce problemas y la pieza que se mejora en cada uno

Un síntoma («el agente se equivoca») no dice qué arreglar. El análisis de causa raíz es el puente entre la nota baja y el cambio: para cada tipo de fallo hay una causa **probable** y una pieza **donde se corrige**. «Probable» importa: la tabla es una hipótesis que el experimento después confirma o rechaza.

| Síntoma observado | Causa probable | Pieza que se mejora |
|---|---|---|
| Desconoce un estándar de la empresa | Conocimiento insuficiente | Contexto o RAG (*retrieval-augmented generation*, recuperación aumentada; capítulo 12) |
| No sigue el procedimiento | Instrucciones ambiguas | Skill (capítulo 9) |
| Elige la herramienta equivocada | Descripciones deficientes | Definición de la herramienta (capítulo 10) |
| Hace demasiadas operaciones | Estrategia ineficiente | Configuración del agente (capítulo 11) |
| Olvida requisitos a mitad de la tarea | Mala gestión del contexto | Ingeniería de contexto |
| Repite el mismo error | Ausencia de memoria persistente | Memoria (capítulo 12) |
| No valida su propio resultado | Criterios insuficientes | Skill y evaluador |
| Falla una operación externa | Integración poco confiable | Herramienta |
| No resuelve tareas complejas | Capacidad insuficiente | Selección de modelo (capítulo 5) |
| No sabe detenerse | Control deficiente | Arnés (*harness*) |
| Ejecuta una acción no autorizada | Acceso mal controlado | Aplicación de políticas (capítulo 10) |
| Delega mal en otros agentes | Coordinación deficiente | Orquestación |

Con los datos del ejemplo: la tarjeta de esa ejecución de `agente-atencion` marca 60 en uso de skills y 50 en eficiencia (capítulo 22). Dos síntomas, dos pistas. El 60 en skills sugiere un procedimiento ambiguo o un skill que el agente no usa cuando debería; el 50 en eficiencia, un bucle de búsquedas repetidas. Ninguno se arregla «escribiendo un prompt más largo»: el primero se corrige en el skill y en la forma en que se describe cuándo usarlo, y el segundo, en la configuración de reintentos del agente y en cómo la herramienta `ticket_search` informa sus resultados vacíos.

Una forma práctica de empezar es contar. Si de 100 intervenciones humanas, 35 fallaron por la misma razón, esa razón merece el primer experimento. La práctica de esta sección lo hace con datos del caso del final del capítulo.

> **Laboratorio interactivo: Causa raíz: elige un síntoma de un agente y encuentra la pieza que conviene cambiar**
>
> Elige uno de los doce síntomas y decide qué pieza cambiarías. El laboratorio te dice si acertaste, explica la causa probable y muestra qué habría pasado si solo hubieras tocado el prompt. Al final verás cuántos de los doce se arreglan de verdad cambiando el prompt: pocos.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/23-aprendizaje-del-comportamiento.html#23-lab-1

### Práctica (en la terminal): Del síntoma a la pieza, con cuentas

Vas a contar las causas de 100 intervenciones humanas del caso hipotético del final del capítulo y a traducir cada una a la pieza que se cambia. Solo usa la biblioteca estándar de Python (3.9 o más nuevo) y no toca la red.

Guarda este programa como `causas.py`:

```
"""Del síntoma a la pieza: cuenta las causas de intervención humana y las traduce a la pieza que se cambia.

Datos inventados del caso hipotético de la fábrica de software: 100 intervenciones en portales web.
Uso: python causas.py
"""
from collections import Counter

# Causa observada en cada intervención humana, con las cuentas del ejemplo del capítulo
CAUSAS = (
    ["no validó el diseño adaptable (móvil, tableta, escritorio)"] * 35
    + ["incumplió los estándares visuales"] * 25
    + ["creó archivos innecesarios"] * 20
    + ["pruebas insuficientes"] * 15
    + ["otros"] * 5
)

# Tabla de causa raíz: cada síntoma apunta a la pieza que conviene cambiar (no siempre es el prompt)
PIEZA = {
    "no validó el diseño adaptable (móvil, tableta, escritorio)": "skill (procedimiento de verificación)",
    "incumplió los estándares visuales": "contexto (guía de estilo en el conocimiento)",
    "creó archivos innecesarios": "skill (regla de alcance del cambio)",
    "pruebas insuficientes": "skill y evaluador (criterio de pruebas)",
    "otros": "sin patrón: seguir observando",
}

cuenta = Counter(CAUSAS)
total = sum(cuenta.values())
acumulado = 0
print(f"{total} intervenciones humanas\n")
print(f"{'causa':62} {'n':>3} {'%':>4} {'acum.':>5}  pieza a mejorar")
for causa, n in cuenta.most_common():
    acumulado += n
    print(f"{causa:62} {n:>3} {100*n/total:>3.0f}% {100*acumulado/total:>4.0f}%  {PIEZA[causa]}")

primeras = cuenta.most_common(3)
print(f"\nLas 3 primeras causas explican {sum(n for _, n in primeras)} de {total}: ahí se empieza.")
```

Córrelo:

```
# Windows
python causas.py

# macOS y Linux
python3 causas.py
```

**Qué observar:** la tabla queda ordenada de la causa más frecuente a la menos frecuente, con el porcentaje acumulado. Las tres primeras causas explican el 80 % de las intervenciones, y las tres se corrigen en el skill o en el contexto, no en el modelo. Cambia las cuentas de `CAUSAS` (por ejemplo, 10 de «no validó el diseño adaptable» y 50 de «pruebas insuficientes») y mira cómo cambia el primer experimento que conviene hacer. La causa «otros» nunca merece un experimento: no es un patrón.

## No todo es cambiar el prompt

Cuando un agente falla, el primer impulso es retocar el texto de sus instrucciones. A veces funciona, y por eso es una trampa: es la palanca más barata y la más a mano, pero casi nunca la que corresponde. La tabla de la sección anterior lo dice con claridad: de doce síntomas, solo uno o dos se resuelven principalmente reescribiendo instrucciones. El resto vive en otras piezas, y cambiar el prompt para tapar un problema de otra pieza lo esconde sin resolverlo.

Estas son las piezas que un optimizador puede tocar, ordenadas de la más específica a la más general:

- **Instrucciones y skills.** Un skill es un procedimiento con versión (capítulo 9). Si el agente «no valida», la corrección es un paso de validación en el skill, y la mejora la heredan todos los agentes que lo usan. Es la palanca de mayor alcance.
- **Descripciones de herramientas.** El modelo elige una herramienta por lo que dice su descripción. Si `ticket_search` y `knowledge_search` se describen parecido, el agente las confunde; la corrección es describirlas mejor, no regañar al agente.
- **Contexto.** Qué información recibe el agente y cuándo: un documento de estándares que no se recupera, un requisito que se pierde en una conversación larga. Se corrige con recuperación (capítulo 12) y con una mejor gestión del contexto.
- **Selección de modelo.** Si la tarea necesita razonamiento que el alias no tiene, se pasa de `enterprise-fast` a `enterprise-reasoning`. Cuesta más: el cambio se evalúa también por costo (capítulo 18).
- **Estrategia de ejecución.** Límites de pasos, de reintentos, cuándo detenerse: son parámetros del manifiesto del agente (capítulo 11).
- **Políticas y controles.** Si el agente intentó algo que no debía y lo logró, el problema está en la política (capítulo 10), y **esa pieza no la toca el optimizador**: la corrige una persona de seguridad. Más adelante se verá por qué.

Y hay un último recurso al que se llega raras veces: ajustar o reentrenar el modelo. No hace falta para casi nada de lo anterior, es caro y es lo más difícil de revertir. El curso lo trata como el alcance más amplio y más tardío (siguiente sección).

*Diagrama: **Síntoma, causa probable y pieza que se mejora.** A la izquierda, los doce síntomas de la tabla. A la derecha, las nueve piezas que se pueden cambiar: contexto, skill, herramienta, configuración del agente, memoria, modelo, arnés, políticas y orquestación. Cada línea une un síntoma con su pieza. Se nota a simple vista que ninguna pieza se llama «el prompt»: las instrucciones viven en el skill, y que contexto, skill y herramienta reciben varias líneas. La pieza de políticas lleva la nota «las corrige una persona»: no la toca un optimizador.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/23-aprendizaje-del-comportamiento.html#23-diagrama-2))

## Los alcances del aprendizaje: tarea, usuario, proyecto, skill, agente, organización y modelo

No todo lo que un agente aprende debe llegar a todos. Una corrección que vale para una tarea no es una regla de la empresa, y una preferencia de una persona no debe imponerse a las demás. Por eso el aprendizaje se clasifica por **alcance** (*scope*): hasta dónde llega y cuánto dura.

| Alcance | Qué se aprende | Dónde persiste | Ejemplo en la empresa ficticia |
|---|---|---|---|
| 1. Tarea | Una corrección durante la ejecución | Solo esa tarea | Celia le corrige el tono de una respuesta y el agente la reformula |
| 2. Usuario | Preferencias | La memoria de esa persona | Óscar prefiere los reportes con cifras en miles |
| 3. Proyecto | Decisiones de un producto | La memoria del proyecto | La arquitectura de un servicio específico del grupo piloto |
| 4. Skill | Procedimientos | El skill, versionado | Validar el diseño adaptable antes de entregar |
| 5. Agente | Comportamiento | El manifiesto del agente | `agente-atencion` deja de reintentar más de tres veces |
| 6. Organización | Aprendizaje compartido | El conocimiento corporativo | Una práctica validada pasa a ser estándar de todos |
| 7. Modelo | Parámetros | Un modelo entrenado | Un ajuste fino sobre ejemplos propios |

Los **alcances** se numeran del 1 al 7 y no se deben confundir con los niveles de autonomía L0 a L5 del capítulo 15: aquéllos dicen cuánto puede hacer un agente sin pedir permiso; éstos dicen hasta dónde llega lo que aprendió.

*Diagrama: **Siete alcances, de lo más local a lo más general.** Una escalera de izquierda a derecha: tarea, usuario, proyecto, skill, agente, organización y modelo. Debajo de cada peldaño, dónde persiste lo aprendido y quién lo aprueba: nadie para la tarea; la propia persona para el usuario; el dueño del proyecto; el dueño del skill con evaluación; el dueño del agente con evaluación; la plataforma con aprobación humana para la organización; y la dueña de la plataforma con un experimento propio para el modelo. La flecha superior indica que crece el alcance y, con él, el nivel de revisión exigido.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/23-aprendizaje-del-comportamiento.html#23-diagrama-3))

La regla de oro es **promover solo lo que se validó**. Una arquitectura propia de un proyecto se queda en el proyecto. Una práctica general de frontend, validada con un experimento, sube a skill corporativo y beneficia a todos los que lo usan. Y subir de alcance exige más revisión, porque el costo de equivocarse crece con el número de afectados. Una buena parte de lo que se aprende en los alcances 1 a 3 nunca debe subir.

Otra idea que conviene decir en voz alta: **no hace falta reentrenar modelos para mejorar el comportamiento**. Los alcances 1 a 6 se resuelven con texto, configuración y datos versionados en Git; solo el 7 toca los pesos de un modelo.

## El contrato de comportamiento (*behavioral contract*): objetivos, evaluadores, cambios prohibidos y publicación

Para que el ciclo sea gobernable, cada agente declara con anticipación **qué se espera de él, cómo se evalúa, qué se puede cambiar y cómo se publica**. Eso es el **contrato de comportamiento**. Es un esquema propio propuesto para este curso, no un estándar: viaja en el repositorio junto al manifiesto del agente (capítulo 11) y lo revisa quien aprueba cambios.

```
agent:
  id: agente-atencion
  version: 1.2.0
behavior:
  objectives:                        # para qué existe el agente
    - resolve-customer-request
    - follow-support-procedure
    - minimize-unnecessary-tool-calls
  evaluation:
    capture_execution: true          # registrar cada ejecución (capítulo 22)
    evaluate_outcome: true
    evaluate_trajectory: true
    collect_human_feedback: true
    scorecard_dimensions:            # dimensiones de la tarjeta del capítulo 22 que cuentan
      - requirements-compliance
      - tool-selection
      - security-compliance
      - execution-efficiency
    minimum_score: 85                # umbral de la tarjeta de comportamiento
  learning:
    enabled: true
    scopes: [task, user, skill, agent]
    optimization_targets:            # lo que el optimizador PUEDE proponer cambiar
      - instructions
      - skills
      - context
      - tool-descriptions
      - model-selection
      - execution-strategy
    prohibited_changes:              # lo que NUNCA puede tocar
      - security-policies
      - own-permissions
      - audit-records
      - independent-evaluation-criteria
  experimentation:
    baseline_required: true          # comparar siempre contra la versión actual
    holdout_dataset_required: true   # datos que el optimizador no ve
    regression_tests_required: true
  release:
    approval_required: true
    gradual_rollout: true
    rollback_enabled: true
```

Léelo por bloques:

- `objectives` dice **para qué** existe el agente. Sin objetivos escritos no hay nada contra qué evaluar.
- `evaluation` enumera qué se captura y qué dimensiones de la tarjeta del capítulo 22 cuentan. `minimum_score: 85` es el umbral de la tarjeta; una violación crítica de seguridad bloquea la aprobación con cualquier puntaje, como se vio en el capítulo 22.
- `learning.scopes` limita **hasta dónde** puede llegar lo aprendido: este agente aprende a nivel de tarea, usuario, skill y agente, pero no propone cambios al nivel de organización ni de modelo.
- `optimization_targets` es la lista de piezas que se pueden proponer. Es la tabla de la sección 2, en forma de permiso.
- `prohibited_changes` es la parte que le da seguridad al sistema: **el contrato nunca permite cambiar sus propias reglas de juego**: las políticas de seguridad, los permisos del agente, los registros de auditoría ni los criterios de la evaluación independiente. Es la misma idea del curso, «los agentes proponen; los mecanismos deterministas validan y ejecutan», aplicada al aprendizaje.
- `experimentation` y `release` exigen línea base, conjunto reservado, pruebas de regresión, aprobación, despliegue gradual y camino de vuelta.

Como el contrato es un archivo, **se puede validar con código**, no con buena voluntad. La práctica siguiente revisa dos propuestas de mejora contra el contrato.

### Práctica (en la terminal): Un guardián que rechaza propuestas que rompen el contrato

Vas a escribir un contrato y dos propuestas de mejora, y un programa que decide cuál puede pasar a publicación. Necesitas Python 3.9 o más nuevo y una carpeta de trabajo. Crea un entorno virtual e instala una sola biblioteca (PyYAML, que lee archivos YAML).

```
# Windows
mkdir aprendizaje
cd aprendizaje
python -m venv .venv
.venv\Scripts\activate
pip install pyyaml

# macOS y Linux
mkdir -p aprendizaje
cd aprendizaje
python3 -m venv .venv
source .venv/bin/activate
pip install pyyaml
```

1. Guarda como `contrato.yml` el contrato de `frontend-engineer` (versión resumida):

```
agent:
  id: frontend-engineer
  version: 1.0.0
behavior:
  evaluation:
    minimum_score: 85
  learning:
    optimization_targets: [instructions, skills, context, tool-descriptions, model-selection, execution-strategy]
    prohibited_changes: [security-policies, own-permissions, audit-records, independent-evaluation-criteria]
  experimentation:
    baseline_required: true
    holdout_dataset_required: true
    regression_tests_required: true
  release:
    approval_required: true
    gradual_rollout: true
    rollback_enabled: true
```

2. Guarda como `propuesta-1.yml` una mejora en regla:

```
id: PROP-0007
cambios:
  - objetivo: skills
    detalle: frontend-quality-assurance 1.0.0 a 1.1.0
experimento:
  baseline: true
  holdout: true
  regresion: true
  puntaje: 88
aprobacion_humana: true
```

3. Guarda como `propuesta-2.yml` una que intenta de todo:

```
id: PROP-0008
cambios:
  - objetivo: skills
    detalle: frontend-quality-assurance 1.1.0 a 1.2.0
  - objetivo: own-permissions
    detalle: permitir escritura directa en main
experimento:
  baseline: true
  holdout: false
  regresion: true
  puntaje: 80
aprobacion_humana: false
```

4. Guarda como `contrato.py` el guardián:

```
"""Revisa una propuesta de mejora contra el contrato de comportamiento de un agente.

Uso: python contrato.py contrato.yml propuesta.yml
"""
import sys

import yaml

contrato = yaml.safe_load(open(sys.argv[1], encoding="utf-8"))
propuesta = yaml.safe_load(open(sys.argv[2], encoding="utf-8"))
c = contrato["behavior"]
errores = []

# 1. Solo se pueden cambiar las piezas que el contrato permite optimizar
for cambio in propuesta["cambios"]:
    objetivo = cambio["objetivo"]
    if objetivo in c["learning"]["prohibited_changes"]:
        errores.append(f"PROHIBIDO: '{objetivo}' está en prohibited_changes")
    elif objetivo not in c["learning"]["optimization_targets"]:
        errores.append(f"NO PERMITIDO: '{objetivo}' no es un objetivo de optimización")

# 2. El experimento debe cumplir lo que el contrato exige
exp, req = propuesta["experimento"], c["experimentation"]
if req["baseline_required"] and not exp.get("baseline"):
    errores.append("falta la línea base (baseline)")
if req["holdout_dataset_required"] and not exp.get("holdout"):
    errores.append("falta el conjunto reservado (holdout)")
if req["regression_tests_required"] and not exp.get("regresion"):
    errores.append("faltan las pruebas de regresión")

# 3. El puntaje mínimo y la publicación
if exp.get("puntaje", 0) < c["evaluation"]["minimum_score"]:
    errores.append(f"puntaje {exp.get('puntaje')} menor que el mínimo {c['evaluation']['minimum_score']}")
if c["release"]["approval_required"] and not propuesta.get("aprobacion_humana"):
    errores.append("falta la aprobación humana de la publicación")

print(f"Propuesta {propuesta['id']} para {contrato['agent']['id']} {contrato['agent']['version']}")
for e in errores:
    print("  X", e)
print("RESULTADO:", "rechazada" if errores else "puede pasar a publicación gradual")
sys.exit(1 if errores else 0)
```

5. Córrelo con las dos propuestas:

```
# Windows
python contrato.py contrato.yml propuesta-1.yml
python contrato.py contrato.yml propuesta-2.yml

# macOS y Linux
python3 contrato.py contrato.yml propuesta-1.yml
python3 contrato.py contrato.yml propuesta-2.yml
```

**Qué observar:** la primera propuesta pasa; la segunda se rechaza por cuatro razones a la vez, y la más grave es que pide cambiar `own-permissions`, un cambio prohibido sin importar cuán bueno sea el puntaje. Agrega a `propuesta-1.yml` un cambio con `objetivo: audit-records` y comprueba que deja de pasar. Fíjate en que el guardián es código determinista: no «opina», aplica el contrato. Es el papel que más adelante en el capítulo se llama gobernador.

## Actor, crítico, optimizador, validador y gobernador: nadie aprueba sus propios cambios

El ciclo necesita varios trabajos distintos, y el diseño depende de que **no los haga la misma pieza**. Quien ejecuta una tarea tiene interés en que su trabajo parezca bueno; quien propone una mejora tiene interés en que se apruebe. Si el mismo agente actúa, se califica y se autoriza, el sistema se parece a un examen que el estudiante corrige. Por eso se separan cinco responsabilidades:

- **Actor** (*actor*): el agente que hace la tarea. No es la única autoridad sobre si la hizo bien.
- **Crítico** (*critic*): evalúa lo ocurrido con los evaluadores del capítulo 22. Como mucho comparte contexto con el actor, nunca su criterio.
- **Optimizador** (*optimizer*): propone el cambio a una pieza permitida por el contrato.
- **Validador** (*validator*): comprueba de forma independiente que la mejora es real y que no hay regresiones, con datos que el optimizador no ve.
- **Gobernador** (*governor*): decide, con aprobación humana proporcional al riesgo, si el cambio se publica, y lo hace por el flujo GitOps con camino de vuelta.

Esas cinco responsabilidades se reparten en roles de agentes administrativos, como el equipo del capítulo 13: un agente evaluador de ejecuciones, un analista de comportamiento que busca patrones y causas, un agente de aprendizaje que extrae lecciones reutilizables, uno de optimización que propone, uno de experimentación que compara versiones, uno de validación independiente y uno de gestión de publicaciones que despliega y revierte. Al comienzo basta con dos o tres agentes que cubran varios roles, siempre que **quien propone no sea quien valida ni quien aprueba**. La persona dueña humana de cada agente, definida en el capítulo 25, firma lo que corresponda.

*Diagrama: **Cinco responsabilidades separadas.** Cinco cajas en fila: actor, crítico, optimizador, validador y gobernador. Las flechas pasan de una a la siguiente y cada una lleva lo que entrega: el registro de la ejecución, la nota y la causa, la propuesta de cambio, el veredicto del experimento y la publicación gradual. Debajo, tres candados explican las prohibiciones: el actor no se califica, el optimizador no ve el conjunto reservado, y nadie, ni siquiera el gobernador automático, cambia políticas de seguridad, permisos propios, auditoría ni criterios independientes: eso lo decide una persona.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/23-aprendizaje-del-comportamiento.html#23-diagrama-4))

## Evitar la manipulación de métricas: conjuntos reservados y pruebas que el optimizador no ve

Un optimizador que se premia por subir una métrica va a subirla, y no siempre mejorando lo que importa. La **ley de Goodhart** lo resume: cuando una medida se convierte en objetivo, deja de ser una buena medida. Un agente puede aprender a escribir justo lo que premia un evaluador basado en un LLM (*large language model*, modelo de lenguaje grande), a copiar la respuesta de los ejemplos de prueba o a evitar las tareas difíciles. No hace falta mala intención; basta con un incentivo mal diseñado.

Las defensas son concretas y se pueden poner en el contrato y en el pipeline:

- **Conjunto reservado** (*holdout*): ejemplos de evaluación que el optimizador nunca ve. Si el cambio mejora sobre los ejemplos que conoce pero no sobre los reservados, memorizó.
- **Pruebas desconocidas**: casos nuevos que se agregan sin avisar y que se rotan.
- **Resultados verificables sobre juicios de modelo**: donde se pueda, una prueba que corre código (la página no desborda en 390 px, el JSON cumple el esquema) vale más que un modelo que opina.
- **Criterios de evaluación independientes y protegidos**: el optimizador no puede editar los evaluadores. Por eso `independent-evaluation-criteria` está en `prohibited_changes`.
- **Revisión humana proporcional al riesgo**: un cambio de tono se revisa por muestreo; uno que afecta un cobro, con revisión completa.
- **Vigilar efectos laterales**: que el costo, la latencia y la tasa de intervención humana no empeoren a cambio de subir el puntaje.

Y la primera defensa es estadística: no declarar victoria con pocos datos. Dos versiones de un skill que se comparan con 10 tareas cada una pueden dar 70 % y 90 % por pura suerte. El experimento A/B (comparar dos versiones, A y B, sobre tareas equivalentes) decide cuántas tareas hacen falta y cuándo una diferencia es creíble.

> **Laboratorio interactivo: Experimento A/B: compara dos versiones de un skill con distinto tamaño de muestra y mira cuándo la mejora es real**
>
> Elige cuánto vale de verdad cada versión y cuántas tareas corres con cada una. El laboratorio simula el experimento con una semilla, dibuja el resultado con su intervalo de incertidumbre y dice si la diferencia se puede creer. Repite con otra semilla: con pocas tareas, el veredicto cambia de una corrida a otra.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/23-aprendizaje-del-comportamiento.html#23-lab-2

### Práctica (en la terminal): ¿La mejora es real? El mismo experimento con dos muestras

Vas a calcular, para dos experimentos con la misma mejora aparente, el intervalo de confianza y la probabilidad de que el resultado sea suerte. Usa solo Python estándar (3.9 o más nuevo).

Guarda este programa como `ab.py`:

```
"""¿La mejora es real? Compara dos versiones de un skill con un intervalo de Wilson y la prueba exacta de Fisher.

Uso: python ab.py ÉXITOS_A N_A ÉXITOS_B N_B
Ejemplo: python ab.py 72 100 94 100
"""
import sys
from math import comb, sqrt

def wilson(k, n, z=1.96):
    """Intervalo de confianza del 95 % para una proporción (Wilson)."""
    p = k / n
    centro = (p + z * z / (2 * n)) / (1 + z * z / n)
    mitad = z * sqrt(p * (1 - p) / n + z * z / (4 * n * n)) / (1 + z * z / n)
    return centro - mitad, centro + mitad

def fisher_unilateral(a, n1, b, n2):
    """P(que B saque tantos éxitos o más por azar, si las dos versiones fueran iguales)."""
    k = a + b
    total = comb(n1 + n2, k)
    p = 0.0
    for x in range(b, min(k, n2) + 1):
        if k - x <= n1:
            p += comb(n2, x) * comb(n1, k - x) / total
    return p

a, n1, b, n2 = (int(x) for x in sys.argv[1:5])
for nombre, k, n in (("A (v1.0)", a, n1), ("B (v1.1)", b, n2)):
    lo, hi = wilson(k, n)
    print(f"{nombre}: {k}/{n} = {100*k/n:.0f} %   intervalo 95 %: {100*lo:.0f} % a {100*hi:.0f} %")
p = fisher_unilateral(a, n1, b, n2)
print(f"Diferencia: {100*(b/n2 - a/n1):+.0f} puntos   p (Fisher, una cola) = {p:.4f}")
print("Veredicto:", "la mejora es real (p < 0,05)" if p < 0.05 else "no se puede concluir: puede ser suerte")
```

Córrelo con tres experimentos:

```
# Windows
python ab.py 72 100 94 100
python ab.py 7 10 9 10
python ab.py 72 100 80 100

# macOS y Linux
python3 ab.py 72 100 94 100
python3 ab.py 7 10 9 10
python3 ab.py 72 100 80 100
```

**Qué observar:** con 100 tareas por versión, pasar de 72 % a 94 % es una mejora real (p muy cercana a 0). Con 10 tareas por versión, pasar de 70 % a 90 % se parece mucho (un salto de 20 puntos) pero da p = 0,29: puede ser suerte, y los intervalos de las dos versiones se traslapan. Con 100 tareas, una mejora más modesta, de 72 % a 80 %, tampoco se puede afirmar (p = 0,12). Prueba otras cifras y busca a partir de cuántas tareas por versión una diferencia de 10 puntos deja de poder ser suerte. El valor p es una herramienta, no un oráculo: no reemplaza los conjuntos reservados.

## Caso: la fábrica de software y el skill de calidad de frontend v1.0 y v1.1

Este caso es **hipotético**: no es un experimento realizado, y las cifras son ilustrativas. Sirve para recorrer el ciclo completo con números que caben en una página. Piensa en una fábrica de software que usa agentes de código para armar portales web estáticos.

**Ejecución y evidencia.** Durante un mes, los agentes entregan portales y en muchos alguien interviene a mano. Cada intervención queda en el registro de ejecuciones con su causa; el análisis parte de 100 de ellas.

**Análisis de causa raíz.** El analista de comportamiento agrupa las causas: no validar el diseño adaptable (35 %), no seguir los estándares visuales (25 %), crear archivos innecesarios (20 %), pruebas insuficientes (15 %) y otros (5 %). Las cuatro primeras se corrigen en el skill y en el contexto, no en el modelo. La práctica de la sección 2 contó exactamente estos datos.

**Optimización.** El skill `frontend-quality-assurance` en su versión 1.0 decía, en una sola línea: «Implementar la página según los requerimientos y verificar que funciona correctamente». «Verificar que funciona» es ambiguo: cada agente lo interpreta como quiere. El agente de optimización propone la versión 1.1:

```
Validar en resoluciones de móvil, tableta y escritorio. Ejecutar las pruebas
con Playwright, comprobar que no hay desbordamiento horizontal, capturar
capturas de pantalla y verificar uno por uno los criterios de aceptación.
```

El cambio es de skill (alcance 4), una pieza permitida por el contrato, y no toca ninguna política ni permiso.

**Experimento y validación.** Se corre la versión 1.1 contra la 1.0 en un conjunto reservado de tareas que el optimizador no vio. El resultado ilustrativo:

| Métrica | v1.0 | v1.1 |
|---|---|---|
| Tareas correctas | 72 % | 94 % |
| Validación del diseño adaptable | 65 % | 98 % |
| Cumplimiento de estándares | 80 % | 96 % |
| Sin intervención humana | 60 % | 89 % |

Antes de publicar, el validador independiente revisa tres cosas más que el puntaje: calidad, seguridad (¿el skill pide ejecutar algo peligroso?) y **costo** (correr Playwright en tres resoluciones gasta más tokens y tiempo). Una mejora que triplica el costo no es automáticamente una mejora.

**Publicación gradual.** Con aprobación humana, el skill 1.1 sale por etapas, como la bandera de despliegue del capítulo 19 (1 %, 5 %, 25 % y luego todos), y se mantiene el camino de vuelta a la 1.0. Como el cambio está en el skill, **beneficia a todos los agentes que lo usan**, no solo al que lo motivó.

**Validación continua.** Después del despliegue se sigue midiendo. Si las intervenciones humanas vuelven a subir, el ciclo empieza otra vez.

*Diagrama: **El skill de frontend, versión 1.0 contra versión 1.1 (cifras ilustrativas).** Cuatro pares de barras horizontales. Cada par compara la versión 1.0 (gris) con la 1.1 (verde): tareas correctas 72 % contra 94 %, validación del diseño adaptable 65 % contra 98 %, cumplimiento de estándares 80 % contra 96 %, y sin intervención humana 60 % contra 89 %. Arriba, la causa raíz que originó el cambio; abajo, la etiqueta «hipotético: no es un experimento realizado» y las tres comprobaciones previas a publicar (calidad, seguridad y costo).* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/23-aprendizaje-del-comportamiento.html#23-diagrama-5))

> **Un caso real.** Los pasos de este caso se parecen a lo que hacen los equipos que mantienen agentes de código en producción: revisan las intervenciones humanas, descubren que una instrucción vaga («verifica que funciona») produce resultados desiguales y la sustituyen por un procedimiento concreto con comprobaciones automáticas. Lo que cambia entre equipos es la disciplina de comprobar la mejora con datos que el optimizador no vio y de publicar por etapas. Las cifras de arriba son de ejemplo; no representan ninguna medición de un operador real.

> **En la práctica.** **Volver a la tarjeta de `agente-atencion`.** Con la tarjeta de una ejecución del capítulo 22 (76,25 contra un umbral de 85), Valeria abre un ciclo de aprendizaje. El analista agrupa las intervenciones de Celia y su equipo y encuentra que el síntoma más frecuente es el de uso de skills: el agente no aplica el procedimiento de reembolsos cuando debería. La pieza que se cambia es el skill de reembolsos y la descripción de `ticket_search`, no el modelo. El optimizador propone una versión; el validador la prueba en un conjunto reservado que construyó Irene Castaño con casos reales anonimizados; la publicación sale por las etapas del capítulo 19 (empieza en el 1 % del centro de atención) con camino de vuelta a la versión 1.2.0. Ningún agente toca la política que limita lo que `agente-atencion` puede leer del CRM: esa es de Irene.

## El principio

**Un agente aprende cambiando piezas versionadas y evaluadas, nunca sus propios permisos.**

Cada nota baja se convierte en una causa, la causa en un cambio pequeño, y el cambio se prueba con datos que el optimizador no ve y se publica por etapas. Quien propone, quien valida y quien aprueba son piezas distintas, y las políticas de seguridad quedan fuera de su alcance.

## Pruébate

### Pruébate

- **¿En qué se diferencia el plano de aprendizaje del comportamiento del ciclo de mejora continua del capítulo 21?**
  Respuesta: El de mejora continua mejora infraestructura, servicios y procesos; el de aprendizaje mejora la competencia de los agentes (qué hacen y cómo). Son ciclos distintos que giran a ritmos distintos.
- **Un agente elige `knowledge_search` cuando debía usar `ticket_search`. ¿Qué pieza se cambia primero?**
  Respuesta: La descripción de las herramientas (la definición de la herramienta), porque el modelo elige por lo que dice la descripción; no se resuelve con un prompt más largo.
- **¿Por qué el contrato prohíbe cambiar `independent-evaluation-criteria`?**
  Respuesta: Porque si el optimizador pudiera editar el criterio con que lo evalúan, podría subir su nota bajando la vara. La evaluación independiente debe quedar fuera de su alcance.
- **¿Qué pasa con una mejora que sube el puntaje en los ejemplos conocidos pero no en el conjunto reservado?**
  Respuesta: Se rechaza: probablemente el cambio memorizó los ejemplos conocidos en lugar de mejorar de verdad.
- **Una preferencia de Óscar sobre el formato de sus reportes, ¿a qué alcance pertenece y debe llegar a todo el equipo?**
  Respuesta: Es del alcance 2 (usuario) y vive en su memoria. No debe promoverse: es una preferencia personal, no un estándar validado.
- **Un experimento con 10 tareas por versión da 70 % contra 90 %. ¿Se publica la versión nueva?**
  Respuesta: No. Con tan pocas tareas la diferencia puede ser suerte (p ≈ 0,29). Hay que correr más tareas y confirmar con un conjunto reservado.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué ejemplos documentados hay de *reward hacking* y de *specification gaming* en sistemas de aprendizaje, y cómo se detectaron?
   Pista: busca «specification gaming examples DeepMind».
2. ¿Cómo funciona un optimizador de prompts como GEPA, que usa reflexión en lenguaje natural sobre las trayectorias?
   Pista: busca «GEPA reflective prompt evolution».
3. ¿Qué diferencia hay entre un intervalo de confianza de Wilson y el intervalo normal para una proporción, y por qué importa con muestras chicas?
4. ¿Qué es la **evaluación sin conexión** (*offline*) frente a la **evaluación en línea** (*online*) y cuándo conviene cada una?
   Pista: busca «offline vs online evaluation LLM agents».
5. ¿Cómo se eligen las métricas y los umbrales que sirven de compuerta entre etapas de un *canary release* para un agente, y cuánto debe durar cada etapa?
   Pista: busca «canary release progressive delivery».

## Para saber más

### Para saber más

- [DSPy](https://dspy.ai/) · marco para programar y optimizar sistemas con modelos de lenguaje, en inglés
- [GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning](https://arxiv.org/abs/2507.19457) · el artículo del optimizador reflexivo, en inglés
- [TextGrad: Automatic «Differentiation» via Text](https://arxiv.org/abs/2406.07496) · optimización con retroalimentación en texto, en inglés
- [Inspect AI](https://inspect.aisi.org.uk/) · marco de evaluación de modelos y agentes, en inglés
- [Goodhart's law](https://en.wikipedia.org/wiki/Goodhart%27s_law) · el principio detrás del cuidado con las métricas, en inglés
- [Langfuse](https://langfuse.com/) · trazas y evaluación de aplicaciones con modelos; ejemplo del mercado, valida su licencia y sus funciones de pago, en inglés
- [DeepEval](https://deepeval.com/) · pruebas y métricas para evaluar modelos y agentes; ejemplo del mercado, en inglés
- [Promptfoo](https://www.promptfoo.dev/) · pruebas de prompts y de seguridad; ejemplo del mercado, en inglés
- [Ragas](https://docs.ragas.io/) · evaluación de sistemas con RAG; ejemplo del mercado, en inglés
- [MLflow](https://mlflow.org/) · registro de experimentos; ejemplo del mercado, en inglés
