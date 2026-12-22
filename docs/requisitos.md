# Requisitos funcionales de MediCitas

| Código | Descripción | HU de origen | Prioridad |
|--------|-------------|--------------|-----------|
| RF-01 | <<El sistema debe registrar pacientes con nombre, documento, correo, teléfono y contraseña, validar los campos obligatorios y el correo duplicado, y mostrar la confirmación o el error en pantalla.>> | HU-01 | Must |
| RF-02 | <<El sistema debe validar el correo y la contraseña al ingresar y mostrar el menú correspondiente al rol del usuario (paciente, médico o secretaría), o el mensaje de credenciales incorrectas.>> | HU-02 | Must |
| RF-03 | <<El sistema debe ofrecer la recuperación de contraseña desde el ingreso, recibir el correo del paciente y confirmar en pantalla el envío de instrucciones sin revelar si la cuenta existe.>> | HU-03 | Should |
| RF-04 | <<El sistema debe mostrar los datos personales del paciente en «Mi perfil» en solo lectura hasta que seleccione «Editar», y permitir guardar los cambios con confirmación en pantalla.>> | HU-04 | Could |
| RF-05 | <<El sistema debe permitir agendar citas seleccionando especialidad, médico, sede, fecha y hora, asignar un número de cita y rechazar los horarios ocupados con el mensaje «Horario no disponible».>> | HU-05 | Must |
| RF-06 | <<El sistema debe mostrar el listado de citas del paciente con fecha, hora, médico, especialidad, sede y estado, y filtrarlas por estado.>> | HU-06 | Must |
| RF-07 | <<El sistema debe permitir cancelar una cita programada previa confirmación, actualizar su estado a «Cancelada» y liberar el horario para una nueva cita.>> | HU-07 | Should |
| RF-08 | <<El sistema debe permitir reprogramar una cita programada desde un formulario con la fecha, hora y médico actuales, y actualizar la tabla al guardar un horario disponible.>> | HU-08 | Should |
| RF-09 | <<El sistema debe mostrar al médico su agenda ordenada por hora con el paciente, la sede y el estado, y actualizar la tabla al seleccionar otra fecha.>> | HU-09 | Must |
| RF-10 | <<El sistema debe permitir al médico consultar el historial clínico del paciente desde su agenda, mostrando notas, diagnósticos y fechas de atención, o el mensaje de historial vacío.>> | HU-10 | Must |
| RF-11 | <<El sistema debe permitir a la secretaría registrar citas buscando al paciente por documento y seleccionando médico, sede, fecha y hora, con confirmación y reflejo en la agenda del médico y en el listado del paciente.>> | HU-11 | Must |
| RF-12 | <<El sistema debe permitir a la secretaría buscar citas y pacientes por documento o número de cita, mostrar los resultados coincidentes y avisar cuando no haya resultados.>> | HU-12 | Should |
| RF-13 | <<El sistema debe permitir a la secretaría generar un reporte de citas por rango de fechas con totales agrupados por médico y por estado, actualizando la tabla al cambiar el rango.>> | HU-13 | Could |
