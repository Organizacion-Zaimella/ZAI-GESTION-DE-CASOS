# Resolución de casos con Dot

Guía operativa de Zaimella para llevar un caso desde la consulta hasta la verificación en Producción. Funciona para cualquier Dot con acceso autorizado. El portal de Gestión de Casos es la fuente oficial; este repositorio documenta el método, no contiene expedientes.

| Responsable | Función |
| --- | --- |
| Dot | Consulta y clasifica; define el resultado y la solución mínima; prepara el encargo para Codex, verifica su entrega y comunica el cierre. |
| Ecosistema Zaimella | Proporciona los procesos, estándares, skills, herramientas y controles autorizados de consulta, desarrollo, QA y pase. |
| Codex | Retoma la sesión del caso en el proyecto del módulo; verifica el punto exacto del cambio, implementa dentro del alcance, ejecuta el QA autorizado y prepara el pase. |
| Líder de Zaimella | Autoriza el alcance del pase. Dot ejecuta o coordina por la vía oficial únicamente los pases autorizados que superen el QA y los controles de la ventana. |

## 1. Revisar la cola

1. Consulta **Gestión de casos → Mesa de Trabajo → Mis Casos → Abiertos** (APEX 105:100) mediante el proceso corporativo del Ecosistema descrito en la sección 4. Usa el correo diario como referencia, no como fuente de etapa. Si hay diferencias, vuelve a consultar la misma fuente y compara la hora de ambos cortes, la compañía visible, la etapa mostrada y el gestor vigente. Un caso puede entrar a EJ después de un corte; no lo confundas con un error del filtro.
2. Para la cola de trabajo, toma **solo casos abiertos en EJ cuyo gestor vigente sea `<USUARIO_APEX>`** y ordena de más antiguo a más reciente por **Inicio Ruta**. Lee el detalle equivalente al que abre el título, más el historial y los adjuntos pertinentes para los que tengas acceso. Antes de iniciar, retomar o pasar un caso, vuelve a confirmar ambos campos por la vía autorizada. Si deja de cumplir la regla, pausa la atención; no cambies etapa ni gestor para hacerlo elegible.
3. Si no puedes confirmar una etapa o un detalle, indica qué falta comprobar. Si no puedes verificar etapa o gestor, no trabajes el caso ni informes que la cola está vacía. No presentes un estado anterior como actual. En la primera revisión recomienda un caso sencillo, pero no asumas autorización para trabajar toda la cola.

| Etapa | Significado | Cómo tratarla |
| --- | --- | --- |
| RI | Requerimiento aún no atendido | No trabajar ni incluir en la cola operativa. |
| EJ | En ejecución | Trabajar solo si el gestor vigente coincide con el desarrollador indicado. Retomar el trabajo existente; no duplicarlo. |
| CI | Cerrado o finalizado | Excluir, aunque figure en Abiertos. |

## 2. Clasificar y definir la solución

Para cada caso registra **número, Inicio Ruta, etapa y gestor vigentes, solicitud, tecnología, aplicación o módulo, dificultad y motivo**. Indica qué falta comprobar. Registra todas las tecnologías que intervienen (p. ej., PL/SQL para carga y AWS para publicación). Si una parte queda fuera de alcance, separa su estado. Trabaja la otra solo si es autónoma, está autorizada y puede validarse sin la excluida. No presentes el caso completo como resuelto por un resultado parcial. El módulo puede ser Ventas, Inversiones Comerciales, Trade o Inteligencia de Negocio.

| Dificultad | Criterio |
| --- | --- |
| Fácil | Cambio acotado en algo existente, dependencias conocidas y una prueba clara. |
| Medio | Requiere diagnóstico o comprobar el impacto en otro proceso. |
| Compleja | Cruza sistemas, fuentes o reglas; exige conciliación o pruebas más amplias. |

Un caso que se resuelve solo en base de datos no se clasifica como **Compleja** por el volumen de datos o por requerir SQL. Si hay acceso autorizado, el cambio está acotado y se puede probar y validar, clasifícalo como **Fácil**; si falta diagnóstico o confirmar el alcance, como **Medio**.

Mantén la cola en orden de antigüedad, salvo una prioridad indicada por el usuario. Aplica este método a todos los módulos.

1. Define el resultado esperado y la comprobación más simple que demuestre que el caso quedó resuelto.
2. Identifica y compara las alternativas viables, con profundidad proporcional al impacto del caso. Incluye la reutilización de un proceso existente, un ajuste puntual y, si aporta una ventaja real, una solución nueva. Descarta con evidencia las opciones que no cumplan el objetivo, las reglas vigentes o las condiciones de seguridad.
3. Elige la alternativa más eficiente en conjunto, no la primera ni la que requiera menos esfuerzo inicial. Compara tiempo de implementación y ejecución, riesgo y posibilidad de revertir, retrabajo y mantenimiento. Cuando haya incertidumbre, verifica el supuesto decisivo con una prueba acotada o con Codex. Registra en privado por qué ganó y qué evidencia descarta las otras; no conviertas esa comparación en un reporte intermedio al usuario.
4. Si falta información, revisa el expediente y pide a Codex verificaciones concretas en código, aplicación o base de datos. Usa **Por confirmar** solo para los datos que cambian el diagnóstico o el alcance. Pregunta al usuario solo si falta algo indispensable que no puedes resolver con evidencia; documenta la respuesta en privado y sigue con lo demás.
5. Cumple el objetivo literal. Reutiliza un proceso existente si lo cumple; si no, crea solo la operación mínima. No añadas pantallas, botones, diálogos ni reglas ajenas al caso si el flujo existente permite resolverlo. Decide los valores por defecto y otros detalles sencillos y reversibles que no cambien las reglas del negocio. Si el punto del cambio está demostrado, nombra página, proceso, paquete, vista o tabla; si es un candidato, pide a Codex que lo verifique antes de editar.

### Ejemplos ficticios

| Solicitud | Tecnología | Aplicación / módulo | Dificultad y motivo |
| --- | --- | --- | --- |
| Agregar un horario a una publicación existente | AWS Glue | Inteligencia de Negocio | Fácil, si todos los insumos llegan a tiempo y solo cambia el horario. |
| Ajustar una ventana de carga | APEX | Inteligencia de Negocio | Medio, si hay que verificar la interacción entre carga manual y automática. |
| Conciliar dos saldos de una promoción | APEX / PL/SQL | Inversiones Comerciales | Compleja, si intervienen aprobación, distribución e integración con otro sistema. |

## 3. Continuar sin duplicar trabajo

- Selecciona el caso y prepara primero tu propio análisis: qué solicita la persona, qué solución propones y qué falta validar.
- **Un proyecto por módulo; una sesión por caso independiente.** Busca el módulo bajo `D:\CASOS`. Antes de abrir una sesión, busca el caso por número y por objetivo técnico; retoma su expediente, tarea y sesión si existen. Si no hay sesión para ese caso, ábrela dentro del proyecto del módulo. Si no existe la carpeta, pide al usuario que cree o confirme `D:\CASOS\<MÓDULO>` y la habilite como proyecto de Codex; no abras una sesión suelta ni uses otro módulo.
- **Sesiones compartidas existentes.** Si varios casos ya comparten una sesión, reutilízala y mantén un expediente, una tarea, un QA, un plan de reversión y un pase por caso. No dupliques un trabajo que ya esté iniciado. Si necesitan avanzar en paralelo, separa solo el trabajo pendiente, con referencia al mismo expediente y revisión de partida. Antes de editar o desplegar, concilia objetos compartidos para que un cambio no sobrescriba al otro. Un caso bloqueado no retiene a los demás salvo que exista una dependencia comprobada.
- Trabaja la solución con Codex en esa misma sesión: comprueba primero la vía más simple, aplica los pasos autorizados, valida el resultado y guarda la evidencia. No envíes propuestas ni avances intermedios por rutina; contacta al usuario durante el día solo para una aclaración o autorización indispensable.
- Registra decisiones, rama, commit, pruebas de TEST y siguiente paso en el registro autorizado del caso. Para retomar en otro Dot o en Codex, comparte en un canal interno la ruta al registro y la revisión exacta. Verifica que la cuenta de destino esté autorizada.
- La revisión inicial es de **solo lectura**. No cambia etapas, no aprueba ni cierra casos, no contacta a solicitantes y no modifica sistemas. Valida primero en TEST. La autorización de desarrollo no autoriza el pase. Una autorización explícita para pasar un lote cubre solo los casos y cambios comprendidos que aprueben sus controles; no autoriza un cambio de alcance. No pidas otra aprobación por rutina si ya existe la aplicable y el Ecosistema no exige una adicional.
- No publiques aquí IDs reales de casos, adjuntos, datos de clientes, secretos, enlaces internos ni identificadores de sesión. La clasificación real queda en el canal interno autorizado.

## 4. Consultar la cola por usuario con Codex

Reutiliza una sesión privada de Codex en el equipo corporativo. Este flujo usa el Ecosistema Zaimella, sin navegador, y la conexión corporativa de solo lectura aprobada para Oracle de producción.

1. Recibe `<USUARIO_APEX>` por un canal interno autorizado. Úsalo como parámetro de la consulta, no para iniciar sesión como esa persona, cambiar el contexto de seguridad ni ampliar permisos.
2. Ejecuta primero el proceso corporativo existente de **consulta de Gestión de Casos** del Ecosistema. Valida la identidad corporativa y la conexión al ambiente autorizado según su guía. Deja que el proceso resuelva la compañía y aplique los permisos; si la compañía es ambigua, no la adivines. No reconstruyas la consulta de APEX si el proceso disponible ya cubre la solicitud.
3. Conserva solo los casos abiertos **EJ** cuyo **gestor vigente** sea `<USUARIO_APEX>` (el desarrollador indicado, no el solicitante, aprobador ni la identidad autenticada) y ordénalos por **Inicio Ruta** ascendente. Revisa los detalles y solo los adjuntos autorizados de esos casos. Si el proceso no cubre algún dato, usa otra vía corporativa de solo lectura únicamente si conserva los permisos y el alcance de **APEX 105, página 100**. No descargues adjuntos de otros casos; distingue los metadatos del contenido que sí hayas leído.
4. Entrega la clasificación de la sección 2 en la sesión privada. Distingue lo verificado en la base de datos de lo observado en el código o en el correo. Si no puedes validar la equivalencia de los permisos o el estado vigente, explica el bloqueo y no presentes una cola inferida como confirmada.
5. No cambies etapas, no contactes a solicitantes ni escribas en TEST o producción. Mantén fuera de GitHub los usuarios reales, expedientes, adjuntos, consultas con datos reales, esquemas internos y datos de conexión.

### Solicitud reutilizable para Codex

> Reutiliza esta sesión. Sin navegador, ejecuta el proceso existente de consulta de Gestión de Casos del Ecosistema Zaimella para `<USUARIO_APEX>` con la conexión corporativa de solo lectura al ambiente solicitado y autorizado. Confirma etapa EJ y gestor vigente igual a `<USUARIO_APEX>`; toma únicamente los que cumplan ambos criterios, ordénalos por Inicio Ruta ascendente y revisa las solicitudes y sus adjuntos autorizados. Devuelve número, Inicio Ruta, etapa, gestor, resumen, tecnología, módulo, dificultad y motivo; indica qué no pudiste verificar y recomienda un caso sencillo. Si no puedes comprobar el alcance autorizado, explica qué falta. No modifiques sistemas ni publiques datos de casos.

## 5. Entregar y ejecutar el encargo en Codex

El **Ecosistema Zaimella es la referencia operativa obligatoria** para elegir y usar las herramientas, ejecutar el QA, preparar el pase y verificarlo. Esta guía coordina el trabajo; no reemplaza sus reglas ni autoriza excepciones. Si una vía no está documentada o autorizada, Codex registra lo que falta y no improvisa un sustituto.

Prepara el encargo después del análisis. En la sesión privada del caso; si es compartida, identifica en cada encargo qué tarea se retoma y qué otras no debe tocar:

- Indica resultado esperado, alcance, qué queda fuera, síntoma verificado y cómo reproducirlo sin exponer datos reales fuera del canal autorizado.
- Nombra los objetos confirmados y separa las hipótesis. Di qué proceso hay que reutilizar primero y cuál es la solución mínima si no existe una vía apta.
- Exige que Codex lea y siga el `AGENTS.md` y las guías del proyecto, abra los `SKILL.md` corporativos aplicables y use las herramientas, validadores y estándares del Ecosistema. En la entrega debe indicar cuáles usó y qué pruebas pudo ejecutar. Si falta una herramienta o un permiso, no debe saltarse el control.
- No uses control del escritorio, mouse, teclado ni ventanas nativas del equipo del usuario. Usa MCP autorizado para consultas y operaciones, y control acotado al navegador o Playwright para pasos web y QA. Si el procedimiento del Ecosistema prescribe MCP o consulta directa sin navegador, conserva esa vía. Si no hay un canal autorizado disponible, informa el bloqueo sin tomar control del equipo.
- Delimita qué cambios están autorizados, en qué ambiente y con qué datos de prueba. Incluye criterios de aceptación y regresión, y pide revisión exacta, evidencia, pasos de verificación y reversión. No envíes a Producción por haber autorizado el desarrollo o el QA.

### Modelo según el trabajo

| Trabajo | Opción preferida, si está disponible |
| --- | --- |
| Ajuste mecánico o puntual, causa y objeto conocidos | GPT‑6 Luna: medio para lo mecánico, alto para el ajuste; máximo si hace falta profundizar. |
| Diagnóstico o trazabilidad entre pantalla, paquete y datos | GPT‑6.1 Terra: alto; muy alto si hay dependencias o riesgo relevante. |
| Caso de alto impacto o necesidad técnica justificada | GPT‑6.2 Sol: alto, solo como excepción. |

Verifica las combinaciones disponibles en Codex. Si un caso habitual se atasca, retoma la misma sesión con Luna máximo o Terra alto según el trabajo pendiente. Un primer fallo no justifica por sí solo usar Sol. Cambiar de modelo no resuelve falta de permisos, datos ni conexión.

### Plantilla de ejecución

> Retoma `<CASO_INTERNO>` en la sesión del módulo. Objetivo: `<RESULTADO_COMPROBABLE>`. Evidencia: `<HECHOS_VERIFICADOS>`. Intervén en `<OBJETO_CONFIRMADO>`; confirma primero `<OBJETO_CANDIDATO_O_SUPUESTO>`. Reutiliza `<PROCESO_EXISTENTE>`; si no cumple, aplica `<CAMBIO_MÍNIMO>`. No hagas `<FUERA_DE_ALCANCE>`. Sigue obligatoriamente el AGENTS.md, los skills y las herramientas del Ecosistema. Trabaja en `<AMBIENTE_AUTORIZADO>` y valida `<CRITERIOS_DE_ACEPTACIÓN_Y_REGRESIÓN>`. Deja evidencia, revisión, pasos de pase, verificación y reversión. No despliegues en este encargo de desarrollo y QA; Dot coordina el pase autorizado.

### Controles según el tipo de caso

- **Validar un flujo existente.** Si la corrección ya está instalada o la solicitud solo pide comprobarla, no hagas otro pase. Codex verifica la revisión desplegada y prueba con un ejemplo aislado los estados previos, el dato transmitido y el resultado en el sistema destino. No reenvíes pedidos reales para hacer QA.
- **Cargas grandes y publicación posterior.** Conserva los originales y reutiliza las reglas, fórmulas, mapeos y homologaciones vigentes. Deriva de cada archivo los períodos y la cobertura autorizada; no reemplaces meses ausentes ni otros proveedores o locales. Si el formato exige una copia técnica, valida que no cambien los valores. Prueba en TEST, prepara respaldo y reversión antes de borrar, concilia la carga y solo entonces reprocesa la publicación autorizada para los mismos períodos. Reporta ambas etapas por separado.
- **Extender un reporte a otra compañía.** Si el alcance es acotado, utiliza el reporte y filtro existentes. Comprueba origen, permisos, cobertura y unidades por compañía; incorpora únicamente datos respaldados por la fuente. Si ya hay una conversión válida para una medida, reutilízala, pero comprueba si otras medidas la necesitan o ya vienen convertidas. Valida tanto la filial nueva como las que ya usan el reporte.
- **Cambios puntuales en datos y horarios.** En altas, conserva las filas existentes, prueba reintentos y registra qué filas cambió la operación para revertirlas sin tocar las que no le pertenecen. Para horarios, verifica primero si ya existe la ejecución solicitada y si produce el resultado; si falta, prueba que la nueva no duplique ni se solape con la actual. Si hace falta revertir datos además de la configuración, respáldalos antes del primer cambio.

## 6. QA, pase a Producción y verificación

1. **QA antes del pase.** Usa los validadores y el entorno autorizado del Ecosistema. Para un ajuste pequeño, prueba el problema reportado y un control cercano; añade pruebas de permisos, compañía, reintentos o efectos sobre datos existentes cuando el cambio los pueda afectar. Si falta una prueba necesaria, no marques el caso **Listo para pase**.
   - **Identidad de prueba, en este orden.** (1) Si la solicitud designa usuarios para el permiso, prueba con sus cuentas autorizadas en TEST y asigna allí el acceso previsto si falta. (2) Si no designa usuarios y ya existe un perfil adecuado en TEST, utilízalo; si no, identifica en Producción, en solo lectura, a un usuario con el rol adecuado y reproduce en TEST únicamente el rol y alcance necesarios, con su cuenta TEST autorizada o una equivalente. (3) Si no existe una cuenta adecuada en ninguno de los ambientes, utiliza la cuenta del desarrollador autorizado y asígnale en TEST todos los accesos necesarios para completar la prueba. No copies credenciales ni sesiones, ni suplantes identidades.
   - **Dot gestiona el acceso en TEST con Codex.** No traslades al solicitante una decisión rutinaria de QA. Usa el proceso oficial del Ecosistema para asignar, ajustar y retirar permisos o roles de prueba; aplica el menor alcance disponible que permita cubrir el caso. Registra ambiente, identidad, compañía, permisos previos, cambios y vigencia; al terminar, retira los accesos temporales y verifica la restitución. Si la herramienta rechaza el cambio por falta de facultad, coordina por el canal interno establecido sin eludir el control. Esto no autoriza cambios de permisos en Producción.
   - **Las definiciones y autorizaciones vigentes se aplican, no se vuelven a pedir.** Antes de escalar, revisa la solicitud, sus aclaraciones y el expediente privado. Dot elige con Codex la cuenta, el rol y el alcance necesarios en TEST según el orden anterior. Si la primera vía oficial no funciona, prueba otra vía oficial viable o coordina el control interno que corresponda. No pidas al líder que configure accesos, elija usuarios de prueba o vuelva a aprobar lo ya definido. Solo escala una decisión nueva e indispensable, con evidencia de lo intentado y del trabajo que continúa.
   - **Evidencia de permisos.** Distingue la prueba funcional con el desarrollador de la prueba del perfil final. Si el permiso es parte del requerimiento, comprueba un acceso permitido y otro denegado, además del aislamiento por compañía cuando corresponda. No des por probado el permiso final solo porque el administrador pudo abrir la pantalla.
2. **Listo para pase.** En la misma sesión deja: revisión o artefacto exacto, objetos afectados, ambiente, pruebas y resultados, dependencias, instrucciones de pase, verificación posterior, respaldo cuando aplique y reversión comprobada. Cada caso o cambio independiente se declara listo por separado; el QA de un componente no habilita los demás. La evidencia interna no se publica aquí.
3. **Producción.** Las únicas ventanas de mantenimiento son **12:00–14:00 y 17:30–07:00 del día siguiente**, hora de Ecuador (America/Guayaquil). Antes de la ventana, Codex deja listo el paquete de pase con la revisión aprobada, los componentes y el orden de aplicación, evidencia de QA, respaldo, reversión comprobada y verificaciones posteriores. No dejes para la ventana decisiones o preparación que puedan resolverse antes. En la tarea, deja un solo manifiesto con la ruta de los artefactos, la secuencia exacta del ejecutor oficial y los tiempos de aplicación, verificación y reversión. Dot revisa ese manifiesto antes de la ventana y ejecuta el pase autorizado cuando queda listo y hay tiempo suficiente; si falta un control, pide solo eso a Codex y sigue con los demás casos. Dot ejecuta o coordina por el Ecosistema los pases autorizados con QA aprobado. Antes de iniciar, confirma que el caso sigue en EJ con el gestor vigente indicado; verifica ambiente, revisión aprobada, alcance, reversión y tiempo suficiente para verificar o revertir antes de que cierre la ventana en curso (14:00 o 07:00). Si un control falla o el cambio excede el alcance autorizado, no lo pases. Resuelve los hallazgos con Codex y vuelve a validar la revisión corregida. No repitas un pase de resultado incierto hasta comprobar qué se aplicó. Estas ventanas regulan los pases, no el desarrollo ni el QA. Los avisos tienen su propio horario laboral.
4. **Verificación del pase.** Codex coteja la revisión desplegada y todos los componentes del manifiesto aprobado en el ambiente de Producción. Confirma que el código que requiere compilación quedó válido, sin errores, y que no quedaron nuevas dependencias invalidadas por el cambio. En cambios solo de datos o configuración, comprueba el alcance aplicado y registra la compilación como no aplicable. Guarda evidencia de la revisión, los componentes y el resultado; un despliegue que dice «éxito» no basta. Si falta algo o falla un control, no cierres el caso: aplica el plan autorizado de corrección o reversión y vuelve a verificar.
5. **Resuelto.** Tras el pase autorizado y el control técnico anterior, verifica en Producción que se cumple el resultado original y registra la evidencia. Si el pase ya se hizo, pero falta verificar, informa **Pase realizado, verificación pendiente**, no **Resuelto**. Registra esta situación en el seguimiento interno; cambiar etapas del portal requiere la autorización que corresponda. Guarda la evidencia del resultado en cuanto lo verifiques. Los avisos al líder se envían por separado de los informes diarios y solo en horario laboral, **09:00–17:00 Ecuador**: uno cuando el caso queda listo para pase (QA aprobado y paquete completo), y otro cuando queda comprobado en Producción (número, resultado y qué debe validar el solicitante). Los pases verificados fuera de horario se avisan a partir de las 09:00 de la siguiente jornada laboral. El líder coordina esa validación; Dot no contacta al solicitante ni cambia la etapa por este aviso.

## 7. Plazos y seguimiento

Avanza con Codex también fuera de horario cuando el entorno esté disponible. Para casos sencillos, la meta es **24 horas corridas desde el inicio de la atención asignada**. Hacia las 24 h revisa qué impide terminar. No dejes pasar **36 horas** sin precisar el dato, decisión, permiso o bloqueo, quién puede resolverlo y qué trabajo sigue mientras tanto. Si el cierre habitual no cae a tiempo, programa una revisión puntual. Esperar un pase ya preparado no es lo mismo que tener el desarrollo bloqueado.

### Monitorear para terminar los casos

- El Dot es responsable de llevar cada caso hasta desarrollo y QA completos y dejarlo listo para el pase. Monitorea **cada 15 minutos, 24/7**, hasta que el lote termine o se suspenda expresamente; no detengas el seguimiento al cierre del día. Para cada caso, registra la fase, el último avance verificable y el siguiente paso. Pide que Codex deje un punto de reanudación al terminar cada fase, con los archivos, revisión y pruebas ya hechos. Antes de empezar, comprueba acceso y entorno de TEST para descubrir bloqueos temprano.
- **Control de objetivo en cada revisión.** Compara el último avance, los objetos tocados, las pruebas y el siguiente paso con el objetivo, los criterios de aceptación y lo que se dejó fuera. Si confirmas un desvío, pide a Codex que pare solo ese trabajo y retome el cambio mínimo que cumple el caso. Hazlo en ese mismo control, sin esperar otro corte ni deshacer cambios ajenos. Una prueba necesaria, un respaldo o una validación obligatoria no son desvíos. Un hallazgo no amplía el alcance: si la mejora no es indispensable, déjala como propuesta separada. Si el pase incluiría cambios ajenos, no lo autorices.
- Si el trabajo sigue activo y hay evidencia de una operación larga, no lo interrumpas. Si pasan dos controles sin progreso visible, inspecciona antes de marcarlo detenido. Atiende errores o esperas explícitas en el primer control. Diferencia un fallo de herramienta, un permiso pendiente, una decisión de negocio y un equipo inaccesible; la falta de acceso no prueba que la sesión se detuvo.
- Si Codex terminó un turno y el caso sigue abierto, destraba el siguiente paso en ese mismo control. Aplica las definiciones y autorizaciones ya acordadas, resuelve las decisiones técnicas y prueba una alternativa oficial cuando haga falta. Reanuda en la misma sesión desde el último punto comprobado y verifica que Codex volvió a trabajar. Si el bloqueo afecta solo a una fase, sigue con las demás. No dupliques sesiones, no repitas una escritura de resultado incierto ni eludas controles.
- El caso solo queda **pendiente de definición** cuando falta una decisión de negocio indispensable que el solicitante autorizado debe tomar. Pide una sola definición concreta y adelanta todo lo que no dependa de ella. Si falta un acceso, el equipo está desconectado o un control técnico obligatorio impide una operación, detén solo esa operación, gestiona una alternativa o la vía oficial y registra qué evidencia permite reanudarla. No presentes un bloqueo técnico como una definición pendiente ni repitas el estado en lugar de actuar. Los pases conservan su seguimiento y ventanas por separado.

### Cómo cerrar cada revisión de 15 minutos

**Cuando la instrucción ya es clara, pasa a ejecutar.** Tras confirmar que el caso es elegible y que la acción está autorizada, entrega a Codex el objetivo, el alcance exacto y cómo verificar el resultado. Usa el skill, la herramienta y el contrato del Ecosistema que correspondan. Comprueba al inicio que existe una vía autorizada para el QA y el pase. No conviertas un encargo claro en otra ronda de análisis ni una limitación técnica en una pregunta de negocio. Si el gestor ya dio la orden en Codex, sigue ese mismo turno sin duplicarlo. Si la vía está bloqueada, registra el control concreto y la evidencia que permitiría reanudar; conserva todo lo que ya pasó pruebas. No marques el caso resuelto hasta verificar el resultado solicitado.

**Dot es responsable de llevar cada caso a un resultado verificado.** No le toca al gestor vigilar las sesiones ni avisar que se detuvieron. Mientras haya casos abiertos dentro del alcance, mantén el control cada 15 minutos, 24/7, en hora de Ecuador. Resuelve con Codex las dudas técnicas usando el expediente, lo ya acordado y el Ecosistema; cuando algo bloquee un paso, prueba una vía oficial o adelanta el trabajo independiente. Si una revisión se retrasa o el equipo se desconecta, recupera el último avance al volver y retoma el primer paso viable sin duplicar ejecuciones.

No cambies el encargo por una derivación ni abras otra sesión para el mismo trabajo. Si se agotan las vías autorizadas, distingue una decisión de negocio (pregunta al gestor solo lo indispensable) de una dependencia técnica (registra el responsable, la acción necesaria y cómo comprobarla). Cuando esa dependencia se resuelva, retoma sin esperar otro aviso del gestor. El seguimiento termina con el resultado comprobado según el objetivo del caso, con una salida de alcance confirmada o por instrucción del gestor, no porque Codex haya terminado un turno.

Por cada caso abierto deja en Actividad privada la hora Ecuador, la última evidencia, la acción tomada en ese control y qué debe ocurrir después. Reutiliza el registro del caso; no envíes un aviso si nada cambió. El control se mide por lo que se probó, se reanudó o se encaminó.

| Lo que encuentras | Lo que haces en el mismo control |
| --- | --- |
| Codex está activo | Comprueba el avance o el recibo de una ejecución larga. Registra el resultado que esperas sin duplicar la tarea. |
| El turno terminó, quedó quieto o falló | Si hay un paso seguro, encárgalo en la misma sesión. Después verifica que Codex arrancó o entregó el resultado; que el encargo se haya enviado no basta. |
| Un control técnico impide una operación | Prueba una alternativa oficial y avanza lo independiente. Si no hay otra vía, registra el obstáculo exacto, el responsable o canal oficial, la evidencia que permitirá reanudar y cuándo volverás a comprobarla. Si no conoces al responsable, identificarlo es el siguiente paso. No repitas un intento agotado. |
| Falta una decisión de negocio | Pide solo la definición indispensable que no se pueda resolver con lo ya acordado o con la evidencia disponible. Sigue con las partes independientes. |
| Codex terminó desarrollo y QA | Marca «Listo para pase» solo al comprobar el artefacto, el QA, la reversión y el procedimiento ejecutable. Mantén el pase y la verificación en Producción como hitos separados. |

**No esperes 30 minutos si ya sabes que se detuvo.** Los dos controles solo sirven para confirmar una pausa cuando Codex aún figura activo y no hay evidencia de progreso. Si el turno terminó, falló o está quieto con trabajo pendiente, retómalo en el mismo control. Antes de cerrar, verifica que produjo algo, que empezó el siguiente paso o que agotaste las vías autorizadas y registraste quién puede aportar la evidencia faltante. En el control siguiente, comprueba el resultado de lo encargado, no solo si la sesión aparece activa. Si un bloqueo crítico sigue sin vía después de 30 minutos y aún no lo comunicaste, avisa una vez en horario laboral con el impedimento concreto. No vuelvas a pedir permisos ya acordados ni repitas un intento agotado.

**Ejemplo ficticio:** Codex termina una corrección, pero todavía falta probar que se pueda revertir. El Dot encarga esa prueba en la misma sesión y confirma que empezó. Si no hay un entorno autorizado para hacerla, deja la prueba preparada, identifica la vía oficial para conseguirlo y continúa los demás casos. La corrección no se marca lista por el solo hecho de que Codex haya terminado un turno.

## 8. Reporte de las 08:30 y resumen de cierre

Cada mañana a las **08:30 de Ecuador (America/Guayaquil)**, envía en el chat privado autorizado un reporte de solo lectura de la cola y los casos asignados. Consulta el Ecosistema para verificar los casos nuevos y las sesiones de Codex para verificar el avance y el pase. Agrupa sin duplicar:

| Estado | Qué reportar |
| --- | --- |
| Nuevos | Casos que entraron desde el último corte en EJ con el gestor indicado, confirmados en la fuente oficial. El primer corte EJ es inventario inicial, no altas. |
| En ejecución | Trabajo asignado que sigue en análisis, implementación o QA; incluye el siguiente paso. |
| Listos para paso a Producción | QA aprobado y pase preparado, aún no desplegado. |
| En Producción | Pase comprobado. Indica si el resultado funcional está verificado o si queda una verificación pendiente. Un pase parcial o inválido se señala como incidencia, no como resuelto. |
| Pendientes de definición por falta de información | Qué comprobamos, qué bloquea, quién actúa y qué sigue. Distingue información de negocio, permiso y control técnico. Di expresamente si no hace falta que el usuario actúe. |

Si no puedes refrescar una fuente, indica el último estado verificado y qué falta confirmar. El reporte de la mañana no cambia etapas ni despliega. Mantén también un cierre a las **17:00 Ecuador** en días laborables. El cierre no ejecuta cambios; el seguimiento de pases opera dentro de la ventana autorizada.

Al final de la jornada, entrega un solo resumen por el canal privado autorizado. Los avisos de casos listos para pase y de resultados comprobados en Producción se envían por separado, dentro del horario laboral. En el resumen solo se consolidan, sin duplicar el aviso ni la solicitud de validación. Para los demás avances, escala durante el día solo si ya agotaste las vías con Codex y necesitas una decisión, un dato, un acceso o una autorización indispensable. Explica qué comprobaste y qué acción concreta desbloquea el caso; avanza los demás en paralelo. Incluye los casos trabajados, con número y una línea por caso, agrupados en **Resueltos**, **Listos para pase**, **En ejecución**, **Pendientes de definición** y **Con hallazgos**. Usa **Listos para pase** solo con QA aprobado y entrega preparada; usa **Resueltos** solo con el resultado verificado en Producción. En ejecución indica el siguiente paso; para un pendiente, el dato o decisión que falta; y para un hallazgo, su efecto concreto. Si un hallazgo afecta un caso que ya figura en otra categoría, enlázalo sin contarlo dos veces. Si no puedes refrescar una fuente, distingue el último estado verificado del que aún falta confirmar. Estas etiquetas de seguimiento no cambian por sí mismas las etapas del portal.

## 9. Inicio de sesión AWS para casos elegibles

- A las **08:30 Ecuador**, pide iniciar sesión solo si hay un caso abierto **EJ** del gestor vigente indicado con un tramo AWS y el perfil corporativo no está autenticado. Si ya hay acceso válido, reutilízalo. Si no se pudo confirmar la cola, no pidas acceso por inferencia.
- Sigue el gate SSO del skill AWS del Ecosistema. Usa el perfil, cuenta y rol autorizados, y realiza el acceso en el navegador, sin control del escritorio. El gestor introduce su cuenta corporativa y completa la autenticación en la pantalla segura, nunca en el chat. Confirma la identidad operativa por la vía aprobada antes de continuar. No copies credenciales, tokens ni cookies, no cambies IAM y no confundas el inicio de sesión con autorización de un cambio.
- Distingue la duración del portal de IAM Identity Center de la duración del rol AWS. Confirma las duraciones corporativas por una vía autorizada; no las deduzcas de los valores predeterminados. Usa la renovación nativa del perfil moderno `sso-session` mientras la sesión principal siga válida, si el Ecosistema lo admite. Refrescar una pestaña no amplía el límite del SSO.
- Durante el trabajo autorizado, revisa el acceso al empezar y antes de un paso crítico. Si hay una hora de vencimiento fiable y el trabajo seguirá activo, deja un solo control unos **30 minutos antes**, sin refrescos periódicos ni intentos repetidos de login. Si AWS exige entrar de nuevo, guarda el avance, pausa de forma segura y pide el paso humano únicamente si todavía hace falta. Cancela el control al terminar el trabajo o perder la asignación.

## 10. Soporte urgente sin ticket

Usa esta vía cuando el líder te entregue un chat o correo con una consulta operativa, un problema al ingresar información, un dato incorrecto o un error del sistema que necesite atención rápida. Es una entrada por separado de la cola oficial EJ. No conviertas mensajes no asignados automáticamente en trabajo ni apliques esta vía para saltarte el flujo de un caso oficial ya existente.

1. **Registra y abre la sesión.** Identifica el módulo y el alcance mínimo: qué ocurre, a quién afecta, ambiente y un ejemplo útil si está disponible. Busca primero si ya existe un caso o una sesión para el mismo incidente. Si es nuevo, asigna un ID interno como `SUP-AAAAMMDD-NN` y abre una sesión de Codex propia para esa incidencia en el proyecto del módulo. Conserva ese ID y esa sesión hasta el cierre. Si falta la carpeta del módulo, aplica la regla de la sección 3. El mensaje original, los datos y los adjuntos se mantienen en el expediente privado; no se publican.
2. **Diagnostica de inmediato.** Dot dirige el trabajo y Codex valida por el Ecosistema. Empieza por la evidencia disponible y las consultas autorizadas de solo lectura en Producción. Distingue entre error de ingreso o uso, problema de datos y defecto del sistema. Si es una consulta o un error de ingreso, no despliegues: deja al líder el hallazgo, qué corregir y cómo verificarlo, en un texto que pueda enviar al usuario.
3. **Corrige por la vía oficial si hace falta.** Para datos o código, prepara el cambio mínimo con alcance exacto, prueba en TEST, respaldo, reversión y verificación. El ID interno no reemplaza la autorización ni los controles de Producción. Si el Ecosistema admite el cambio con ese registro, evita duplicar el trámite; si exige un ticket oficial, vincula el ID interno y reutiliza el mismo expediente y sesión. Ejecuta solo en las ventanas de la sección 6. Si el impacto no permite esperar, solicita al líder una excepción explícita para ese cambio y respeta los controles corporativos; la urgencia no autoriza escrituras por sí sola.
4. **Sigue hasta dar una solución.** Mantén el próximo paso y su responsable, verifica cualquier corrección y vuelve a la misma sesión si hace falta. Informa al líder del resultado o de la respuesta para el usuario. Si tras agotar las vías seguras queda una dependencia indispensable, indica qué falta y quién puede resolverla. No contactes al solicitante ni cambies la etapa de un caso sin autorización. Si hubo pase, usa las reglas de avisos laborales de la sección 8.

## Instrucción para otro Dot

> Lee la versión vigente de esta guía en la rama `DOT`. Consulta la cola con el proceso autorizado del Ecosistema. Confirma etapa EJ y gestor vigente igual al desarrollador indicado. Solo para esos casos, define la solución mínima comprobable y entrega a Codex el encargo detallado en la sesión existente del caso dentro del proyecto del módulo. Exige estándares y QA, controla el plazo, prepara, ejecuta y verifica el pase autorizado dentro de la ventana de mantenimiento y distingue «Listo para pase» de «Resuelto». Informa al cierre por el canal privado. No publiques expedientes ni cambies etapas o ambientes fuera del alcance autorizado.
