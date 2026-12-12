---
titulo: "De licencias sueltas a una plataforma interna de IA"
curso: "Plataforma agéntica empresarial"
posicion: "Capítulo 01 de 25"
url: https://aaramirez.github.io/plataforma-agentica-empresarial/01-por-que-una-plataforma.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# De licencias sueltas a una plataforma interna de IA

*Cuando cada área usa la IA por su cuenta, la empresa no sabe qué datos salen, cuánto cuesta ni quién puede cortar un acceso. Este capítulo explica qué problema resuelve una plataforma interna de IA, los principios con que se construye, el primer hito que demuestra su valor y la empresa ficticia que la levanta a lo largo del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/01-por-que-una-plataforma.html.

## Lo que pasa sin plataforma: cuentas personales, claves compartidas, datos que salen y costos que nadie ve

Un año después de empezar a adoptar la IA, la empresa de servicios ficticia (800 empleados, 150.000 clientes) tiene algo que pocas empresas pueden decir: casos que funcionan. El centro de atención usa un asistente para resumir tickets, los técnicos consultan manuales desde el celular y finanzas redacta con ayuda los textos de cobranza. La historia de cómo se llegó ahí está en [IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/temario.html); este curso empieza donde ese termina, cuando la directora de operaciones hace una pregunta incómoda: «Si mañana un proveedor de modelos sube sus precios o sufre una filtración, ¿qué usamos, quién lo usa y qué datos tienen?».

Nadie sabe responderla, y no por descuido. Cada área resolvió su necesidad con lo que tenía a mano, y de esas soluciones sueltas salen cuatro problemas que se repiten en casi todas las organizaciones:

1. **Cuentas personales.** Una persona abre una cuenta gratuita con su correo personal y empieza a pegar trabajo. La empresa no la dio de alta y tampoco puede darla de baja: cuando esa persona se va, se lleva el historial. Se le conoce como **IA en la sombra** (*shadow AI*): uso que la empresa no ve ni controla.
2. **Claves compartidas.** Un equipo de desarrollo contrata un modelo por API y todos usan la misma **clave de API** (*API key*), el secreto con que un programa se identifica ante el proveedor. La clave termina en un archivo `.env`, en un chat del equipo y, con mala suerte, en un repositorio. Si alguien se va, no se puede revocar su acceso sin cortar el de todos, y si el gasto sube, nadie sabe quién lo causó.
3. **Datos que salen.** Un analista de cobranzas pega una lista de clientes con teléfonos y deudas en un chat público para que le ordene los casos. Esa lista ahora está en los servidores de un tercero, sin contrato, sin retención definida y sin que nadie en seguridad lo sepa.
4. **Costos que nadie ve.** Los modelos se cobran por **token** (la unidad en que el modelo cuenta el texto, más o menos una sílaba o una palabra corta). La factura llega por proveedor, sumada, sin saber qué persona, equipo o proyecto la generó. Un agente que entra en un bucle puede gastar en una noche lo de un mes.

> **Imagínalo así.** Piensa en un edificio donde cada oficina hizo copias de la llave maestra «para no depender de nadie». Funciona un tiempo: todos entran. Pero cuando se pierde una llave no hay forma de saber quién entró, ni de quitarle el acceso a una persona sin cambiar todas las cerraduras. La alternativa no es prohibir las llaves, sino una tarjeta individual por persona, con un registro de quién abrió qué puerta y la posibilidad de desactivar una tarjeta en un minuto. Una plataforma interna de IA es ese sistema de tarjetas: no impide usar la IA, hace que cada uso tenga una identidad, una regla y un registro.

*Diagrama: **Sin plataforma y con plataforma.** A la izquierda, cada empleado habla por su cuenta con distintos proveedores de modelos: una cuenta personal, una clave compartida de un equipo, un servicio sin contrato. Las líneas llegan directo a los proveedores, la empresa solo ve la factura sumada y no hay un punto donde mirar o cortar. A la derecha, todos pasan por una misma puerta corporativa: identidad individual, reglas, claves propias de cada persona, registro y costo por persona. Los proveedores siguen ahí, pero detrás de la puerta y con un alias que se puede cambiar.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/01-por-que-una-plataforma.html#01-diagrama-1))

Los cuatro problemas tienen una raíz común: la IA se consume sin una capa de la empresa entre la persona y el modelo. Esa capa es la que el laboratorio siguiente hace visible. Sigue a un empleado en cuatro situaciones y mira qué puede responder la empresa con y sin los cuatro controles básicos de una plataforma.

> **Laboratorio interactivo: Con y sin plataforma: qué ve y qué controla la empresa**
>
> Elige una situación y enciende o apaga los controles de la plataforma (identidad individual, puerta de modelos, filtro de datos personales, auditoría y costos). Cada pregunta que la empresa querría poder contestar cambia de «no sé» a una respuesta concreta, y el marcador cuenta cuántas puede responder.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/01-por-que-una-plataforma.html#01-lab-1

Antes de construir nada conviene medir el punto de partida. La práctica siguiente simula el registro de un proxy de salida (el servidor por el que pasa el tráfico web de la empresa hacia Internet) y lo analiza con un script. Es la misma pregunta que se hace en la fase 0 de la hoja de ruta (capítulo 24): ¿quién usa qué?

### Práctica (en la terminal): Inventario de IA en la sombra con un registro simulado

Vas a crear una carpeta con un entorno virtual de Python y a correr un script que simula una semana de tráfico de una empresa pequeña (32 personas en cuatro áreas) hacia servicios de IA, y luego lo analiza como lo haría quien recibe el registro por primera vez. Todo es inventado y local: los dominios terminan en `.ejemplo` y no se conecta a nada. Necesitas Python 3.10 o más reciente.

```
# Windows
mkdir $HOME\plataforma
cd $HOME\plataforma
python -m venv .venv
.venv\Scripts\activate

# macOS y Linux
mkdir -p ~/plataforma
cd ~/plataforma
python3 -m venv .venv
source .venv/bin/activate
```

1. Guarda este programa como `inventario.py` dentro de `plataforma`:

```
"""Inventario de IA en la sombra: ¿quién usa qué, con qué clave y cuántos datos salen?

Genera un registro simulado del proxy de salida de la empresa (proxy.csv) y lo analiza.
Todo es inventado: los dominios terminan en .ejemplo. Uso: python inventario.py
"""
import csv
import random
from collections import Counter, defaultdict

random.seed(7)
APROBADO = "llm.empresa.ejemplo"                      # la puerta corporativa (aún casi sin uso)
PUBLICOS = ["chat-gratis.ejemplo", "asistente-personal.ejemplo", "codigo-rapido.ejemplo"]
AREAS = {"atencion": 12, "tecnicos": 6, "finanzas": 5, "sistemas": 9}

# 1. Simular una semana de tráfico: persona, área, destino, clave usada y kilobytes enviados.
filas = []
for area, n in AREAS.items():
    for i in range(n):
        persona = f"{area}{i:02d}"
        clave = "sk-...a91f" if area == "sistemas" and i < 5 else f"sk-...{persona[-4:]}"  # cinco comparten una clave
        for _ in range(random.randint(8, 40)):
            if area == "sistemas" and i < 2 and random.random() < 0.3:
                destino = APROBADO                       # el piloto ya usa la puerta corporativa
            else:
                destino = random.choice(PUBLICOS)
            kb = random.randint(2, 40) * (6 if area in ("atencion", "finanzas") else 1)  # pegan tablas y correos
            filas.append({"persona": persona, "area": area, "destino": destino, "clave": clave, "kb": kb})

with open("proxy.csv", "w", newline="", encoding="utf-8") as f:
    w = csv.DictWriter(f, fieldnames=["persona", "area", "destino", "clave", "kb"])
    w.writeheader()
    w.writerows(filas)

# 2. Analizar el archivo como lo haría quien recibe el registro por primera vez.
with open("proxy.csv", newline="", encoding="utf-8") as f:
    datos = list(csv.DictReader(f))

total = len(datos)
fuera = [d for d in datos if d["destino"] != APROBADO]
print(f"Peticiones a servicios de IA: {total}")
print(f"  por la puerta corporativa: {total - len(fuera)} ({(total - len(fuera)) / total:.0%})")
print(f"  a servicios sin contrato:  {len(fuera)} ({len(fuera) / total:.0%})")
print(f"Datos enviados fuera: {sum(int(d['kb']) for d in fuera) / 1024:.1f} MB\n")

print("Por área (peticiones fuera de la puerta corporativa y MB enviados):")
por_area = defaultdict(lambda: [0, 0])
for d in fuera:
    por_area[d["area"]][0] += 1
    por_area[d["area"]][1] += int(d["kb"])
for area, (n, kb) in sorted(por_area.items(), key=lambda x: -x[1][1]):
    print(f"  {area:10} {n:4} peticiones  {kb / 1024:5.1f} MB")

usuarios_por_clave = defaultdict(set)
for d in datos:
    usuarios_por_clave[d["clave"]].add(d["persona"])
print("\nClaves usadas por más de una persona (no se puede saber quién hizo qué):")
for clave, quienes in usuarios_por_clave.items():
    if len(quienes) > 1:
        print(f"  {clave}: {len(quienes)} personas -> {', '.join(sorted(quienes))}")

print("\nPeticiones por destino:")
for destino, n in Counter(d["destino"] for d in datos).most_common():
    print(f"  {destino:30} {n}")
```

2. Córrelo:

```
# Windows
python inventario.py

# macOS y Linux
python3 inventario.py
```

3. Abre `proxy.csv` en una hoja de cálculo o en un editor: son las filas que analizó el script.

**Qué observar:** con la semilla fija salen 861 peticiones, de las cuales solo el 3 % (30) pasa por la puerta corporativa, y unos 66 MB enviados a servicios sin contrato (las cifras pueden variar un poco según la versión de Python). Atención es el área que más peticiones hace (344, frente a 225 de sistemas) y la que más datos envía: 41,1 MB. Finanzas hace menos peticiones que sistemas (150), pero envía 18,0 MB frente a 4,5, porque pegan tablas y correos y no fragmentos de código. Es decir, lo que más datos saca no es lo que más peticiones hace. Y hay una clave usada por cinco personas: en un incidente, el registro no permite saber cuál de las cinco hizo qué. Son los cuatro problemas de la sección, medidos.

## Qué es la ingeniería de plataformas (*platform engineering*) y qué cambia cuando la plataforma sirve IA

La **ingeniería de plataformas** (*platform engineering*) es la disciplina de construir y operar una **plataforma interna** (*internal developer platform*, IDP): un conjunto de servicios, herramientas y reglas que la empresa ofrece a sus propios equipos para que obtengan lo que necesitan sin reinventarlo cada vez. La idea central es tratar la plataforma como un **producto interno**: tiene clientes (los empleados), un equipo dueño, un catálogo de lo que ofrece y una forma de medir si se usa y si sirve. Se resume en **autoservicio** (*self-service*) y en un **camino pavimentado** (*golden path*): la forma más fácil de hacer algo es también la que cumple las reglas de la empresa. Si el camino seguro es el incómodo, la gente toma el atajo, y el atajo son las cuentas personales.

> **Imagínalo así.** Una ciudad no le pide a cada casa que perfore su propio pozo, trate su agua y revise su propia tubería. Ofrece una red de agua potable: la casa abre la llave y sale agua con una calidad, una presión y un medidor que alguien más garantiza. Si la red falla, hay un equipo responsable; si alguien conecta una tubería ilegal, el medidor lo delata. La plataforma interna es esa red: el empleado «abre la llave» de la IA y recibe modelos, herramientas y agentes con las garantías de la empresa, sin armarlos por su cuenta.

Los capítulos de DevOps del curso [DevOps](https://aaramirez.github.io/devops/temario.html) explican la entrega continua y la infraestructura como código en general; aquí se da por sabido que existen y se mira qué agrega la IA. La [publicación de CNCF sobre plataformas](https://tag-app-delivery.cncf.io/whitepapers/platforms/) es la referencia pública para el concepto general. Lo que cambia cuando la plataforma sirve IA se ve en una tabla:

| Rasgo | Plataforma de aplicaciones | Plataforma de IA |
|---|---|---|
| Qué ofrece | Entornos, despliegues, bases de datos | Modelos, skills, herramientas, agentes y conocimiento |
| Quién la usa | Equipos de desarrollo | Todos los empleados, técnicos o no |
| Cómo se cobra | Infraestructura reservada, costo estable | Por token, variable: un bucle puede dispararlo |
| Qué sale de la empresa | Datos entre sistemas propios | Texto a modelos que suelen ser de terceros |
| Cómo se comporta | Determinista: misma entrada, misma salida | Probabilístico: la misma pregunta puede dar respuestas distintas |
| Quién decide qué se ejecuta | El programa que alguien escribió | Un agente que elige herramientas en el momento |
| Qué se versiona | Código | Código, pero también instrucciones (skills) y modelos que cambian detrás de un nombre |

Esas diferencias explican por qué no basta con instalar una herramienta de chat. Un **agente** (*agent*), el programa que usa un modelo para decidir qué pasos dar y qué herramientas llamar, puede tocar el CRM (*Customer Relationship Management*, el sistema donde se guarda la información de cada cliente), el sistema de tickets o un repositorio. Eso exige controles que una plataforma de aplicaciones no necesitaba: identidad individual en cada llamada, permisos por herramienta, un tope de gasto por persona y un registro que permita reconstruir qué hizo cada agente y por qué. El arnés que gobierna a **un** agente se estudia en [Cómo construir un arnés](https://aaramirez.github.io/arneses/temario.html); aquí se construye lo que rodea a **todos** los agentes de la empresa.

## Los principios: infraestructura, skills, agentes, políticas y evaluaciones como código; operaciones como skills

El diseño que sigue el curso se apoya en seis principios, todos variaciones de una misma idea: lo que importa vive escrito en archivos, versionado, revisable y reproducible. Esa idea se conoce como **«como código»** (*as code*) y es la razón por la que se puede cambiar una regla en un minuto y saber quién la cambió.

| Principio | Qué significa | Qué vive en Git (ejemplo) | Capítulo |
|---|---|---|---|
| Infraestructura como código (*Infrastructure as Code*, IaC) | Los servicios se describen y despliegan desde archivos | La configuración de la puerta de modelos y de la identidad | 15 |
| Skills como código (*Skills as Code*) | Un **skill** (*skill*) es un paquete de instrucciones y procedimientos que un agente carga para hacer una tarea; aquí se escribe, revisa y publica como software | `architecture-review/SKILL.md` | 9 |
| Agentes como código (*Agents as Code*) | Un agente es una composición declarada de modelo, skills, herramientas y límites | El manifiesto de `agente-atencion` | 11 |
| Políticas como código (*Policies as Code*) | Quién puede qué se escribe en un lenguaje de reglas y se prueba | La política de la puerta de herramientas | 10 |
| Evaluaciones como código (*Evaluations as Code*) | Los casos de prueba que dicen si un cambio es aceptable están versionados | El conjunto de prueba de `react-development` | 20 |
| Operaciones como skills (*Operations as Skills*) | Cada procedimiento de operación (dar de alta a alguien, rotar una credencial) se escribe como skill que un agente ejecuta con precondiciones y vuelta atrás | `employee-offboarding` | 14 |

Un ejemplo pequeño muestra cómo se ve «política como código». El presupuesto del grupo piloto no vive en la cabeza de alguien ni en una pantalla de administración que nadie recuerda haber tocado: es un archivo.

```
# policies/budgets/grp-ai-piloto.yml   (formato corporativo propuesto, no un estándar)
grupo: grp-ai-piloto
modelos: [enterprise-fast, enterprise-code, enterprise-reasoning]
presupuesto_mensual_usd: 50   # por persona
alerta_al_porcentaje: 80
```

Para subir ese presupuesto hay que cambiar el archivo y abrir una **solicitud de cambio** (*pull request*, PR) que alguien revisa, pasa pruebas y queda en el historial. Ganas cuatro cosas a la vez: **revisión** (nadie cambia una regla a solas), **historia** (cada cambio tiene autor, fecha y motivo), **reproducibilidad** (si se pierde el servidor, se reconstruye desde Git) y **vuelta atrás** (volver a la versión anterior es un cambio de archivo, no una emergencia). Sin eso, aparece la **deriva de configuración** (*configuration drift*): lo que corre ya no coincide con lo que se cree que corre.

*Diagrama: **Todo como código: de un archivo a lo que usa el empleado.** A la izquierda, los seis tipos de artefacto viven en un repositorio privado (`enterprise-ai-platform`). En el centro, la misma cadena para todos: solicitud de cambio, pruebas y escaneos, evaluación, aprobación y publicación. A la derecha, los destinos: los registros de la plataforma (qué existe), los servicios configurados y el empleado, que recibe lo que su grupo tiene asignado sin tocar el repositorio. La línea de retorno marca la vuelta atrás: volver a una versión anterior es publicar de nuevo.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/01-por-que-una-plataforma.html#01-diagrama-2))

El último principio, **operaciones como skills**, es el que más sorprende y el que permite que la plataforma se administre con sus propios agentes. Un procedimiento de operación que hoy vive en una wiki («para dar de baja a alguien: 1, 2, 3, 4…») se escribe como un skill con precondiciones, pasos, criterios de éxito y vuelta atrás. Un agente puede ejecutarlo, un humano puede leerlo y una política puede limitarlo. Los capítulos 13 y 14 lo desarrollan.

## Mínimo privilegio y autonomía gobernada: los agentes proponen, lo determinista ejecuta

Dos principios más gobiernan quién puede hacer qué. El **mínimo privilegio** (*least privilege*) dice que cada persona, servicio o agente recibe solo los permisos que su tarea necesita y solo mientras los necesita. Un agente de atención que lee tickets no recibe permiso para modificar facturas «por si acaso». La **autonomía gobernada** (*governed autonomy*) dice cuánto se le deja hacer a un agente sin pedir permiso, y que ese «cuánto» se decide por operación, no por simpatía hacia el agente: reiniciar un servicio de pruebas puede hacerlo solo, cambiar un presupuesto requiere que una persona lo apruebe, y borrar un registro de auditoría no puede hacerlo nunca, con ninguna aprobación.

> **Imagínalo así.** En una empresa seria, quien prepara un pago no es quien lo autoriza, ni quien lo ejecuta en el banco. Un analista prepara la orden de pago con su soporte, un gerente la aprueba con su firma y el sistema del banco la ejecuta si la firma es válida y el monto está dentro del límite. Ninguno puede hacer los tres pasos. Si el analista se equivoca, el gerente lo detecta; si el gerente se distrae, el banco aplica sus límites. Con los agentes pasa igual: el agente es el analista brillante pero falible, y alrededor de él hay controles que no se equivocan de la misma manera.

De ahí sale la frase que organiza todo el curso: **los agentes investigan, interpretan y proponen; los mecanismos deterministas validan y ejecutan.** Un **mecanismo determinista** (*deterministic mechanism*) es código que, con la misma entrada, siempre produce la misma salida: una política escrita en reglas, una prueba automatizada, un controlador de **GitOps** (la práctica de usar Git como fuente de verdad de lo que debe correr, con un programa que lo aplica; capítulo 15) que aplica lo que dice el repositorio. A un agente, en cambio, un modelo le da respuestas probabilísticas: puede equivocarse, puede alucinar un parámetro y, como se verá en el capítulo 10, puede ser manipulado por un texto malicioso escondido en un documento. Por eso lo que el agente produce es una **propuesta**, y la decisión de aplicarla la toman piezas que se pueden probar.

*Diagrama: **Quién propone, quién aprueba y quién ejecuta.** Tres carriles. El agente administrativo (por ejemplo `finops-manager`, cuando ya sube al peldaño en que puede proponer: hoy es de solo lectura, capítulo 13) detecta una anomalía de costo y propone un cambio, como bajar un presupuesto, y lo único que produce es una solicitud de cambio. Los mecanismos deterministas validan: pruebas, política de la plataforma y, si el cambio lo exige, la aprobación de una persona con nombre. Solo después, un ejecutor automático (el controlador de GitOps) aplica el cambio y se verifica el resultado. Cada paso deja un registro. Las flechas de abajo muestran lo que el agente nunca hace: aplicar el cambio, aprobarlo o apagar los controles que lo vigilan.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/01-por-que-una-plataforma.html#01-diagrama-3))

En el capítulo 15 se desarrolla la escala completa de niveles de autonomía, de L0 (solo observar) a L5 (remediar lo preautorizado), con una regla que conviene adelantar: **un nivel de autonomía no otorga permisos**. La autorización siempre depende de la identidad, el recurso, la operación, el contexto y la política. Una persona o agente con autonomía L4 para reindexar una fuente de conocimiento sigue necesitando que la política le permita esa fuente, ahora y en ese contexto.

## Lo que la empresa conserva: sus skills, políticas, configuraciones, evaluaciones y conocimiento

Una plataforma se arma con piezas de muchos proyectos y proveedores, y eso plantea una pregunta de negocio: ¿qué pasa si alguna deja de servir? La respuesta del diseño es separar lo que la empresa **conserva** de lo que **alquila**. Lo que conserva es lo que de verdad tiene valor y cuesta tiempo acumular; lo que alquila debe poder cambiarse sin perderlo.

| La empresa conserva | Dónde vive | Por qué importa |
|---|---|---|
| Skills | Repositorio privado y registro de skills | Son su manera de hacer las cosas: estándares, revisiones, procedimientos |
| Políticas | Repositorio privado | Dicen quién puede qué; no deben depender de un proveedor |
| Configuraciones | Repositorio privado | Permiten reconstruir la plataforma |
| Evaluaciones | Repositorio privado | Miden si un cambio de modelo o de skill es una mejora |
| Conocimiento | Los sistemas de origen, con sus permisos | La plataforma lo consulta, no lo vuelve a poseer |

| La empresa alquila (y puede cambiar) | Cómo se protege el cambio |
|---|---|
| Modelos de lenguaje | Los empleados piden un **alias** (`enterprise-code`), no un proveedor; el alias apunta a otro modelo si hace falta (capítulo 5) |
| Clientes (agente de código, chat) | Hablan con una API que muchos productos entienden; se reemplazan sin tocar las reglas (capítulo 7) |
| Puerta de modelos, de herramientas, identidad, bóveda | Cada una es una pieza con alternativas, elegida por un registro de decisión (capítulo 3) |

*Diagrama: **Lo que se conserva y lo que se alquila.** Dos franjas. Arriba, lo que la empresa posee y versiona: skills, políticas, configuraciones, evaluaciones y los registros que dicen qué existe. Abajo, lo que es reemplazable: modelos externos, clientes y servicios de la plataforma, con ejemplos del mercado. Entre ambas hay una capa de **contratos**: el alias de modelo, la API compatible con OpenAI y el protocolo de herramientas, que son las costuras donde se cambia una pieza sin tocar lo de arriba.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/01-por-que-una-plataforma.html#01-diagrama-4))

Dos matices evitan que esto suene a una promesa vacía. Primero, conservar no significa que nadie más pueda leerlo: un skill instalado en el portátil de un empleado es legible y copiable, y la lógica sensible tiene que vivir en un servicio remoto con permisos (capítulo 9). Segundo, la empresa sigue dependiendo de los términos de cada proveedor de modelos: qué retiene, si entrena con los datos, en qué región procesa. Por eso la lista de **proveedores aprobados** es un control de seguridad desde el primer piloto (capítulo 17) y no un detalle de compras.

## El primer hito, de punta a punta: entrar, recibir modelos, instalar un skill, trabajar, auditar y revocar

Una plataforma completa tiene decenas de piezas. Construirlas todas antes de que alguien la use es la receta para un proyecto que nunca termina. Por eso el curso la arma alrededor de un **primer hito** (*first milestone*): una demostración corta, de punta a punta, que prueba que la idea funciona sin esperar a que esté completa. El hito es un recorrido de una persona, no un inventario de servicios.

Lo protagoniza Adrián Cuéllar (`acuellar`), desarrollador de backend del grupo piloto `grp-ai-piloto`. Estos son los siete pasos, con la pieza que entra en cada uno y el capítulo que la explica:

1. **Entrar.** Adrián ejecuta el comando `empresa-ai login`. Se abre el navegador, inicia sesión con su identidad corporativa en `https://sso.empresa.ejemplo/realms/empresa` y el comando guarda un token de identidad. No creó ninguna cuenta nueva (capítulo 4).
2. **Recibir modelos.** Con el token del login, `empresa-ai` obtiene de la plataforma una **clave virtual** (*virtual API key*) suya, que solo sirve en `https://llm.empresa.ejemplo/v1`, con los tres alias de su grupo y un presupuesto de 50 USD al mes. No conoce ninguna clave de proveedor (capítulo 5).
3. **Instalar un skill.** `empresa-ai sync` descarga los skills asignados a su grupo desde `https://skills.empresa.ejemplo`, entre ellos `architecture-review` versión `1.2.0`, y verifica su firma. Adrián no tiene acceso al repositorio privado ni a GitHub (capítulo 9).
4. **Trabajar.** Abre el agente de código con `empresa-ai launch` y le pide revisar la arquitectura de un cambio. El agente usa `enterprise-code` por la puerta de modelos y, con el skill, llama a herramientas de negocio como `repository_read` y `ticket_search` por la **puerta MCP** (MCP, *Model Context Protocol*, es el estándar con que los agentes descubren y llaman herramientas), que decide en cada llamada si se permite. La puerta de modelos recibe la clave virtual; la puerta MCP, el token del login (capítulos 4, 7 y 10).
5. **Auditar.** Cada llamada deja un evento que une persona, alias, skill, herramienta y costo. La empresa puede reconstruir la sesión (capítulo 18).
6. **Observar.** Un agente administrativo de **solo lectura**, `finops-manager`, analiza el consumo de la semana y entrega un informe con recomendaciones, como pasar tareas simples a `enterprise-fast`, que cuesta una fracción. No propone ni cambia nada: una persona convierte la recomendación en un cambio (capítulo 13).
7. **Revocar.** Valeria pide la baja de la identidad de Adrián como prueba. La clave virtual se revoca al instante y deja de servir; el token del login, que dura minutos, deja de valer en la puerta MCP en 5 minutos como máximo. El siguiente intento recibe un rechazo. Un administrador también puede volver `architecture-review` a una versión anterior con un cambio en Git (capítulos 4 y 15).

Una advertencia de licencia antes de seguir: la puerta de modelos del ejemplo, LiteLLM, es de código abierto en su núcleo, pero según su documentación pública su inicio de sesión único (SSO) es gratuito solo hasta 5 usuarios, y el uso de tokens JWT, los registros de auditoría y el control de acceso por roles son de su edición empresarial. El piloto tiene 8 personas, así que ya supera ese límite. Por eso la partida de licencia aparece desde el piloto y se decide en un registro de decisión (el ADR-0006) antes de la semana 2 del plan (capítulo 3).

*Diagrama: **El primer hito como diagrama de secuencia.** Los participantes son Adrián con su cliente, la identidad corporativa, la puerta de modelos, el registro de skills, la puerta de herramientas y el registro de auditoría. ① Adrián inicia sesión y recibe un token. ② Pide su configuración y recibe la clave virtual. ③ Sincroniza y baja el skill firmado. ④ Pide un trabajo: la puerta de modelos aplica alias y presupuesto. ⑤ El skill llama a una herramienta y la puerta de herramientas autoriza esa llamada. ⑥ Cada puerta escribe en la auditoría. ⑦ Al final, la revocación corta la clave. El tiempo corre hacia abajo.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/01-por-que-una-plataforma.html#01-diagrama-5))

Lo que queda del hito es un rastro. Un evento de auditoría de la puerta de modelos podría verse así (formato ilustrativo, del curso):

```
{
  "ts": "2027-01-14T14:03:21Z",
  "ejecucion": "run-7f3a",
  "usuario": "acuellar",
  "grupo": "grp-ai-piloto",
  "puerta": "modelos",
  "alias": "enterprise-code",
  "skill": "architecture-review@1.2.0",
  "tokens_entrada": 18240,
  "tokens_salida": 1530,
  "costo_usd": 0.078,
  "decision": "permitida"
}
```

El costo sale de las tarifas del ejemplo: 18.240 tokens de entrada a 3 USD por millón y 1.530 de salida a 15 USD por millón suman unos 0,078 USD. Esos precios son del curso, no de un proveedor. Observa lo que el registro permite contestar: quién, con qué modelo, con qué versión de skill, cuánto costó y si se permitió. Eso, repetido en cada puerta, es lo que la directora de operaciones no podía contestar.

> **Laboratorio interactivo: El primer hito paso a paso**
>
> Avanza el recorrido de Adrián con los botones. En cada paso se enciende la pieza que entra, se ve qué credencial circula y cuál no sale nunca, y la lectura dice qué capítulo la explica. Al final, el marcador cuenta cuántas piezas de la plataforma ya participaron.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/01-por-que-una-plataforma.html#01-lab-2

El valor del hito no está en que cada pieza sea sofisticada, sino en que **un recorrido completo ya funciona**: Adrián entró con su identidad, trabajó con un modelo y un skill gobernados y dejó rastro, y un administrador puede cortarlo. Todo lo demás del curso agrega capas sin cambiar esa forma. Una advertencia de honestidad: lo que sigue es una **arquitectura propuesta**, no una instalación probada. Las cifras, los formatos y los nombres de las herramientas son ejemplos del curso; antes de adoptar cualquiera hace falta una prueba de concepto contra las versiones reales (capítulo 3).

## La empresa ficticia: de los pilotos sueltos de IA en la empresa a su plataforma

La empresa de este curso es la misma de [IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/temario.html): vende un servicio por suscripción a hogares y pequeños comercios, lo instala, lo mantiene y lo cobra cada mes. Tiene 800 empleados y 150.000 clientes activos. Su centro de atención tiene 90 agentes y atiende unos 40.000 contactos al mes; 120 técnicos hacen unas 9.000 visitas mensuales. Sus sistemas son un CRM, un sistema de tickets, el de órdenes de trabajo de los técnicos, la facturación y carpetas compartidas con manuales y políticas. La directora de operaciones, que patrocinó la adopción, patrocina también la plataforma.

Todos los datos son inventados. La diferencia con el curso anterior es el punto de vista: allá se decidía **qué casos** atacar y cómo adoptarlos; aquí se construye **la plataforma** que los sostiene. El equipo que la construye es pequeño:

| Persona | Papel en el curso | Usuario |
|---|---|---|
| Valeria Quintero | Dueña de la plataforma (*Platform Owner*): presenta el primer hito y decide el paso de cada fase | `vquintero` |
| Rubén Aldana | Ingeniero de plataforma: instala la puerta de modelos, el registro y GitOps | `raldana` |
| Irene Castaño | Seguridad y gobierno: escribe las políticas y aprueba los cambios críticos | `icastano` |
| Matías Ochoa | FinOps (*Financial Operations*, la gestión del costo en la nube): revisa presupuestos y consumo | `mochoa` |

Y estos son los empleados que usan la plataforma a lo largo del curso: Adrián Cuéllar (desarrollador del piloto), Celia Bastidas (supervisora del centro de atención, referente de IA de su área), Óscar Lizarazo (analista de finanzas), Germán Toledo (jefe de técnicos) y Horacio Benítez (contratista de sistemas, cuya baja ilustra el capítulo 4). Los ocho desarrolladores del grupo piloto, Adrián y Horacio entre ellos, son los primeros usuarios.

El curso sigue un plan de 24 semanas dividido en nueve fases, de 0 a 8, cada una con un criterio de salida que se puede probar (capítulo 24). Los capítulos no siguen esas fases uno a uno; siguen las capas de la plataforma, en este orden:

- **Parte 1 (capítulos 1 a 3):** la arquitectura y cómo elegir sus piezas. Este capítulo da el porqué; el 2, los planos y las puertas; el 3, el catálogo y las decisiones.
- **Parte 2 (4 a 7):** acceso: identidad, puerta de modelos, credenciales y clientes.
- **Parte 3 (8 a 12):** capacidades como código: registros, skills, herramientas, agentes y conocimiento.
- **Parte 4 (13 a 16):** la plataforma que se administra con agentes, con su plano de recuperación.
- **Parte 5 (17 a 19):** seguridad, observabilidad y operación confiable.
- **Parte 6 (20 a 23):** evaluar y mejorar el comportamiento de los agentes.
- **Parte 7 (24 y 25):** la hoja de ruta, el modelo operativo y la lista de aceptación.

> **En la práctica.** **La reunión de arranque.** Valeria llevó a la directora de operaciones una pregunta y una propuesta. La pregunta: «¿preferimos una plataforma de 24 semanas o dejar que cada área compre lo suyo?». La propuesta: no construir nada grande antes de demostrar algo pequeño. Acordaron el primer hito del capítulo (un desarrollador, un skill, un modelo, un rastro y un botón de revocar), un grupo piloto de ocho desarrolladores y una regla: los controles de seguridad entran con el primer usuario, no en la fase cinco. Rubén se llevó la puerta de modelos; Irene, la política de datos; Matías, la línea base de costos. Adrián, que ya usaba una clave compartida de su equipo, fue el primero en probar el camino nuevo.

La plataforma no resuelve por sí sola los problemas de personas y procesos que trata [IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/temario.html), ni los de regulación y sesgo de [IA responsable](https://aaramirez.github.io/ia-responsable/temario.html). Resuelve una cosa concreta: que una capacidad de IA se construya una vez, se gobierne en un solo lugar y llegue a todos los que deban recibirla.

## El principio

**Una capacidad de IA se construye una vez, se gobierna en un solo lugar y llega a todos.**

Cada área que arma su propia solución repite el mismo trabajo y deja sus propios huecos de identidad, costo y datos. Una plataforma lo hace una vez: cada persona entra con su identidad, cada uso pasa por una regla escrita en un archivo y deja un registro. El resto del curso construye esa plataforma pieza por pieza, empezando en el capítulo 2 por el mapa de sus planos y puertas.

## Pruébate

### Pruébate

- **¿Cuáles son los cuatro problemas que aparecen cuando cada área usa la IA por su cuenta?**
  Respuesta: Cuentas personales (IA en la sombra), claves compartidas, datos que salen a terceros sin contrato y costos que nadie puede atribuir a una persona, equipo o proyecto.
- **¿Por qué la IA en una empresa exige controles que una plataforma de aplicaciones tradicional no tenía?**
  Respuesta: Porque se cobra por uso (un bucle dispara el costo), manda texto a modelos de terceros, tiene comportamiento probabilístico y los agentes eligen herramientas por su cuenta: hacen falta identidad individual por llamada, permisos por herramienta, topes de gasto y registro.
- **¿Qué ganas al escribir una política, un skill o un agente «como código»?**
  Respuesta: Revisión antes de aplicar, historial de quién cambió qué y por qué, reproducibilidad (la plataforma se reconstruye desde Git) y vuelta atrás con un cambio de archivo. También evita la deriva de configuración.
- **¿Qué quiere decir que los agentes proponen y lo determinista ejecuta?**
  Respuesta: Que lo que produce un agente es una propuesta (por ejemplo, una solicitud de cambio), y la validación, la aprobación y la ejecución las hacen piezas que dan siempre el mismo resultado con la misma entrada: pruebas, políticas y un ejecutor automático.
- **Un agente tiene autonomía L4 para reindexar una fuente de conocimiento. ¿Puede reindexar cualquier fuente?**
  Respuesta: No. Un nivel de autonomía no otorga permisos: la política sigue evaluando identidad, recurso, operación y contexto, y puede negar una fuente concreta.
- **¿Qué conserva la empresa y qué alquila?**
  Respuesta: Conserva sus skills, políticas, configuraciones, evaluaciones y los registros de conocimiento y decisiones; alquila los modelos, los clientes y las piezas de la plataforma, que debe poder cambiar mediante alias y contratos estables.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo detecta una herramienta de GitOps que lo que corre difiere del repositorio, y cuándo conviene que corrija sola la diferencia y cuándo solo avise?
   Pista: busca «Argo CD self-heal drift detection».
2. ¿Qué es un proxy de salida (*egress proxy*) y qué puede ver del tráfico HTTPS de la empresa?
   Pista: busca «forward proxy TLS inspection».
3. ¿Cómo convierte un modelo de lenguaje un texto en tokens y por qué se cobra por token?
   Pista: busca «tokenización byte pair encoding».
4. ¿Cómo se comprueba, con evidencia, que la separación de funciones (quien propone no aprueba ni ejecuta) se cumple en un proceso real de una empresa?
   Pista: busca «segregation of duties audit evidence».
5. ¿Qué es un inicio de sesión único (SSO) y qué problema resuelve frente a una cuenta por aplicación?
   Pista: busca «single sign-on qué es».

## Para saber más

### Para saber más

- [CNCF Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/) · qué es una plataforma interna y qué capacidades ofrece, en inglés
- [Platform Engineering Community](https://platformengineering.org/) · artículos y casos sobre ingeniería de plataformas, en inglés
- [OWASP Top 10 para aplicaciones con modelos de lenguaje](https://owasp.org/www-project-top-10-for-large-language-model-applications/) · riesgos de seguridad de la IA generativa, en inglés
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) · marco de gestión de riesgos de IA, en inglés
