# Historias de usuario de MediCitas

Prioridades MoSCoW: **Must** (imprescindible), **Should** (importante), **Could** (deseable), **Won't** (fuera de alcance actual).

## 1. Registro de paciente

**Historia:** <<Como paciente quiero registrarme en el sistema para poder agendar y consultar mis citas médicas.>>

**Prioridad:** Must

**Criterios de aceptación:**
- En la pantalla de registro, al diligenciar nombre, documento, correo, teléfono y contraseña y hacer clic en «Registrarme», aparece el mensaje «Registro exitoso» y se habilita el ingreso al sistema.
- Si un campo obligatorio queda vacío o el correo ya está registrado, la pantalla muestra un mensaje de error junto al campo afectado y no se crea la cuenta.

## 2. Inicio de sesión

**Historia:** <<Como usuario del sistema (paciente, médico o secretaría) quiero iniciar sesión con mi correo y contraseña para acceder a las opciones de mi rol.>>

**Prioridad:** Must

**Criterios de aceptación:**
- En la pantalla de ingreso, al escribir un correo y una contraseña válidos y hacer clic en «Ingresar», se muestra el menú correspondiente a mi rol.
- Si las credenciales son incorrectas, aparece en pantalla el mensaje «Correo o contraseña incorrectos» y no se muestra el menú principal.

## 3. Recuperación de contraseña

**Historia:** <<Como paciente quiero recuperar mi contraseña olvidada para volver a ingresar a mi cuenta sin ayuda de la secretaría.>>

**Prioridad:** Should

**Criterios de aceptación:**
- Desde la pantalla de ingreso, al hacer clic en «¿Olvidó su contraseña?», se muestra un formulario donde puedo digitar mi correo y solicitar el restablecimiento.
- Después de enviar la solicitud, la pantalla confirma con el mensaje «Le hemos enviado las instrucciones a su correo» sin revelar si la cuenta existe o no.

## 4. Consultar y editar mi perfil

**Historia:** <<Como paciente quiero ver y editar mis datos personales para mantener actualizada la información de mis citas.>>

**Prioridad:** Could

**Criterios de aceptación:**
- En la pantalla «Mi perfil» se muestran mis datos registrados (nombre, documento, correo, teléfono) en campos de solo lectura hasta que hago clic en «Editar».
- Al modificar el teléfono y hacer clic en «Guardar», la pantalla muestra «Datos actualizados» y el nuevo teléfono queda visible al volver a abrir «Mi perfil».

## 5. Agendar una cita

**Historia:** <<Como paciente quiero agendar una cita médica desde el sistema para obtener atención en la fecha y sede que mejor me convenga.>>

**Prioridad:** Must

**Criterios de aceptación:**
- En el formulario «Agendar cita» puedo seleccionar especialidad, médico, sede, fecha y hora, y al hacer clic en «Confirmar cita» aparece el mensaje «Cita agendada» con el número de la cita.
- Si el horario elegido ya está ocupado, la pantalla muestra «Horario no disponible» y permite seleccionar otra hora sin crear la cita.

## 6. Consultar mis citas

**Historia:** <<Como paciente quiero consultar el listado de mis citas para conocer cuáles tengo programadas.>>

**Prioridad:** Must

**Criterios de aceptación:**
- Al ingresar a «Mis citas», se muestra una tabla con fecha, hora, médico, especialidad, sede y estado de cada una de mis citas.
- La tabla incluye un filtro por estado (programada, cancelada, cumplida) que al aplicarse deja visible solo las citas con ese estado.

## 7. Cancelar una cita

**Historia:** <<Como paciente quiero cancelar una cita programada para liberar el horario cuando ya no puedo asistir.>>

**Prioridad:** Should

**Criterios de aceptación:**
- En la fila de una cita programada de «Mis citas» aparece el botón «Cancelar»; al hacer clic y confirmar, el estado cambia a «Cancelada» en la tabla.
- Una cita cancelada deja de ofrecerse como horario disponible al agendar una nueva cita con el mismo médico.

## 8. Reprogramar una cita

**Historia:** <<Como paciente quiero reprogramar una cita para cambiar la fecha o la hora sin tener que agendarla de nuevo.>>

**Prioridad:** Should

**Criterios de aceptación:**
- Al hacer clic en «Reprogramar» en una cita programada, se abre un formulario con la fecha, hora y médico actuales listos para modificar.
- Al guardar una nueva fecha y hora disponibles, la tabla «Mis citas» muestra los datos actualizados y el mensaje «Cita reprogramada».

## 9. Ver la agenda del día

**Historia:** <<Como médico quiero ver mi agenda del día para conocer los pacientes y horarios que debo atender.>>

**Prioridad:** Must

**Criterios de aceptación:**
- Al ingresar a «Mi agenda», se muestra la fecha actual y una tabla con las citas del día ordenadas por hora, con nombre del paciente, sede y estado.
- Al seleccionar otra fecha en el calendario de la pantalla, la tabla actualiza y muestra únicamente las citas de esa fecha.

## 10. Consultar el historial clínico de un paciente

**Historia:** <<Como médico quiero consultar el historial clínico del paciente que atiendo para tomar decisiones con base en su información médica.>>

**Prioridad:** Must

**Criterios de aceptación:**
- Desde la cita de un paciente en «Mi agenda», al hacer clic en «Ver historial», se abre una pantalla con sus notas médicas, diagnósticos y fechas de atención anteriores.
- Si el paciente no tiene registros clínicos, la pantalla muestra el mensaje «El paciente no tiene historial registrado» en lugar de una tabla vacía.

## 11. Registrar una cita desde la secretaría

**Historia:** <<Como secretaria quiero registrar la cita de un paciente que llega o llama para dejar constancia de su solicitud en la agenda del médico.>>

**Prioridad:** Must

**Criterios de aceptación:**
- En el formulario «Nueva cita» de la secretaría puedo buscar al paciente por documento, seleccionar médico, sede, fecha y hora, y al guardar aparece «Cita registrada» en pantalla.
- La cita registrada queda visible en la agenda del médico seleccionado y en el listado de citas del paciente.

## 12. Buscar citas y pacientes

**Historia:** <<Como secretaria quiero buscar citas y pacientes para responder rápidamente las solicitudes que recibo por teléfono o en persona.>>

**Prioridad:** Should

**Criterios de aceptación:**
- En la pantalla de búsqueda puedo digitar un número de documento o un número de cita y, al hacer clic en «Buscar», se muestra una tabla con los resultados coincidentes.
- Si no hay coincidencias, aparece el mensaje «No se encontraron resultados» y el campo de búsqueda conserva lo digitado para poder corregirlo.

## 13. Generar reportes

**Historia:** <<Como secretaria quiero generar reportes de citas para entregar a la IPS un resumen de la actividad de la agenda.>>

**Prioridad:** Could

**Criterios de aceptación:**
- En la pantalla «Reportes» puedo elegir un rango de fechas y hacer clic en «Generar» para ver una tabla con el total de citas agrupadas por médico y por estado.
- Al cambiar el rango de fechas y volver a generar, la tabla muestra solo las citas dentro del nuevo rango.
