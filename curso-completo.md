# Plataforma agéntica empresarial

> La plataforma interna que lleva la IA a todos los empleados con seguridad: identidad, puerta a los modelos, credenciales por persona, skills, herramientas y agentes como código, administración con agentes de autonomía gobernada, recuperación independiente, observabilidad, FinOps y el ciclo que evalúa y mejora el comportamiento de cada agente.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/plataforma-agentica-empresarial/

---

# Tabla de contenido

*Los 25 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/plataforma-agentica-empresarial/temario.html.

## Parte 1 · La plataforma y sus planos

Por qué una plataforma interna, cómo se divide en planos y cómo se eligen sus piezas sin instalarlo todo.

### 01. De licencias sueltas a una plataforma interna de IA

Qué problema resuelve una plataforma de habilitación de IA, sus principios «como código» y el primer hito que demuestra valor.

- Lo que pasa sin plataforma: cuentas personales, claves compartidas, datos que salen y costos que nadie ve
- Qué es la ingeniería de plataformas (*platform engineering*) y qué cambia cuando la plataforma sirve IA
- Los principios: infraestructura, skills, agentes, políticas y evaluaciones como código; operaciones como skills
- Mínimo privilegio y autonomía gobernada: los agentes proponen, lo determinista ejecuta
- Lo que la empresa conserva: sus skills, políticas, configuraciones, evaluaciones y conocimiento
- El primer hito, de punta a punta: entrar, recibir modelos, instalar un skill, trabajar, auditar y revocar
- La empresa ficticia: de los pilotos sueltos de IA en la empresa a su plataforma

**Laboratorios**

- Con y sin plataforma: sigue a un empleado que pega datos de clientes y mira qué ve y qué controla la empresa en cada caso
- El primer hito paso a paso: avanza el recorrido y mira qué pieza de la plataforma entra en cada paso

**El principio:** Una capacidad de IA se construye una vez, se gobierna en un solo lugar y llega a todos.

### 02. La arquitectura de referencia: planos, puertas y registros

Los planos de trabajo, administración, control y recuperación, las tres puertas (modelos, herramientas y conocimiento) y lo que cruza todo: identidad, secretos, auditoría y costos.

- El plano de trabajo (*workload plane*): lo que usan los empleados
- El plano de administración (*management plane*): agentes administrativos, políticas, GitOps y aprobaciones
- El plano de control (*control plane*): registros y políticas que dicen qué existe y quién lo usa
- El plano de recuperación (*recovery plane*): volver a operar sin depender de la IA
- Las tres puertas: de modelos, de herramientas de negocio y de conocimiento
- Lo transversal: identidad, secretos, auditoría, observabilidad y FinOps
- Por qué el plano de administración no depende solo de la puerta que administra
- Los dos planos que se agregan al final del curso: mejora continua y aprendizaje del comportamiento

**Laboratorios**

- Arma la arquitectura: arrastra cada pieza a su plano y mira qué flujo queda roto si falta
- Sigue una petición: elige quién la hace (empleado, agente de negocio, agente administrativo) y mira por qué puertas pasa

**El principio:** Planos separados: lo que se administra no puede ser lo único que permite administrarlo.

### 03. El catálogo tecnológico: elegir sin instalarlo todo

Candidatos de código abierto por dominio, licencias (abierto, *open core*, *source available*), solapamientos y la matriz de decisión con sus ADR.

- El mapa de dominios: agentes de código, chat, puerta a modelos, inferencia, registros, MCP, identidad, secretos, políticas y más
- Código abierto, *open core* y *source available*: qué revisar en cada licencia
- Los criterios de adopción: SSO, control de acceso por roles (RBAC), auditoría, mantenimiento y compatibilidad
- Reutilizar lo que ya existe: identidad, bóveda de secretos, SIEM y repositorios corporativos
- Solapamientos: elegir una sola puerta principal
- Registros de decisiones de arquitectura (*Architecture Decision Records*, ADR) y la matriz de decisión tecnológica
- Lo que no se introduce sin necesidad demostrada: Kubernetes, inferencia propia, multiagentes, ajuste fino y portal propio

**Laboratorios**

- Matriz de decisión: pondera criterios y mira cómo cambia el candidato ganador en cada dominio
- Revisor de licencias: elige una pieza y una forma de uso y mira qué obligaciones o funciones de pago aparecen

**El principio:** Cada pieza nueva entra por una decisión escrita y una necesidad demostrada.

## Parte 2 · Acceso: identidad, modelos y credenciales

Cada empleado entra con su identidad, recibe modelos con cuota y usa herramientas sin ver nunca una clave original.

### 04. Identidad corporativa, SSO y el ciclo de vida del empleado

Inicio de sesión único con OpenID Connect, tokens de identidad, grupos que asignan capacidades, y altas y bajas que llegan a toda la plataforma.

- El proveedor de identidad: Entra ID existente o Keycloak como ejemplos
- OAuth 2.0 y OpenID Connect en un diagrama de flujo
- El token de identidad: emisor, audiencia, expiración y por qué se valida cada uno
- Grupos y roles: de un grupo corporativo a los modelos, skills y agentes que recibe la persona
- Alta de empleado (*onboarding*): lo que se crea y en qué orden
- Baja de empleado (*offboarding*): identidad, claves virtuales, conexiones, sesiones y lo que sigue válido hasta expirar
- Práctica: decodificar un JWT de ejemplo y leer sus campos

**Laboratorios**

- El flujo de OpenID Connect en cámara lenta: cada redirección, cada token y qué valida cada parte
- Baja de un empleado: revoca piezas en distinto orden y mira qué acceso sigue vivo y por cuánto tiempo

**El principio:** Toda acción en la plataforma empieza con una identidad individual verificada.

### 05. La puerta a los modelos: LiteLLM, vLLM y las claves virtuales

La diferencia entre una puerta a modelos y un servidor de inferencia, los alias de modelos, las claves virtuales por persona, las cuotas, los presupuestos y el respaldo entre modelos.

- Servidor de inferencia frente a puerta de modelos (*model gateway*): vLLM y LiteLLM
- La API compatible con OpenAI: por qué casi todo habla el mismo idioma
- Alias de modelos: «enterprise-code» y «enterprise-reasoning» en lugar de nombres de proveedor
- Claves virtuales (*virtual API keys*) por empleado, equipo y proyecto
- Cuotas, límites de tasa (*rate limits*) y presupuestos
- Respaldo (*fallback*) y enrutado entre modelos autorizados
- ¿Inferencia propia? Cuándo se justifica alojar modelos (*self-hosting*)
- Práctica: levantar LiteLLM con un modelo simulado en Python y llamarlo como si fuera OpenAI

**Laboratorios**

- La puerta en vivo: elige empleado, alias y presupuesto y mira qué modelo responde, cuánto cuesta y cuándo se corta
- Inferencia propia o externa: mueve el volumen de tokens y el costo de GPU y mira dónde se cruzan

**El principio:** Los empleados piden un alias; la plataforma decide el modelo, la cuota y el costo.

### 06. Secretos, OAuth delegado y el broker de credenciales

Cómo una herramienta usa la API de un sistema en nombre de un empleado sin que la clave original llegue nunca a un skill ni a un portátil.

- Los cuatro tipos de credencial: token de identidad, clave virtual, token de herramientas y credencial del proveedor
- La bóveda de secretos: Key Vault u OpenBao como ejemplos
- Tres estrategias: OAuth delegado, credencial de servicio restringida y clave individual guardada en el centro
- El broker de OAuth (Nango como ejemplo): consentimiento, renovación, revocación y conexiones por usuario
- El flujo: autenticar, autorizar, resolver la credencial, ejecutar, auditar y devolver
- Errores que se evitan: tokens con audiencia equivocada y cuentas compartidas que saltan permisos
- Rotación, expiración y aislamiento

**Laboratorios**

- El broker por dentro: un empleado pide una herramienta y ves cada credencial que se resuelve y cuál nunca sale
- Delegado o de servicio: elige la estrategia para cinco sistemas y mira qué permisos originales se preservan

**El principio:** La clave original vive en la bóveda; lo que circula es una credencial corta, individual y revocable.

### 07. OpenCode, LibreChat y la configuración por capas

Los clientes que usan los empleados, conectados a la puerta de modelos y a la puerta de herramientas, con una configuración que baja de la empresa al proyecto.

- Un agente de código (OpenCode como ejemplo) y un chat empresarial (LibreChat como ejemplo)
- Conectar el cliente a la puerta de modelos: proveedor compatible con OpenAI y clave por variable de entorno
- Conectar el cliente a la puerta MCP remota con OAuth
- Configuración por capas: empresa, departamento, proyecto y preferencias permitidas
- Lo obligatorio se aplica en el servidor y en la red, no solo en un archivo local
- Un CLI corporativo: entrar, sincronizar, listar skills y agentes, diagnosticar y lanzar
- Práctica: leer y validar un archivo de configuración contra su esquema

**Laboratorios**

- Capas de configuración: cambia un valor en cada capa y mira cuál gana y cuál está bloqueado
- El diagnóstico del CLI: rompe una pieza (clave, red, versión) y mira qué informa el comando doctor

**El principio:** El portátil tiene preferencias; las reglas viven en el servidor.

## Parte 3 · Capacidades como código

Registros, skills, herramientas, agentes y conocimiento: todo versionado, evaluado, firmado y asignado por grupo.

### 08. El plano de control: los registros

Los ocho registros que dicen qué existe en la plataforma: modelos, skills, herramientas, agentes, conocimiento, casos de uso, flujos y evaluaciones.

- Qué guarda cada registro y quién es su dueño
- El registro de casos de uso: problema, dueño, riesgo, frecuencia, beneficio y KPI
- Registros como entidades en PostgreSQL y artefactos en Git, no ocho bases distintas
- Versionar, asignar por grupo, actualizar, retirar y volver atrás (*rollback*)
- Dependencias y usuarios afectados por un cambio
- Candidatos del mercado: registros de MCP, de agentes y de artefactos
- La estructura del repositorio de la plataforma

**Laboratorios**

- Explorador de registros: elige un agente y sigue sus dependencias hasta modelos, skills, herramientas y conocimiento
- Impacto de un retiro: retira una versión de skill y mira qué agentes y personas quedan afectados

**El principio:** Si no está en un registro, no existe para la plataforma.

### 09. Skills como código: escribir, firmar y distribuir sin GitHub

Qué es un skill, cómo se escribe uno de negocio, y la cadena que lo lleva del repositorio privado al empleado: validar, escanear, evaluar, firmar, publicar e instalar.

- Un skill: instrucciones, procedimiento y referencias en un archivo con ficha
- Un skill de negocio: revisión de arquitectura con sus herramientas
- La cadena de publicación: estructura, secretos, dependencias, evaluación, firma y registro
- Firma y procedencia: Sigstore, Cosign, SBOM y SLSA en un diagrama
- El registro privado: los empleados instalan sin acceso al repositorio
- Lo que no se puede ocultar: un skill local es legible y copiable; lo sensible va en un servicio remoto
- Los primeros skills: elegir cinco por necesidad real
- Práctica: escanear secretos en un repositorio de ejemplo con Gitleaks

**Laboratorios**

- La cadena de publicación: introduce un defecto (clave pegada, dependencia vulnerable, evaluación caída) y mira dónde se detiene
- Firma y verificación: altera un byte del skill publicado y mira qué comprueba la instalación

**El principio:** Un skill llega al empleado firmado, evaluado y con su camino de vuelta.

### 10. Herramientas de negocio y la puerta MCP

Adaptadores sobre APIs reales expuestos por MCP, una puerta que verifica identidad y autorización en cada llamada y políticas como código con OPA.

- Repaso en una línea: qué es MCP (a fondo en Aplicaciones con IA)
- La puerta MCP (*MCP gateway*): ContextForge y otros como ejemplos
- Adaptadores: buscar tickets, leer un repositorio, consultar una base, crear un documento
- Autorización en cada llamada: identidad, recurso, operación y contexto
- Políticas como código: OPA y Rego, con OpenFGA y Cedar como alternativas
- Validar argumentos y resultados; nunca confiar solo en las instrucciones del agente
- Inyección de instrucciones (*prompt injection*): el contenido externo no es confiable
- Práctica: escribir y probar una política en el playground público de OPA

**Laboratorios**

- La puerta MCP en acción: tres empleados piden la misma herramienta y ves qué decide la política para cada uno
- Editor de políticas: cambia una regla y mira qué llamadas pasan, cuáles se niegan y por qué

**El principio:** El agente pide; la puerta comprueba quién, qué, dónde y con qué permiso, en cada llamada.

### 11. Agentes de negocio: composición, manifiesto y asignación por rol

Un agente como composición declarada de modelo, skills, herramientas y límites, guardada en el registro y asignada a un rol.

- Agentes de negocio frente a agentes administrativos
- El manifiesto de un agente: modelo, skills, herramientas, permisos, disparadores y límites
- Límites: pasos, tiempo, llamadas a herramientas y costo
- Asignar por rol: el agente de atención, el de técnicos y el de finanzas de la empresa ficticia
- Entornos de ejecución de agentes (LangGraph, PydanticAI) y constructores visuales, como ejemplos
- Interoperabilidad entre agentes (A2A): solo cuando hay necesidad real
- El arnés que gobierna cada ejecución está en Cómo construir un arnés

**Laboratorios**

- Compositor de agentes: arma un agente con piezas del registro y mira qué permisos efectivos y qué costo máximo tiene
- Un rol, tres agentes: cambia el grupo de un empleado y mira qué agentes recibe y cuáles pierde

**El principio:** Un agente es una composición declarada, versionada y con dueño, no una conversación guardada.

### 12. Conocimiento y memoria gobernados

RAG que respeta los permisos originales de cada documento y memoria con alcance, dueño, retención y borrado.

- La ingesta: repositorios, wikis y carpetas compartidas, con clasificación y lista de control de acceso (ACL)
- Búsqueda híbrida y reordenamiento (*reranking*), en un repaso (a fondo en Aplicaciones con IA)
- Recuperación autorizada: dos personas, la misma pregunta, resultados distintos
- Candidatos: RAGFlow, OpenSearch, pgvector y Qdrant como ejemplos
- Los alcances de la memoria: usuario, sesión, proyecto, equipo, organización y ejecución
- Dueño, retención, corrección, borrado y consentimiento
- Lo que no se hace: convertir conversaciones privadas en conocimiento compartido

**Laboratorios**

- Recuperación con permisos: elige quién pregunta y mira qué fragmentos se recuperan y cuáles se filtran
- Alcances de memoria: guarda un dato en un alcance y mira quién lo ve, cuánto dura y cómo se borra

**El principio:** La IA nunca le muestra a alguien un documento que esa persona no podía abrir.

## Parte 4 · La plataforma que se administra con agentes

Agentes administrativos con identidad propia, operaciones escritas como skills, autonomía por operación y cambios que pasan por Git.

### 13. Agentes administrativos y la puerta de administración

Los agentes que administran la plataforma, el equipo inicial de cuatro y la puerta MCP de administración separada de la de negocio.

- Qué administra un agente: skills, agentes, identidades, modelos, costos, infraestructura y seguridad
- Identidad de servicio propia, dueño humano, permisos específicos, presupuesto y límites
- Del catálogo de doce agentes al equipo inicial de cuatro: plataforma, capacidades, seguridad y FinOps
- Empezar como configuraciones usadas por administradores humanos
- La puerta MCP de administración: herramientas, credenciales, red y políticas separadas
- Lo que ningún agente puede hacer: elevar sus privilegios, cambiar sus políticas, borrar auditoría o apagar sus controles
- El agente FinOps de solo lectura: el primero que se crea

**Laboratorios**

- Dos puertas: manda la misma herramienta administrativa por la puerta de negocio y por la de administración y mira qué pasa
- Intento de escalada: un agente pide ampliar sus permisos por varias rutas y ves qué control lo detiene en cada una

**El principio:** El que administra no puede administrar sus propios límites.

### 14. Operaciones como skills: los runbooks que ejecuta un agente

Cada procedimiento de operación escrito como skill con precondiciones, entradas, herramientas, pasos, criterios de éxito, errores, escalamiento y vuelta atrás.

- Del runbook en una wiki al skill operativo
- La anatomía de un skill operativo
- Los doce de la plataforma: altas, bajas, modelos, publicación, rotación, recuperación, costos y más
- Acciones irreversibles: aprobación explícita
- Idempotencia: ejecutar dos veces no hace daño
- Ejemplo completo: rotar una credencial sin cortar el servicio

**Laboratorios**

- Ejecuta un runbook: avanza paso a paso, provoca un error y mira cómo escala o vuelve atrás
- Detector de runbooks incompletos: quita una sección del skill y mira qué riesgo aparece

**El principio:** Una operación que un agente no puede deshacer, un agente no la ejecuta sin aprobación.

### 15. Autonomía por operación y AgentOps como código

Los niveles de autonomía de L0 a L5, la separación entre quien propone, aprueba y ejecuta, y el camino de un cambio: pull request, pruebas, política, aprobación, GitOps y verificación.

- Seis niveles: observar, recomendar, preparar, ejecutar con aprobación, ejecutar con límites y remediar lo preautorizado
- Los niveles no otorgan permisos: la autorización depende de identidad, recurso, operación, contexto y política
- Proponer, aprobar y ejecutar: tres actores distintos
- El camino de un cambio: pull request, CI/CD, políticas, aprobación, ejecutor GitOps y verificación
- GitOps con Argo CD o Flux como ejemplos
- Aprobaciones atadas a parámetros, identidad y expiración
- Caso: una anomalía de tokens que termina en una vuelta atrás aprobada

**Laboratorios**

- Simulador de autonomía: asigna un nivel a cada operación y mira cuántas pasan solas, cuántas piden aprobación y el riesgo que queda
- El camino de un cambio: sigue un pull request de un agente y rompe una etapa para ver dónde se detiene

**El principio:** Los agentes investigan y proponen; Git, las políticas y los ejecutores deterministas deciden y aplican.

### 16. El plano de recuperación: cuando la IA no está

Acceso humano de emergencia, respaldos probados, monitoreo externo y un interruptor de corte, todo sin depender de los agentes ni de la puerta de modelos.

- Por qué la recuperación no puede depender de lo que se recupera
- Acceso de emergencia (*break-glass*): quién, cómo y con qué registro
- Respaldos con Velero o Restic como ejemplos: lo que se respalda y lo que no va a Git
- Tiempo y punto de recuperación (RTO y RPO)
- Monitoreo externo e independiente
- El interruptor de corte (*kill switch*) y la revocación masiva
- Simulacros: la restauración que no se prueba no existe

**Laboratorios**

- Caída de la puerta de modelos: apaga piezas y mira qué sigue funcionando y qué ruta de recuperación queda
- RTO y RPO: mueve la frecuencia de respaldo y el tiempo de restauración y mira cuánto se pierde en un incidente

**El principio:** Siempre existe un camino humano y convencional para volver a operar.

## Parte 5 · Seguridad, observabilidad y costos

Controles desde el primer piloto, trazas que explican cada ejecución, costos por persona y tarea, y una operación confiable.

### 17. Seguridad desde el primer piloto

Clasificación de datos, proveedores aprobados, datos personales, salida a la red, aislamiento, barandas y los marcos de referencia de amenazas a sistemas con IA.

- Los controles que no esperan: clasificación, retención, datos personales, secretos y salida a la red (*egress*)
- Aislamiento (*sandbox*): gVisor, Firecracker y Kata como ejemplos
- Datos personales (PII) con Presidio y prevención de fugas (DLP)
- Barandas (*guardrails*) y sus límites
- Escaneo de secretos, vulnerabilidades y cadena de suministro
- Monitoreo de seguridad y SIEM
- Marcos de referencia: OWASP para LLM y agentes, MITRE ATLAS
- Práctica: detectar datos personales en un texto con Presidio

**Laboratorios**

- Mapa de amenazas: elige un ataque (inyección, fuga, herramienta abusada) y mira qué capa lo detiene
- Filtro de datos personales: escribe un texto y mira qué se detecta, qué se enmascara y qué se escapa

**El principio:** La seguridad se instala con el primer usuario, no en la fase cinco.

### 18. Observabilidad y FinOps de la IA

Trazas, métricas y registros correlacionados por ejecución, usuario, agente, skill y versión, y el costo total con su atribución.

- Las tres señales: métricas, registros y trazas, con OpenTelemetry
- Trazas de LLM y de agentes: Langfuse y Phoenix como ejemplos
- Correlacionar por ejecución, usuario, agente, skill y versión
- Lo que no se guarda: prompts sensibles sin necesidad
- Paneles y alertas con Prometheus y Grafana
- El costo total: modelos, infraestructura, licencias, mantenimiento, personas y red
- Valor potencial y ahorro real: horas recuperadas no son dinero ahorrado
- Práctica: instrumentar una función en Python con OpenTelemetry y ver la traza en la consola

**Laboratorios**

- Una traza por dentro: abre la ejecución de un agente y mira cada llamada, su latencia, sus tokens y su costo
- Tablero FinOps: mueve modelos, usuarios y tareas y mira el costo por empleado, por agente y por skill

**El principio:** Cada token tiene dueño: persona, proyecto, agente, skill y versión.

### 19. Operación confiable: entornos, flujos y niveles de servicio

Entornos separados, despliegue gradual, flujos durables e idempotentes, eventos y los niveles de servicio de la plataforma.

- Desarrollo, pruebas y producción con credenciales y datos independientes
- Banderas de funcionalidad (*feature flags*) y despliegue gradual
- Flujos durables: Temporal como ejemplo
- Eventos con NATS o Kafka
- Idempotencia, reintentos limitados y protección contra duplicados
- Cortacircuitos (*circuit breakers*), límites de tasa y respaldo autorizado
- SLO, SLA y respuesta a incidentes

**Laboratorios**

- Reintentos e idempotencia: falla un paso a mitad de un flujo y mira qué se duplica con y sin clave de idempotencia
- Despliegue gradual: sube el porcentaje de usuarios con la versión nueva y mira cuándo conviene volver atrás

**El principio:** Una automatización que puede correr dos veces debe dar el mismo resultado.

## Parte 6 · Evaluar y mejorar

Ningún agente debería existir sin un mecanismo para evaluar su trabajo y mejorar su comportamiento de forma controlada.

### 20. Evaluaciones como código

Conjuntos de prueba versionados, criterios de aceptación y regresión para cada cambio de modelo, skill o agente, con Promptfoo y DeepEval como ejemplos.

- Qué se evalúa en cada cambio: calidad, latencia, costo, éxito, cumplimiento y seguridad
- Conjuntos de datos versionados y conjuntos reservados (*holdout*)
- Evaluaciones funcionales y adversariales
- Promptfoo, DeepEval, Ragas e Inspect como ejemplos
- La regresión: lo que funcionaba y dejó de funcionar
- Criterios de aceptación como puertas de la cadena de publicación
- Práctica: correr una evaluación con Promptfoo y un proveedor simulado

**Laboratorios**

- Puerta de calidad: cambia el umbral y el conjunto de prueba y mira qué versiones se publican
- Cambio de modelo: compara dos modelos en calidad, latencia y costo y decide cuál pasa

**El principio:** Ningún cambio llega a producción sin una evaluación que pueda fallar.

### 21. El plano de mejora continua

El ciclo observar, analizar, planificar, ejecutar, validar y aprender aplicado a toda la plataforma, con su registro de mejoras y su cadencia.

- De monitorear a mejorar: PDCA, MAPE-K y SRE
- Qué se mide en cada dominio: infraestructura, modelos, agentes, skills, herramientas, seguridad, conocimiento, personas y negocio
- El registro de mejoras: problema, línea base, cambio propuesto, riesgo, validación y vuelta atrás
- La cadencia: tiempo real, cada hora, diaria, semanal, mensual y trimestral
- Responsabilidades nuevas como skills de los cuatro agentes, no como ocho servicios
- La escalera de madurez: autovigilancia, autodiagnóstico, autorreparación, autooptimización y autoevolución
- Caso: el skill de desarrollo React que pasa de 72 % a 91 % de éxito en piloto

**Laboratorios**

- El ciclo de mejora: sigue una mejora del registro por cada etapa y decide si se promueve
- Madurez: sube la plataforma de nivel y mira qué capacidades exige y qué controles no pueden cambiar

**El principio:** Se mejora también lo que funciona, con una línea base y una forma de volver.

### 22. Evaluar lo que hizo un agente

El registro de ejecuciones, la evaluación del proceso y del resultado, los tipos de evaluador y la tarjeta de comportamiento con su umbral.

- El registro de ejecuciones (*execution registry*): objetivo, contexto, configuración, acciones, artefactos, resultado y retroalimentación
- Lo que no se necesita: el razonamiento interno privado del modelo
- Evaluar el proceso: herramientas elegidas, skills usados, contexto, secuencia y eficiencia
- Evaluar el resultado: exactitud, completitud, requisitos y valor
- Siete evaluadores: determinista, LLM como juez, humano, de políticas, de trayectoria, de negocio y comparativo
- Primero las pruebas objetivas
- La tarjeta de comportamiento (*behavioral scorecard*): pesos, puntaje y la violación crítica que bloquea

**Laboratorios**

- Tarjeta de comportamiento: mueve pesos y puntajes y mira si el agente pasa el umbral de 85
- Trayectoria: compara dos ejecuciones con el mismo resultado y distinto camino y mira cómo las califica cada evaluador

**El principio:** Se evalúa qué logró el agente y también cómo lo logró.

### 23. El plano de aprendizaje del comportamiento

Del fallo a su causa y de la causa a la pieza que se cambia (skill, herramienta, contexto, modelo o política), con experimentos, validación independiente y publicación gradual.

- El ciclo: ejecución, evidencia, evaluación, causa, optimización, experimento, publicación y validación
- Análisis de causa raíz: doce problemas y la pieza que se mejora en cada uno
- No todo es cambiar el prompt
- Los alcances del aprendizaje: tarea, usuario, proyecto, skill, agente, organización y modelo
- El contrato de comportamiento (*behavioral contract*): objetivos, evaluadores, cambios prohibidos y publicación
- Actor, crítico, optimizador, validador y gobernador: nadie aprueba sus propios cambios
- Evitar la manipulación de métricas: conjuntos reservados y pruebas que el optimizador no ve
- Caso: la fábrica de software y el skill de calidad de frontend v1.0 y v1.1

**Laboratorios**

- Causa raíz: elige un síntoma de un agente y encuentra la pieza que conviene cambiar
- Experimento A/B: compara dos versiones de un skill con distinto tamaño de muestra y mira cuándo la mejora es real

**El principio:** Un agente aprende cambiando piezas versionadas y evaluadas, nunca sus propios permisos.

## Parte 7 · Llevarla a la empresa

El camino incremental, el equipo que la opera y la lista que dice cuándo está lista.

### 24. La hoja de ruta incremental y los primeros 30 días

Las fases de descubrimiento a operación autónoma limitada, cada una con su entrega, su agente administrativo y su criterio de salida, y el plan semana a semana del primer mes.

- Nueve fases en 24 semanas, con criterio de salida en cada una
- Fase 0: inventario, riesgos, casos piloto y línea base
- Fases 1 a 3: acceso, skills y herramientas
- Fases 4 a 6: agentes administrados, calidad y gobierno, y conocimiento
- Fases 7 y 8: automatización y operación autónoma limitada
- Los primeros 30 días, semana a semana
- Lo que no se posterga: los controles básicos de seguridad

**Laboratorios**

- Planificador de fases: mueve recursos y dependencias y mira cuándo se cumple cada criterio de salida
- ¿Se puede pasar de fase? Marca lo que ya funciona y mira qué falta para salir de la fase actual

**El principio:** Cada fase entrega valor y tiene un criterio de salida que se puede probar.

### 25. Modelo operativo, métricas y la lista de aceptación

Los roles centrales y federados, el ciclo de vida de cada capacidad, el mercado interno de skills, las métricas por dimensión, los marcos de referencia y la lista que dice que la plataforma está lista.

- El equipo central y los responsables federados: dueño de skill, dueño de agente, dueño de datos y referentes de IA
- Cada responsabilidad con un dueño humano: los agentes no sustituyen la rendición de cuentas
- El ciclo de vida: propuesta, desarrollo, evaluación, aprobación, producción, monitoreo y mejora o retiro
- El mercado federado: las áreas aportan, la plataforma pone estándares y controles
- Métricas por dimensión: acceso, skills, herramientas, agentes, gobierno, conocimiento, automatización y administración
- Marcos de referencia: NIST AI RMF, ISO/IEC 42001, ISO/IEC 27001, DORA y CNCF, sin confundirlos con certificación
- La lista de aceptación integral
- La plataforma de la empresa ficticia, completa: el recorrido final

**Laboratorios**

- Lista de aceptación: marca lo que ya funciona y mira qué riesgo queda abierto por cada casilla vacía
- Matriz de responsabilidades: asigna dueños a cada capacidad y mira qué queda sin dueño humano

**El principio:** La plataforma está lista cuando cada capacidad tiene dueño, métrica, evaluación y camino de vuelta.
