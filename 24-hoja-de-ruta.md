---
titulo: "La hoja de ruta incremental y los primeros 30 días"
curso: "Plataforma agéntica empresarial"
posicion: "Capítulo 24 de 25"
url: https://aaramirez.github.io/plataforma-agentica-empresarial/24-hoja-de-ruta.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La hoja de ruta incremental y los primeros 30 días

*Una plataforma con identidad, puerta de modelos, skills, herramientas, agentes, calidad y conocimiento no se construye de una vez. Este capítulo la ordena en nueve fases, cada una con su entrega, su agente administrativo y un criterio de salida que se puede probar, y baja la primera fase al detalle de las cuatro primeras semanas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/24-hoja-de-ruta.html.

## Nueve fases en 24 semanas, con criterio de salida en cada una

Después de veintitrés capítulos de piezas, queda la pregunta que hace cualquier dirección: ¿por dónde empezamos y cuándo veremos algo funcionando? La respuesta del curso es una hoja de ruta **incremental**: nueve fases, de la 0 a la 8, donde cada una entrega algo que se puede usar y termina con un **criterio de salida** (*exit criterion*), una condición que se puede probar para decidir si se pasa a la siguiente. Es una propuesta con un horizonte ilustrativo de 24 semanas; depende de los recursos, las aprobaciones y los sistemas que la empresa ya tenga, y no es un compromiso.

> **Imagínalo así.** Es como construir una casa por etapas habitables: primero los cimientos y el servicio de agua, luego una habitación con baño donde ya se puede dormir, después la cocina. En cada etapa alguien entra a vivir y comprueba que la llave abre, que el agua sale y que el techo no gotea. Nadie levanta el segundo piso sobre un cimiento que no se probó.

La tabla resume las nueve fases. Los nombres de los agentes administrativos de la cuarta columna son **roles**: al principio los cuatro agentes del capítulo 13 (`platform-manager`, `capability-manager`, `security-manager` y `finops-manager`) cubren varios roles a la vez, y solo cuando el volumen lo pide se separan.

| Fase | Semanas | Entrega | Agente administrativo (rol) | Criterio de salida |
|---|---|---|---|---|
| 0 Descubrimiento | 1 | Inventario, riesgos, casos piloto, línea base | Administrador humano | Aprobación de la arquitectura y de los datos |
| 1 Acceso | 2–3 | OpenCode, puerta de modelos, PostgreSQL, secretos, observabilidad, ruta de recuperación humana mínima | FinOps | Identidad, cuotas, revocación, llamada a herramientas y ruta de recuperación probadas |
| 2 Skills | 4–5 | Registro privado, CI/CD (integración y entrega continuas), firma, CLI mínimo | Gestor de capacidades | Instalación sin GitHub, actualización y reversión |
| 3 Herramientas | 6–8 | Puerta MCP (*Model Context Protocol*), broker OAuth (delegación de acceso), OPA (*Open Policy Agent*, motor de políticas) | Integración y seguridad | Aislamiento entre empleados y credenciales protegidas |
| 4 Agentes administrados | 9–11 | Registro de agentes, configuración central, LibreChat si hace falta | Gestor de agentes | Agentes versionados y asignados por rol |
| 5 Calidad y gobierno | 12–14 | Evaluaciones, sandbox reforzado, aprobaciones | Calidad y seguridad | Regresión, auditoría y reversión probadas |
| 6 Conocimiento | 15–18 | RAG (*retrieval-augmented generation*, recuperación aumentada) con ACL (*access control list*, lista de control de acceso) y memoria gobernada | Gestor de conocimiento | Recuperación autorizada y evaluada |
| 7 Automatización | 19–24 | Temporal, eventos, flujos de trabajo | Supervisor de plataforma | Idempotencia, límites y aprobaciones verificados |
| 8 Operación autónoma limitada | Posterior | Remediación acotada y recuperación endurecida | El equipo de gestión | Recuperación independiente completa y autonomía validada |

Hay tres reglas de lectura. Primera: el criterio de salida es una **prueba**, no una impresión («la revocación funciona» se demuestra revocando a alguien y viendo que su llamada falla). Segunda: cada fase suma también su agente administrativo y sus *skills* de gestión, de modo que cada servicio nuevo llega con quien lo opera. Tercera: la fase 8 no tiene semanas porque depende de que las anteriores estén sanas; la autonomía se gana con evidencia (capítulos 15 y 16).

*Diagrama: **Las nueve fases sobre 24 semanas.** Una línea de tiempo horizontal con las semanas del 1 al 24 y una barra por fase: la 0 en la semana 1; la 1 en las semanas 2 y 3; la 2, en 4 y 5; la 3, de la 6 a la 8; la 4, de la 9 a la 11; la 5, de la 12 a la 14; la 6, de la 15 a la 18; la 7, de la 19 a la 24; y la 8 al final, con borde punteado porque es posterior. Un rombo al final de cada barra marca su criterio de salida. Una franja gris en la parte inferior recuerda que los controles básicos de seguridad corren desde la semana 2.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/24-hoja-de-ruta.html#24-diagrama-1))

También conviene decir lo que la hoja de ruta **no** incluye al principio: Kubernetes, vLLM, sistemas con varios agentes, memoria persistente, una base de datos vectorial independiente, ajuste fino de modelos o un portal propio. Cada uno puede llegar, pero solo con una necesidad demostrada; antes, la plataforma se apoya en servicios que la empresa ya opera. Es la misma idea de la matriz de decisión del capítulo 3: lo simple que ya está en producción gana a lo sofisticado que habría que aprender a operar.

> **Laboratorio interactivo: Planificador de fases: mueve recursos y dependencias y mira cuándo se cumple cada criterio de salida**
>
> Cambia el tamaño del equipo, abre o cierra el trabajo en paralelo y retrasa una aprobación. El diagrama dibuja de nuevo las fases en semanas y la lectura dice cuándo termina la fase 7, cuál es la ruta crítica y si todo cabe en las 24 semanas. Los números son ilustrativos.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/24-hoja-de-ruta.html#24-lab-1

### Práctica (en la terminal): Calcula la ruta crítica de la hoja de ruta

Vas a correr un planificador pequeño que calcula en qué semana termina cada fase, con y sin un segundo equipo y con un retraso en una fase. Usa solo Python estándar (3.9 o más nuevo; el módulo `graphlib` viene incluido). No toca la red.

Guarda este programa como `fases.py`:

```
"""Planificador de fases: calcula en qué semana termina cada fase y cuál es la ruta crítica.

Uso: python fases.py [--paralelo] [--retraso FASE:SEMANAS]
Ejemplos:
  python fases.py
  python fases.py --paralelo
  python fases.py --retraso 3:2
Las duraciones son las ilustrativas del curso (24 semanas); no son una promesa.
"""
import sys
from graphlib import TopologicalSorter

# fase: (nombre, semanas, depende de)
FASES = {
    0: ("Descubrimiento", 1, []),
    1: ("Acceso", 2, [0]),
    2: ("Skills", 2, [1]),
    3: ("Herramientas", 3, [2]),
    4: ("Agentes administrados", 3, [3]),
    5: ("Calidad y gobierno", 3, [4]),
    6: ("Conocimiento", 4, [5]),
    7: ("Automatización", 6, [6]),
}
args = sys.argv[1:]
if "--paralelo" in args:
    # con un segundo equipo, herramientas corre junto a skills, y conocimiento junto a calidad y gobierno
    FASES[3] = ("Herramientas", 3, [1])
    FASES[4] = ("Agentes administrados", 3, [2, 3])
    FASES[6] = ("Conocimiento", 4, [4])
    FASES[7] = ("Automatización", 6, [5, 6])
retrasos = {}
if "--retraso" in args:
    fase, semanas = args[args.index("--retraso") + 1].split(":")
    retrasos[int(fase)] = int(semanas)

fin, inicio, viene_de = {}, {}, {}
orden = TopologicalSorter({f: d[2] for f, d in FASES.items()}).static_order()
for f in orden:
    nombre, dur, deps = FASES[f]
    previo = max(deps, key=lambda d: fin[d], default=None)
    inicio[f] = (fin[previo] if previo is not None else 0) + retrasos.get(f, 0)
    fin[f] = inicio[f] + dur
    viene_de[f] = previo

print(f"{'fase':26} {'inicia':>7} {'termina':>8}")
for f in sorted(FASES):
    print(f"{f} {FASES[f][0]:24} sem {inicio[f] + 1:>2}    sem {fin[f]:>2}")

ultima = max(fin, key=fin.get)
ruta = []
while ultima is not None:
    ruta.append(ultima)
    ultima = viene_de[ultima]
print("\nRuta crítica:", " -> ".join(str(f) for f in reversed(ruta)))
total = max(fin.values())
print(f"Fin de la fase 7: semana {total}", "(cabe en las 24 semanas)" if total <= 24 else f"({total - 24} semanas de más)")
```

Córrelo tres veces:

```
# Windows
python fases.py
python fases.py --paralelo
python fases.py --retraso 3:2

# macOS y Linux
python3 fases.py
python3 fases.py --paralelo
python3 fases.py --retraso 3:2
```

**Qué observar:** la primera corrida da las 24 semanas de la tabla, con todas las fases en la ruta crítica: cualquier retraso en una empuja el final. La segunda, con un segundo equipo, termina en la semana 19: ganar cinco semanas exige que dos equipos trabajen a la vez, no que uno trabaje más rápido, y la ruta crítica cambia de forma. La tercera retrasa dos semanas la fase 3 (por ejemplo, una aprobación de seguridad que tarda) y todo el plan termina en la semana 26, dos más que el horizonte. Prueba `--retraso 2:1` o `--retraso 6:3` y mira cuáles retrasos se propagan y cuáles se absorben cuando hay trabajo en paralelo.

## Fase 0: inventario, riesgos, casos piloto y línea base

La fase 0 dura una semana y no construye nada: **averigua con qué se cuenta**. Su producto es un inventario y una decisión. Rubén Aldana y Valeria Quintero se sientan con seguridad, infraestructura y compras, y levantan:

- **Identidad:** qué proveedor de identidad existe, si ya tiene grupos por área y cómo se dan de alta y de baja las personas (capítulo 4).
- **Nube e infraestructura:** dónde se pueden alojar la puerta de modelos y la base de datos, y con qué presupuesto.
- **Repositorios y desarrollo:** qué plataforma de código se usa y qué canalizaciones de integración continua hay.
- **Seguridad y cumplimiento:** controles de acceso, de salida a Internet, de datos personales, y las normas que obligan a la empresa.
- **Dispositivos:** qué equipos de escritorio usan los desarrolladores del piloto.
- **IA ya en uso:** qué herramientas se usan hoy, aprobadas o no. Casi siempre hay más de las que se cree.
- **Presupuesto:** el tope para modelos y para infraestructura.

Con eso, el equipo elige **de 5 a 10 desarrolladores** como grupo piloto (el ejemplo tiene ocho, el grupo `grp-ai-piloto`), define los casos de uso que van a probar y fija una **línea base** (*baseline*): cuánto tardan hoy en una revisión de arquitectura, en escribir pruebas o en documentar. Sin ese punto de partida, no se podrá demostrar mejora ni hablar de valor (capítulo 18). También se abre el repositorio privado `enterprise-ai-platform` con sus primeros ADR, los registros de decisión del capítulo 3.

El criterio de salida es una aprobación: la dirección de TI y seguridad aprueban la arquitectura de referencia y el tratamiento de los datos. Sin ese visto bueno, seguir es construir sobre una promesa.

### Práctica (en la terminal): Crea el repositorio de la plataforma y sus primeros ADR

Vas a crear el esqueleto del repositorio `enterprise-ai-platform` con la estructura del capítulo 8, dos ADR (el 0001, repositorio existente, y el 0003, la puerta única de modelos) y un commit inicial. Necesitas Python 3.9 o más nuevo y Git instalado. No se publica nada: todo queda en tu computadora.

Guarda este programa como `crear_repo.py`:

```
"""Crea el esqueleto del repositorio privado de la plataforma y el primer ADR (semana 1).

Uso: python crear_repo.py
Deja la carpeta enterprise-ai-platform con la estructura del capítulo 8, dos ADR de ejemplo (0001 y 0003) y un commit inicial.
"""
import subprocess
from pathlib import Path

RAIZ = Path("enterprise-ai-platform")
CARPETAS = [
    "architecture/adr", "architecture/diagrams", "infrastructure", "registries", "policies",
    "business/agents", "business/skills", "business/tools",
    "management/agents", "management/skills", "management/workflows", "management/evaluations",
    "evaluations", "recovery", "documentation", "roadmap",
]
for c in CARPETAS:
    (RAIZ / c).mkdir(parents=True, exist_ok=True)
    (RAIZ / c / ".gitkeep").touch()

(RAIZ / "architecture/adr/0003-litellm-puerta-unica-de-modelos.md").write_text("""# ADR 0003: LiteLLM como puerta única de modelos

- Estado: propuesta
- Fecha: 2026-12-14
- Decide: Valeria Quintero (dueña de la plataforma)

## Contexto
Cada área llama hoy a los modelos por su cuenta: no hay cuotas, ni auditoría, ni forma de revocar una clave.

## Decisión
Todo acceso a modelos pasa por una sola puerta (LiteLLM, en el ejemplo), compatible con la API de OpenAI, con claves por persona y presupuesto.

## Consecuencias
Un punto único de control, y también un componente crítico que hay que operar y respaldar.

## Alternativas descartadas
Cada equipo con su proveedor y su clave compartida.
""", encoding="utf-8")
(RAIZ / "architecture/adr/0001-repositorio-privado-existente.md").write_text("# ADR 0001: usar el repositorio privado que la empresa ya tiene\n\n- Estado: aceptada\n- Decide: Valeria Quintero\n\n## Decisión\nLa plataforma vive en el repositorio privado existente: no se paga ni se opera otro.\n", encoding="utf-8")
(RAIZ / "roadmap/primeros-30-dias.md").write_text("- [ ] Semana 1: inventario\n- [ ] Semana 2: puerta de modelos\n", encoding="utf-8")
(RAIZ / ".gitignore").write_text(".env\n*.key\nbackups/\n", encoding="utf-8")

subprocess.run(["git", "init", "-q"], cwd=RAIZ, check=True)
subprocess.run(["git", "add", "."], cwd=RAIZ, check=True)
subprocess.run(["git", "-c", "user.name=Rubén Aldana", "-c", "user.email=raldana@empresa.ejemplo",
                "commit", "-q", "-m", "Esqueleto del repositorio y ADR 0001 y 0003"], cwd=RAIZ, check=True)
print("Listo:", RAIZ.resolve())
for p in sorted(RAIZ.rglob("*")):
    if ".git" not in p.parts and p.is_file() and p.name != ".gitkeep":
        print(" ", p.relative_to(RAIZ))
```

Córrelo y mira el historial:

```
# Windows
python crear_repo.py
git -C enterprise-ai-platform log --oneline

# macOS y Linux
python3 crear_repo.py
git -C enterprise-ai-platform log --oneline
```

**Qué observar:** la estructura de carpetas ya separa lo de negocio (`business/`), lo de administración (`management/`), las políticas, las evaluaciones y la recuperación, y el `.gitignore` deja afuera claves y respaldos: en Git se guardan referencias y configuración, nunca secretos ni copias de datos. El ADR sigue el formato contexto, decisión, consecuencias y alternativas; escribe el que falta, el 0002 (qué proveedor de identidad se usará; el curso lo numera así en el capítulo 3) y mira cómo el historial cuenta por qué la plataforma es como es. Si Git se queja de que no tiene identidad, ya la recibe por parámetro, pero en tu máquina conviene configurar la tuya.

## Fases 1 a 3: acceso, skills y herramientas

Las tres primeras fases construyen lo que el primer empleado necesita para trabajar: entrar, recibir capacidades y usar sistemas de la empresa.

**Fase 1: acceso (semanas 2 y 3).** Se instalan OpenCode como cliente de los desarrolladores, la puerta de modelos (LiteLLM, en el ejemplo) con PostgreSQL detrás, la integración con la bóveda de secretos y una primera capa de observabilidad. Tras el simulacro de la semana tres (capítulo 2), también entra una **ruta de recuperación humana mínima**: acceso de emergencia (*break-glass*) a la puerta de modelos y el procedimiento escrito para reiniciarla sin ayuda de ningún agente; la fase 8 la endurece (capítulo 16). La entrega son los tres alias `enterprise-fast`, `enterprise-code` y `enterprise-reasoning` con claves individuales y presupuestos por grupo (capítulos 4 a 7). Su agente administrativo es el de FinOps, que mide consumo desde el primer día (en solo lectura, desde la semana 3). El criterio de salida junta cinco pruebas: un empleado entra con su identidad; una cuota excedida corta el uso; la revocación de una persona le quita el acceso a todo a la vez (el caso de la baja de Horacio Benítez, el contratista del piloto); la llamada a herramientas funciona de punta a punta; y un humano restablece la puerta de modelos apagada en el entorno de pruebas usando solo la ruta de recuperación.

**Fase 2: skills (semanas 4 y 5).** Se monta el registro privado de skills, la cadena de integración y entrega continua con firma y un CLI mínimo (`empresa-ai skills list`, `empresa-ai sync`). Entra el gestor de capacidades como agente administrativo. El criterio de salida es que un empleado **instala un skill sin pasar por GitHub**, lo actualiza y puede volver a la versión anterior. Los primeros cinco skills del ejemplo son `corporate-coding-standards`, `architecture-review`, `code-review`, `unit-testing` y `technical-documentation` (capítulo 9). La lista completa que se prioriza incluye también `react-development`, `typescript-development`, `security-review`, `git-workflow` y `pull-request-generation`, y se eligen cinco según las necesidades reales del piloto.

**Fase 3: herramientas (semanas 6 a 8).** Aparece la puerta MCP de negocio con el broker de OAuth y las políticas en OPA (capítulo 10). Los agentes de integración y de seguridad la acompañan. El criterio de salida mira lo que más duele si falla: **aislamiento entre empleados** (Adrián no ve los datos que Celia sí ve) y **credenciales protegidas** (ninguna llega al modelo ni a los registros).

*Diagrama: **Lo que cada fase añade a la plataforma.** Una pila de capas que crece de abajo hacia arriba, con la fase que la agrega. Abajo, la identidad, la puerta de modelos y la ruta de recuperación humana mínima (fase 1); encima, el registro de skills y el CLI (fase 2); luego, la puerta MCP con OPA y el broker OAuth (fase 3); después, el registro de agentes y la configuración central (fase 4); las evaluaciones y las aprobaciones (fase 5); el conocimiento con ACL (fase 6); y arriba, los flujos de trabajo y la operación autónoma limitada (fases 7 y 8). A la derecha, para cada capa, el criterio de salida en una línea y el agente administrativo que la acompaña.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/24-hoja-de-ruta.html#24-diagrama-2))

## Fases 4 a 6: agentes administrados, calidad y gobierno, y conocimiento

Con acceso, skills y herramientas, la plataforma ya sirve para trabajar. Las fases 4 a 6 la hacen confiable.

**Fase 4: agentes administrados (semanas 9 a 11).** Se crea el registro de agentes y la configuración central: el manifiesto del capítulo 11, con modelo, skills, herramientas y límites por agente. Si el centro de atención necesita una interfaz de chat, entra LibreChat con `agente-atencion`. Un gestor de agentes acompaña la fase. El criterio de salida: los agentes están **versionados y asignados por rol**, y un cambio de versión llega a quien corresponde sin tocar equipos uno por uno.

**Fase 5: calidad y gobierno (semanas 12 a 14).** Llegan las evaluaciones versionadas del capítulo 20, el sandbox reforzado y los flujos de aprobación del capítulo 15. Seguridad y calidad lideran. El criterio de salida es el trío que sostiene la confianza: **regresión, auditoría y reversión probadas**. Se hace un cambio malo a propósito y se comprueba que la evaluación lo detecta, que el registro de auditoría cuenta qué pasó y que la reversión lo deshace.

**Fase 6: conocimiento (semanas 15 a 18).** Se agrega la recuperación con listas de control de acceso (RAG con ACL) y la memoria gobernada del capítulo 12. El criterio de salida es que la **recuperación sea autorizada y esté evaluada**: un agente solo trae documentos que la persona que lo usa puede ver, y se mide si trae los correctos.

El orden no es capricho. Los agentes antes que las evaluaciones permiten tener qué evaluar; las evaluaciones antes que el conocimiento permiten saber si el conocimiento ayuda o confunde. Y ninguna de las tres se adelanta a las puertas de las fases 1 a 3, porque agentes sin identidad, cuotas ni autorización por llamada son el problema que la plataforma venía a resolver.

## Fases 7 y 8: automatización y operación autónoma limitada

**Fase 7: automatización (semanas 19 a 24).** Con las piezas anteriores estables, se agregan el motor de flujos de trabajo (Temporal, en el ejemplo), los eventos y los procesos de varios pasos (capítulo 19). El supervisor de plataforma acompaña la fase. El criterio de salida son tres propiedades verificadas: **idempotencia** (repetir un paso no duplica el efecto), **límites** (de tiempo, de gasto y de reintentos) y **aprobaciones** (los pasos de riesgo esperan a una persona).

**Fase 8: operación autónoma limitada (posterior).** Los agentes administrativos asumen **remediaciones acotadas**: reiniciar un servicio concreto, volver a una versión que ya demostró ser buena, rotar una credencial según un procedimiento. No tiene semanas porque su requisito es histórico: meses de operación sana de las fases anteriores. El criterio de salida combina dos cosas que el capítulo 16 trató a fondo: **la recuperación independiente funciona** (un humano puede reconstruir la plataforma sin usar los agentes) y **la autonomía está validada** (cada operación autónoma tiene su prueba, su límite y su *kill switch*).

La disciplina que une las fases es la misma: la **autonomía se amplía con evidencia, nunca por defecto**. Una fase que aún no cumple su criterio de salida no se cierra porque falte tiempo, y la fase 8 puede no llegar a alcanzarse en algunas operaciones. Eso no es un fracaso: es el sistema funcionando como se diseñó.

## Los primeros 30 días, semana a semana

Las cuatro primeras semanas cubren la fase 0, la fase 1 completa y el arranque de la fase 2, y apuntan a un solo resultado: el **primer hito**. Un empleado inicia sesión, recibe los modelos autorizados, instala un skill sin pasar por GitHub, ejecuta una tarea real y deja auditoría; un agente administrativo de solo lectura analiza el consumo y propone mejoras; y un administrador puede revocar el acceso y revertir cambios. Ese flujo demuestra valor sin esperar a que exista toda la plataforma.

- **Semana 1: descubrir.** Inventariar identidad, nube, repositorios, seguridad, dispositivos, IA aprobada, infraestructura, presupuesto y cumplimiento. Elegir de 5 a 10 desarrolladores, casos de uso y métricas base. Crear el repositorio privado y los primeros ADR.
- **Semana 2: la puerta.** Desplegar la puerta de modelos y PostgreSQL, integrar los secretos, configurar los modelos autorizados y las credenciales individuales. Configurar OpenCode y probar la llamada a herramientas.
- **Semana 3: los controles.** Observabilidad, cuotas, revocación, privacidad, controles de red y *onboarding* de los primeros usuarios. Se escribe y se prueba la ruta de recuperación humana mínima. Se crea el agente de FinOps de solo lectura y se mide su resultado.
- **Semana 4: arranque de la fase 2.** Evaluar el registro de skills y sus alternativas; crear cinco skills, validarlos, firmarlos y distribuirlos sin GitHub. Preparar la **demostración integral**.

Al cierre del mes, Valeria presenta la demostración con Adrián Cuéllar como protagonista: entra con su usuario, ve sus tres modelos, instala `architecture-review` versión `1.2.0`, hace una revisión real de un servicio y deja auditoría. `finops-manager`, en solo lectura, muestra el consumo del piloto y propone un ajuste de presupuesto que Matías Ochoa revisa. Rubén revoca el acceso de Horacio y muestra que sus llamadas fallan. Con eso, la dirección decide, en esa demostración y una sola vez, si se continúa con la fase 2 (la semana 4 ya arrancó con el registro de skills) con datos y no con entusiasmo.

*Diagrama: **Los primeros 30 días como cuatro etapas.** Cuatro columnas, una por semana, con tarjetas de lo que se hace en cada una. La semana 1 (descubrir) termina en un inventario y un repositorio. La semana 2 (la puerta) termina en tres alias con claves individuales. La semana 3 (los controles, con el agente FinOps de solo lectura y la ruta de recuperación humana) termina en cuotas, revocación y recuperación probadas. La semana 4 (arranque de la fase 2: skills) termina en la demostración integral. Una línea de tiempo en la parte inferior marca el primer hito, y una flecha final muestra la decisión sobre la siguiente fase.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/24-hoja-de-ruta.html#24-diagrama-3))

> **Laboratorio interactivo: ¿Se puede pasar de fase? Marca lo que ya funciona y mira qué falta para salir de la fase actual**
>
> Elige la fase en la que está la empresa y marca los criterios que ya se demostraron. La lectura dice si se puede avanzar, qué prueba falta y por qué esa prueba no es opcional. Sirve para practicar la conversación de «¿ya podemos pasar a la siguiente?».
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/24-hoja-de-ruta.html#24-lab-2

## Lo que no se posterga: los controles básicos de seguridad

Existe una tentación comprensible: «primero que funcione y después lo aseguramos». La hoja de ruta lo prohíbe de forma expresa: **no se posponen los controles básicos de seguridad hasta la fase 5**. Si el piloto del mes uno corre sin identidad individual, sin presupuesto o sin registro de auditoría, el costo de arreglarlo después es mayor, y hay una probabilidad real de que un hábito inseguro ya se haya vuelto la forma normal de trabajar.

Estos controles entran en la fase en la que nace el componente que protegen:

- **Fase 1:** identidad individual y SSO (*single sign-on*, inicio de sesión único), grupos, claves por persona, cuotas y presupuestos, revocación probada, secretos en la bóveda y nunca en archivos, auditoría desde la primera llamada y una ruta de recuperación humana mínima.
- **Fase 3:** autorización del lado del servidor en cada llamada a una herramienta, credenciales delegadas o restringidas y aislamiento entre empleados. La puerta de administración separada de la de negocio (capítulo 13).
- **Antes de dar autonomía a un agente:** sandbox, control de salida a Internet, detección de datos personales y un *kill switch* (capítulos 16 y 17).

Lo que sí se difiere es la sofisticación: el sandbox reforzado, las evaluaciones completas o la gobernanza del conocimiento llegan en sus fases. La regla de decisión es sencilla: un control que impide que un error afecte a otras personas o a la empresa (identidad, cuotas, autorización, auditoría) es **básico**; uno que mejora la calidad o la eficiencia puede esperar.

*Diagrama: **Qué control entra en qué fase.** Una matriz con las fases 0 a 8 en las columnas y nueve controles en las filas: identidad individual, presupuesto y cuotas, secretos en bóveda, auditoría, ruta de recuperación humana, autorización por llamada, aislamiento entre empleados, sandbox y egreso, y kill switch. Un círculo sólido marca la fase en que el control debe estar operando y un círculo punteado, la fase en que se endurece. La franja amarilla de la izquierda, hasta la fase 3, muestra que los controles que protegen a otras personas no esperan a la fase 5.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/24-hoja-de-ruta.html#24-diagrama-4))

> **Un caso real.** Un escenario ilustrativo (no un caso medido) es el piloto que «funcionó tan bien» que se volvió producción sin pasar por seguridad: claves compartidas en un canal de chat, un presupuesto que nadie mide y una herramienta con acceso de lectura a todo el CRM porque «era más rápido». Cuando llega la revisión, hay que rehacer el piloto con identidad y permisos reales, y los usuarios que ya se acostumbraron perciben el cambio como un retroceso. La alternativa, que cuesta una semana de demostración menos vistosa, es no dejar salir ningún piloto sin identidad individual y presupuesto: el paso a producción después es mucho más corto.

> **En la práctica.** **La decisión de la dueña de la plataforma.** Valeria no pide que todo esté terminado: pide que cada fase termine con una prueba. En la reunión de cierre de la semana 4, Irene Castaño pregunta cuándo se activa el sandbox reforzado, y Valeria responde que en la fase 5, pero que hoy ya está activo lo básico: cuotas, revocación, autorización y auditoría. Rubén Aldana lleva a la reunión el registro de la prueba de revocación de la baja de Horacio. Matías Ochoa muestra el consumo del piloto con el presupuesto de 50 USD por persona de `grp-ai-piloto`. Con esas tres evidencias, la dirección aprueba continuar con la fase 2.

## El principio

**Cada fase entrega valor y tiene un criterio de salida que se puede probar.**

Una hoja de ruta no es una promesa de fechas: es un orden en el que cada paso deja algo usable y una prueba que dice si se puede seguir. Así la dirección decide con evidencia, y los controles que protegen a otras personas llegan antes que las funciones vistosas.

## Pruébate

### Pruébate

- **¿Qué diferencia a un criterio de salida de una impresión?**
  Respuesta: El criterio se demuestra con una prueba: por ejemplo, revocar a una persona y comprobar que sus llamadas fallan. Una impresión («creemos que funciona») no se puede repetir ni auditar.
- **¿Por qué la fase 8 no tiene semanas?**
  Respuesta: Porque depende de meses de operación sana de las fases anteriores y de que la autonomía de cada operación esté validada con evidencia; no se calendariza, se gana.
- **Con un segundo equipo, la hoja de ruta del ejemplo se acorta de 24 a 19 semanas. ¿Qué lo hace posible?**
  Respuesta: Que algunas fases no dependen una de otra y se ejecutan en paralelo (herramientas junto a skills, conocimiento junto a calidad y gobierno). Más gente en la misma fase no acorta lo que depende del anterior.
- **¿Qué controles no esperan a la fase 5?**
  Respuesta: Los que impiden que un error afecte a otras personas o a la empresa: identidad individual, cuotas, secretos, autorización por llamada, aislamiento, auditoría y una ruta de recuperación humana mínima.
- **¿Qué hace falta para decidir pasar de la fase 1 a la 2?**
  Respuesta: Haber demostrado las cinco pruebas: identidad, cuotas, revocación, llamada a herramientas y ruta de recuperación humana funcionando.
- **¿Qué cosas no se introducen sin una necesidad demostrada?**
  Respuesta: Kubernetes, vLLM, sistemas con varios agentes, memoria persistente, base de datos vectorial independiente, ajuste fino de modelos y un portal propio.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se calcula la holgura (*float*) de las actividades que no están en la ruta crítica y qué riesgo aparece cuando dos rutas quedan casi igual de largas?
   Pista: busca «critical path method float slack».
2. ¿Qué es el pensamiento de «plataforma como producto» (*platform as a product*) y en qué se diferencia de un proyecto con fecha de fin?
   Pista: busca «platform as a product CNCF».
3. ¿Cómo se diseña una demostración integral que sirva para decidir y no solo para mostrar?
   Pista: busca «demo day exit criteria».
4. ¿Cuándo conviene Kubernetes para una plataforma como ésta y cuándo es un costo innecesario?
   Pista: busca «when not to use Kubernetes».
5. ¿Qué sesgos distorsionan la medición de una línea base (*baseline*) de productividad (por ejemplo, medir solo a los voluntarios o en una semana atípica) y cómo se reducen?
   Pista: busca «developer productivity baseline measurement pitfalls».

## Para saber más

### Para saber más

- [CNCF Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/) · qué es una plataforma interna y cómo se gestiona como producto, en inglés
- [DORA](https://dora.dev/) · investigación sobre prácticas y métricas de entrega de software, en inglés
- [Architecture decision records](https://adr.github.io/) · formatos y herramientas para los ADR, en inglés
- [Team Topologies](https://teamtopologies.com/key-concepts) · cómo organizar equipos de plataforma, en inglés
