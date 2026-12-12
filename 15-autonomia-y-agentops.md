---
titulo: "Autonomía por operación y AgentOps como código"
curso: "Plataforma agéntica empresarial"
posicion: "Capítulo 15 de 25"
url: https://aaramirez.github.io/plataforma-agentica-empresarial/15-autonomia-y-agentops.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Autonomía por operación y AgentOps como código

*Decir que un agente administra la plataforma no dice cuánto puede hacer solo. La autonomía se decide operación por operación, con niveles que van de solo mirar a remediar sin preguntar, y cada cambio viaja por un camino de Git, pruebas, política, aprobación y ejecución determinista donde el agente propone y nunca decide.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/15-autonomia-y-agentops.html.

## Seis niveles: observar, recomendar, preparar, ejecutar con aprobación, ejecutar con límites y remediar lo preautorizado

«Autonomía» es una palabra engañosa porque suena a interruptor: el agente es autónomo o no lo es. En una plataforma real nunca es así. El mismo agente puede reiniciar un servicio sin preguntar a nadie y, en el mismo minuto, necesitar permiso humano para tocar un presupuesto. La autonomía es una propiedad **de la operación**, no del agente.

> **Imagínalo así.** Piensa en un practicante nuevo en un hospital. Puede mirar las historias clínicas (observar). Puede decirle al médico qué le parece que tiene el paciente (recomendar). Puede dejar preparada la orden para que el médico la firme (preparar). Con el tiempo, puede aplicar una vacuna rutinaria con la firma previa del médico (ejecutar con aprobación), después administrar sin preguntar lo que está en el protocolo y dentro de las dosis (ejecutar con límites) y, por último, actuar de inmediato ante una emergencia conocida y avisar después (remediar lo preautorizado). Nadie le da todo a la vez, y la confianza se gana por tipo de acto.

La plataforma define **seis niveles de autonomía** (*autonomy levels*), de L0 a L5. Cada uno describe qué puede hacer el agente por su cuenta y quién o qué lo controla.

*Diagrama: **Los niveles de autonomía por operación.** De arriba abajo, más autonomía. Los tres primeros (azul) no cambian nada por sí mismos: observan, recomiendan o dejan un cambio preparado. En L3 (naranja) el agente ejecuta, pero solo con una aprobación humana explícita. En L4 y L5 (verde y rosa) ejecuta sin preguntar, y por eso la política le pone topes: qué, cuánto, cuándo y que sea reversible.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/15-autonomia-y-agentops.html#15-diagrama-1))

| Nivel | Nombre | Qué hace el agente | Ejemplo en la plataforma |
|---|---|---|---|
| L0 | Observación | Consulta y reporta | Consultar el consumo de un grupo |
| L1 | Recomendación | Explica qué haría y por qué | Sugerir un alias más barato para una tarea |
| L2 | Preparación | Deja el cambio listo sin aplicarlo | Abrir un *pull request* |
| L3 | Ejecución con aprobación | Aplica tras un sí explícito | Actualizar un presupuesto, publicar un skill |
| L4 | Ejecución con límites | Aplica solo, dentro de topes | Reindexar una fuente de conocimiento autorizada |
| L5 | Remediación preautorizada | Corrige un fallo conocido y avisa | Reiniciar un servicio no crítico |

Con los tres primeros niveles el riesgo es casi nulo, porque un humano decide siempre. El salto de riesgo está entre L2 y L3, y otra vez entre L3 y L4: en L3 hay una persona que mira cada acto; en L4 la persona mira la **regla** una sola vez y confía en que se cumpla. Por eso L4 y L5 exigen más: una acción reversible o de efecto acotado, una ventana de tiempo, un límite de cantidad y un aviso inmediato.

Un error frecuente es pensar en los niveles como una escalera que se sube por mérito: «el agente lleva tres meses sin errores, lo pasamos a L4». Hay que preguntar primero por la operación: reiniciar un servicio no crítico puede ser L5 desde el primer día porque el peor caso es un reinicio innecesario; rotar una credencial no debería pasar de L3 nunca, porque el peor caso es irreversible. El nivel máximo de cada skill está en su ficha (capítulo 14) y es una decisión de riesgo, no de confianza en el agente.

## Los niveles no otorgan permisos: la autorización depende de identidad, recurso, operación, contexto y política

Aquí está la confusión más peligrosa del tema: **un nivel no da permiso a nadie**. Que el skill `service-recovery` declare «L5 para servicios no críticos» no autoriza nada. Lo que autoriza o no es la **política** (capítulo 10), que decide cada llamada con cinco datos:

- **identidad**: quién llama (el agente `platform-manager`, con su identidad de servicio);
- **recurso**: sobre qué (el servicio `libreria-docs`, marcado como no crítico);
- **operación**: qué hace (`services_restart`);
- **contexto**: en qué circunstancia (en horario laboral, sin otro cambio en curso, con menos de tres reinicios en la última hora);
- **política**: la regla vigente, escrita como código y versionada.

El nivel es, entonces, un **techo de diseño** que escribe quien redacta el skill. La política es el **permiso efectivo**, y siempre es el más estricto de los dos. Si el skill dice L5 y la política dice «solo con aprobación», gana la política. Si la política permitiera más que el skill, el skill no lo usaría, porque su ficha dice L3.

Por esa razón los niveles no sustituyen a la autorización sino que la **complementan**: sirven para que las personas hablen de riesgo con un vocabulario común, y para que la cadena de publicación pueda revisar que un skill nuevo no pretenda más autonomía que la que su operación tolera.

> **Laboratorio interactivo: Simulador de autonomía**
>
> Asigna un nivel a cada una de las diez operaciones de administración. La política tiene un techo por operación: si pides más, te lo baja. Mira cuántas operaciones al mes pasan solas, cuántas piden aprobación, cuánto trabajo humano queda y cómo sube el riesgo residual. Prueba las tres configuraciones de ejemplo y busca la que baja el trabajo sin tocar las operaciones irreversibles.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/15-autonomia-y-agentops.html#15-lab-1

## Proponer, aprobar y ejecutar: tres actores distintos

La segunda regla de fondo es separar tres papeles que en un sistema ingenuo son uno solo:

- **Quien propone**: el agente administrativo. Investiga, prepara y explica.
- **Quien aprueba**: una persona con el rol adecuado, que ve exactamente qué se va a cambiar.
- **Quien ejecuta**: un mecanismo determinista (un ejecutor de GitOps, un flujo de trabajo) que aplica lo aprobado, tal cual.

*Diagrama: **Tres actores, tres casillas.** Quien propone puede leer, analizar y preparar, pero no aprobar su propio cambio ni escribir en producción. Quien aprueba puede decir sí o no, pero no es quien propuso y su sí está atado a parámetros concretos. Quien ejecuta aplica lo aprobado sin decidir ni improvisar. En un cambio dado, nadie ocupa dos casillas.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/15-autonomia-y-agentops.html#15-diagrama-2))

¿Por qué tres y no dos? Si el que propone también ejecuta, la aprobación es una formalidad que el agente puede saltarse con un error o por una instrucción inyectada (capítulo 10). Si el que aprueba también ejecuta, hay un solo punto de falla humano. Si el ejecutor «interpreta» lo que se aprobó, deja de ser determinista y vuelve a ser un agente. La separación hace que **comprometer una pieza no baste**: para que un cambio dañino llegue a producción se necesitaría un agente que proponga mal, una persona que apruebe sin mirar y un ejecutor que no verifique, todo a la vez.

Es el mismo principio de «segregación de funciones» de la contabilidad: quien registra una factura no es quien autoriza el pago. El capítulo 9 de [Cómo construir un arnés](https://aaramirez.github.io/arneses/09-humano-en-el-bucle.html) explica cómo se diseña la interrupción humana en el bucle de un solo agente; aquí se trata del caso de toda la plataforma.

## El camino de un cambio: pull request, CI/CD, políticas, aprobación, ejecutor GitOps y verificación

El mecanismo que hace cumplir la separación es **un camino único para cambiar la plataforma**, que pasa por Git. Un cambio, venga de un humano o de un agente, recorre ocho etapas:

1. **Un agente propone.** Su acción final no es tocar un servicio, sino escribir un cambio en Git.
2. **Pull request.** Un **pull request** (*pull request*, solicitud de cambio) deja el cambio visible, comentable y revisable. La cuenta del agente solo puede abrirlo en una rama, no fusionarlo en la rama principal. Un archivo **CODEOWNERS** puede exigir que ciertas carpetas, como `policies/`, siempre las revise seguridad.
3. **Pruebas de CI.** La **integración continua** (*continuous integration*, CI) corre las pruebas del manifiesto, el escaneo de secretos y las evaluaciones del capítulo 20.
4. **Política.** Un motor de políticas (capítulo 10) comprueba reglas como «ningún agente amplía sus propios permisos».
5. **Aprobación**, cuando el nivel o el riesgo lo piden.
6. **Ejecutor GitOps.** Aplica en los servicios lo que quedó en la rama principal.
7. **Verificación.** Comprueba que el cambio hizo lo esperado, o revierte.
8. **Auditoría**, con todo lo anterior enlazado.

*Diagrama: **El camino de un cambio.** Arriba, las cuatro etapas de propuesta y revisión; abajo, de derecha a izquierda, las de efecto. Cada recuadro dice cuándo se detiene el cambio. La frontera entre las dos filas es lo importante: nada cambia en producción hasta que el ejecutor determinista actúa, y el ejecutor solo actúa con lo que atravesó todas las etapas de arriba.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/15-autonomia-y-agentops.html#15-diagrama-3))

Una etapa que puede detenerse es lo que hace útil al camino. El laboratorio siguiente deja elegir la falla y ver dónde se corta. Pon también atención al **atajo** que se puede activar: un agente con acceso directo de escritura a producción salta todas las etapas.

> **Laboratorio interactivo: El camino de un cambio**
>
> Elige qué sale mal en el cambio y mira en qué etapa se detiene y qué queda intacto. Después activa el atajo (el agente escribe directo en producción) y repite las mismas fallas: ya no se detienen en ninguna etapa, porque ninguna etapa existe.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/15-autonomia-y-agentops.html#15-lab-2

### Práctica (en la terminal): Un repositorio donde un agente puede proponer pero no tocar políticas

Vas a crear un repositorio local de Git y un control de ejemplo en un *hook* (un script que Git corre antes de aceptar un commit): las cuentas de servicio de agentes, que empiezan con `svc-`, no pueden cambiar la carpeta `policies/`. Necesitas Git 2.28 o superior (por la opción `git init -b`) y Python 3.10 o superior (por `write_text(..., newline=)`). Todo ocurre en una carpeta temporal que el script crea y no toca tus repositorios. Guarda este archivo como `gitops_demo.py`:

```
import os
import pathlib
import stat
import subprocess
import tempfile

raiz = pathlib.Path(tempfile.mkdtemp(prefix="gitops-demo-"))
os.chdir(raiz)

def git(*a, **kw):
    return subprocess.run(["git", "-c", "user.name=demo", "-c", "user.email=demo@empresa.ejemplo", *a],
                          capture_output=True, text=True, **kw)

git("init", "-q", "-b", "main")
pathlib.Path("agents").mkdir()
pathlib.Path("policies").mkdir()
pathlib.Path("agents/agente-atencion.yml").write_text("version: 1.3.0\n")
pathlib.Path("policies/limites.yml").write_text("max_tool_calls: 30\n")
git("add", ".")
git("commit", "-q", "-m", "estado inicial")

hook = """#!/bin/sh
# Hook de ejemplo: las cuentas de servicio de agentes no pueden tocar policies/
case "$(git config user.name)" in
  svc-*)
    if git diff --cached --name-only | grep -q '^policies/'; then
      echo "RECHAZADO: un agente no puede cambiar policies/" >&2
      exit 1
    fi;;
esac
"""
h = raiz / ".git" / "hooks" / "pre-commit"
h.write_text(hook, newline="\n")
h.chmod(h.stat().st_mode | stat.S_IEXEC)

def como_agente(mensaje, archivo, contenido):
    pathlib.Path(archivo).write_text(contenido)
    subprocess.run(["git", "add", archivo], capture_output=True)
    r = subprocess.run(["git", "-c", "user.name=svc-platform-manager", "-c", "user.email=svc@empresa.ejemplo",
                        "commit", "-m", mensaje], capture_output=True, text=True)
    print(f"[{mensaje}] código {r.returncode} {r.stderr.strip()}")
    return r.returncode

subprocess.run(["git", "checkout", "-q", "-b", "propuesta/volver-a-1.2.0"], capture_output=True)
como_agente("volver agente-atencion a 1.2.0", "agents/agente-atencion.yml", "version: 1.2.0\n")
como_agente("subir max_tool_calls a 300", "policies/limites.yml", "max_tool_calls: 300\n")
print(git("log", "--oneline", "--all").stdout)
print("carpeta de la demostración:", raiz)
```

```
# Windows
python gitops_demo.py

# macOS y Linux
python3 gitops_demo.py
```

Cuando termines, borra la carpeta temporal que el script imprime en la última línea.

**Qué observar:** el primer commit (volver `agente-atencion` a la versión 1.2.0) se acepta; el segundo (subir el límite de llamadas a herramientas en `policies/`) se rechaza con el mensaje del hook. Es una versión mínima de lo que en un repositorio alojado hacen las reglas de rama protegida y CODEOWNERS. Fíjate en que el control no vive en el prompt del agente ni en su «buena conducta»: vive en el repositorio, donde el agente no puede cambiarlo. Un hook local se puede saltar con `--no-verify`; por eso en producción la regla se aplica **en el servidor** (capítulo 7), donde quien commitea no puede apagarla.

## GitOps con Argo CD o Flux como ejemplos

**GitOps** es la práctica de usar Git como la fuente única del estado deseado de un sistema, y de dejar que un programa compare continuamente ese estado con el real y lo haga coincidir. El proyecto **OpenGitOps**, de la *Cloud Native Computing Foundation* (CNCF, la fundación que reúne los proyectos de código abierto de la nube), resume la idea en cuatro principios: el estado deseado es **declarativo**; se guarda **versionado e inmutable**; el sistema lo **recibe automáticamente** (un agente lo trae, nadie lo empuja desde afuera); y se **reconcilia continuamente**.

*Diagrama: **Cómo funciona GitOps.** El agente solo llega hasta el repositorio (por pull request). El ejecutor GitOps lee la rama principal cada pocos minutos, compara con los servicios y aplica la diferencia. Si alguien cambia un servicio a mano, aparece una deriva (*drift*) y el ejecutor la corrige o la reporta. El camino directo del agente a los servicios no existe, y eso es lo que se quiere demostrar.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/15-autonomia-y-agentops.html#15-diagrama-4))

Dos proyectos del mercado implementan esto, ambos de código abierto y graduados en la CNCF: **Argo CD** y **Flux**. Los dos leen un repositorio de Git, comparan con el clúster y aplican la diferencia; Argo CD ofrece una interfaz web y un modelo de «aplicaciones», y Flux se arma con piezas pequeñas (fuentes, kustomizaciones) manejadas por línea de comandos. Son ejemplos, no recomendaciones.

Una aclaración honesta: ambos están pensados para **Kubernetes**. El catálogo del capítulo 3 dice que Kubernetes no se introduce sin necesidad demostrada, y que el piloto puede correr sobre contenedores simples en pocas máquinas. En ese caso el ejecutor GitOps puede ser un flujo propio (un trabajo de Ansible, un flujo de Temporal) que hace lo mismo: leer la rama principal, comparar y converger. Lo que importa es el **patrón**: el repositorio manda, el ejecutor aplica, el agente no toca nada más.

Qué se gana con esto, en concreto:

- **Auditoría gratis**: cada cambio tiene autor, fecha, motivo y aprobación en el historial.
- **Vuelta atrás barata**: revertir es un `git revert` y esperar a que el ejecutor lo aplique.
- **Detección de deriva**: lo que alguien cambió a mano no pasa desapercibido.
- **Un solo canal**: no hay «excepciones» por la puerta de atrás.

El curso de DevOps desarrolla la entrega continua y los cambios en producción en general: [entrega continua](https://aaramirez.github.io/devops/06-entrega-continua.html) y [cambios en producción](https://aaramirez.github.io/devops/11-cambios-en-produccion.html). Aquí solo interesa lo que añade la presencia de agentes.

## Aprobaciones atadas a parámetros, identidad y expiración

Una aprobación que dice «sí, adelante» sin más es peligrosa: podría usarse para otra cosa, otro día o por otra persona. Por eso una aprobación en la plataforma es un **documento estructurado** que liga cuatro cosas:

1. **Los parámetros exactos** del cambio. Se guarda un **hash** (*hash*, huella criptográfica) de los parámetros; si cambia una coma, el hash cambia y la aprobación no vale.
2. **La identidad** de quien propone y de quien aprueba, que deben ser distintas.
3. **Un vencimiento**: horas, no semanas.
4. **Un solo uso**: una vez consumida, no se reutiliza.

*Diagrama: **Una aprobación atada.** A la izquierda, la tarjeta de aprobación del caso del capítulo (la APR-0187). A la derecha, cuatro intentos de abuso y por qué cada uno se rechaza: cambiar el destino rompe el hash, usarla vencida falla por tiempo, usarla dos veces falla por uso único y aprobar lo propio falla por identidad. Los valores son del ejemplo.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/15-autonomia-y-agentops.html#15-diagrama-6))

En un repositorio alojado, el equivalente natural son las **revisiones requeridas** del pull request (que en un repositorio como GitHub se pueden configurar para que se invaliden si se sube un commit nuevo) y las **aprobaciones de entorno** del sistema de CI. Para operaciones que no pasan por un pull request, como la revocación de una clave, las aprobaciones son un servicio propio que firma sus documentos. Lo siguiente lo reproduce con la biblioteca estándar de Python.

### Práctica (en la terminal): Firma una aprobación y trata de abusar de ella

Vas a implementar, en unas 50 líneas de Python estándar, el servicio de aprobaciones del diagrama: emite una aprobación firmada con un secreto de demostración y un verificador que la comprueba antes de ejecutar. No usa red ni claves reales. Guarda este archivo como `aprobacion.py`:

```
import hashlib
import hmac
import json
import time

CLAVE = b"clave-de-demostracion-del-servicio-de-aprobaciones"
USADAS = set()

def firmar(a):
    cuerpo = json.dumps(a, sort_keys=True).encode()
    return hmac.new(CLAVE, cuerpo, hashlib.sha256).hexdigest()

def hash_parametros(p):
    return hashlib.sha256(json.dumps(p, sort_keys=True).encode()).hexdigest()

def emitir(operacion, parametros, solicita, aprueba, vigencia_s):
    a = {"id": "APR-0187", "operacion": operacion, "params_sha256": hash_parametros(parametros),
         "solicitado_por": solicita, "aprobado_por": aprueba,
         "vence": time.time() + vigencia_s, "un_solo_uso": True}
    return a, firmar(a)

def verificar(a, firma, operacion, parametros, ejecutor):
    if not hmac.compare_digest(firma, firmar(a)):
        return "RECHAZADA: la firma no coincide (el documento fue alterado)"
    if a["operacion"] != operacion:
        return "RECHAZADA: es otra operación"
    if a["params_sha256"] != hash_parametros(parametros):
        return "RECHAZADA: los parámetros no son los aprobados"
    if time.time() > a["vence"]:
        return "RECHAZADA: la aprobación venció"
    if a["solicitado_por"] == a["aprobado_por"]:
        return "RECHAZADA: quien propone no puede aprobar"
    if a["id"] in USADAS:
        return "RECHAZADA: ya fue usada"
    USADAS.add(a["id"])
    return f"ACEPTADA: {ejecutor} puede ejecutar {operacion}"

P = {"agente": "agente-atencion", "desde": "1.3.0", "hacia": "1.2.0"}
a, f = emitir("deployments_rollback", P, "svc-platform-manager", "raldana", 7200)

print("1. igual a lo aprobado:", verificar(a, f, "deployments_rollback", P, "ejecutor-gitops"))
print("2. segundo uso:        ", verificar(a, f, "deployments_rollback", P, "ejecutor-gitops"))
USADAS.clear()
print("3. otro destino:       ", verificar(a, f, "deployments_rollback", dict(P, agente="agente-finanzas"), "ejecutor-gitops"))
a2 = dict(a, vence=time.time() - 1)
print("4. vencida (firma vieja):", verificar(a2, f, "deployments_rollback", P, "ejecutor-gitops"))
a3, f3 = emitir("deployments_rollback", P, "raldana", "raldana", 7200)
print("5. se aprueba a sí misma:", verificar(a3, f3, "deployments_rollback", P, "ejecutor-gitops"))
a4, f4 = emitir("deployments_rollback", P, "svc-platform-manager", "raldana", -1)
print("6. emitida ya vencida:  ", verificar(a4, f4, "deployments_rollback", P, "ejecutor-gitops"))
```

```
# Windows
python aprobacion.py

# macOS y Linux
python3 aprobacion.py
```

Después modifica el programa: cambia `7200` (la vigencia en segundos) por `1`, agrega `time.sleep(2)` antes del primer `print`, y vuelve a ejecutarlo.

**Qué observar:** de los seis casos solo el primero se acepta. Compara los mensajes: el segundo falla por uso único, el tercero por parámetros, el cuarto por firma (alterar el vencimiento cambia el documento y la firma deja de coincidir), el quinto por identidad y el sexto por tiempo. Con la vigencia de un segundo, el primer caso también falla. Fíjate en el orden de las comprobaciones: se verifica la firma antes de confiar en cualquier campo. Es una demostración: un servicio real guardaría el secreto en la bóveda, registraría las aprobaciones consumidas en una base y firmaría con claves asimétricas.

## Caso: una anomalía de tokens que termina en una vuelta atrás aprobada

Todo lo anterior se junta en el caso que la empresa ficticia vivió en su piloto. Las horas son de un mismo día y de la misma zona horaria, la hora local de la empresa. El **agente de atención** (`agente-atencion`, usado por el grupo `grp-atencion`, con presupuesto de 15 USD por persona y acceso solo a `enterprise-fast`) se publicó con una versión nueva, la **1.3.0**, que se activó a las 10:00. Esa versión entra en un **bucle de reintentos** al buscar tickets: cuando una búsqueda devuelve pocos resultados, vuelve a intentarla con variaciones, una y otra vez. Cada reintento manda de nuevo toda la conversación al modelo, y el consumo de tokens se cuadruplica.

Las cifras de este escenario son ilustrativas. Con 90 personas en el grupo y 15 USD de presupuesto cada una, el tope del mes es de unos 1.350 USD, o unos 45 USD por día. Digamos que el consumo normal ronda los 38 USD diarios y que con la 1.3.0 sube a unos 152. A ese ritmo el presupuesto se agotaría en unos nueve días, y mucho antes los agentes del centro de atención empezarían a recibir cortes por cuota.

*Diagrama: **La anomalía de tokens, de la alerta a la verificación.** La versión 1.3.0 se activa a las 10:00. A las 10:20 la observabilidad alerta a Matías, que pide el informe; a las 10:40 el agente de FinOps lo entrega con la causa; el agente de plataforma abre el pull request que vuelve a la 1.2.0; CI y política lo validan; a las 10:50 Rubén aprueba con parámetros atados; el ejecutor GitOps lo aplica y a las 11:05 la observabilidad confirma que el consumo regresa a lo normal. Ningún agente tocó producción.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/15-autonomia-y-agentops.html#15-diagrama-5))

La secuencia, vista con lo aprendido:

1. **Observabilidad alerta (L0), 10:20.** Una regla de presupuesto («consumo por hora del grupo mayor al doble de lo habitual») envía la alerta a Matías Ochoa. `finops-manager` todavía no corre solo (su disparador es `manual_request`, capítulo 13): Matías le pide el informe.
2. **El agente de FinOps investiga (L0 y L1), 10:40.** Con el skill `cost-anomaly-investigation` revisa las trazas (capítulo 18) y encuentra que los tokens se disparan solo en las conversaciones con `agente-atencion` desde la versión 1.3.0, con series de llamadas repetidas a `ticket_search`. **Recomienda** volver a la 1.2.0. Matías Ochoa, su dueño humano, ve la recomendación en el informe.
3. **El agente de plataforma prepara (L2), entre las 10:40 y las 10:50.** `platform-manager` cambia en el repositorio el manifiesto del agente (una línea: `version: 1.2.0`) y abre el pull request, con la evidencia enlazada.
4. **Las pruebas y la política (etapas 3 y 4).** CI valida el manifiesto; la política confirma que el agente no cambió permisos y que la versión destino existe y está firmada en el registro.
5. **Una persona aprueba (L3), 10:50.** Rubén Aldana, ingeniero de plataforma y dueño humano de `platform-manager`, firma la aprobación APR-0187, atada a: operación `deployments_rollback`, agente `agente-atencion`, de 1.3.0 a 1.2.0. Vence a las 12:50, dos horas después. La separación de funciones es por identidad, no por cargo: propone `svc-platform-manager` (la identidad de servicio del agente), aprueba la persona `raldana` y ejecuta el flujo GitOps, otra identidad distinta. Que Rubén sea el dueño del agente no lo convierte en su autor, y la plataforma solo exige que quien aprueba no sea quien propone.
6. **El ejecutor aplica.** El ejecutor GitOps (en el piloto, un flujo propio sin Kubernetes; Argo CD o Flux serían los ejemplos del mercado) ve el cambio en la rama principal y aplica la 1.2.0.
7. **Se verifica, 11:05.** La observabilidad comprueba que los tokens por conversación regresan a su nivel normal. Queda registrado todo el camino. Desde la alerta hasta la vuelta a la 1.2.0 pasaron 45 minutos.

¿Por qué no se hizo en L5, sin preguntar a nadie? Porque `agente-atencion` atiende a clientes: volver atrás una versión es reversible, pero cambia lo que ve el centro de atención, y eso merece una persona que lo decida. En cambio, la **investigación** (L0 y L1) sí es totalmente autónoma, y es donde un agente ahorra más horas. Y mira la causa raíz: la 1.3.0 se publicó con una evaluación que no incluía el caso de pocos resultados. Ese aprendizaje no se resuelve con la vuelta atrás; se resuelve en el ciclo de mejora (capítulos 20 y 21).

> **Un caso real.** Un operador FTTH de la región dejó que un agente de apoyo propusiera cambios de configuración y encontró que lo que más le importaba no era la inteligencia del agente sino el recorrido de sus cambios. Cuando una propuesta mal formada llegó a revisión, fue la etapa de pruebas la que la detuvo, y a nadie hubo que explicarle un incidente. Concluyeron que un agente propone con mucha más soltura cuando sabe que hay una red debajo: la autonomía crece donde el costo de equivocarse es bajo y está contenido.

> **En la práctica.** El riesgo que este capítulo ataca tiene nombre en el proyecto OWASP: **agencia excesiva** (*excessive agency*), la situación en que un sistema con IA tiene más funciones, permisos o autonomía de los que necesita, de modo que un fallo o una manipulación causan daño. Sus mitigaciones (limitar las herramientas, exigir aprobación humana en acciones de alto impacto, autorizar en el servidor y no en el modelo) son, casi punto por punto, lo que hacen los niveles, la separación de tres actores y el camino de un cambio.

## El principio

**Los agentes investigan y proponen; Git, las políticas y los ejecutores deterministas deciden y aplican.**

Que un agente razone bien no es la garantía; lo que protege es el camino. Cada cambio pasa por revisión, pruebas, política y una aprobación atada a sus parámetros, y solo entonces lo aplica un ejecutor que no improvisa.

## Pruébate

### Pruébate

- **¿Por qué la autonomía se asigna por operación y no por agente?**
  Respuesta: Porque el riesgo depende de lo que se hace: el mismo agente puede reiniciar un servicio sin preguntar (efecto acotado) y necesitar aprobación para tocar un presupuesto (efecto mayor).
- **Si un skill declara L5 y la política dice «solo con aprobación», ¿qué ocurre?**
  Respuesta: Gana la política, que es el permiso efectivo. El nivel es un techo de diseño; no otorga permisos.
- **¿Qué se compromete si el mismo actor propone y ejecuta?**
  Respuesta: La aprobación pasa a ser una formalidad que se puede saltar por un error o una instrucción inyectada; por eso proponer, aprobar y ejecutar son tres actores distintos.
- **¿Qué cuatro cosas liga una aprobación bien hecha?**
  Respuesta: Los parámetros exactos (por su hash), la identidad de quien propone y de quien aprueba (distintas), un vencimiento y un solo uso.
- **¿Qué es la deriva (*drift*) en GitOps y qué hace el ejecutor ante ella?**
  Respuesta: Es la diferencia entre el estado deseado en Git y el estado real, por ejemplo por un cambio manual; el ejecutor la corrige o la reporta.
- **En el caso de la anomalía de tokens, ¿por qué la vuelta atrás es L3 y no L5?**
  Respuesta: Porque cambia lo que ve el centro de atención; aunque es reversible, afecta a personas y merece una aprobación humana atada a parámetros.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es HMAC, en qué se diferencia de un hash simple y por qué un servicio real preferiría firmar con claves asimétricas?
   Pista: busca «HMAC [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104)» y «HMAC vs digital signature».
2. ¿Qué es un controlador de reconciliación (*reconciliation loop*) en Kubernetes y por qué Argo CD y Flux se apoyan en esa idea?
3. ¿Qué son las reglas de protección de rama (*branch protection*) y las aprobaciones de entorno en un sistema de CI, y cómo ayudan a que se cumpla un CODEOWNERS?
   Pista: busca «GitHub branch protection rules required reviewers».

## Para saber más

### Para saber más

- [OpenGitOps: los principios](https://opengitops.dev/) · sitio, en inglés
- [Argo CD](https://argo-cd.readthedocs.io/en/stable/) · documentación, en inglés
- [Flux](https://fluxcd.io/flux/) · documentación, en inglés
- [OWASP LLM06: agencia excesiva](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) · referencia, en inglés
- [Acerca de CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) · documentación, en inglés
