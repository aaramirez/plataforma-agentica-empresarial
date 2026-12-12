---
titulo: "El plano de control: los registros"
curso: "Plataforma agéntica empresarial"
posicion: "Capítulo 08 de 25"
url: https://aaramirez.github.io/plataforma-agentica-empresarial/08-plano-de-control.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El plano de control: los registros

*Una plataforma con cientos de skills, herramientas y agentes necesita saber, en un solo lugar, qué existe, quién lo cuida, en qué versión está y quién lo usa. Este capítulo construye esa memoria: ocho registros, guardados como archivos en Git y consultables en una base de datos, y la pregunta que más vale responder antes de tocar algo: ¿a quién le rompo el día?*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/08-plano-de-control.html.

## Qué guarda cada registro y quién es su dueño

Los capítulos anteriores dejaron a la empresa ficticia con una identidad para cada empleado (capítulo 4), una puerta de modelos con claves virtuales (capítulo 5), credenciales que no salen de la bóveda (capítulo 6) y clientes que se conectan a todo eso (capítulo 7). Falta una pieza: nadie puede contestar todavía, de memoria, preguntas como «¿qué skills tiene instalados el centro de atención?», «¿quién responde por esta herramienta?» o «¿qué se rompe si apago este modelo?».

Esa memoria es el **plano de control** (*control plane*), el que el capítulo 2 ubicó entre la administración y el trabajo: **registros** (*registries*) y políticas que dicen qué existe y quién lo usa. Este capítulo trata de los registros; las políticas que deciden cada llamada son del capítulo 10.

> **Imagínalo así.** Una biblioteca grande no funciona solo con libros: funciona con su catálogo. El catálogo no es un libro, pero sin él nadie sabe qué hay, en qué edición, en qué estante, quién lo tiene prestado ni qué obra se queda coja si se pierde el tomo dos. Los registros son el catálogo de la plataforma: no hacen el trabajo, pero sin ellos nadie sabe qué trabajo existe.

La plataforma lleva **ocho registros**. Cada uno responde una pregunta distinta, y todos comparten la misma forma: un identificador, una versión, un dueño humano, un estado y un historial.

| Registro | Qué guarda | Dueño típico | Ejemplo de la empresa ficticia |
|---|---|---|---|
| Modelos (*Model*) | Alias autorizados, costo, capacidades, estado | Plataforma | `enterprise-code` |
| Skills (*Skill*) | Procedimientos reutilizables y sus versiones | Autor del skill | `architecture-review` 1.2.0 |
| Herramientas (*Tool*) | Acciones, autenticación, permisos y esquemas | Plataforma y seguridad | `ticket_search` |
| Agentes (*Agent*) | Composición de modelo, skills, herramientas y límites | Responsable del agente | `agente-atencion` 1.2.0 |
| Conocimiento (*Knowledge*) | Fuentes, propietarios, listas de control de acceso (*access control list*, ACL) y clasificación | Dueño de los datos | `kb-manuales-atencion` |
| Casos de uso (*Use Case*) | Problema, dueño, riesgo, frecuencia, beneficio e indicador de desempeño (KPI) | El área que lo pide | `UC-003` |
| Flujos (*Workflow*) | Procesos, disparadores, aprobaciones e idempotencia | Plataforma | `wf-onboarding-empleado` |
| Evaluaciones (*Evaluation*) | Conjuntos de datos, pruebas y criterios de aceptación | Dueño del skill o del agente | `eval-ticket-triage` v3 |

*Diagrama: **Los ocho registros.** Arriba, lo que se ejecuta: modelos (azul), skills (morado), herramientas (ámbar) y agentes (rosa). Abajo, lo que los rodea y los justifica: conocimiento (verde), casos de uso (anaranjado), flujos (azul) y evaluaciones (verde). Cada tarjeta dice quién es el dueño y trae un ejemplo de la empresa ficticia. Abajo del todo, lo que comparten: identificador, versión, dueño humano, estado e historial.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/08-plano-de-control.html#08-diagrama-1))

Dos reglas sostienen todo el plano. La primera es la del patrón del capítulo: **si no está en un registro, no existe para la plataforma**. Una herramienta que alguien levantó por su cuenta no recibe tráfico de la puerta MCP (*Model Context Protocol*, protocolo de contexto de modelo); un skill que no está registrado no se instala con el CLI (*command-line interface*, interfaz de línea de comandos) corporativo. La segunda es que **cada entrada tiene un dueño humano**: una persona con nombre, no un equipo anónimo ni un agente. Los agentes ayudan a mantener los registros, pero la responsabilidad no se delega en ellos (capítulo 25).

Hay un matiz de vocabulario. Los registros no son los artefactos: el skill `architecture-review` es un directorio con instrucciones y scripts (capítulo 9), y su **entrada de registro** es una ficha corta que dice «esta versión existe, la cuida Rubén, está activa, usa estas herramientas, la reciben estos grupos». El registro apunta al artefacto, no lo reemplaza.

## El registro de casos de uso: problema, dueño, riesgo, frecuencia, beneficio y KPI

De los ocho, el de casos de uso es el único que no describe una pieza técnica. Describe **para qué** existe todo lo demás. Un **caso de uso** (*use case*) es un problema concreto de un área que se quiere resolver con IA; su ficha impide que la plataforma se llene de agentes sin dueño y sin objetivo.

La ficha es corta a propósito. Seis campos que alguien del área puede llenar en diez minutos y que la plataforma puede consultar:

```
id: UC-003
titulo: Atención con base de conocimiento
problema: Los agentes del centro de atención buscan a mano en manuales y políticas
dueno: cbastidas            # Celia Bastidas, supervisora del centro de atención
riesgo: medio               # toca datos de clientes; no ejecuta acciones irreversibles
frecuencia: 40000 contactos/mes
beneficio_esperado: 30 segundos menos por contacto (ilustrativo)
kpi: tiempo medio de atención, y satisfacción de la persona atendida
agente: agente-atencion@1.2.0
estado: en-produccion
```

Cada campo cumple un papel. El **dueño** responde por el resultado de negocio. El **riesgo** decide cuánta evaluación y cuánta aprobación pide el agente (capítulos 17 y 20). La **frecuencia** dimensiona el costo: no es lo mismo una tarea que corre cuarenta mil veces al mes que una que corre cuatro. El **beneficio** y el **KPI** (*key performance indicator*, indicador clave de desempeño) permiten, meses después, comprobar si valió la pena.

Una advertencia sobre el beneficio, que el capítulo 18 desarrolla: los 30 segundos de este ejemplo son una hipótesis ilustrativa, y cuarenta mil contactos por treinta segundos dan unas 333 horas mensuales. Son horas **recuperadas** y no dinero **ahorrado**: solo se vuelven ahorro si la empresa hace algo distinto con ellas. La ficha guarda la hipótesis; la medición la corrige.

Para elegir qué casos merecen entrar, cómo se prioriza y cómo se arma el caso de negocio, el curso [IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/temario.html) es el dueño del tema. Aquí solo importa que, una vez elegido, el caso queda registrado y enlazado con el agente que lo resuelve.

## Registros como entidades en PostgreSQL y artefactos en Git, no ocho bases distintas

Ocho registros no significan ocho bases de datos ni ocho productos. Sería la forma más rápida de tener ocho sistemas desactualizados entre sí. La propuesta es dividir el trabajo en dos mitades:

- **Git guarda la verdad.** Cada entidad y cada versión es un archivo en el repositorio privado de la plataforma (`enterprise-ai-platform`). Cambiarla es un *pull request*: queda quién, cuándo, por qué y quién lo aprobó. Es el mismo principio de «como código» del capítulo 1, aplicado a los registros.
- **PostgreSQL guarda el índice.** Una base relacional, que la plataforma ya necesita para LiteLLM (capítulo 5), guarda una copia consultable: una tabla de entidades, otra de dependencias, otra de asignaciones por grupo. Responde en milisegundos preguntas que en Git serían una búsqueda en miles de archivos.

La dirección del flujo es única: **de Git a la base, nunca al revés**. La cadena de integración continua (*continuous integration*, CI) valida el archivo, comprueba que sus dependencias existan y, al aprobarse el *merge*, sincroniza el índice. Nadie edita la base a mano. Si se pierde, se reconstruye leyendo Git, lo cual también la hace parte sencilla del plan de recuperación (capítulo 16).

*Diagrama: **Una fuente de verdad y un índice.** A la izquierda, Git con un archivo por entidad y versión. En el centro, la cadena de CI: valida el esquema, revisa dueño y estado, comprueba que las dependencias existan, evalúa y firma, y sincroniza. A la derecha, PostgreSQL con las tres tablas del índice. Abajo, quienes lo consultan: la puerta MCP, el CLI `empresa-ai`, el panel de impacto y la auditoría. Las flechas punteadas son de solo lectura; nadie escribe en la base por fuera de la CI.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/08-plano-de-control.html#08-diagrama-2))

*Diagrama: **Del pull request al índice.** Cinco participantes de izquierda a derecha: el autor de la ficha, Git, la cadena de CI, la persona que aprueba y PostgreSQL. El autor abre un *pull request* (①); Git dispara la cadena (②), que lee la ficha y sus dependencias (③) y valida esquema, dueño, secretos, dependencias y evaluaciones (④). Después pide la aprobación a una persona (⑤), que la da y fusiona el cambio, el *merge* (⑥); Git dispara entonces la firma con la huella (*digest*) del contenido (⑦) y la cadena sincroniza el índice (⑧) y avisa al autor (⑨). A la derecha, las cuatro fases. Solo el paso ⑧ escribe en PostgreSQL, siempre de Git hacia la base. El tiempo corre hacia abajo.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/08-plano-de-control.html#08-diagrama-6))

Una entrada de registro de un skill, tal como viviría en Git, es corta. Es un **formato corporativo propuesto, no un estándar**: el estándar abierto para skills define el directorio y el archivo `SKILL.md` (capítulo 9), y esta ficha es lo que la empresa le añade para gobernarlo.

```
registro: skill
id: architecture-review
version: 1.2.0
estado: activa              # borrador | evaluada | activa | obsoleta | retirada
dueno: raldana
descripcion: Revisión de arquitectura con evidencias y limitaciones
usa_herramientas: [ticket_search, knowledge_search, repository_read, document_create]
asignada_a: [grp-ai-piloto]
evaluacion: eval-architecture-review@v3
artefacto:
  ruta: business/skills/architecture-review/
  digest: sha256:9f2c…e41a   # se calcula en la CI; el capítulo 9 lo firma
```

Líneas que importan. `estado` es el ciclo de vida de la versión (sección siguiente). `usa_herramientas` es una dependencia declarada: es lo que alimenta el grafo de impacto y lo que la CI usa para verificar que cada herramienta exista y esté activa. `asignada_a` dice qué grupos corporativos reciben el skill, y es un dato **aparte** del estado: una versión puede estar activa y no asignada a nadie todavía. `digest` es la huella criptográfica del contenido; en el capítulo 9 es lo que se firma y verifica.

Por qué PostgreSQL y no otra base: la plataforma ya lo necesita, es relacional (las dependencias son relaciones), tiene consultas recursivas para recorrer grafos y se respalda con herramientas convencionales. Si la empresa ya tiene otra base relacional con respaldo probado, es una alternativa razonable; lo importante es que sea una sola.

## Versionar, asignar por grupo, actualizar, retirar y volver atrás (*rollback*)

Cada entidad tiene versiones, y cada versión tiene un **estado**. El camino normal es un ciclo corto:

1. **Borrador**: la versión existe en una rama de Git; todavía no se instala ni se asigna.
2. **Evaluada**: pasó las puertas de la cadena (estructura, secretos, evaluaciones, aprobación). Puede asignarse a un grupo de prueba.
3. **Activa**: está asignada a los grupos que la deben recibir.
4. **Obsoleta**: existe una versión nueva; esta sigue funcionando, pero con fecha de retiro anunciada.
5. **Retirada**: ya no se instala ni se asigna. Se conserva en el registro, solo que fuera de circulación.

*Diagrama: **El ciclo de vida de una versión.** Arriba, los cinco estados y lo que mueve a la versión de uno al siguiente: un *pull request*, una aprobación, una versión nueva que la reemplaza y, al final, la ausencia de dependientes. La flecha naranja es la vuelta atrás: la versión anterior, que sigue en el registro, vuelve a ser la activa. Abajo, tres versiones de `react-development` conviven con estados y grupos distintos.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/08-plano-de-control.html#08-diagrama-3))

La **asignación por grupo** es lo que hace potente al registro. Un empleado no recibe «el skill X»: pertenece a un grupo corporativo que viene de la identidad (capítulo 4), y el registro dice qué versión de cada skill, herramienta y agente le toca a ese grupo. Cuando una persona cambia de área, su grupo cambia y lo que recibe cambia con él, sin que nadie instale ni desinstale nada a mano. Desplegar una versión nueva a todos al mismo tiempo es una apuesta; asignarla primero a un grupo pequeño es un experimento. El ejemplo de la empresa: `react-development` 1.0.0 está activa para el grupo piloto, mientras la 1.1.0 espera evaluación (el capítulo 21 cuenta cómo esa versión mejora el éxito de 72 % a 91 %).

Dos reglas hacen seguras las **actualizaciones**. La primera: las versiones se numeran con el esquema de **versionado semántico** (*semantic versioning*, `MAYOR.MENOR.PARCHE`), de modo que el número comunica el riesgo: un cambio de parche no debería cambiar el comportamiento visible, uno menor agrega capacidad y uno mayor puede romper a quien depende. La segunda: **las versiones no se reescriben**. `architecture-review` 1.2.0 es siempre el mismo contenido, con el mismo digest; un arreglo es la 1.2.1. Si alguien pudiera editar la 1.2.0 en el sitio, ninguna firma ni ninguna auditoría valdría nada.

De ahí sale el **retiro ordenado**. Una versión no se borra: pasa a «obsoleta» con una fecha, se avisa a los dueños de lo que depende de ella y solo pasa a «retirada» cuando la consulta de dependientes (siguiente sección) devuelve cero, o cuando el dueño del caso acepta el corte por escrito. Y la **vuelta atrás** (*rollback*) deja de ser un acto heroico: como la versión anterior sigue en el registro, volver es reasignar el grupo a la versión previa, con el mismo camino de pull request y aprobación que cualquier otro cambio (capítulo 15). La anomalía de tokens de `agente-atencion` 1.3.0 se resuelve así: el humano aprueba volver a la 1.2.0 y el flujo GitOps (*GitOps*: operar con Git como fuente de verdad, de modo que un cambio aprobado en el repositorio se aplica solo; capítulo 15) lo aplica.

## Dependencias y usuarios afectados por un cambio

Una pieza casi nunca vive sola. Un agente declara un modelo, unos skills y una fuente de conocimiento; cada skill declara las herramientas que usa; cada herramienta vive en la puerta MCP. Las entradas de registro guardan esas relaciones, y juntas forman un **grafo de dependencias** (*dependency graph*): cajas conectadas por flechas del tipo «necesita a».

*Diagrama: **El grafo de `agente-atencion` 1.2.0.** A la izquierda, el caso de uso `UC-003` que lo justifica y el grupo `grp-atencion` (90 personas) que lo recibe. En el centro, el agente. A su derecha, lo que necesita: tres skills (morado: `ticket-triage`, `refund-policy-guide` y `support-reply-style`), el modelo `enterprise-fast` (azul), la fuente `kb-manuales-atencion` y su evaluación (verde). Más a la derecha, las tres herramientas de la puerta MCP (ámbar) que usan los skills: `ticket_search`, `ticket_create` y `knowledge_search`. Las flechas sólidas son dependencias declaradas; las punteadas, relaciones entre piezas.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/08-plano-de-control.html#08-diagrama-4))

El valor del grafo aparece cuando alguien quiere cambiar algo. La pregunta no es «¿puedo retirar `ticket_search`?», sino **¿qué deja de funcionar y a quién le llega?** Con el grafo se contesta recorriéndolo hacia atrás: `ticket_search` la usan dos skills; esos skills los usan dos agentes; esos agentes los reciben dos grupos. La respuesta es una lista concreta de piezas y un número de personas, que se pone en el pull request antes de que alguien lo apruebe.

Se calcula con una consulta recursiva en SQL (*Structured Query Language*, lenguaje de consultas estructuradas) que arranca en la pieza y sigue las dependencias hacia quienes la usan. Es exactamente la clase de pregunta que una base relacional contesta bien y que una carpeta de archivos hace tediosa. La práctica de esta sección la corre con SQLite, que viene con Python, y con el mismo SQL que se usaría en PostgreSQL.

> **Laboratorio interactivo: Explorador de registros: elige un agente y sigue sus dependencias hasta modelos, skills, herramientas y conocimiento**
>
> Elige un agente y mira cuántos registros toca. Después toca una herramienta o un skill y mira qué se ilumina: lo que depende de ella y de lo que ella depende. Compara `agente-codigo` con `agente-finanzas`: ¿cuál tiene más piezas que cuidar? ¿Cuál herramienta aparece en más de un skill?
>
> Toca o enfoca cualquier caja (con el teclado: Tab y Enter) para resaltar de qué depende y qué depende de ella.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/08-plano-de-control.html#08-lab-1

### Práctica (en la terminal): Impacto de un retiro con SQL

Vas a guardar el índice de los registros en una base en memoria y a preguntarle qué se rompe cuando se retira una herramienta. Solo necesitas Python 3 (sin instalar nada): SQLite viene incluido y la consulta recursiva es la misma que en PostgreSQL. Guarda este programa como `registros.py`:

```
"""Registros de la plataforma como entidades: un índice SQL y una consulta de impacto."""
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE entidad (registro TEXT, id TEXT, version TEXT, estado TEXT, dueno TEXT, PRIMARY KEY (registro, id, version));
CREATE TABLE dependencia (de_registro TEXT, de_id TEXT, de_version TEXT, a_registro TEXT, a_id TEXT, a_version TEXT);
CREATE TABLE asignacion (agente TEXT, version TEXT, grupo TEXT);
CREATE TABLE grupo (id TEXT PRIMARY KEY, personas INTEGER);
""")

db.executemany("INSERT INTO entidad VALUES (?,?,?,?,?)", [
    ("tool", "repository_read", "1.0.0", "activa", "raldana"),
    ("tool", "ticket_search", "1.0.0", "activa", "raldana"),
    ("tool", "ticket_create", "1.0.0", "activa", "raldana"),
    ("tool", "knowledge_search", "1.0.0", "activa", "raldana"),
    ("tool", "document_create", "1.0.0", "activa", "raldana"),
    ("skill", "architecture-review", "1.2.0", "activa", "raldana"),
    ("skill", "code-review", "1.0.0", "activa", "raldana"),
    ("skill", "ticket-triage", "1.1.0", "activa", "cbastidas"),
    ("agent", "agente-codigo", "1.0.0", "activa", "raldana"),
    ("agent", "agente-atencion", "1.2.0", "activa", "cbastidas"),
])
db.executemany("INSERT INTO dependencia VALUES (?,?,?,?,?,?)", [
    ("skill", "architecture-review", "1.2.0", "tool", "repository_read", "1.0.0"),
    ("skill", "architecture-review", "1.2.0", "tool", "ticket_search", "1.0.0"),
    ("skill", "architecture-review", "1.2.0", "tool", "knowledge_search", "1.0.0"),
    ("skill", "architecture-review", "1.2.0", "tool", "document_create", "1.0.0"),
    ("skill", "code-review", "1.0.0", "tool", "repository_read", "1.0.0"),
    ("skill", "ticket-triage", "1.1.0", "tool", "ticket_search", "1.0.0"),
    ("skill", "ticket-triage", "1.1.0", "tool", "ticket_create", "1.0.0"),
    ("agent", "agente-codigo", "1.0.0", "skill", "architecture-review", "1.2.0"),
    ("agent", "agente-codigo", "1.0.0", "skill", "code-review", "1.0.0"),
    ("agent", "agente-atencion", "1.2.0", "skill", "ticket-triage", "1.1.0"),
])
db.executemany("INSERT INTO asignacion VALUES (?,?,?)", [
    ("agente-codigo", "1.0.0", "grp-ai-piloto"),
    ("agente-atencion", "1.2.0", "grp-atencion"),
])
db.executemany("INSERT INTO grupo VALUES (?,?)", [("grp-ai-piloto", 8), ("grp-atencion", 90)])

CONSULTA = """
WITH RECURSIVE afectadas(registro, id, version) AS (
    SELECT ?, ?, ?
    UNION
    SELECT d.de_registro, d.de_id, d.de_version
    FROM dependencia d
    JOIN afectadas a ON d.a_registro = a.registro AND d.a_id = a.id AND d.a_version = a.version
)
SELECT registro, id, version FROM afectadas ORDER BY registro, id
"""

def impacto(registro, id_, version):
    filas = db.execute(CONSULTA, (registro, id_, version)).fetchall()
    agentes = [(i, v) for r, i, v in filas if r == "agent"]
    grupos = {g for i, v in agentes for (g,) in db.execute("SELECT grupo FROM asignacion WHERE agente=? AND version=?", (i, v))}
    personas = sum(db.execute("SELECT personas FROM grupo WHERE id=?", (g,)).fetchone()[0] for g in grupos)
    print(f"Si se retira {registro} {id_} {version}:")
    for r, i, v in filas:
        print(f"  - {r:6} {i} {v}")
    print(f"  Grupos: {sorted(grupos) or '-'} | personas afectadas: {personas}\n")

impacto("tool", "repository_read", "1.0.0")
impacto("tool", "ticket_search", "1.0.0")
impacto("skill", "code-review", "1.0.0")
```

1. Córrelo:

```
# Windows
python registros.py

# macOS y Linux
python3 registros.py
```

2. Antes de leer la salida, adivina: ¿a cuántas personas afecta retirar `ticket_search`? Compara con el resultado.
3. Agrega una dependencia: dentro de la lista de `dependencia`, añade la línea `("skill", "code-review", "1.0.0", "tool", "knowledge_search", "1.0.0")` y, al final del programa, `impacto("tool", "knowledge_search", "1.0.0")`. Córrelo de nuevo y mira cuántos skills cuelgan ahora de `knowledge_search`: antes solo colgaba `architecture-review`; ahora también `code-review`.
4. Agrega un agente que no esté asignado a ningún grupo: añade a `dependencia` la línea `("agent", "agente-nuevo", "1.0.0", "skill", "code-review", "1.0.0")` y vuelve a correr `impacto("skill", "code-review", "1.0.0")`.

La salida del paso 1, tal como la imprimió el programa al probarlo:

```
Si se retira tool repository_read 1.0.0:
  - agent  agente-codigo 1.0.0
  - skill  architecture-review 1.2.0
  - skill  code-review 1.0.0
  - tool   repository_read 1.0.0
  Grupos: ['grp-ai-piloto'] | personas afectadas: 8

Si se retira tool ticket_search 1.0.0:
  - agent  agente-atencion 1.2.0
  - agent  agente-codigo 1.0.0
  - skill  architecture-review 1.2.0
  - skill  ticket-triage 1.1.0
  - tool   ticket_search 1.0.0
  Grupos: ['grp-ai-piloto', 'grp-atencion'] | personas afectadas: 98

Si se retira skill code-review 1.0.0:
  - agent  agente-codigo 1.0.0
  - skill  code-review 1.0.0
  Grupos: ['grp-ai-piloto'] | personas afectadas: 8
```

**Qué observar:** retirar `repository_read` afecta a 8 personas, pero retirar `ticket_search` afecta a 98: llega a dos agentes por dos caminos distintos. La consulta sigue las flechas de herramienta a skill y de skill a agente sin que nadie escriba el recorrido: es la ventaja de guardar las dependencias como datos. En el paso 4, el agente nuevo aparece en la lista de piezas afectadas, pero no suma personas porque ningún grupo lo recibe: la consulta no inventa usuarios.

## Candidatos del mercado: registros de MCP, de agentes y de artefactos

Casi ningún producto trae los ocho registros hechos. El mercado ofrece piezas que cubren partes, y conviene saber cuáles para no reinventar ni sobreinstalar. Son **ejemplos del mercado, no recomendaciones**, y la decisión de cuál usar pasa por el criterio de adopción del capítulo 3: licencia, mantenimiento, inicio de sesión único y auditoría.

- **Registro oficial de MCP** (*MCP Registry*). Es el catálogo público de servidores MCP, respaldado por varias organizaciones del ecosistema, y está en vista previa. Sirve para descubrir servidores públicos, no para gobernar los de la empresa. Una empresa puede copiar la idea: un registro interno con el mismo tipo de metadatos.
- **ContextForge**, de IBM, con licencia Apache 2.0, se presenta como registro y *proxy* que federa MCP, A2A (*Agent2Agent*, el protocolo para que los agentes se hablen entre sí) y APIs REST (interfaces web convencionales) con gobierno centralizado. Es candidato para la puerta MCP del capítulo 10 y también hace de registro de herramientas.
- **MCP Gateway & Registry**, de la comunidad `agentic-community`, con licencia Apache 2.0, se define como plano de control único para servidores MCP, agentes y skills. Es uno de los candidatos para el registro de agentes y herramientas; conviene evaluar su cobertura real de agentes y skills antes de adoptarlo.
- **SkillHub**, de iflytek, con licencia Apache 2.0, es un registro de skills autoalojado para publicar, descubrir y administrar paquetes en una organización. Es el candidato para el registro de skills, que el capítulo 9 usa.
- **Backstage** (*Backstage software catalog*) guarda el catálogo de componentes de una organización con archivos YAML (formato de datos legible por personas) en Git y un modelo de entidades con relaciones. Es el ejemplo más cercano a la idea de este capítulo, y la empresa podría usarlo como base si ya tiene un portal de desarrollo; el catálogo del capítulo 3 advierte de no construir un portal propio sin necesidad.
- **Harbor** y **Verdaccio** son registros de artefactos (imágenes de contenedor y paquetes) que sirven para guardar los skills ya firmados, como se verá en el capítulo 9.
- Para agentes que se hablan entre sí, el protocolo A2A define la «tarjeta de agente» (*agent card*), una ficha pública de lo que cada agente sabe hacer. Es una pieza de interoperabilidad que se usa solo cuando hay necesidad real (capítulo 11).

Lo que ninguno resuelve solo es el modelo completo: los ocho registros con dueño, estados, dependencias y asignación por grupo de la empresa. Por eso el punto de partida es más sobrio que cualquier producto: unos archivos YAML en Git, un esquema para validarlos y unas tablas en PostgreSQL. Se agrega un producto cuando hay una necesidad demostrada, no antes.

## La estructura del repositorio de la plataforma

Todo lo anterior vive en un repositorio privado, `enterprise-ai-platform`. Su estructura es la propuesta que sostiene el resto del curso: cada cosa tiene una carpeta, y las carpetas reflejan los planos.

*Diagrama: **El repositorio, coloreado por plano.** Los registros y las políticas (morado) son el plano de control; `business/` (rosa) es lo que usan los empleados; `management/` (ámbar) es lo que administra la plataforma; `recovery/` (anaranjado) vive aparte, sin depender de ninguna IA. A la derecha, la regla que protege todo: lo que no entra a Git.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/08-plano-de-control.html#08-diagrama-5))

Varias decisiones de la estructura merecen una explicación:

- **`registries/` separado de `business/` y `management/`.** Los registros son fichas; los artefactos (el skill, el agente, la herramienta) están en `business/` o `management/`. Separar la ficha del contenido permite cambiar el estado de una versión sin tocar sus archivos. - **`business/` y `management/` espejados.** Ambos tienen `agents/` y `skills/`. Los agentes de negocio sirven a los empleados; los administrativos (capítulo 13) administran la plataforma. Que vivan en carpetas distintas permite protegerlas con permisos de revisión distintos: la carpeta `management/permissions/` solo la modifica quien tenga rol de seguridad. - **`architecture/`: dónde viven los ADR.** Los diagramas y los registros de decisión de arquitectura (*architecture decision record*, ADR; capítulo 3), uno por decisión, por ejemplo `architecture/adr/0003-litellm-como-puerta-unica.md`. Se revisan por *pull request* como cualquier otro archivo. - **`policies/` aparte.** Las políticas son código con su propio ciclo de revisión y sus propias pruebas, y el agente que administra no puede modificarlas (capítulo 13). Tres carpetas ya conocidas: - **`policies/access/`**: `groups.yaml`, que dice qué modelos, skills y agentes recibe cada grupo y apunta a su presupuesto (capítulo 4). - **`policies/budgets/`**: un archivo por grupo, por ejemplo `policies/budgets/grp-ai-piloto.yml`, con `presupuesto_mensual_usd` y `alerta_al_porcentaje` (capítulos 1 y 5). - **`policies/secrets/`**: las políticas de la bóveda, como `litellm.hcl` (capítulo 6): dicen quién puede leer qué ruta, nunca guardan el secreto. - **`recovery/` independiente.** Los scripts de recuperación y los runbooks viven aquí para que existan aunque falle la puerta de modelos o cualquier agente (capítulo 16). - **Lo que no entra a Git:** los secretos y las copias de seguridad con datos. El repositorio guarda la **referencia** al secreto en la bóveda y la **configuración** del respaldo, nunca su contenido. Un escáner de secretos en la cadena (capítulo 9) vigila que esa regla se cumpla.

Esta estructura es una propuesta y se adapta: una empresa con otro gestor de código o con repositorios por equipo seguirá el mismo principio con otra forma. Lo que no cambia es que todo tenga una carpeta, un dueño y un historial.

> **Laboratorio interactivo: Impacto de un retiro: retira una versión de skill y mira qué agentes y personas quedan afectados**
>
> Elige una pieza y una forma de retirarla. Pulsa «Retirar» y mira las barras de personas: rojas, sin agente; ámbar, avisadas; verdes, migradas. Prueba retirar `ticket_search` con retiro inmediato y luego «Volver atrás». Después elige `security-review`: ¿por qué esa se puede retirar sin avisar a nadie? Y con `enterprise-reasoning`, ¿quién más, además de finanzas, se queda sin modelo?
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/08-plano-de-control.html#08-lab-2

> **Un caso real.** Un operador FTTH (*fiber to the home*, fibra hasta el hogar) de la región tenía sus automatizaciones de IA repartidas en carpetas de varios equipos. Cuando un proveedor de modelos anunció que retiraba una versión, nadie supo decir cuántos flujos la usaban: tardaron semanas en encontrarlos, y uno de ellos, que preparaba mensajes de cobranza, dejó de funcionar un viernes sin que su dueño se enterara. Después de ese episodio exigieron que toda automatización declarara su modelo y su dueño en un catálogo en Git. La siguiente retirada de un modelo se resolvió con una consulta de minutos.

## El principio

**Si no está en un registro, no existe para la plataforma.**

Con los registros, la plataforma deja de ser un conjunto de piezas que alguien recuerda y pasa a ser un inventario consultable, con dueños y con historial. El siguiente capítulo entra al contenido del registro de skills: cómo se escribe un skill, cómo se firma y cómo llega al empleado sin pasar por GitHub.

## Pruébate

### Pruébate

- **¿Por qué los ocho registros no son ocho bases de datos?**
  Respuesta: Porque cada entidad vive como archivo versionado en Git (la verdad) y un solo índice en PostgreSQL permite consultarlas juntas; ocho bases se desactualizarían entre sí.
- **¿Por qué el flujo va de Git a la base y nunca al revés?**
  Respuesta: Para que la base siempre se pueda reconstruir desde Git y para que todo cambio pase por pull request, con quién, cuándo y por qué quedando registrados.
- **¿Qué diferencia hay entre el estado de una versión y su asignación?**
  Respuesta: El estado dice en qué punto de su ciclo está la versión (borrador, evaluada, activa, obsoleta, retirada); la asignación dice qué grupos la reciben. Una versión puede estar activa sin asignarse todavía.
- **¿Por qué no se reescribe la versión 1.2.0 de un skill si tiene un error?**
  Respuesta: Porque su digest, su firma y su auditoría dependen de que sea siempre el mismo contenido; el arreglo es una versión nueva, 1.2.1.
- **Retirar `ticket_search` afecta a 98 personas y retirar `repository_read`, a 8. ¿Qué lo explica?**
  Respuesta: El grafo de dependencias: `ticket_search` llega por dos caminos a dos agentes y a dos grupos (el de atención y el piloto), mientras que `repository_read` solo lo usan los skills del agente de código.
- **¿Para qué sirve el registro de casos de uso si no describe nada técnico?**
  Respuesta: Para que cada agente tenga un problema, un dueño de negocio y un KPI que permita comprobar después si valió la pena.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo ordena el versionado semántico una versión previa a la publicación (`1.3.0-rc.1`) frente a la `1.3.0`, y qué efecto tiene eso al decidir cuál es la más reciente?
   Pista: busca «semver precedence pre-release».
2. ¿Qué es una consulta recursiva (`WITH RECURSIVE`) en SQL y qué otros problemas de grafos resuelve?
   Pista: busca «PostgreSQL WITH RECURSIVE».
3. ¿Qué son las migraciones de esquema de base de datos y por qué un índice sincronizado desde Git las necesita?
   Pista: busca «database schema migration tools».
4. ¿Qué campos trae la tarjeta de agente (*agent card*) de A2A y dónde la publica un agente para que otro la descubra?
   Pista: busca «A2A protocol agent card well-known».
5. ¿Qué es un modelo de datos de entidades y relaciones y cómo se expresa en el catálogo de Backstage?
   Pista: busca «Backstage descriptor format entity kinds».

## Para saber más

### Para saber más

- [Backstage: el catálogo de software](https://backstage.io/docs/features/software-catalog/) · documentación, en inglés
- [Registro oficial de MCP](https://modelcontextprotocol.io/registry/about) · documentación, en inglés
- [ContextForge](https://github.com/IBM/mcp-context-forge) · repositorio, en inglés
- [SkillHub](https://github.com/iflytek/skillhub) · repositorio, en inglés
- [PostgreSQL: consultas WITH, incluidas las recursivas](https://www.postgresql.org/docs/current/queries-with.html) · documentación, en inglés
- [Versionado semántico 2.0.0](https://semver.org/lang/es/) · especificación
