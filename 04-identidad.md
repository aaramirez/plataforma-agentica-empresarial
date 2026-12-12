---
titulo: "Identidad corporativa, SSO y el ciclo de vida del empleado"
curso: "Plataforma agéntica empresarial"
posicion: "Capítulo 04 de 25"
url: https://aaramirez.github.io/plataforma-agentica-empresarial/04-identidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Identidad corporativa, SSO y el ciclo de vida del empleado

*Antes de que un empleado reciba un modelo, una herramienta o un agente, la plataforma tiene que saber quién es. Este capítulo sigue el inicio de sesión único con OpenID Connect, lee un token por dentro, convierte grupos corporativos en capacidades y recorre dos días de la vida de un empleado: el alta de Adrián Cuéllar y la baja de Horacio Benítez.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/04-identidad.html.

## El proveedor de identidad: Entra ID existente o Keycloak como ejemplos

En el capítulo 1 viste el primer hito de la plataforma: un empleado entra, recibe modelos, trabaja y deja auditoría. Todo eso depende de una palabra, «entra». Cuando Adrián Cuéllar, desarrollador de backend del grupo piloto, abre su terminal y escribe `empresa-ai login`, la plataforma necesita responder tres preguntas antes de hacer cualquier otra cosa: quién es, a qué grupos pertenece y si su cuenta sigue activa. Esa entrada es el **inicio de sesión único** (*single sign-on*, SSO): la persona se autentica una vez con su identidad corporativa y los demás sistemas confían en esa prueba, sin pedirle otra contraseña.

> **Imagínalo así.** Piensa en la recepción de un edificio de oficinas. Quien llega muestra su cédula una sola vez, el guardia la compara con la lista de empleados y le entrega un carné con foto y fecha de vencimiento. Después, cada puerta del edificio (el ascensor, el piso de finanzas, la sala de servidores) no vuelve a pedir la cédula: mira el carné y consulta si el dueño tiene permiso para esa puerta. Si el empleado renuncia, recepción desactiva su ficha. Los carnés ya entregados siguen funcionando hasta que vencen, por eso tienen fecha corta.

Esa recepción tiene nombre técnico: **proveedor de identidad** (*identity provider*, IdP), el sistema que guarda las personas de la empresa, verifica sus credenciales y entrega las pruebas de identidad que usan los demás sistemas. La mayoría de las empresas ya tiene uno. Si la empresa usa Microsoft 365, el proveedor es **Entra ID** (el servicio de directorio de Microsoft, antes llamado Azure Active Directory). Si no tiene uno o prefiere código abierto, existe **Keycloak**, un proyecto de gestión de identidad y acceso con licencia Apache 2.0, que se instala por cuenta propia. Otras alternativas del mercado son authentik, Okta o Google Workspace. Son ejemplos, no recomendaciones.

La regla del capítulo 3 aplica aquí sin excepciones: **se reutiliza el proveedor que ya existe**. Un empleado no debe tener una cuenta nueva solo para la IA, porque entonces las altas y bajas dejarían de coincidir con las de recursos humanos y aparecerían cuentas huérfanas, las que siguen activas cuando su dueño ya se fue. En este curso la empresa ficticia usa Keycloak, con el reino (*realm*, la unidad de usuarios y configuración) `empresa`, que vive en `https://sso.empresa.ejemplo/realms/empresa`. Los nombres de las piezas cambian de un producto a otro, la forma de trabajar es la misma.

El proveedor de identidad cumple tres tareas, y conviene no mezclarlas:

1. **Autenticar** (*authentication*): comprobar que la persona es quien dice ser, con contraseña y un segundo factor (*multi-factor authentication*, MFA).
2. **Describir**: entregar datos de la persona (identificador, correo, grupos) en un formato que otros sistemas puedan comprobar.
3. **Gobernar el ciclo de vida**: crear, cambiar y deshabilitar cuentas, de forma que un cambio llegue a todos los sistemas conectados.

Lo que el proveedor **no** hace es decidir qué modelo puede usar Adrián ni cuánto puede gastar: eso lo decide cada puerta de la plataforma, a partir de lo que el proveedor afirma. Esa separación (el IdP dice quién es; la plataforma decide qué puede hacer) es la regla de este capítulo.

## OAuth 2.0 y OpenID Connect en un diagrama de flujo

Hay dos estándares con nombres parecidos que resuelven problemas distintos.

**OAuth 2.0** (*Open Authorization*, autorización abierta; especificado en la [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749); una RFC, *Request for Comments*, es uno de los documentos que definen los estándares de Internet) resuelve la **autorización delegada**: permitir que una aplicación actúe en nombre de una persona sin conocer su contraseña. Su resultado es un **token de acceso** (*access token*), una credencial con alcance y vencimiento. **OpenID Connect** (OIDC) es una capa sobre OAuth 2.0 que resuelve la **autenticación**: además del token de acceso, entrega un **token de identidad** (*ID token*) que dice quién se autenticó, cuándo y cómo. Dicho corto: OAuth responde «¿qué puede hacer esta aplicación?» y OIDC responde «¿quién es esta persona?».

El recorrido que usan los clientes de línea de comandos y de escritorio es el **flujo de código de autorización con PKCE** (*authorization code flow with Proof Key for Code Exchange*, pronunciado «pixi»). El nombre suena denso, pero la idea cabe en una frase: el cliente nunca ve la contraseña y recibe primero un código de un solo uso que solo puede cambiar por tokens quien lo pidió.

*Diagrama: **Inicio de sesión con OpenID Connect, paso a paso.** Cuatro participantes de izquierda a derecha: el empleado, el cliente (`empresa-ai` u OpenCode), el proveedor de identidad y la puerta MCP. Los pasos ① a ⑥ son el inicio de sesión: el cliente manda al empleado al proveedor (②), el empleado se autentica allí (③), el proveedor devuelve un código de un solo uso (④) y el cliente lo cambia por tokens (⑤⑥). Los pasos ⑦ a ⑨ son el uso: cada llamada a la puerta MCP lleva el token de acceso y la puerta lo valida sola, con las claves públicas que guardó en caché (⑧). La puerta de modelos no recibe este token: recibe la clave virtual que el cliente obtiene después del login (capítulo 5). El tiempo corre hacia abajo.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/04-identidad.html#04-diagrama-1))

Mira qué viaja por cada canal. En ② el cliente envía tres datos nuevos: un **verificador** (*code verifier*), un número aleatorio que se queda guardado en el cliente; su **desafío** (*code challenge*), el hash del verificador; y un **estado** (*state*), otro valor aleatorio que identifica este intento. En ④ el proveedor devuelve el código y el mismo estado por el navegador, un canal que puede ser observado. En ⑤ el cliente presenta el código **y el verificador** por una conexión directa; el proveedor calcula el hash del verificador y lo compara con el desafío de ②. Un atacante que roba el código en el paso ④ no puede cambiarlo por tokens, porque no conoce el verificador. Y si alguien intenta inyectar un código ajeno, el estado no coincide y el cliente lo descarta.

Los endpoints de Keycloak para este flujo siguen un patrón fijo, que cualquier proveedor compatible publica en su **documento de descubrimiento** (*discovery document*), un JSON en `/.well-known/openid-configuration`:

```
https://sso.empresa.ejemplo/realms/empresa/.well-known/openid-configuration
  authorization_endpoint -> .../protocol/openid-connect/auth
  token_endpoint         -> .../protocol/openid-connect/token
  jwks_uri               -> .../protocol/openid-connect/certs
```

> **Laboratorio interactivo: El flujo de OpenID Connect en cámara lenta**
>
> Avanza paso a paso por los nueve mensajes del inicio de sesión y mira qué comprueba cada parte. Después elige algo que sale mal (una URL de retorno falsa, un código robado, un token de otro servicio) y mira en qué paso se detiene el flujo y qué control lo detuvo.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/04-identidad.html#04-lab-1

## El token de identidad: emisor, audiencia, expiración y por qué se valida cada uno

El token que el proveedor entrega es un **JWT** (*JSON Web Token*, [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519), se pronuncia «jot» en inglés): tres partes codificadas en Base64URL (una forma de escribir bytes como texto seguro para direcciones web) y separadas por puntos. La primera es la **cabecera**, que dice con qué algoritmo y con qué clave se firmó: `RS256` firma con un par de claves, una privada que solo tiene el emisor y una pública que cualquiera puede usar para verificar, y `HS256` firma con una sola clave compartida, la de juguete de la práctica. La segunda es el **cuerpo**, una lista de afirmaciones (*claims*) sobre la persona. La tercera es la **firma**, que el emisor calcula con su clave privada sobre las dos primeras.

*Diagrama: **Un JWT por dentro.** Arriba, el token completo como lo ve la red: tres bloques separados por puntos. Debajo de cada uno, lo que contiene: la cabecera con el algoritmo `RS256` y el identificador de la clave (`kid`); el cuerpo con los campos que importan a la plataforma (`iss`, `sub`, `aud`, `exp`, `preferred_username`, `groups`); y la firma. En la fila de abajo, las cuatro comprobaciones que hace quien recibe el token, cada una con el dato que mira y las flechas que salen de la parte del token que la alimenta.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/04-identidad.html#04-diagrama-2))

Un detalle que sorprende al principio: **un JWT no está cifrado**. Cualquiera que lo tenga puede leer su cuerpo, porque Base64URL es una codificación, no un secreto. Lo que lo protege es la firma, que impide **alterarlo** sin que se note. Por eso no se pone en un JWT nada que deba ser confidencial.

Los campos del cuerpo que la plataforma necesita:

| Campo | Qué significa | Ejemplo |
|---|---|---|
| `iss` (*issuer*, emisor) | Quién firmó el token | `https://sso.empresa.ejemplo/realms/empresa` |
| `sub` (*subject*, sujeto) | Identificador estable de la persona; no cambia aunque cambie su correo | `f1c2…acue` |
| `aud` (*audience*, audiencia) | Para quién se emitió el token | `mcp-gateway` |
| `exp` (*expiration*, expiración) | Instante en que deja de valer, en segundos desde 1970 | `1797105061` |
| `iat` (*issued at*) | Instante en que se emitió | `1797104761` |
| `preferred_username` | Usuario corporativo, para mostrar y para auditar | `acuellar` |
| `groups` | Grupos corporativos a los que pertenece | `["grp-ai-piloto"]` |

Quien recibe un token (la puerta MCP, la de administración o cualquier servicio que lo acepte) hace cuatro comprobaciones, y ninguna es opcional:

1. **La firma.** Se verifica con la clave pública del emisor, que se descarga del `jwks_uri` (*JSON Web Key Set*, el conjunto de claves públicas) y se guarda en caché. El `kid` de la cabecera dice cuál de ellas usar. Una buena práctica es fijar de antemano los algoritmos aceptados (por ejemplo, solo `RS256`): hubo ataques históricos contra bibliotecas que aceptaban lo que el propio token declarara, incluso «ninguna firma».
2. **El emisor.** `iss` debe ser exactamente el proveedor esperado. Un token válido de otro proveedor, quizá de un entorno de pruebas o de otro cliente, no entra.
3. **La audiencia.** `aud` debe nombrar al servicio que lo recibe. Esta comprobación evita la confusión más común: un token emitido para la puerta MCP de negocio no debe servir en la puerta MCP de administración. El capítulo 6 muestra qué pasa cuando un servicio reenvía tokens a audiencias que no corresponden.
4. **La expiración.** `exp` debe estar en el futuro. Los tokens de acceso duran minutos, a propósito: si alguien roba uno, vale poco tiempo.

Como la validación es local, **no hay llamada al proveedor en cada petición**: eso hace al sistema rápido y le permite seguir funcionando si el proveedor tarda un poco. Tiene un costo que el resto del capítulo no pierde de vista: un token ya emitido sigue siendo válido hasta que vence, aunque la persona ya no trabaje en la empresa.

También conviene distinguir los tres tokens que entrega el paso ⑥. El **token de identidad** (*ID token*) es para el cliente: le dice quién se autenticó, y no se envía a las APIs. El **token de acceso** (*access token*) es el que se presenta a la puerta MCP, con su audiencia (`mcp-gateway`). La puerta de modelos no recibe ese token: recibe la **clave virtual** que el cliente obtiene después del login (capítulo 5). El **token de refresco** (*refresh token*) vive más tiempo y permite pedir nuevos tokens de acceso sin volver a pedir contraseña; se guarda con más cuidado (en el llavero del sistema operativo, no en un archivo de texto) y es lo primero que el proveedor invalida cuando una persona se da de baja. Los cuatro tipos de credencial de la plataforma, que incluyen estos, los ordena el capítulo 6.

## Grupos y roles: de un grupo corporativo a los modelos, skills y agentes que recibe la persona

Un token dice que Adrián es `acuellar` y que pertenece a `grp-ai-piloto`. La plataforma convierte ese grupo en capacidades. Hacerlo con **grupos** y no persona por persona es lo que permite escalar de 8 desarrolladores a 800 empleados sin escribir una regla por empleado.

*Diagrama: **De grupo a capacidades.** Arriba, el campo `groups` del token de una persona de atención. Debajo, una fila por cada grupo de la empresa ficticia y, en columnas, lo que ese grupo recibe: modelos (alias), skills y agentes, y presupuesto mensual por persona. La plataforma lee la fila del grupo y aplica sus valores; ninguna regla menciona a una persona por su nombre.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/04-identidad.html#04-diagrama-3))

La asignación vive en un archivo versionado en el repositorio de la plataforma (el capítulo 8 muestra dónde), no en pantallas de configuración que nadie revisa. Una versión mínima:

```
# policies/access/groups.yaml: formato corporativo propuesto, no un estándar
grupos:
  grp-ai-piloto:
    modelos: [enterprise-fast, enterprise-code, enterprise-reasoning]
    presupuesto: policies/budgets/grp-ai-piloto.yml
    agentes: [agente-codigo]
  grp-atencion:
    modelos: [enterprise-fast]
    presupuesto: policies/budgets/grp-atencion.yml
    agentes: [agente-atencion]
  grp-finanzas:
    modelos: [enterprise-fast, enterprise-reasoning]
    presupuesto: policies/budgets/grp-finanzas.yml
    agentes: [agente-finanzas]
```

El monto no se repite aquí: vive en un solo archivo por grupo (el del capítulo 1 es `policies/budgets/grp-ai-piloto.yml`, con las claves `presupuesto_mensual_usd` y `alerta_al_porcentaje`), y este archivo apunta a él. Es una versión mínima: faltan `grp-tecnicos` y `grp-plataforma-admin`, que siguen el mismo patrón.

Algunas decisiones de diseño que valen la pena escribir antes de que alguien pregunte:

- **Grupos del directorio, no grupos de la plataforma.** El grupo `grp-ai-piloto` lo mantiene quien ya mantiene los grupos de la empresa. Así, cuando un jefe de área aprueba una solicitud, el cambio se hace en un solo lugar.
- **Qué pasa con quien está en dos grupos.** Hay que elegir una regla y documentarla. Una opción razonable: la persona recibe la unión de los modelos y el presupuesto del grupo que más le da, nunca la suma. Sin regla, la persona descubre un día que gasta el doble.
- **El límite del tamaño del token.** Entra ID, por ejemplo, entrega los grupos por su identificador (un GUID, *Globally Unique Identifier*, un identificador único, y no el nombre) y, cuando una persona pertenece a más de 200, no los incluye en el JWT: en su lugar avisa con un indicador de exceso (*group overage*) y hay que consultarlos por la API de Microsoft Graph. Dos defensas: filtrar para que el token lleve solo los grupos asignados a la aplicación, o usar **roles de aplicación** (*app roles*) que el token trae ya resueltos. Por eso conviene que los grupos de IA sean pocos y que la tabla de la plataforma traduzca los identificadores a nombres como `grp-ai-piloto`.
- **Roles y grupos no son lo mismo.** Un grupo agrupa personas (`grp-atencion`). Un **rol** (*role*) agrupa permisos (`modelos:usar`, `skills:publicar`). Un grupo recibe uno o más roles; así, cambiar lo que puede hacer «atención» es una edición, no cien.

En este curso, además, los agentes tienen identidades propias y no pertenecen a grupos de personas: lo veremos con los agentes administrativos en el capítulo 13.

## Alta de empleado (onboarding): lo que se crea y en qué orden

El alta de un empleado es el primer proceso de la plataforma que se vuelve skill operativo (capítulo 14), y es el mejor ejemplo de por qué el orden importa. Esta es la secuencia para Adrián, el empleado del primer hito:

1. **Solicitud aprobada.** Su jefe aprueba el acceso al piloto. Queda una solicitud con nombre, grupo y fecha: es la evidencia de por qué existe la cuenta.
2. **Identidad y grupo.** Recursos humanos o el equipo de plataforma habilitan a `acuellar` en el directorio y lo agregan a `grp-ai-piloto`. Con un directorio grande esto se automatiza con **SCIM** (*System for Cross-domain Identity Management*, [RFC 7644](https://www.rfc-editor.org/rfc/rfc7644)), un estándar para que el directorio avise a otros sistemas que una persona se creó, cambió o se fue.
3. **Primer inicio de sesión.** Adrián ejecuta `empresa-ai login`: el flujo del diagrama 1, con segundo factor.
4. **Clave virtual y presupuesto.** Con el token validado, `empresa-ai` le pide a la plataforma una clave virtual individual para `acuellar`, que se crea en la puerta de modelos con los modelos y el presupuesto de su grupo (50 USD al mes). Desde ahí, la puerta de modelos recibe esa clave y no el JWT; el JWT sirve para entrar y para la puerta MCP. La clave es el tema del capítulo 5; aquí solo importa que se crea **después** de comprobar la identidad, nunca antes.
5. **Cliente sincronizado.** `empresa-ai sync` deja listo su cliente: configuración, skills asignados y conexión a la puerta MCP (capítulo 7).
6. **Evento de auditoría.** Cada paso anterior deja un registro: quién lo pidió, quién lo ejecutó, cuándo y con qué resultado.

Hay dos maneras de crear la clave del paso 4. En el **aprovisionamiento por solicitud**, un administrador la crea al hacer el alta. En el **aprovisionamiento al primer inicio de sesión** (*just-in-time*), la plataforma la crea sola la primera vez que un token válido de un miembro del grupo llega. La segunda es más cómoda y deja menos cuentas sin usar, pero tiene una consecuencia que aparece en la baja: **si la identidad sigue habilitada, la clave se vuelve a crear**.

## Baja de empleado (offboarding): identidad, claves virtuales, conexiones, sesiones y lo que sigue válido hasta expirar

La baja es donde una plataforma de IA se prueba de verdad. Horacio Benítez, contratista de sistemas del grupo piloto, termina su contrato un viernes. ¿Qué tiene que dejar de funcionar, y cuándo?

*Diagrama: **Alta y baja en dos carriles.** El carril de arriba es el alta, de la solicitud al cliente listo, en cinco pasos. El de abajo es la baja, con el orden que recomienda el capítulo: primero se corta lo que **emite** credenciales nuevas (la identidad), después lo que ya existe (sesiones, claves virtuales, conexiones) y al final se limpian los grupos. Las dos franjas punteadas recuerdan que cada paso se audita y qué cosas no se pueden revocar a mano.* ([ver el diagrama](https://aaramirez.github.io/plataforma-agentica-empresarial/04-identidad.html#04-diagrama-4))

Lo que hay que apagar, en orden:

1. **Deshabilitar la identidad** en el proveedor. Es lo primero porque corta la fuente: sin identidad no hay inicios de sesión nuevos, ni tokens nuevos, ni claves virtuales reaprovisionadas.
2. **Cerrar sesiones y revocar los tokens de refresco.** Así nadie puede renovar un token de acceso con el que Horacio ya tenía.
3. **Revocar las claves virtuales** de la puerta de modelos. Si se hace antes del paso 1 y la identidad seguía habilitada, el aprovisionamiento automático emite una clave nueva que nadie vigila. El orden del laboratorio de abajo lo muestra.
4. **Borrar las conexiones del broker**, las autorizaciones delegadas que Horacio dio a herramientas externas (el capítulo 6). Si no se revocan en el proveedor externo, su token de refresco puede seguir siendo válido por semanas.
5. **Quitar los grupos** y **conservar la auditoría**, según la retención definida. Quitar los grupos es higiene: por sí solo no corta ningún acceso, pero deja limpios los reportes de uso y cuotas.

Y quedan dos cosas que ninguna lista puede apagar:

- **Los tokens de acceso ya emitidos** siguen siendo válidos hasta su `exp`, porque la puerta MCP los valida sin llamar al proveedor: hasta 5 minutos en el ejemplo. La clave virtual no tiene ese problema: se revoca y la puerta de modelos la rechaza al instante. Por eso los tokens duran minutos. Si el negocio exige corte inmediato, hay que renunciar a parte de la validación local (por ejemplo, consultar al proveedor con **introspección de token**, *token introspection*) para las operaciones más sensibles. Es un balance entre velocidad y rapidez de revocación, y lo decide Irene Castaño, de seguridad, con el SLO de revocación (*Service Level Objective*, la meta de confiabilidad; capítulo 19).
- **Lo que Horacio ya copió.** Un skill instalado en su portátil, o un archivo exportado, no se recoge desde el servidor. El capítulo 9 lo trata con calma: lo sensible va en servicios remotos, no en skills locales.

> **Laboratorio interactivo: Baja de un empleado: qué acceso sigue vivo y por cuánto tiempo**
>
> Reordena los pasos de la baja de Horacio, quita los que quieras y elige cuánto tiempo después miras el resultado. Prueba el «orden apresurado»: revoca la clave primero y mira por qué sigue viva a los 30 días.
>
> Se usa en la página: https://aaramirez.github.io/plataforma-agentica-empresarial/04-identidad.html#04-lab-2

> **Un caso real.** Cuando un operador FTTH (fibra hasta el hogar, *Fiber To The Home*) de la región revisa las cuentas de servicio de sus sistemas internos, un hallazgo habitual son credenciales creadas a mano para «una prueba rápida» y guardadas en scripts, fuera del flujo de bajas de recursos humanos: siguen activas mucho después de que su dueño cambió de área o se fue. No hace falta un ataque para que sea un problema, porque nadie sabe de quién es ni qué puede hacer. La corrección es una regla más que una herramienta: ninguna credencial existe sin un dueño humano registrado, y la baja de una persona revoca todo lo que figura a su nombre. Es la razón por la que en esta plataforma las claves son individuales y nacen de una identidad.

> **En la práctica.** **La baja de un viernes.** Irene Castaño recibe el aviso de que el contrato de Horacio termina hoy. Abre el skill `employee-offboarding` (capítulo 14) y el agente de seguridad le muestra la lista del laboratorio, con una columna que le interesa más que las demás: «sigue vivo hasta». Ella confirma el orden, aprueba el paso de mayor impacto (borrar las conexiones) y revisa que el registro de auditoría muestre los cinco pasos con su hora. Su clave virtual ya se revocó al instante; su token de acceso expira solo, cinco minutos después. Lo que ella anota en el acta no es «todo revocado», sino «todo lo revocable, revocado; lo copiado, fuera de alcance, y por eso el skill de arquitectura no contiene nada sensible».

## Práctica: decodificar un JWT de ejemplo y leer sus campos

### Práctica (en la terminal): Fabrica un JWT, léelo por dentro y rómpelo de cuatro maneras

Vas a correr un programa de Python sin bibliotecas externas que fabrica un token de ejemplo firmado con HS256 (una clave compartida de juguete: en producción la firma es RS256, con clave pública), lo lee sin verificar y después lo verifica con las cuatro comprobaciones de la sección. No usa red ni claves reales, y el token nunca sale de tu computadora. Necesitas Python 3.8 o más reciente. Guarda este programa como `jwt_lectura.py`:

```
"""Fabrica y lee un JWT de ejemplo con la biblioteca estándar de Python (sin red, sin claves reales).

Uso: python jwt_lectura.py
"""
import base64
import hashlib
import hmac
import json
import sys
import time

sys.stdout.reconfigure(encoding="utf-8")   # para que Windows muestre bien las tildes

SECRETO = b"clave-de-juguete-solo-para-esta-practica"   # en producción la firma es RS256 con clave pública

def b64(datos: bytes) -> str:
    return base64.urlsafe_b64encode(datos).rstrip(b"=").decode()

def deb64(texto: str) -> bytes:
    return base64.urlsafe_b64decode(texto + "=" * (-len(texto) % 4))

def fabricar(claims: dict) -> str:
    cabecera = {"alg": "HS256", "typ": "JWT"}
    cuerpo = b64(json.dumps(cabecera).encode()) + "." + b64(json.dumps(claims).encode())
    firma = hmac.new(SECRETO, cuerpo.encode(), hashlib.sha256).digest()
    return cuerpo + "." + b64(firma)

def verificar(token: str, emisor: str, audiencia: str) -> dict:
    cabecera_b64, cuerpo_b64, firma_b64 = token.split(".")
    esperada = hmac.new(SECRETO, f"{cabecera_b64}.{cuerpo_b64}".encode(), hashlib.sha256).digest()
    if not hmac.compare_digest(esperada, deb64(firma_b64)):
        raise ValueError("firma inválida: el token fue alterado")
    claims = json.loads(deb64(cuerpo_b64))
    if claims["iss"] != emisor:
        raise ValueError(f"emisor inesperado: {claims['iss']}")
    if claims["aud"] != audiencia:
        raise ValueError(f"audiencia equivocada: el token es para «{claims['aud']}», no para «{audiencia}»")
    if claims["exp"] <= time.time():
        raise ValueError("token vencido")
    return claims

ahora = int(time.time())
claims = {
    "iss": "https://sso.empresa.ejemplo/realms/empresa",
    "sub": "f1c2a7d4-0000-4000-8000-00000000acue",
    "aud": "mcp-gateway",
    "preferred_username": "acuellar",
    "email": "acuellar@empresa.ejemplo",
    "groups": ["grp-ai-piloto"],
    "iat": ahora,
    "exp": ahora + 300,
}
token = fabricar(claims)
print("TOKEN:", token, "\n")

# 1. Leer sin verificar: cualquiera puede hacerlo, el contenido NO está cifrado
cab_b64, cuerpo_b64, _ = token.split(".")
print("Cabecera:", json.loads(deb64(cab_b64)))
print("Cuerpo:  ", json.dumps(json.loads(deb64(cuerpo_b64)), indent=2, ensure_ascii=False))

# 2. Verificar de verdad: firma, emisor, audiencia y expiración
EMISOR = "https://sso.empresa.ejemplo/realms/empresa"
print("\nCaso 1, token correcto:", verificar(token, EMISOR, "mcp-gateway")["preferred_username"], "entra")
casos = {
    "Caso 2, audiencia equivocada (otro servicio)": lambda: verificar(token, EMISOR, "admin-mcp-gateway"),
    "Caso 3, emisor falso": lambda: verificar(fabricar({**claims, "iss": "https://sso.falso.ejemplo/realms/empresa"}), EMISOR, "mcp-gateway"),
    "Caso 4, vencido": lambda: verificar(fabricar({**claims, "exp": ahora - 10}), EMISOR, "mcp-gateway"),
}
partes = token.split(".")
alterado = {**claims, "groups": ["grp-plataforma-admin"]}                      # el atacante se ascendió
partes[1] = b64(json.dumps(alterado).encode())
casos["Caso 5, cuerpo alterado (se ascendió a admin)"] = lambda: verificar(".".join(partes), EMISOR, "mcp-gateway")
for nombre, intento in casos.items():
    try:
        intento()
        print(nombre, "-> ENTRÓ (esto sería un fallo grave)")
    except ValueError as error:
        print(nombre, "-> rechazado:", error)
```

Córrelo:

```
# Windows
python jwt_lectura.py

# macOS y Linux
python3 jwt_lectura.py
```

Después, copia la línea `TOKEN:` completa y decodifica solo su segunda parte, sin ningún programa, para comprobar que no está cifrada:

```
# Windows
python -c "import base64,sys; p=sys.argv[1].split('.')[1]; print(base64.urlsafe_b64decode(p+'='*(-len(p)%4)).decode())" PEGA_AQUI_EL_TOKEN

# macOS y Linux
python3 -c "import base64,sys; p=sys.argv[1].split('.')[1]; print(base64.urlsafe_b64decode(p+'='*(-len(p)%4)).decode())" PEGA_AQUI_EL_TOKEN
```

**Qué observar:** el cuerpo se lee completo sin ninguna clave: un JWT firmado no es un JWT secreto. El caso 1 entra; los casos 2, 3 y 4 caen cada uno por una comprobación distinta (audiencia, emisor, expiración); y el caso 5, donde «Adrián» se ascendió a `grp-plataforma-admin` editando el cuerpo, cae por la firma, porque el cuerpo ya no coincide con ella. Para ver el vencimiento de verdad, cambia `ahora + 300` por `ahora + 5` y agrega `time.sleep(6)` justo antes del comentario `# 2. Verificar de verdad`: el programa se detendrá en el caso 1 con el error «token vencido» sin tocar nada más. En producción, `fabricar` no existe en la puerta: solo `verificar`, con la clave pública del emisor.

## El principio

**Toda acción en la plataforma empieza con una identidad individual verificada.** Sin esa identidad no hay clave virtual, ni conexión a una herramienta, ni auditoría que diga quién hizo qué. El proveedor dice quién es la persona, los grupos dicen qué recibe, y cada puerta decide por su cuenta si la credencial que le presentan es válida: el token en la puerta MCP, la clave virtual en la de modelos. En el capítulo 5 sigue la puerta que recibe esa identidad y la convierte en modelos, cuotas y costos.

## Pruébate

### Pruébate

- **¿Cuál es la diferencia entre OAuth 2.0 y OpenID Connect?**
  Respuesta: OAuth 2.0 resuelve la autorización delegada: da a una aplicación un token de acceso con alcance. OpenID Connect agrega la autenticación: un token de identidad que dice quién se autenticó. OAuth responde qué puede hacer la aplicación; OIDC, quién es la persona.
- **¿Para qué sirven el verificador y el desafío de PKCE?**
  Respuesta: Para que quien robe el código de autorización en el navegador no pueda cambiarlo por tokens: el proveedor exige el verificador, que solo conoce el cliente que inició el flujo, y comprueba que su hash coincide con el desafío enviado al principio.
- **Un token válido llega a la puerta MCP de negocio, pero fue emitido para otro servicio, como la puerta de administración. ¿Qué comprobación lo rechaza y por qué importa?**
  Respuesta: La de la audiencia (`aud`). Importa porque, sin ella, un servicio podría reutilizar los tokens emitidos para otro y ampliar su alcance sin que nadie lo haya autorizado.
- **¿Por qué un JWT firmado se puede leer sin ninguna clave, y por qué eso no es un problema?**
  Respuesta: Porque la firma garantiza integridad (nadie lo alteró), no confidencialidad. No es un problema mientras no se coloquen en el cuerpo datos que deban ser secretos.
- **En la baja de un empleado, ¿por qué se deshabilita la identidad antes de revocar la clave virtual?**
  Respuesta: Porque, con aprovisionamiento al primer inicio de sesión, una identidad habilitada puede obtener una clave virtual nueva después de que se revocó la anterior, y esa clave nadie la vigila.
- **Un token de acceso dura 5 minutos. ¿Qué acceso del empleado dado de baja sigue vivo hasta cinco minutos después, aunque la identidad ya esté deshabilitada?**
  Respuesta: El del token de acceso ya emitido, porque la puerta MCP lo valida localmente sin consultar al proveedor; la clave virtual, en cambio, ya se revocó al instante. Para cortarlo antes habría que consultar al proveedor en cada petición (introspección), con el costo en velocidad.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el «flujo implícito» de OAuth y por qué se dejó de recomendar en favor del código con PKCE?
   Pista: busca «OAuth 2.0 Security Best Current Practice implicit grant».
2. ¿Qué diferencia hay entre OpenID Connect y SAML 2.0, y por qué muchas empresas todavía usan los dos?
   Pista: busca «OIDC vs SAML».
3. ¿Qué diferencia hay entre firmar un JWT con una clave compartida (HS256) y con un par de claves (RS256), y por qué un servicio que solo valida debería tener únicamente la clave pública?
   Pista: busca «JWT HS256 vs RS256 which to use».
4. ¿Qué es la rotación de claves de firma (`kid`) y cómo se cambian las claves del proveedor sin romper a los clientes?
   Pista: busca «JWKS key rotation».
5. ¿Qué operaciones y endpoints define SCIM 2.0 para crear, modificar y deshabilitar usuarios y grupos?
   Pista: busca «SCIM 2.0 [RFC 7644](https://www.rfc-editor.org/rfc/rfc7644) provisioning».

## Para saber más

### Para saber más

- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) · la especificación de OIDC, en inglés
- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519) · la definición del JWT, con sus campos registrados, en inglés
- [RFC 7636: PKCE](https://www.rfc-editor.org/rfc/rfc7636) · el mecanismo del verificador y el desafío, en inglés
- [Keycloak](https://www.keycloak.org/) · documentación del proveedor de identidad de código abierto usado como ejemplo, en inglés
