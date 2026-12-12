---
titulo: "Modelo operativo, métricas y la lista de aceptación"
curso: "Plataforma agéntica empresarial"
posicion: "Capítulo 25 de 25"
url: https://aaramirez.github.io/plataforma-agentica-empresarial/25-modelo-operativo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Modelo operativo, métricas y la lista de aceptación

*Una plataforma técnicamente completa todavía no está lista: falta saber quién responde por cada pieza, qué se mide, con qué marcos se compara y cuándo se puede decir que terminó. Este capítulo cierra el curso con las personas, las métricas, la lista de aceptación y un recorrido final por la plataforma completa de la empresa ficticia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/25-modelo-operativo.html.

## El equipo central y los responsables federados: dueño de skill, dueño de agente, dueño de datos y referentes de IA

Una plataforma que nadie opera se degrada: las claves vencen, los skills envejecen y los agentes derivan. El **modelo operativo** (*operating model*) responde la pregunta que ningún diagrama de arquitectura contesta: quién hace qué, quién decide y quién responde cuando algo sale mal. El curso propone dos círculos.

El **equipo central** es pequeño y mantiene la plataforma como producto:

- **Dueño de la plataforma** (*Platform Owner*): fija prioridades, decide el paso de fase y responde ante la dirección. En el ejemplo, Valeria Quintero.
- **Ingeniero de plataforma** (*Platform Engineer*): construye y opera la puerta de modelos, el registro y el GitOps (cambios como código en Git que se aplican desde ahí). Rubén Aldana.
- **Seguridad y gobierno** (*Security* y *Governance*): escribe las políticas, aprueba los cambios críticos. Irene Castaño.
- **FinOps** (*Financial Operations*, la gestión del costo en la nube): mide el costo, revisa presupuestos y anomalías. Matías Ochoa.

Alrededor hay **responsables federados**, personas de las áreas que aportan lo que solo ellas saben:

- **Dueño de skill** (*Skill Maintainer*): mantiene un skill, su versión y sus evaluaciones. El skill `architecture-review` lo mantiene quien más revisa arquitectura, no el equipo central.
- **Dueño de agente** (*Agent Owner*): responde por el comportamiento de un agente de negocio: su manifiesto, su tarjeta y sus cambios.
- **Dueño de datos** (*Data Owner*): decide quién puede leer un conjunto de conocimiento y de qué clasificación es.
- **Referentes de IA** (*AI champions*): personas de cada área que ayudan a sus compañeros a usar la plataforma y llevan al equipo central lo que no funciona. Celia Bastidas es la del centro de atención.

Una misma persona puede asumir varios roles, sobre todo al empezar: en una empresa de 800 empleados, Rubén puede ser ingeniero de plataforma y dueño de skills a la vez. Lo que no puede pasar es que un rol quede vacío. Qué casos de uso elegir y cómo se acompaña a las personas en el cambio es el tema de [IA en la empresa](https://aaramirez.github.io/adopcion-de-ia/temario.html); aquí se define solo la estructura que sostiene la plataforma.

> **Imagínalo así.** Piensa en un edificio de oficinas. La administración (el equipo central) mantiene el ascensor, la electricidad y la seguridad de la entrada. Cada piso tiene su responsable (los federados) que decide cómo se usa su espacio, y un delegado que recibe las quejas de sus vecinos (el referente de IA). Cuando se funde una luz de un pasillo, se sabe a quién llamar; cuando alguien deja la puerta abierta, hay quien responde. Un edificio sin responsables claros funciona hasta el primer problema.

*Diagrama: **Equipo central y responsables federados.** En el centro, un círculo con el equipo central (dueña de la plataforma, ingeniero de plataforma, seguridad y gobierno, FinOps). Alrededor, cuatro áreas: atención, técnicos, finanzas y desarrollo. Cada una tiene su dueño de agente, su dueño de datos, su dueño de skill y su referente de IA, unidos al centro por líneas de dos sentidos: estándares y controles hacia las áreas, contribuciones y problemas hacia el centro. Una franja inferior indica que una persona puede tener varios roles pero ningún rol queda vacío.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/25-modelo-operativo.html#25-diagrama-1))

## Cada responsabilidad con un dueño humano: los agentes no sustituyen la rendición de cuentas

Aquí está el principio más importante de este capítulo. Los agentes, incluidos los administrativos de los capítulos 13 a 15, **apoyan** la operación: observan, proponen, ejecutan lo autorizado. No son responsables de nada, porque no pueden serlo: no responden ante una auditoría, no firman un cambio, no pierden su empleo. Por eso **cada responsabilidad tiene un propietario humano**, y los cuatro agentes administrativos tienen cada uno una dueña o un dueño de carne y hueso: `platform-manager` y `capability-manager`, Rubén; `security-manager`, Irene; `finops-manager`, Matías.

La regla se verifica con una pregunta simple para cualquier capacidad de la plataforma: «Si esto falla un sábado a las tres de la mañana, ¿a qué **persona** se llama?». Si la respuesta es «al agente», no hay dueño. Si es «al equipo» sin un nombre, tampoco: un equipo sin responsable concreto suele significar que nadie actúa. Un registro de capacidades con su dueño humano, su métrica, su evaluación y su camino de vuelta es lo que convierte la lista de aceptación en algo comprobable. Esa estructura aparece en el repositorio, en los registros del capítulo 8, y la práctica de la última sección la revisa con código.

> **Laboratorio interactivo: Matriz de responsabilidades: asigna dueños a cada capacidad y mira qué queda sin dueño humano**
>
> Asigna un rol a cada una de diez capacidades de la plataforma. El laboratorio marca en rojo las que quedan sin dueño humano (porque pusiste un agente o a nadie), avisa cuando el rol elegido no es el habitual y cuando un mismo rol acumula demasiadas capacidades.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/25-modelo-operativo.html#25-lab-1

Hay tres casos típicos donde la responsabilidad se pierde:

- **El agente como dueño.** Se anota «finops-manager» como dueño de los presupuestos. El agente los analiza, pero quien responde por ellos es Matías.
- **El dueño que se fue.** La persona que mantenía un skill cambió de área. Sin un proceso de relevo, el skill queda huérfano. La baja y los cambios de rol ya disparan revisión de accesos (capítulo 4); también deben disparar revisión de propiedad.
- **El comité.** «Lo decide el comité de IA» sin un nombre que firme. Un comité puede aconsejar; alguien decide.

## El ciclo de vida: propuesta, desarrollo, evaluación, aprobación, producción, monitoreo y mejora o retiro

Cada capacidad de la plataforma (un skill, una herramienta, un agente, una fuente de conocimiento) pasa por siete etapas, y en cada una queda registro de sus dependencias, sus versiones, su dueño y las personas a las que afecta:

1. **Propuesta:** alguien describe qué necesita y para quién. Se abre una entrada en el registro de casos de uso.
2. **Desarrollo:** se construye en un repositorio, con revisión.
3. **Evaluación:** se pasa por las evaluaciones del capítulo 20 y, si es un agente, por la tarjeta del capítulo 22.
4. **Aprobación:** el dueño y quien corresponda por riesgo la autorizan (capítulo 15).
5. **Producción:** se publica por el flujo GitOps, con versión y camino de vuelta.
6. **Monitoreo:** se mide con las métricas de la siguiente sección.
7. **Mejora o retiro:** si se puede mejorar, vuelve al ciclo de aprendizaje del capítulo 23; si ya no se usa o es un riesgo, se retira.

El retiro es una etapa de pleno derecho, no un olvido. Un skill que nadie usa sigue ocupando espacio y, peor, sigue pudiendo ser instalado. Retirarlo significa avisar a quienes lo usan, marcar su versión como obsoleta, y que el registro refleje que ya no existe.

El ejemplo de `react-development` muestra la etapa 7: con 1.250 ejecuciones, 72 % de éxito y 28 % de intervención humana, la mejora `IMP-0042` produjo la versión 1.1.0, que en piloto llegó a 91 %. Recorrió evaluación y aprobación otra vez, como cualquier cambio.

*Diagrama: **El ciclo de vida de una capacidad.** Siete estaciones dibujadas en una pista cerrada: propuesta, desarrollo, evaluación, aprobación, producción, monitoreo y mejora o retiro. La flecha de «mejora» regresa a desarrollo (con la evaluación en el camino) y la de «retiro» sale de la pista hacia una caja final. Cada estación muestra quién la firma (dueño del skill o del agente, seguridad, plataforma) y qué registro se actualiza. La pieza `react-development` 1.0.0 a 1.1.0 se marca como ejemplo de una vuelta completa.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/25-modelo-operativo.html#25-diagrama-2))

## El mercado federado: las áreas aportan, la plataforma pone estándares y controles

Una plataforma central no puede escribir todos los skills y agentes que cada área necesita: no conoce el detalle del trabajo de los técnicos en la calle ni de la conciliación de finanzas. El modelo del curso es un **mercado federado** (*federated marketplace*): los departamentos aportan conocimiento especializado en forma de skills, herramientas y agentes, y la plataforma central pone los estándares y los controles.

La división es clara:

| Quién | Aporta | Se queda con |
|---|---|---|
| Las áreas (federados) | El conocimiento del oficio: qué procedimiento, qué datos, qué criterio de calidad | La propiedad del skill o del agente y la responsabilidad de mantenerlo |
| La plataforma central | El formato, la firma, las evaluaciones, la publicación, las puertas y las políticas | La obligación de que todo lo publicado pase por los mismos controles |

Un analista de finanzas que escribe un skill para conciliar cuentas lo propone, y ese skill recorre el mismo camino que `architecture-review`: evaluación, aprobación, firma, publicación. Nadie se salta la cadena por ser de un área importante. Esto es lo que permite que la plataforma escale: el centro no es un cuello de botella para el contenido, pero sí es el único punto de control para la seguridad. La empresa ya tiene un mecanismo parecido en el software de código abierto: cualquiera aporta, pero hay mantenedores y reglas de integración.

## Métricas por dimensión: acceso, skills, herramientas, agentes, gobierno, conocimiento, automatización y administración

Lo que no se mide no se puede mejorar ni defender ante la dirección. Las métricas del curso se organizan en ocho dimensiones, que coinciden con las capas de la plataforma, más una novena, transversal, que mira a las personas y al negocio:

| Dimensión | Métricas de ejemplo |
|---|---|
| Acceso | Usuarios activos, costo por empleado y por tarea, disponibilidad |
| Skills | Reutilización, versiones adoptadas, tiempo de incorporación de una persona |
| Herramientas | Éxito de las llamadas, tiempo ahorrado, denegaciones correctas |
| Agentes | Tareas completadas, calidad, intervención humana |
| Gobierno | Regresiones, incidentes, cumplimiento, tiempo de revocación |
| Conocimiento | Relevancia, exactitud, cobertura y aislamiento por ACL (*access control list*, lista de control de acceso) |
| Automatización | Horas recuperadas, duplicaciones, fallos y reversiones |
| Administración | Tiempo medio de recuperación (MTTR, *Mean Time To Recovery*), cambios exitosos, escalamientos, costo operativo |
| Adopción y valor | Adopción, satisfacción y fricciones de las personas; productividad, calidad, tiempo recuperado y retorno |

Esta tabla se corresponde con los dominios del ciclo de mejora continua del capítulo 21: infraestructura y modelos se reparten entre acceso y administración; agentes, skills, herramientas y conocimiento coinciden con su dimensión; seguridad es la dimensión de gobierno; y personas y negocio forman «adopción y valor». Automatización es la dimensión que el capítulo 21 mide dentro de infraestructura y agentes. Lo que cambia es el ángulo: el capítulo 21 decide qué mejorar y éste da las métricas con las que se defiende ante la dirección.

Dos precisiones evitan los errores habituales:

- **Costo total.** No es solo la factura del modelo. El costo total es **modelos + infraestructura + licencias + mantenimiento + personal + almacenamiento y red** (capítulo 18). Con los presupuestos del ejemplo, el tope mensual de modelos del grupo piloto es de 8 × 50 = 400 USD, pero ése es el tope del consumo, no del costo de la plataforma.
- **Valor no es ahorro.** El valor potencial se calcula como horas recuperadas por el costo laboral, pero **no equivale necesariamente a un ahorro efectivo**: si un desarrollador recupera cuatro horas al mes y las dedica a otra tarea, la empresa no gasta menos; gana capacidad. Decir «ahorramos tanto dinero» sin que el presupuesto haya bajado es una afirmación que un director financiero desmonta en una pregunta.

Se mide por empleado, departamento, proyecto, modelo, agente, skill y flujo de trabajo, y se compara siempre con la línea base de la fase 0.

*Diagrama: **Ocho dimensiones de métricas.** Una cuadrícula de ocho tarjetas, una por dimensión, cada una con tres indicadores y un pequeño ícono de a quién le importa: acceso (finanzas, usuarios), skills (dueños de skill), herramientas (integración), agentes (dueños de agente), gobierno (seguridad), conocimiento (dueños de datos), automatización (operaciones) y administración (plataforma). Una cinta superior recuerda las dos reglas: el costo total incluye personal e infraestructura, y las horas recuperadas no son dinero ahorrado. Una franja inferior agrega la novena dimensión, adopción y valor (personas y negocio, capítulo 21).* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/25-modelo-operativo.html#25-diagrama-3))

## Marcos de referencia: NIST AI RMF, ISO/IEC 42001, ISO/IEC 27001, DORA y CNCF, sin confundirlos con certificación

La plataforma no necesita inventar su gobierno desde cero: hay marcos públicos con los que contrastarla. Sirven para ordenar las conversaciones con auditoría, con la dirección y con clientes. Pero cada uno hace una cosa distinta, y confundirlos es un error costoso:

- **NIST AI RMF** (*Artificial Intelligence Risk Management Framework*, marco de gestión de riesgos de IA del Instituto Nacional de Estándares y Tecnología de Estados Unidos): un marco **voluntario**, publicado en su versión 1.0 en enero de 2023, que organiza la gestión de riesgos de IA en cuatro funciones: gobernar (*govern*), mapear (*map*), medir (*measure*) y gestionar (*manage*). Es una guía, no se certifica.
- **ISO/IEC 42001**: norma internacional de 2023 para un **sistema de gestión de IA**: cómo una organización establece políticas, roles y mejora continua para la IA. Las organizaciones pueden **certificarse** con auditorías externas.
- **ISO/IEC 27001**: norma de **gestión de seguridad de la información**, anterior y muy extendida. También es certificable; si la empresa ya la tiene, la plataforma de IA debería encajar en ese sistema, no crear uno paralelo.
- **DORA** (*DevOps Research and Assessment*; no es el reglamento europeo DORA, *Digital Operational Resilience Act*, sobre resiliencia operativa del sector financiero): un programa de investigación sobre qué prácticas hacen que los equipos entreguen software mejor y más estable; sus métricas de entrega sirven para medir el flujo de cambios de la plataforma. No es una norma ni se certifica.
- **CNCF Platform Engineering** (Cloud Native Computing Foundation): materiales sobre cómo diseñar y gestionar plataformas internas como producto, con capacidades, interfaces y madurez.

A ellos se suman los ya vistos en el capítulo 17: la lista de los diez riesgos principales de OWASP (*Open Worldwide Application Security Project*) para aplicaciones con modelos de lenguaje y para sistemas agénticos, y la base de conocimiento de tácticas de ataque MITRE ATLAS (*Adversarial Threat Landscape for AI Systems*); y, en el terreno de la adopción responsable, [IA responsable](https://aaramirez.github.io/ia-responsable/temario.html) trata la regulación y el gobierno ético. El curso también menciona los marcos de nube y de IA responsable de los grandes proveedores como material de apoyo.

**Usar un marco no es cumplirlo ni estar certificado.** Decir «nuestra plataforma está alineada con el NIST AI RMF» es una afirmación sobre el diseño; decir «estamos certificados en ISO/IEC 42001» exige una auditoría externa. Esta propuesta del curso no entrega ninguna de las dos cosas por sí sola: da una estructura que facilita el camino, y las certificaciones, si la empresa las necesita, son proyectos aparte con su alcance y su costo.

*Diagrama: **Qué cubre cada marco.** Cinco columnas: NIST AI RMF (gestión de riesgos de IA: gobernar, mapear, medir, gestionar; voluntario), ISO/IEC 42001 (sistema de gestión de IA; certificable), ISO/IEC 27001 (seguridad de la información; certificable), DORA (rendimiento de la entrega de software; investigación, no certificable) y CNCF (plataformas internas como producto; guía, no certificable). Debajo de cada una, la parte de la plataforma del curso con la que más se relaciona: gobierno y evaluaciones, políticas y roles, controles de seguridad, el flujo de cambios y las métricas, y la estructura de la plataforma. Una franja inferior recuerda: usar un marco no es estar certificado.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/25-modelo-operativo.html#25-diagrama-4))

### Práctica (en el navegador): Lee el núcleo del NIST AI RMF y ubica la plataforma en él

Vas a leer la guía pública del marco en el navegador, sin registrarte ni instalar nada. Abre la [página del AI RMF del NIST](https://www.nist.gov/itl/ai-risk-management-framework).

1. Localiza las cuatro funciones del núcleo: gobernar, mapear, medir y gestionar. Anota con tus palabras qué hace cada una.
2. Para cada función, escribe una pieza de la plataforma del curso que la cumple. Por ejemplo, «gobernar» se relaciona con los roles y dueños de este capítulo.
3. Busca en la página qué dice el marco sobre si es obligatorio o voluntario y sobre si se certifica.
4. Busca el *Playbook* (guía de aplicación) y mira cómo desglosa una de las funciones en acciones concretas.

**Qué observar:** el marco no dice qué herramienta usar: dice qué preguntas debe poder responder una organización sobre sus sistemas de IA. Casi todo lo que construiste en el curso responde alguna: los registros y la tarjeta de comportamiento responden a «medir», y la lista de dueños responde a «gobernar». Fíjate en lo que la página no ofrece: ninguna certificación. Eso es lo que lo distingue de las normas ISO.

## La lista de aceptación integral

Todo lo anterior se resume en una pregunta final: ¿está lista la plataforma? La **lista de aceptación integral** (*acceptance checklist*) responde con trece condiciones, cada una **demostrable**:

1. Identidad individual y SSO (*single sign-on*, inicio de sesión único); permisos por grupos y revocación probada.
2. Modelos autorizados, presupuesto y consumo individual.
3. Skills versionados, firmados, instalables sin GitHub y con reversión.
4. Herramientas con autorización del lado del servidor y OAuth (*Open Authorization*) delegado o credenciales restringidas.
5. Registro de agentes y configuración centralizada.
6. Puerta de administración separada de la de negocio.
7. Agentes administrativos con identidad propia y permisos limitados.
8. GitOps, evaluaciones, aprobación y verificación posterior a los cambios.
9. Sandbox, control de salida a Internet, prevención de fuga de datos, auditoría y *kill switch*.
10. RAG (*retrieval-augmented generation*, recuperación aumentada) con ACL, memoria gobernada y clasificación de datos.
11. Flujos de trabajo idempotentes, con límites y reintentos controlados.
12. Recuperación humana independiente, copias de seguridad y restauración probada.
13. Propietarios humanos, registro de casos de uso, métricas y FinOps.

Cada casilla sin marcar es un **riesgo abierto** con nombre. Sin la 1, no se sabe quién hizo qué ni se puede cortar un acceso. Sin la 4, un agente puede ver datos de otra persona. Sin la 6, un agente de negocio podría llegar a herramientas de administración. Sin la 9, un error o un ataque no tiene freno. Sin la 12, un fallo de la plataforma deja a la empresa sin forma de reconstruirla. Sin la 13, nada de lo anterior tiene responsable.

Aceptar no es un trámite de firma: cada línea se prueba con una evidencia (un registro, un reporte, una grabación de la prueba). La lista tiene dos usos: al final de cada fase, para decidir si se avanza, y como inventario permanente, que se revisa con la cadencia del ciclo de mejora continua (capítulo 21).

> **Laboratorio interactivo: Lista de aceptación: marca lo que ya funciona y mira qué riesgo queda abierto por cada casilla vacía**
>
> Marca las trece condiciones que ya demostraste. Por cada una que falte, el laboratorio muestra el riesgo concreto que queda abierto y si bloquea ampliar el uso de la plataforma. Prueba con el estado de la fase 3 y con el de la fase 7.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/25-modelo-operativo.html#25-lab-2

### Práctica (en la terminal): Revisa un registro de capacidades: dueño, métrica, evaluación y camino de vuelta

Vas a revisar con código si cada capacidad de un registro de ejemplo cumple las cuatro condiciones de la lista de aceptación: dueño humano, métrica, evaluación y camino de vuelta. Usa solo Python estándar (3.9 o más nuevo). No toca la red.

1. Guarda como `capacidades.csv` este registro (a propósito tiene tres fallas):

```
capacidad,dueno_humano,metrica,evaluacion,camino_de_vuelta
puerta de modelos,raldana,disponibilidad y costo por empleado,pruebas de cuota y revocación,volver al alias anterior
registro de skills,raldana,versiones adoptadas,evaluación versionada,rollback a la versión previa
puerta MCP de negocio,icastano,denegaciones correctas,pruebas de políticas,desactivar la herramienta
agente-atencion,cbastidas,intervención humana,tarjeta de comportamiento,volver a 1.2.0
agente-finanzas,olizarazo,,tarjeta de comportamiento,volver a la versión anterior
finops-manager,finops-manager,costo por agente,pruebas de solo lectura,
base de conocimiento,,relevancia y aislamiento,evaluación de recuperación,reindexar desde Git
```

2. Guarda como `aceptacion.py` el verificador:

```
"""Revisa un registro de capacidades: ¿cada una tiene dueño humano, métrica, evaluación y camino de vuelta?

Uso: python aceptacion.py capacidades.csv
"""
import csv
import sys

AGENTES = {"finops-manager", "platform-manager", "capability-manager", "security-manager"}
CAMPOS = ["dueno_humano", "metrica", "evaluacion", "camino_de_vuelta"]

filas = list(csv.DictReader(open(sys.argv[1], encoding="utf-8")))
abiertas = 0
for fila in filas:
    faltas = [c for c in CAMPOS if not fila[c].strip()]
    if fila["dueno_humano"].strip() in AGENTES:
        faltas = [c for c in faltas if c != "dueno_humano"] + ["dueno_humano (es un agente, no una persona)"]
    estado = "lista" if not faltas else "ABIERTA"
    abiertas += bool(faltas)
    print(f"{fila['capacidad']:24} {estado:8}", ", ".join(faltas))
print(f"\n{len(filas) - abiertas} de {len(filas)} capacidades cumplen las cuatro condiciones.")
print("La plataforma NO está lista." if abiertas else "Las cuatro condiciones se cumplen.")
sys.exit(1 if abiertas else 0)
```

3. Córrelo:

```
# Windows
python aceptacion.py capacidades.csv

# macOS y Linux
python3 aceptacion.py capacidades.csv
```

4. Arregla las tres capacidades abiertas editando el CSV (por ejemplo, `mochoa` como dueño de `finops-manager`) y vuelve a correrlo.

**Qué observar:** la primera corrida deja tres capacidades abiertas y cada una por una razón distinta: una sin métrica, otra con un agente como dueño y sin camino de vuelta, y otra sin dueño. Fíjate en que el programa no necesita entender nada de IA: la rendición de cuentas se verifica con una tabla. Cuando las cuatro condiciones se cumplen, el programa termina con código 0, y ese código es lo que un flujo de integración continua puede usar para bloquear un cambio. Después de arreglarlas, la última línea cambia.

## La plataforma de la empresa ficticia, completa: el recorrido final

Para cerrar, volvamos a la empresa ficticia de 800 empleados y recorramos cómo se ve la plataforma cuando todo está en su lugar. No es una instalación probada: es la propuesta del curso puesta a andar sobre un día de la empresa.

**Los planos y las tres puertas.** Debajo de todo está el **plano de recuperación**, independiente y de acceso humano. Encima, el **plano de administración**, con los cuatro agentes administrativos y su puerta separada, y el **plano de control**, que distribuye capacidades y configuración. Luego, el **plano de trabajo**, donde los empleados usan modelos, skills, herramientas y agentes de negocio. Alrededor giran los dos planos de mejora: el de **mejora continua** (infraestructura, servicios y procesos, capítulo 21) y el de **aprendizaje del comportamiento** (agentes, capítulo 23). Las tres puertas son la de modelos (`https://llm.empresa.ejemplo/v1`), la de negocio, MCP (*Model Context Protocol*; `https://mcp.empresa.ejemplo/mcp`) y la de administración (`https://admin-mcp.empresa.ejemplo/mcp`), en otra red y con otras credenciales (capítulo 2).

**Un día, de la mañana a la tarde:**

1. **Entrada.** Adrián Cuéllar abre su terminal y ejecuta `empresa-ai login`. Keycloak, en `https://sso.empresa.ejemplo/realms/empresa`, lo autentica; sus grupos (`grp-ai-piloto`) deciden qué modelos recibe y cuánto puede gastar: 50 USD al mes (capítulos 4 y 5).
2. **Capacidades.** `empresa-ai sync` le trae los skills firmados del registro `https://skills.empresa.ejemplo`, entre ellos `architecture-review` 1.2.0 (capítulos 7 y 9). Trabaja con el agente de código en OpenCode.
3. **Herramientas.** Su agente consulta `repository_read` en la puerta de negocio. OPA (*Open Policy Agent*, el motor que evalúa las políticas) decide por llamada si la identidad de Adrián puede leer ese repositorio; la credencial la pone el broker, nunca el modelo (capítulos 6 y 10).
4. **Atención.** Celia Bastidas usa `agente-atencion` en LibreChat con `enterprise-fast` y un presupuesto de 15 USD. El agente usa `ticket_search` y `crm_customer_read` con sus permisos, no con los de otra persona; la base de conocimiento le responde solo con lo que ella puede ver (capítulo 12).
5. **Incidente.** Una publicación sube la versión 1.3.0 de `agente-atencion` y entra en un bucle de reintentos al buscar tickets: el consumo de tokens se cuadruplica. La alerta de las 10:20 llega a Matías, que le pide el informe a `finops-manager` (capítulo 18); `platform-manager` propone volver a la 1.2.0, Rubén Aldana aprueba y el flujo GitOps la aplica a las 11:05. El agente propuso; las personas aprobaron; el mecanismo determinista ejecutó (capítulos 13 y 15).
6. **Aprendizaje.** La tarjeta de comportamiento de una ejecución del agente da 76,25 sobre 100 contra el umbral de 85. El plano de aprendizaje encuentra la causa, propone un cambio al skill y a la descripción de una herramienta, lo prueba con un conjunto reservado y lo publica por etapas (capítulos 22 y 23).
7. **Mejora.** El registro de mejoras tiene `IMP-0042`: `react-development` 1.0.0 pasó a 1.1.0, con 91 % de éxito en el piloto frente a 72 % (capítulo 21).
8. **Baja.** El contrato de Horacio Benítez termina. Con una sola operación en el proveedor de identidad, pierde acceso a modelos, skills y herramientas, y su clave deja de funcionar (capítulo 4).
9. **Recuperación.** Si la administración agéntica fallara por completo, Rubén tiene el plano de recuperación: acceso de emergencia (*break-glass*), copias probadas y procedimientos que no dependen de ningún agente (capítulo 16).

*Diagrama: **Un día en la plataforma, de la entrada a la recuperación.** Cinco líneas de vida: el empleado, la plataforma, un agente administrativo, la persona dueña y el plano de recuperación. Las flechas numeradas ① a ⑨ siguen los nueve pasos del recorrido, de arriba abajo. A la derecha, tres bloques agrupan las fases: el uso diario (pasos 1 a 4), el incidente y la mejora, donde un agente propone y una persona aprueba (pasos 5 a 7), y la baja y la recuperación (pasos 8 y 9). El paso 5 tiene dos flechas: la alerta y la aprobación.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/25-modelo-operativo.html#25-diagrama-6))

*Diagrama: **La plataforma completa de la empresa ficticia.** Un diagrama de capas. Arriba, los usuarios: Adrián (desarrollo), Celia (atención), Óscar (finanzas) y Germán (técnicos), con sus clientes: terminal con OpenCode, LibreChat y el CLI `empresa-ai`. En el centro, las tres puertas: modelos, negocio y administración, y detrás de ellas los servicios (identidad, bóveda, registro de skills, registro de agentes, conocimiento, observabilidad, GitOps). A la izquierda, los planos de aprendizaje y de mejora continua rodeando el centro con flechas punteadas; a la derecha, el plano de administración con sus cuatro agentes y el plano de control con sus registros. Abajo, el plano de recuperación en otra red, con acceso de emergencia. Una franja lateral marca quién es el dueño humano de cada bloque.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/25-modelo-operativo.html#25-diagrama-5))

**Lo que une todo.** Si el curso tuviera una sola frase, sería la de su principio: los agentes proponen; los mecanismos deterministas validan y ejecutan. La identidad individual hace que cada acción tenga una persona detrás. Las puertas hacen que nada llegue a un modelo o a una herramienta sin pasar por una política. Los registros y las versiones hacen que todo se pueda reconstruir y revertir. Las evaluaciones y los experimentos hacen que mejorar sea una afirmación con evidencia. Y los dueños humanos hacen que alguien responda. Ninguna pieza es suficiente sola; juntas, y con la lista de aceptación completa, la plataforma está lista.

Y queda decir lo que el curso es: una propuesta construida con proyectos del mercado, sin una instalación verificada de punta a punta. Antes de adoptarla hay que validar las licencias, las funciones y las interfaces de administración de cada herramienta, probar las integraciones en una prueba de concepto y ajustar la arquitectura a las normas y a la infraestructura reales de la empresa. Las cifras son ilustrativas. Lo que no depende de la herramienta, y es lo que este curso quiso dejar, es el diseño: planos independientes, identidad por persona, autorización por llamada, cambios como código y evaluados, humanos que aprueban y mecanismos que ejecutan.

> **Un caso real.** Un patrón ilustrativo (no un estudio medido): las plataformas internas que sobreviven comparten un rasgo poco vistoso: tienen dueños con nombre, métricas que alguien mira cada mes y un proceso para retirar lo que ya no sirve. Las que fracasan fallarían más por falta de responsables más que por la tecnología: un catálogo de skills que nadie mantiene, una herramienta con permisos que nadie revisa, un agente que quedó «de todos» y por eso no es de nadie. Por eso este capítulo trata personas antes que herramientas.

> **En la práctica.** **La reunión de cierre.** Valeria presenta a la dirección la lista de aceptación con sus trece líneas. Doce tienen evidencia; la 12, la recuperación humana independiente, tiene la restauración de copias probada, pero la prueba completa de reconstrucción sin agentes está agendada para el mes siguiente. La directora de operaciones pregunta si se puede ampliar `agente-atencion` a todo el centro de atención. Valeria responde que sí, porque el agente solo propone y consulta con permisos de lectura, y que no a ampliar la autonomía de ningún agente administrativo hasta cerrar la 12. Con una frase y una tabla, la decisión queda justificada, y Irene Castaño firma el acta de aceptación parcial.

## El principio

**La plataforma está lista cuando cada capacidad tiene dueño, métrica, evaluación y camino de vuelta.**

La lista de aceptación no se firma por entusiasmo: cada línea se prueba con una evidencia y cada casilla vacía es un riesgo abierto con nombre. Y detrás de cada capacidad hay una persona que responde, porque los agentes apoyan pero no rinden cuentas.

## Pruébate

### Pruébate

- **¿Por qué un agente administrativo no puede ser el dueño de una capacidad?**
  Respuesta: Porque la responsabilidad exige alguien que responda ante una auditoría, firme un cambio y asuma consecuencias. El agente apoya y ejecuta lo autorizado; el dueño es siempre una persona.
- **¿Qué aporta cada lado del mercado federado?**
  Respuesta: Las áreas aportan el conocimiento del oficio y mantienen sus skills y agentes; la plataforma central pone el formato, las evaluaciones, la firma, la publicación y las políticas, que son las mismas para todos.
- **Un proyecto reporta que recuperó 400 horas al mes y que eso «ahorró» una suma de dinero. ¿Qué falta?**
  Respuesta: Mostrar que el gasto bajó: horas recuperadas multiplicadas por el costo laboral son valor potencial, no ahorro efectivo, y además hay que descontar el costo total de la plataforma.
- **¿Cuál es la diferencia entre el NIST AI RMF y la ISO/IEC 42001?**
  Respuesta: El NIST AI RMF es un marco voluntario de gestión de riesgos que no se certifica; la ISO/IEC 42001 es una norma de sistema de gestión de IA que puede certificarse con una auditoría externa.
- **En la lista de aceptación falta la condición «puerta de administración separada de la de negocio». ¿Qué riesgo queda abierto?**
  Respuesta: Que un agente o una credencial de negocio llegue a herramientas de administración (cambiar presupuestos, reiniciar servicios, rotar credenciales).
- **¿Qué etapa del ciclo de vida se suele olvidar y por qué importa?**
  Respuesta: El retiro. Un skill o agente sin uso sigue instalable y puede volverse un riesgo; retirarlo exige avisar, marcar la versión como obsoleta y actualizar el registro.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué cubren las cuatro métricas de entrega clásicas de DORA y cómo cambió el modelo en sus informes recientes?
   Pista: busca «DORA four keys metrics».
2. ¿Qué es una matriz RACI y en qué se diferencia de la asignación de un dueño único?
   Pista: busca «RACI matrix accountable vs responsible».
3. ¿Qué diferencia hay entre una auditoría de certificación y una auditoría interna de un sistema de gestión, y cuánto suele tardar el proceso de certificarse?
   Pista: busca «ISO management system certification audit stages».
4. ¿Qué costos ocultos de una plataforma interna (por ejemplo, el tiempo de las personas que la sostienen) se suelen dejar fuera del costo total de propiedad (*total cost of ownership*, TCO)?
   Pista: busca «platform engineering hidden costs TCO».
5. ¿Qué es el modelo de madurez de una plataforma interna y cómo se usa sin convertirlo en un trámite?
   Pista: busca «CNCF platform engineering maturity model».

## Para saber más

### Para saber más

- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) · el marco y su guía de aplicación, en inglés
- [ISO/IEC 42001](https://www.iso.org/standard/81230.html) · la norma de sistemas de gestión de IA, en inglés
- [ISO/IEC 27001](https://www.iso.org/standard/27001) · la norma de seguridad de la información, en inglés
- [DORA](https://dora.dev/) · investigación sobre entrega de software, en inglés
- [CNCF Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/) · plataformas internas como producto, en inglés
- [OWASP GenAI Security Project](https://genai.owasp.org/) · riesgos de seguridad de aplicaciones con IA generativa, en inglés
