---
titulo: "Skills como código: escribir, firmar y distribuir sin GitHub"
curso: "Plataforma agéntica empresarial"
posicion: "Capítulo 09 de 25"
url: https://aaramirez.github.io/plataforma-agentica-empresarial/09-skills-como-codigo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Skills como código: escribir, firmar y distribuir sin GitHub

*Un skill es la forma más barata de enseñarle a un agente cómo trabaja tu empresa: un archivo de texto con un procedimiento. Justamente por eso hay que tratarlo como código que se instala en el portátil de cada empleado. Este capítulo muestra cómo se escribe un skill de negocio y el camino que lo lleva, validado, evaluado y firmado, hasta quien lo necesita, sin que esa persona toque el repositorio.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/09-skills-como-codigo.html.

## Un skill: instrucciones, procedimiento y referencias en un archivo con ficha

Hasta aquí la plataforma entrega a cada empleado modelos, credenciales y herramientas. Falta lo que hace que un agente trabaje **como trabaja esta empresa**: sus estándares, sus pasos, su forma de entregar un informe. Eso se escribe en un **skill** (*skill*, habilidad), un paquete de instrucciones reutilizable que un agente carga cuando la tarea lo pide.

> **Imagínalo así.** Piensa en la hoja de procedimiento que le dan a un técnico nuevo el primer día: «para revisar una instalación, primero esto, luego esto, y el informe se entrega así». No le enseña a ser técnico; le enseña a hacerlo como se hace aquí. Un skill es esa hoja para un agente: el modelo ya sabe leer código o redactar; el skill le dice qué hace tu empresa cuando alguien pide una revisión de arquitectura.

El formato más extendido es el de los **Agent Skills** (*Agent Skills*), un formato abierto que desarrolló Anthropic originalmente y que hoy usan muchos clientes de agentes; OpenCode es uno de ellos, y por eso lo usa esta plataforma. Un skill es una carpeta con, como mínimo, un archivo `SKILL.md`:

*Diagrama: **Anatomía de un skill.** Arriba a la izquierda, la carpeta: `SKILL.md` es lo único obligatorio; `references/`, `assets/` y `scripts/` son opcionales. Arriba a la derecha, el archivo: una ficha entre líneas `---` (rosa) y el cuerpo con el procedimiento (azul). Abajo, los tres niveles de carga: la ficha se lee siempre, el cuerpo solo cuando el skill se activa y los apoyos solo cuando un paso los cita.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/09-skills-como-codigo.html#09-diagrama-1))

El archivo tiene dos partes. La primera es la **ficha** (*frontmatter*), unas líneas de YAML (*YAML Ain't Markup Language*, un formato de datos legible por personas) entre `---`. Según la especificación, solo dos campos son obligatorios: `name` (hasta 64 caracteres, en minúsculas, números y guiones, igual al nombre de la carpeta) y `description` (hasta 1.024 caracteres, que dice **qué hace** el skill y **cuándo usarlo**). Hay campos opcionales: `license`, `compatibility` y `metadata`, un mapa libre de texto que sirve para guardar datos propios, como la versión o el dueño. La segunda parte es el cuerpo en Markdown: las instrucciones.

Lo importante de la estructura es la **carga progresiva** (*progressive disclosure*). Un agente puede tener decenas de skills disponibles y no puede leerlos todos en cada conversación: sería caro y confundiría al modelo. Por eso al arrancar solo lee la ficha de cada uno, unos cien tokens. Cuando la tarea coincide con una descripción, carga el cuerpo completo; y si el cuerpo cita un archivo de `references/`, lee ese archivo en ese momento. De ahí sale la regla de escritura más importante: **la descripción es lo único que el agente ve antes de decidir**. Una descripción vaga («ayuda con arquitectura») no se activa nunca o se activa mal; una buena dice qué entrega y cuándo se pide.

Otras reglas de la especificación, que la cadena de publicación verifica: mantener el cuerpo por debajo de unas 500 líneas y unos 5.000 tokens, mover el material largo a `references/` y citar los archivos con rutas relativas, a un solo nivel de profundidad.

El skill es **texto**. Puede incluir scripts, pero la mayoría de los skills de negocio son solo procedimiento. Esa simplicidad es lo que los hace baratos de crear y lo que obliga a gobernarlos: un texto que un agente obedece y que se copia a cada portátil es, en la práctica, código.

## Un skill de negocio: revisión de arquitectura con sus herramientas

Un **skill de negocio** (*business skill*) enseña una tarea del trabajo diario de los empleados, a diferencia de los skills operativos de la plataforma, que son del capítulo 14. El ejemplo de la empresa ficticia es `architecture-review`, el que Adrián Cuéllar instala en el primer hito. Este es su `SKILL.md`:

```
---
name: architecture-review
description: Revisa la arquitectura de un cambio o de un servicio y entrega una evaluación con evidencias y limitaciones. Úsalo cuando pidan una revisión de diseño, de arquitectura o de impacto técnico.
license: Proprietary
metadata:
  version: "1.2.0"
  owner: raldana
---
# Revisión de arquitectura

Sigue estos pasos en orden. No saltes ninguno.

1. **Requisitos.** Busca los requisitos del cambio con `ticket_search`. Si no hay ticket, pide el enlace antes de seguir.
2. **Criterios de la empresa.** Consulta `knowledge_search` con los términos «arquitectura» y el nombre del servicio. Lee `references/criterios.md` para la lista de verificación.
3. **Código.** Revisa el repositorio con `repository_read`: estructura, dependencias y puntos de integración. No modifiques nada.
4. **Evaluación.** Escribe el informe con `assets/informe.md` como plantilla y créalo con `document_create`.

## Reglas

- Cada afirmación lleva su evidencia: archivo y línea, o ticket.
- Termina siempre con una sección **Limitaciones** que diga qué no pudiste revisar.
- Si encuentras una credencial en el código, no la copies al informe: menciona solo el archivo y la línea.
```

Recorrido línea a línea. `name` y `description` son la ficha que el agente lee siempre; la descripción nombra tres formas en que alguien pediría esto («de diseño, de arquitectura o de impacto técnico»), porque el agente decide por coincidencia. `metadata` guarda la versión y el dueño: son los campos que la cadena lee para llenar la entrada del registro del capítulo 8. El paso 1 dice **qué herramienta usar**, por su nombre exacto; si esa herramienta no existe en la puerta MCP (*Model Context Protocol*, ver el capítulo 10), el skill no funciona, y por eso el registro guarda la dependencia. El paso 2 muestra los apoyos: `references/criterios.md` solo se lee en ese paso. El paso 4 usa una plantilla de `assets/`, de modo que todos los informes tengan la misma forma. Las **reglas** del final convierten criterios del negocio en comportamiento: evidencia en cada afirmación, una sección de limitaciones, y nada de copiar secretos.

Lo que este skill **no** contiene también importa: no tiene claves, no tiene direcciones internas, no tiene datos de clientes y no promete permisos. No necesita permisos propios: cuando el agente llama a `repository_read`, la puerta MCP comprueba si **esa persona** puede leer **ese repositorio** (capítulo 10). Un skill dice qué hacer; no decide qué se permite.

## La cadena de publicación: estructura, secretos, dependencias, evaluación, firma y registro

El skill vive en `business/skills/architecture-review/` del repositorio privado (capítulo 8). Para llegar al empleado pasa por una **cadena de publicación** (*release pipeline*), un flujo de **integración continua** (*continuous integration*, CI) con ocho puertas. Cada una detecta una clase de defecto distinta, y si falla, se detiene la publicación:

| Puerta | Qué comprueba | Ejemplo de herramienta |
|---|---|---|
| ① Estructura | Ficha válida, nombre igual al directorio, tamaño razonable, referencias que existen | Validador del formato de skills |
| ② Secretos | Claves, tokens o contraseñas pegados en cualquier archivo | Gitleaks, TruffleHog |
| ③ Dependencias | Paquetes de `scripts/` con vulnerabilidades conocidas | Trivy, Grype |
| ④ Evaluación | Casos funcionales, adversariales y de regresión | Promptfoo (capítulo 20) |
| ⑤ SBOM (*Software Bill of Materials*, lista de materiales de software) y procedencia | Qué contiene y qué flujo lo construyó | Syft, atestaciones (*attestations*: documentos firmados que declaran cómo se construyó algo) SLSA (*Supply-chain Levels for Software Artifacts*) |
| ⑥ Firma | Ata el contenido a la identidad del flujo | Cosign |
| ⑦ Aprobación | El dueño del skill y quien corresponda por riesgo | Una persona |
| ⑧ Registro | Publica en el registro privado y asigna a un grupo | SkillHub, Harbor |

*Diagrama: **La cadena de publicación.** La primera fila va de izquierda a derecha y la segunda, de derecha a izquierda, hasta llegar al empleado. Cada tarjeta nombra la puerta, qué revisa y una herramienta de ejemplo. La nota de abajo es la advertencia del capítulo: una puerta que se omite no quita el riesgo, solo deja de mirarlo.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/09-skills-como-codigo.html#09-diagrama-2))

Qué hace cada herramienta de ejemplo: **Gitleaks** y **TruffleHog** buscan secretos en los archivos y en el historial de Git; **Trivy** y **Grype** comparan las dependencias con bases de vulnerabilidades conocidas; **Syft** genera la lista de materiales de un paquete; **Harbor** es un registro de contenedores y otros artefactos, y **Verdaccio**, un registro de paquetes de JavaScript que la empresa aloja en sus propios servidores. Las demás aparecen en sus secciones.

Algunas puertas merecen una explicación. La de **secretos** busca patrones: Gitleaks reconoce formatos como el de un token de GitHub y usa reglas de entropía para otros. Un secreto pegado es el defecto más frecuente y el más caro, porque en cuanto un archivo con una clave llega a Git, la clave está en el historial para siempre: borrar el archivo después no la saca. Por eso se escanea **antes** de publicar y, si aparece algo, la clave se rota (capítulo 6) aunque nunca haya salido del repositorio. Un detalle de mantenimiento: el autor de Gitleaks anunció que el proyecto está completo y solo recibirá parches de seguridad, mientras él trabaja en otro, Betterleaks. Es justo la clase de dato que el criterio de adopción del capítulo 3 manda mirar, y por eso en la práctica de este capítulo también aparece una alternativa.

La puerta de **dependencias** solo importa si el skill trae scripts con paquetes de terceros. Compara las versiones con bases de vulnerabilidades públicas y, junto con la de **procedencia**, depende de una **lista de materiales de software** (*Software Bill of Materials*, **SBOM**): un inventario de todo lo que contiene el paquete, en un formato estándar como SPDX (*Software Package Data Exchange*) o CycloneDX. Syft la genera y Grype o Trivy la comparan con las vulnerabilidades. Su valor aparece meses después: cuando se publique una falla en una biblioteca, la empresa puede preguntar «¿qué skills la contienen?» y contestar con una consulta, no con una investigación.

La **evaluación** es la puerta que ninguna herramienta estática reemplaza: ejecuta el skill contra un conjunto de casos y compara con un umbral. Incluye casos adversariales, como textos con instrucciones maliciosas escondidas en un ticket (capítulo 10). Cómo se construyen esos conjuntos es tema del capítulo 20; aquí importa que sea una puerta más, con poder para detener la publicación.

> **Laboratorio interactivo: La cadena de publicación: introduce un defecto (clave pegada, dependencia vulnerable, evaluación caída) y mira dónde se detiene**
>
> Marca uno o varios defectos y mira en qué puerta se detiene la cadena y qué dice cada herramienta. Después apaga la puerta de secretos (②) con la clave pegada marcada: ¿qué pasa con la clave? ¿Y si apagas la de evaluación con el skill que obedece instrucciones escondidas?
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/09-skills-como-codigo.html#09-lab-1

### Práctica (en la terminal): Escanear secretos en un repositorio de ejemplo con Gitleaks

Vas a crear un repositorio con un skill que lleva un token pegado «solo para probar», escanearlo como lo haría la puerta ② de la cadena y comprobar que borrar el token después no lo saca del historial. El token es inventado y no da acceso a nada. Necesitas Python 3 y Git. Guarda este programa como `crear.py` en una carpeta vacía:

```
"""Crea un repositorio Git con un skill de ejemplo que tiene un token pegado por error."""
import subprocess
from pathlib import Path

raiz = Path("skill-ejemplo")
(raiz / "scripts").mkdir(parents=True, exist_ok=True)

(raiz / "SKILL.md").write_bytes("""---
name: architecture-review
description: Revisa la arquitectura de un cambio con evidencias y limitaciones.
---
1. Consulta los requisitos con ticket_search.
2. Revisa el repositorio con repository_read.
3. Entrega una evaluación con evidencias y limitaciones.
""".encode("utf-8"))

(raiz / "scripts" / "consulta.py").write_bytes('''import requests

TOKEN_REPO = "ghp_Zx3kQ9vL2mN8pR5tW7yB4cD6fG1hJ0aS3dE9"  # pegado "solo para probar"

def leer(url):
    return requests.get(url, headers={"Authorization": f"Bearer {TOKEN_REPO}"}).json()
'''.encode("utf-8"))

def git(*args):
    subprocess.run(["git", "-c", "user.name=Prueba", "-c", "user.email=prueba@empresa.ejemplo", *args], cwd=raiz, check=True)

git("init", "-q")
git("add", ".")
git("commit", "-q", "-m", "primer skill")
print("repositorio creado en", raiz)
```

1. Instala Gitleaks (Windows con `winget`, macOS y Linux con Homebrew; en Linux sin Homebrew, descarga el binario de la página de versiones del proyecto) y comprueba que responde:

```
# Windows
winget install Gitleaks.Gitleaks

# macOS y Linux
brew install gitleaks
```

```
gitleaks version
```

2. Crea el repositorio y escanea su historial (`-v` muestra cada hallazgo):

```
# Windows
python crear.py

# macOS y Linux
python3 crear.py
```

```
cd skill-ejemplo
gitleaks git -v .
```

3. Lee el hallazgo: `RuleID`, `File`, `Line` y `Commit`.
4. Alternativa sin instalar un binario: `detect-secrets`, de Yelp, se instala con `pip` en un entorno virtual y escanea los archivos del repositorio. Hazlo ahora, con el token todavía en el archivo, y busca la clave `results` de la salida (el entorno virtual se crea fuera del repositorio, en la carpeta de arriba):

```
# Windows
python -m venv ..\.venv
..\.venv\Scripts\activate

# macOS y Linux
python3 -m venv ../.venv
source ../.venv/bin/activate
```

```
pip install detect-secrets
detect-secrets scan .
```

5. Corrige el defecto como lo haría el autor: guarda este programa como `arreglar.py` en la carpeta de arriba y córrelo desde `skill-ejemplo`. Luego escanea el historial y, aparte, solo los archivos actuales (`gitleaks dir` existe desde la versión 8.19):

```
"""Quita el token del archivo y lo cambia por una variable de entorno."""
import subprocess
from pathlib import Path

Path("scripts/consulta.py").write_bytes(b'import os\nimport requests\n\nTOKEN_REPO = os.environ["TOKEN_REPO"]\n\ndef leer(url):\n    return requests.get(url, headers={"Authorization": f"Bearer {TOKEN_REPO}"}).json()\n')
subprocess.run(["git", "add", "."], check=True)
subprocess.run(["git", "-c", "user.name=Prueba", "-c", "user.email=prueba@empresa.ejemplo", "commit", "-q", "-m", "token a variable de entorno"], check=True)
```

```
# Windows
python ..\arreglar.py

# macOS y Linux
python3 ../arreglar.py
```

```
gitleaks git -v .
gitleaks dir .
```

**Qué observar:** el primer escaneo del historial da un hallazgo de la regla `github-pat`, en `scripts/consulta.py`, línea 3, con el identificador del commit. Después de corregir, `gitleaks dir .` no encuentra nada (el archivo actual está limpio), pero `gitleaks git .` **sigue encontrando el token** en el primer commit: borrarlo no lo saca del historial, y por eso la respuesta correcta a un hallazgo real es rotar la credencial, no solo editar el archivo. `detect-secrets` lo reporta con dos detectores («GitHub Token» y «Base64 High Entropy String») y guarda un hash del secreto, no el secreto. En una cadena real, este comando corre en CI y su código de salida distinto de cero detiene la publicación.

La cadena termina con la asignación **gradual**: una versión nueva se asigna primero a un grupo pequeño y se amplía si no hay problemas, con la vuelta atrás siempre disponible (capítulos 8 y 19).

## Firma y procedencia: Sigstore, Cosign, SBOM y SLSA en un diagrama

Las puertas anteriores dicen que el skill **es bueno hoy**. La firma resuelve otra pregunta, la que importa cuando el paquete viaja: ¿**es** exactamente lo que el flujo autorizado publicó? Sin firma, quien comprometa el registro, un disco compartido o el camino de descarga puede cambiar una línea del skill, y cada portátil que lo instale obedecerá la línea nueva.

Una **firma digital** (*digital signature*) ata un contenido a una identidad con criptografía: si cambia un solo byte, la firma deja de valer. El problema histórico era guardar y distribuir las claves de firma. **Sigstore** es un proyecto abierto que lo resuelve con la **firma sin claves de larga vida** (*keyless signing*), y se compone de tres piezas:

- **Cosign**, la herramienta que firma y verifica archivos, contenedores y otros artefactos.
- **Fulcio**, una autoridad de certificados que, a cambio de un token de identidad de un proveedor OpenID Connect (capítulo 4), emite un certificado válido por apenas 10 minutos.
- **Rekor**, un registro de transparencia: un libro de solo agregar donde quedan el digest, la firma y el certificado, de modo que cualquiera puede auditar que algo se firmó y cuándo.

El flujo se lee mejor en el diagrama. La CI pide un token a su emisor de identidad; ese token dice «soy este flujo, de este repositorio, en esta rama». La CI lo entrega a Fulcio con una clave pública efímera y recibe un certificado de 10 minutos que lleva esa identidad. Con la clave efímera firma el **digest** del skill y luego **descarta la clave**: no hay nada que robar después. La firma, el certificado y el digest se registran en Rekor, y el paquete de firma (*bundle*) viaja junto al skill.

*Diagrama: **Firma sin claves de larga vida.** Seis participantes y el tiempo corriendo hacia abajo. ①②: la CI obtiene un token que dice qué flujo es. ③④: Fulcio lo cambia por un certificado de 10 minutos. ⑤: firma el digest y descarta la clave. ⑥⑦: la firma queda en Rekor y el skill con su paquete de firma pasa al registro privado. ⑧⑨: el CLI (*command-line interface*, interfaz de línea de comandos) del empleado descarga y hace la verificación criptográfica: digest, firma, identidad con su emisor e inclusión en el registro.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/09-skills-como-codigo.html#09-diagrama-3))

Un **digest** (*digest*) es la huella de un contenido: una función de resumen, como SHA-256 (*Secure Hash Algorithm* de 256 bits), que produce 64 caracteres hexadecimales. Dos contenidos distintos producen digests distintos, y un cambio de un solo byte cambia casi todos los caracteres. Se firma el digest, no el archivo entero.

Del lado de la verificación, el CLI no se conforma con «la firma es válida». Comprueba **quién** firmó, usando dos datos del certificado: la identidad (el flujo de publicación autorizado, por ejemplo `.../workflows/publicar.yml@refs/heads/main`) y el emisor del token. Con Cosign, la verificación de un archivo se escribe así:

```
cosign verify-blob SKILL.zip --bundle SKILL.bundle.json \
  --certificate-identity=<identidad esperada> \
  --certificate-oidc-issuer=<emisor esperado>
```

Esa verificación es la que impide que un empleado con acceso al registro publique por su cuenta: su firma sería válida, pero su identidad no es la del flujo. Dos aclaraciones honestas. Primero, el registro de transparencia público de Sigstore es **público**: para skills privados la empresa tiene dos caminos, desplegar su propia instancia de Sigstore (Fulcio y Rekor se pueden autoalojar) o firmar con claves guardadas en su KMS (*Key Management Service*, servicio de gestión de claves) o bóveda (capítulo 6). Segundo, una firma prueba **quién** publicó y que nada cambió desde entonces; no prueba que el contenido sea seguro. Para eso están las otras siete puertas.

La **procedencia** (*provenance*) completa el cuadro: un documento firmado que dice qué se construyó, con qué insumos, en qué plataforma y con qué flujo. **SLSA** es un marco que ordena cuánta confianza da esa información. En su pista de construcción, el nivel 1 exige que exista la procedencia, el 2 que la genere y firme una plataforma de construcción alojada, y el 3 que la plataforma esté endurecida contra la manipulación durante la construcción. Para una plataforma como esta, apuntar al nivel 2 es un objetivo razonable; el formato habitual de la atestación es **in-toto**, un marco abierto que describe y firma cada paso de la cadena de suministro.

> **Laboratorio interactivo: Firma y verificación: altera un byte del skill publicado y mira qué comprueba la instalación**
>
> Cambia quién firmó y pulsa «Alterar un byte de la copia». Fíjate en las comprobaciones que caen y en cuántos caracteres del digest cambian por un solo byte. Después edita tú la copia: añade un espacio al final. ¿Sigue valiendo la firma? Prueba también con la firma del portátil de un empleado: ¿qué comprobación la detiene si el contenido es idéntico?
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/09-skills-como-codigo.html#09-lab-2

## El registro privado: los empleados instalan sin acceso al repositorio

Los empleados necesitan el **skill**, no el repositorio. Dar acceso a `enterprise-ai-platform` a cientos de personas para que bajen cinco archivos sería entregar también el código de la plataforma, las políticas y los registros. La solución es un **registro privado** (*private registry*): un servicio que guarda solo los artefactos ya firmados, con su paquete de firma, y los sirve a quien le toque.

*Diagrama: **Instalar sin GitHub.** La CI publica desde el repositorio (izquierda) al registro privado (centro); el portátil de Adrián (derecha) solo habla con el registro. La línea punteada muestra lo que no existe: un camino directo al repositorio. Abajo, las cuatro preguntas que resuelve el CLI antes de copiar nada.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/09-skills-como-codigo.html#09-diagrama-4))

El registro puede ser un producto específico de skills, como **SkillHub** (de código abierto, licencia Apache 2.0, autoalojado), o un registro de artefactos que la empresa ya opera, como **Harbor** o **Verdaccio**, donde el skill se guarda como paquete o como artefacto de contenedor y su firma viaja al lado. Es un **ejemplo del mercado, no una recomendación**, y la decisión pasa por la matriz del capítulo 3: reutilizar lo que ya existe suele ganar.

Del lado del empleado, el CLI `empresa-ai` (capítulo 7) hace el trabajo:

1. `empresa-ai login` abre la sesión con la identidad corporativa (capítulo 4), de modo que el registro sabe **a quién** sirve.
2. `empresa-ai skills list` muestra los skills asignados a su grupo (capítulo 8) y su versión.
3. `empresa-ai skills install architecture-review` descarga la versión asignada, y **antes de copiarla** responde las cuatro preguntas del diagrama: que sea suya (asignada a su grupo), que el digest coincida, que la firme la identidad esperada y que no esté retirada o revocada. Las tres últimas son la verificación criptográfica de la sección anterior; la primera es de política y la decide el registro.
4. Si todo pasa, la copia al directorio de skills del cliente. En OpenCode, un directorio global de skills está en `~/.config/opencode/skills`.
5. `empresa-ai sync` actualiza lo que cambió y retira lo que ya no corresponde, con la **vuelta atrás** disponible: la versión anterior sigue en el registro.

El primer hito del curso lo recorre completo: Adrián entra, instala `architecture-review`, trabaja con él y todo queda auditado (capítulo 1). Observa lo que **no** pasó: no necesitó una cuenta de GitHub, no tocó el repositorio y no recibió ninguna credencial dentro del skill. El registro conoce quién lo pidió y qué versión recibió, que es el dato que la auditoría y el panel de impacto del capítulo 8 necesitan.

## Lo que no se puede ocultar: un skill local es legible y copiable

Hay una limitación que ninguna firma resuelve. Un skill instalado es un archivo de texto en el disco de un portátil. El modelo tiene que **leerlo** para obedecerlo, así que quien pueda ejecutar el agente puede leerlo, copiarlo y llevárselo. La firma garantiza que no lo cambiaron; no garantiza que nadie lo vea. Y revocar el acceso al registro, por ejemplo en una baja (capítulo 4), impide descargar versiones nuevas, pero **no borra las copias** ya instaladas.

*Diagrama: **Lo local frente a lo remoto.** A la izquierda (ámbar), lo que viaja al portátil: instrucciones, criterios, plantillas y los nombres de las herramientas. A la derecha (verde), lo que se queda en el servidor, detrás de la puerta MCP: fórmulas, datos, credenciales y reglas que cambian. La regla de abajo sirve de prueba rápida antes de poner algo en un skill.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/09-skills-como-codigo.html#09-diagrama-5))

La consecuencia de diseño es sencilla: **el skill dice qué hacer; la lógica sensible se queda en un servicio remoto**. Si una regla de negocio tiene un umbral o una fórmula que no debe salir de la empresa, el skill escribe «consulta el puntaje con la herramienta `risk_score`» y la fórmula vive en un servicio detrás de la puerta MCP. Allí cada llamada pasa por identidad, autorización y auditoría (capítulo 10), y se revoca para todos a la vez. Lo mismo vale para las credenciales: nunca van en un skill (capítulo 6).

La propiedad intelectual de lo que se copie se resuelve con políticas, contratos y la protección contra fuga de datos (capítulo 17), no con el formato del archivo. Esta limitación no es un defecto del formato: es la razón por la que el contenido de un skill es, por diseño, algo que la empresa estaría cómoda viendo en una wiki interna.

## Los primeros skills: elegir cinco por necesidad real

El documento de arquitectura lista diez skills iniciales posibles: estándares de código, desarrollo en React, desarrollo en TypeScript, revisión de arquitectura, pruebas unitarias, revisión de código, documentación técnica, revisión de seguridad, flujo de Git y generación de pull requests. Crear los diez para el primer mes sería un error: cada skill es algo que mantener, evaluar y asignar. La recomendación es **priorizar cinco según necesidades reales**.

Cómo se elige, sin adivinar:

- **Se pregunta a quien trabajará con ellos.** En la empresa ficticia, Valeria Quintero y Rubén Aldana entrevistan a los 8 desarrolladores del piloto: ¿qué tarea repiten cada semana y siempre sale distinta según quién la haga?
- **Se puntúa con pocos criterios:** frecuencia (cuántas veces por semana), dolor (cuánto cuesta hacerla mal), repetibilidad (¿hay un procedimiento claro?) y **medibilidad** (¿se puede comprobar si mejoró?). Un skill que no se puede medir no se puede evaluar, y sin evaluación la cadena no lo deja pasar.
- **Se mira el riesgo.** Los skills de lectura (revisar, documentar) entran antes que los que modifican cosas.

Con esos criterios, la empresa elige los cinco de la ficha: `corporate-coding-standards`, `architecture-review`, `code-review`, `unit-testing` y `technical-documentation`. Los demás quedan en la lista: `react-development` es el skill que el capítulo 21 mejora más adelante; `security-review` espera a que el equipo de seguridad tenga su propio conjunto de evaluación. Los puntajes de una tabla como la siguiente son **ilustrativos**:

| Candidato | Frecuencia | Dolor | Medible | Decisión |
|---|---|---|---|---|
| `code-review` | alta | alto | sí | entra |
| `unit-testing` | alta | medio | sí | entra |
| `architecture-review` | media | alto | sí | entra |
| `technical-documentation` | media | medio | parcial | entra |
| `corporate-coding-standards` | alta | medio | sí | entra |
| `git-workflow` | alta | bajo | sí | después |
| `pull-request-generation` | alta | bajo | parcial | después |
| `security-review` | baja | alto | parcial | después |

> **Un caso real.** Un operador FTTH (fibra hasta el hogar) de la región repartía sus procedimientos de atención en documentos que cada supervisor adaptaba a su manera. Al pasarlos a skills versionados, descubrieron dos cosas. Una, que dos de los procedimientos, escritos por personas distintas, daban instrucciones contradictorias sobre cuándo escalar un reclamo: la revisión del skill, y no la IA, sacó a la luz el desacuerdo. La otra, que un borrador traía pegado el enlace de una carpeta compartida con credenciales de un sistema, algo que el escáner de secretos detuvo antes de publicar. Los skills no inventaron esos problemas; los hicieron visibles al ponerlos en un lugar donde alguien los revisa.

## El principio

**Un skill llega al empleado firmado, evaluado y con su camino de vuelta.**

Así el skill trae su historia completa: quién lo escribió, qué puertas pasó, quién lo firmó y cómo volver a la versión anterior. Falta lo que necesita para hacer algo útil: las herramientas del capítulo siguiente, y la puerta que decide, llamada por llamada, quién puede usarlas.

## Pruébate

### Pruébate

- **¿Qué campos son obligatorios en la ficha de un skill y por qué importa tanto la descripción?**
  Respuesta: `name` y `description`. La descripción es lo único que el agente ve antes de decidir si usa el skill; si no dice qué hace y cuándo usarlo, no se activa o se activa mal.
- **¿Para qué sirve la carga progresiva?**
  Respuesta: Para que el agente lea solo la ficha de cada skill al arrancar, el cuerpo cuando se activa y los apoyos cuando un paso los cita, sin llenar el contexto con todo.
- **Un token se pegó en un skill y se borró en el commit siguiente. ¿Por qué hay que rotarlo igual?**
  Respuesta: Porque el commit anterior sigue en el historial de Git con el token; borrarlo del archivo no lo saca de ahí.
- **¿Qué prueba una firma y qué no?**
  Respuesta: Prueba que el contenido es el que firmó cierta identidad y que no cambió desde entonces; no prueba que el contenido sea seguro ni correcto. Para eso están las otras puertas.
- **¿Por qué el CLI comprueba la identidad del certificado y no solo que la firma sea válida?**
  Respuesta: Porque cualquiera con acceso podría firmar con su propia identidad; solo el flujo de publicación autorizado debe poder firmar skills de la empresa.
- **Se revoca el acceso de un contratista al registro. ¿Qué pasa con los skills que ya instaló?**
  Respuesta: Siguen en su portátil: revocar el acceso impide descargar versiones nuevas, pero no borra las copias, que son legibles y copiables. Por eso lo sensible va en servicios remotos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué un cambio de un solo byte altera casi todo el digest de SHA-256 y qué significa que sea resistente a colisiones?
   Pista: busca «SHA-256 avalanche effect collision resistance».
2. ¿Cómo funciona un registro de transparencia y qué es un árbol de Merkle?
   Pista: busca «Merkle tree transparency log».
3. ¿Qué diferencia hay entre los formatos de SBOM SPDX y CycloneDX?
   Pista: busca «SPDX vs CycloneDX».
4. ¿Qué campos tiene una atestación de procedencia SLSA (qué se construyó, con qué insumos, con qué flujo) y cómo se firma el sobre de in-toto que la contiene?
   Pista: busca «SLSA provenance predicate in-toto envelope».
5. ¿Qué es la entropía de Shannon y por qué los escáneres de secretos la usan además de patrones?
   Pista: busca «entropy secret detection».
6. ¿Qué es un ataque a la cadena de suministro de software y qué incidentes conocidos lo ilustran?
   Pista: busca «software supply chain attack examples».

## Para saber más

### Para saber más

- [Agent Skills: especificación del formato](https://agentskills.io/specification) · especificación, en inglés
- [OpenCode: skills](https://opencode.ai/docs/skills/) · documentación, en inglés
- [Sigstore: visión general](https://docs.sigstore.dev/about/overview/) · documentación, en inglés
- [Cosign: verificar firmas](https://docs.sigstore.dev/cosign/verifying/verify/) · documentación, en inglés
- [SLSA: niveles de la pista de construcción](https://slsa.dev/spec/v1.0/levels) · especificación, en inglés
- [Gitleaks](https://github.com/gitleaks/gitleaks) · repositorio, en inglés
