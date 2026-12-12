---
titulo: "Secretos, OAuth delegado y el broker de credenciales"
curso: "Plataforma agéntica empresarial"
posicion: "Capítulo 06 de 25"
url: https://aaramirez.github.io/plataforma-agentica-empresarial/06-credenciales-por-empleado.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Secretos, OAuth delegado y el broker de credenciales

*Un agente de código que lee un repositorio o un agente de atención que busca un ticket necesitan llegar a sistemas reales, y esos sistemas piden credenciales. La pregunta de este capítulo es quién las guarda, quién las presta y cómo se evita que una clave original termine pegada en un skill o en un portátil. Las respuestas: una bóveda, un broker de OAuth y credenciales cortas, individuales y revocables.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/06-credenciales-por-empleado.html.

## Los cuatro tipos de credencial: token de identidad, clave virtual, token de herramientas y credencial del proveedor

En los capítulos 4 y 5 aparecieron dos credenciales: el token de identidad (quién eres) y la clave virtual (qué modelos puedes pedir). Este capítulo agrega las dos que faltan, las de las herramientas, y pone las cuatro juntas, porque la mayoría de los errores de seguridad en una plataforma de IA nacen de confundirlas.

> **Imagínalo así.** Piensa en las llaves de un edificio de oficinas. Tu carné te identifica ante todas las puertas (el token de identidad). La tarjeta del estacionamiento te deja entrar solo allí, con un cupo mensual (la clave virtual). Para entrar a la sala de servidores, el guardia consulta su lista y te abre una vez (el token de herramientas). Y la llave maestra del edificio está guardada en la caja fuerte del administrador: nadie que trabaja en el edificio la ha visto nunca, ni debería. Esa llave maestra es la credencial del proveedor.

La tabla de la figura siguiente fija el vocabulario del resto del curso. La definición de cada una vive en el capítulo dueño, y aquí solo se comparan:

*Diagrama: **Las cuatro credenciales.** Una fila por credencial y, en columnas, quién la emite, quién la lleva, cuánto dura y para qué sirve. Las tres primeras viajan por el portátil del empleado, por eso son individuales, cortas o revocables. La cuarta, la credencial del proveedor, es la única que da acceso amplio: vive solo en la bóveda y el broker y nunca llega a un skill ni a un portátil. Palabras de la figura: la puerta MCP (*Model Context Protocol*, protocolo de contexto de modelo) es la de las herramientas de negocio; el refresco es el token de refresco (*refresh token*) de OAuth (*Open Authorization*, autorización abierta), una credencial que solo sirve para pedir tokens de acceso nuevos; `aud` es la audiencia (*audience*), el servicio para el que se emitió el token; el llavero (*keychain*) es el almacén seguro del sistema operativo; el broker (corredor) es el servicio que presta las credenciales, y se explica más abajo.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/06-credenciales-por-empleado.html#06-diagrama-1))

El **token de herramientas** (*tool access token*) es el que el cliente presenta a la puerta MCP, la puerta de las herramientas de negocio (capítulo 10). Es parecido al token de identidad, con una diferencia que importa: su audiencia (`aud`) es la puerta MCP, no la de modelos. Un token para una puerta no sirve en la otra, y la puerta que lo recibe debe rechazar los que no fueron emitidos para ella. La **credencial del proveedor** (*provider credential*) es la original: la clave de API de un proveedor de modelos, el token de servicio de un sistema, el secreto de un cliente OAuth. Es la que, si se filtra, abre todo. La regla de oro es una sola, la del patrón de este capítulo: **la credencial del proveedor no sale nunca de la bóveda y el broker**, y los skills, los agentes y los portátiles solo ven credenciales que cumplen tres condiciones a la vez: individuales (de una persona), cortas (vencen solas) y revocables (se pueden retirar sin tocar a nadie más).

Un **skill** (capítulo 9) es un archivo de instrucciones que viaja a miles de portátiles. Si una clave original está escrita en él, ya no es un secreto: es un dato público de la empresa, y quien tenga el skill la tiene. Por eso la regla no es «sé cuidadoso», sino «el diseño no permite que ocurra».

## La bóveda de secretos: Key Vault u OpenBao como ejemplos

Una **bóveda de secretos** (*secrets manager* o *vault*) es un servicio hecho para guardar credenciales: las cifra, controla quién puede leer cada una, anota cada lectura y permite rotarlas. No es una base de datos con otro nombre. Sus propiedades distintivas:

- **Acceso por identidad y política.** Cada lectura la autoriza una política (por ejemplo, «el servicio `litellm` puede leer `secret/platform/modelos/*`, nada más»).
- **Auditoría de cada lectura.** Se sabe quién leyó qué y cuándo, algo que un archivo `.env` nunca dirá.
- **Concesión con plazo** (*lease*) y revocación: un secreto puede entregarse con un vencimiento y retirarse antes.
- **Secretos dinámicos**: la bóveda crea credenciales temporales a pedido (por ejemplo, un usuario de base de datos que vive una hora).
- **Cifrado y rotación.**

En el mercado hay opciones gestionadas y de código abierto. **Azure Key Vault** (el servicio de Microsoft) es lo natural si la empresa ya vive en Azure. **OpenBao** es un proyecto de código abierto, con licencia MPL 2.0, mantenido bajo la Linux Foundation como una bifurcación (*fork*) de HashiCorp Vault, cuya licencia cambió en 2023 a una que ya no es de código abierto. **Infisical** es otra alternativa. Como siempre en este curso, se **reutiliza lo que la empresa ya tiene**: crear una bóveda nueva solo para la IA, teniendo otra en producción, es la clase de duplicación que el capítulo 3 llamó solapamiento.

Un ejemplo ilustrativo, con la sintaxis de OpenBao, de cómo se guarda la clave original de un proveedor y se permite leerla solo al servicio que la necesita. Es un diseño de ejemplo, no una instalación probada:

```
# Se guarda la clave original (la ejecuta el equipo de plataforma; nunca queda en un archivo ni en un historial)
bao kv put -mount=secret platform/modelos/proveedor-a api_key=@clave.txt
```

```
# policies/secrets/litellm.hcl: el servicio de la puerta de modelos solo puede leer sus claves
path "secret/data/platform/modelos/*" {
  capabilities = ["read"]
}
# no hay permiso para listar, escribir ni borrar; y ninguna otra ruta
```

La política es lo que importa: el servicio de la puerta de modelos lee sus claves; el broker lee las suyas; **ningún cliente ni skill tiene política alguna**. Y los administradores humanos no leen las credenciales en uso: las rotan, que no es lo mismo que mirarlas.

## Tres estrategias: OAuth delegado, credencial de servicio restringida y clave individual guardada en el centro

Cuando una herramienta necesita llegar a un sistema externo (un repositorio, un sistema de tickets, un CRM), hay tres maneras de conseguir la credencial, y la elección depende del sistema, no del gusto.

**OAuth delegado** (*delegated OAuth*). La persona autoriza una vez, en la pantalla del propio sistema, que la plataforma actúe en su nombre con un alcance limitado. El sistema emite un token que representa a esa persona, y toda llamada ocurre con sus permisos reales. Es la estrategia preferida para **recursos personales**: correo, calendario, repositorios, tickets. Preserva los permisos originales (Adrián solo ve el código que ya podía ver) y se revoca retirando la conexión.

**Credencial de servicio restringida** (*restricted service credential*). Una cuenta técnica, de solo lectura y con el alcance mínimo, que la plataforma usa para todos. Sirve para **recursos compartidos**: la base de conocimiento, un catálogo, un sistema de facturación que solo ofrece claves de servicio. Tiene un precio: el sistema externo ya no sabe quién pidió, y los permisos por persona los reproduce la puerta con políticas (capítulo 10). Si esa política falla, el servicio muestra a todos lo que ve el servicio.

**Clave individual guardada en el centro** (*centrally stored per-user key*). Algunos sistemas no ofrecen OAuth y exigen una clave de API por usuario. La clave de cada persona vive en la bóveda, nunca en su portátil, y el broker la usa por ella. Preserva los permisos, pero la clave no vence sola, de modo que exige disciplina de rotación y de baja.

*Diagrama: **Tres estrategias, cuatro preguntas.** Cada columna responde: de quién son los permisos, en qué sistemas se usa, qué se expone si la credencial se filtra y cómo se revoca. No hay una ganadora universal: OAuth delegado cuando el sistema lo ofrece y los permisos son personales, servicio restringido para lo compartido, y la clave individual guardada en el centro cuando es lo único que el sistema permite.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/06-credenciales-por-empleado.html#06-diagrama-2))

Una regla práctica para elegir: primero, ¿los permisos del recurso dependen de la persona? Si sí y hay OAuth, delegado. Si sí y no hay OAuth, clave individual. Si no (es un recurso compartido), servicio. Y una prohibición: **nunca se usa una cuenta compartida con permisos amplios para «ahorrarse» los permisos originales**. Es el error más frecuente y se trata más abajo.

> **Laboratorio interactivo: Delegado o de servicio: elige la estrategia para cinco sistemas**
>
> Elige la estrategia para cada sistema y mira qué permisos originales se preservan, qué se expone si la credencial se filtra y qué estrategias el sistema ni siquiera permite. Después aplica la recomendada y compara con tu elección.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/06-credenciales-por-empleado.html#06-lab-1

## El broker de OAuth (Nango como ejemplo): consentimiento, renovación, revocación y conexiones por usuario

Hacer OAuth delegado bien, para cada sistema, es trabajo repetitivo y delicado: pantallas de consentimiento, intercambio de códigos, guardar tokens de refresco, renovar los de acceso antes de que venzan, manejar errores y revocaciones. Cada proveedor lo hace distinto. Un **broker de credenciales** (*credential broker* o *OAuth broker*) es el servicio que hace todo eso una sola vez para todos los sistemas, para que las herramientas no tengan que saberlo.

El ejemplo de este curso es **Nango**, un proyecto que ofrece autenticación gestionada para cientos de APIs: guía el consentimiento, guarda los tokens, los renueva y puede hacer las llamadas autenticadas por cuenta del que lo usa. Sobre su licencia conviene ser preciso: Nango usa la **Elastic License 2.0**, una licencia de código fuente disponible (*source available*) que permite usarlo y modificarlo pero no es de código abierto en el sentido de la OSI (*Open Source Initiative*, la organización que define qué licencias son de código abierto), y su documentación indica que la versión autoalojada tiene un conjunto de funciones limitado frente a la nube de pago. Es exactamente el tipo de punto que la lista de revisión de licencias del capítulo 3 captura. La alternativa es una integración propia sobre cada proveedor, más trabajo y más superficie de error, o un broker que la propia puerta MCP incluya.

Lo que un broker administra son **conexiones** (*connections*): una por persona y por sistema. Una conexión sabe quién la autorizó, con qué alcance y cuándo; el token de refresco vive cifrado en su almacén, protegido con una clave de la bóveda. Un registro ilustrativo (los nombres de los campos son propios del ejemplo):

```
{
  "conexion": "cbastidas:tickets",
  "persona": "cbastidas",
  "sistema": "tickets",
  "alcance": ["tickets:read"],
  "consentimiento": "2026-12-03T14:22:10Z",
  "estado": "activa",
  "refresco": "(cifrado; no se muestra)"
}
```

Cuatro funciones que se dan por el broker y no por el skill:

- **Consentimiento**: la persona aprueba, en la pantalla del propio sistema, qué alcance se le da a la plataforma. Es evidencia y es un derecho: puede retirarlo.
- **Renovación**: el token de acceso dura minutos y el broker lo renueva con el refresco, sin que la persona vuelva a intervenir.
- **Revocación**: al retirar una conexión, el broker avisa al sistema externo para que invalide el refresco. En la baja de Horacio (capítulo 4), este es el paso 4.
- **Aislamiento**: la conexión de Celia solo puede usarse cuando Celia pide la herramienta, y el broker no sabe usarla para otra persona.

## El flujo: autenticar, autorizar, resolver la credencial, ejecutar, auditar y devolver

Ahora se puede ver una llamada completa a una herramienta: Celia Bastidas, supervisora del centro de atención, le pide al agente de atención que busque los tickets abiertos de un cliente.

*Diagrama: **Una llamada a una herramienta, de punta a punta.** ① El cliente llama a la puerta MCP con el token de herramientas de Celia. ② La puerta valida el token y le pregunta a la política si esa persona puede usar `ticket_search`. ③ La política responde que sí. ④ La puerta le pide al broker acceso para Celia al sistema de tickets. ⑤ El broker lee el token de refresco de su conexión en la bóveda. ⑥ Con él obtiene un token de acceso de 60 segundos y llama al sistema. ⑦ El sistema responde al broker, ⑧ el broker devuelve solo el resultado a la puerta y ⑨ la puerta al cliente. Cada paso se audita.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/06-credenciales-por-empleado.html#06-diagrama-3))

El flujo tiene seis verbos, siempre en este orden: **autenticar** (¿quién llama, con qué token válido?), **autorizar** (¿puede esa persona usar esa herramienta en este contexto?), **resolver la credencial** (¿cuál es la conexión de esa persona con ese sistema?), **ejecutar** (la llamada, con un token corto), **auditar** (quién, qué herramienta, qué política decidió y con qué resultado) y **devolver** (solo el resultado). Si se salta uno, se nota: sin el segundo, cualquier persona autenticada usa cualquier herramienta; sin el tercero, se tiene que usar una cuenta compartida; sin el quinto, nadie puede responder qué pasó el martes.

Dos propiedades de este diseño merecen nombre. La primera, **el cliente nunca ve una credencial del proveedor**: lo que recibe es el resultado. La segunda, **la autorización ocurre antes de resolver la credencial**: una persona sin permiso para la herramienta no llega ni a tocar la bóveda, y por eso un fallo de la política no se convierte en una fuga de secretos.

> **Laboratorio interactivo: El broker por dentro: cada credencial que se resuelve y cuál nunca sale**
>
> Elige quién pide y qué herramienta, y avanza paso a paso. La tabla muestra dónde está cada credencial en cada paso: en qué ubicación se usa y cuál nunca llega al portátil. Prueba con Horacio, que ya se dio de baja, y activa el modo inseguro para ver lo que pasa cuando el skill trae la clave original.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/06-credenciales-por-empleado.html#06-lab-2

## Errores que se evitan: tokens con audiencia equivocada y cuentas compartidas que saltan permisos

**Error 1: reenviar el token del usuario a otro servicio (token passthrough).** Es tentador: la puerta MCP recibe el token de Celia y, en lugar de usar el broker, lo copia a la API del sistema externo. Falla por tres motivos: el token fue emitido para otra audiencia, así que el sistema externo debería rechazarlo; si lo acepta, la puerta pierde sus propios controles (límites, auditoría, validación) porque el cliente ya puede hablar con la API directamente; y los registros del sistema externo muestran a alguien distinto de quien realmente llamó. La especificación de MCP lo dice en términos explícitos: sus servidores no deben aceptar tokens que no fueron emitidos para ellos, y el reenvío de tokens (*token passthrough*) está prohibido. La regla práctica es la comprobación del capítulo 4: **cada servicio valida que la audiencia sea la suya y emite su propia credencial hacia el siguiente**, nunca reenvía la que recibió.

**Error 2: la cuenta compartida que se salta los permisos.** El sistema de facturación solo ofrece una clave de servicio; alguien la crea con permisos de administrador porque «así no falla nada», y la usa para todas las herramientas. Resultado: cualquiera que logre una llamada a la herramienta ve las facturas de todos los clientes, aunque en el sistema original no tuviera permiso. Es el problema clásico del **delegado confundido** (*confused deputy*): un intermediario con más poder que quien le pide algo, que actúa sin comprobar que esa persona podía pedirlo. La defensa es de dos capas: una credencial de servicio con el alcance mínimo (solo `facturas:leer`) y una política de la puerta que decide, por persona, quién puede usar esa herramienta y con qué argumentos (capítulo 10).

**Error 3: alcances de más.** Pedir `*` o `all` al consentir «por si acaso» amplía lo que daña un token robado. Se piden los alcances mínimos y, si una operación necesita más, se pide después y a su momento, no por adelantado.

**Error 4: secretos en los registros.** Un token impreso en un registro de depuración es un token filtrado. Los registros guardan identificadores (la conexión `cbastidas:tickets`), no valores.

> **Un caso real.** Cuando un operador FTTH (*fiber to the home*, fibra hasta el hogar) de la región conecta su sistema de tickets a un asistente de IA con una única cuenta técnica de permisos amplios, «para probar rápido», aparece un riesgo típico: un supervisor de una zona pide el resumen de un caso y el asistente le muestra datos de otra zona. El sistema de tickets sí tenía esa restricción por persona, pero la cuenta técnica la saltaba. Nadie atacó nada; el diseño reemplazó los permisos de la persona por los de una cuenta que veía todo. La corrección habitual es pasar a autorización delegada por persona y dejar la cuenta técnica solo para tareas sin datos de clientes. Es la razón por la que este capítulo prefiere delegado donde el sistema lo permite.

## Rotación, expiración y aislamiento

Las credenciales envejecen y se filtran por accidentes ordinarios: un archivo en el repositorio equivocado, un portátil perdido, un empleado que se va. Tres hábitos de diseño reducen el daño:

- **Rotación** (*rotation*): cambiar una credencial por otra nueva con un calendario, sin esperar a un incidente. La clave de un proveedor puede rotarse cada 90 días, las virtuales de modelos con la ventana que defina la plataforma, y la maestra de la puerta con más cuidado todavía. La forma de rotar sin cortar el servicio es siempre la misma: **solapamiento**. Se crea la nueva con la vieja aún válida, se cambian los consumidores, se verifica que nadie use la vieja y recién entonces se retira. El skill operativo completo está en el capítulo 14.
- **Expiración** (*expiration*): todo lo que circula en el portátil tiene fecha de vencimiento: tokens de minutos, claves virtuales de meses, nada eterno. La vida corta del token de acceso es la razón por la que robarlo vale poco.
- **Aislamiento** (*isolation*): una conexión por persona y sistema, entornos separados (desarrollo, pruebas y producción tienen cada uno su bóveda o su ruta, con credenciales distintas, capítulo 19) y una política de la bóveda que da a cada servicio solo lo suyo. Si se compromete el servicio de tickets de pruebas, la credencial de producción no se ve afectada.

*Diagrama: **Dónde vive cada credencial.** Cuatro zonas, de izquierda a derecha: el portátil del empleado, las puertas y el broker, la bóveda y el sistema externo. En el portátil solo hay credenciales individuales, cortas o revocables. La credencial original del proveedor, la que daría acceso amplio, no cruza hacia la izquierda: el recuadro punteado del portátil lo recuerda. Lo que se pierde o se copia del portátil, por lo tanto, nunca es la llave maestra.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/06-credenciales-por-empleado.html#06-diagrama-4))

*Diagrama: **Rotación sin corte.** Cinco etapas de izquierda a derecha. La clave nueva B se crea mientras la A sigue válida, los consumidores cambian gradualmente de A a B, se verifica que nadie use A y solo entonces se retira. En el solapamiento valen las dos, y eso es lo que evita que el servicio se corte.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/06-credenciales-por-empleado.html#06-diagrama-5))

## Práctica: un broker de juguete con una bóveda y una API simuladas

### Práctica (en la terminal): Un broker en Python: qué ve el cliente, qué guarda la bóveda y qué pasa al revocar

Vas a correr un programa de Python sin bibliotecas externas que simula una bóveda, un broker, un sistema externo y una política, todo en memoria, y ejecuta ocho pruebas: una llamada correcta, una persona sin permiso, un skill que intenta leer la bóveda, un token reenviado a otra audiencia, uno vencido, y una revocación. No usa red ni claves reales. Necesitas Python 3.8 o más reciente. Guarda este programa como `broker.py`:

```
"""Un broker de credenciales de juguete: la clave original se queda en la bóveda y al cliente solo le llega el resultado.

Simula la bóveda, el broker, una API externa y la puerta de herramientas, todo en memoria y sin red.
Uso: python broker.py
"""
import secrets
import sys

sys.stdout.reconfigure(encoding="utf-8")

AHORA = [1000.0]   # reloj simulado, en segundos: así «pasa el tiempo» sin esperar

class Boveda:
    """Guarda las credenciales originales. Solo el broker puede leerlas."""

    def __init__(self):
        self._secretos = {}

    def guardar(self, ruta, valor):
        self._secretos[ruta] = valor

    def leer(self, ruta, quien):
        if quien != "broker":
            raise PermissionError(f"la bóveda no le entrega «{ruta}» a {quien}")
        return self._secretos[ruta]

    def borrar(self, ruta):
        self._secretos.pop(ruta, None)

class SistemaExterno:
    """Una API que reconoce credenciales de refresco y emite tokens de acceso de 60 segundos para una audiencia."""

    def __init__(self, nombre):
        self.nombre, self.refresco_validos, self.tokens = nombre, set(), {}

    def consentir(self, persona):                       # la persona aprueba el acceso en pantalla
        refresco = "rt-" + secrets.token_hex(6)
        self.refresco_validos.add(refresco)
        return refresco

    def emitir_token(self, refresco, persona):
        if refresco not in self.refresco_validos:
            raise PermissionError("el proveedor rechazó el refresco: fue revocado")
        token = "at-" + secrets.token_hex(6)
        self.tokens[token] = (persona, self.nombre, AHORA[0] + 60)
        return token

    def revocar(self, refresco):
        self.refresco_validos.discard(refresco)

    def llamar(self, token, audiencia_esperada):
        persona, aud, vence = self.tokens.get(token, (None, None, 0))
        if persona is None:
            raise PermissionError("token desconocido")
        if aud != audiencia_esperada:
            raise PermissionError(f"audiencia equivocada: el token es para «{aud}»")
        if vence <= AHORA[0]:
            raise PermissionError("token de acceso vencido")
        return f"datos de {self.nombre} visibles para {persona}"

class Broker:
    def __init__(self, boveda):
        self.boveda, self.conexiones, self.auditoria = boveda, {}, []

    def conectar(self, persona, sistema):               # consentimiento: nace una conexión por persona y sistema
        refresco = sistema.consentir(persona)
        ruta = f"broker/{sistema.nombre}/{persona}"
        self.boveda.guardar(ruta, refresco)
        self.conexiones[(persona, sistema.nombre)] = (ruta, sistema)

    def desconectar(self, persona, sistema_nombre):      # revocación: el proveedor, la bóveda y el broker olvidan la conexión
        ruta, sistema = self.conexiones.pop((persona, sistema_nombre))
        sistema.revocar(self.boveda.leer(ruta, quien="broker"))
        self.boveda.borrar(ruta)

    def ejecutar(self, persona, herramienta, sistema_nombre, permisos):
        evento = {"quien": persona, "herramienta": herramienta, "t": AHORA[0]}
        try:
            if herramienta not in permisos.get(persona, []):                        # 2. autorizar
                raise PermissionError("la política no permite esta herramienta a esta persona")
            if (persona, sistema_nombre) not in self.conexiones:
                raise PermissionError("no hay una conexión de esta persona con este sistema: debe dar su consentimiento")
            ruta, sistema = self.conexiones[(persona, sistema_nombre)]               # 3. resolver la credencial
            refresco = self.boveda.leer(ruta, quien="broker")
            token = sistema.emitir_token(refresco, persona)                          # credencial corta
            resultado = sistema.llamar(token, audiencia_esperada=sistema_nombre)     # 4. ejecutar
            evento["resultado"] = "ok"
            return resultado
        except (PermissionError, KeyError) as error:
            evento["resultado"] = f"rechazado: {error}"
            raise PermissionError(str(error))
        finally:
            self.auditoria.append(evento)                                            # 5. auditar siempre

boveda = Boveda()
tickets = SistemaExterno("tickets")
broker = Broker(boveda)
permisos = {"cbastidas": ["ticket_search"], "acuellar": ["repository_read"]}
broker.conectar("cbastidas", tickets)

def intento(titulo, f):
    try:
        print(f"{titulo}\n   -> {f()}")
    except PermissionError as error:
        print(f"{titulo}\n   -> RECHAZADO: {error}")

print("== Lo que ve el cliente es solo el resultado, nunca una credencial ==")
intento("1. Celia pide ticket_search", lambda: broker.ejecutar("cbastidas", "ticket_search", "tickets", permisos))
intento("2. Adrián pide ticket_search (la política no se lo da)", lambda: broker.ejecutar("acuellar", "ticket_search", "tickets", permisos))
intento("3. Un skill intenta leer la credencial directamente de la bóveda", lambda: boveda.leer("broker/tickets/cbastidas", quien="skill"))

print("\n== El token de acceso solo vale 60 segundos y solo para su audiencia ==")
token = tickets.emitir_token(boveda.leer("broker/tickets/cbastidas", "broker"), "cbastidas")
intento("4. Usar el token en el sistema correcto", lambda: tickets.llamar(token, "tickets"))
intento("5. Reenviar ese token a otro sistema (audiencia equivocada)", lambda: tickets.llamar(token, "facturacion"))
AHORA[0] += 61
intento("6. Usarlo 61 segundos después", lambda: tickets.llamar(token, "tickets"))

print("\n== Revocación: Celia retira su consentimiento (o su baja borra la conexión) ==")
refresco_viejo = boveda.leer("broker/tickets/cbastidas", "broker")
broker.desconectar("cbastidas", "tickets")
intento("7. Celia vuelve a pedir ticket_search", lambda: broker.ejecutar("cbastidas", "ticket_search", "tickets", permisos))
intento("8. Alguien conserva el refresco viejo e intenta pedir un token", lambda: tickets.emitir_token(refresco_viejo, "cbastidas"))

print("\n== Auditoría (lo que se conserva) ==")
for e in broker.auditoria:
    print("  ", e)
```

Córrelo:

```
# Windows
python broker.py

# macOS y Linux
python3 broker.py
```

**Qué observar:** los casos 1 y 4 funcionan; los demás cuentan cada control. El 2 cae en la política (paso «autorizar»): Adrián nunca llega a la bóveda. El 3 es el skill intentando leer la credencial: la bóveda se la niega porque solo el broker tiene permiso. El 5 es el reenvío a otra audiencia, que el sistema rechaza, y el 6 muestra la vida corta del token. Tras la revocación, el 7 falla en el broker y el 8 en el sistema externo: aunque alguien hubiera copiado el refresco viejo, el proveedor ya lo invalidó. En la auditoría quedan tanto los accesos como los rechazos, con quién, qué y cuándo. Cambia el `+= 61` por `+= 30` y vuelve a correr: el caso 6 pasa, porque todavía no venció. Lo que este juguete no tiene, y un broker real sí, es cifrado, red, renovación automática y pantallas de consentimiento.

## El principio

**La clave original vive en la bóveda; lo que circula es una credencial corta, individual y revocable.** Con eso se cierra la parte de acceso del curso: cada empleado entra con una identidad verificada (capítulo 4), pide modelos con una clave virtual (capítulo 5) y usa herramientas con credenciales que nunca son la original (este capítulo). En el capítulo 7 se ve el otro lado de la pantalla: los clientes que el empleado usa y cómo reciben todo esto.

## Pruébate

### Pruébate

- **¿Cuáles son los cuatro tipos de credencial de la plataforma y cuál nunca debe llegar a un portátil?**
  Respuesta: Token de identidad, clave virtual, token de herramientas y credencial del proveedor. La que nunca debe llegar a un portátil ni a un skill es la credencial del proveedor.
- **¿Por qué una clave pegada en un skill deja de ser un secreto?**
  Respuesta: Porque el skill viaja a todos los portátiles que lo instalan y cualquiera puede leerlo y copiarlo: la clave pasa a ser un dato conocido por todos los que tienen el skill.
- **Un sistema externo ofrece OAuth y los permisos dependen de cada persona. ¿Qué estrategia conviene y qué se preserva?**
  Respuesta: OAuth delegado: la persona consiente una vez y toda llamada ocurre con sus permisos reales en el sistema; se preservan sus permisos originales y la revocación se hace retirando la conexión.
- **¿Por qué la autorización se hace antes de resolver la credencial en el flujo del broker?**
  Respuesta: Porque así una persona sin permiso para la herramienta ni siquiera llega a tocar la bóveda; un error de la política no se convierte en una fuga de secretos.
- **¿Qué es el reenvío de tokens (*token passthrough*) y por qué está prohibido en MCP?**
  Respuesta: Es aceptar un token que no fue emitido para el servicio y reenviarlo a otra API. Rompe los controles de la puerta, dificulta la auditoría (el sistema externo ve a otro) y deja que un token robado sirva en varios servicios.
- **¿Cómo se rota una credencial sin cortar el servicio?**
  Respuesta: Con solapamiento: se crea la nueva mientras la vieja sigue válida, se cambian los consumidores, se verifica que nadie use la vieja y entonces se retira.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿En qué sistema describió Norm Hardy el delegado confundido (*confused deputy*) en 1988 y qué solución propuso entonces para ese caso?
   Pista: busca «The Confused Deputy Norm Hardy 1988».
2. ¿Qué diferencia hay entre un token de refresco de rotación única (*refresh token rotation*) y uno reutilizable?
   Pista: busca «OAuth refresh token rotation reuse detection».
3. Un servicio recibió un secreto dinámico con una concesión (*lease*) de una hora y necesita seguir trabajando. ¿Qué significa renovarla y qué límite máximo de vida suele tener?
   Pista: busca «Vault lease renewal max TTL».
4. ¿Qué es OAuth 2.0 Token Exchange ([RFC 8693](https://www.rfc-editor.org/rfc/rfc8693)) y cómo evita reenviar el token de una persona a otro servicio?
   Pista: busca «[RFC 8693](https://www.rfc-editor.org/rfc/rfc8693) token exchange audience».
5. ¿Cómo evitan los sistemas de gestión de secretos que un secreto aparezca en un repositorio de código?
   Pista: busca «secret scanning pre-commit gitleaks».

## Para saber más

### Para saber más

- [MCP: prácticas de seguridad](https://modelcontextprotocol.io/specification/2025-06-18/basic/security_best_practices) · el delegado confundido y la prohibición del reenvío de tokens, en inglés
- [OpenBao](https://openbao.org/) · la bóveda de secretos de código abierto usada como ejemplo, en inglés
- [Nango](https://github.com/NangoHQ/nango) · el broker de OAuth usado como ejemplo, con su licencia, en inglés
- [RFC 9700: buenas prácticas de seguridad de OAuth 2.0](https://www.rfc-editor.org/rfc/rfc9700) · lo que se debe y no se debe hacer con tokens, en inglés
