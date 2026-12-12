---
titulo: "El plano de mejora continua"
curso: "Plataforma agéntica empresarial"
posicion: "Capítulo 21 de 25"
url: https://aaramirez.github.io/plataforma-agentica-empresarial/21-mejora-continua.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El plano de mejora continua

*Monitorear dice que algo está roto; mejorar es decidir qué cambiar, probarlo, publicarlo y comprobar que sirvió, incluso cuando nada está roto. Este capítulo agrega a la plataforma su plano de mejora continua: un ciclo de seis etapas, un registro de mejoras con línea base y vuelta atrás, una cadencia de revisiones y una escalera de madurez que no cambia los controles de seguridad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/21-mejora-continua.html.

## De monitorear a mejorar: PDCA, MAPE-K y SRE

Hasta el capítulo 19 la plataforma de la empresa ficticia aprendió a **verse**: trazas de cada ejecución, costos por persona y agente, niveles de servicio. Eso responde «¿qué está pasando?». Falta lo que sigue: «¿qué conviene cambiar y cómo sabremos que el cambio sirvió?». El **plano de mejora continua** (*continuous improvement plane*) es la parte de la plataforma que convierte lo que se observa en cambios medidos, sobre todo lo que ya funciona.

No hace falta inventar el método. Tres tradiciones, de épocas y mundos distintos, convergen en el mismo ciclo:

- **PDCA** (*Plan-Do-Check-Act*, planificar-hacer-verificar-actuar): el ciclo de mejora de la gestión de la calidad industrial, popularizado por W. Edwards Deming a partir del trabajo de Walter Shewhart. Se propone un cambio, se prueba a pequeña escala, se compara con lo esperado y se adopta o se descarta.
- **MAPE-K** (*Monitor, Analyze, Plan, Execute over a shared Knowledge base*, monitorear, analizar, planificar y ejecutar sobre una base de conocimiento compartida): el modelo de referencia de la computación autónoma que IBM propuso a comienzos de los años 2000 para sistemas que se administran a sí mismos. Su idea clave es que el conocimiento (métricas, políticas, historia) lo comparten las cuatro fases.
- **SRE** (*Site Reliability Engineering*, ingeniería de confiabilidad de sitios): la disciplina que Google describió en un libro público de 2016, donde la confiabilidad se mide con objetivos de nivel de servicio (*service level objectives*, SLO; capítulo 19) y el margen de error que sobra se «gasta» en cambiar más rápido.

> **Imagínalo así.** Piensa en una cocina profesional que no solo apaga incendios. Después de cada servicio el jefe de cocina mira qué platos volvieron, cuáles tardaron más y cuánto se desperdició; elige un cambio (otra temperatura en la plancha, otra mise en place), lo prueba una semana en un turno y compara con la semana anterior. Si mejoró, el cambio se vuelve la receta de todos; si no, se vuelve a la receta de antes. Nadie cambia la cocina entera un viernes de mucho trabajo.

La plataforma adopta un ciclo de seis etapas que recoge lo común de las tres:

1. **Observar**: recoger señales (capítulo 18) y compararlas con la línea base.
2. **Analizar**: encontrar patrones y causas; separar el ruido de un problema real.
3. **Planificar**: proponer un cambio concreto con riesgo, validación y vuelta atrás.
4. **Ejecutar**: aplicar el cambio por el camino normal (*pull request*, la propuesta de cambio que otra persona revisa antes de aceptarla; pruebas, política y GitOps, capítulo 15).
5. **Validar**: comprobar con evaluaciones y, si hace falta, con un experimento (capítulos 20 y 23) que el cambio mejoró y no empeoró nada.
6. **Aprender**: dejar escrito qué se hizo y qué pasó, para que la próxima mejora parta de ahí.

*Diagrama: **El ciclo de mejora de la plataforma.** Seis etapas de izquierda a derecha: observar, analizar, planificar, ejecutar, validar y aprender; una flecha punteada vuelve de aprender a observar. Debajo, la base de conocimiento compartida (registro de mejoras, líneas base, evaluaciones) y la correspondencia con PDCA (cuatro fases) y con MAPE-K (cuatro fases sobre la base de conocimiento). SRE aporta la medida: los objetivos de nivel de servicio.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/21-mejora-continua.html#21-diagrama-1))

Una diferencia importante con un sistema que solo se vigila: **se mejora también lo que funciona**. Un skill con 72 % de éxito no está «roto», pero tiene un 28 % de intervención humana que cuesta tiempo todos los días. El ciclo existe para ir a buscar esas mejoras con una línea base, no para esperar a que alguien se queje.

> **Laboratorio interactivo: El ciclo de mejora: sigue una mejora por cada etapa y decide si se promueve**
>
> Avanza por las seis etapas de la mejora `IMP-0042` y mira cómo cambia su registro. En la etapa «Validar», mueve el éxito del piloto, el costo, las regresiones y los hallazgos de seguridad. Busca el punto donde pasa de «promover» a «volver atrás»: ¿qué criterio lo hace caer primero?
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/21-mejora-continua.html#21-lab-1

## Qué se mide en cada dominio: infraestructura, modelos, agentes, skills, herramientas, seguridad, conocimiento, personas y negocio

Un ciclo necesita saber dónde mirar. La plataforma agrupa lo que mide en nueve dominios, cada uno con unas pocas métricas que ya existen en algún capítulo anterior. La tabla dice dónde nace cada una, para no medir dos veces lo mismo:

| Dominio | Qué se mide | Dónde nace |
|---|---|---|
| Infraestructura | Disponibilidad, uso de CPU, memoria y almacenamiento, tiempo de recuperación | Capítulos 16 y 19 |
| Modelos | Latencia, tokens, errores, costo, calidad en las evaluaciones | Capítulos 5, 18 y 20 |
| Agentes | Éxito de la tarea, pasos por ejecución, intervención humana, duración | Capítulos 11 y 22 |
| Skills | Uso, efectividad, versiones activas, regresiones | Capítulos 9 y 20 |
| Herramientas | Disponibilidad, latencia, errores, llamadas denegadas | Capítulo 10 |
| Seguridad | Accesos anómalos, fugas detectadas, violaciones de política | Capítulo 17 |
| Conocimiento | Relevancia, exactitud, vigencia y cobertura de lo recuperado | Capítulo 12 |
| Personas | Adopción, satisfacción, fricciones | Capítulo 25 |
| Negocio | Productividad, calidad, tiempo recuperado, retorno | Capítulos 18 y 25 |

Hay una advertencia que se repite desde el capítulo 18: el **tiempo recuperado no es ahorro de dinero**. Que un agente ahorre diez minutos por tarea es una hipótesis de valor, no un número de presupuesto, hasta que alguien pruebe que esos minutos se usaron en otra cosa que la empresa paga distinto.

*Diagrama: **Nueve dominios, dos métricas cada uno.** Una cuadrícula de 3 por 3: infraestructura, modelos y agentes; skills, herramientas y seguridad; conocimiento, personas y negocio. Cada tarjeta muestra las dos métricas que más se miran en ese dominio y, abajo, la cadencia con la que se revisa. La línea base de cada métrica vive en el registro de mejoras.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/21-mejora-continua.html#21-diagrama-2))

## El registro de mejoras: problema, línea base, cambio propuesto, riesgo, validación y vuelta atrás

Cada mejora que la plataforma decide intentar se escribe en el **registro de mejoras** (*improvement registry*), un registro nuevo que se suma a los ocho del plano de control (capítulo 8) y comparte su forma: identificador, versión, dueño, estado e historial. Es la diferencia entre «alguien tuvo una idea» y «hay un cambio con dueño, línea base y camino de vuelta». El ejemplo es el de la ficha del curso, `IMP-0042`:

```
improvement:
  id: IMP-0042
  target: skill/react-development
  detected_by: platform-manager
  domain: skills
  status: evaluating
  problem:
    description: "Baja tasa de éxito al generar componentes: el manejo de estado sale mal"
    executions: 1250
    baseline_success_rate: 0.72
    baseline_human_intervention: 0.28
  proposed_change:
    type: skill_update
    from_version: 1.0.0
    to_version: 1.1.0
    expected_success_rate: 0.90
  priority: high
  risk: low
  validation:
    regression_tests: required
    security_tests: required
    ab_test: required
    human_approval: required
  pilot:
    executions: 200
    successes: 182
  rollback:
    previous_version: 1.0.0
```

Se lee por bloques. `problem` es la **línea base** (*baseline*): sin ella no hay forma de decir si el cambio sirvió. `proposed_change` dice qué se cambia, a qué versión y qué se espera (una expectativa, no una promesa). `risk` y `priority` ordenan el trabajo. `validation` es la lista de pruebas que deben pasar antes de promover, todas marcadas como obligatorias (`ab_test` es la prueba A/B: comparar dos versiones sobre casos repartidos al azar); el capítulo 20 es la puerta que las corre. `pilot` es la evidencia que se va acumulando. Y `rollback` es lo que impide que una mejora dé miedo: la versión a la que se vuelve si algo sale mal, la misma que ya está probada.

Una mejora pasa por estados, y cada cambio de estado deja rastro en Git:

```
detected -> analyzed -> planned -> evaluating -> approved -> released -> verified -> closed
                                      |                              |
                                      v                              v
                                  discarded                      reverted
```

La mejora `IMP-0042` está en `evaluating`: ya se escribió la versión `1.1.0` del skill y se corre contra la regresión y el piloto. Pasa a `approved` solo con la aprobación humana, y a `released` cuando se publica de forma gradual. `verified` ocurre después, cuando los números de producción confirman lo que prometió el piloto. Si no, `reverted`: se vuelve a `1.0.0` y el registro conserva la historia de lo que se intentó.

*Diagrama: **Los estados de una mejora.** Una línea de ocho estados, de izquierda a derecha: detectada, analizada, planificada, en evaluación, aprobada, publicada, verificada y cerrada. Dos salidas hacia abajo: descartada (si no pasa la validación) y revertida (si la verificación no confirma lo prometido). Sobre cada tramo, quién actúa: el agente propone, el humano aprueba, el ejecutor determinista aplica y la producción verifica.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/21-mejora-continua.html#21-diagrama-3))

### Práctica (en la terminal): Valida un registro de mejora y calcula si la evidencia alcanza

Vas a escribir un registro de mejora como el de `IMP-0042` y un validador en Python que comprueba que esté completo (línea base, vuelta atrás, validaciones obligatorias) y que calcula si el piloto da evidencia de mejora. El piloto es una muestra, no la verdad: por eso el programa calcula un **intervalo de Wilson** (*Wilson score interval*) al 95 %, un rango en el que, con esa confianza, cae la tasa de éxito real. Un 91 % medido con 200 ejecuciones se lee como «probablemente entre tanto y tanto», y es el extremo inferior de ese rango el que se compara con la línea base. Necesitas Python 3 y `pip`. Crea una carpeta de trabajo y su entorno virtual:

```
# Windows
mkdir mejoras
cd mejoras
python -m venv .venv
.venv\Scripts\activate
pip install pyyaml

# macOS y Linux
mkdir mejoras
cd mejoras
python3 -m venv .venv
source .venv/bin/activate
pip install pyyaml
```

Guarda el registro de arriba como `IMP-0042.yaml` y este validador como `validar_mejora.py`:

```
# validar_mejora.py: revisa un registro de mejora y calcula si la evidencia alcanza
import math
import sys

import yaml

ESTADOS = ["detected", "analyzed", "planned", "evaluating", "approved", "released", "verified", "closed", "reverted"]
OBLIGATORIOS = ["id", "target", "detected_by", "problem", "proposed_change", "risk", "validation", "rollback"]

registro = yaml.safe_load(open(sys.argv[1], encoding="utf-8"))["improvement"]
errores = []

for campo in OBLIGATORIOS:
    if campo not in registro:
        errores.append(f"falta el campo '{campo}'")
if registro.get("status") not in ESTADOS:
    errores.append(f"estado desconocido: {registro.get('status')}")
if registro.get("problem", {}).get("baseline_success_rate") is None:
    errores.append("no hay línea base (baseline_success_rate)")
previa = registro.get("rollback", {}).get("previous_version")
if previa != registro.get("proposed_change", {}).get("from_version"):
    errores.append("la versión de vuelta atrás no es la versión actual (from_version)")
for prueba in ("regression_tests", "security_tests", "ab_test", "human_approval"):
    if registro.get("validation", {}).get(prueba) != "required":
        errores.append(f"la validación '{prueba}' no está marcada como required")

if errores:
    print("REGISTRO INCOMPLETO")
    for e in errores:
        print(" -", e)
    sys.exit(1)

base = registro["problem"]["baseline_success_rate"]
n = registro["pilot"]["executions"]
ok = registro["pilot"]["successes"]
p = ok / n

# intervalo de confianza de Wilson al 95 % para la tasa del piloto
z = 1.96
centro = (p + z * z / (2 * n)) / (1 + z * z / n)
margen = z * math.sqrt(p * (1 - p) / n + z * z / (4 * n * n)) / (1 + z * z / n)
inf, sup = centro - margen, centro + margen

print(f"{registro['id']} sobre {registro['target']}: {registro['proposed_change']['from_version']} -> {registro['proposed_change']['to_version']}")
print(f"línea base: {base:.0%}  piloto: {ok}/{n} = {p:.0%}  intervalo 95 %: {inf:.1%} a {sup:.1%}")
margen_minimo = 0.05
if inf > base + margen_minimo:
    print(f"el extremo inferior supera la base más {margen_minimo:.0%}: hay evidencia de mejora")
else:
    print("la evidencia no alcanza: falta muestra o la mejora es chica")
print("pendiente: pruebas de regresión y seguridad, A/B y aprobación humana (todas required)")
```

Córrelo y después rómpelo:

```
python validar_mejora.py IMP-0042.yaml
```

1. Cambia `successes: 182` por `successes: 148` y vuelve a correrlo.
2. Cambia `previous_version: 1.0.0` por `previous_version: 0.9.0` y vuelve a correrlo.
3. Borra la línea `baseline_success_rate` y vuelve a correrlo.

**Qué observar:** con los datos originales, el piloto da 182 de 200, 91 %, con un intervalo de confianza de 86,2 % a 94,2 %: aun el extremo inferior queda por encima del 72 % de la base más cinco puntos, y el validador dice que hay evidencia. Con 148 de 200 (74 %) el intervalo baja a 67,5 %-79,6 % y ya no la hay. Con la vuelta atrás a otra versión, o sin línea base, el validador rechaza el registro antes de mirar los números: una mejora sin camino de vuelta o sin punto de partida no es una mejora que se pueda promover. Que el piloto supere a la base tampoco prueba la causa: piloto y base son grupos de ejecuciones distintos. Por eso la validación también pide un A/B (capítulo 23).

## La cadencia: tiempo real, cada hora, diaria, semanal, mensual y trimestral

No todo se revisa con la misma frecuencia. Mirar el costo cada minuto es ruido; mirar un incidente de seguridad una vez al mes es negligencia. La plataforma fija una **cadencia** (*cadence*) por tipo de actividad:

| Frecuencia | Qué se revisa | Quién actúa |
|---|---|---|
| Tiempo real | Errores, incidentes, anomalías (la del consumo de tokens, capítulo 15) | Alertas al equipo de guardia; `platform-manager` investiga |
| Cada 5 minutos | Chequeos de salud de las piezas críticas | Monitoreo externo (capítulo 16) |
| Cada hora | Consumo y disponibilidad | `finops-manager` y `platform-manager`, solo lectura |
| Diaria | Desempeño de agentes y skills frente a su línea base | `capability-manager` |
| Semanal | Priorización de las mejoras del registro | Valeria Quintero con los cuatro dueños |
| Mensual | Costos y retorno de la inversión | Matías Ochoa |
| Trimestral | Arquitectura y tecnología: ¿sigue siendo la elección correcta? | Valeria, Irene y Rubén |
| Por evento | Evaluación de cada versión nueva y de cada regresión | La CI (capítulo 20) |

La cadencia ordena el trabajo humano. La reunión semanal no discute todos los datos: discute el registro de mejoras, ordenado por prioridad y riesgo, y decide cuáles pasan a la siguiente etapa. Lo que se mira a diario, lo mira un agente y deja un informe; el humano interviene en lo que el informe marca como decisión.

*Diagrama: **La cadencia de revisiones.** Ocho filas, de la más rápida a la más lenta: tiempo real, cada 5 minutos, cada hora, diaria, semanal, mensual, trimestral y por evento. Una barra marca cada revisión sobre un eje de tiempo logarítmico y, a la derecha, el tipo de decisión que cabe en ese intervalo: actuar, vigilar, priorizar o repensar. Las revisiones rápidas las hacen máquinas y agentes; las lentas, personas.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/21-mejora-continua.html#21-diagrama-4))

## Responsabilidades nuevas como skills de los cuatro agentes, no como ocho servicios

El documento de arquitectura que origina el curso lista ocho funciones nuevas para este plano: observabilidad, mejora continua, optimización de skills, optimización de agentes, experimentación, experiencia de usuario, confiabilidad y mejora del conocimiento. Es tentador convertir cada una en un agente o un servicio. La plataforma no lo hace, por la regla del capítulo 3 (nada entra sin necesidad demostrada) y porque cada agente nuevo es una identidad nueva con permisos que revisar (capítulo 13).

En cambio, cada función se escribe como **skill operativo** (capítulo 14) de uno de los cuatro agentes administrativos que ya existen. Un reparto posible, que es una propuesta y no una regla:

| Agente | Skills nuevos | Dueño humano |
|---|---|---|
| `platform-manager` | Correlación de observabilidad, confiabilidad (SLO e incidentes), experiencia de usuario, priorización del registro de mejoras | Rubén Aldana |
| `capability-manager` | Optimización de skills, optimización de agentes, experimentación, mejora del conocimiento | Rubén Aldana |
| `security-manager` | Revisión de cualquier mejora que toque controles, políticas o permisos; vigilancia de que ninguna mejora los debilite | Irene Castaño |
| `finops-manager` | Análisis de costos, de retorno y de anomalías | Matías Ochoa |

Dos reglas. Primera: los skills de mejora **proponen**; el cambio sigue el camino del capítulo 15 (pull request, pruebas, política, aprobación, GitOps, verificación), con el nivel de autonomía que corresponda a cada operación. Segunda: un agente que optimiza otro no puede optimizar sus propios límites ni su propia evaluación. Eso se refuerza en el capítulo 23.

## La escalera de madurez: autovigilancia, autodiagnóstico, autorreparación, autooptimización y autoevolución

Un plano de mejora no se instala de una vez. Se sube por una escalera de cinco peldaños, y cada uno exige haber construido el anterior:

1. **Autovigilancia** (*self-monitoring*): la plataforma ve su propio estado. Exige trazas correlacionadas y niveles de servicio definidos.
2. **Autodiagnóstico** (*self-diagnosing*): encuentra por sí misma la causa probable de una anomalía. Exige evaluaciones y un registro de ejecuciones (capítulo 22).
3. **Autorreparación** (*self-healing*): corrige lo preautorizado sin esperar a una persona. Exige skills operativos idempotentes, GitOps, autonomía por operación y recuperación probada.
4. **Autooptimización** (*self-optimizing*): propone y valida mejoras de rendimiento, costo y comportamiento. Exige experimentos con línea base y conjuntos reservados.
5. **Autoevolución** (*self-evolving*): desarrolla capacidades nuevas mediante cambios evaluados y gobernados. Exige contrato de comportamiento y validación independiente (capítulo 23), y un humano que aprueba.

Lo que no cambia en ningún peldaño es el borde: **ningún nivel autoriza a un agente a modificar controles de seguridad, elevar privilegios, borrar auditoría ni cambiar los criterios con que se lo evalúa**. Subir la escalera suma capacidades; los controles siguen siendo del humano y de los mecanismos deterministas (capítulos 13 y 15). «Autoevolución» suena a ciencia ficción; en la plataforma significa un pull request que un agente propuso, que se evaluó con criterios que el agente no controla y que un humano aprobó.

*Diagrama: **La escalera de madurez.** Cinco escalones de abajo hacia arriba: autovigilancia, autodiagnóstico, autorreparación, autooptimización y autoevolución. Cada escalón dice qué agrega y qué exige de los capítulos anteriores. Debajo de toda la escalera, una base ancha que no sube con los peldaños: los controles que ningún nivel puede cambiar (políticas de seguridad, permisos propios, registros de auditoría, criterios de evaluación independientes).* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/21-mejora-continua.html#21-diagrama-5))

> **Laboratorio interactivo: Madurez: sube la plataforma de nivel y mira qué capacidades exige**
>
> Marca las bases que la plataforma ya tiene y elige a qué nivel quiere llegar. Mira cuál es el nivel más alto que puede sostener de verdad y qué le falta para el que pediste. Sube el nivel objetivo sin marcar bases: la lista de lo que no cambia en ningún nivel no se mueve.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/21-mejora-continua.html#21-lab-2

## Caso: el skill de desarrollo React que pasa de 72 % a 91 % de éxito en piloto

El skill `react-development`, versión `1.0.0`, lo usa el grupo `grp-ai-piloto` para que el agente de código genere componentes. El plano de mejora lo recorre así, con los números del registro `IMP-0042` (ilustrativos: el curso no los presenta como resultado de una instalación real):

1. **Observar.** En 1.250 ejecuciones, el 72 % terminó bien (900) y el 28 % necesitó intervención humana (350). `platform-manager` lo detecta en el informe diario: es la métrica de skills peor parada del grupo.
2. **Analizar.** Revisa las 350 ejecuciones con intervención y encuentra un patrón: las instrucciones del skill no dicen cómo manejar el estado de un componente, y el agente lo resuelve de formas incompatibles. La causa no es el modelo ni una herramienta: es una instrucción que falta. El capítulo 23 organiza este análisis de causa raíz en doce casos.
3. **Planificar.** `capability-manager` propone la versión `1.1.0` del skill, con una sección nueva sobre manejo de estado, y abre `IMP-0042` con la línea base (72 %), el riesgo (bajo, porque solo cambian instrucciones) y la vuelta atrás a `1.0.0`.
4. **Ejecutar.** Un *pull request* modifica el skill. La puerta de calidad del capítulo 20 corre las pruebas funcionales, de regresión y de seguridad; la cadena del capítulo 9 lo firma.
5. **Validar.** En un piloto de 200 ejecuciones con `1.1.0`, 182 terminan bien: 91 %. La regresión no rompe nada y no aparecen hallazgos de seguridad. Un A/B contra `1.0.0` confirma que la diferencia no es de otro grupo de tareas.
6. **Aprender.** La mejora se aprueba y se publica de forma gradual. Semanas después, la verificación compara con producción. El registro guarda la lección: «las instrucciones de un skill de código deben decir cómo se maneja el estado». Otros skills de la plataforma se revisan con esa pregunta.

*Diagrama: **IMP-0042 en números.** A la izquierda, la línea base de `react-development` 1.0.0: 1.250 ejecuciones, 72 % de éxito y 28 % de intervención humana. A la derecha, el piloto de `1.1.0`: 200 ejecuciones, 91 % de éxito y 9 % de intervención. Abajo, el camino: observar, analizar, planificar, ejecutar, validar y aprender. La flecha de vuelta atrás a 1.0.0 se mantiene dibujada durante todo el camino.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/21-mejora-continua.html#21-diagrama-6))

> **En la práctica.** **Lo que Valeria pregunta en la reunión semanal.** Frente al registro, Valeria Quintero no pregunta «¿funciona?» sino cuatro cosas: ¿cuál era la línea base?, ¿qué se cambió exactamente?, ¿cómo volvemos si falla?, ¿quién lo aprobó? `IMP-0042` responde las cuatro en veinte líneas de YAML. Una mejora que no las responde no pasa a evaluación, por buena que suene. Así las mejoras dejan de ser anécdotas de quien las tuvo y pasan a ser decisiones que se pueden revisar meses después.

## El principio

**Se mejora también lo que funciona, con una línea base y una forma de volver.**

Esperar a que algo se rompa deja sin tocar todo lo que funciona a medias. El ciclo de seis etapas busca esas mejoras y las escribe en un registro con su punto de partida y su camino de regreso. La escalera de madurez suma capacidades, pero los controles de seguridad siguen siendo de las personas en cada peldaño.

## Pruébate

### Pruébate

- **¿En qué se diferencia monitorear de mejorar?**
  Respuesta: Monitorear dice qué está pasando y alerta cuando algo se rompe. Mejorar decide qué cambiar, lo prueba contra una línea base, lo publica y verifica que sirvió, incluso en lo que ya funciona.
- **¿Qué seis etapas tiene el ciclo y cuál dice si un cambio mejoró de verdad?**
  Respuesta: Observar, analizar, planificar, ejecutar, validar y aprender. La de validar: allí corren las evaluaciones, la regresión y los experimentos.
- **El skill tenía 1.250 ejecuciones con 72 % de éxito. ¿Cuántas terminaron bien y cuántas requirieron intervención?**
  Respuesta: 900 terminaron bien (72 % de 1.250) y 350 requirieron intervención (28 %).
- **¿Por qué el registro de mejoras exige una línea base y una vuelta atrás antes de evaluar?**
  Respuesta: Sin línea base no se puede decir si el cambio sirvió, y sin vuelta atrás una mejora que sale mal no tiene salida. Un registro sin esos dos campos no se acepta.
- **¿Por qué las funciones nuevas del plano son skills de los cuatro agentes y no ocho servicios?**
  Respuesta: Cada agente o servicio nuevo es una identidad con permisos que revisar y mantener; reutilizar los cuatro existentes aplica la regla de no agregar piezas sin necesidad demostrada.
- **¿Qué no puede hacer un agente en ningún nivel de la escalera de madurez?**
  Respuesta: Modificar controles de seguridad, elevar sus privilegios, borrar auditoría o cambiar los criterios con que se lo evalúa. Subir de nivel suma capacidades, no esos permisos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una publicación en sombra (*shadow deployment*) y cómo permite probar un cambio con tráfico real sin que afecte a nadie?
   Pista: busca «shadow deployment traffic mirroring».
2. ¿Qué es el tiempo medio de recuperación (*mean time to recovery*, MTTR) y por qué el programa DORA (*DevOps Research and Assessment*) lo considera una de las cuatro métricas de entrega de software?
   Pista: busca «DORA four key metrics».
3. ¿Qué es el ciclo OODA (*observe, orient, decide, act*) de John Boyd y en qué se parece y se distingue de PDCA?
   Pista: busca «OODA loop Boyd».
4. ¿Qué es la deriva de datos o de concepto (*drift*) y cómo se detecta en un sistema que usa modelos?
   Pista: busca «data drift concept drift detection».
5. ¿Qué diferencia hay entre una prueba A/B y una publicación gradual (*canary release*)?
   Pista: busca «canary release vs A/B testing».

## Para saber más

### Para saber más

- [Site Reliability Engineering](https://sre.google/sre-book/table-of-contents/) · el libro de Google sobre SRE, de lectura libre, en inglés
- [Libros de SRE de Google](https://sre.google/books/) · colección de libros públicos sobre la disciplina, en inglés
- [Promptfoo: introducción](https://www.promptfoo.dev/docs/intro/) · documentación de la herramienta que corre las evaluaciones de la validación, en inglés
