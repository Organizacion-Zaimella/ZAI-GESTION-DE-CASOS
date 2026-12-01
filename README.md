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

## 2. Clasificar y recomendar

Para cada caso registra **número, Inicio Ruta, etapa verificada, solicitud, tecnología, aplicación o módulo, dificultad y motivo**. Indica qué falta comprobar. La tecnología puede ser AWS, APEX, PL/SQL u otra; el módulo puede ser Ventas, Inversiones Comerciales, Trade o Inteligencia de Negocio.

| Dificultad | Criterio |
| --- | --- |
| Fácil | Cambio acotado en algo existente, dependencias conocidas y una prueba clara. |
| Medio | Requiere diagnóstico o comprobar el impacto en otro proceso. |
| Compleja | Cruza sistemas, fuentes o reglas; exige conciliación o pruebas más amplias. |

Mantén la cola en orden de antigüedad. Recomienda por separado un caso fácil para el piloto y explica qué falta confirmar antes de empezarlo.

### Ejemplos ficticios

| Solicitud | Tecnología | Aplicación / módulo | Dificultad y motivo |
| --- | --- | --- | --- |
| Agregar un horario a una publicación existente | AWS Glue | Inteligencia de Negocio | Fácil, si todos los insumos llegan a tiempo y solo cambia el horario. |
| Ajustar una ventana de carga | APEX | Inteligencia de Negocio | Medio, si hay que verificar la interacción entre carga manual y automática. |
| Conciliar dos saldos de una promoción | APEX / PL/SQL | Inversiones Comerciales | Compleja, si intervienen aprobación, distribución e integración con otro sistema. |

## 3. Continuar sin duplicar trabajo

- Mantén un solo proceso de revisión y reutiliza el proyecto existente del área. Cuando se elija un caso, busca el registro, la tarea técnica o la sesión antes de crear otro.
- Registra decisiones, rama, commit, pruebas de TEST y siguiente paso en el registro autorizado del caso. Para retomar en otro Dot o en Codex, comparte en un canal interno la ruta al registro y la revisión exacta. Verifica que la cuenta de destino esté autorizada.
- La revisión inicial es de **solo lectura**. No cambia etapas, no aprueba ni cierra casos, no contacta a solicitantes y no modifica sistemas. Cuando se autorice trabajar un caso concreto, valida primero en TEST; producción exige una decisión separada.
- No publiques aquí IDs reales de casos, adjuntos, datos de clientes, secretos, enlaces internos ni identificadores de sesión. La clasificación real queda en el canal interno autorizado.

## Instrucción para otro Dot

> Lee la guía de la rama DOT. Verifica en el portal autorizado los casos RI, ordénalos por Inicio Ruta y abre su detalle. Clasifica por tecnología, módulo y dificultad. Justifica cada nivel, indica qué no pudiste confirmar y recomienda un piloto sencillo. No cambies etapas ni sistemas. Si te pido atender un caso, recupera primero el trabajo existente.
