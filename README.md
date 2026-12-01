# Resolución de casos con Dot

Guía de Zaimella para revisar y clasificar solicitudes de soporte con Dot y retomar el trabajo técnico con Codex. El portal de casos es la fuente oficial; este repositorio documenta el proceso, no contiene expedientes.

## 1. Revisar la cola

1. Entra al portal de **Gestión de casos → Mesa de Trabajo → Mis Casos → Abiertos** con una sesión corporativa autorizada. Usa el resumen diario de Gestión de casos como referencia; si hay diferencias, verifica la etapa y el historial en el portal.
2. En la primera revisión, toma **solo RI** y ordena de más antiguo a más reciente por **Inicio Ruta**. Abre el caso desde el título y revisa la solicitud y los adjuntos a los que tengas acceso.
3. Si no puedes confirmar una etapa o un detalle, indícalo como pendiente. No presentes un estado anterior como actual.

| Etapa | Significado | Cómo tratarla |
| --- | --- | --- |
| RI | Requerimiento aún no atendido | Incluir en la clasificación inicial. |
| EJ | En ejecución | Retomar el trabajo existente cuando se indique. No duplicarlo. |
| CI | Cerrado o finalizado | Excluir, aunque figure en Abiertos. |

## 2. Clasificar y definir la solución

Para cada caso registra **número, Inicio Ruta, etapa verificada, solicitud, tecnología, aplicación o módulo, dificultad y motivo**. Indica qué falta comprobar. La tecnología puede ser AWS, APEX, PL/SQL u otra; el módulo puede ser Ventas, Inversiones Comerciales, Trade o Inteligencia de Negocio.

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
4. Si falta información, revisa el expediente y pide a Codex verificaciones concretas en código, aplicación o base de datos. Pregunta al usuario solo por un dato o decisión que no puedas deducir con evidencia y que cambie la solución. Documenta la respuesta en el registro privado y continúa con lo que no dependa de ella.

### Ejemplos ficticios

| Solicitud | Tecnología | Aplicación / módulo | Dificultad y motivo |
| --- | --- | --- | --- |
| Agregar un horario a una publicación existente | AWS Glue | Inteligencia de Negocio | Fácil, si todos los insumos llegan a tiempo y solo cambia el horario. |
| Ajustar una ventana de carga | APEX | Inteligencia de Negocio | Medio, si hay que verificar la interacción entre carga manual y automática. |
| Conciliar dos saldos de una promoción | APEX / PL/SQL | Inversiones Comerciales | Compleja, si intervienen aprobación, distribución e integración con otro sistema. |

## 3. Continuar sin duplicar trabajo

- Selecciona el caso y prepara primero tu propio análisis: qué solicita la persona, qué solución propones y qué falta validar.
- En el equipo corporativo, busca el módulo en los proyectos de casos bajo `D:\CASOS`. Reutiliza el proyecto, el registro técnico y la sesión de Codex del caso si existen. Si existe el proyecto del módulo, pero no hay sesión para ese caso, abre una allí. Si no existe la carpeta del módulo, pide al usuario que cree o confirme `D:\CASOS\<MÓDULO>` y la habilite como proyecto de Codex; no abras una sesión suelta ni uses el módulo equivocado.
- Trabaja la solución con Codex en esa misma sesión: comprueba primero la vía más simple, aplica los pasos autorizados, valida el resultado y guarda la evidencia. No envíes propuestas ni avances intermedios por rutina; contacta al usuario durante el día solo para una aclaración o autorización indispensable.
- Registra decisiones, rama, commit, pruebas de TEST y siguiente paso en el registro autorizado del caso. Para retomar en otro Dot o en Codex, comparte en un canal interno la ruta al registro y la revisión exacta. Verifica que la cuenta de destino esté autorizada.
- La revisión inicial es de **solo lectura**. No cambia etapas, no aprueba ni cierra casos, no contacta a solicitantes y no modifica sistemas. Cuando se autorice trabajar un caso concreto, valida primero en TEST; producción exige una decisión separada.
- No publiques aquí IDs reales de casos, adjuntos, datos de clientes, secretos, enlaces internos ni identificadores de sesión. La clasificación real queda en el canal interno autorizado.

## 4. Consultar la cola por usuario con Codex

Reutiliza una sesión privada de Codex en el equipo corporativo. Este flujo usa el Ecosistema Zaimella, sin navegador, y la conexión corporativa de solo lectura aprobada para Oracle de producción.

1. Recibe `<USUARIO_APEX>` por un canal interno autorizado. Úsalo como parámetro de la consulta, no para iniciar sesión como esa persona, cambiar el contexto de seguridad ni ampliar permisos.
2. Ejecuta primero el proceso corporativo existente de **consulta de Gestión de Casos** del Ecosistema. Valida la identidad corporativa y la conexión al ambiente autorizado según su guía. Deja que el proceso resuelva la compañía y aplique los permisos; si la compañía es ambigua, no la adivines. No reconstruyas la consulta de APEX si el proceso disponible ya cubre la solicitud.
3. Para la revisión inicial, conserva solo los pendientes en **RI** y ordénalos por **Inicio Ruta** ascendente. Revisa los detalles y solo los adjuntos autorizados de esos casos. Si el proceso no cubre algún dato, usa otra vía corporativa de solo lectura únicamente si conserva los permisos y el alcance de **APEX 105, página 100**. No descargues adjuntos de otros casos; distingue los metadatos del contenido que sí hayas leído.
4. Entrega la clasificación de la sección 2 en la sesión privada. Distingue lo verificado en la base de datos de lo observado en el código o en el correo. Si no puedes validar la equivalencia de los permisos o el estado vigente, explica el bloqueo y no presentes una cola inferida como confirmada.
5. No cambies etapas, no contactes a solicitantes ni escribas en TEST o producción. Mantén fuera de GitHub los usuarios reales, expedientes, adjuntos, consultas con datos reales, esquemas internos y datos de conexión.

### Solicitud reutilizable para Codex

> Reutiliza esta sesión. Sin navegador, ejecuta el proceso existente de consulta de Gestión de Casos del Ecosistema Zaimella para `<USUARIO_APEX>` con la conexión corporativa de solo lectura al ambiente solicitado y autorizado. Toma solo los pendientes en RI, ordena por Inicio Ruta ascendente y revisa las solicitudes y sus adjuntos autorizados. Devuelve número, Inicio Ruta, etapa, resumen, tecnología, módulo, dificultad y motivo; indica qué no pudiste verificar y recomienda un caso sencillo. Si no puedes comprobar el alcance autorizado, explica qué falta. No modifiques sistemas ni publiques datos de casos.

## 5. Resumen de cierre

Al final de la jornada, entrega un solo resumen por el canal privado autorizado. Incluye los casos trabajados, con número y una línea por caso, agrupados en **Resueltos**, **En ejecución**, **Pendientes de definición** y **Con hallazgos**. Un caso es resuelto solo si el resultado solicitado está verificado en el ambiente correspondiente. En ejecución indica el siguiente paso; para un pendiente, el dato o decisión que falta; y para un hallazgo, su efecto concreto. Si un hallazgo afecta un caso que ya figura en otra categoría, enlázalo sin contarlo dos veces. Si no puedes refrescar una fuente, distingue el último estado verificado del que aún falta confirmar. Estas etiquetas de seguimiento no cambian por sí mismas las etapas del portal.

## Instrucción para otro Dot

> Lee esta guía y consulta la cola con el proceso autorizado del Ecosistema. Empieza por la solución comprobable más sencilla, trabaja con Codex en la sesión del módulo y pregunta solo por aclaraciones o autorizaciones indispensables. Valida antes de declarar resuelto. Informa al cierre por el canal privado, sin cambiar etapas ni sistemas fuera del alcance autorizado.
