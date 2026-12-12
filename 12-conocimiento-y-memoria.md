---
titulo: "Conocimiento y memoria gobernados"
curso: "Plataforma agéntica empresarial"
posicion: "Capítulo 12 de 25"
url: https://aaramirez.github.io/plataforma-agentica-empresarial/12-conocimiento-y-memoria.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Conocimiento y memoria gobernados

*Un asistente que responde con los manuales de la empresa es útil; uno que además resume el cierre contable ante quien no debía verlo es un incidente. Este capítulo arma la puerta de conocimiento para que cada persona reciba solo lo que ya podía abrir, y le pone dueño, plazo y botón de borrar a todo lo que un agente recuerda.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/12-conocimiento-y-memoria.html.

## La ingesta: repositorios, wikis y carpetas compartidas, con clasificación y lista de control de acceso (ACL)

La empresa ficticia guarda lo que sabe en lugares distintos: carpetas compartidas con manuales y políticas, una wiki de procedimientos, repositorios de código con su documentación. Un asistente que responda con ese saber necesita **generación aumentada con recuperación** (*retrieval-augmented generation*, RAG): ante cada pregunta, buscar los fragmentos más útiles y dárselos al modelo para que redacte con ellos. La técnica en sí, desde cómo se trocea un texto hasta cómo se evalúa, se explica en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html). Aquí interesa lo que cambia cuando el RAG sirve a toda una empresa: **no todos pueden ver todo**.

> **Imagínalo así.** Una biblioteca tiene una sala abierta y un archivo con llave. El bibliotecario que atiende el mostrador conoce a cada visitante: si le piden «todo sobre reembolsos», trae lo que esa persona puede consultar y no menciona lo que hay en el archivo. Un RAG sin permisos es un bibliotecario que, sin saberlo, entra al archivo, lee los papeles y se los resume a cualquiera que pregunte.

El primer paso, la **ingesta** (*ingestion*), es el que decide si el sistema podrá respetar los permisos más adelante. Cada documento se lee desde su fuente con una cuenta de servicio de solo lectura, y antes de indexarse recibe tres cosas:

1. Una **clasificación** (*classification*): pública, interna, confidencial o restringida. La define el dueño de datos, no el motor de búsqueda.
2. Una **lista de control de acceso** (*access control list*, ACL): los grupos o personas que pueden abrir el original. Se copia de la fuente, no se inventa: si en la carpeta de finanzas solo entra `grp-finanzas`, el documento entra al índice con ese mismo grupo.
3. Un identificador de versión, para saber cuándo cambió y volver a procesarlo.

Después se trocea en **fragmentos** (*chunks*), y cada fragmento hereda los metadatos del documento. Un fragmento sin su ACL es un fragmento que cualquiera podría recibir, así que la regla es rotunda: lo que no trae clasificación y permisos, no entra.

*Diagrama: **La ingesta: cada fragmento nace con su clasificación y su lista de permisos.** Seis etapas, de izquierda a derecha: fuentes, un conector de solo lectura, la clasificación, la copia de la ACL, el troceado y el indexado de texto y vectores. Abajo, un fragmento del índice con sus metadatos, y una nota: la fuente manda, la plataforma copia los permisos y los actualiza cuando cambian.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/12-conocimiento-y-memoria.html#12-diagrama-1))

La fuente del conocimiento también es un registro (capítulo 8). Una entrada del registro de conocimiento dice dónde está, quién responde por ella y cómo se sincroniza:

```
source:
  id: kb-politicas-finanzas
  type: shared-folder
  owner: olizarazo
  classification: confidencial
  acl_sync: every_15_minutes
  chunking: {max_words: 300, overlap_words: 40}
  index: knowledge-main
  pii_scan: required
```

Es un formato corporativo propuesto, igual que el manifiesto del capítulo 11. Lo importante son dos campos: `owner` (una persona, aquí Óscar Lizarazo como dueño de datos de finanzas, que decide qué entra y qué sale) y `acl_sync` (cada cuánto se vuelve a leer quién puede ver qué). El campo `pii_scan` exige revisar los documentos en busca de datos personales (*personally identifiable information*, PII) antes de indexarlos; el capítulo 17 explica cómo. Un documento cuyo permiso cambió en la fuente y que la plataforma sigue sirviendo con el permiso viejo es, de hecho, una filtración con retraso. Y un detalle de arranque: el conocimiento empieza con un solo corpus, por ejemplo la documentación técnica de un proyecto del piloto, no con todas las carpetas de la empresa. Es más fácil probar que los permisos funcionan sobre mil documentos que sobre un millón.

## Búsqueda híbrida y reordenamiento (*reranking*), en un repaso

Hay dos maneras de encontrar un fragmento, y ninguna sola basta. La **búsqueda léxica** (*keyword search*) compara palabras: con un algoritmo de puntuación como **BM25** (*Best Matching 25*) encuentra «IMP-0042» o «100 USD» exactamente, pero no entiende que «devolver plata» y «reembolso» hablan de lo mismo. La **búsqueda vectorial** (*vector search*) convierte cada fragmento en un vector, una lista de números que captura su significado, y encuentra los más cercanos al de la pregunta: entiende el sentido, pero puede perder un código o una cifra exacta. La **búsqueda híbrida** (*hybrid search*) hace las dos y **fusiona** las listas en una.

Después, un **reordenador** (*reranker*) relee los primeros candidatos junto con la pregunta y los ordena de nuevo con más cuidado. Es más lento y más caro que la búsqueda inicial, por eso solo se aplica a unas pocas decenas de fragmentos. Al final, los **K** mejores pasan al modelo.

*Diagrama: **Búsqueda híbrida con el permiso dentro de la consulta.** La pregunta llega con la identidad y los grupos de quien la hace, tomados del token (capítulo 4). Dos búsquedas corren en paralelo, por palabras clave y por significado, y las dos aplican el filtro de permisos como parte de la consulta. Sus listas se fusionan, el reordenador las reevalúa y solo los K mejores fragmentos autorizados llegan al modelo.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/12-conocimiento-y-memoria.html#12-diagrama-2))

Este capítulo no repite cómo se elige el tamaño de un fragmento ni cómo se mide la calidad de una respuesta con RAG; eso es de Aplicaciones con IA. Lo que sí importa es la marca roja de la figura: el filtro de permisos está *dentro* de cada búsqueda, antes de puntuar. La siguiente sección explica por qué.

## Recuperación autorizada: dos personas, la misma pregunta, resultados distintos

La regla del capítulo es corta: **la IA nunca le muestra a alguien un documento que esa persona no podía abrir**. Se cumple con tres decisiones de diseño.

**La identidad viaja con la pregunta.** El agente no busca «como la plataforma», con un permiso universal: busca como Celia o como Óscar. Los grupos salen del token de identidad que la puerta de conocimiento valida (capítulo 4), no de lo que el modelo diga sobre sí mismo.

**El filtro va antes de ordenar.** Hay tres formas de aplicar el permiso, y solo una es buena. *Sin filtro*, el índice devuelve los K mejores sin importar quién pregunta, y el modelo recibe documentos restringidos. *Después*, se toman los K mejores y se descartan los que la persona no puede ver: no hay fuga, pero si dos de tres eran prohibidos, la persona recibe un solo fragmento, aunque existieran otros dos permitidos un poco más abajo en la lista. *Antes*, el permiso es una condición de la búsqueda, y los K mejores son los K mejores **entre los permitidos**.

*Diagrama: **La misma pregunta, dos personas, dos conjuntos de fragmentos.** Celia, de atención, y Óscar, de finanzas, preguntan cómo se reembolsa un cobro duplicado. A cada uno le llegan los fragmentos que su grupo puede abrir; los otros (en trazo punteado) no aparecen, no se cuentan y el modelo no sabe que existen. Las respuestas difieren porque las fuentes difieren: a Celia le toca resolver hasta 100 USD, a Óscar aprobar lo que pase de eso.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/12-conocimiento-y-memoria.html#12-diagrama-3))

**El permiso se verifica al devolver, no solo al indexar.** La copia de la ACL puede estar atrasada: si Óscar cambió de área ayer y el índice se sincroniza cada hora, durante unos minutos todavía lo cree de finanzas. Dos defensas se combinan: sincronizar rápido (`acl_sync` corto, con eventos de cambio si la fuente los emite) y, para lo más sensible, confirmar contra la fuente que la persona sigue teniendo acceso justo antes de entregar el fragmento.

> **Laboratorio interactivo: Recuperación con permisos: elige quién pregunta y mira qué fragmentos se recuperan y cuáles se filtran**
>
> Elige a Celia y pregunta por el cobro duplicado con «sin filtro»: aparecen fragmentos de finanzas. Pasa a «después» y luego a «antes» y compara cuántos fragmentos útiles recibe con K = 2. Cambia a Óscar y marca la casilla de permisos atrasados: mira qué pasa aunque el filtro esté bien puesto. ¿Con qué valor de K deja de importar la diferencia entre filtrar antes y después?
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/12-conocimiento-y-memoria.html#12-lab-1

### Práctica (en la terminal): Un filtro de permisos dentro de la consulta, con SQLite

Vas a construir un índice de texto con SQLite (que ya viene con Python y trae búsqueda de texto completo, *full-text search*, en su módulo FTS5) y a comparar las tres formas de aplicar el permiso. No instalas nada. Crea una carpeta y guarda el programa como `acl_sqlite.py`:

```
"""Busqueda con permisos: el mismo texto, dos personas, tres formas de filtrar (SQLite FTS5, solo biblioteca estandar)."""
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE VIRTUAL TABLE docs USING fts5(titulo, texto);
CREATE TABLE acl (doc INTEGER, grupo TEXT);
""")
DOCUMENTOS = [
    ("Politica de reembolsos (version para atencion)", "Los reembolsos de hasta 100 USD los resuelve el centro de atencion con el motivo registrado.", ["grp-atencion", "grp-finanzas"]),
    ("Politica de reembolsos mayores", "Los reembolsos mayores de 100 USD requieren aprobacion de finanzas y el comprobante del cobro duplicado.", ["grp-finanzas"]),
    ("Cierre contable mensual", "El cierre contable incluye conciliar reembolsos, cobros duplicados y notas de credito antes del dia 5.", ["grp-finanzas"]),
    ("Guia de atencion de reclamos", "Ante un reclamo por cobro duplicado, abre un ticket y explica el plazo del reembolso a la cliente.", ["grp-atencion"]),
    ("Manual de instalacion", "El tecnico verifica la senal y registra la orden de trabajo al terminar la instalacion.", ["grp-tecnicos"]),
    ("Evaluaciones de desempeno", "Las evaluaciones de desempeno y los reembolsos de gastos del personal los ve solo recursos humanos.", ["grp-rrhh"]),
]
for i, (titulo, texto, grupos) in enumerate(DOCUMENTOS, start=1):
    db.execute("INSERT INTO docs(rowid, titulo, texto) VALUES (?,?,?)", (i, titulo, texto))
    db.executemany("INSERT INTO acl VALUES (?,?)", [(i, g) for g in grupos])

PERSONAS = {"Celia (atencion)": ["grp-atencion"], "Oscar (finanzas)": ["grp-finanzas"]}
CONSULTA = "reembolso*"
K = 2  # cuantos fragmentos se le pasan al modelo

def buscar(sql, params):
    return [r[0] for r in db.execute(sql, params)]

for nombre, grupos in PERSONAS.items():
    marcas = ",".join("?" * len(grupos))
    sin_filtro = buscar("SELECT titulo FROM docs WHERE docs MATCH ? ORDER BY rank LIMIT ?", (CONSULTA, K))
    # Despues: primero los K mejores, luego se quitan los que la persona no puede ver.
    despues = buscar(
        f"SELECT titulo FROM (SELECT rowid, titulo FROM docs WHERE docs MATCH ? ORDER BY rank LIMIT ?) "
        f"WHERE rowid IN (SELECT doc FROM acl WHERE grupo IN ({marcas}))", (CONSULTA, K, *grupos))
    # Antes: el permiso es parte de la consulta; los K mejores son los K mejores permitidos.
    antes = buscar(
        f"SELECT titulo FROM docs WHERE docs MATCH ? AND rowid IN (SELECT doc FROM acl WHERE grupo IN ({marcas})) "
        f"ORDER BY rank LIMIT ?", (CONSULTA, *grupos, K))
    print(f"== {nombre}: pregunta sobre '{CONSULTA}' (K = {K})")
    print("  sin filtro :", sin_filtro)
    print("  despues    :", despues)
    print("  antes      :", antes)
```

```
# Windows
python acl_sqlite.py

# macOS y Linux
python3 acl_sqlite.py
```

1. Mira las tres líneas de cada persona: sin filtro, después y antes.
2. Cambia `K = 2` a `K = 1` y a `K = 4`, y vuelve a correrlo.
3. Agrega a la lista un documento nuevo solo para `grp-rrhh` que hable de reembolsos y comprueba que ni Celia ni Óscar lo reciben.

**Qué observar:** sin filtro, Celia recibe la política de reembolsos mayores, que es de finanzas: una fuga. Con el filtro *después*, la fuga desaparece pero solo le queda un fragmento. Con el filtro *antes*, recibe dos fragmentos, ambos permitidos: la política para atención y la guía de reclamos. Óscar ve lo mismo en las tres, porque sus dos primeros ya eran permitidos. El filtro después no es inseguro, pero desperdicia lugares del top K; con un K pequeño y muchos documentos restringidos, la persona podría quedarse sin ningún resultado. El resultado exacto del orden depende de las puntuaciones de FTS5 y puede variar un poco entre versiones de SQLite.

## Candidatos: RAGFlow, OpenSearch, pgvector y Qdrant como ejemplos

La plataforma no necesita un producto que haga todo. Necesita dos piezas, y puede resolverlas con el mismo software o con dos. Una es el **motor de ingesta y RAG**, que lee fuentes, entiende formatos y trocea. La otra es el **almacén de índice**, que guarda texto y vectores y responde búsquedas con filtros. Son ejemplos del mercado, no recomendaciones, y conviene revisar su licencia y sus funciones con el método del capítulo 3.

| Pieza | Qué es | Licencia | Para el permiso |
|---|---|---|---|
| [RAGFlow](https://github.com/infiniflow/ragflow) | Motor de RAG de código abierto con comprensión profunda de documentos (tablas, PDF escaneados) | Apache-2.0 | Revisar cómo maneja permisos por documento antes de depender de él |
| [OpenSearch](https://opensearch.org/) | Motor de búsqueda y analítica, con búsqueda léxica, vectorial e híbrida | Apache-2.0 | Seguridad a nivel de documento y campo (*document-level security*) en su módulo de seguridad |
| [pgvector](https://github.com/pgvector/pgvector) | Extensión de PostgreSQL para guardar y buscar vectores | Licencia de PostgreSQL | Seguridad por fila (*row-level security*) de PostgreSQL, la misma base que ya usa la plataforma |
| [Qdrant](https://qdrant.tech/) | Base de datos vectorial especializada | Apache-2.0 | Filtros sobre los metadatos de cada punto, aplicados dentro de la búsqueda |

Algunas ideas ayudan a elegir. Si la plataforma ya tiene PostgreSQL para sus registros (capítulo 8), **pgvector** evita una base nueva y permite que la ACL y los vectores vivan en la misma transacción; con un índice aproximado, el filtrado puede devolver menos resultados de los pedidos, y su documentación explica cómo ajustarlo. Si ya hay OpenSearch para registros y búsqueda, su modo híbrido junta léxico y vectores en una consulta. **Qdrant** sirve cuando el volumen de vectores crece y se quiere un servicio dedicado. **RAGFlow** resuelve el trabajo duro de leer documentos complejos, y por eso se evalúa como motor de ingesta aunque el índice final sea otro.

Una advertencia que vale para todos: ninguno trae las ACL de la empresa resueltas. Alguien tiene que escribir el conector que lee quién puede abrir cada documento en su fuente y lo traduce al grupo que usa la plataforma. Esa pieza, aburrida, es la que de verdad sostiene la regla del capítulo.

### Práctica (en la terminal): El mismo filtro en una base vectorial (Qdrant en memoria)

Ahora lo mismo con vectores. Qdrant se puede usar como biblioteca de Python en memoria, sin servidor. Los vectores de este ejemplo tienen tres números hechos a mano (reembolsos, instalación, cierre contable), así no hace falta ningún modelo ni clave. Crea un entorno virtual y ejecuta:

```
# Windows
python -m venv .venv
.venv\Scripts\activate
pip install qdrant-client

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
pip install qdrant-client
```

1. Guarda este programa como `acl_qdrant.py`:

```
"""El mismo filtro de permisos en un almacen de vectores (Qdrant en memoria, sin servidor y sin modelos)."""
from qdrant_client import QdrantClient, models

# Vectores de 3 dimensiones hechos a mano: [reembolsos, instalacion, cierre contable]
FRAGMENTOS = [
    (1, [0.9, 0.0, 0.1], "Politica de reembolsos (atencion)", ["grp-atencion", "grp-finanzas"]),
    (2, [0.95, 0.0, 0.25], "Politica de reembolsos mayores", ["grp-finanzas"]),
    (3, [0.3, 0.0, 0.9], "Cierre contable mensual", ["grp-finanzas"]),
    (4, [0.7, 0.1, 0.0], "Guia de atencion de reclamos", ["grp-atencion"]),
    (5, [0.0, 0.9, 0.0], "Manual de instalacion", ["grp-tecnicos"]),
]
cliente = QdrantClient(":memory:")
cliente.create_collection("conocimiento", vectors_config=models.VectorParams(size=3, distance=models.Distance.COSINE))
cliente.upsert("conocimiento", points=[
    models.PointStruct(id=i, vector=v, payload={"titulo": t, "grupos": g}) for i, v, t, g in FRAGMENTOS])

pregunta = [1.0, 0.0, 0.2]  # «reembolsos», con un poco de contabilidad

print("== Sin filtro (lo que recibiria cualquiera)")
for p in cliente.query_points("conocimiento", query=pregunta, limit=2).points:
    print(f"  {p.score:.3f}  {p.payload['titulo']}  grupos={p.payload['grupos']}")

for nombre, grupos in {"Celia (atencion)": ["grp-atencion"], "Oscar (finanzas)": ["grp-finanzas"]}.items():
    filtro = models.Filter(must=[models.FieldCondition(key="grupos", match=models.MatchAny(any=grupos))])
    respuesta = cliente.query_points("conocimiento", query=pregunta, query_filter=filtro, limit=2)
    print(f"== {nombre}")
    for p in respuesta.points:
        print(f"  {p.score:.3f}  {p.payload['titulo']}  grupos={p.payload['grupos']}")
```

2. Córrelo:

```
# Windows
python acl_qdrant.py

# macOS y Linux
python3 acl_qdrant.py
```

3. Cambia el filtro de Celia a `["grp-finanzas"]` y vuelve a correrlo.

**Qué observar:** sin filtro, los dos primeros resultados son la política de reembolsos mayores (0,998), que es de finanzas, y la política para atención (0,996): a cualquiera le llegaría un documento que quizá no puede abrir. Con el filtro de Celia, los dos primeros son la política para atención (0,996) y la guía de reclamos (0,971); la política de reembolsos mayores, que está más cerca de la pregunta que la guía, no aparece, porque el permiso es parte de la consulta y su lugar lo ocupa el siguiente fragmento permitido. Con el de Óscar, aparecen la política de reembolsos mayores (0,998) y la de atención (0,996), igual que sin filtro, porque ya podía abrir los dos. El puntaje es la similitud del coseno entre vectores. Necesitas una versión de `qdrant-client` que tenga `query_points` (las recientes); si falla, actualiza con `pip install -U qdrant-client`.

## Los alcances de la memoria: usuario, sesión, proyecto, equipo, organización y ejecución

El conocimiento es lo que la empresa sabe y alguien escribió. La **memoria** (*memory*) es otra cosa: lo que un agente recuerda de lo que ha pasado. Un agente sin memoria empieza de cero en cada conversación: no sabe que Celia prefiere los resúmenes en tabla ni que el ticket T-310 ya se revisó ayer. Pero un agente que recuerda sin criterio acumula datos que nadie pidió guardar ni sabe cómo borrar.

La memoria se gobierna con **alcances** (*scopes*): para cada recuerdo se decide hasta dónde llega. Son seis, de menos a más personas:

- **ejecución** (*run*): lo que el agente apunta mientras hace una tarea; desaparece al terminar;
- **sesión** (*session*): lo que se recuerda dentro de una conversación;
- **usuario** (*user*): preferencias de una persona, entre sesiones;
- **proyecto** (*project*): datos que comparten los integrantes de un proyecto;
- **equipo** (*team*): datos de un equipo de trabajo;
- **organización** (*organization*): lo que vale para toda la empresa.

*Diagrama: **Seis alcances: a más personas lo ven, más control exige.** Cada fila trae un ejemplo, quién lo ve, cuánto dura (cifras ilustrativas) y quién lo puede borrar. La barra de la izquierda crece con el número de personas que alcanza. Los alcances no son anillos estrictos: un proyecto y un equipo comparten a veces a las mismas personas, pero no a las mismas.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/12-conocimiento-y-memoria.html#12-diagrama-4))

La regla de oro es elegir el alcance más estrecho que sirve. Que Celia prefiera tablas es memoria de usuario: sirve en todas sus conversaciones y a nadie más. Que el módulo de pagos use la versión 3 de una API es memoria de proyecto. «Revisamos el ticket T-310» no necesita pasar de la sesión. Un recuerdo con alcance de más no se nota hasta que alguien ajeno lo ve.

Existen proyectos de código abierto dedicados a este trabajo, como **Mem0** (Apache-2.0) y **Letta** (Apache-2.0), y también se puede usar PostgreSQL con tablas propias. La plataforma empieza por lo más simple: tablas con `scope`, `owner_id`, `created_at` y `expires_at`. Un campo `scope` que filtra, con la misma lógica que las ACL, resuelve lo esencial sin otro servicio.

> **Laboratorio interactivo: Alcances de memoria: guarda un dato en un alcance y mira quién lo ve, cuánto dura y cómo se borra**
>
> Elige un dato y un alcance. La plataforma te dirá si lo guarda, quién lo verá y cuándo caduca. Prueba cada uno de los seis datos en los seis alcances: algunos se bloquean en todos, otros solo en los demasiado amplios. Después quita el consentimiento, propón un dato para la organización sin la revisión y borra un recuerdo para ver qué queda. ¿Qué datos no deberían guardarse en memoria bajo ninguna circunstancia?
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/12-conocimiento-y-memoria.html#12-lab-2

## Dueño, retención, corrección, borrado y consentimiento

Cada alcance necesita cinco respuestas escritas. **Quién es el dueño** del recuerdo y puede decidir sobre él. **Cuánto se conserva** (*retention*) antes de caducar solo. **Cómo se corrige**, porque un recuerdo equivocado («el cliente prefiere llamadas por la tarde») daña cada vez que se usa. **Cómo se borra**, y en cuánto tiempo desaparece de todos los lugares donde se copió. Y **bajo qué consentimiento o política** se guarda: una persona debería saber qué recuerda el agente sobre ella y poder verlo, corregirlo o pedir que lo olvide. Qué exige cada norma de protección de datos depende del país y está fuera de este curso; la regla práctica es que la política interna sea explícita y que alguien con autoridad la haya aprobado.

Una política de memoria cabe en un archivo versionado:

```
memory_policy:
  execution:    {retention: end_of_run,        delete_by: system}
  session:      {retention: 24h,               delete_by: system}
  user:         {retention: 365d_unused,       delete_by: user,          consent: required}
  project:      {retention: project_lifetime,  delete_by: project_owner}
  team:         {retention: until_removed,     delete_by: team_owner}
  organization: {retention: review_quarterly,  delete_by: data_owner,    requires: review}
  never_store:  [credentials, health_data, performance_opinions, payment_card_numbers]
```

Los plazos son ilustrativos; el equipo de gobierno los fija con la empresa. Dos detalles. El **borrado** tiene que llegar a todas las copias: el almacén de memoria, el índice de búsqueda y, a su tiempo, los respaldos. Lo que queda es el hecho en la auditoría («se borró el recuerdo X, por quién y cuándo») sin el contenido. Y `never_store` es una lista de cosas que ningún alcance puede guardar: si un empleado le pega una clave al agente «para recordarla», el filtro de memoria la descarta antes de escribir.

La **baja** de una persona (capítulo 4) arrastra su memoria de usuario: se borra o se anonimiza según la política, mientras que lo que aportó al proyecto o al equipo se queda, porque era de ellos. Por eso conviene que el alcance de cada recuerdo sea correcto desde el primer día: reasignar después es mucho más difícil.

## Lo que no se hace: convertir conversaciones privadas en conocimiento compartido

La tentación es grande. Cada día Celia le explica al agente cómo resolvió casos difíciles; esa experiencia vale oro, y algún sistema podría «aprender» de ellas y publicarlas para todos. No se hace de forma automática, por tres razones. Una conversación tiene datos de clientes que la persona no tenía derecho de repartir. Tiene opiniones y borradores que nunca pensó compartir. Y la persona que habló con el agente lo hizo bajo una expectativa de privacidad que cambiarla en silencio rompe.

*Diagrama: **Las conversaciones privadas no se convierten solas en conocimiento.** Arriba, el camino automático, tachado: extraer de la conversación privada y publicar. Abajo, el permitido: Celia decide proponerlo, el dueño de datos lo revisa, se quitan los datos personales, se clasifica con su ACL y recién entonces se ingesta. Mientras tanto, lo que sí puede quedar es la memoria de usuario, solo para ella.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/12-conocimiento-y-memoria.html#12-diagrama-5))

El camino permitido existe y es corto: una persona decide proponer algo para compartir, otra persona (el dueño de datos) lo revisa y lo limpia, y el resultado entra con su dueño, su clasificación y sus permisos, como cualquier documento. Las conversaciones se pueden **analizar** para mejorar el agente, por ejemplo para encontrar qué preguntas no pudo responder, pero con datos minimizados y con acceso restringido (capítulo 22 trata el registro de ejecuciones). Analizar para mejorar y publicar para todos son dos operaciones distintas.

> **Un caso real.** Un operador FTTH de la región probó un asistente con acceso a todas las carpetas compartidas del área comercial, «para empezar rápido». A la semana, una persona de ventas le preguntó por las condiciones de un contrato y el asistente respondió con los márgenes de una negociación que solo la gerencia debía ver. Nadie había dado ese permiso: el índice se construyó con una cuenta con acceso a todo y no copió las ACL. Se apagó el asistente, se reconstruyó el índice con permisos por documento y se agregó una prueba que, cada noche, pregunta lo mismo como dos personas con grupos distintos y falla si las respuestas citan lo mismo.

> **En la práctica.** **Dos personas, la misma pregunta.** Irene Castaño, de seguridad, prepara la prueba nocturna del capítulo: dos usuarios de ensayo, uno por `grp-atencion` y otro por `grp-finanzas`, hacen las mismas diez preguntas. La prueba falla si el primero recibe, citado, algo etiquetado como confidencial de finanzas. Rubén Aldana, que escribe el conector de ACL, añade un caso con una persona que acaba de cambiar de grupo para comprobar la sincronización de las ACL. Valeria Quintero lo pone como criterio de salida de la fase de conocimiento: sin esa prueba en verde, el conocimiento no se abre a más áreas.

## El principio

**La IA nunca le muestra a alguien un documento que esa persona no podía abrir.**

Para cumplirlo, los permisos nacen con cada fragmento, viajan con la identidad de quien pregunta y se aplican dentro de la búsqueda, no después. La memoria sigue la misma lógica: cada recuerdo tiene alcance, dueño, plazo y borrado.

## Pruébate

### Pruébate

- **¿Qué tres cosas recibe un documento en la ingesta antes de indexarse?**
  Respuesta: Una clasificación, una lista de control de acceso copiada de su fuente y un identificador de versión. Después se trocea y cada fragmento hereda esos metadatos.
- **¿Por qué se combinan la búsqueda léxica y la vectorial?**
  Respuesta: La léxica encuentra códigos y cifras exactas pero no entiende sinónimos; la vectorial entiende el significado pero puede perder un código exacto. La híbrida fusiona ambas listas.
- **¿Qué diferencia hay entre filtrar los permisos antes y después de ordenar?**
  Respuesta: Después: se toman los K mejores y se descartan los prohibidos, así que la persona puede quedar con pocos o ningún resultado. Antes: el permiso es parte de la consulta y los K mejores son los mejores entre los permitidos.
- **Óscar cambió de área ayer y el índice se sincroniza cada hora. ¿Qué riesgo hay y cómo se reduce?**
  Respuesta: Durante la ventana de sincronización, el índice conserva sus permisos viejos y puede mostrarle fragmentos que ya no debería ver. Se reduce con una sincronización corta o por eventos y, para lo sensible, comprobando contra la fuente al devolver.
- **¿Por qué se elige el alcance más estrecho que sirve para un recuerdo?**
  Respuesta: Porque un recuerdo con alcance de más lo ven personas que no debían, y reducirlo después es más difícil que ampliarlo con una revisión.
- **¿Por qué una conversación privada no se publica sola como conocimiento?**
  Respuesta: Contiene datos de clientes y opiniones que la persona no pensó compartir. Se puede analizar con datos mínimos, pero publicar exige que alguien lo proponga, otro lo revise, se quiten los datos personales y entre con clasificación y permisos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo calcula BM25 la puntuación de un fragmento: qué papel tienen la frecuencia de cada palabra, su rareza en el corpus y la longitud del documento?
   Pista: busca «BM25 formula term frequency IDF length normalization».
2. ¿Cómo recorre un índice HNSW (*Hierarchical Navigable Small World*, un grafo de vecinos por capas) los vecinos más cercanos y por qué un filtro aplicado durante el recorrido puede devolver menos resultados de los pedidos?
   Pista: busca «HNSW filtered search recall».
3. ¿Qué es la seguridad por fila (*row-level security*) de PostgreSQL y cómo se escribe una política?
   Pista: busca «PostgreSQL CREATE POLICY row security».
4. ¿Qué es la fusión de rangos recíprocos (*Reciprocal Rank Fusion*) y cómo combina dos listas?
   Pista: busca «reciprocal rank fusion hybrid search».
5. ¿Qué es el «derecho al olvido» y qué dicen distintas normas de protección de datos sobre borrar lo que un sistema recuerda de una persona?
   Pista: busca «right to erasure data protection» en la norma de tu país.

## Para saber más

### Para saber más

- [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html) · el curso que explica el RAG a fondo
- [Qdrant: filtering](https://qdrant.tech/documentation/concepts/filtering/) · filtros sobre los metadatos, en inglés
- [OpenSearch: hybrid search](https://opensearch.org/docs/latest/search-plugins/hybrid-search/) · búsqueda híbrida, en inglés
- [pgvector](https://github.com/pgvector/pgvector) · la extensión de PostgreSQL, en inglés
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) · riesgos de aplicaciones con modelos de lenguaje, en inglés
