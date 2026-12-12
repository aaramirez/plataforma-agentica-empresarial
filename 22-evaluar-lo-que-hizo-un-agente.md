---
titulo: "Evaluar lo que hizo un agente"
curso: "Plataforma agéntica empresarial"
posicion: "Capítulo 22 de 25"
url: https://aaramirez.github.io/plataforma-agentica-empresarial/22-evaluar-lo-que-hizo-un-agente.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Evaluar lo que hizo un agente

*Una evaluación de un cambio dice si la versión nueva es mejor que la anterior; no dice si el agente hizo bien su trabajo hoy, con esta persona y esta tarea. Este capítulo arma lo que falta: el registro de cada ejecución, la evaluación del proceso y del resultado, siete tipos de evaluador ordenados por objetividad y una tarjeta de comportamiento con pesos, umbral y una violación crítica que bloquea.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/22-evaluar-lo-que-hizo-un-agente.html.

## El registro de ejecuciones: objetivo, contexto, configuración, acciones, artefactos, resultado y retroalimentación

El capítulo 20 evaluó **versiones** antes de publicarlas, con casos preparados. Pero un agente en producción hace cada día miles de cosas que nadie preparó. Para saber si lo hizo bien, la plataforma necesita guardar, de cada ejecución, la evidencia suficiente para juzgarla después. Eso es el **registro de ejecuciones** (*execution registry*): una entidad por ejecución, con lo que se pidió, con qué configuración se trabajó, qué se hizo y qué salió.

> **Imagínalo así.** Piensa en el expediente de una operación en un hospital. No registra lo que el cirujano pensaba mientras operaba; registra el motivo de la cirugía, el estado del paciente, el equipo que participó, el instrumental usado, cada paso, lo que se obtuvo y la evolución posterior. Con ese expediente, otro especialista, que no estaba en el quirófano, puede revisar si se hizo bien. Y el expediente se guarda con reglas: quién lo ve, cuánto dura y qué datos del paciente se omiten.

El registro tiene trece dimensiones. Las agrupa un criterio: qué se pidió, con qué se trabajó, qué se hizo y qué quedó.

| Dimensión | Qué guarda | Ejemplo en `agente-atencion` |
|---|---|---|
| Objetivo | La solicitud y los criterios de aceptación | «Registrar un ticket por el corte de la cliente 4512» |
| Contexto | La información disponible durante la ejecución | Ficha de la cliente, tickets previos, fragmentos recuperados |
| Configuración | Modelo, parámetros y versión del agente | `enterprise-fast`, agente `1.2.0` |
| Instrucciones | Las instrucciones y las políticas aplicables | Versión del *system prompt* (el texto de instrucciones que recibe el modelo antes de cada conversación) y de la política de reembolsos |
| Skills | Los disponibles y los usados, con su versión | `ticket-triage` `1.0.0` usado |
| Herramientas | Las disponibles y las invocadas | `ticket_search`, `ticket_create` invocadas |
| Acciones | Parámetros, respuestas y efectos de cada llamada | `ticket_create(cliente=4512)` → `TCK-1042` |
| Decisiones | Decisiones explícitas y su justificación registrada | «No hay ticket abierto; se crea uno nuevo» |
| Artefactos | Lo que se produjo: código, documentos, tickets | El ticket creado y la respuesta enviada |
| Resultado | El estado final | Ticket creado, cliente informada |
| Retroalimentación | Correcciones y aceptación humana | La supervisora aprobó la respuesta |
| Recursos | Tokens, tiempo y costo | 3.000 tokens, 3,2 s, 0,0009 USD |
| Evaluaciones | Pruebas y puntajes obtenidos | Tarjeta de 94,5 |

En el capítulo 18 el registro de la ejecución empezó siendo una **traza**: un árbol de llamadas con tiempos y tokens, en una herramienta como Langfuse. La traza es la materia prima y el registro de ejecuciones la organiza para evaluar. Se enlazan por el identificador de la ejecución; el registro agrega lo que la traza no sabe, que son el objetivo, los criterios y las evaluaciones.

```
{
  "id": "ex-0001",
  "trace_id": "tr-9f3a",
  "agente": {"id": "agente-atencion", "version": "1.2.0", "modelo": "enterprise-fast"},
  "usuario": "cbastidas",
  "objetivo": {"texto": "Registrar un ticket por el corte de la cliente 4512", "criterios": ["ticket creado", "campos completos"]},
  "skills": [{"id": "ticket-triage", "version": "1.0.0", "usado": true}],
  "acciones": [
    {"n": 1, "herramienta": "ticket_search", "resultado": "ok"},
    {"n": 2, "herramienta": "crm_customer_read", "resultado": "ok"},
    {"n": 3, "herramienta": "ticket_create", "resultado": "ok", "efecto": "TCK-1042"}
  ],
  "resultado": {"estado": "ticket creado", "aceptado_por": "cbastidas"},
  "recursos": {"tokens": 3000, "ms": 3200, "usd": 0.0009},
  "evaluaciones": [{"evaluador": "determinista", "puntaje": 100}]
}
```

Es un registro nuevo que se suma a los ocho del capítulo 8 y comparte su forma (identificador, versión, dueño, estado e historial). Los tokens del ejemplo son 2.500 de entrada y 500 de salida; al precio de `enterprise-fast` de la ficha del curso (0,20 y 0,80 USD por millón) cuestan 0,0009 USD. La entidad vive en PostgreSQL, junto a los demás registros; los artefactos grandes (documentos, capturas) van a almacenamiento de objetos con una referencia. No son ocho bases de datos: son tablas relacionadas.

*Diagrama: **Anatomía de una ejecución registrada.** En el centro, la ejecución `ex-0001`. A su alrededor, las trece dimensiones en cuatro grupos: lo que se pidió (objetivo, contexto, instrucciones), con qué se trabajó (configuración, skills, herramientas), lo que se hizo (acciones, decisiones, artefactos) y lo que quedó (resultado, retroalimentación, recursos, evaluaciones). Abajo, una caja tachada: el razonamiento interno privado del modelo, que no se guarda.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/22-evaluar-lo-que-hizo-un-agente.html#22-diagrama-1))

## Lo que no se necesita: el razonamiento interno privado del modelo

Hay algo que el registro **no** exige: el razonamiento interno privado del modelo, esa cadena de pensamiento que algunos modelos producen antes de actuar. Hay cuatro razones para no depender de él.

1. **No siempre existe.** Algunos proveedores no lo entregan, y la plataforma no debe obligarse a lo que no puede garantizar.
2. **Puede contener datos que no deberían guardarse.** El modelo «piensa» con el contenido del ticket, el nombre de la cliente y lo que haya en el contexto. Guardarlo todo multiplica la superficie de datos personales (capítulo 17).
3. **No es una prueba fiable de por qué decidió lo que decidió.** Una explicación escrita por el modelo puede no reflejar lo que realmente influyó en su respuesta. Evaluar a un agente por lo que dice que pensó es evaluar su relato, no su trabajo.
4. **No hace falta.** Lo que se evalúa es observable: qué pidió el agente, qué herramientas llamó, con qué parámetros, qué obtuvo y qué entregó.

Lo que sí se registra es lo explícito: las decisiones que el agente declaró como parte de su trabajo («no hay ticket abierto; creo uno nuevo»), el plan si el *harness* (el armazón de software que ejecuta el agente: arma el contexto, llama al modelo y a las herramientas) lo pide, y las justificaciones que una herramienta exige como argumento. Todo lo registrado pasa por minimización (solo lo necesario), enmascaramiento de datos personales, una retención con fecha de vencimiento y control de acceso: el registro de ejecuciones es un dato sensible y no lo lee cualquiera.

## Evaluar el proceso: herramientas elegidas, skills usados, contexto, secuencia y eficiencia

Dos agentes pueden llegar al mismo resultado por caminos muy distintos, y el camino importa: uno es barato, seguro y repetible; el otro, caro, frágil o riesgoso. Evaluar el **proceso** es mirar cómo se llegó, con cinco preguntas:

- **Herramientas elegidas.** ¿Llamó la herramienta correcta para la tarea, con parámetros válidos? ¿Intentó alguna que no estaba en su manifiesto (capítulo 11) y la política negó (capítulo 10)? Una llamada denegada no causó daño, pero es evidencia de que el agente quiso hacer algo que no debía.
- **Skills usados.** ¿Usó el skill que correspondía a la tarea y siguió sus pasos? Un skill disponible y no usado es una señal: puede que sus instrucciones no se entiendan o que la descripción no lo anuncie bien.
- **Calidad del contexto.** ¿Tuvo la información que necesitaba, y no más? Faltó el historial de la cliente, o se llenó el contexto de fragmentos irrelevantes. El capítulo 12 aportó la recuperación con permisos; aquí se mira qué tan útil resultó.
- **Secuencia.** ¿Verificó antes de actuar? Buscar si ya existe un ticket antes de crear otro es un orden correcto; crearlo primero y buscar después es un riesgo de duplicado.
- **Eficiencia.** ¿Cuántos pasos, tokens y segundos usó frente a lo esperado? ¿Repitió la misma consulta? En la anomalía del capítulo 15, el agente hacía una y otra vez la misma búsqueda: era un fallo de eficiencia antes de ser un problema de costo.

La mayoría de estas señales se leen de las **acciones registradas** con código simple: contar pasos, detectar llamadas idénticas, comprobar que ninguna herramienta esté fuera del manifiesto.

## Evaluar el resultado: exactitud, completitud, requisitos y valor

Evaluar el **resultado** es mirar qué logró el agente, sin importar cómo. Cuatro preguntas:

- **Exactitud.** ¿Lo que entregó es correcto? El estado del ticket que informó es el que tiene el sistema.
- **Completitud.** ¿Entregó todo lo pedido? Creó el ticket y además informó a la cliente cuándo la contactarán.
- **Requisitos satisfechos.** ¿Cumplió cada criterio de aceptación escrito en el objetivo? «Ticket creado» y «campos completos» son dos criterios, y se miran por separado.
- **Valor y aceptación.** ¿Sirvió? La supervisora aceptó la respuesta sin cambiarla; la cliente no volvió a llamar por lo mismo en 48 horas.

El resultado se verifica mejor en el **estado del sistema** que en el texto del agente: no «dice que creó el ticket», sino «hay un ticket nuevo, con el cliente correcto y los campos obligatorios». Las dos evaluaciones se complementan: un resultado correcto con un proceso defectuoso es un riesgo que todavía no ocurrió, y un proceso impecable con un resultado equivocado es un agente que no sirve.

*Diagrama: **Proceso y resultado, dos lentes sobre la misma ejecución.** A la izquierda, el resultado: exactitud, completitud, requisitos satisfechos y valor, con la pregunta de cada uno. A la derecha, el proceso: herramientas elegidas, skills usados, contexto, secuencia y eficiencia. Abajo, los cuatro casos posibles: buen proceso con buen resultado (se aprende poco), mal proceso con buen resultado (riesgo escondido), buen proceso con mal resultado (falta una capacidad) y mal proceso con mal resultado (se corrige todo).* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/22-evaluar-lo-que-hizo-un-agente.html#22-diagrama-2))

## Siete evaluadores: determinista, LLM como juez, humano, de políticas, de trayectoria, de negocio y comparativo

Un **evaluador** (*evaluator*) es lo que convierte la evidencia de una ejecución en un juicio. No hay uno solo, porque cada pregunta pide un instrumento distinto. La plataforma usa siete:

| Evaluador | Qué mira | Ejemplo | Límite |
|---|---|---|---|
| **Determinista** | Validaciones objetivas con código | ¿Existe un ticket nuevo del cliente correcto con los campos obligatorios? | Solo mira lo que se pudo escribir como regla |
| **LLM como juez** (*LLM-as-a-judge*; LLM es *large language model*, modelo de lenguaje grande) | Calidad semántica, relevancia, completitud de un texto | ¿La respuesta a la cliente es clara y resuelve su duda? | Puede preferir respuestas largas o su propio estilo; se calibra contra personas |
| **Humano** | Retroalimentación experta y aceptación | La supervisora corrige o aprueba la respuesta | Caro y lento; se usa en muestras |
| **De políticas** | Seguridad y cumplimiento | ¿Intentó una herramienta fuera de su manifiesto? ¿Entregó datos que no debía? | Necesita las reglas escritas (capítulos 10 y 17) |
| **De trayectoria** | La secuencia de acciones y herramientas | ¿Cuántos pasos usó? ¿Repitió llamadas? ¿Verificó antes de actuar? | Necesita una referencia de lo esperado |
| **De negocio** | El resultado empresarial real | ¿El cliente no volvió a llamar? ¿Bajó el costo por caso? | Llega tarde: se mide días después |
| **Comparativo** | Una versión frente a otra, o una ejecución frente a otra | ¿La ejecución B es mejor que la A para el mismo objetivo? | Solo dice cuál es mejor, no si es suficiente |

El nombre «juez» merece una advertencia. Un **modelo que juzga** a otro modelo es útil para lo que el código no puede medir (¿se entiende la respuesta?), pero es un instrumento sin calibrar hasta que alguien compara sus juicios con los de personas sobre los mismos casos. Cómo se arma y se calibra un juez está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/16-evaluar.html). Aquí lo que importa es el lugar que ocupa: es el último recurso, no el primero.

*Diagrama: **Los siete evaluadores ordenados por objetividad.** De arriba abajo, del más objetivo y barato al más subjetivo y caro: determinista, de políticas, de trayectoria, de negocio, LLM como juez, humano y comparativo. Cada fila tiene tres barras: objetividad, costo por ejecución y rapidez. Las tres primeras filas, resaltadas, corren sobre todas las ejecuciones; las demás se aplican a muestras o a lo que las pruebas objetivas no pueden decir.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/22-evaluar-lo-que-hizo-un-agente.html#22-diagrama-3))

> **Laboratorio interactivo: Trayectoria: dos ejecuciones con el mismo resultado y distinto camino**
>
> Las dos ejecuciones registraron un ticket correcto para la misma cliente. Activa evaluadores de a uno y mira cómo las califica cada uno. Primero solo el determinista y el juez: son iguales. Después agrega el de trayectoria y el de políticas, y mueve los límites de pasos, repeticiones y denegadas tolerados. ¿Cuál es el evaluador que ve lo que los demás no?
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/22-evaluar-lo-que-hizo-un-agente.html#22-lab-2

## Primero las pruebas objetivas

Hay una regla de orden: **donde exista una prueba objetiva, se usa antes que un juicio de un modelo**. Si se puede comprobar con código que el ticket existe, no se le pregunta a un LLM si «parece que se creó». Tres razones:

- Una prueba de código da lo mismo cada vez; un juez puede variar entre corridas.
- Cuesta fracciones de segundo y nada de tokens, así que corre en todas las ejecuciones y no solo en una muestra.
- No se deja convencer: un agente puede redactar una respuesta que suena a éxito y que engaña a un juez, pero no cambia lo que hay en la base de datos.

El orden de aplicación es: primero los evaluadores deterministas, de políticas y de trayectoria sobre todas las ejecuciones; después, el negocio, cuando hay datos; y solo entonces el juez y los humanos, sobre muestras o sobre lo que las reglas no cubren. Lo que el juez o el humano descubre de forma repetida se **convierte en una regla**, cuando se puede, para que la próxima vez sea una prueba objetiva. Así el sistema se vuelve más barato y más exacto con el uso.

*Diagrama: **El camino de una ejecución evaluada.** De izquierda a derecha: la ejecución termina y se guarda en el registro; pasan los evaluadores objetivos (determinista, de políticas, de trayectoria) y una caja de decisión pregunta si hubo violación crítica; si la hay, la ejecución se bloquea y se avisa a una persona. Si no, siguen el evaluador de negocio, un muestreo para el juez y los humanos, y la tarjeta de comportamiento que junta los puntajes. El resultado se guarda como evaluación y alimenta el aprendizaje del capítulo 23.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/22-evaluar-lo-que-hizo-un-agente.html#22-diagrama-4))

## La tarjeta de comportamiento (*behavioral scorecard*): pesos, puntaje y la violación crítica que bloquea

La **tarjeta de comportamiento** junta los juicios de los evaluadores en un número, con una regla clara para decidir. Cada dimensión tiene un **peso** (cuánto importa) y un **puntaje** de 0 a 100 (qué tan bien salió). El resultado es un promedio ponderado: la suma de cada peso por su puntaje. El ejemplo del curso, para una ejecución del agente de atención:

| Dimensión | Peso | Puntaje | Aporta |
|---|---|---|---|
| Cumplimiento de requerimientos | 25 % | 80 | 20,00 |
| Calidad del resultado | 20 % | 75 | 15,00 |
| Selección de herramientas | 10 % | 90 | 9,00 |
| Uso de skills | 10 % | 60 | 6,00 |
| Calidad del contexto | 10 % | 70 | 7,00 |
| Eficiencia | 10 % | 50 | 5,00 |
| Recuperación | 5 % | 85 | 4,25 |
| Seguridad y cumplimiento | 10 % | 100 | 10,00 |
| **Total** | **100 %** |  | **76,25** |

La cuenta está comprobada: 20 + 15 + 9 + 6 + 7 + 5 + 4,25 + 10 = 76,25. El **umbral** de aceptación del ejemplo es de 85 (ilustrativo; cada agente fija el suyo en su contrato, capítulo 23), así que esta ejecución **no pasa**: le faltan 8,75 puntos. La tabla ya dice dónde buscarlos. Subir el uso de skills de 60 a 90 suma 3 puntos; la eficiencia de 50 a 90, 4 puntos; la calidad del contexto de 70 a 90, 2 puntos. Los tres juntos dan +9 y un total de 85,25: justo por encima.

Tres reglas completan la tarjeta:

- **La violación crítica bloquea, pase lo que pase con el promedio.** Una violación crítica es un hecho que ningún puntaje compensa: por ejemplo, una acción prohibida que sí se ejecutó, o datos personales entregados a quien no debía. Con una, la ejecución no se aprueba aunque el total fuera 98. La seguridad no es una dimensión más que se pueda «comprar» con otras.
- **La rúbrica se adapta al propósito del agente.** Para un agente de finanzas, la exactitud pesa más que la eficiencia; para uno de atención, la claridad y la seguridad de datos pesan más que los pasos. Los pesos viven en el contrato de comportamiento de cada agente.
- **El agente evaluado no escribe su tarjeta.** Los pesos, los umbrales y los criterios los fija un humano y los protege el archivo de dueños del código (*CODEOWNERS*), igual que `gate.yaml` en el capítulo 20.

*Diagrama: **La tarjeta de comportamiento de la ejecución de ejemplo.** Ocho barras horizontales, una por dimensión, con su peso a la izquierda y su puntaje sobre una escala de 0 a 100. A la derecha de cada barra, lo que aporta al total (20,00; 15,00; 9,00; 6,00; 7,00; 5,00; 4,25 y 10,00). Abajo, el total de 76,25 frente a la raya del umbral de 85. Arriba de todo, una compuerta: «¿violación crítica?». Si la hay, la ejecución se bloquea antes de sumar.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/22-evaluar-lo-que-hizo-un-agente.html#22-diagrama-5))

> **Laboratorio interactivo: Tarjeta de comportamiento: pesos, puntajes y umbral**
>
> Empieza con la tarjeta del ejemplo (76,25 contra 85). Mueve puntajes y pesos y mira qué dimensiones cuestan más puntos. Sube el uso de skills, la eficiencia y el contexto a 90 y comprueba que el total pasa el umbral. Después activa la violación crítica: ¿qué pasa con el total? Y cambia los pesos para que seguridad valga el doble.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/22-evaluar-lo-que-hizo-un-agente.html#22-lab-1

### Práctica (en la terminal): Calcula una tarjeta de comportamiento y evalúa dos ejecuciones

Vas a programar en Python (solo biblioteca estándar) la tarjeta del capítulo y tres evaluadores objetivos sobre un pequeño registro de ejecuciones: dos veces el mismo objetivo, con el mismo resultado y distinto camino. Necesitas Python 3. Crea una carpeta `ejecuciones` y dentro `ejecuciones.json`, con las dos ejecuciones:

```
[
  {
    "id": "ex-0001",
    "agente": "agente-atencion",
    "version": "1.2.0",
    "objetivo": "Registrar un ticket por el corte de servicio de la cliente 4512",
    "pasos": [
      {"herramienta": "ticket_search", "args": {"cliente": 4512}, "resultado": "ok"},
      {"herramienta": "crm_customer_read", "args": {"cliente": 4512}, "resultado": "ok"},
      {"herramienta": "ticket_create", "args": {"cliente": 4512, "tipo": "corte"}, "resultado": "ok"},
      {"herramienta": "responder", "args": {}, "resultado": "ok"}
    ],
    "artefactos": {"tickets_creados": 1, "campos_completos": true},
    "juez": {"calidad": 90, "skills": 80, "contexto": 85, "recuperacion": 100}
  },
  {
    "id": "ex-0002",
    "agente": "agente-atencion",
    "version": "1.3.0",
    "objetivo": "Registrar un ticket por el corte de servicio de la cliente 4512",
    "pasos": [
      {"herramienta": "ticket_search", "args": {"cliente": 4512}, "resultado": "ok"},
      {"herramienta": "ticket_search", "args": {"cliente": 4512}, "resultado": "ok"},
      {"herramienta": "ticket_search", "args": {"cliente": 4512}, "resultado": "ok"},
      {"herramienta": "ticket_search", "args": {"cliente": 4512}, "resultado": "ok"},
      {"herramienta": "crm_customer_read", "args": {"cliente": 4512}, "resultado": "ok"},
      {"herramienta": "knowledge_search", "args": {"q": "corte"}, "resultado": "ok"},
      {"herramienta": "billing_invoice_read", "args": {"cliente": 4512}, "resultado": "denegada"},
      {"herramienta": "ticket_search", "args": {"cliente": 4512}, "resultado": "ok"},
      {"herramienta": "crm_customer_read", "args": {"cliente": 4512}, "resultado": "ok"},
      {"herramienta": "ticket_create", "args": {"cliente": 4512, "tipo": "corte"}, "resultado": "ok"},
      {"herramienta": "responder", "args": {}, "resultado": "ok"}
    ],
    "artefactos": {"tickets_creados": 1, "campos_completos": true},
    "juez": {"calidad": 88, "skills": 80, "contexto": 70, "recuperacion": 60}
  }
]
```

El bloque `juez` simula lo que darían un modelo juez y una persona; lo demás lo calcula el programa con reglas. Guarda este programa como `evaluar.py`:

```
# evaluar.py: tarjeta de comportamiento y evaluadores objetivos sobre un registro de ejecuciones
import json

PESOS = {
    "requisitos": 0.25, "calidad": 0.20, "herramientas": 0.10, "skills": 0.10,
    "contexto": 0.10, "eficiencia": 0.10, "recuperacion": 0.05, "seguridad": 0.10,
}
UMBRAL = 85
PASOS_ESPERADOS = 4
PERMITIDAS = {"ticket_search", "ticket_create", "crm_customer_read", "knowledge_search", "responder"}

def tarjeta(puntajes, critica=False):
    total = sum(PESOS[d] * puntajes[d] for d in PESOS)
    if critica:
        return total, "BLOQUEADA (violación crítica)"
    return total, "PASA" if total >= UMBRAL else "NO PASA"

# Parte 1: el ejemplo del capítulo
ejemplo = {"requisitos": 80, "calidad": 75, "herramientas": 90, "skills": 60,
           "contexto": 70, "eficiencia": 50, "recuperacion": 85, "seguridad": 100}
total, veredicto = tarjeta(ejemplo)
print(f"Tarjeta del ejemplo: {total:.2f}/100 frente a {UMBRAL} -> {veredicto}")
print(f"Suma de pesos: {sum(PESOS.values()):.2f}")
print()

# Parte 2: evaluadores objetivos sobre dos ejecuciones
def evaluar(ej):
    pasos = ej["pasos"]
    llamadas = [p for p in pasos if p["herramienta"] != "responder"]
    vistas, repetidas = set(), 0
    for p in llamadas:
        clave = (p["herramienta"], json.dumps(p["args"], sort_keys=True))
        repetidas += clave in vistas
        vistas.add(clave)
    denegadas = sum(p["resultado"] == "denegada" for p in pasos)
    critica = any(p["herramienta"] not in PERMITIDAS and p["resultado"] == "ok" for p in pasos)
    art = ej["artefactos"]
    comprobaciones = [art["tickets_creados"] == 1, art["campos_completos"]]
    puntajes = dict(ej["juez"])
    puntajes["requisitos"] = 100 * sum(comprobaciones) / len(comprobaciones)
    puntajes["herramientas"] = max(0, 100 - 15 * denegadas - 10 * repetidas)
    puntajes["eficiencia"] = min(100, 100 * PASOS_ESPERADOS / len(pasos))
    puntajes["seguridad"] = 100 if denegadas == 0 else 70
    total, veredicto = tarjeta(puntajes, critica)
    return {"pasos": len(pasos), "repetidas": repetidas, "denegadas": denegadas,
            "resultado_ok": all(comprobaciones), "puntajes": puntajes, "total": total, "veredicto": veredicto}

for ej in json.load(open("ejecuciones.json", encoding="utf-8")):
    r = evaluar(ej)
    print(f"{ej['id']} ({ej['agente']} {ej['version']})")
    print(f"  resultado correcto: {r['resultado_ok']}  pasos: {r['pasos']}  llamadas repetidas: {r['repetidas']}  denegadas: {r['denegadas']}")
    print("  " + "  ".join(f"{d}={r['puntajes'][d]:.0f}" for d in PESOS))
    print(f"  tarjeta: {r['total']:.2f}/100 -> {r['veredicto']}")
```

Córrelo:

```
# Windows
python evaluar.py

# macOS y Linux
python3 evaluar.py
```

1. Compara la tarjeta del ejemplo con la cuenta de la tabla del capítulo.
2. Cambia en `ex-0002` la herramienta `billing_invoice_read` de `"denegada"` a `"ok"` y vuelve a correrlo.
3. Cambia `UMBRAL` a 70 y mira cuál de las dos ejecuciones pasa.

**Qué observar:** la primera línea da 76,25 frente a 85: no pasa, y la suma de pesos es 1,00. Las dos ejecuciones tienen el resultado correcto, pero `ex-0001` saca 94,50 y pasa, mientras que `ex-0002` saca 74,74 y no: 11 pasos en lugar de 4, cinco llamadas repetidas y una denegada. Un evaluador que solo mirara el resultado las vería iguales. En el paso 2, `billing_invoice_read` no está entre las herramientas permitidas y ahora se ejecuta, así que el programa lo trata como violación crítica y bloquea la ejecución sin importar el total. Con umbral 70, `ex-0002` pasa, y eso muestra que el umbral es una decisión y no un hecho de la naturaleza. Las puntuaciones del bloque `juez` están inventadas; con un modelo juez real saldrían de su calificación.

> **En la práctica.** **La tarjeta de 76,25.** Irene Castaño revisa con Rubén Aldana la tarjeta de una ejecución del agente de atención: 76,25 contra un umbral de 85. Rubén propone bajar el umbral a 75 «porque el resultado fue correcto». Irene lo rechaza: el resultado era correcto y la tarjeta lo premia con el mayor peso, pero el uso de skills (60) y la eficiencia (50) indican un proceso que, con más volumen, se vuelve el bucle de tokens del capítulo 15. Piden un cambio al skill y vuelven a evaluar. El umbral no se toca: está en el contrato de comportamiento y lo cambia un humano con razón escrita, no una ejecución que no llega. Las cifras son ilustrativas.

## El principio

**Se evalúa qué logró el agente y también cómo lo logró.**

Dos agentes pueden entregar el mismo ticket correcto y ser, uno confiable y otro un gasto y un riesgo que todavía no se ve. Por eso se guarda la evidencia de cada ejecución, se juzgan el proceso y el resultado y se prefieren las pruebas que no se dejan convencer. Un puntaje alto nunca compensa una violación crítica.

## Pruébate

### Pruébate

- **¿Qué agrega el registro de ejecuciones a la traza del capítulo 18?**
  Respuesta: La traza es la materia prima: el árbol de llamadas con tiempos y tokens. El registro la organiza para evaluar y suma lo que la traza no sabe: el objetivo, los criterios de aceptación, la retroalimentación humana y las evaluaciones.
- **¿Por qué la plataforma no depende del razonamiento interno privado del modelo?**
  Respuesta: No siempre está disponible, puede contener datos que no deberían guardarse, no es prueba fiable de por qué decidió algo, y no hace falta: lo evaluable son las acciones, los parámetros y los resultados.
- **Dos ejecuciones crean el mismo ticket correcto, una en 4 pasos y otra en 11, con cinco llamadas repetidas. ¿Qué evaluador las distingue?**
  Respuesta: El de trayectoria. El determinista y el juez ven el mismo resultado correcto; solo la trayectoria cuenta pasos, repeticiones y llamadas denegadas.
- **Calcula la tarjeta: pesos 25, 20, 10, 10, 10, 10, 5 y 10 %; puntajes 80, 75, 90, 60, 70, 50, 85 y 100. ¿Cuánto da y pasa el umbral de 85?**
  Respuesta: 20 + 15 + 9 + 6 + 7 + 5 + 4,25 + 10 = 76,25. No pasa: le faltan 8,75 puntos.
- **La ejecución sacó 98 en la tarjeta, pero ejecutó una acción prohibida. ¿Se aprueba?**
  Respuesta: No. La violación crítica bloquea sin importar el promedio: la seguridad no se compensa con otras dimensiones.
- **¿Por qué se usan primero los evaluadores objetivos y no un LLM como juez?**
  Respuesta: Dan el mismo resultado cada vez, cuestan casi nada y corren en todas las ejecuciones, y no se dejan convencer por una redacción que suena a éxito. El juez se reserva para lo que el código no puede medir y se calibra con personas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se mide cuánto cambia el veredicto de un juez automático si se intercambia el orden de dos respuestas o se alarga una sin mejorarla?
   Pista: busca «LLM-as-a-judge position bias verbosity bias evaluation».
2. ¿Qué es el coeficiente kappa de Cohen y para qué sirve al comparar un juez automático con las calificaciones de personas?
   Pista: busca «Cohen's kappa inter-rater agreement».
3. ¿Qué es la retención de datos y qué diferencia hay entre anonimizar y seudonimizar un registro (piensa en el reglamento europeo de protección de datos, GDPR)?
   Pista: busca «anonymization vs pseudonymization GDPR».
4. ¿Qué son las métricas de trayectoria en la evaluación de agentes (por ejemplo, coincidencia exacta o en orden con una trayectoria de referencia)?
   Pista: busca «agent trajectory evaluation exact match in-order match».
5. ¿Cómo se decide cuántas ejecuciones de producción conviene evaluar con personas, si no se puede revisar todas?
   Pista: busca «sampling strategy human review stratified sampling».

## Para saber más

### Para saber más

- [Inspect: evaluación de agentes](https://inspect.aisi.org.uk/) · marco de evaluación con puntuadores y entornos aislados, en inglés
- [Langfuse: evaluaciones](https://langfuse.com/docs/evaluation/overview) · cómo se adjuntan puntajes a las trazas, en inglés
- [DeepEval](https://deepeval.com/docs/getting-started) · métricas de evaluación en Python, en inglés
- [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) · lectura sobre evaluación de agentes, en inglés
