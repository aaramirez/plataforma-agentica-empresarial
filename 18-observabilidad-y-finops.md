---
titulo: "Observabilidad y FinOps de la IA"
curso: "Plataforma agéntica empresarial"
posicion: "Capítulo 18 de 25"
url: https://aaramirez.github.io/plataforma-agentica-empresarial/18-observabilidad-y-finops.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Observabilidad y FinOps de la IA

*Cuando un agente tarda, falla o gasta de más, nadie puede arreglarlo si no ve qué pasó dentro. Este capítulo instrumenta la plataforma con OpenTelemetry, correlaciona cada traza con la ejecución, el usuario, el agente, el skill y la versión, cuida lo que no debe guardarse y convierte los tokens en costo con dueño. Termina con una advertencia: las horas recuperadas no son dinero ahorrado.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/18-observabilidad-y-finops.html.

## Las tres señales: métricas, registros y trazas, con OpenTelemetry

El martes a las 10:20 sonó una alerta en el canal de la plataforma: los tokens por hora de `agente-atencion` llevaban veinte minutos por encima del doble de lo habitual. El `finops-manager`, el agente de FinOps (*financial operations*, la práctica de medir y repartir el costo de la tecnología), preparó el informe y Matías Ochoa lo revisó. El informe decía qué subía, pero no por qué: la latencia del proveedor era normal y las llamadas al modelo también. Sin ver **por dentro** de cada ejecución, habría tardado un día en descubrirlo. Con una traza, tardó un minuto: la herramienta `ticket_search` fallaba por tiempo de espera, y la versión nueva del agente la reintentaba con todo el contexto.

**Observabilidad** (*observability*) es la capacidad de entender qué ocurre dentro de un sistema a partir de lo que emite. Se apoya en tres señales:

| Señal | Qué responde | Ejemplo en la plataforma |
|---|---|---|
| **Métricas** (*metrics*) | ¿Cuánto y a qué ritmo? Números agregados en el tiempo | Solicitudes por minuto, latencia p95 (el tiempo que no supera el 95 % de las solicitudes), tokens por hora, gasto por agente |
| **Registros** (*logs*) | ¿Qué pasó? Eventos con fecha y contexto | «Política negó `billing_invoice_read` a `agente-atencion`» |
| **Trazas** (*traces*) | ¿Por dónde pasó? El recorrido de una ejecución entre componentes | Una ejecución del agente: dos llamadas al modelo y una herramienta |

> **Imagínalo así.** Piensa en una encomienda. Las métricas son el tablero de la empresa de mensajería: paquetes entregados por hora y tiempo medio. Los registros son las anotaciones sueltas: «puerta cerrada, se dejó aviso». La traza es el rastreo de **tu** paquete: salió de la bodega a las 8:10, pasó por el centro a las 9:40, estuvo 4 horas detenido en la aduana. Con solo el tablero sabes que algo anda mal; con el rastreo sabes dónde.

**OpenTelemetry** (*OpenTelemetry*, OTel, proyecto de la CNCF, la fundación de la nube nativa) es el estándar abierto para producir y mover esas tres señales sin atarse a un proveedor. Tiene cuatro piezas que conviene distinguir:

- **API y SDK** (*software development kit*, kit de desarrollo): la biblioteca que se usa en el código (hay para Python, Java, JavaScript y otros). La API es lo que llama tu código; el SDK decide qué hacer con lo que se produce.
- **OTLP** (*OpenTelemetry Protocol*): el formato en que viajan las señales entre componentes.
- **Recolector** (*Collector*): un servicio intermedio que recibe señales, las procesa y las reenvía. Es el lugar para quitar datos sensibles, agrupar y decidir a qué destino va cada señal.
- **Convenciones semánticas** (*semantic conventions*): nombres estándar para los atributos, como `http.request.method` o, para IA generativa, `gen_ai.request.model`.

*Diagrama: **Tres señales, un recolector y un destino por señal.** A la izquierda, las fuentes: la puerta de modelos (LiteLLM), la puerta MCP, los agentes con sus skills y los clientes. Todas envían OTLP al recolector de OpenTelemetry, que recibe, procesa (quita atributos sensibles, agrupa en lotes, muestrea trazas largas, etiqueta el entorno) y exporta. A la derecha, un destino por señal: métricas a Prometheus (guarda números en el tiempo), registros a Loki (guarda eventos) o al SIEM (el sistema de seguridad del capítulo 17), trazas a Langfuse o Tempo (guardan los recorridos). Grafana (dibuja los paneles) lee de los tres, y Alertmanager (envía las alertas) avisa a una persona o al agente FinOps.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/18-observabilidad-y-finops.html#18-diagrama-1))

La ventaja de poner el recolector en medio es práctica: si mañana la empresa cambia de Langfuse a otro destino, o si seguridad pide enviar los registros a su SIEM, se cambia **una configuración del recolector**, no el código de cada agente. En licencias: Prometheus y el recolector de OpenTelemetry son Apache 2.0, y Grafana, Loki y Tempo son AGPL 3.0 (*GNU Affero General Public License*), una licencia que obliga a publicar los cambios si se ofrece el servicio modificado a terceros. Las versiones comerciales de algunos productos agregan funciones de pago; el capítulo 3 explica qué revisar.

## Trazas de LLM y de agentes: Langfuse y Phoenix como ejemplos

Una **traza** (*trace*) es el árbol de todo lo que ocurrió en una solicitud. Cada nodo del árbol es un **tramo** (*span*): una llamada al modelo, una herramienta, una consulta a la base de conocimiento. Cada tramo tiene inicio, duración, estado (éxito o error), un tramo padre y **atributos**: pares clave-valor con lo que se quiera registrar.

Una ejecución del agente de atención es un árbol de cuatro tramos:

*Diagrama: **Una ejecución normal de agente-atencion 1.2.0, en cascada.** El tiempo corre de izquierda a derecha, de 0 a 3 segundos. El tramo raíz (rosa) es la ejecución completa del agente, de 2,9 s. Dentro de él, tres hijos en orden: una llamada al modelo (azul) de 1,2 s con 820 tokens de entrada y 90 de salida; la herramienta `ticket_search` (verde) de 0,3 s; y una segunda llamada al modelo de 1,4 s con 1.400 tokens de entrada y 210 de salida. Abajo, los atributos que lleva cada tramo.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/18-observabilidad-y-finops.html#18-diagrama-2))

Para IA generativa, OpenTelemetry está definiendo **convenciones semánticas para IA generativa** (*GenAI semantic conventions*): los tramos de una llamada al modelo se llaman `chat <modelo>`, el de un agente `invoke_agent <nombre>`, el de una herramienta `execute_tool <herramienta>`, y los atributos incluyen `gen_ai.request.model`, `gen_ai.usage.input_tokens` y `gen_ai.usage.output_tokens`. Es útil saber que esas convenciones aún tienen estado «en desarrollo» (*development*): los nombres pueden cambiar entre versiones, y la plataforma debe fijar la versión que usa.

Las trazas de IA tienen una diferencia con las de un servicio web: además de duración y error, importan **tokens, costo y contenido**. Dos productos de código abierto están hechos para eso, y los dos aceptan datos en el formato de OpenTelemetry:

- **Langfuse** (*Langfuse*): plataforma de observabilidad para aplicaciones con modelos de lenguaje. Muestra trazas y sesiones, calcula el costo a partir de una tabla de precios por modelo, guarda evaluaciones y administra versiones de prompts. Puede instalarse en infraestructura propia, y recibe OTLP en su punto `/api/public/otel`. Su repositorio es MIT salvo las carpetas `ee`, de funciones empresariales con licencia comercial: un caso de *open core* (capítulo 3).
- **Phoenix** (*Arize Phoenix*): herramienta de trazas y evaluación, también autoalojable, que usa **OpenInference**, un conjunto de convenciones y bibliotecas de instrumentación de IA que se apoya en OpenTelemetry. Su licencia es Elastic License 2.0, de código disponible pero no abierto en el sentido estricto de la OSI (*Open Source Initiative*, la entidad que define qué es código abierto; *source available*).

No se instalan los dos: el capítulo 3 recomienda una sola pieza por dominio. Si la empresa ya tiene Grafana y Tempo, las trazas de IA pueden ir allá con los atributos `gen_ai.*`, y se pierde solo la comodidad de una pantalla hecha para prompts y costos.

> **Laboratorio interactivo: Una traza por dentro: abre la ejecución de un agente y mira cada llamada, su latencia, sus tokens y su costo**
>
> Abre las tres ejecuciones, una por una. En la primera, mira cómo se reparte el tiempo. En la segunda (versión 1.3.0), cuenta cuántos tokens trae cada llamada al modelo. En la tercera, compara el tiempo en el modelo con el tiempo en la herramienta. Toca un tramo para ver sus atributos y cambia la política del texto de los prompts.
>
> Datos inventados con los precios del curso: enterprise-fast a 0,20 USD por millón de tokens de entrada y 0,80 de salida. Toca un tramo para ver sus atributos.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/18-observabilidad-y-finops.html#18-lab-1

## Correlacionar por ejecución, usuario, agente, skill y versión

Una traza aislada responde una pregunta. Para responder muchas hay que poder **correlacionar**: ¿cuánto gasta este skill? ¿Qué versión del agente tiene más errores? ¿Quién lanzó esta ejecución? La plataforma lo resuelve con seis claves que viajan en cada tramo, registro y cuenta de gasto:

- **`empresa.ejecucion_id`**: identifica una ejecución completa (el mismo valor que usa el registro de ejecuciones del capítulo 22).
- **`user.id`**: la persona que lo pidió (en el ejemplo, `cbastidas`).
- **`empresa.agente`** y **`empresa.agente_version`**: qué agente y qué versión del manifiesto del capítulo 11.
- **`empresa.skill`**: el skill activo, con la versión del capítulo 9.
- **El alias de modelo**: `enterprise-fast`, `enterprise-code` o `enterprise-reasoning`, no el proveedor.

Los nombres con prefijo `empresa.` son una convención propuesta para este curso, no un estándar; `user.id` sí es un atributo de OpenTelemetry (`enduser.id`, su nombre anterior, quedó obsoleto). La clave está en **propagarlas**: el agente las pone en el tramo raíz, y la puerta de modelos y la puerta MCP las reciben en un encabezado y las repiten. Así el tramo `chat enterprise-fast` de la puerta puede asociarse con el agente que lo pidió. Para que LiteLLM registre el gasto con la misma clave, el agente pasa etiquetas en la solicitud, y la puerta las suma a su registro de gasto.

*Diagrama: **Seis claves y dónde vive cada una.** Una fila por clave: identificador de ejecución, usuario, agente, skill, versión y alias de modelo. Cuatro columnas de destino: trazas, registros, métricas y gasto de la puerta. Las seis claves van en trazas y registros; en las métricas solo van las que tienen pocos valores (agente, skill, versión, alias), porque la ejecución y el usuario tienen demasiados y harían crecer sin control la cantidad de series. Abajo, la explicación de la cardinalidad.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/18-observabilidad-y-finops.html#18-diagrama-3))

Esa última distinción es un error frecuente. En un sistema de métricas como Prometheus, **cada combinación distinta de etiquetas es una serie** que se guarda por separado. Con las etiquetas `agente`, `skill`, `version` y `alias`, hay quizá cien series. Si alguien agrega `ejecucion_id` o `usuario`, hay una serie por ejecución o por persona: millones. A esa explosión se le llama **cardinalidad** (*cardinality*) y es la causa más común de que una base de métricas se caiga. Las preguntas por persona o por ejecución se responden en las trazas y en el gasto de la puerta, que están hechos para tener un registro por solicitud.

## Lo que no se guarda: prompts sensibles sin necesidad

Una traza que guarda el texto completo de cada pedido y cada respuesta es la mejor herramienta de depuración que existe, y también el repositorio de datos personales más grande de la empresa. La regla del curso es la del capítulo 17: **por defecto se guardan los metadatos, no el contenido**.

| Se guarda siempre | Se guarda solo con una razón | No se guarda |
|---|---|---|
| Identificadores, tiempos, estado | El texto de un tramo concreto, para una ejecución en depuración, con caducidad corta | Claves, tokens y credenciales |
| Tokens y costo | Una muestra de ejecuciones con datos ya enmascarados, para evaluaciones | El razonamiento interno privado del modelo |
| Largo del pedido, tipos de datos detectados |  | Datos `restringido` sin enmascarar |

Tres mecanismos lo hacen cumplir. Primero, el agente **no pone el texto** en los atributos (como el ejemplo `empresa.pedido_chars`, solo el largo). Segundo, el **recolector** quita atributos que no deben pasar, como último filtro: si un desarrollador instrumenta mal una biblioteca, el recolector borra los campos que llevan el texto, como `gen_ai.input.messages` y `gen_ai.output.messages` (según la versión de las convenciones; antes se llamaban `gen_ai.prompt` y `gen_ai.completion`), antes de exportar. Tercero, **Presidio** pasa por el texto que de verdad se guarde (capítulo 17) y la **retención** del nivel de datos decide cuándo se borra. Que la plataforma quiera medir calidad con ejemplos reales (capítulos 20 a 22) no cambia la regla: esos ejemplos entran a un conjunto de evaluación **con los datos enmascarados y con dueño**, no por una traza abierta a todos.

## Paneles y alertas con Prometheus y Grafana

**Prometheus** (*Prometheus*, proyecto de la CNCF con licencia Apache 2.0) guarda métricas como series de tiempo y las consulta con su lenguaje de consultas, PromQL (*Prometheus Query Language*). **Grafana** (*Grafana*, AGPL 3.0) dibuja paneles sobre Prometheus, Loki, Tempo y muchas otras fuentes. **Alertmanager** envía las alertas que dispara Prometheus a una persona, un canal o, en esta plataforma, al `finops-manager`. LiteLLM publica métricas para Prometheus (solicitudes, tokens, latencia y gasto, por clave, equipo y modelo), aunque algunas son de las funciones de pago de LiteLLM: se revisa su documentación antes de depender de una.

Los paneles se organizan por **la pregunta de quien mira**, no por la herramienta:

| Panel | Quién lo mira | Métricas principales |
|---|---|---|
| Salud de la plataforma | Rubén, plataforma | Disponibilidad de cada puerta, latencia p95, errores por tipo, cola |
| Uso y adopción | Valeria, dueña de la plataforma | Usuarios activos por grupo, ejecuciones por agente, skills más usados |
| Costo | Matías, FinOps | Gasto por grupo, agente, skill y alias; proyección del mes; porcentaje del tope |
| Seguridad | Irene | Negaciones de política, detecciones de datos personales (PII), intentos de salida bloqueados |

Para las alertas, la regla que más sirve es esta: **alertar por el cambio de ritmo, no solo por el tope**. Una alerta «el grupo llegó al 100 % de su presupuesto» sirve para saber que el mes se acabó; una alerta «los tokens por hora de `agente-atencion` superan el doble de la semana anterior a la misma hora» sirve para parar un bucle antes de que cueste. La segunda se escribe en una línea de PromQL, y es la que habría detectado la anomalía de tokens:

```
# alerts/finops.yaml  (Prometheus, regla de alerta; los nombres de métrica son ilustrativos)
groups:
  - name: finops
    rules:
      - alert: ConsumoDeTokensAnomalo
        expr: |
          sum by (agente, version) (rate(tokens_total[15m]))
            > 2 * sum by (agente, version) (rate(tokens_total[15m] offset 1w))
        for: 15m
        labels: {severidad: aviso, dueno: finops-manager}
        annotations:
          resumen: "{{ $labels.agente }} {{ $labels.version }} gasta más del doble que hace una semana"
```

Línea por línea: `rate(tokens_total[15m])` es el ritmo de tokens de los últimos 15 minutos; `offset 1w` mira el mismo dato de hace una semana; la comparación `> 2 *` dispara cuando el ritmo actual es más del doble; `for: 15m` evita alertar por un pico breve; y `labels` envía la alerta al `finops-manager`, que prepara el informe (capítulo 15). La métrica se llama `tokens_total` porque el nombre real depende del exportador que se use.

*Diagrama: **La anomalía de tokens de agente-atencion 1.3.0 (cifras ilustrativas).** Barras de tokens por hora de las 8:00 a las 16:00. Hasta las 10:00 el consumo ronda los 5 millones por hora (azul). A las 10:00 se activa la versión 1.3.0 y el consumo salta a 20 millones (rosa). La línea punteada es el umbral de alerta: el doble de la línea base. Debajo, la cronología: ① activación, ② alerta a las 10:20, ③ informe del agente FinOps a las 10:40 con la versión como causa, ④ aprobación humana y vuelta a 1.2.0 a las 11:05, tras lo cual el consumo regresa a lo normal.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/18-observabilidad-y-finops.html#18-diagrama-4))

## El costo total: modelos, infraestructura, licencias, mantenimiento, personas y red

Cuando alguien dice «la IA nos cuesta tanto al mes», casi siempre se refiere a la factura de los modelos, que es lo único que llega con nombre y número. La plataforma tiene otros costos y, en la empresa ficticia, son mucho mayores:

**costo total = modelos + infraestructura + licencias + mantenimiento + personas + red y almacenamiento**

- **Modelos**: los tokens, a los precios de los alias (capítulo 5).
- **Infraestructura**: servidores, base de datos, respaldos y el ambiente de pruebas.
- **Licencias y soporte**: funciones de pago de piezas con núcleo abierto, soporte comercial.
- **Mantenimiento**: actualizaciones de seguridad, guardias, formación y revisión de dependencias.
- **Personas**: el tiempo del equipo de plataforma, seguridad y FinOps, y el de los dueños federados.
- **Red y almacenamiento**: salida de datos, trazas y registros retenidos.

*Diagrama: **Costo total mensual ilustrativo para 450 usuarios activos.** Barras horizontales, de mayor a menor: personas del equipo de plataforma (US$ 14.000, el 72 %), modelos (2.000, cerca del 10 %), mantenimiento (1.800), infraestructura (1.000), licencias y soporte (500) y red y almacenamiento (100). Total: US$ 19.400 al mes, unos US$ 43 por usuario activo. Las cifras son del curso, no de un caso real.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/18-observabilidad-y-finops.html#18-diagrama-5))

La lección del gráfico no es que las personas sean caras, sino que **optimizar solo los tokens optimiza una de las barras más cortas**. Cambiar de modelo para ahorrar un 20 % de los tokens ahorra unos US$ 400; que el equipo de plataforma no tenga que corregir a mano una anomalía cada semana puede ahorrar más. Medir el costo completo también protege de un error contrario: comparar la plataforma con un servicio comercial por usuario mirando solo la tarifa de este y no el trabajo que la plataforma propia exige.

La atribución completa del costo de modelos se hace con las seis claves: el gasto por persona y grupo ya lo lleva la puerta (capítulo 5); por agente, skill y versión sale de las etiquetas de la traza. **Cada token tiene dueño**: sin esa atribución, el presupuesto es un número sin responsable.

> **Laboratorio interactivo: Tablero FinOps: mueve modelos, usuarios y tareas y mira el costo por empleado, por agente y por skill**
>
> Cambia el modo de agrupar (grupo, agente, skill o modelo) y mira cómo las mismas cifras se leen distinto. Cambia el alias del agente de finanzas: ¿cuánto sube? Pon la versión 1.3.0 de atención y mira por qué ninguna cuota la detiene a tiempo. Sube las tareas de código al día y mira cuándo el piloto choca con su tope.
>
> Un mes de 22 días laborales (30 para el centro de atención, que trabaja todos los días; su consumo normal es de unos US$ 38 al día), con los precios del curso (enterprise-fast 0,20 / 0,80; enterprise-code 3 / 15; enterprise-reasoning 5 / 25 USD por millón de tokens, entrada / salida). Los tokens por tarea y las tareas por día son ilustrativos. Cuando la puerta aplica el tope por persona, el gasto se corta en ese valor.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/18-observabilidad-y-finops.html#18-lab-2

## Valor potencial y ahorro real: horas recuperadas no son dinero ahorrado

Cuando se presenta una plataforma de IA a la dirección, la cifra que más se usa es «las personas recuperan 12 horas al mes cada una». Multiplicada por el costo laboral, produce un número grande y atractivo: el **valor potencial** (*potential value*). La trampa es creer que ese número es **ahorro**.

Una hora recuperada solo se convierte en dinero si cambia un gasto: una hora extra que ya no se paga, un temporal que no se contrata, un servicio externo que se cancela. Si la persona usa esa hora para atender más casos, el beneficio es real pero **es otra clase de valor** (más servicio, menos espera), y se mide con otro indicador. Si la hora simplemente se disuelve en el día, no hay beneficio medible.

*Diagrama: **Horas recuperadas no son dinero ahorrado (cifras ilustrativas, por mes).** A la izquierda, 5.400 horas recuperadas a US$ 12 por hora: valor potencial de US$ 64.800. De esas horas, 3.700 se reabsorben en más trabajo (US$ 0 de gasto evitado), 900 evitan horas extra con recargo de 25 % (US$ 13.500) y 800 evitan contratar personal temporal (US$ 9.600). El ahorro efectivo es de US$ 23.100, y frente a un costo total de US$ 19.400 el balance es de +3.700 al mes. La regla: valor potencial y ahorro efectivo se informan por separado y solo el segundo entra al balance.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/18-observabilidad-y-finops.html#18-diagrama-6))

La regla del curso: **se informan las dos cifras, por separado, con su método**. El valor potencial se estima con encuestas y telemetría (por ejemplo, tiempo por ticket con y sin asistente). El ahorro efectivo se mide contra el presupuesto: horas extra pagadas, temporales, contratos. Una plataforma que muestra valor potencial de US$ 64.800 y ahorro efectivo de US$ 23.100 es creíble; una que presenta US$ 64.800 como ahorro pierde credibilidad cuando finanzas pregunta dónde se ve en el presupuesto. La adopción y el caso de negocio se tratan a fondo en [IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/temario.html); aquí solo importa que los datos para medirlos salgan de la plataforma.

## Práctica: instrumentar una función en Python con OpenTelemetry y ver la traza en la consola

### Práctica (en la terminal): Una traza de agente con OpenTelemetry, a la consola

Vas a instrumentar una ejecución simulada del agente de atención (dos llamadas al modelo y una herramienta) y a ver su traza impresa en la terminal, con tokens, costo y las claves de correlación. No necesita red ni claves: el exportador a consola solo imprime. Crea y activa un entorno virtual:

```
# Windows
python -m venv otel-env
otel-env\Scripts\activate

# macOS y Linux
python3 -m venv otel-env
source otel-env/bin/activate
```

1. Instala el SDK de OpenTelemetry:

```
pip install opentelemetry-sdk
```

2. Guarda este programa como `traza_agente.py`:

```
"""Una ejecucion de agente simulada, instrumentada con OpenTelemetry y exportada a la consola."""
import time
from opentelemetry import trace
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import ConsoleSpanExporter, SimpleSpanProcessor

# Precios del curso (USD por millon de tokens, entrada / salida)
PRECIOS = {"enterprise-fast": (0.20, 0.80)}

recurso = Resource.create({"service.name": "agente-atencion", "service.version": "1.2.0"})
proveedor = TracerProvider(resource=recurso)

def una_linea(span):
    """Una linea por tramo: su padre, su duracion y sus atributos."""
    padre = f"{span.parent.span_id:016x}" if span.parent else "(raiz)"
    ms = (span.end_time - span.start_time) / 1e6
    return (f"{span.name}\n   traza={span.context.trace_id:032x}\n   tramo={span.context.span_id:016x}  padre={padre}  duracion={ms:.0f} ms\n"
            + "".join(f"   {k} = {v}\n" for k, v in span.attributes.items()))

proveedor.add_span_processor(SimpleSpanProcessor(ConsoleSpanExporter(formatter=una_linea)))
trace.set_tracer_provider(proveedor)
tracer = trace.get_tracer("empresa.plataforma")

def costo(alias, tokens_in, tokens_out):
    p_in, p_out = PRECIOS[alias]
    return (tokens_in * p_in + tokens_out * p_out) / 1_000_000

def llamar_modelo(alias, tokens_in, tokens_out):
    with tracer.start_as_current_span("chat " + alias) as span:
        span.set_attribute("gen_ai.operation.name", "chat")
        span.set_attribute("gen_ai.request.model", alias)
        span.set_attribute("gen_ai.usage.input_tokens", tokens_in)
        span.set_attribute("gen_ai.usage.output_tokens", tokens_out)
        span.set_attribute("empresa.costo_usd", round(costo(alias, tokens_in, tokens_out), 6))
        time.sleep(0.05)  # el modelo tarda

def buscar_ticket(ticket_id):
    with tracer.start_as_current_span("execute_tool ticket_search") as span:
        span.set_attribute("gen_ai.tool.name", "ticket_search")
        span.set_attribute("empresa.ticket_id", ticket_id)
        time.sleep(0.02)

def ejecutar_agente(usuario, pedido):
    with tracer.start_as_current_span("invoke_agent agente-atencion") as span:
        span.set_attribute("empresa.ejecucion_id", "ej-2026-0001")
        span.set_attribute("user.id", usuario)
        span.set_attribute("empresa.agente", "agente-atencion")
        span.set_attribute("empresa.agente_version", "1.2.0")
        span.set_attribute("empresa.skill", "ticket-triage")
        # el texto del pedido NO se guarda: solo su largo
        span.set_attribute("empresa.pedido_chars", len(pedido))
        llamar_modelo("enterprise-fast", 820, 90)
        buscar_ticket("TCK-1042")
        llamar_modelo("enterprise-fast", 1400, 210)

ejecutar_agente("cbastidas", "El cliente dice que su factura de marzo esta duplicada")
```

3. Córrelo:

```
# Windows
python traza_agente.py

# macOS y Linux
python3 traza_agente.py
```

4. Cambia el segundo `llamar_modelo` a `llamar_modelo("enterprise-fast", 5600, 210)` y vuelve a correrlo. Después cambia `empresa.pedido_chars` por `empresa.pedido` con el texto completo y piensa quién podría leerlo.

**Qué observar:** el programa imprime cuatro tramos. Los tres primeros que terminan (los dos `chat` y la herramienta) son hijos del cuarto, `invoke_agent`, que se imprime último porque es el que termina de último: los tres tienen su `padre` apuntando al `tramo` de `invoke_agent`, y los cuatro comparten la misma `traza`. Los costos de las dos llamadas son 0,000236 y 0,000448 dólares (820 × 0,20 + 90 × 0,80 = 236 millonésimas; 1.400 × 0,20 + 210 × 0,80 = 448). La duración de `invoke_agent` es la suma de sus hijos más un poco; en tu máquina será parecida a 120 ms. Con 5.600 tokens de entrada, el costo de la segunda llamada sube a 0,001288, casi el triple, y es visible sin abrir ningún panel. Los identificadores de traza y tramo cambian en cada corrida. El mismo programa, con un exportador OTLP en lugar del de consola, enviaría estas trazas a un recolector o a Langfuse sin tocar la lógica del agente.

> **Un caso real.** Un operador de servicios de la región llevaba tres meses con su asistente interno cuando el área de finanzas notó que la factura de modelos había subido más de un 60 % sin que el número de usuarios cambiara. El panel por grupo no ayudaba: todo estaba dentro de los topes. Al agrupar el gasto por agente y versión, apareció que una sola versión de un agente, publicada seis semanas antes, enviaba cada vez el historial completo de la conversación en lugar de un resumen, y lo hacía en cada paso. La corrección tomó una tarde; encontrarla, sin las claves de correlación, había tomado dos semanas de conjeturas. El equipo agregó desde entonces una alerta de cambio de ritmo por agente y versión, no solo por grupo.

> **En la práctica.** **Matías y el informe de la primera semana.** Cuando Matías Ochoa, de FinOps, recibió su primer panel, abrió el costo por grupo y vio que `grp-finanzas` estaba al tope. Cambió la agrupación a agente y a skill: el tope se alcanzaba por un solo skill, `invoice-reconciliation`, que usaba `enterprise-reasoning` para tareas que `enterprise-fast` hacía igual de bien en las pruebas. Propuso cambiar el alias y el gasto del grupo bajó de US$ 360 al tope a unos US$ 20 al mes. Cuando le pidieron justificar el ahorro a la dirección, evitó la cifra de horas y presentó dos filas: «valor potencial, por estimación» y «ahorro efectivo, medido contra el presupuesto». Valeria Quintero usó la segunda en la presentación del primer hito.

## El principio

**Cada token tiene dueño: persona, proyecto, agente, skill y versión.**

Con esas claves, una traza explica por qué subió el gasto y una alerta de cambio de ritmo lo detecta antes de que el tope llegue tarde. Y a la dirección le llegan el costo total, no solo los tokens, y el ahorro efectivo, no las horas recuperadas, cada uno con su método.

## Pruébate

### Pruébate

- **¿Qué responde cada una de las tres señales y cuál usarías para saber por qué una ejecución concreta tardó 12 segundos?**
  Respuesta: Las métricas responden cuánto y a qué ritmo, los registros qué pasó y las trazas por dónde pasó una ejecución. Para una ejecución concreta se usa la traza: muestra qué tramo consumió el tiempo.
- **¿Para qué sirve poner un recolector de OpenTelemetry entre las aplicaciones y los destinos?**
  Respuesta: Para procesar las señales en un solo lugar (quitar atributos sensibles, agrupar, muestrear) y para cambiar de destino sin modificar el código de los agentes.
- **¿Por qué `ejecucion_id` y `usuario` no van como etiquetas de las métricas?**
  Respuesta: Porque cada valor distinto crea una serie nueva y esos dos tienen millones de valores: la cardinalidad desbordaría la base de métricas. Esas preguntas se contestan con trazas y con el gasto de la puerta.
- **Una alerta dispara cuando el grupo llega al 100 % de su presupuesto, y otra cuando los tokens por hora superan el doble de la semana pasada. ¿Cuál habría detectado antes la anomalía de tokens y por qué?**
  Respuesta: La segunda: la versión defectuosa cuadruplica el consumo diario del grupo (de unos US$ 38 a unos US$ 152) y el tope del mes, de US$ 1.350, se agotaría en unos nueve días, cuando ya cortaría a todo el centro de atención. La primera salta tarde; la de cambio de ritmo salta a los 20 minutos.
- **La plataforma cuesta US$ 19.400 al mes y los modelos son US$ 2.000. ¿Qué error se comete al decidir solo mirando los tokens?**
  Respuesta: Se optimiza una de las barras más cortas: en el ejemplo, las personas son el 72 % del costo. El costo total incluye infraestructura, licencias, mantenimiento, personas y red.
- **Un panel dice que la IA «recupera 5.400 horas al mes». ¿Por qué eso no son US$ 64.800 de ahorro?**
  Respuesta: Porque una hora recuperada solo es ahorro si cambia un gasto (horas extra, temporales, contratos). Las horas que se reabsorben en más trabajo son valor, pero no dinero que deja de gastarse.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un percentil (p50, p95, p99) y por qué la latencia de un sistema se reporta con percentiles y no con el promedio?
   Pista: busca «latency percentiles p95 p99 vs average».
2. ¿Qué es el muestreo de trazas basado en la cola (*tail-based sampling*) y qué ventaja tiene frente al muestreo al inicio?
   Pista: busca «OpenTelemetry tail sampling processor».
3. ¿Qué es un histograma en Prometheus y por qué se usa para medir latencias en lugar de un contador?
   Pista: busca «Prometheus histogram vs summary».
4. ¿Qué es el costo unitario (por conversación o por ticket resuelto) y por qué FinOps lo prefiere al gasto total para juzgar un agente?
   Pista: busca «FinOps unit economics cost per transaction».
5. ¿Qué es OpenCost y qué parte del costo total de una plataforma ayuda a medir?
   Pista: busca «OpenCost CNCF cost monitoring».

## Para saber más

### Para saber más

- [OpenTelemetry: señales](https://opentelemetry.io/docs/concepts/signals/) · métricas, registros y trazas, en inglés
- [OpenTelemetry para Python](https://opentelemetry.io/docs/languages/python/getting-started/) · primeros pasos con el SDK, en inglés
- [Convenciones semánticas de IA generativa](https://github.com/open-telemetry/semantic-conventions-genai) · repositorio con los atributos gen_ai.*, en inglés
- [Langfuse](https://langfuse.com/docs) · documentación de trazas, sesiones y costos, en inglés
- [Prometheus](https://prometheus.io/) · el sistema de métricas, en inglés
- [Grafana](https://grafana.com/oss/) · paneles de código abierto, en inglés
- [Métricas de LiteLLM para Prometheus](https://docs.litellm.ai/docs/proxy/prometheus) · qué publica la puerta de modelos, en inglés
- [OpenCost](https://www.opencost.io/) · monitoreo de costos de la CNCF, en inglés
