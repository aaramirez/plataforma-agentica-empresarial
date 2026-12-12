---
titulo: "Operación confiable: entornos, flujos y niveles de servicio"
curso: "Plataforma agéntica empresarial"
posicion: "Capítulo 19 de 25"
url: https://aaramirez.github.io/plataforma-agentica-empresarial/19-operacion-confiable.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Operación confiable: entornos, flujos y niveles de servicio

*Una plataforma que sirve a 800 personas no puede romperse cada vez que alguien publica un cambio, ni duplicar un alta porque una respuesta se perdió. Este capítulo separa los entornos, despliega con banderas y por etapas, hace que los flujos sobrevivan a una caída, y convierte las promesas de servicio en números que se miden: SLO, presupuesto de error e incidentes.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/19-operacion-confiable.html.

## Desarrollo, pruebas y producción con credenciales y datos independientes

El miércoles, un ingeniero de plataforma probó en su portátil un cambio al manifiesto de `agente-atencion`. Para que funcionara, copió las credenciales de la puerta de modelos de producción a su archivo de configuración «solo por hoy». La prueba terminó bien y el archivo se quedó. Tres semanas después, un script de prueba con un bucle gastó en una tarde el presupuesto mensual de un grupo, porque corría contra los modelos reales con las claves reales. Nada se filtró; el daño fue de dinero, de confianza y de una tarde de investigación.

Un **entorno** (*environment*) es una copia completa y aislada de la plataforma. La empresa ficticia usa tres:

- **Desarrollo** (*development*, dev): donde se escribe y se rompe todo. Con datos sintéticos y credenciales de juguete.
- **Pruebas** (*staging*, a veces *pre-producción*): lo más parecido posible a producción, para ensayar el despliegue y correr las evaluaciones. Con una copia **enmascarada** de los datos (Presidio, capítulo 17).
- **Producción** (*production*, prod): lo que usan los empleados, con datos reales.

La regla que lo hace útil: **credenciales y datos independientes**. Cada entorno tiene su reino de identidad, su bóveda de secretos, su puerta de modelos con su propio presupuesto y sus propios datos. Ningún secreto de producción existe fuera de producción.

> **Imagínalo así.** Una cocina de restaurante tiene el ensayo de platos nuevos, la prueba con el personal y el servicio real. Nadie ensaya una receta nueva con los invitados de una boda. Y las llaves de la despensa del salón no se prestan a la cocina de pruebas, aunque «solo sea por hoy».

*Diagrama: **Tres entornos, mismos manifiestos, valores independientes.** Tres columnas: desarrollo (verde), pruebas (naranja) y producción (rosa). Cada una muestra su reino de identidad (`empresa-dev`, `empresa-stg`, `empresa`), sus datos (sintéticos, copia enmascarada, reales), sus credenciales, su presupuesto de modelos y su puerta de modelos. Las flechas entre columnas son los cambios que suben: por pull request con pruebas hacia pruebas, y con evaluación, escaneo y aprobación hacia producción. Abajo, lo que no cambia (los manifiestos) y lo que sí (todo lo demás).* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/19-operacion-confiable.html#19-diagrama-1))

Los manifiestos de agentes, skills y políticas son **los mismos archivos** en los tres entornos; solo cambian los valores que un entorno aporta. En el repositorio de la plataforma se ve así:

```
# environments/prod.yaml  (formato corporativo propuesto, no un estándar)
entorno: prod
identidad:
  issuer: https://sso.empresa.ejemplo/realms/empresa
modelos:
  gateway: https://llm.empresa.ejemplo/v1
  presupuesto_por_grupo: ver policies/budgets/<grupo>.yml   # los topes del capítulo 5
secretos:
  boveda: openbao-prod
datos:
  clasificacion_maxima: restringido
despliegue:
  requiere_aprobacion: true
---
# environments/dev.yaml
entorno: dev
identidad:
  issuer: https://sso.dev.empresa.ejemplo/realms/empresa-dev
modelos:
  gateway: https://llm.dev.empresa.ejemplo/v1
  presupuesto_por_persona_usd: 5          # lo bastante bajo para que un bucle no duela
secretos:
  boveda: openbao-dev
datos:
  clasificacion_maxima: interno           # nada restringido entra a dev
despliegue:
  requiere_aprobacion: false
```

Dos líneas importan más que las otras. `clasificacion_maxima: interno` en desarrollo hace que la puerta rechace un dato `restringido` aunque alguien lo pegue por descuido: el control del capítulo 17 se aplica también aquí. Y `presupuesto_por_persona_usd: 5` es una barrera económica: un script que se vuelve loco en desarrollo cuesta cinco dólares, no quinientos. Los tres entornos **no tienen el mismo tamaño**: pruebas puede ser más chico que producción y dev puede correr en una sola máquina; lo que debe parecerse es la configuración, no el hardware.

Un artefacto **se promueve, no se reconstruye**: el skill firmado que pasó las pruebas en staging es el mismo archivo, con la misma firma (capítulo 9), que llega a producción. Si se reconstruyera para cada entorno, lo probado no sería lo desplegado.

## Banderas de funcionalidad (*feature flags*) y despliegue gradual

Publicar una versión nueva de un agente no debería ser un interruptor que afecta a 450 personas a la vez. Una **bandera de funcionalidad** (*feature flag*) es una condición, evaluada en tiempo de ejecución, que decide qué versión o qué comportamiento recibe cada persona. Con ella se separa **desplegar** (poner el código en producción, apagado) de **liberar** (encenderlo para alguien).

Hay cuatro usos, y conviene no mezclarlos:

| Tipo | Para qué | Vida |
|---|---|---|
| **Liberación** (*release*) | Subir una versión nueva por etapas | Días o semanas; se retira al llegar al 100 % |
| **Operativa** (*ops*) | Apagar una función o una ruta en un incidente (el interruptor de corte del capítulo 16) | Permanente |
| **Experimento** | Comparar dos versiones con muestras (capítulo 23) | Mientras dura el experimento |
| **Permiso** | No se hace con banderas: un permiso es una política (capítulo 10) | — |

La última fila es una advertencia: **una bandera no concede acceso**. Decidir quién puede llamar a `billing_invoice_read` es de la política de la puerta MCP, auditada y versionada. Una bandera decide qué versión del comportamiento recibe alguien que ya tiene acceso.

Las banderas se definen como código y se revisan como cualquier cambio:

```
# flags/agente-atencion-1-3-0.yaml  (formato propuesto)
bandera: agente-atencion-1-3-0
tipo: liberacion
variantes: [v1.2.0, v1.3.0]
por_defecto: v1.2.0
etapas:
  - nombre: plataforma
    porcentaje: 100                    # de los usuarios de esos grupos (los 4 de plataforma)
    grupos: [grp-plataforma-admin]
  - nombre: piloto
    porcentaje: 25                     # unas 22 de las 90 personas de atención
    grupos: [grp-atencion]
    espera_minima_horas: 4
  - nombre: ampliacion
    porcentaje: 25
  - nombre: todos
    porcentaje: 100
compuertas:
  errores_max: 0.03
  tokens_vs_base_max: 1.5
  calidad_en_linea_min: 0.85
  ejecuciones_minimas: 200
al_romper_compuerta: apagar
```

Línea por línea: `variantes` y `por_defecto` dicen que, sin ninguna regla, todos reciben la 1.2.0; cada `etapa` abre la versión a un `porcentaje` de los usuarios activos de los grupos indicados (sin `grupos`, de todos los usuarios): la etapa `plataforma` son las 4 personas de ese grupo, cerca del 1 % de los 450 usuarios, y `piloto` es el 25 % de las 90 personas de atención, unas 22, cerca del 5 % del total, que son los porcentajes de la figura; `espera_minima_horas` obliga a esperar al menos 4 horas antes de pasar a la siguiente etapa; `compuertas` son los umbrales de las métricas del capítulo 18, y `ejecuciones_minimas` exige 200 ejecuciones de la cohorte nueva antes de que una compuerta valga, así que para avanzar deben cumplirse la espera y la evidencia; y `al_romper_compuerta: apagar` significa que no hace falta que alguien lo decida de madrugada. Para repartir el porcentaje, el sistema calcula una función de resumen (hash) del identificador del usuario: así la misma persona **siempre** cae del mismo lado, y no ve la versión nueva por la mañana y la vieja por la tarde.

*Diagrama: **La bandera sube por etapas y cada compuerta puede apagarla.** De izquierda a derecha, cinco etapas: staging (0 % de los usuarios, con las evaluaciones), plataforma (1 %), piloto (5 %), ampliación (25 %) y todos (100 %). Entre una etapa y la siguiente hay una compuerta: errores, tokens por tarea y calidad en línea dentro de sus límites, con un mínimo de ejecuciones y una espera mínima. Abajo, el recuadro rosa: si una compuerta se rompe, se apaga la bandera y todos vuelven a la 1.2.0 en minutos, sin construir ni desplegar nada.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/19-operacion-confiable.html#19-diagrama-2))

El mercado ofrece varias opciones: **OpenFeature** (proyecto de la CNCF, la fundación de la nube nativa) define una interfaz neutral para evaluar banderas en el código, y se conecta a distintos proveedores; **Unleash** y **GrowthBook** son servicios de código abierto con ediciones comerciales, y conviene revisar su licencia (Unleash usa AGPL 3.0, la *GNU Affero General Public License*, en su repositorio principal). La plataforma no necesita crear la suya: un archivo de configuración versionado y evaluado por la puerta de modelos puede ser suficiente al principio.

Una lección de los despliegues graduales es que **un porcentaje chico diluye el defecto**. Con 5 % de usuarios en una versión que cuadruplica los tokens, el consumo global sube solo un 15 %, y esa cifra pasa casi cualquier compuerta. Por eso las compuertas miran **la cohorte que tiene la versión nueva**, comparada con la que sigue en la vieja, no el total.

> **Laboratorio interactivo: Despliegue gradual: sube el porcentaje de usuarios con la versión nueva y mira cuándo conviene volver atrás**
>
> Elige un defecto (bucle de tokens, errores o calidad baja). Sube el porcentaje y las horas y mira cuándo se acumula evidencia suficiente. Cambia «Qué se mide» entre el total y la cohorte nueva. Prueba el defecto de calidad: ¿cuál de las tres compuertas lo delata y cuál no? Pulsa «Volver atrás» y observa la bandera apagada.
>
> 450 usuarios activos, dos ejecuciones por hora cada uno. Línea base: 1 % de errores, 5 millones de tokens por hora, calidad en línea de 91 %. Compuertas: errores ≤ 3 %, tokens ≤ 1,5× la base, calidad ≥ 85 %, y al menos 200 ejecuciones con la versión nueva para decidir.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/19-operacion-confiable.html#19-lab-2

## Flujos durables: Temporal como ejemplo

Algunos procesos de la plataforma duran más que una solicitud: el alta de un empleado (cuatro pasos en cuatro sistemas), una rotación de credenciales con verificación, un cambio que espera una aprobación humana durante dos días. Si el proceso que los ejecuta se reinicia a la mitad, un script común empieza de cero y repite lo hecho, o queda en un estado intermedio que nadie sabe.

Un **flujo durable** (*durable workflow*, también *durable execution*, ejecución durable) es un programa cuyo avance se guarda en una base de datos paso a paso, de modo que sobrevive a caídas, reinicios y esperas largas. **Temporal** (*Temporal*, código abierto con licencia MIT) es el ejemplo del mercado, y su modelo se explica con dos ideas:

- Un **flujo** (*workflow*) es el código que describe el proceso. Debe ser **determinista**: no puede leer la hora, generar números al azar ni llamar a una red directamente, porque Temporal lo vuelve a ejecutar desde el principio para recuperarlo.
- Una **actividad** (*activity*) es cada paso con efectos en el mundo: llamar a una API, escribir en una base de datos. Se ejecuta fuera del flujo, con tiempos límite y una política de reintentos.

Temporal guarda en su base de datos una **historia de eventos** de cada flujo. Si el **trabajador** (*worker*, el proceso que ejecuta el código) se cae, otro lee la historia, vuelve a correr el flujo, **salta las actividades ya completadas** y sigue donde quedó.

*Diagrama: **Un flujo durable sobrevive a la caída de quien lo ejecuta.** A la izquierda, los cuatro pasos del alta de un empleado: crear usuario, crear clave virtual (los dos con marca «hecho»), asignar grupo (el trabajador se cae aquí) y enviar correo (pendiente). En el centro, la historia de eventos que Temporal guarda; las actividades 1 y 2 aparecen completadas. A la derecha, el trabajador nuevo: lee la historia, reproduce el código, salta lo completado y continúa en el paso 3. Abajo, el aviso: el paso 3 puede ejecutarse dos veces, por eso las actividades deben poder repetirse sin cambiar el resultado (ser idempotentes).* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/19-operacion-confiable.html#19-diagrama-3))

Así se ve el alta de un empleado con el kit de desarrollo (SDK) de Python de Temporal. Es un esquema ilustrativo, no un programa completo:

```
from datetime import timedelta
from temporalio import workflow
from temporalio.common import RetryPolicy

reintentos = RetryPolicy(
    initial_interval=timedelta(seconds=1),   # primera espera: 1 s
    backoff_coefficient=2.0,                 # cada espera dura el doble
    maximum_interval=timedelta(seconds=30),  # sin pasar de 30 s
    maximum_attempts=5,                      # y no más de 5 intentos
)

@workflow.defn
class AltaEmpleado:
    @workflow.run
    async def run(self, usuario: str) -> str:
        for paso in ("crear_usuario", "crear_clave_virtual", "asignar_grupo", "enviar_correo"):
            await workflow.execute_activity(
                paso, usuario,
                start_to_close_timeout=timedelta(seconds=30),
                retry_policy=reintentos,
            )
        return f"alta completa: {usuario}"
```

La `RetryPolicy` es la mitad del capítulo en cuatro líneas: reintento con espera creciente y un máximo. Cuando se agotan los intentos, la actividad falla de verdad y el flujo decide qué hacer: escalar a una persona, ejecutar una compensación o detenerse con un estado claro. Para una aprobación humana, el flujo espera una señal (`workflow.wait_condition`) durante horas o días sin consumir un servidor: es el mecanismo natural para el «proponer, aprobar, ejecutar» del capítulo 15, con la aprobación atada a parámetros y a una caducidad.

No hace falta Temporal en el primer piloto. La hoja de ruta (capítulo 24) lo introduce con la automatización, y solo si los flujos son largos o críticos; mientras tanto, un flujo corto idempotente con una cola de reintentos alcanza. Alternativas con otro estilo: Argo Workflows (flujos sobre Kubernetes) o Azure Durable Functions (si la plataforma vive en Azure).

## Eventos con NATS o Kafka

Cuando Keycloak crea un usuario, varias piezas deben enterarse: la puerta de modelos para crear su clave virtual, el registro de auditoría, el agente de bienvenida. Si Keycloak llamara a cada una, tendría que conocerlas y esperarlas. Con **eventos** (*events*), Keycloak publica «usuario creado» en un **sistema de mensajes** y cada interesado lo consume cuando puede. Así se desacoplan quienes producen de quienes reaccionan.

- **NATS** (*NATS*, proyecto de la CNCF con licencia Apache 2.0) es un sistema de mensajes liviano. Con su capa de persistencia, **JetStream**, guarda los mensajes en flujos y espera un **acuse de recibo** (*acknowledgement*, ack) del consumidor: si no llega, **vuelve a entregar** el mensaje.
- **Kafka** (*Apache Kafka*, Apache 2.0) es un registro distribuido de eventos pensado para volúmenes muy altos, con grupos de consumidores que recuerdan hasta dónde leyeron.

Para el volumen de una empresa de 800 personas, cualquiera de los dos sobra; se usa el que la empresa ya opera. Lo importante es el formato del evento. Una convención útil es **CloudEvents** (especificación de la CNCF), que define unos pocos atributos comunes:

```
{
  "specversion": "1.0",
  "id": "evt-8841",
  "source": "https://sso.empresa.ejemplo/realms/empresa",
  "type": "empresa.usuario.creado",
  "time": "2027-03-04T14:05:09Z",
  "subject": "acuellar",
  "data": {"grupo": "grp-ai-piloto"}
}
```

El campo `id` es el que más importa aquí: identifica de forma única el evento, y con él se puede reconocer una repetición. Porque estos sistemas, por diseño, entregan **al menos una vez** (*at least once*): prefieren entregar dos veces antes que perder un mensaje. Eso no es un defecto; es un contrato que obliga a que el consumidor tolere repeticiones.

## Idempotencia, reintentos limitados y protección contra duplicados

Una operación es **idempotente** (*idempotent*) si ejecutarla dos veces deja el mundo igual que ejecutarla una. «Poner el grupo de Adrián en `grp-ai-piloto`» es idempotente: la segunda vez no cambia nada. «Crear una clave virtual para Adrián» no lo es: la segunda vez crea otra. La idempotencia es lo que hace seguro **reintentar**, y reintentar es inevitable, porque en una red una petición puede fallar de tres maneras y el que llama solo ve una (no hay respuesta):

1. La petición **no llegó**: reintentar es seguro.
2. La petición llegó, se hizo y la **respuesta se perdió**: reintentar duplica.
3. La petición llegó y **falló por dentro**: depende de qué quedó hecho.

La herramienta general es la **clave de idempotencia** (*idempotency key*): quien llama envía un identificador único para esa intención («alta-acuellar:clave-virtual»), y el sistema destino guarda las claves que ya procesó. Si la misma llega otra vez, **no repite el efecto** y devuelve el resultado de la primera vez. Las APIs de pagos, como la de Stripe, popularizaron un encabezado `Idempotency-Key` para esto. Una restricción de unicidad en la base de datos garantiza que dos reintentos simultáneos no se cuelen a la vez.

Los reintentos mismos se hacen con disciplina:

- **Limitados**: un número máximo de intentos; un reintento infinito es un bucle de tokens esperando ocurrir.
- **Con espera creciente** (*exponential backoff*) y un poco de azar (*jitter*), para que muchos clientes no vuelvan a golpear a la vez.
- **Solo para errores transitorios**: un tiempo de espera, un `429` o un `503`; no para un `403` (la política negó) ni un `400` (la petición está mal): repetirlos solo genera ruido.
- **Con salida**: cuando se agotan los intentos, el mensaje va a una **cola de mensajes fallidos** (*dead-letter queue*) o el flujo escala a una persona, con todo el contexto.

> **Laboratorio interactivo: Reintentos e idempotencia: falla un paso a mitad de un flujo y mira qué se duplica con y sin clave de idempotencia**
>
> Elige qué paso del alta falla y cómo (la respuesta se pierde después del efecto, o falla antes). Sube las fallas seguidas hasta pasar el máximo de intentos. Enciende la clave de idempotencia y repite. ¿Qué diferencia hay entre «falla después del efecto» y «falla antes»? ¿Por qué el segundo caso nunca duplica?
>
> El alta de un empleado tiene cuatro pasos con efectos en sistemas distintos. Con la clave de idempotencia, cada paso se identifica con «alta-nuevo-empleado:paso» y el sistema destino ignora la repetición. La espera entre intentos crece al doble (1, 2, 4, 8… segundos).
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/19-operacion-confiable.html#19-lab-1

Lo mismo vale para las aprobaciones del capítulo 15: una aprobación atada a unos parámetros y a una expiración es una clave de idempotencia con permiso. Aprobar «rotar la credencial X a las 14:00» no autoriza rotar la Y ni rotar la X otra vez a las 14:05.

### Práctica (en la terminal): Un reintento que duplica, y la clave que lo evita

Vas a simular el alta de una clave virtual en una base de datos local (SQLite, que viene con Python): primero sin clave de idempotencia, donde un reintento crea dos claves, y después con ella. No necesita instalar nada ni usar red. Guarda el programa como `idempotencia.py`:

```
"""Reintentos con y sin clave de idempotencia: el alta de una clave virtual."""
import sqlite3
import sys
import time

sys.stdout.reconfigure(encoding="utf-8")

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE claves (id INTEGER PRIMARY KEY, usuario TEXT, idem TEXT UNIQUE)")

class RespuestaPerdida(Exception):
    """El servidor hizo el trabajo, pero la respuesta no llegó."""

def crear_clave(usuario, idem=None, falla_respuesta=False):
    """El 'servidor': crea la clave. Con idem, repetir la misma petición no crea otra."""
    ya = db.execute("SELECT id FROM claves WHERE idem = ?", (idem,)).fetchone() if idem else None
    if ya:
        clave_id = ya[0]  # ya existía: devuelve la misma
    else:
        clave_id = db.execute("INSERT INTO claves (usuario, idem) VALUES (?, ?)", (usuario, idem)).lastrowid
        db.commit()
    if falla_respuesta:
        raise RespuestaPerdida()  # el trabajo está hecho, pero la respuesta no llega
    return clave_id

def con_reintentos(operacion, maximo=3, espera=0.01):
    """Reintenta con espera creciente y un límite de intentos."""
    for intento in range(1, maximo + 1):
        try:
            return operacion(intento)
        except RespuestaPerdida:
            print(f"  intento {intento}: se perdió la respuesta")
            if intento == maximo:
                raise
            time.sleep(espera * 2 ** (intento - 1))

def contar(usuario):
    return db.execute("SELECT COUNT(*) FROM claves WHERE usuario = ?", (usuario,)).fetchone()[0]

print("SIN clave de idempotencia")
# el primer intento hace el trabajo pero pierde la respuesta; el segundo funciona
con_reintentos(lambda n: crear_clave("acuellar", falla_respuesta=(n == 1)))
print(f"  claves de acuellar: {contar('acuellar')}  (debía ser 1)")

print("CON clave de idempotencia")
con_reintentos(lambda n: crear_clave("raldana", idem="alta-raldana:clave-virtual", falla_respuesta=(n == 1)))
print(f"  claves de raldana: {contar('raldana')}  (debía ser 1)")
```

1. Córrelo:

```
# Windows
python idempotencia.py

# macOS y Linux
python3 idempotencia.py
```

2. Cambia, en las dos llamadas, `falla_respuesta=(n == 1)` por `falla_respuesta=(n <= 2)` y vuelve a correrlo. Después deja solo la segunda llamada (la que lleva clave) con `falla_respuesta=True`, para que falle siempre, y mira qué pasa al agotarse los intentos.

**Qué observar:** sin clave de idempotencia, `acuellar` termina con **dos** claves: el primer intento creó una y perdió la respuesta, y el reintento creó otra. Con clave, `raldana` termina con **una**: el reintento encontró la clave ya registrada y devolvió la misma. Con `n <= 2`, la diferencia crece: tres claves sin la protección y una sola con ella, sin importar cuántas veces se repita. Con `falla_respuesta=True`, al agotarse los tres intentos el programa termina con la excepción `RespuestaPerdida`: los reintentos son limitados, y aun así el efecto ocurrió una sola vez, así que una persona solo tendría que confirmarlo. La restricción `UNIQUE` de la columna `idem` es la que hace segura la protección cuando dos reintentos llegan casi al mismo tiempo.

## Cortacircuitos (*circuit breakers*), límites de tasa y respaldo autorizado

Reintentar contra un servicio caído empeora el problema: cada cliente insiste y el servicio, que intenta recuperarse, recibe aún más. Un **cortacircuitos** (*circuit breaker*) es un patrón, descrito por Michael Nygard en su libro *Release It!*, que deja de insistir. Tiene tres estados:

- **Cerrado** (*closed*): todo normal; las llamadas pasan y se cuentan los fallos.
- **Abierto** (*open*): se superó el umbral (por ejemplo, cinco fallos en treinta segundos); las llamadas **fallan al instante** sin tocar el servicio, y se usa el respaldo.
- **Semiabierto** (*half-open*): tras una espera, se dejan pasar unas pocas llamadas de prueba. Si salen bien, se vuelve a cerrado; si fallan, otra vez a abierto.

*Diagrama: **Tres estados para no insistir en lo que está caído.** Arriba, de izquierda a derecha: cerrado (verde, pasa todo), abierto (rosa, falla al instante y usa el respaldo) y semiabierto (naranja, pasan pocas llamadas de prueba). Las flechas dicen cuándo cambia el estado: demasiados fallos, tiempo transcurrido, pruebas exitosas (vuelve a cerrado) o fallidas (vuelve a abierto). Abajo, la cadena de respaldo: el alias que cae pasa a un alias autorizado para el mismo nivel de datos y, si no hay ninguno, se devuelve un error claro.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/19-operacion-confiable.html#19-diagrama-5))

Los **límites de tasa** (*rate limits*, capítulo 5) protegen en el sentido contrario: impiden que un cliente sature a la plataforma, o la plataforma a un proveedor. Y el **respaldo** (*fallback*) es qué hacer cuando un camino está abierto. La puerta de modelos puede, si `enterprise-reasoning` falla, usar otro alias. Pero **un respaldo no es un permiso nuevo**: solo puede cambiar a un alias que el grupo ya tiene permitido y que acepta ese nivel de datos (capítulo 17). Si el único modelo disponible no está aprobado para datos `restringido`, el flujo responde con un error claro, y no con un modelo cualquiera que «funciona». Una caída de producción no debería convertirse en una fuga de datos.

## SLO, SLA y respuesta a incidentes

Un **indicador de nivel de servicio** (*service level indicator*, SLI) es una medida: «fracción de solicitudes a la puerta de modelos que terminan sin error». Un **objetivo de nivel de servicio** (*service level objective*, SLO) es la meta interna sobre ese indicador: «99,5 % cada mes». Un **acuerdo de nivel de servicio** (*service level agreement*, SLA) es un compromiso con consecuencias (reembolsos, penalidades), casi siempre hacia clientes externos. Una plataforma interna normalmente tiene SLO y deja el SLA para cuando sirve a clientes.

La parte más útil de la idea, de los libros de ingeniería de confiabilidad de Google (SRE, *Site Reliability Engineering*), es el **presupuesto de error** (*error budget*): si el SLO es 99,5 %, la plataforma **puede** fallar el 0,5 % del tiempo, que en un mes de 30 días son **216 minutos**. Mientras queda presupuesto, el equipo puede cambiar y desplegar rápido. Cuando se agota, se detienen los cambios nuevos y se dedica el tiempo a la confiabilidad. Es una negociación honesta entre velocidad y estabilidad, hecha con un número.

*Diagrama: **SLO: lo que se promete, cuánta caída cabe y qué se hace.** A la izquierda, el presupuesto de error de un mes de 30 días: un SLO de 99 % permite 432 minutos de caída, uno de 99,5 % permite 216 y uno de 99,9 % permite 43,2. A la derecha, cuatro SLO propuestos para la plataforma (ilustrativos): puerta de modelos disponible al 99,5 %, primer token con `enterprise-fast` en menos de 2 segundos en el percentil 95, herramientas MCP con éxito del 99 % sin contar las negaciones de política y revocación completa de una baja en menos de 15 minutos. Abajo, el ciclo de un incidente en cinco pasos: detectar, clasificar, mitigar, comunicar y aprender.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/19-operacion-confiable.html#19-diagrama-6))

Dos decisiones de diseño hacen creíbles estos SLO. Primero, **qué cuenta como error**: una negación de la política MCP no es un error de la plataforma, es la política funcionando, y contarla haría que mejorar la seguridad empeorara el SLO. Segundo, **qué se mide en el borde del usuario**: la latencia que importa es la que ve la persona, no la que reporta el servidor.

Cuando el SLO se rompe, o cuando algo falla sin que se haya roto, hay un **incidente** (*incident*). La respuesta tiene un orden, y conviene escribirlo antes de necesitarlo:

1. **Detectar**: la alerta (capítulo 18) o el reporte de una persona.
2. **Clasificar**: severidad y dueño. Una escala posible: severidad 1 (sin servicio para todos, o riesgo para los datos: respuesta inmediata), 2 (degradación seria de un grupo) y 3 (molestia sin impacto crítico). Las severidades y los tiempos de respuesta de la empresa ficticia son una propuesta.
3. **Mitigar primero, entender después**: apagar la bandera, volver a la versión anterior, activar el interruptor de corte (capítulo 16). Las guías de operación paso a paso (*runbooks*) del capítulo 14, escritas como skills, cubren los casos conocidos.
4. **Comunicar**: a los afectados, con el estado y la hora de la siguiente actualización, sin esperar a tener la causa.
5. **Aprender**: una **revisión posterior sin culpables** (*blameless postmortem*): qué pasó, por qué el sistema lo permitió, qué cambia. Cada acción tiene dueño y fecha, y las que mejoran la plataforma entran al registro de mejoras (capítulo 21).

Una regla del curso: los agentes pueden **detectar y proponer** durante un incidente, pero las acciones irreversibles siguen necesitando aprobación humana (capítulo 15), y la recuperación no depende de ellos (capítulo 16).

> **Un caso real.** Un operador de servicios de la región automatizó la baja de empleados con un flujo de cinco pasos: revocar sesiones, desactivar la identidad, revocar claves, borrar conexiones y notificar. Una noche, la red entre el flujo y el servicio de claves falló a mitad del paso tres. El script antiguo, sin estado, se reintentó desde el principio: volvió a «desactivar» una identidad que ya lo estaba (sin daño) pero también envió por segunda vez la notificación, y alguien dentro de la empresa recibió dos avisos de baja. El caso menor mostró el riesgo grande: el paso de revocar claves no era idempotente y, en otra falla, habría dejado claves activas sin que nadie lo notara. Rehicieron el flujo con un motor durable, una clave de idempotencia por paso y un límite de cinco intentos que, al agotarse, avisa a una persona con la lista de pasos hechos.

> **En la práctica.** **El despliegue del viernes que no pasó.** Valeria Quintero quería publicar `agente-atencion` 1.3.0 un viernes por la tarde, para que el centro de atención lo tuviera el lunes. Rubén le mostró la bandera: el viernes, 1 % (solo el grupo de plataforma), el lunes por la mañana 5 %, y avanzar solo si las compuertas pasaban. A las cuatro horas del 5 %, con las 200 ejecuciones mínimas ya reunidas, la compuerta de tokens saltó: la cohorte nueva gastaba cuatro veces más que la vieja. La bandera se apagó sola, sin que nadie tocara el despliegue. Lo que habría sido una anomalía de tokens para todo el centro de atención fue un aviso para unas 20 personas durante cuatro horas, y la versión volvió al repositorio con el bucle de reintentos como motivo. Valeria puso el SLO de disponibilidad de la puerta, de 99,5 %, en el tablero: el presupuesto de ese mes seguía intacto.

## El principio

**Una automatización que puede correr dos veces debe dar el mismo resultado.**

Por eso la plataforma separa sus entornos, libera por etapas con compuertas que se apagan solas y reintenta con límites, claves de idempotencia y una salida cuando se agotan los intentos. Con un SLO y su presupuesto de error, esa confiabilidad pasa a ser un número que se puede negociar.

## Pruébate

### Pruébate

- **¿Por qué el skill que se despliega en producción debe ser el mismo archivo que se probó en staging?**
  Respuesta: Porque si se reconstruyera para cada entorno, lo probado no sería lo desplegado. Se promueve el mismo artefacto firmado; lo que cambia son los valores de configuración de cada entorno.
- **¿Qué diferencia hay entre desplegar y liberar, y qué herramienta las separa?**
  Respuesta: Desplegar es poner el código en producción; liberar es encenderlo para alguien. La bandera de funcionalidad los separa: el código está desplegado pero apagado hasta que la bandera lo activa por etapas.
- **En un despliegue al 5 %, una versión que cuadruplica los tokens sube el consumo global solo un 15 %. ¿Qué se debe mirar para detectarla?**
  Respuesta: La cohorte que tiene la versión nueva, comparada con la que sigue en la vieja, y no el total: el defecto se diluye entre quienes no lo tienen.
- **Una llamada para crear una clave virtual termina con «tiempo de espera agotado». ¿Es seguro reintentarla sin clave de idempotencia? ¿Por qué?**
  Respuesta: No necesariamente: no se sabe si la petición llegó. Si llegó y la respuesta se perdió, el reintento crea una segunda clave. Con una clave de idempotencia, el sistema reconoce el reintento y devuelve el mismo resultado.
- **¿Para qué errores conviene reintentar y para cuáles no?**
  Respuesta: Para los transitorios (tiempo de espera, 429, 503). No para los que no cambian al repetirse, como un 403 (la política negó) o un 400 (petición mal formada).
- **Un SLO de 99,9 % mensual, ¿cuánta caída permite en 30 días y para qué sirve ese número?**
  Respuesta: 43,2 minutos. Es el presupuesto de error: mientras queda, el equipo cambia con rapidez; cuando se agota, se detienen los cambios nuevos y se corrige la confiabilidad.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el patrón de bandeja de salida transaccional (*transactional outbox*) y qué problema resuelve cuando un servicio debe guardar un dato y publicar un evento a la vez?
   Pista: busca «transactional outbox pattern».
2. ¿Qué es el patrón saga y cómo se compensa un paso ya hecho cuando falla uno posterior?
   Pista: busca «saga pattern compensating transaction».
3. ¿Qué son los relojes lógicos (Lamport) y por qué los eventos de máquinas distintas no se ordenan de forma confiable por su hora?
   Pista: busca «Lamport logical clocks distributed systems».
4. ¿Qué son las tasas de consumo del presupuesto de error (*burn rate*) y cómo se usan para alertar de un SLO?
   Pista: busca «SRE workbook alerting on SLOs burn rate».
5. ¿Qué diferencia hay entre alta disponibilidad y recuperación ante desastres?
   Pista: busca «high availability vs disaster recovery».

## Para saber más

### Para saber más

- [Temporal](https://temporal.io/) · el motor de flujos durables, con su documentación, en inglés
- [NATS y JetStream](https://nats.io/) · el sistema de mensajes y su capa de persistencia, en inglés
- [OpenFeature](https://openfeature.dev/) · la interfaz neutral para banderas de funcionalidad, en inglés
- [Unleash](https://docs.getunleash.io/) · plataforma de banderas de código abierto, en inglés
- [Objetivos de nivel de servicio (libro SRE de Google)](https://sre.google/sre-book/service-level-objectives/) · SLI, SLO y SLA, en inglés
- [Circuit Breaker](https://martinfowler.com/bliki/CircuitBreaker.html) · el patrón explicado por Martin Fowler, en inglés
- [CloudEvents](https://cloudevents.io/) · la especificación de eventos de la CNCF, en inglés
- [Solicitudes idempotentes en la API de Stripe](https://docs.stripe.com/api/idempotent_requests) · un ejemplo de clave de idempotencia, en inglés
