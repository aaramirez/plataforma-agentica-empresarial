---
titulo: "El plano de recuperación: cuando la IA no está"
curso: "Plataforma agéntica empresarial"
posicion: "Capítulo 16 de 25"
url: https://aaramirez.github.io/plataforma-agentica-empresarial/16-recuperacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El plano de recuperación: cuando la IA no está

*Una plataforma que se administra con agentes tiene una trampa: si lo que falla es justo lo que usan los agentes para trabajar, nadie puede arreglarla con ellos. El plano de recuperación es el camino humano y convencional que siempre queda: acceso de emergencia, respaldos probados, monitoreo externo y un interruptor de corte que no depende de ningún agente.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/16-recuperacion.html.

## Por qué la recuperación no puede depender de lo que se recupera

Hay una pregunta que conviene hacerse antes de dar la primera atribución administrativa a un agente: **¿quién arregla la plataforma cuando el agente que la arregla no puede trabajar?** Los agentes administrativos (capítulo 13) razonan con la puerta de modelos, entran con su identidad de servicio, leen secretos de la bóveda y aplican cambios por GitOps. Si la puerta de modelos cae, no razonan. Si la identidad cae, no entran. Si la bóveda se sella, no tienen credenciales. Justo en esos momentos es cuando más se necesita administrar.

> **Imagínalo así.** Los edificios tienen luces de emergencia con su propia batería. No son una lámpara más del sistema eléctrico: existen para cuando el sistema eléctrico falla, y por eso no cuelgan de él. Si las luces de emergencia se alimentaran del mismo cable que las demás, serían inútiles el único día en que importan. El **plano de recuperación** (*recovery plane*) es la luz de emergencia de la plataforma.

El capítulo 2 presentó los planos de la arquitectura. El de recuperación se define por una sola propiedad: **no depende de lo que recupera**. Eso se traduce en una regla de diseño: todo lo que forma parte de la recuperación usa piezas convencionales y independientes de la IA: cuentas locales, acceso remoto por SSH (*Secure Shell*, conexión remota cifrada), la consola del proveedor de nube o del centro de datos, un cliente de base de datos, scripts versionados y un teléfono. Nada de agentes, ni de la puerta de modelos, ni de la identidad corporativa como única llave.

*Diagrama: **El plano de recuperación, fuera del alcance de la IA.** A la izquierda, los planos que usan IA y que dependen unos de otros. A la derecha, el plano de recuperación, con cinco piezas que usan solo lo convencional. Las flechas van de la recuperación hacia los otros planos (actúa, restaura), nunca al revés: ningún componente de la izquierda es necesario para que funcione el de la derecha.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/16-recuperacion.html#16-diagrama-1))

Se puede comprobar esa independencia sobre un diagrama: para cada pieza de recuperación, pregunta «¿qué necesita para funcionar?» y sigue la respuesta. Si en algún punto aparece un agente, la puerta de modelos o el inicio de sesión único como único camino, hay una dependencia circular. El laboratorio siguiente la hace visible: apaga piezas y mira qué sigue funcionando.

> **Laboratorio interactivo: Caída de la puerta de modelos y de otras piezas**
>
> Apaga una o varias piezas de la plataforma y mira qué capacidades siguen en pie y cuáles se caen. Para cada pieza caída, el panel dice cuál es la ruta humana de recuperación. Después desactiva el plano de recuperación y repite: las capacidades que dependían de agentes o de identidad entran en un círculo vicioso.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/16-recuperacion.html#16-lab-1

Esta regla no es una invitación a desconfiar de los agentes. Es la condición que hace razonable **darles** autonomía: se les puede dar más margen cuando un humano siempre puede recuperar el control. Lo dice la idea que ordena todo el curso: los agentes proponen y los mecanismos deterministas ejecutan, y por encima de todo está una salida humana.

## Acceso de emergencia (*break-glass*): quién, cómo y con qué registro

En la vida diaria, nadie entra a un servidor con una contraseña local: entra con su identidad corporativa y su inicio de sesión único (capítulo 4). Eso es lo correcto, pero tiene un punto débil: si el proveedor de identidad cae, nadie entra. El **acceso de emergencia** (*break-glass access*, «rompa el vidrio en caso de emergencia») es una vía alternativa, deliberadamente incómoda, que solo se usa cuando la normal no está.

Sus reglas de diseño son estas:

- **Pocas cuentas, locales, de propósito único.** Dos o tres cuentas con permisos de administración sobre los sistemas críticos (bóveda, base de datos, servidor de la puerta de modelos), que no pasan por el proveedor de identidad.
- **Custodia dividida.** Las credenciales no están en la cabeza ni en el gestor de contraseñas de nadie. Están selladas, por ejemplo en una caja fuerte física o en un dispositivo de custodia, y abrirlas requiere **dos personas**. Una idea relacionada ya está en la bóveda: la clave que abre la bóveda de código abierto OpenBao se reparte con el esquema de **Shamir** (*Shamir's secret sharing*), de modo que hacen falta varias partes, en manos de personas distintas, para abrirla. Lo mismo vale para la caja de custodia.
- **Alarma inmediata.** Usar la cuenta dispara un aviso automático a un canal que no depende de la plataforma. Nadie debería poder entrar «sin que se note».
- **Registro fuera del sistema**. Cada acción se copia a un registro que el operador no puede borrar desde la sesión que abrió.
- **Rotación posterior.** Tras usarla, la credencial se renueva y se vuelve a sellar.
- **Pruebas periódicas.** Una credencial de emergencia que nunca se ha probado probablemente no funciona.

*Diagrama: **Un acceso de emergencia, de la declaración al informe.** La persona de guardia declara el incidente y llama a una segunda persona; juntas abren el sobre de la caja de custodia; entran con la cuenta local, sin inicio de sesión único. El sistema avisa solo y copia cada comando a un registro externo; la persona ejecuta el runbook de recuperación y al final devuelve y rota la credencial y entrega un informe.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/16-recuperacion.html#16-diagrama-2))

El registro merece un cuidado especial, porque es lo que distingue un acceso de emergencia de una puerta trasera. Una forma sencilla de que un registro revele cualquier alteración es **encadenarlo**: cada entrada incluye la huella de la anterior, como los eslabones de una cadena. Quien borre o cambie una entrada rompe la cadena y se nota al verificarla.

### Práctica (en la terminal): Un registro encadenado que delata cualquier alteración

Vas a escribir un registro de acciones de emergencia en el que cada línea lleva el hash de la anterior, y vas a comprobar qué pasa cuando alguien edita una. Solo Python estándar; no se conecta a nada. Guarda este archivo como `cadena.py`:

```
import hashlib
import json
import pathlib
import sys

ARCHIVO = pathlib.Path("break-glass.log")

def leer():
    return [json.loads(x) for x in ARCHIVO.read_text(encoding="utf-8").splitlines()] if ARCHIVO.exists() else []

def huella(reg):
    cuerpo = {k: reg[k] for k in ("n", "quien", "que", "previa")}
    return hashlib.sha256(json.dumps(cuerpo, sort_keys=True).encode()).hexdigest()

def anotar(quien, que):
    r = leer()
    reg = {"n": len(r) + 1, "quien": quien, "que": que, "previa": r[-1]["hash"] if r else "0" * 64}
    reg["hash"] = huella(reg)
    with ARCHIVO.open("a", encoding="utf-8") as f:
        f.write(json.dumps(reg, ensure_ascii=False) + "\n")

def verificar():
    previa = "0" * 64
    for reg in leer():
        if reg["previa"] != previa or reg["hash"] != huella(reg):
            return f"CADENA ROTA en el registro {reg['n']}"
        previa = reg["hash"]
    return "cadena íntegra"

if sys.argv[1] == "anotar":
    anotar(sys.argv[2], sys.argv[3])
else:
    print(verificar())
```

Anota tres acciones y verifica:

```
# Windows
python cadena.py anotar guardia1 "abre el sobre con guardia2"
python cadena.py anotar guardia1 "entra al servidor de base de datos"
python cadena.py anotar guardia1 "restaura el respaldo de las 02:00"
python cadena.py verificar

# macOS y Linux
python3 cadena.py anotar guardia1 "abre el sobre con guardia2"
python3 cadena.py anotar guardia1 "entra al servidor de base de datos"
python3 cadena.py anotar guardia1 "restaura el respaldo de las 02:00"
python3 cadena.py verificar
```

Ahora abre `break-glass.log` con un editor de texto y cambia las palabras de la tercera línea (por ejemplo «restaura el respaldo» por «no hizo nada»). Guarda y verifica otra vez.

**Qué observar:** la primera verificación dice «cadena íntegra» y la segunda, «CADENA ROTA en el registro 3». Fíjate en que no hace falta ningún servicio para detectarlo: basta recalcular los hashes. Una limitación importante: quien puede reescribir **todo el archivo** desde la primera línea puede recalcular la cadena completa. Por eso en la práctica el último hash se publica en otro lugar (el registro externo del diagrama) y el archivo vive donde quien lo anota no puede reescribirlo.

Y un último punto de cultura: el acceso de emergencia no es un permiso permanente más cómodo que el normal. Cada uso se revisa después, con el mismo cuidado que un incidente. Si se usa con frecuencia, es una señal de que el camino normal tiene un problema que hay que arreglar.

## Respaldos con Velero o Restic como ejemplos: lo que se respalda y lo que no va a Git

Un respaldo (*backup*) es una copia de datos, separada del original, de la que se puede restaurar. En la plataforma la pregunta práctica es **qué** respaldar, y la respuesta se divide en tres zonas.

*Diagrama: **Qué vive en cada lugar.** Lo que está en Git (configuración, skills, políticas, manifiestos, scripts) se recupera clonando el repositorio, siempre que exista una réplica. Lo que tiene estado y no está en Git (bases de datos, instantánea de la bóveda, reino de identidad, auditoría) se respalda. Lo que no debe guardarse en ninguno de los dos: secretos en claro, cachés que se reconstruyen y las claves de cifrado del respaldo junto al propio respaldo.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/16-recuperacion.html#16-diagrama-3))

- **En Git**: todo lo que el curso llama «como código» (capítulo 8): infraestructura, skills, agentes, políticas, registros. Se recupera clonando. Pero **Git también falla**: se mantiene una **réplica espejo** (`git clone --mirror`) en otro lugar y otro proveedor.
- **Se respalda**: lo que tiene estado. La base PostgreSQL con los registros de la plataforma, las claves virtuales y el gasto; una instantánea de la bóveda; el reino de identidad exportado; y una copia externa de la auditoría.
- **No se guarda**: los secretos nunca van a Git ni en claro a un respaldo sin cifrar; las cachés se reconstruyen; las claves que cifran el respaldo **no** viven junto al respaldo.

Dos herramientas del mercado, de código abierto, sirven de ejemplo. **Restic** hace respaldos cifrados y con deduplicación hacia destinos locales, SFTP (transferencia de archivos sobre SSH) o almacenamiento de objetos. **Velero** respalda los recursos y los volúmenes de un clúster de Kubernetes. Si la plataforma no usa Kubernetes, bastan los respaldos nativos de PostgreSQL y una herramienta como Restic. No hay que instalar las dos.

Una regla clásica y fácil de recordar es la **3-2-1**: tres copias de los datos, en dos tipos de medio distintos, y una fuera del sitio. Se agrega una cuarta condición moderna: al menos una copia **inmodificable** o desconectada, que un atacante con acceso a la plataforma no pueda borrar.

## Tiempo y punto de recuperación (RTO y RPO)

Dos siglas dominan cualquier conversación sobre recuperación. El **punto de recuperación objetivo** (*Recovery Point Objective*, **RPO**) es cuántos datos se aceptan perder, medidos en tiempo: si el respaldo es cada 24 horas, en el peor caso se pierden 24 horas de cambios. El **tiempo de recuperación objetivo** (*Recovery Time Objective*, **RTO**) es cuánto tarda en volver a operar después de una caída.

> **Imagínalo así.** Es como escribir un trabajo importante en el computador. El RPO es cada cuánto se guarda: si guardas cada hora, un apagón te cuesta como máximo una hora de trabajo. El RTO es cuánto tardas en volver a sentarte frente a un computador que funcione y abrir el archivo. Se pueden mejorar por separado: guardar más seguido reduce el RPO; tener el computador de repuesto listo reduce el RTO.

*Diagrama: **RPO y RTO sobre una línea de tiempo.** Desde el último respaldo hasta el incidente se acumula la pérdida de datos posible (RPO real). Desde el incidente corren los tiempos de detectar, decidir, restaurar y verificar, y su suma es el RTO real. El RTO real casi siempre es más largo que el tiempo de restauración que la herramienta anuncia, porque incluye a las personas.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/16-recuperacion.html#16-diagrama-4))

Un punto sutil: el RTO no es solo el tiempo que tarda la herramienta de restauración. Incluye **detectar** el problema, **decidir** qué hacer y **verificar** que quedó bien. Y el número de la herramienta suele ser optimista si nunca se ha medido de verdad. Cada componente tiene sus propios objetivos, según lo que cueste su pérdida. Una propuesta ilustrativa para la empresa ficticia:

| Componente | RPO | RTO | Por qué |
|---|---|---|---|
| Auditoría | casi cero (copia continua a un registro externo) | 4 h | No se puede perder lo que se hizo |
| Bóveda de secretos | 1 h | 2 h | Sin secretos, nada autentica |
| PostgreSQL (registros, claves, gasto) | 1 h | 3 h | Las claves virtuales y el gasto cambian todo el día |
| Reino de identidad | 24 h | 2 h | Cambia poco; recrearlo rápido importa más |
| Registro de skills (los artefactos firmados) | 24 h | 4 h | Se reconstruye desde Git y desde la cadena de publicación |

Son cifras de ejemplo: cada empresa las fija con el negocio. Pruébalo con tus propios números.

> **Laboratorio interactivo: RTO y RPO**
>
> Mueve la frecuencia del respaldo, el momento del incidente dentro del ciclo, el tiempo de detección y decisión y el tiempo de restauración medido. La línea de tiempo muestra cuánto se pierde y cuánto dura la caída. Después marca la casilla del simulacro: sin ella, el tiempo de restauración se multiplica porque nunca se ensayó.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/16-recuperacion.html#16-lab-2

### Práctica (en la terminal): Un simulacro de restauración con tiempo medido

Vas a hacer un respaldo de una carpeta de ejemplo, «perder» la carpeta, restaurarla y verificar con huellas que quedó idéntica, midiendo cuánto tarda. Solo Python estándar. Guarda este archivo como `simulacro.py`:

```
import hashlib
import json
import pathlib
import shutil
import tarfile
import time

ORIGEN = pathlib.Path("plataforma")
RESPALDO = pathlib.Path("respaldo.tar.gz")
MANIFIESTO = pathlib.Path("respaldo.sha256.json")

def huella(carpeta):
    return {str(p.relative_to(carpeta)): hashlib.sha256(p.read_bytes()).hexdigest()
            for p in sorted(carpeta.rglob("*")) if p.is_file()}

# 1. Datos de ejemplo con estado
shutil.rmtree(ORIGEN, ignore_errors=True)
(ORIGEN / "registros").mkdir(parents=True)
(ORIGEN / "registros" / "agentes.json").write_text(json.dumps({"agente-atencion": "1.2.0"}))
(ORIGEN / "registros" / "presupuestos.json").write_text(json.dumps({"grp-atencion": 15}))
(ORIGEN / "boveda-instantanea.bin").write_bytes(bytes(range(256)) * 200)

# 2. Respaldo con manifiesto de huellas
t0 = time.time()
with tarfile.open(RESPALDO, "w:gz") as t:
    t.add(ORIGEN, arcname="plataforma")
MANIFIESTO.write_text(json.dumps(huella(ORIGEN)))
print(f"respaldo hecho en {time.time() - t0:.2f} s, {RESPALDO.stat().st_size} bytes")

# 3. Incidente: se pierde todo
shutil.rmtree(ORIGEN)
print("incidente: la carpeta plataforma/ ya no existe")

# 4. Restauración medida y verificada
inicio = time.time()
with tarfile.open(RESPALDO) as t:
    t.extractall(".")
esperado = json.loads(MANIFIESTO.read_text())
real = huella(ORIGEN)
ok = esperado == real
print(f"restauración en {time.time() - inicio:.2f} s (este es tu RTO medido de la demostración)")
print("verificación de huellas:", "CORRECTA" if ok else "FALLÓ: " + str(set(esperado) ^ set(real)))
```

```
# Windows
python simulacro.py
Remove-Item -Recurse -Force plataforma, respaldo.tar.gz, respaldo.sha256.json

# macOS y Linux
python3 simulacro.py
rm -rf plataforma respaldo.tar.gz respaldo.sha256.json
```

Para hacer más pesado el respaldo, agrega `import os` al principio y, justo debajo de la línea que crea `boveda-instantanea.bin`, la línea `(ORIGEN / "grande.bin").write_bytes(os.urandom(50_000_000))`. Vuelve a ejecutar el programa.

**Qué observar:** el programa mide dos tiempos y una verificación. Con datos diminutos la restauración dura centésimas de segundo, y por eso engaña: el valor no es el tiempo sino el **hábito** de medirlo y de **verificar** el resultado con huellas en lugar de suponerlo. Con el archivo grande el tiempo crece. Fíjate en lo que el programa no mide: el tiempo de detectar, decidir y llegar al lugar donde se restaura. Eso es lo que el RTO real suma y el laboratorio anterior muestra.

## Monitoreo externo e independiente

Si el monitoreo de la plataforma corre dentro de la plataforma, la caída de la plataforma lo apaga junto con todo lo demás y **nadie se entera**. El **monitoreo externo** (*external monitoring*) mira desde afuera, con su propia infraestructura y su propio canal de aviso, y es la pieza que detecta que algo se rompió.

Hay tres ideas de diseño:

1. **Sondas desde fuera**. Una herramienta en otro lugar comprueba cada minuto que las puertas responden: la de modelos, la MCP de negocio, la de administración, el inicio de sesión. Herramientas de código abierto como Uptime Kuma o la sonda de caja negra (*blackbox exporter*) de Prometheus sirven de ejemplo.
2. **Latido invertido** (*dead man's switch*): en lugar de preguntar «¿estás bien?», la plataforma envía periódicamente una señal de que sigue viva, y es **su ausencia** la que dispara la alerta. Cubre el caso en que el propio sistema de alertas se cayó.
3. **Canal de aviso independiente**: un mensaje de texto o una llamada a la persona de guardia, no un mensaje por una herramienta de chat que corre dentro de la plataforma o depende de la misma identidad.

Con esto, la detección también queda fuera del alcance de la IA. Los agentes pueden ayudar a interpretar el incidente una vez que hay alguien que lo supo, pero no son la primera línea. La observabilidad de la plataforma, con trazas y paneles, es el capítulo 18; el monitoreo externo no la reemplaza, la complementa con una vista que no se apaga con ella.

## El interruptor de corte (*kill switch*) y la revocación masiva

A veces el problema no es que algo se haya caído sino que **algo funciona mal y hay que detenerlo ya**: un agente que repite una acción, una credencial filtrada, un comportamiento extraño tras una actualización. Para eso existe el **interruptor de corte** (*kill switch*): una forma inmediata de apagar capacidades, que no depende de que el agente coopere.

El interruptor es una escalera, porque casi nunca hace falta apagar todo. Se corta lo mínimo necesario.

*Diagrama: **Cuatro niveles de corte.** De menor a mayor alcance: pausar un agente, pausar a los agentes administrativos, cortar a todos los agentes y aislar la plataforma. Cada nivel dice a quién afecta. Abajo, la asimetría que lo hace seguro: apagar lo puede hacer una persona de guardia sin pedir permiso; volver a encender exige dos personas con la causa raíz entendida y una aprobación escrita.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/16-recuperacion.html#16-diagrama-5))

- **Nivel 1: pausar un agente.** En el registro, `enabled: false` y presupuesto en cero en la puerta de modelos (capítulo 5). Afecta a quienes lo usan.
- **Nivel 2: pausar a los agentes administrativos.** Cierra la puerta MCP de administración (capítulo 13). Nadie del trabajo diario lo nota; la plataforma se administra a mano, con los runbooks del capítulo 14.
- **Nivel 3: cortar a todos los agentes.** Revoca claves virtuales y tokens de herramientas. Los empleados pierden la IA, pero conservan el resto de sus sistemas.
- **Nivel 4: aislar la plataforma.** Corta la salida a Internet (*egress*) y las rutas entre planos. Es el último recurso.

Las **revocaciones masivas** son la herramienta de los niveles 2 y 3: una operación que deshabilita muchas credenciales a la vez, y que debe poder ejecutarse sin la ayuda de lo que se revoca. Tres principios las gobiernan:

1. **Vive en el plano de recuperación**: un script versionado en `recovery/`, ejecutable por una persona de guardia, que no pasa por un agente ni por la puerta de administración.
2. **Es asimétrico**: apagar es fácil y rápido; encender es lento y deliberado. En una crisis, el error más barato es apagar de más.
3. **Se prueba**: un interruptor que no se ha accionado nunca puede no funcionar. Se ensaya en el entorno de pruebas, y de a un nivel, en simulacros.

Lo que no hay que olvidar es que cortar tiene un costo: los empleados pierden una herramienta que ya usaban. Por eso los niveles bajos existen: casi siempre, pausar un agente basta.

> **Un caso real.** Un equipo de plataforma de una empresa de servicios descubrió, en un simulacro, que su «interruptor de corte» era una opción en el panel del agente administrativo. Es decir, para apagar a los agentes había que pedírselo a un agente. Lo rehicieron como un script en el repositorio de recuperación, que corre con una cuenta local desde el equipo de la persona de guardia y que no depende del inicio de sesión único. La enseñanza fue más general que la herramienta: la salida de emergencia debe poder usarse cuando todo lo demás está roto.

## Simulacros: la restauración que no se prueba no existe

Todo lo anterior se pudre si no se ensaya. Los respaldos se corrompen sin que nadie lo note, las credenciales de emergencia caducan, los scripts dependen de una máquina que ya no existe, la persona que sabía el procedimiento cambió de empresa. Un respaldo que nunca se restauró es una **esperanza**, no un respaldo. Los **simulacros** (*recovery drills*, también llamados *game days*) son la forma de convertir la esperanza en un tiempo medido.

Un calendario razonable, que cada empresa ajusta:

- **Cada mes**: restaurar la base PostgreSQL en un entorno vacío y verificar con huellas o con consultas de comprobación.
- **Cada trimestre**: probar el acceso de emergencia (abrir la caja con dos personas, entrar, rotar) y accionar un nivel del interruptor en el entorno de pruebas.
- **Cada semestre**: un simulacro completo, con un escenario sorpresa («la puerta de modelos y la identidad cayeron al mismo tiempo»), medir el RTO real y compararlo con el objetivo.

Cada simulacro termina con tres entregables: el **tiempo medido** frente al objetivo, la lista de **lo que falló** (que siempre existe) y las **correcciones** con dueño y fecha, que entran al registro de mejoras (capítulo 21). Si el simulacro sale perfecto la primera vez, el escenario era demasiado fácil.

También conviene incluir a los agentes en el ensayo, de otra manera: hacer que, durante el simulacro, un agente administrativo intente ayudar y comprobar que **no puede** obstaculizar. Si un agente con acceso a la puerta de administración podría deshacer, por error, lo que la persona de guardia acaba de arreglar, la recuperación tiene un defecto de diseño.

> **En la práctica.** El plan de contingencia de un sistema de información tiene una guía pública que sirve de lista de verificación aunque no hable de IA: la publicación especial NIST SP 800-34, *Contingency Planning Guide for Federal Information Systems*. Define pasos como el análisis de impacto, las estrategias de recuperación, las pruebas y el mantenimiento del plan. Lo que añade una plataforma con agentes es una pregunta más en cada paso: ¿esta parte necesita un agente para funcionar? Si la respuesta es sí, no pertenece al plano de recuperación.

## El principio

**Siempre existe un camino humano y convencional para volver a operar.**

Los agentes pueden administrar la plataforma con tranquilidad porque nunca son la única llave. El acceso de emergencia, los respaldos probados, el monitoreo externo y el corte de emergencia se ensayan con personas y con scripts sencillos que funcionan cuando todo lo demás está caído.

## Pruébate

### Pruébate

- **¿Qué propiedad define al plano de recuperación?**
  Respuesta: No depende de lo que recupera: usa piezas convencionales e independientes de la IA, como cuentas locales, SSH, la consola del proveedor, scripts versionados y el teléfono.
- **¿Por qué el acceso de emergencia exige dos personas y una alarma automática?**
  Respuesta: Para que nadie pueda usarlo a solas ni sin que se note; la custodia dividida y el aviso convierten un acceso incómodo en un acceso controlado.
- **¿Qué se respalda y qué no va a Git?**
  Respuesta: Se respalda lo que tiene estado (base de datos, bóveda, identidad, auditoría); no va a Git ni a un respaldo sin cifrar ningún secreto en claro, y las claves de cifrado del respaldo no viven junto a él.
- **Si el respaldo es cada 6 horas y el incidente ocurre a las 5 horas y media del ciclo, ¿cuántos datos se pierden?**
  Respuesta: Unas 5,5 horas de cambios; el RPO de diseño (peor caso) es de 6 horas.
- **¿Por qué el RTO real suele ser mayor que el tiempo de restauración de la herramienta?**
  Respuesta: Porque incluye detectar, decidir y verificar, además de restaurar, y los tiempos con personas suelen ser mayores si nunca se ensayaron.
- **¿Por qué el interruptor de corte es asimétrico?**
  Respuesta: Porque apagar de más es el error más barato en una crisis: se apaga con una persona y sin pedir permiso, y se enciende con dos personas, causa raíz entendida y aprobación escrita.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la compartición de secretos de Shamir y cómo reparte una clave en partes de modo que baste un número mínimo para reconstruirla?
   Pista: busca «Shamir secret sharing threshold».
2. ¿Qué significa que una copia de respaldo sea inmodificable (*immutable*) y cómo se logra, por ejemplo, con el bloqueo de objetos de un almacenamiento en la nube?
3. ¿Qué es la deduplicación en un respaldo y cómo permite que cada copia nueva ocupe poco espacio?
4. ¿Qué es un «análisis de impacto al negocio» (*business impact analysis*) y cómo se usa para fijar los RTO y los RPO?
5. ¿Qué es la ingeniería del caos (*chaos engineering*) y en qué se parece y en qué se diferencia de un simulacro de recuperación?

## Para saber más

### Para saber más

- [NIST SP 800-34 Rev. 1: guía de planes de contingencia](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final) · guía, en inglés
- [Restic: documentación](https://restic.readthedocs.io/en/stable/) · documentación, en inglés
- [Velero: documentación](https://velero.io/docs/) · documentación, en inglés
- [OpenBao: el sellado de la bóveda y Shamir](https://openbao.org/docs/concepts/seal/) · documentación, en inglés
- [Uptime Kuma](https://github.com/louislam/uptime-kuma) · proyecto, en inglés
