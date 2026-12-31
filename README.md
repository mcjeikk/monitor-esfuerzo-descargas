# Monitor de esfuerzo

Instaladores y actualizaciones de Monitor de esfuerzo para Windows y macOS.

**[Descargar la última versión estable](https://github.com/mcjeikk/monitor-esfuerzo-descargas/releases/latest)**

En la sección **Assets** de la versión, elige el archivo que corresponda a tu equipo. El número de versión forma parte del nombre.

| Equipo | Instalador |
| --- | --- |
| Windows 10 u 11 | Archivo que comienza con `MonitorEsfuerzo-Setup-` y termina en `.exe` |
| Mac con Apple Silicon, instalación en tu cuenta | Archivo que termina en `-Instalador-AppleSilicon.pkg` |
| Mac con Intel o Apple Silicon, instalación para el equipo | Archivo que termina en `-macOS.pkg` |

Los paquetes de Mac requieren macOS 14.2 o posterior. La instalación para el equipo puede solicitar una cuenta administradora.

## Si ya tienes el monitor

Abre **Estado del monitor → Actualizaciones → Buscar ahora** y pulsa **Actualizar** cuando aparezca el aviso. Si tienes una llamada en curso o cambios pendientes, termina la llamada y completa tus ediciones antes de continuar. No hace falta desinstalar la versión anterior.

Los archivos `.sha256` permiten comprobar las descargas. Para consultar las novedades de cada entrega, abre el [historial de versiones](https://github.com/mcjeikk/monitor-esfuerzo-descargas/releases).

## Reuniones próximas

Desde la [versión 0.13.65](https://github.com/mcjeikk/monitor-esfuerzo-descargas/releases/tag/v0.13.65) puedes pulsar **Descartar** junto a una reunión próxima en **Tu día**. La cita sigue en Outlook. Para recuperarla, abre **Actividades descartadas** y elige **Volver a mostrar**. Esta acción solo afecta a la cita elegida.

## Archivar tableros

Desde la [versión 0.13.66](https://github.com/mcjeikk/monitor-esfuerzo-descargas/releases/tag/v0.13.66) puedes archivar un proyecto desde **Estado del monitor → Tableros**. En **Tu día** sus tareas quedan disponibles para consulta y sus horas siguen sumando en cada jornada. Para recuperar un tablero que antes habías ocultado, elige **Privacidad avanzada → Pasar a archivados** y pulsa **Guardar tableros**.

## Actualizar tareas y calendario

En **Tu día**, pulsa **Actualizar tareas** junto a la fecha para consultar el trabajo de la jornada. Si recibiste una invitación para hoy, pulsa **Actualizar calendario** en la fila **Calendario**. Con Outlook conectado, el monitor pide una copia nueva y consulta las tareas de hoy al mismo tiempo, aunque la última actualización haya sido hace unos segundos.

El flujo estándar se ejecuta de lunes a viernes, de 07:00 a 19:30 (hora de Colombia), cada 30 minutos. Puedes solicitar una copia en cualquier momento. Las reuniones canceladas se excluyen de las sugerencias y del contador, aunque antes las hayas aceptado. Las tareas y las horas ya registradas se conservan.

Si OneDrive tarda, puedes seguir trabajando o cancelar la espera. Si estás editando, **Ver actualización** te permite decidir si reemplazas los cambios sin registrar.

## Consultar el historial

En **Tu día → Ayuda → Llamadas y registros** puedes consultar las llamadas y los cambios de otras fechas sin perder el borrador. Para revisar un envío del día, elige **Ver detalle** en la fila **Registros**.

## Registrar una reunión del día

Si abriste **Tu día** antes de una reunión, puedes sumar el tiempo a su tarea cuando ya empezó. Revisa las horas, la descripción y el estado antes de confirmar. Si cambia el horario durante la edición, el monitor muestra el horario anterior y el nuevo para que revises la suma.

## Cambiar de sprint y reprogramar tareas

Al pulsar **+ Agregar tarea**, el borrador se abre con la descripción y los campos del tablero a la vista. El cursor queda en el título. Puedes plegar y volver a abrir la tarea con la flecha sin perder lo escrito.

Al desplegar una tarea de un tablero por sprints, pulsa **Cambiar sprint** y elige el destino. Si dejas **Mantener PB**, la tarea cambia de sprint y conserva su PB y sus fechas. Para cambiar también el PB, elígelo en la lista del nuevo sprint o búscalo por número.

En **Mantener** puedes consultar las fechas del sprint actual. **Mantener PB** muestra también el nombre y el sprint del PB si están disponibles. Si falta espacio, el detalle aparece debajo del selector.

Cuando cambias **Fecha de inicio**, la fecha del título se ajusta si sigue la plantilla del tablero. Revisa el nuevo título y el destino antes de confirmar. **Deshacer** recupera los valores guardados.

## Preparar la jornada

En **Tu día**, abre **+ Agregar tarea** en el tablero que corresponda. Puedes anotar una estimación y empezar con 0 h ejecutadas. Elegirás cuándo finalizar la tarea. Si ya empezó una reunión, también puedes crearla en ejecución con 0 h y añadir el tiempo después.

**Reuniones próximas** aparece desplegada al entrar. Cada tablero vacío indica cómo crear la primera tarea. Cuando eliges otra fecha, el monitor consulta la agenda en segundo plano y reintenta una vez si OneDrive se demora.
