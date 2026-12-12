---
titulo: "La arquitectura de referencia: planos, puertas y registros"
curso: "Plataforma agéntica empresarial"
posicion: "Capítulo 02 de 25"
url: https://aaramirez.github.io/plataforma-agentica-empresarial/02-arquitectura-de-referencia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La arquitectura de referencia: planos, puertas y registros

*Una plataforma de IA no es una sola cosa: es cuatro planos con trabajos distintos, tres puertas por las que pasa todo lo que hace un empleado o un agente, y un conjunto de piezas que atraviesan todo. Este capítulo dibuja ese mapa y explica por qué lo que administra la plataforma no puede ser lo único que permite administrarla.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/02-arquitectura-de-referencia.html.

## El plano de trabajo (*workload plane*): lo que usan los empleados

En el capítulo 1, Adrián recorrió la plataforma de punta a punta: entró, recibió modelos, instaló un skill, trabajó y dejó rastro. Para que esa demostración se convierta en una plataforma que crece sin volverse inmanejable, hace falta un mapa que diga qué pieza vive dónde y qué le está permitido tocar. Ese mapa se organiza en **planos** (*planes*): grupos de piezas que tienen un mismo trabajo, un mismo público y un mismo riesgo.

> **Imagínalo así.** Piensa en la plataforma como una ciudad. El **plano de trabajo** son las calles, oficinas y casas donde la gente vive y trabaja todos los días. El **plano de administración** es la alcaldía: arregla las calles, abre una avenida nueva, cambia un semáforo. El **plano de control** es el catastro y el registro civil: dice qué edificios existen, quién vive en cada uno y qué reglas aplican. El **plano de recuperación** es el cuerpo de bomberos con su propia planta eléctrica y su propia radio: tiene que funcionar justo cuando la ciudad se quedó sin luz, así que no puede depender de ella. Cada plano tiene un público distinto, un nivel de riesgo distinto y, sobre todo, no se mezclan: un vecino no entra a la alcaldía a cambiar un semáforo, y la radio de los bomberos no pasa por la central eléctrica que se apagó.

El **plano de trabajo** (*workload plane*) es lo que usan los empleados para hacer su trabajo con IA. Es el plano con más tráfico y con los permisos más acotados, porque lo usan cientos de personas todos los días. Contiene:

- **Los clientes del empleado**: un agente de código (OpenCode es un ejemplo) y un chat empresarial (LibreChat es otro). En el capítulo 7 se configuran.
- **Las tres puertas**, que se ven en la sección de este capítulo dedicada a ellas: la de modelos, la de herramientas de negocio y la de conocimiento.
- **Los skills instalados y los agentes de negocio**: lo que el empleado recibió de la plataforma y usa, como `architecture-review` o `agente-atencion`.

Lo que **no** hay en el plano de trabajo es la capacidad de cambiar la plataforma. Adrián puede pedirle a un modelo que revise una arquitectura; no puede, desde ahí, publicar un skill nuevo, subir su presupuesto ni cambiar una política. Para eso existe otro plano.

La tabla siguiente resume los cuatro planos de este capítulo. Se completa a medida que avanzan las secciones:

| Plano | Responsabilidad | Quién lo usa | Piezas de ejemplo | Capítulos |
|---|---|---|---|---|
| Trabajo (*workload*) | Hacer el trabajo con IA | Los 800 empleados y sus agentes | OpenCode, LibreChat, puertas, skills instalados | 4 a 7, 9, 10, 12 |
| Administración (*management*) | Cambiar la plataforma de forma gobernada | Agentes administrativos y administradores | Agentes administrativos, puerta de administración, GitOps | 13 a 15 |
| Control (*control*) | Decir qué existe y quién lo usa | Las puertas y el plano de administración | Registros, políticas | 8 |
| Recuperación (*recovery*) | Volver a operar sin depender de la IA | Humanos con acceso de emergencia | Respaldos, acceso de emergencia, monitoreo externo | 16 |

*Diagrama: **Los cuatro planos y sus piezas.** Arriba, la gobernanza humana (la dueña de la plataforma, seguridad y finanzas), que decide y aprueba. En el centro, de abajo hacia arriba: el plano de trabajo, con los clientes del empleado y las tres puertas; el plano de control, con los registros y las políticas que las puertas consultan; y el plano de administración, con los agentes administrativos y su propia puerta, que cambia el plano de control mediante Git. A la izquierda, el plano de recuperación, separado, con acceso humano de emergencia, respaldos y monitoreo externo, que llega al de trabajo y al de administración sin pasar por ellos. A la derecha, las piezas transversales (identidad, secretos, auditoría) que todos los planos usan. Los trazos sólidos son llamadas normales y los punteados, caminos de emergencia.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/02-arquitectura-de-referencia.html#02-diagrama-1))

## El plano de administración (*management plane*): agentes administrativos, políticas, GitOps y aprobaciones

Si el plano de trabajo es donde se usa la plataforma, el **plano de administración** (*management plane*) es donde se cambia. Allí viven las operaciones que modifican algo: publicar un skill, dar de alta a una persona, cambiar un presupuesto, rotar una credencial, volver un servicio a una versión anterior. Sus piezas son:

- **Los agentes administrativos** (*management agents*): agentes con identidad de servicio propia, un dueño humano y permisos específicos, que investigan y proponen. El equipo inicial son cuatro: `platform-manager`, `capability-manager`, `security-manager` y `finops-manager`. A diferencia de los agentes de negocio, que generan valor para los empleados, estos administran la plataforma misma. El capítulo 13 los presenta.
- **Una puerta de herramientas propia**, la **puerta MCP de administración** (MCP, *Model Context Protocol*, es el estándar con que los agentes descubren y llaman herramientas), separada de la de negocio: otra dirección (`https://admin-mcp.empresa.ejemplo/mcp`), otra red y otras credenciales. Una herramienta como `budgets_update` o `credentials_rotate` no existe en la puerta que usan los empleados.
- **GitOps y aprobaciones**: los cambios no se aplican «a mano» sobre los servidores. Pasan por Git, por pruebas y por una aprobación atada al cambio concreto, y un ejecutor automático los aplica. **GitOps** es la práctica de usar un repositorio de Git como fuente de verdad de lo que debe correr y un controlador que lo aplica y lo mantiene; el capítulo 15 la desarrolla.
- **Las políticas de administración**: reglas que dicen qué puede proponer, qué puede ejecutar con aprobación y qué no puede hacer nunca cada agente.

Dos reglas definen el plano. La primera es de **reparto de roles**: quien propone, quien aprueba y quien ejecuta un cambio crítico son actores distintos (capítulo 1). La segunda es de **techo**: ningún agente puede elevar sus propios privilegios, cambiar sus políticas de autorización, borrar la auditoría ni desactivar los controles que lo supervisan. Estas dos reglas son la razón por la que el plano de administración puede incluir agentes sin convertirse en un riesgo: aunque un agente se equivoque o lo manipulen, lo que puede producir es una propuesta, y el techo no se mueve.

Encima de los dos planos está lo que no es tecnología: la **gobernanza humana** (*human governance*). Una persona con nombre es dueña de cada agente administrativo (Rubén de `platform-manager` y `capability-manager`, Irene de `security-manager`, Matías de `finops-manager`), y las aprobaciones críticas las firma alguien de carne y hueso. Los agentes apoyan la operación; no sustituyen la rendición de cuentas.

## El plano de control (*control plane*): registros y políticas que dicen qué existe y quién lo usa

El tercer plano genera confusión por su nombre. En Kubernetes y en las redes, «plano de control» designa el componente que decide cómo se programa o enruta el tráfico. Aquí significa algo más sencillo y distinto: es el **plano de control** (*control plane*) de la plataforma, el conjunto de **registros** y **políticas** que declaran qué existe y quién puede usarlo. Es el catastro de la ciudad.

Los registros son ocho, y el capítulo 8 los explica uno por uno. Aquí basta con la idea:

| Registro | Qué declara |
|---|---|
| De modelos | Los alias autorizados, su costo y sus capacidades |
| De skills | Los procedimientos reutilizables y sus versiones |
| De herramientas | Las acciones disponibles, su autenticación y sus permisos |
| De agentes | La composición de cada agente: modelo, skills, herramientas y límites |
| De conocimiento | Las fuentes, sus dueños y su clasificación |
| De casos de uso | El problema, el dueño, el riesgo y el beneficio de cada uso |
| De flujos | Los procesos, sus disparadores y sus aprobaciones |
| De evaluaciones | Los conjuntos de prueba y los criterios de aceptación |

Un registro no es una base de datos más: es una **declaración versionada**. Por ejemplo, el alias `enterprise-code` podría verse así en el registro de modelos (formato corporativo propuesto, no un estándar):

```
# registries/models/enterprise-code.yml
alias: enterprise-code
uso: agente de código
precio_usd_por_millon: {entrada: 3, salida: 15}   # precios del curso, no de un proveedor
grupos: [grp-ai-piloto, grp-plataforma-admin]
estado: activo
```

La relación entre los planos se entiende con tres frases. El plano de **administración cambia** el plano de control (por ejemplo, agrega un modelo o retira una versión de un skill) a través de Git. El plano de **trabajo lee** el plano de control (la puerta de modelos consulta qué alias existen y para qué grupos). Y el plano de control **no ejecuta nada**: solo dice qué hay. Esa separación es la que permite responder, sin mirar ningún servidor, «¿qué agentes usan este modelo?» o «¿quién se afecta si retiro este skill?».

## El plano de recuperación (*recovery plane*): volver a operar sin depender de la IA

El **plano de recuperación** (*recovery plane*) es el que se usa cuando todo lo demás falló, incluida la parte que debería arreglarlo. Sus piezas son deliberadamente aburridas:

- **Acceso humano de emergencia** (*break-glass*, «rompa el vidrio»): unas pocas cuentas guardadas, con doble custodia, que dan acceso directo a los servicios y se usan solo en una emergencia. Cada uso queda registrado y dispara una revisión posterior.
- **Scripts y runbooks convencionales**: procedimientos escritos para ejecutarlos una persona con una terminal, sin un agente de por medio.
- **Respaldos con restauración probada**: de las bases de datos y de la configuración que no está en Git.
- **Monitoreo externo**: un servicio de vigilancia que no corre dentro de la plataforma, de modo que pueda avisar cuando la plataforma entera cae.

El criterio de diseño es una frase: *siempre existe un camino humano y convencional para volver a operar*. «Humano» porque no depende de agentes; «convencional» porque usa herramientas que cualquier ingeniero de guardia conoce, no una pieza nueva de IA. El capítulo 16 lo detalla, con el tiempo objetivo de recuperación (*Recovery Time Objective*, RTO: cuánto puede tardar en volver a operar), el punto objetivo de recuperación (*Recovery Point Objective*, RPO: cuántos datos recientes se aceptan perder) y el interruptor de corte.

## Las tres puertas: de modelos, de herramientas de negocio y de conocimiento

Todo lo que hace un empleado o un agente en el plano de trabajo cruza una de tres puertas. Una **puerta** (*gateway*) es una pieza que se interpone entre quien pide y el recurso, y que decide, registra y traduce. Hay una por cada tipo de recurso:

| Puerta | Qué protege | Qué decide |
|---|---|---|
| **De modelos** (*model gateway*), capítulo 5 | Los modelos de lenguaje | Qué alias puede usar la persona, con qué cuota y presupuesto, y a qué modelo se enruta |
| **De herramientas de negocio** (*business MCP gateway*), capítulo 10 | Las APIs de los sistemas de la empresa | Si esta persona puede llamar a esta herramienta, sobre este recurso, con estos argumentos |
| **De conocimiento** (*knowledge gateway*), capítulo 12 | Los documentos y datos autorizados | Qué fragmentos puede ver la persona, según los permisos originales de cada documento |

En la empresa ficticia, la de modelos vive en `https://llm.empresa.ejemplo/v1` y la de herramientas de negocio en `https://mcp.empresa.ejemplo/mcp`; la de conocimiento es un servicio detrás de la misma identidad.

Las tres tienen la misma anatomía. Cada petición que cruza una puerta sigue el mismo orden: **autenticar** (¿quién eres?), **autorizar** (¿puedes hacer esto?), **resolver la credencial** (conseguir la clave o el token que el sistema destino necesita, sin entregársela al que pide), **ejecutar**, **auditar** y **devolver** el resultado autorizado. La puerta de modelos, por ejemplo, recibe una llamada como esta (ilustrativa; la dirección es ficticia):

```
POST /v1/chat/completions HTTP/1.1
Host: llm.empresa.ejemplo
Authorization: Bearer <clave virtual de la persona>
Content-Type: application/json

{"model": "enterprise-fast",
 "messages": [{"role": "user", "content": "Resume este ticket en dos líneas"}]}
```

Se la puede leer línea por línea. La primera dice que es una petición de conversación al estilo OpenAI (por qué casi todo habla ese idioma se explica en el capítulo 5). `Authorization` lleva la **clave virtual** de la persona, no una clave de proveedor: así la puerta sabe quién llama. En el cuerpo, `model` pide un **alias** (`enterprise-fast`), no un modelo de un proveedor concreto: la puerta decide a qué modelo real se enruta. Y la puerta de herramientas recibe, en el protocolo MCP, un mensaje en **JSON-RPC** (*JSON Remote Procedure Call*, un formato en JSON para pedir que se ejecute una función remota) como este:

```
{"jsonrpc": "2.0", "id": 7, "method": "tools/call",
 "params": {
   "name": "ticket_search",
   "arguments": {"customer_id": "C-48213", "status": "open"}}}
```

Aquí el agente pide la herramienta `ticket_search` con sus argumentos. La puerta no se limita a reenviarlo: comprueba quién es la persona, si el grupo puede usar esa herramienta, si los argumentos son válidos y recién entonces usa una credencial de corta vida para llamar al sistema de tickets. El agente nunca ve esa credencial. MCP se explica a fondo en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/10-mcp.html).

*Diagrama: **Una petición cruza una puerta.** Siete participantes de izquierda a derecha: el cliente (una persona o un agente), la puerta, la identidad, las políticas, la bóveda de secretos, el destino (un modelo o una API) y la auditoría. La petición llega a la puerta con una credencial. La puerta autentica (①: la identidad le devuelve quién es y a qué grupos pertenece), autoriza (②: las políticas responden permitir o negar), pide una credencial corta a la bóveda (③), ejecuta la llamada en el destino (④), escribe un evento de auditoría (⑤) y devuelve el resultado autorizado (⑥). Las flechas punteadas son respuestas. A la derecha, las tres fases: decidir, actuar y cerrar. El cliente nunca ve la credencial del paso ③. El tiempo corre hacia abajo.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/02-arquitectura-de-referencia.html#02-diagrama-6))

La puerta de **conocimiento** completa el trío con una idea que se ve en el capítulo 12: la recuperación de documentos (*retrieval-augmented generation*, RAG, buscar fragmentos relevantes para que el modelo responda con ellos) debe respetar la **lista de control de acceso** (*access control list*, ACL) original de cada documento. Dos personas hacen la misma pregunta y reciben fragmentos distintos, porque no pueden abrir los mismos documentos. La técnica de RAG en sí está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/08-rag.html).

*Diagrama: **Las tres puertas y lo que cruzan.** A la izquierda, tres clientes distintos: un empleado en OpenCode, un agente de negocio en LibreChat y un agente administrativo. En el centro, las puertas: de modelos, de herramientas de negocio y de conocimiento, más la puerta de administración, separada y en su propia franja. A la derecha, lo que protegen: modelos de proveedores aprobados, las APIs de los sistemas (CRM, tickets, facturación, repositorios) y los datos autorizados. Debajo, tres barras que cruzan todo: identidad, secretos y auditoría. Cada puerta consulta a la identidad, pide la credencial a la bóveda y escribe en la auditoría.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/02-arquitectura-de-referencia.html#02-diagrama-2))

Antes de pasar a lo transversal, un laboratorio. Arma la arquitectura: coloca cada pieza en su plano y mira qué flujos se rompen cuando falta una o cuando está en el lugar equivocado.

> **Laboratorio interactivo: Arma la arquitectura: cada pieza en su plano**
>
> Elige una pieza (clic o arrastre) y luego el plano donde va. Debajo, cinco flujos reales de la plataforma te dicen si están completos, si les falta una pieza o si alguna está en el plano equivocado. El botón «Ubicar bien todo» muestra la solución.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/02-arquitectura-de-referencia.html#02-lab-1

## Lo transversal: identidad, secretos, auditoría, observabilidad y FinOps

Algunas piezas no pertenecen a un plano: los atraviesan todos. Se llaman **transversales** (*cross-cutting*), y no se duplican por plano. La razón es práctica: si cada plano tuviera su propia identidad, habría dos formas de dar de baja a una persona y una de ellas se olvidaría. Son cinco:

| Pieza transversal | Qué aporta a todos los planos | Ejemplos del mercado | Capítulo |
|---|---|---|---|
| **Identidad** (*identity*) | Quién es cada persona, agente o servicio, con una identidad individual | Entra ID (el directorio de identidad de Microsoft), Keycloak (proveedor de identidad de código abierto) | 4 |
| **Secretos** (*secrets*) | Dónde viven las credenciales originales y cómo se entregan credenciales cortas | Key Vault (la bóveda de secretos de Azure), OpenBao (bóveda de código abierto), un broker de OAuth | 6 |
| **Auditoría** (*audit*) | Un registro inalterable de quién hizo qué, con qué y con qué resultado | El registro de eventos de cada puerta | 18 |
| **Observabilidad** (*observability*) | Métricas, registros y trazas correlacionados por ejecución, persona, agente, skill y versión | OpenTelemetry, Langfuse | 18 |
| **FinOps** (*Financial Operations*, la gestión del costo) | Cuánto cuesta cada persona, agente, skill y tarea, y de quién es esa cuenta | Los costos de la puerta de modelos | 18 |

*Diagrama: **Quién usa qué pieza transversal.** Una matriz: en las filas, los cuatro planos; en las columnas, las cinco piezas transversales. Un círculo lleno dice que el plano usa esa pieza compartida y la nota debajo explica cómo; uno vacío, que no la usa o que la sustituye por una propia. El de recuperación tiene su propia identidad de emergencia y su propio registro, a propósito, para no depender de lo que debe recuperar; el de control no guarda secretos, solo referencias.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/02-arquitectura-de-referencia.html#02-diagrama-3))

Detrás de lo transversal hay un principio de seguridad que conviene nombrar: **Zero Trust** (confianza cero). Significa que ninguna petición se considera segura por venir «de adentro» de la red: cada una se autentica y se autoriza, siempre, con la identidad individual de quien la hace. Por eso la identidad es transversal y no un detalle del plano de trabajo: lo que Adrián puede hacer lo decide quién es, no desde dónde llama.

## Por qué el plano de administración no depende solo de la puerta que administra

Aquí aparece el problema de diseño que justifica separar los planos. Los agentes administrativos usan un modelo de lenguaje para razonar. ¿De dónde lo sacan? Lo natural es: de la puerta de modelos, la misma que usan todos. Funciona bien hasta el día en que la puerta de modelos falla.

Imagina que alguien publica una configuración errónea y la puerta de modelos deja de responder. Quien debería diagnosticarla y repararla es `platform-manager`, pero ese agente necesita `enterprise-reasoning` para pensar, y `enterprise-reasoning` se pide a la puerta que está caída. Es una **dependencia circular**: lo que se rompió es lo único que permitía arreglarlo. La analogía es un mecánico cuyas herramientas están dentro del auto que no arranca.

> **Imagínalo así.** Un hospital tiene una planta eléctrica de emergencia, y esa planta no se enciende con la electricidad de la red: tiene su propio arranque. Sería absurdo que para arrancar el generador hiciera falta la corriente que el generador debe reemplazar. Pasa lo mismo con la IA que administra la IA: el camino para volver a operar no puede pasar por la pieza que se cayó.

La solución no es una pieza mágica sino una regla de diseño: **para cada pieza crítica debe existir un camino de reparación que no dependa de ella**. En la práctica hay tres capas:

1. **El plano de recuperación**, con acceso humano de emergencia y scripts convencionales, que no usa agentes ni la puerta de modelos (sección anterior).
2. **Separación de credenciales y red** entre la puerta de administración y la de negocio, para que una falla o un ataque en una no se propague a la otra.
3. **Opcionalmente, un camino alterno a un modelo** para los agentes administrativos (por ejemplo una segunda instancia de la puerta, con su propia base de datos y configuración, usada solo por la administración). Cuesta más y duplica una pieza, por lo que se agrega solo si la operación lo exige; no es obligatoria si la ruta humana existe.

*Diagrama: **Dependencia circular y ruta independiente.** A la izquierda, el diseño frágil: el agente administrativo depende de la puerta de modelos para razonar y la puerta de modelos solo se repara mediante ese agente; si la puerta cae, no hay forma de repararla. A la derecha, el diseño robusto: el agente sigue siendo el camino normal, pero existe un segundo camino, humano y convencional (acceso de emergencia, scripts y respaldos), que llega a la puerta de modelos sin pasar por el agente ni por ella misma.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/02-arquitectura-de-referencia.html#02-diagrama-4))

> **En la práctica.** **El simulacro de la semana tres.** Con la puerta de modelos ya instalada, Irene hizo una pregunta incómoda en la reunión del equipo: «si se cae LiteLLM, ¿quién arregla LiteLLM?». Rubén respondió que `platform-manager`, y Matías notó el problema: ese agente piensa con `enterprise-reasoning`, que pasa por LiteLLM. Valeria no dejó que la pregunta quedara en el aire. Pidió un simulacro: Rubén apagó la puerta de modelos en el entorno de pruebas y el equipo comprobó qué funcionaba. La conclusión cabía en una línea: sin una ruta de recuperación humana escrita, la plataforma no se podía reparar. Esa semana se agregó el plano de recuperación a la lista de entregables de la fase 1, junto a la puerta de modelos y no después.

La práctica siguiente convierte esa pregunta en un programa de pocas líneas. Declaras las piezas y sus dependencias en un archivo, «caes» una pieza y el programa te dice qué se cae en cascada y si alguien puede repararla.

### Práctica (en la terminal): Revisar si la arquitectura puede repararse sola

Vas a describir la arquitectura de la empresa ficticia en un archivo YAML, a simular la caída de una pieza y a comprobar si existe un camino de reparación que no dependa de la pieza caída. Necesitas Python 3.10 o más reciente. Si ya tienes la carpeta `plataforma` del capítulo 1, entra a ella y activa su entorno (`cd` y `activate`); si no, créala como se muestra.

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

1. Instala la única biblioteca que usa el programa, para leer YAML:

```
pip install pyyaml
```

2. Guarda esta descripción como `arquitectura.yml`:

```
# Piezas de la plataforma de la empresa ficticia, su plano y de qué dependen.
# depende_de: lo que debe estar operativo para que la pieza funcione.
#   Un elemento que es una lista, por ejemplo [a, b], significa «a o b» (alternativas).
# reparado_por: quién puede arreglar la pieza si se cae (también alternativas).
piezas:
  postgres:                    # PostgreSQL: base de datos de la puerta y de otras piezas
    plano: transversal
    depende_de: []
    reparado_por: [platform-manager]
  keycloak:                    # proveedor de identidad (Keycloak)
    plano: transversal
    depende_de: [postgres]
    reparado_por: [platform-manager]
  openbao:                     # bóveda de secretos (OpenBao)
    plano: transversal
    depende_de: []
    reparado_por: [platform-manager]
  proveedor-modelos:           # el modelo externo detrás de los alias
    plano: externo
    depende_de: []
    reparado_por: []
  litellm:                     # puerta de modelos (LiteLLM)
    plano: trabajo
    depende_de: [postgres, keycloak, openbao, proveedor-modelos]
    reparado_por: [platform-manager]
  opa:                         # motor de políticas (Open Policy Agent, OPA)
    plano: control
    depende_de: []
    reparado_por: [platform-manager]
  mcp-negocio:                 # puerta MCP de herramientas de negocio
    plano: trabajo
    depende_de: [keycloak, opa, openbao]
    reparado_por: [platform-manager]
  opencode:                    # cliente de código del empleado
    plano: trabajo
    depende_de: [litellm, mcp-negocio]
    reparado_por: []
  git:                         # repositorio: fuente de verdad de la configuración
    plano: control
    depende_de: []
    reparado_por: []
  argocd:                      # controlador de GitOps (Argo CD)
    plano: administracion
    depende_de: [git]
    reparado_por: [platform-manager]
  mcp-admin:                   # puerta MCP de administración
    plano: administracion
    depende_de: [keycloak, opa, openbao, argocd]
    reparado_por: [platform-manager]
  platform-manager:            # agente administrativo
    plano: administracion
    depende_de: [litellm, mcp-admin]
    reparado_por: []
  ruta-de-emergencia:          # acceso humano y scripts convencionales
    plano: recuperacion
    depende_de: []
    reparado_por: []
```

3. Guarda este programa como `arquitectura.py`:

```
"""Revisa si la arquitectura puede repararse a sí misma cuando se cae una pieza.

Lee arquitectura.yml, marca como caídas las piezas que pasas en la línea de comandos y calcula:
  1. qué piezas dejan de funcionar en cascada (todo lo que depende de ellas),
  2. si existe algún reparador que siga funcionando para cada pieza caída.
Uso: python arquitectura.py litellm        (puedes pasar varias piezas)
"""
import sys

import yaml

with open("arquitectura.yml", encoding="utf-8") as f:
    piezas = yaml.safe_load(f)["piezas"]

caidas = set(sys.argv[1:])
desconocidas = caidas - set(piezas)
if desconocidas:
    sys.exit(f"No existen: {', '.join(sorted(desconocidas))}. Piezas válidas: {', '.join(piezas)}")

def operativa(nombre, memo={}):
    """Una pieza funciona si no está caída y cada una de sus dependencias tiene alguna alternativa operativa."""
    if nombre in memo:
        return memo[nombre]
    ok = nombre not in caidas
    for dep in piezas[nombre].get("depende_de", []):
        alternativas = dep if isinstance(dep, list) else [dep]
        ok = ok and any(operativa(a) for a in alternativas)
    memo[nombre] = ok
    return ok

print(f"Piezas caídas: {', '.join(sorted(caidas)) or 'ninguna'}\n")
print("Estado por plano:")
planos = {}
for nombre, datos in piezas.items():
    planos.setdefault(datos["plano"], []).append(nombre)
for plano, nombres in planos.items():
    marcas = [f"{n} {'ok' if operativa(n) else 'CAÍDA'}" for n in nombres]
    print(f"  {plano:14} " + " | ".join(marcas))

print("\nCamino de reparación de cada pieza caída:")
problemas = 0
for nombre in sorted(caidas):
    reparadores = piezas[nombre].get("reparado_por", [])
    vivos = [r for r in reparadores if operativa(r)]
    if vivos:
        print(f"  {nombre}: se repara con {', '.join(vivos)}")
    else:
        problemas += 1
        print(f"  {nombre}: SIN CAMINO. Reparadores declarados: {reparadores or 'ninguno'}, y ninguno funciona con esta caída")
print("\nResultado:", "la arquitectura se puede reparar" if not problemas else f"{problemas} pieza(s) que nadie puede reparar")
```

4. Cae la puerta de modelos y mira el resultado:

```
# Windows
python arquitectura.py litellm

# macOS y Linux
python3 arquitectura.py litellm
```

5. Arregla el diseño. En `arquitectura.yml`, cambia el `reparado_por` de `litellm`, `keycloak` y `openbao` para que quede `[platform-manager, ruta-de-emergencia]`, y vuelve a correr el programa con las tres piezas caídas a la vez:

```
# Windows
python arquitectura.py litellm keycloak openbao

# macOS y Linux
python3 arquitectura.py litellm keycloak openbao
```

**Qué observar:** en el paso 4 caen `litellm`, `opencode` y `platform-manager` (el agente depende de la puerta), y el programa informa «SIN CAMINO»: el único reparador declarado es el agente, que también cayó. Es la dependencia circular de la sección. En el paso 5, `ruta-de-emergencia` no depende de nada, así que sigue operativa y el resultado cambia a «la arquitectura se puede reparar». Prueba también a caer `argocd` o `postgres` y fíjate en cuántas piezas arrastran. Es un modelo mínimo: no sustituye una prueba real de restauración, que el capítulo 16 trata.

## Los dos planos que se agregan al final del curso: mejora continua y aprendizaje del comportamiento

Los cuatro planos anteriores bastan para operar una plataforma. Falta una pregunta: ¿cómo mejora? Si la plataforma solo se vigila para que no se caiga, nunca se vuelve mejor. El diseño completo agrega dos planos más (seis en total), que el curso construye en su sexta parte y que aquí solo se ubican en el mapa:

- El **plano de mejora continua** (*continuous improvement plane*) observa, analiza, planifica, ejecuta, valida y aprende, aplicado a la infraestructura, los servicios y los procesos. Se inspira en el ciclo PDCA (*Plan-Do-Check-Act*, planificar-hacer-verificar-actuar), en MAPE-K (*Monitor-Analyze-Plan-Execute* sobre una base de conocimiento, un modelo de computación autónoma de IBM) y en las prácticas de ingeniería de confiabilidad de sitios (*site reliability engineering*, SRE). Capítulo 21.
- El **plano de aprendizaje del comportamiento** (*behavioral learning plane*) evalúa **lo que hizo cada agente**, de negocio o administrativo, y mejora su comportamiento de forma controlada: del fallo a su causa y de la causa a la pieza que se cambia. Capítulos 22 y 23.

Los dos no son servicios nuevos que se instalan: son **ciclos** que usan los registros, las evaluaciones y los agentes que ya existen, y se asumen primero como skills de los cuatro agentes administrativos. Por eso aparecen al final y con líneas punteadas en el mapa de los seis planos. Funcionan con tres ciclos que conviene distinguir ya:

| Ciclo | Qué cuida | Pregunta que responde |
|---|---|---|
| Operacional (*operational loop*) | Disponibilidad y funcionamiento | ¿La plataforma funciona? |
| De producto (*product loop*) | Capacidades y valor | ¿Entrega lo que la empresa necesita? |
| De aprendizaje del comportamiento (*behavioral learning loop*) | Competencia y comportamiento de los agentes | ¿Cada agente hace mejor su trabajo? |

*Diagrama: **Los seis planos y los tres ciclos: los cuatro de la arquitectura más los dos que se agregan al final.** A la izquierda, los cuatro planos de la arquitectura (trabajo, administración, control y recuperación). Sobre ellos, con línea punteada, los dos planos que se agregan: el de mejora continua, que mira a los tres, y el de aprendizaje del comportamiento, que mira sobre todo a los agentes de trabajo y de administración y alimenta al de mejora continua. A la derecha, los tres ciclos y la pieza que cada uno cuida. La línea punteada indica que estos planos proponen cambios y no ejecutan: sus propuestas pasan por Git, las políticas y las aprobaciones del plano de administración.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/02-arquitectura-de-referencia.html#02-diagrama-5))

El principio que cierra la arquitectura es una exigencia de diseño: ningún agente de la empresa debería existir sin un mecanismo para evaluar su trabajo y mejorar su comportamiento de forma controlada. Antes de llegar a ese punto, hay que dominar los cuatro planos de este capítulo.

Un laboratorio final recorre una petición por las puertas. Elige quién la hace y mira por qué piezas pasa y qué credencial circula en cada tramo, y qué cambia si la puerta de modelos está caída.

> **Laboratorio interactivo: Sigue una petición: por qué puertas pasa**
>
> Elige quién hace la petición (un empleado, un agente de negocio o un agente administrativo) y cuál. Se dibuja el recorrido pieza por pieza, con la puerta, la credencial y quién decide en cada tramo. Activa «Puerta de modelos caída» para ver hasta dónde llega la petición y qué camino queda.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/02-arquitectura-de-referencia.html#02-lab-2

Con este mapa en la mano, los capítulos siguientes no agregan piezas al azar: cada una ocupa un lugar en un plano y se conecta con las demás por una puerta o por lo transversal. El siguiente capítulo ayuda a decidir qué tecnología ocupa cada lugar.

## El principio

**Planos separados: lo que se administra no puede ser lo único que permite administrarlo.**

Cada plano tiene su público, su riesgo y su camino de reparación, y las piezas transversales (identidad, secretos, auditoría) se comparten para que haya un solo lugar donde revocar y reconstruir. Si el agente que repara la plataforma depende de la pieza que se cayó, no hay reparación posible; por eso siempre existe un camino humano y convencional. El capítulo 3 ayuda a decidir qué tecnología ocupa cada lugar del mapa.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre el plano de trabajo y el de administración?**
  Respuesta: El de trabajo es lo que usan los empleados para hacer su trabajo con IA (clientes, puertas, skills instalados); el de administración es donde se cambia la plataforma (publicar un skill, cambiar un presupuesto), con agentes administrativos, su puerta separada, Git y aprobaciones.
- **¿Qué significa «plano de control» en este curso y en qué se distingue del de Kubernetes?**
  Respuesta: Aquí es el conjunto de registros y políticas que declaran qué existe y quién lo usa (el catastro de la plataforma). En Kubernetes y redes designa el componente que programa o enruta el tráfico. El de la plataforma no ejecuta nada: solo dice qué hay.
- **¿Cuáles son las tres puertas y qué protege cada una?**
  Respuesta: La de modelos (los modelos de lenguaje, con alias, cuotas y presupuestos), la de herramientas de negocio (las APIs de los sistemas, con autorización en cada llamada) y la de conocimiento (los documentos, respetando los permisos originales).
- **¿Por qué la identidad, los secretos y la auditoría son transversales y no se duplican por plano?**
  Respuesta: Porque si cada plano tuviera su propia identidad habría dos formas de dar de baja a alguien y una se olvidaría; una sola identidad y un solo registro dan un solo lugar para revocar y para reconstruir lo que pasó.
- **Describe la dependencia circular del plano de administración.**
  Respuesta: Los agentes administrativos razonan con un modelo que se pide a la puerta de modelos; si la puerta cae, el agente que debería repararla no puede pensar. Se rompe lo único que permitía arreglarlo.
- **¿Qué tres capas evitan esa dependencia circular?**
  Respuesta: El plano de recuperación (acceso humano de emergencia, scripts convencionales y respaldos), la separación de credenciales y red entre las puertas de negocio y administración, y, opcionalmente, un camino alterno a un modelo para los agentes administrativos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el reparto de secretos de Shamir y por qué lo usan las bóvedas para la «doble custodia» de las claves de emergencia?
   Pista: busca «Shamir secret sharing vault unseal».
2. ¿Qué significa que un registro de auditoría sea «inalterable» y cómo se logra técnicamente?
   Pista: busca «append-only log WORM audit».
3. ¿Qué es un plano de datos y qué relación tiene con los planos de control y de gestión en redes (por ejemplo, SDN)?
   Pista: busca «data plane control plane management plane SDN».
4. ¿Qué transportes define MCP (stdio y HTTP) y en qué se diferencian?
   Pista: busca «MCP transports stdio streamable HTTP».
5. ¿Cómo se aplica el ciclo MAPE-K en sistemas autoadaptativos reales y qué límites tiene frente a un operador humano?
   Pista: busca «MAPE-K self-adaptive systems limitations».

## Para saber más

### Para saber más

- [Model Context Protocol](https://modelcontextprotocol.io/) · el estándar con que los agentes descubren y llaman herramientas, en inglés
- [NIST SP 800-207: Zero Trust Architecture](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf) · definición de referencia de la arquitectura de confianza cero, en inglés
- [CNCF Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/) · capacidades de una plataforma interna, en inglés
- [Keycloak](https://www.keycloak.org/) · ejemplo de proveedor de identidad de código abierto, en inglés
