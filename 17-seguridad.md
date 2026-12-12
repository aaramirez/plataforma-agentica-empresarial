---
titulo: "Seguridad desde el primer piloto"
curso: "Plataforma agéntica empresarial"
posicion: "Capítulo 17 de 25"
url: https://aaramirez.github.io/plataforma-agentica-empresarial/17-seguridad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Seguridad desde el primer piloto

*La seguridad de una plataforma de IA no se agrega en la fase cinco: los datos ya están saliendo en el primer día. Este capítulo instala los controles que no esperan (clasificación, proveedores aprobados, datos personales, secretos, salida a la red y aislamiento), explica qué puede y qué no puede una baranda, y los ordena con los marcos de referencia que usan los equipos de seguridad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/17-seguridad.html.

## Los controles que no esperan: clasificación, retención, datos personales, secretos y salida a la red

El primer día del piloto, Adrián Cuéllar, desarrollador de backend, le pegó a su agente de código un fragmento de la base de clientes para que le ayudara a escribir una consulta. Eran diez filas reales, con nombre, cédula y teléfono. Nadie hizo nada malo: así se trabaja. Pero esas diez filas viajaron a un proveedor externo y quedaron en los registros de la puerta de modelos. Irene Castaño, de seguridad y gobierno, lo vio al revisar la auditoría del primer hito y escribió una frase en el tablero de la plataforma: **estos controles se instalan con el primer usuario, no cuando haya más**.

Son seis, y ninguno necesita inteligencia artificial para funcionar:

1. **Clasificación de datos** (*data classification*): cuatro niveles que dicen qué puede ir a dónde.
2. **Proveedores y modelos aprobados**: una lista corta, aplicada en el servidor.
3. **Datos personales y secretos**: detectarlos antes de que salgan.
4. **Contrato y retención** (*retention*): lo que el proveedor puede hacer con el dato y cuánto se guarda de lo que se escribe y se responde.
5. **Aislamiento y salida a la red** (*egress*): dónde corre el código del agente y a qué destinos puede conectarse.
6. **Auditoría y apagado**: qué queda registrado, quién se entera y cómo se frena lo que falle.

> **Imagínalo así.** Piensa en la puerta de un edificio de oficinas. No decides la seguridad el día que el edificio está lleno: desde el primer inquilino hay un control de ingreso, una lista de visitas y cámaras. Lo que cambia con la cantidad de gente es el tamaño del control, no su existencia. Con las claves de un modelo pasa lo mismo: la primera clave filtrada cuesta igual que la milésima.

*Diagrama: **Un pedido de punta a punta y el control que cuida cada tramo.** Arriba, de izquierda a derecha, el recorrido de un pedido de Adrián: el dato que pega, el cliente (OpenCode o LibreChat), la puerta de modelos, el modelo del proveedor y la herramienta que ejecuta el agente. Debajo de cada tramo, el control que lo cuida: ① la clasificación decide a dónde puede ir el dato, ② la lista de proveedores se aplica en el servidor, ③ Presidio (un detector de datos personales de código abierto) y la prevención de fugas de datos enmascaran antes de salir, ④ el contrato con el proveedor limita retención y entrenamiento, ⑤ el aislamiento y la lista de destinos contienen el código. La barra inferior, ⑥, cubre todo: auditoría con alertas y apagado.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/17-seguridad.html#17-diagrama-1))

### Clasificación y retención

La **clasificación de datos** es la decisión previa a todas las demás. La empresa ficticia usa cuatro niveles. La tabla es una propuesta de formato, no un estándar; los nombres y las reglas cambian de una organización a otra, y las cifras de retención son ilustrativas.

| Nivel | Ejemplo | ¿Puede ir a un modelo externo? | ¿Puede entrar a la búsqueda de conocimiento? | Retención de prompts y respuestas |
|---|---|---|---|---|
| público | Manual de marca, notas de prensa | Sí | Sí | 90 días |
| interno | Procedimientos, tickets sin datos de clientes | Sí, a los alias aprobados | Sí, con permisos del origen | 90 días |
| confidencial | Contratos, presupuestos, código propietario | Solo a alias marcados como aprobados para ese nivel | Sí, con los permisos del origen (capítulo 12) | 30 días |
| restringido | Datos de clientes, cédulas, tarjetas, salarios | No sin enmascarar | Solo para quien ya puede abrirlo | 7 días, sin texto completo en las trazas |

La política vive en el repositorio de la plataforma, como todo lo demás, y la puerta de modelos la lee:

```
# policies/data-policy.yaml  (formato corporativo propuesto, no un estándar)
niveles:
  restringido:
    modelos_permitidos: []               # ningún alias recibe el dato tal cual
    requiere_enmascarado: true           # Presidio antes de salir
    retencion_dias: 7
    guardar_texto_completo: false        # las trazas guardan tipos y conteos
  confidencial:
    modelos_permitidos: [enterprise-code, enterprise-reasoning]
    retencion_dias: 30
proveedores_aprobados:
  - alias: enterprise-fast
    entrenamiento_con_datos: false       # exigido por contrato
    region: [us, eu]
  - alias: enterprise-code
    entrenamiento_con_datos: false
    region: [us]
  - alias: enterprise-reasoning
    entrenamiento_con_datos: false
    region: [us]
```

Línea por línea: `modelos_permitidos: []` en `restringido` significa que ningún alias recibe el dato tal cual: si llega sin enmascarar, la puerta lo rechaza. Ya enmascarado, el texto se trata como `confidencial` o `interno`, según lo que quede, y sigue las reglas de ese nivel. `requiere_enmascarado` lo pasa por Presidio primero (más abajo); `guardar_texto_completo: false` es la mitad de «lo que no se guarda» del capítulo 18; y `proveedores_aprobados` es la lista que el cliente del empleado nunca puede ampliar (capítulo 7: las reglas viven en el servidor). Que el contrato con cada proveedor diga que no entrena con los datos de la empresa es una condición de aprobación, no una opción.

### Secretos y salida a la red

Los **secretos** (*secrets*) son claves, tokens y contraseñas. Los controles son tres y están repartidos por el curso: ninguna credencial original llega al portátil (capítulo 6), los skills se escanean antes de publicarse (capítulo 9) y las salidas del modelo se revisan por si traen una clave que alguien pegó (más abajo). Aquí solo se suma el cuarto: lo que el agente puede alcanzar.

La **salida a la red** es la lista de destinos a los que un proceso puede conectarse. Un agente de código que ejecuta comandos puede, si lo manipulan, enviar archivos a cualquier servidor de Internet. Con una lista de destinos permitidos, esa conexión simplemente no se abre:

```
# policies/egress.yaml  (formato propuesto)
por_defecto: negar
permitir:
  - destino: llm.empresa.ejemplo        # puerta de modelos
  - destino: mcp.empresa.ejemplo        # puerta MCP de negocio
  - destino: skills.empresa.ejemplo     # registro de skills
  - destino: pypi.empresa.ejemplo       # espejo interno de paquetes
registrar_negados: true                 # cada intento negado va al SIEM (ver abajo)
```

El **SIEM** (*Security Information and Event Management*, gestión de información y eventos de seguridad) es el sistema que reúne los registros de seguridad de toda la empresa; su sección está más abajo. La regla `por_defecto: negar` es la importante. La lista se aplica en el proxy o cortafuegos corporativo y, si la plataforma corre sobre Kubernetes, también con políticas de red como las de Cilium (un ejemplo del mercado, con licencia Apache 2.0). El capítulo 3 recomienda no introducir Kubernetes sin necesidad demostrada; el control de salida no lo exige, basta con el proxy que la empresa ya tiene.

## Aislamiento (*sandbox*): gVisor, Firecracker y Kata como ejemplos

Un agente de código escribe un script y lo ejecuta. Un skill de documentación instala una dependencia. Un agente administrativo corre una validación. En cada caso hay **código que nadie escribió ni revisó línea por línea** ejecutándose en una máquina. El **aislamiento** (*sandbox*, caja de arena) decide cuánto daño puede hacer ese código si algo sale mal.

Un contenedor común aísla procesos, pero **comparte el núcleo** (*kernel*) con el servidor: si el código encuentra un fallo del núcleo, sale de la caja. Hay dos formas de reforzar esa frontera:

- **gVisor** (*gVisor*, proyecto de Google con licencia Apache 2.0) interpone un núcleo escrito en espacio de usuario que atiende las llamadas al sistema de la aplicación; al núcleo real solo llega un conjunto reducido. Su ejecutor se llama `runsc` y se conecta a Docker y Kubernetes como un ejecutor de contenedores más.
- **Microvirtualización** (*microVM*): cada carga corre con **su propio núcleo** sobre un hipervisor (el programa que reparte el hardware entre máquinas virtuales). **Firecracker** (de Amazon, Apache 2.0) es un monitor de máquinas virtuales mínimo hecho para esto y usa KVM (*Kernel-based Virtual Machine*, la virtualización integrada en Linux). **Kata Containers** (Apache 2.0) corre cada contenedor dentro de una máquina virtual ligera y mantiene la interfaz de contenedores.

*Diagrama: **Tres fronteras entre el código del agente y el servidor.** Tres columnas, de menos a más aislamiento. En el contenedor común (naranja), el código del agente y el servidor comparten el núcleo, y la frontera son los permisos. Con gVisor (morado), un núcleo en espacio de usuario atiende las llamadas al sistema y deja pasar pocas al núcleo real. Con microvirtualización (azul), Firecracker o Kata, cada carga tiene un núcleo invitado propio sobre un hipervisor. La flecha de abajo recuerda que más aislamiento cuesta más arranque, más memoria y más cuidado con la compatibilidad.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/17-seguridad.html#17-diagrama-2))

¿Cuál usar? No hay una respuesta universal, y el curso no recomienda una. Una regla práctica: el contenedor común con permisos mínimos sirve para código **escrito por la empresa**; gVisor o una microVM, para código **que genera un modelo o instala terceros**. Lo que conviene resolver desde el primer piloto es otra pregunta: ¿qué hay dentro de la caja? Un sandbox sin secretos, sin credenciales del empleado y con salida restringida contiene más que uno perfecto con las claves dentro.

En el portátil del empleado no hay caja de ese tipo. Ahí se apoyan los permisos del propio cliente (OpenCode pide permiso antes de ejecutar comandos o editar archivos, según su configuración) y, para las tareas de riesgo, se mueve la ejecución a un entorno remoto aislado. Los permisos del cliente son una ayuda al usuario, no una frontera de seguridad: la frontera está en el servidor.

## Datos personales (PII) con Presidio y prevención de fugas (DLP)

Los **datos personales** (*personally identifiable information*, PII, información de identificación personal) son los que identifican a alguien: nombre, cédula, teléfono, correo, dirección, tarjeta. La **prevención de fugas de datos** (*data loss prevention*, DLP) es la familia de controles que detecta esos datos, y otros sensibles, cuando intentan salir.

**Presidio** (*Microsoft Presidio*, licencia MIT) es un ejemplo del mercado en dos piezas: el **analizador** (*analyzer*), que encuentra datos personales en un texto, y el **anonimizador** (*anonymizer*), que los reemplaza. El analizador combina cuatro tipos de **reconocedor** (*recognizer*):

- **Patrones**: expresiones regulares para correos, direcciones IP, direcciones web y formatos de documentos.
- **Dígito de control** (*checksum*): un número de tarjeta debe cumplir el algoritmo de Luhn; uno que no lo cumple se descarta, lo que evita falsos positivos con cualquier cadena de dieciséis cifras.
- **Reconocimiento de entidades** (*named entity recognition*, NER): un modelo de lenguaje pequeño, por defecto de spaCy (una biblioteca de código abierto para procesar lenguaje natural), que marca nombres de personas, lugares y organizaciones.
- **Contexto**: palabras cercanas como «cédula» o «tarjeta» suben el puntaje de un hallazgo dudoso.

Cada hallazgo recibe un **puntaje** (*score*) entre 0 y 1, y un **umbral** decide cuáles se conservan. El anonimizador aplica una **operación** por tipo de dato: reemplazar por una etiqueta, enmascarar (dejar los últimos cuatro dígitos), borrar, resumir con hash o cifrar para poder revertir.

*Diagrama: **Presidio: del texto crudo al texto seguro.** De izquierda a derecha: el texto crudo entra al analizador, donde cuatro reconocedores lo revisan (patrones, dígito de control, modelo de lenguaje y contexto). Salen hallazgos con puntaje; el umbral descarta los de poca confianza. El anonimizador aplica una operación por tipo y entrega el texto seguro a la puerta de modelos. El registro de auditoría guarda tipo, puntaje y posición, nunca el valor original. A la izquierda, en gris, lo que el analizador no encuentra: números escritos en palabras, nombres en minúsculas, tarjetas con un dígito mal.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/17-seguridad.html#17-diagrama-3))

Hay tres lugares donde puede correr, y se combinan:

1. **En la puerta de modelos.** LiteLLM documenta una integración con Presidio para enmascarar el pedido antes de enviarlo al proveedor. Es el punto con mejor relación entre cobertura y costo, porque todo pasa por ahí (capítulo 5).
2. **En la puerta de herramientas**, sobre los resultados que vuelven de un adaptador (capítulo 10).
3. **En el registro**, antes de guardar una traza (capítulo 18).

Una advertencia de realismo para el público hispanohablante: los reconocedores de fábrica de Presidio están pensados sobre todo para inglés y formatos de Estados Unidos. Para español se configura un modelo de lenguaje en español y se agregan **reconocedores propios** para los formatos locales (la cédula, el teléfono con prefijo del país). La práctica de este capítulo lo hace.

Y una segunda advertencia: **un detector no es una garantía**. Escribir «tres uno cero…» en palabras evita un reconocedor de teléfonos; un nombre en minúsculas evita el modelo de lenguaje. Por eso la clasificación va primero: el dato `restringido` que no debía salir no debería haber llegado al pedido. El enmascarado atrapa los errores, no sustituye la regla. Las herramientas corporativas de DLP que la empresa ya tiene (por ejemplo, Microsoft Purview) se reutilizan donde cubran el caso (capítulo 3).

> **Laboratorio interactivo: Filtro de datos personales: escribe un texto y mira qué se detecta, qué se enmascara y qué se escapa**
>
> Elige uno de los tres textos o escribe el tuyo. Cambia el umbral y la operación (etiqueta, asteriscos, hash, borrar) y mira qué llega a la puerta de modelos. Apaga el reconocedor de tarjetas o enciende el de direcciones. Prueba el tercer texto: los datos escritos de otra forma son los que se escapan.
>
> Un modelo reducido de Presidio escrito con expresiones regulares: patrones, dígito de control, contexto y un diccionario de nombres. Verde: se enmascara. Naranja con borde discontinuo: se detectó, pero el puntaje queda bajo el umbral y pasa. Los datos de los textos son inventados.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/17-seguridad.html#17-lab-2

## Barandas (*guardrails*) y sus límites

Una **baranda** (*guardrail*) es una revisión automática que se coloca antes o después del modelo para frenar lo que no debe pasar: un pedido que intenta cambiar las reglas, una respuesta que filtra datos, un tema fuera del alcance del agente. Hay bibliotecas y modelos hechos para eso (NeMo Guardrails, de NVIDIA, con licencia Apache 2.0; Llama Guard, un modelo clasificador de Meta; Guardrails AI, entre otros) y casi todas las puertas de modelos permiten conectarlas.

Se pueden colocar en cuatro lugares, y conviene distinguir su naturaleza:

- **Entrada**: revisa el pedido antes del modelo.
- **Contexto**: revisa lo recuperado de la base de conocimiento y lo que devuelven las herramientas, que es donde llegan las instrucciones ocultas (la inyección de instrucciones, capítulo 10).
- **Salida**: revisa la respuesta antes de entregarla.
- **Acciones**: revisa cada llamada a herramienta. Esta no es una baranda de texto: es la política de la puerta MCP del capítulo 10, que decide con identidad, recurso y operación.

*Diagrama: **Cuatro lugares para una baranda, y cuál se puede confiar.** Cuatro tarjetas, de izquierda a derecha, siguen el recorrido de un pedido: entrada, contexto, salida y acciones. Las tres primeras (con texto gris) son probabilísticas: usan modelos o reglas aproximadas y pueden fallar. La cuarta, en rosa, es determinista: una política que responde sí o no con los mismos datos de entrada. Abajo, los cinco límites de toda baranda de texto.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/17-seguridad.html#17-diagrama-4))

La diferencia entre las tres primeras y la cuarta es la idea central de la sección: **las barandas de texto reducen el riesgo; las políticas deterministas lo impiden**. Una baranda de entrada que detecta el 95 % de los intentos deja pasar uno de cada veinte, y un atacante puede probar hasta acertar. Una política que dice «`ticket_create` solo con el ticket de esta conversación» no se negocia ni se convence. La seguridad de la plataforma descansa en la cuarta; las otras tres son capas de defensa extra, útiles y no sustitutas. Para quien necesite el tratamiento de las barandas dentro de un agente, el curso [Cómo construir un arnés](https://aaramirez.github.io/arneses/temario.html) las trata desde el lado del arnés.

## Escaneo de secretos, vulnerabilidades y cadena de suministro

El capítulo 9 explicó la cadena de publicación de un skill: validar estructura, escanear secretos y dependencias, evaluar, firmar y registrar. Aquí se amplía el alcance, porque el riesgo de suministro (*supply chain*) no está solo en los skills:

- **Repositorios**: **Gitleaks** (MIT) o `detect-secrets` en la integración continua y como gancho de pre-commit.
- **Dependencias e imágenes**: **Trivy** (Apache 2.0, de Aqua Security) escanea paquetes, contenedores y archivos de infraestructura en busca de vulnerabilidades conocidas.
- **Componentes de la plataforma**: LiteLLM, Langfuse, Keycloak y los demás se actualizan como cualquier servicio con vulnerabilidades publicadas, con dueño y fecha de revisión.
- **Servidores MCP de terceros**: cada uno es código que corre con permisos. Entra por el mismo camino que un skill: revisión, evaluación y firma.
- **Modelos y datos**: los alias apuntan a modelos aprobados; un modelo descargado de un repositorio público se trata como un binario externo.

La lista de materiales de software (*software bill of materials*, SBOM) y la firma (Sigstore, Cosign) son del capítulo 9. Lo que se suma aquí es la regla de que **nada se instala sin pasar por un espejo interno** (de ahí el destino `pypi.empresa.ejemplo` de la política de salida).

## Monitoreo de seguridad y SIEM

Un control que bloquea y no avisa deja a seguridad sin saber que alguien lo está probando. El SIEM reúne los registros de toda la empresa y dispara alertas; la plataforma de IA le envía los suyos en JSON con los identificadores de ejecución, usuario, agente, skill y versión del capítulo 18. Si la empresa ya tiene uno, se reutiliza. Si no, Wazuh (código abierto, plataforma de detección de amenazas y respuesta a incidentes) o Falco (proyecto de la CNCF, *Cloud Native Computing Foundation*, que detecta comportamiento sospechoso en tiempo de ejecución a partir de eventos del núcleo) son ejemplos del mercado.

Las señales que valen la pena desde el primer día:

| Señal | Qué puede indicar |
|---|---|
| Muchas negaciones de la política MCP de una misma identidad en pocos minutos | Un agente manipulado o una persona probando límites |
| Uso de una clave virtual desde una red o un horario nuevos | Clave filtrada |
| Detección de PII `restringido` en pedidos de un grupo que no la maneja | Datos que no debían llegar |
| Intentos de salida a destinos fuera de la lista | Código del agente intentando enviar datos |
| Uso de la puerta de administración fuera de una ventana de cambio aprobada | Abuso de la puerta de administración (capítulo 13) |
| Gasto de tokens que se cuadruplica en una hora | Bucle o abuso (capítulo 18) |

Cada alerta tiene un dueño humano y un camino de respuesta. Las respuestas de emergencia (revocar una clave, apagar una puerta) son del capítulo 16 y se ejecutan sin depender de los agentes.

## Marcos de referencia: OWASP para LLM y agentes, MITRE ATLAS

Los equipos de seguridad no inventan sus listas de verificación; usan las que la comunidad publica. Dos son las más útiles aquí.

**OWASP** (*Open Worldwide Application Security Project*) mantiene la lista de los diez riesgos principales para aplicaciones con modelos de lenguaje, edición 2025: inyección de instrucciones, divulgación de información sensible, cadena de suministro, envenenamiento de datos y modelos, manejo inseguro de salidas, agencia excesiva, filtración del prompt de sistema, debilidades de vectores y embeddings, desinformación y consumo ilimitado. Tiene además una lista específica para aplicaciones agénticas (*Top 10 for Agentic Applications*, edición 2026), que se concentra en lo que cambia cuando un modelo toma acciones: objetivos manipulados, herramientas mal usadas, identidades y privilegios heredados, y fallos en cascada entre agentes.

**MITRE ATLAS** (*Adversarial Threat Landscape for Artificial-Intelligence Systems*) es una base de conocimiento de tácticas y técnicas que usan los atacantes contra sistemas con IA, organizada como la conocida matriz ATT&CK de MITRE para seguridad informática. Sirve para planear **pruebas de intrusión** (*red teaming*) y alertas: cada técnica pregunta «¿qué haríamos si pasara esto?».

*Diagrama: **Los diez riesgos de OWASP para LLM (2025) y dónde los trata la plataforma.** Una fila por riesgo. A la izquierda, el código y el nombre; a la derecha, el control de la plataforma y el capítulo del curso donde se explica. La inyección de instrucciones, la agencia excesiva y el consumo ilimitado no se resuelven en un capítulo: dependen de la puerta MCP, los niveles de autonomía y los presupuestos. Abajo, la nota sobre MITRE ATLAS.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/17-seguridad.html#17-diagrama-5))

Dos precauciones al usar estos marcos. Primero, son listas de verificación, no un sello: cumplirlas no equivale a una certificación ni a que el sistema sea seguro, y el capítulo 25 vuelve sobre este punto con NIST AI RMF e ISO/IEC 42001. Segundo, cambian: las ediciones citadas son las vigentes al escribir el curso, y quien las usa debe revisar la versión actual.

> **Laboratorio interactivo: Mapa de amenazas: elige un ataque y mira qué capa lo detiene**
>
> Elige un ataque (inyección en un ticket, fuga de datos, herramienta abusada, clave en un skill, exfiltración, dependencia maliciosa) y activa controles uno a uno. Los tramos se pintan de verde cuando una regla determinista los bloquea, de azul cuando solo un detector los reduce y de naranja cuando siguen abiertos. Prueba «Solo barandas y PII» en cada ataque: ¿en cuántos el ataque sigue siendo posible?
>

>
> Simulación cualitativa: cada ataque tiene cuatro tramos y cada control actúa sobre los que le corresponden. «Bloquea» es una regla determinista; «reduce» es un detector probabilístico que puede fallar; «vigila» deja un registro pero no impide nada.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/17-seguridad.html#17-lab-1

## Práctica: detectar datos personales en un texto con Presidio

### Práctica (en la terminal): Datos personales con Presidio, en español

Vas a detectar y enmascarar datos personales en un texto inventado con Presidio, un modelo de lenguaje pequeño en español y un reconocedor propio para la cédula. Todo corre en tu máquina; el único tráfico de red es la descarga de los paquetes (el modelo de lenguaje pesa unos 12 MB). Primero crea y activa un entorno virtual:

```
# Windows
python -m venv presidio-env
presidio-env\Scripts\activate

# macOS y Linux
python3 -m venv presidio-env
source presidio-env/bin/activate
```

1. Instala Presidio y el modelo de lenguaje en español:

```
pip install presidio-analyzer presidio-anonymizer
python -m spacy download es_core_news_sm
```

2. Guarda este programa como `pii_demo.py`:

```
"""Detectar y enmascarar datos personales en español con Presidio."""
import sys

sys.stdout.reconfigure(encoding="utf-8")

from presidio_analyzer import AnalyzerEngine, Pattern, PatternRecognizer, RecognizerRegistry
from presidio_analyzer.nlp_engine import NlpEngineProvider
from presidio_anonymizer import AnonymizerEngine
from presidio_anonymizer.entities import OperatorConfig

# 1. El motor de lenguaje: un modelo pequeño de spaCy en español (para los nombres)
nlp = NlpEngineProvider(nlp_configuration={
    "nlp_engine_name": "spacy",
    "models": [{"lang_code": "es", "model_name": "es_core_news_sm"}],
}).create_engine()

# 2. Los reconocedores: los de fábrica para español y uno propio (cédula con puntos)
registro = RecognizerRegistry(supported_languages=["es"])
registro.load_predefined_recognizers(languages=["es"], nlp_engine=nlp)
registro.add_recognizer(PatternRecognizer(
    supported_entity="CEDULA_CO",
    supported_language="es",
    patterns=[Pattern("cedula con puntos", r"\b\d{1,3}(?:\.\d{3}){2}\b", 0.6)],
    context=["cédula", "cedula", "cc", "documento"],
))
analizador = AnalyzerEngine(nlp_engine=nlp, registry=registro, supported_languages=["es"])

texto = (
    "Celia Bastidas atendió a Fabián Lugo (cédula 52.341.876). "
    "Escríbele a fabian.lugo@correo.example.com o llama al +57 310 555 0142. "
    "Pagó con la tarjeta 4111 1111 1111 1111 desde la IP 203.0.113.10."
)

ENTIDADES = ["PERSON", "EMAIL_ADDRESS", "PHONE_NUMBER", "CREDIT_CARD", "IP_ADDRESS", "CEDULA_CO"]
resultados = analizador.analyze(text=texto, language="es", entities=ENTIDADES, score_threshold=0.35)
for r in sorted(resultados, key=lambda r: r.start):
    print(f"{r.entity_type:15} {r.score:.2f}  {texto[r.start:r.end]!r}")

anonimizador = AnonymizerEngine()
salida = anonimizador.anonymize(
    text=texto,
    analyzer_results=resultados,
    operators={
        "DEFAULT": OperatorConfig("replace", {"new_value": "<DATO>"}),
        "PERSON": OperatorConfig("replace", {"new_value": "<PERSONA>"}),
        "EMAIL_ADDRESS": OperatorConfig("replace", {"new_value": "<CORREO>"}),
        "CREDIT_CARD": OperatorConfig("mask", {"masking_char": "*", "chars_to_mask": 15, "from_end": False}),
    },
)
print("\n" + salida.text)

# Lo que se escapa: el mismo dato escrito de otra forma
escapes = [
    "su teléfono es tres uno cero, cinco cinco cinco, cero uno cuatro dos",
    "el cliente fabián lugo vive en la calle 10 número 5-20",
    "tarjeta 4111 1111 1111 1112",
]
print("\nLo que se escapa:")
for t in escapes:
    r = analizador.analyze(text=t, language="es", entities=ENTIDADES, score_threshold=0.35)
    print(f"{len(r)} detectados en: {t}")
```

3. Córrelo (la primera vez tarda unos segundos en cargar el modelo):

```
# Windows
python pii_demo.py

# macOS y Linux
python3 pii_demo.py
```

4. Cambia `score_threshold=0.35` por `0.5` y vuelve a correrlo. Después cambia el correo de `correo.example.com` a `correo.ejemplo` y compara.

**Qué observar:** con el umbral 0,35, el programa encuentra siete datos: las dos personas (0,85), la cédula (0,95, gracias a la palabra «cédula» cercana), el correo (1,00), la tarjeta (1,00, porque cumple Luhn), la IP (0,95) y el teléfono, con apenas 0,40. Con el umbral 0,5 el teléfono pasa sin enmascarar: ese es el costo de subir el umbral. El texto de salida reemplaza cada dato por su etiqueta y deja de la tarjeta solo los últimos cuatro dígitos. En la parte de «lo que se escapa» los tres textos dan cero: el teléfono en palabras, el nombre en minúsculas con una dirección y la tarjeta con un dígito mal. Con `correo.ejemplo`, el correo ya no se reconoce y queda sin enmascarar: `.ejemplo` no es un dominio de nivel superior válido y Presidio lo comprueba. Un detector que valida es más preciso, pero también más literal. Los puntajes exactos pueden variar un poco con otra versión de Presidio o del modelo.

> **Un caso real.** Un operador de servicios de la región activó en el primer mes de su piloto de IA un enmascarado de datos personales en la puerta de modelos. En la primera semana, el registro de hallazgos mostró algo que nadie había anticipado: la mayor parte de los datos personales no venía de los empleados que los escribían a propósito, sino de **archivos adjuntos y resultados de herramientas**: una exportación de un CRM pegada «para que el modelo la entienda», o el resultado completo de una consulta de tickets con teléfonos de clientes. El equipo cambió dos cosas: los adaptadores de herramientas pasaron a devolver solo los campos necesarios, y el enmascarado se movió también a la salida de las herramientas. Lo que más pesó, según el equipo de seguridad, fue haber empezado con el primer usuario: la línea base de hallazgos de la primera semana dio la medida de todo lo que vino después.

> **En la práctica.** **El primer día del piloto, revisado.** Irene Castaño no prohibió pegar datos: pidió tres cosas. Que `restringido` no pudiera ir a ningún alias sin pasar por Presidio, que la traza guardara el tipo y la cantidad de datos detectados y no su valor, y que el agente de código corriera sin variables de entorno con claves y con salida solo a los destinos de `egress.yaml`, sin Internet abierto. Rubén Aldana lo configuró en dos días. Adrián volvió a pegar las diez filas: la puerta devolvió `<PERSONA>`, `<DATO>` y `<DATO>`, y su consulta salió igual de bien. La auditoría registró «3 tipos, 30 hallazgos, grupo `grp-ai-piloto`», sin una sola cédula. Dos semanas después, el SIEM disparó la primera alerta real: un intento de conexión del agente de código a un dominio fuera de la lista. Era un paquete de ejemplo con una URL de telemetría; se rechazó y se quedó fuera del espejo.

## El principio

**La seguridad se instala con el primer usuario, no en la fase cinco.**

Los seis controles que no esperan son la clasificación, los proveedores aprobados, los datos personales y secretos, el contrato con su retención, el aislamiento con salida restringida y la auditoría con apagado. Un detector como Presidio o una baranda de texto reduce el riesgo; solo una regla determinista, escrita en el repositorio y aplicada en el servidor, lo impide.

## Pruébate

### Pruébate

- **¿Por qué la clasificación de datos va antes que el enmascarado de datos personales?**
  Respuesta: Porque el enmascarado es un detector que puede fallar, mientras que la clasificación es una regla: un dato `restringido` no debería haber llegado a un modelo externo, y el enmascarado atrapa los errores, no los reemplaza.
- **¿Qué cuatro tipos de reconocedor combina el analizador de Presidio?**
  Respuesta: Patrones (expresiones regulares), dígito de control (como Luhn en las tarjetas), reconocimiento de entidades con un modelo de lenguaje y palabras de contexto que suben el puntaje.
- **En la práctica, el teléfono se detecta con 0,40 y con umbral 0,5 queda sin enmascarar. ¿Qué compromiso hay al elegir el umbral?**
  Respuesta: Un umbral alto reduce falsos positivos (texto inocente enmascarado) pero deja pasar datos reales con puntaje bajo; uno bajo hace lo contrario. Se elige según el costo de cada error para cada nivel de datos.
- **¿Qué diferencia hay entre un contenedor común, gVisor y una microVM?**
  Respuesta: El contenedor comparte el núcleo del servidor; gVisor interpone un núcleo en espacio de usuario que reduce lo que llega al núcleo real; una microVM como Firecracker o Kata da a cada carga su propio núcleo sobre un hipervisor.
- **¿Por qué se dice que una baranda reduce el riesgo y una política lo impide?**
  Respuesta: La baranda de texto es probabilística y se puede esquivar probando; la política de la puerta MCP decide con identidad, recurso y operación y da siempre la misma respuesta a los mismos datos.
- **¿Para qué sirven OWASP y MITRE ATLAS y qué no hacen?**
  Respuesta: Ordenan los riesgos y las técnicas de ataque para planear controles, pruebas y alertas; no certifican que un sistema sea seguro ni sustituyen la evaluación propia.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se calcula el dígito de control de Luhn paso a paso con un número de ejemplo, y qué errores de digitación no alcanza a detectar?
   Pista: busca «Luhn algorithm limitations transposition».
2. ¿Qué es seccomp y cómo reduce las llamadas al sistema que puede hacer un proceso dentro de un contenedor?
   Pista: busca «seccomp profile Linux container».
3. ¿Qué es el cifrado que conserva el formato (*format-preserving encryption*) y en qué se diferencia de un hash al proteger una cédula?
   Pista: busca «format-preserving encryption NIST FF1».
4. ¿Qué es la computación confidencial (*confidential computing*) y qué problema agrega frente a cifrar los datos en disco y en tránsito?
   Pista: busca «confidential computing TEE».
5. ¿Qué es una lista de materiales de IA (AI-BOM) y qué la diferencia de una SBOM de software?
   Pista: busca «AI bill of materials».

## Para saber más

### Para saber más

- [Microsoft Presidio](https://microsoft.github.io/presidio/) · documentación del analizador y el anonimizador, en inglés
- [OWASP Top 10 para aplicaciones con LLM](https://genai.owasp.org/llm-top-10/) · la lista de riesgos, edición 2025, en inglés
- [OWASP Top 10 para aplicaciones agénticas](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) · riesgos propios de los agentes, en inglés
- [MITRE ATLAS](https://atlas.mitre.org/) · base de conocimiento de técnicas de ataque a sistemas con IA, en inglés
- [gVisor](https://gvisor.dev/) · documentación del núcleo en espacio de usuario, en inglés
- [Firecracker](https://firecracker-microvm.github.io/) · el monitor de microVM de Amazon, en inglés
- [Kata Containers](https://katacontainers.io/) · contenedores dentro de máquinas virtuales ligeras, en inglés
- [Falco](https://falco.org/) · detección de amenazas en tiempo de ejecución, en inglés
