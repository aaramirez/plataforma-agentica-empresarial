---
titulo: "El catálogo tecnológico: elegir sin instalarlo todo"
curso: "Plataforma agéntica empresarial"
posicion: "Capítulo 03 de 25"
url: https://aaramirez.github.io/plataforma-agentica-empresarial/03-catalogo-tecnologico.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El catálogo tecnológico: elegir sin instalarlo todo

*Para casi cada pieza de la plataforma hay varios proyectos de código abierto, con licencias distintas y funciones que se solapan. Este capítulo da el mapa de dominios, enseña a leer una licencia, a comparar candidatos con una matriz y a dejar cada decisión escrita en un registro, y a reconocer lo que todavía no conviene instalar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/03-catalogo-tecnologico.html.

## El mapa de dominios: agentes de código, chat, puerta a modelos, inferencia, registros, MCP, identidad, secretos, políticas y más

El capítulo 2 dejó un mapa de planos y puertas con huecos. Cada hueco se llena con una pieza de software, y para casi todos hay más de un candidato de código abierto. Este capítulo no dice «instala esto»: enseña a elegir. La diferencia importa, porque la plataforma de la empresa ficticia debe durar años y las herramientas de IA cambian cada trimestre.

Un **dominio** (*domain*) es una función que la plataforma necesita, como «puerta de modelos» o «bóveda de secretos». Cada dominio tiene un candidato que el curso usa de **ejemplo** y alternativas que hacen algo parecido. Los nombres son ejemplos del mercado, no recomendaciones: todos se verificaron contra su repositorio o documentación pública en diciembre de 2026, y todos pueden cambiar de licencia, de dueño o de rumbo.

> **Imagínalo así.** Armar la plataforma es como equipar una cocina profesional. Hay una oferta enorme de equipos: hornos de tres marcas, licuadoras de cinco, sistemas de extracción de seis. Un cocinero novato compra todo «por si acaso» y termina con una cocina donde nada cabe y nadie sabe usar la mitad. Uno experimentado hace tres preguntas antes de cada compra: ¿qué plato lo necesita?, ¿ya tengo algo que lo hace?, ¿quién lo va a mantener? Este capítulo es esa lista de preguntas, aplicada a software.

Los dominios se agrupan en seis familias. En cada fila, la tercera columna son alternativas y la cuarta, el capítulo donde se explica la pieza. Algunas siglas de las tablas: **MCP** (*Model Context Protocol*, el estándar con que los agentes llaman herramientas), **RAG** (*retrieval-augmented generation*, buscar fragmentos de documentos para que el modelo responda con ellos), **SBOM** (*Software Bill of Materials*, la lista de componentes de un software), **SIEM** (*Security Information and Event Management*, el sistema que reúne y analiza los eventos de seguridad), **Entra ID** (el directorio de identidad de Microsoft) y **Key Vault** (la bóveda de secretos de Azure).

**Acceso: identidad, modelos y credenciales**

| Dominio | Ejemplo del curso | Alternativas | Cap. |
|---|---|---|---|
| Agente de código | OpenCode | Aider, Cline | 7 |
| Chat empresarial | LibreChat | AnythingLLM | 7 |
| Puerta de modelos | LiteLLM | Bifrost, agentgateway | 5 |
| Inferencia propia | vLLM | SGLang, llama.cpp (solo si se justifica) | 5 |
| Identidad | Entra ID existente o Keycloak | authentik | 4 |
| Bóveda de secretos | Key Vault existente u OpenBao | Infisical | 6 |
| Broker de OAuth | Nango | integración propia | 6 |

**Capacidades: registros, herramientas, agentes y conocimiento**

| Dominio | Ejemplo del curso | Alternativas | Cap. |
|---|---|---|---|
| Registro de skills | SkillHub | Verdaccio, Harbor | 9 |
| Registro de herramientas y agentes | MCP Gateway & Registry | evaluar la cobertura real | 8 |
| Puerta de herramientas (MCP) | ContextForge | agentgateway, MCPJungle, Obot, Archestra | 10 |
| Autorización | OPA | OpenFGA, Cedar | 10 |
| Entorno de agentes | LangGraph, PydanticAI | OpenHands, Semantic Kernel | 11 |
| RAG | RAGFlow | Haystack, LlamaIndex | 12 |
| Búsqueda y vectores | OpenSearch; pgvector o Qdrant | Solr, Milvus | 12 |
| Memoria | Mem0 | Letta, PostgreSQL | 12 |

**Operación**

| Dominio | Ejemplo del curso | Alternativas | Cap. |
|---|---|---|---|
| Base de datos | PostgreSQL | MariaDB | varios |
| Caché | Valkey | Dragonfly | varios |
| GitOps | Argo CD | Flux CD | 19 |
| Infraestructura como código | OpenTofu | Ansible, para configuración | 19 |
| Flujos durables | Temporal | Argo Workflows | 19 |
| Eventos | NATS | Kafka | 19 |
| Banderas de funcionalidad | Unleash | OpenFeature | 19 |

**Seguridad y calidad**

| Dominio | Ejemplo del curso | Alternativas | Cap. |
|---|---|---|---|
| Datos personales | Presidio | DLP corporativo | 17 |
| Barandas | NeMo Guardrails | Guardrails AI | 17 |
| Secretos en el código | Gitleaks | TruffleHog | 9 |
| Vulnerabilidades y SBOM | Trivy, Syft, Grype | escáneres existentes | 9 |
| Firma de artefactos | Sigstore y Cosign | SLSA, in-toto | 9 |
| Aislamiento | gVisor | Firecracker, Kata | 17 |
| Monitoreo de seguridad | Wazuh | Falco, SIEM existente | 17 |
| Evaluaciones | Promptfoo | DeepEval, Ragas, Inspect AI | 20 |

**Observabilidad y costos**

| Dominio | Ejemplo del curso | Alternativas | Cap. |
|---|---|---|---|
| Trazas de LLM | Langfuse | Phoenix, OpenTelemetry | 18 |
| Métricas y paneles | Prometheus y Grafana | VictoriaMetrics, Perses | 18 |
| Costos | OpenCost | costos de la nube y de la puerta de modelos | 18 |

**Recuperación y red**

| Dominio | Ejemplo del curso | Alternativas | Cap. |
|---|---|---|---|
| Respaldos | Velero, Restic | respaldos nativos de las bases | 16 |
| Seguridad de red | Cilium | políticas de red existentes | 17 |

*Diagrama: **El mapa de dominios.** Seis recuadros, uno por familia: acceso, capacidades, operación, seguridad y calidad, observabilidad y costos, y recuperación y red. En cada uno, los dominios con el candidato que el curso usa de ejemplo. Los colores solo distinguen las familias (verde, azul, rosa, gris, ámbar). Ninguna familia es una instalación obligatoria: cada fila entra solo cuando la fase de la hoja de ruta la necesita.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/03-catalogo-tecnologico.html#03-diagrama-1))

Algo salta a la vista: esta lista tiene más de cuarenta nombres, y la plataforma no necesita todos a la vez. La primera fase del plan (capítulo 24) instala poco: un cliente (OpenCode), la puerta de modelos (LiteLLM) con su base de datos (PostgreSQL), los secretos y una observabilidad básica. El resto entra cuando una fase lo pide. Hay que repetirlo porque el error más común es el contrario: querer instalar el catálogo completo «para tenerlo listo».

## Código abierto, *open core* y *source available*: qué revisar en cada licencia

«Código abierto» no es una sola cosa, y el tipo de licencia cambia lo que se puede hacer con una pieza. Este capítulo no es una asesoría legal (las decisiones de licenciamiento las revisa el área jurídica), pero toda persona que elige software para una plataforma debe reconocer las tres familias y saber qué preguntar.

**Código abierto** (*open source*) es software cuya licencia cumple la Definición de Código Abierto de la OSI (*Open Source Initiative*): permite usarlo, modificarlo y redistribuirlo para cualquier fin. Dentro de esa familia hay matices:

| Licencia | Tipo | Qué obliga | Ejemplos de este capítulo |
|---|---|---|---|
| MIT, BSD | Permisiva | Conservar el aviso de derechos de autor y la licencia | OpenCode, LibreChat, Temporal, Presidio, Promptfoo, Gitleaks, Valkey |
| Apache 2.0 | Permisiva, con concesión explícita de patentes | Conservar avisos e indicar los cambios | Keycloak, vLLM, OPA, Argo CD, Prometheus, OpenSearch |
| MPL 2.0 | *Copyleft* débil, por archivo | Si distribuyes tu versión modificada, publicas los cambios a esos archivos | OpenBao, OpenTofu |
| AGPL 3.0 | *Copyleft* fuerte, con cláusula de uso por red | Si modificas el programa y otras personas lo usan por la red, debes ofrecerles el código fuente modificado | Grafana |

El **copyleft** (*copyleft*) es la condición que obliga a que las versiones derivadas se publiquen con la misma licencia. Una licencia permisiva no lo exige; una débil lo exige solo para los archivos modificados; una fuerte, para el programa entero. Para una empresa que usa un programa internamente y sin modificarlo, casi nunca hay obligación de publicar nada; la pregunta cambia si lo modifica, lo redistribuye o lo ofrece a terceros.

Las otras dos familias son las que más sorprenden, porque el código se puede leer y aun así no es «abierto» en el sentido de la OSI:

- **Núcleo abierto con funciones de pago** (*open core*): el proyecto tiene un núcleo con licencia abierta y, en el mismo repositorio, directorios con una licencia comercial que activa funciones adicionales con una clave. Dos candidatos del curso son así. **LiteLLM** es MIT fuera del directorio `enterprise/`, y según su documentación pública, el **inicio de sesión único** (*single sign-on*, SSO: entrar una sola vez con la identidad corporativa) es gratuito hasta 5 usuarios y requiere licencia empresarial más allá de eso, igual que los registros de auditoría, la autenticación con **JWT** (*JSON Web Token*, el token firmado del capítulo 4) y el control de acceso por roles; las claves virtuales, los presupuestos, los límites de tasa y el seguimiento de gasto sí están en la versión abierta. **Langfuse** es MIT fuera de los directorios `ee/`, que tienen su propia licencia comercial.
- **Código disponible** (*source available*): el código se publica, pero la licencia restringe algún uso. Ejemplos: **Nango**, bajo la *Elastic License 2.0*, que prohíbe ofrecerlo a terceros como servicio gestionado y eludir sus claves de licencia; **HashiCorp Vault**, bajo la *Business Source License* desde la versión 1.15, que permite el uso en producción salvo ofrecerlo de modo que compita con la oferta de pago del titular; **n8n**, bajo su *Sustainable Use License*, que limita el uso a fines internos del negocio; **Dify**, bajo una versión modificada de Apache 2.0 que exige autorización escrita para operar varios inquilinos y prohíbe quitar su logotipo en la interfaz; y **Open WebUI**, cuya licencia actual agrega una cláusula que protege su marca para despliegues con más de 50 usuarios.

*Diagrama: **Tres familias de licencia.** Tres columnas, de la más libre a la más restringida. A la izquierda, código abierto: permisivo (MIT, Apache) y copyleft (MPL, AGPL); se puede usar, modificar y redistribuir, con obligaciones que crecen con el copyleft. En el centro, open core: núcleo MIT y directorios con licencia comercial dentro del mismo repositorio, con las funciones de pago señaladas. A la derecha, source available: el código se lee, pero la licencia limita ofrecerlo como servicio, competir con el titular o quitar la marca. Debajo de cada una, qué revisar antes de adoptar. La flecha inferior marca que los tres tipos existen dentro de un mismo catálogo y que un proyecto puede cambiar de familia con el tiempo.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/03-catalogo-tecnologico.html#03-diagrama-2))

Esa última frase tiene casos concretos. En agosto de 2023, HashiCorp cambió la licencia de Terraform y de Vault, que eran de código abierto, a la *Business Source License*. La comunidad respondió con **bifurcaciones** (*forks*): copias del código anterior bajo licencias abiertas y gobierno compartido. OpenTofu continúa Terraform bajo MPL 2.0 y OpenBao continúa Vault, también bajo MPL 2.0, dentro de la Linux Foundation. Por eso el catálogo lista OpenBao y OpenTofu y no sus orígenes. La lección práctica es que **una licencia es una foto de hoy**: se revisa al elegir y se vuelve a revisar al actualizar versiones mayores.

Y una observación que simplifica mucho: la empresa ficticia usa estas piezas **internamente**, para sus propios 800 empleados. Casi todas las cláusulas de las licencias restringidas (ofrecerlo como servicio a terceros, competir con el titular, operar varios inquilinos) no la afectan. Lo que sí la afecta son las **funciones de pago**: si necesita SSO para cientos de personas o registros de auditoría y esas funciones requieren licencia, es una partida de presupuesto que debe aparecer antes de elegir, no después.

El laboratorio siguiente lo hace concreto. Elige una pieza y una forma de uso y mira qué obligaciones o funciones de pago aparecen.

> **Laboratorio interactivo: Revisor de licencias: qué cambia según el uso**
>
> Elige una pieza del catálogo y una forma de usarla (uso interno, modificarla, ofrecerla como servicio, usar funciones avanzadas con cientos de usuarios o incluirla en un producto propio). Ves la licencia, su familia y el resultado: libre, para revisar con jurídico, con funciones de pago o no permitido. Es un ejercicio de lectura basado en los archivos de licencia públicos en diciembre de 2026, no una asesoría legal.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/03-catalogo-tecnologico.html#03-lab-2

La práctica que sigue hace la comprobación inicial de forma automática, con la API pública de GitHub: no sustituye la lectura de la licencia, pero muestra en segundos qué candidatos merecen una lectura cuidadosa.

### Práctica (en la terminal): Comparar licencia y salud de unos candidatos con la API de GitHub

Vas a correr un script de Python que consulta, sin cuenta ni claves, diez repositorios del catálogo, y para cada uno muestra la licencia que declara GitHub, la señal de open core o source available que aparece al inicio de su archivo `LICENSE` y hace cuántos días recibió su último cambio. Necesita conexión a Internet y Python 3.10 o más reciente (solo usa la biblioteca estándar). GitHub permite unas 60 consultas por hora sin cuenta; el script usa diez.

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

1. Guarda este programa como `licencias.py`:

```
"""Revisa la licencia y la salud de unos candidatos de la plataforma, con la API pública de GitHub.

Para cada repositorio muestra: la licencia que declara GitHub, qué dice el inicio del archivo LICENSE
(donde se ve si es de código abierto, open core o source available), si está archivado y hace cuántos
días recibió su último cambio. No usa claves: GitHub deja unas 60 consultas por hora sin cuenta.
Uso: python licencias.py
"""
import json
import urllib.error
import urllib.request
from datetime import datetime, timezone

CANDIDATOS = [
    "BerriAI/litellm", "langfuse/langfuse", "anomalyco/opencode", "danny-avila/LibreChat",
    "keycloak/keycloak", "openbao/openbao", "hashicorp/vault", "NangoHQ/nango",
    "grafana/grafana", "n8n-io/n8n",
]
SENALES = [
    ("Elastic License", "SOURCE AVAILABLE: Elastic License 2.0"),
    ("Business Source License", "SOURCE AVAILABLE: Business Source License"),
    ("Sustainable Use License", "SOURCE AVAILABLE: Sustainable Use License"),
    ("modified version of the Apache License", "CONDICIONES EXTRA sobre Apache 2.0"),
    ("Portions of this software are licensed", "OPEN CORE: parte del repositorio tiene otra licencia"),
]

def pedir(url):
    req = urllib.request.Request(url, headers={"User-Agent": "curso-plataforma-agentica"})
    with urllib.request.urlopen(req, timeout=20) as r:
        return r.read().decode("utf-8", errors="replace")

def inicio_de_licencia(repo):
    for nombre in ("LICENSE", "LICENSE.md", "LICENSE.txt"):
        try:
            return pedir(f"https://raw.githubusercontent.com/{repo}/HEAD/{nombre}")[:4000]
        except urllib.error.HTTPError:
            continue
    return ""

print(f"{'repositorio':26} {'GitHub dice':14} {'último cambio':>13}  lo que dice el archivo LICENSE")
for repo in CANDIDATOS:
    try:
        datos = json.loads(pedir(f"https://api.github.com/repos/{repo}"))
    except urllib.error.HTTPError as e:
        print(f"{repo:26} error {e.code}: ¿límite de consultas? Espera una hora o revisa tu red.")
        continue
    spdx = (datos.get("license") or {}).get("spdx_id") or "ninguna"
    dias = (datetime.now(timezone.utc) - datetime.fromisoformat(datos["pushed_at"].replace("Z", "+00:00"))).days
    texto = inicio_de_licencia(repo)
    senal = next((msg for frase, msg in SENALES if frase.lower() in texto.lower()), "licencia única, sin señales de open core")
    archivado = " [ARCHIVADO]" if datos.get("archived") else ""
    print(f"{repo:26} {spdx:14} {dias:>9} días  {senal}{archivado}")
```

2. Córrelo:

```
# Windows
python licencias.py

# macOS y Linux
python3 licencias.py
```

3. Agrega a `CANDIDATOS` otros repositorios del catálogo (por ejemplo `open-policy-agent/opa` o `temporalio/temporal`) y vuelve a correrlo.

**Qué observar:** `NOASSERTION` en la columna de GitHub significa que GitHub no pudo asignar una licencia única, y es una alarma útil: aparece justo en los proyectos de open core (LiteLLM, Langfuse) y de código disponible (Vault, Nango, n8n), porque su archivo `LICENSE` mezcla varias. En los demás, la licencia es única. Fíjate también en que la licencia de LiteLLM aparece como MIT en el registro de paquetes de Python (PyPI) y, sin embargo, parte del repositorio es comercial: el metadato simplificado engaña. La columna de días no mide calidad, pero un candidato sin cambios hace años es una señal de alerta de mantenimiento, el criterio de mantenimiento de la sección siguiente. Esta práctica no revisa si las funciones que necesitas están en la parte gratuita: eso solo lo dice la documentación del proyecto.

## Los criterios de adopción: SSO, control de acceso por roles (RBAC), auditoría, mantenimiento y compatibilidad

Comparar licencias es un filtro. Después hay que comparar lo que cada candidato **hace** frente a lo que la plataforma necesita. La plataforma usa seis criterios: los del diseño del curso (SSO y RBAC, auditoría, mantenimiento y compatibilidad), la licencia de la sección anterior y el costo de operarla, que cualquier ingeniero de guardia agrega por experiencia:

| Criterio | Pregunta que se hace | Cómo se verifica | Señal de alerta |
|---|---|---|---|
| **SSO** y **RBAC** (*role-based access control*, control de acceso por roles) | ¿Se conecta a la identidad corporativa y asigna permisos por grupo? | Documentación de autenticación; prueba con el proveedor de identidad | SSO o roles solo en la edición de pago, o cuentas locales sin integración |
| **Auditoría** | ¿Registra quién hizo qué, con qué y con qué resultado, y se puede exportar? | Probar una acción y buscar su evento | Sin registro por usuario, o solo en la edición de pago |
| **Licencia** | ¿Qué puedo hacer con él y qué funciones son de pago? | Archivo `LICENSE`, política de ediciones | Licencia que cambió hace poco, o que limita el uso previsto |
| **Mantenimiento** | ¿Hay versiones recientes, varias personas que mantienen, respuesta a problemas de seguridad? | Historial de versiones, gobierno del proyecto, avisos de seguridad | Meses sin cambios, un solo mantenedor, sin proceso de reporte de vulnerabilidades |
| **Compatibilidad** | ¿Habla los estándares que ya usamos (API compatible con OpenAI, MCP, OpenID Connect o OIDC, el estándar de inicio de sesión del capítulo 4, y OpenTelemetry, el estándar abierto de métricas, registros y trazas) o exige adaptadores propios? | Prueba de concepto con las versiones reales | Formato propietario sin salida; integraciones «próximamente» |
| **Costo de operarlo** | ¿Cuántas piezas, bases de datos y servicios necesita, y quién lo actualiza? | Guía de instalación; prueba de actualización | Requiere varios servicios nuevos para una función menor |

Dos criterios merecen una nota. El primero, **mantenimiento**, es lo que protege a la empresa de adoptar una pieza que se abandona: un proyecto bajo una fundación (como la *Cloud Native Computing Foundation* o la Linux Foundation) o con varias empresas contribuyendo es menos frágil que uno sostenido por una sola persona, un riesgo que se conoce como **factor camión** (*bus factor*): cuántas personas tienen que desaparecer para que el proyecto se detenga. El segundo, **compatibilidad**, es el que más protege la libertad de cambiar después: una pieza que habla estándares abiertos se reemplaza sin tocar el resto; una que usa un formato propio se vuelve un candado. Por eso la plataforma insiste en contratos estables (capítulo 1): la API compatible con OpenAI, MCP, OpenID Connect y OpenTelemetry.

> **Imagínalo así.** Elegir una pieza es como contratar a alguien para el equipo. La licencia es el tipo de contrato; el SSO y la auditoría, si cumple las políticas de la casa; el mantenimiento, su trayectoria y si va a seguir ahí en dos años; la compatibilidad, si habla el idioma del equipo; el costo de operarlo, cuánto trabajo extra le genera a todos los demás. Nadie contrata mirando solo un criterio, ni cambia de equipo cada seis meses porque apareció alguien más brillante.

## Reutilizar lo que ya existe: identidad, bóveda de secretos, SIEM y repositorios corporativos

Antes de agregar una pieza, se pregunta si la empresa ya tiene una que cumpla. Una pieza existente ya tiene dueño, respaldos, personas que la conocen y, a menudo, una auditoría de cumplimiento aprobada. Reemplazarla por una «mejor» es trabajo y riesgo que la plataforma no necesita.

| Necesidad | Si la empresa ya tiene… | Qué hace la plataforma |
|---|---|---|
| Identidad | Un directorio corporativo o Entra ID | Se conecta a él. Un proveedor como Keycloak puede ir delante y **federar** (*federate*) el directorio, es decir, delegarle la verificación de contraseñas, para entregar tokens estándar a la plataforma |
| Secretos | Un gestor como Key Vault | Lo usa. Se introduce OpenBao solo si el existente no cumple (rotación, entrega de credenciales cortas, red) |
| Seguridad y eventos | Un SIEM | Le envía los eventos de auditoría y las alertas. No se instala otro |
| Código y revisión | Un GitHub o GitLab privado | Aloja el repositorio de la plataforma. Forgejo o Gitea solo si no hay una opción |
| Artefactos | Un registro de contenedores o paquetes | Se evalúa si sirve de registro de skills antes de instalar uno nuevo |
| Tickets e incidentes | El sistema corporativo | Se integra como herramienta de negocio; no se instala otro |

El ejemplo de la empresa ficticia lo ilustra. Tiene un directorio de empleados desde hace años, pero cada sistema lo usaba a su manera. En el reino `empresa` de Keycloak (`https://sso.empresa.ejemplo/realms/empresa`) concentra la identidad para la plataforma y delega la verificación de contraseñas en el directorio existente. Su repositorio privado vive en el GitHub corporativo que ya pagaba y su SIEM recibe los eventos de auditoría. También tiene Key Vault. Falta decidir si cumple la entrega de credenciales cortas por persona (el capítulo 6 la explica), y por eso la evaluación de OpenBao queda abierta (se retoma en la sección de ADR).

Hay una excepción legítima: si la pieza existente **no cumple** un criterio imprescindible (por ejemplo, no registra el usuario individual de cada acción), reutilizarla es un error con apariencia de ahorro. La excepción también se anota en un ADR.

## Solapamientos: elegir una sola puerta principal

El catálogo tiene un problema que no se ve en las tablas: muchos proyectos hacen cosas que se solapan. Una **puerta de modelos** como LiteLLM, según su documentación, incluye también una puerta MCP; Bifrost se presenta como puerta de modelos, de MCP y de agentes a la vez; ContextForge se define como una puerta y registro delante de servidores MCP, de agentes (A2A, *Agent2Agent*, un protocolo para que agentes de distintos sistemas se hablen entre sí) y de APIs REST y gRPC. Un proyecto de registro de herramientas puede traer su propia puerta. Si se instalan todos, la plataforma tendrá dos o tres puertas que hacen lo mismo y nadie sabrá cuál manda.

*Diagrama: **Quién hace qué: los solapamientos de las puertas.** Una matriz con cinco candidatos en las filas (LiteLLM, Bifrost, ContextForge, MCP Gateway & Registry y agentgateway) y cinco funciones en las columnas: puerta de modelos, puerta de herramientas MCP, registro de herramientas, proxy de agentes (A2A) y barandas. Un círculo lleno significa que la función aparece en la descripción pública del proyecto a la fecha de redacción; uno vacío, que no aparece (no que sea imposible). Se ve que la columna de la puerta MCP tiene cinco círculos: es donde más se solapan, y por eso hay que elegir una principal. Las celdas dependen de la versión: se comprueban antes de decidir.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/03-catalogo-tecnologico.html#03-diagrama-3))

La regla de diseño es sencilla: **una puerta principal por tipo de recurso**. Para modelos, una; para herramientas, una; para conocimiento, una. Las demás se desactivan, se usan para un fin distinto o no se instalan, y la decisión queda escrita en un ADR. Eso evita tres problemas: reglas de autorización repartidas en lugares distintos que se contradicen, auditoría partida en dos registros y un cliente que, según el día, pasa por una puerta u otra.

El mismo cuidado vale fuera de las puertas:

- **Dos clientes de chat** (LibreChat y otros) dan dos lugares donde configurar permisos. Se elige uno.
- **Registro de skills y registro de artefactos**: un registro de contenedores existente puede servir para ambos; no hace falta uno por cada tipo.
- **Un proxy de API general** (Apache APISIX o Kong) y una puerta MCP: el primero sirve para tráfico de aplicaciones; la segunda entiende el protocolo de herramientas y su autorización por llamada. Se pueden complementar, pero se define quién hace qué.
- **Búsqueda, vectores y memoria** se pueden cubrir con PostgreSQL y una extensión como pgvector antes de sumar una base vectorial independiente.

La recomendación del diseño original es evaluar primero un grupo corto (LiteLLM, MCP Gateway & Registry, SkillHub, ContextForge y LibreChat) y elegir una puerta principal. Esa evaluación se hace con una prueba de concepto contra las versiones reales, no leyendo un catálogo.

## Registros de decisiones de arquitectura (*Architecture Decision Records*, ADR) y la matriz de decisión tecnológica

Una elección de tecnología que no se escribe se olvida, y a los seis meses nadie recuerda por qué se eligió esa pieza ni qué se descartó. El remedio es un **registro de decisión de arquitectura** (*Architecture Decision Record*, ADR): un documento corto, de una sola decisión, que explica el contexto, la elección, las alternativas y las consecuencias. El formato lo popularizó Michael Nygard en 2011 y es deliberadamente simple. Se guarda en el repositorio, junto al código, y se revisa como cualquier cambio (el capítulo 8 muestra dónde vive en el repositorio de la plataforma).

Este es el ADR que el equipo de la empresa ficticia escribió para la puerta de modelos (los datos son del ejemplo):

```
# ADR-0003: LiteLLM como puerta de modelos principal

- Estado: aceptado
- Fecha: semana 1 del plan
- Decisores: Valeria Quintero, Rubén Aldana, Irene Castaño

## Contexto
Los ocho desarrolladores del piloto necesitan modelos con identidad individual, presupuesto
por persona y alias en lugar de nombres de proveedor. A 800 empleados hará falta SSO,
auditoría y control por roles.

## Decisión
Usar LiteLLM como única puerta de modelos. Las demás puertas con función de modelos
(Bifrost, agentgateway) no se instalan.

## Alternativas consideradas
Bifrost y agentgateway (licencia Apache 2.0): se dejan para reevaluar si cambia la necesidad;
llamar a los proveedores directamente (descartado: sin control ni costo por persona).

## Consecuencias
+ Claves virtuales, presupuestos y alias desde el primer día; API compatible con OpenAI.
- El piloto de 8 personas ya supera los 5 usuarios gratuitos de SSO, y la
  auditoría y JWT requieren licencia empresarial. Se decide en el ADR-0006,
  antes de la semana 2 del plan, qué licencia se compra o qué se cambia.
- Plan de salida: los clientes usan alias y la API compatible con OpenAI, así que se puede
  reemplazar la puerta sin tocar los clientes ni las políticas.
```

Cada parte cumple una función. **Estado** distingue una decisión *propuesta*, *aceptada*, *reemplazada* o *rechazada*, y una decisión reemplazada no se borra: se enlaza a la que la sustituye. **Contexto** dice qué problema se resuelve. **Decisión** es una frase. **Alternativas** evita que dentro de un año alguien proponga lo mismo sin saber que ya se evaluó. **Consecuencias** incluye lo negativo, que es lo que más valor tiene: una decisión sin costos registrados probablemente no se pensó bien. El caso del ADR-0003 deja a propósito una consecuencia abierta, que se resuelve en otra decisión: un ADR no tiene que resolverlo todo.

*Diagrama: **Anatomía de un ADR.** Una tarjeta con sus seis campos: título y número, estado, contexto, decisión, alternativas y consecuencias, cada uno con la pregunta que responde. A la derecha, el ciclo de vida del estado: propuesto, aceptado y, más tarde, reemplazado por otro ADR (con enlace), o rechazado. Debajo, un recuadro recuerda que un ADR se guarda en Git y se revisa como un cambio de código.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/03-catalogo-tecnologico.html#03-diagrama-4))

Para comparar candidatos con criterios y pesos se usa una **matriz de decisión** (*decision matrix*): una tabla donde cada candidato recibe un puntaje de 1 a 5 en cada criterio, cada criterio tiene un peso según su importancia para la empresa, y el total ponderado ordena las opciones. La matriz no decide por sí sola: sirve para **hacer visibles los supuestos**. Dos equipos con pesos distintos llegan a ganadores distintos, y ver el porqué es más útil que el resultado. El puntaje es un juicio, no una medición, por eso se acompaña de una prueba de concepto que lo respalde.

*Diagrama: **El camino de una decisión.** De izquierda a derecha y de arriba abajo: una necesidad demostrada abre el camino. Primera pregunta: ¿ya existe algo en la empresa que la resuelva? Si es sí, se usa y se anota. Si no, se eligen dos o tres candidatos y se puntúan en la matriz. El mejor se somete a una prueba de concepto con las versiones reales. Si la prueba pasa, se escribe el ADR como aceptado y se despliega en el piloto; si no pasa, vuelve a la matriz con el siguiente candidato. Al final hay una revisión: ¿la necesidad sigue siendo real?* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/03-catalogo-tecnologico.html#03-diagrama-5))

El laboratorio muestra por qué los supuestos son lo importante. Cambia los pesos de los seis criterios y mira cómo cambia el ganador en cada dominio.

> **Laboratorio interactivo: Matriz de decisión: pondera los criterios y mira quién gana**
>
> Elige un dominio y mueve el peso de cada criterio (0 es «no me importa» y 5, «es decisivo»). Se recalcula el total ponderado de tres candidatos. Activa «Exigir licencia abierta» para ver la diferencia entre un criterio eliminatorio y uno ponderado. Los puntajes son inventados para el ejercicio: no evalúan a los proyectos reales.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/03-catalogo-tecnologico.html#03-lab-1

> **En la práctica.** **Los primeros ADR de la empresa ficticia.** En la semana 1 del plan, Valeria pidió dejar por escrito las primeras decisiones antes de instalar nada. Salieron cinco: usar el repositorio privado que la empresa ya pagaba (ADR-0001), tomar Keycloak delante del directorio existente como identidad de la plataforma (ADR-0002), LiteLLM como única puerta de modelos (ADR-0003), una bóveda de secretos para credenciales cortas, con OpenBao propuesto y Key Vault como alternativa (ADR-0004, aún en estado «propuesto»), y Docker Compose en el piloto, sin Kubernetes (ADR-0005). Irene objetó la cuarta decisión: preguntó cuánto costaba operar una bóveda propia frente a usar la existente. Rubén tomó la pregunta como tarea. La decisión no se cerró en la reunión y eso estuvo bien: el ADR dejó constancia de que estaba pendiente y de qué la resolvería.

## Lo que no se introduce sin necesidad demostrada: Kubernetes, inferencia propia, multiagentes, ajuste fino y portal propio

El catálogo también incluye piezas que entusiasman y que, en el arranque, casi nunca hacen falta. El diseño las deja fuera por defecto y las admite solo con **necesidad demostrada**: un problema medido, una alternativa más simple ya intentada, un dueño y un criterio de éxito. La regla protege contra el error contrario al de las licencias: no una pieza elegida mal, sino una pieza que no debió elegirse todavía.

| Pieza | Por qué tienta | Cuándo sí (señal medible) | Qué se usa mientras tanto |
|---|---|---|---|
| **Kubernetes** (*Kubernetes*, orquestador de contenedores) | Es el estándar para escalar | Muchos servicios con necesidades de escalado o disponibilidad que un SLO (*Service Level Objective*, la meta de confiabilidad de un servicio) exige y la forma simple ya no cubre | Un host o pocos con Docker Compose en el piloto, y respaldos probados |
| **Inferencia propia** (*self-hosting*, alojar los modelos) con vLLM | Control de datos y costo por token | Datos que no pueden salir de la empresa, o un volumen de tokens que supera el costo de GPU (la tarjeta gráfica que acelera los modelos) más operación (capítulo 5) | Modelos externos aprobados detrás de alias |
| **Multiagentes** | Se parece a un equipo humano | Una evaluación muestra que un agente con buenos skills no cubre la tarea y varios sí, con más calidad por el mismo costo | Un agente con skills y herramientas bien definidos |
| **Ajuste fino** (*fine-tuning*, reentrenar un modelo con datos propios) | Promete «un modelo que sabe de nosotros» | Los skills, el contexto y el conocimiento ya se agotaron y las evaluaciones siguen mostrando una brecha | Skills, recuperación de conocimiento y mejores evaluaciones |
| **Portal propio** | Una puerta de entrada de marca propia | Los empleados no encuentran lo que necesitan con el CLI (*command-line interface*, la herramienta de línea de comandos `empresa-ai`) y el catálogo existentes | El CLI corporativo, un portal existente como Backstage y una página de ayuda |
| **Memoria persistente y base vectorial independiente** | Agentes que «recuerdan» | Casos reales donde la ausencia de memoria causa fallos medibles, y alcance, dueño y borrado definidos | PostgreSQL con una extensión de vectores, y memoria solo por sesión |

Fíjate en que todas las filas tienen el mismo molde: una pieza costosa de operar, una alternativa simple que ya existe y una señal medible para pasar de la una a la otra. Esa señal es la que convierte una opinión («creo que necesitamos Kubernetes») en una decisión revisable («cuando pasemos de doce servicios, o cuando el SLO exija recuperación automática»). Y el disparador no es un número mágico: se escribe en el ADR y se revisa en cada fase de la hoja de ruta (capítulo 24).

> **Un caso real.** **Patrón ilustrativo, no un caso documentado.** Es frecuente ver equipos pequeños que montan un clúster de Kubernetes antes de tener su segundo servicio: pasan semanas en la red, el almacenamiento y las actualizaciones, y la primera versión útil llega meses después de lo que habría tardado en un solo servidor. Años más tarde, algunos de esos mismos equipos vuelven a hosts sencillos porque el costo de operar la orquestación superó el beneficio que nunca necesitaron. No es un argumento contra Kubernetes, que resuelve problemas reales de escala; es un argumento a favor de dejar escrita la señal que lo justifica.

El catálogo, entonces, funciona como un menú del que se pide poco y con razones. El siguiente capítulo parte de la primera pieza transversal del plano de trabajo: la identidad, con la que cada empleado entra a todo lo demás.

## El principio

**Cada pieza nueva entra por una decisión escrita y una necesidad demostrada.**

El catálogo ofrece más opciones de las que la plataforma necesita, y casi todas se solapan o cambian de licencia con el tiempo. Elegir bien es reutilizar lo que ya existe, comparar con criterios visibles, probar contra las versiones reales y dejar el porqué en un ADR. Lo que no tiene una necesidad medida, todavía no se instala.

## Pruébate

### Pruébate

- **¿En qué se diferencian el código abierto, el *open core* y el *source available*?**
  Respuesta: En el abierto, la licencia cumple la definición de la OSI (uso, modificación y redistribución con obligaciones según el tipo); el open core tiene un núcleo abierto y directorios con licencia comercial que activan funciones de pago; el source available publica el código pero la licencia limita algún uso, como ofrecerlo como servicio o competir con el titular.
- **¿Por qué un metadato de licencia «MIT» no basta para adoptar LiteLLM o Langfuse?**
  Respuesta: Porque son open core: el núcleo es MIT, pero hay directorios (`enterprise/`, `ee/`) bajo licencia comercial. Hay que revisar si las funciones necesarias, como SSO para cientos de personas, auditoría o roles, están en la parte abierta.
- **La empresa ficticia usa todo internamente. ¿Qué cláusulas de las licencias restringidas dejan de ser un problema y cuáles no?**
  Respuesta: Dejan de serlo las que prohíben ofrecer la pieza como servicio a terceros o competir con el titular. Siguen siendo un problema las funciones de pago (SSO, auditoría, roles) y las obligaciones del copyleft si se modifica y se redistribuye.
- **¿Qué se gana con una matriz de decisión y qué no se gana?**
  Respuesta: Se hacen visibles los criterios y los supuestos: pesos distintos dan ganadores distintos y se ve por qué. No se gana una verdad objetiva: los puntajes son juicios, y deben respaldarse con una prueba de concepto.
- **¿Por qué se elige una puerta principal por tipo de recurso?**
  Respuesta: Porque varias piezas del catálogo hacen funciones que se solapan (modelos, MCP, registro). Con dos puertas hacia lo mismo habría reglas repartidas y contradictorias, auditoría partida y clientes que pasan por una u otra según el día.
- **¿Qué debe tener una pieza como Kubernetes para entrar a la plataforma?**
  Respuesta: Una necesidad demostrada: un problema medido que la alternativa simple ya no resuelve, un dueño y un criterio de éxito, anotados en un ADR con la señal que dispara el cambio.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué algunas empresas prohíben por política el software AGPL aunque solo lo usen internamente, y qué razones jurídicas dan?
   Pista: busca «AGPL company policy internal use legal».
2. ¿Qué es SPDX y para qué sirve el identificador de licencia que aparece como `MIT` o `Apache-2.0`?
   Pista: busca «SPDX license identifier».
3. ¿Qué otros proyectos cambiaron de licencia en los últimos años (Elasticsearch, Redis) y qué bifurcaciones surgieron, como OpenSearch y Valkey, que están en este catálogo?
   Pista: busca «Elasticsearch Redis license change fork OpenSearch Valkey».
4. ¿Cómo se estima el factor camión de un proyecto a partir de su historial de cambios, y qué limitaciones tiene esa medida?
   Pista: busca «bus factor estimate git history open source».
5. ¿Qué es un acuerdo de licencia de colaborador (CLA) y por qué algunos proyectos de código abierto lo piden?
   Pista: busca «contributor license agreement CLA open source».

## Para saber más

### Para saber más

- [Architecture Decision Records](https://adr.github.io/) · plantillas y ejemplos del formato, en inglés
- [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) · el artículo original de Michael Nygard (2011), en inglés
- [Choose a License](https://choosealicense.com/) · guía sencilla para entender las licencias abiertas más usadas, en inglés
- [Open Source Initiative: licencias](https://opensource.org/licenses) · la lista de licencias aprobadas por la OSI, en inglés
- [LiteLLM: funciones empresariales](https://docs.litellm.ai/docs/enterprise) · qué incluye la versión abierta y qué requiere licencia, en inglés
