### Daily 3. Fecha: 28/10/2026 - Hora: 21:00 p.m.

**Invitados:**

***Asistentes - (Developers) Juan Loaiza, Diego García, Yeimy Villanueva***

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [[HU02]] | Juan Loaiza | Se finalizan los ajustes de navegación de Flutter después del inicio de sesión y se validan los mensajes de respuesta del endpoint para los escenarios de autenticación. | Ninguno. | Ejecutar pruebas con credenciales válidas e inválidas, verificar la navegación y crear el PR para revisión. |
| [[HU04]] | Diego García | Se integran las funcionalidades de edición del perfil, cambio de foto y cambio de contraseña, manteniendo las validaciones de los campos y los mensajes de respuesta al usuario. | Ninguno. | Realizar pruebas integrales de actualización del perfil, validar la persistencia de los cambios y revisar el manejo de errores. |
| [[HU06]] | Yeimy Villanueva | Se integra el formulario de edición de mascota con el endpoint y se verifica el envío de los datos modificados, junto con los mensajes de éxito y error. | Ninguno. | Probar la edición con campos obligatorios completos e incompletos y verificar que los cambios se reflejen correctamente en la publicación. |
| [[HU07]] | Diego García | Se avanza en la integración del endpoint de eliminación de publicaciones con Flutter y en la validación de las postulaciones activas para controlar la eliminación de una mascota publicada. | Se requiere completar las pruebas de integración con la HU13 para garantizar el comportamiento esperado cuando existen postulaciones activas. | Finalizar la confirmación de eliminación, mostrar las advertencias correspondientes y comprobar que las publicaciones eliminadas no aparezcan en el listado público. |
| [[HU11]] | Diego García | Se avanza en la conexión de la pantalla de detalle de mascota con el endpoint, contemplando la información de la publicación, la galería de fotos y los datos públicos del dador. | Se requiere validar la respuesta del endpoint y la integración con la información relacionada con la HU13. | Completar las pruebas de visualización del detalle, verificar la carga de las fotografías y asegurar que no se expongan datos de contacto del dador. |

### Daily 2. Fecha: 20/10/2026 - Hora: 21:00 p.m.

**Invitados:**

***Asistentes - (Developers) Juan Loaiza, Diego García, Yeimy Villanueva***

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [[HU02]] | Juan Loaiza | Se ajusta la navegación de Flutter hacia la pantalla de inicio después de iniciar sesión y se gestionan los mensajes de respuesta del endpoint. | Ninguno. | Realizar pruebas de inicio de sesión con diferentes escenarios y crear el PR para revisión. |
| [[HU04]] | Diego García | Se implementa el cambio de foto de perfil y el formulario de cambio de contraseña, complementando las funcionalidades de consulta y edición del perfil. | Ninguno. | Ejecutar pruebas de punta a punta para verificar la actualización de los datos personales, la foto de perfil y la contraseña. |
| [[HU06]] | Yeimy Villanueva | Se conecta el formulario de edición de mascota con el endpoint correspondiente y se incorporan mensajes de éxito y error al guardar los cambios. | Ninguno. | Validar la edición de los datos de la mascota, incluyendo los campos obligatorios y la persistencia de los cambios. |
| [[HU07]] | Diego García | Se implementa el endpoint de eliminación de publicaciones de mascotas, verificando la existencia de postulaciones activas y preparando la respuesta para informar al usuario. | Se requiere validar el comportamiento con las postulaciones de la HU13; se mantiene la coordinación con Yeimy. | Integrar la eliminación con Flutter, mostrar la advertencia cuando existan postulaciones activas y verificar que la publicación deje de aparecer en el listado público. |
| [[HU11]] | Diego García | Se implementa el endpoint de detalle de mascota, incluyendo la información pública de la publicación, la galería de fotos y los datos permitidos del dador. | Se requiere verificar la disponibilidad de los datos de postulación de la HU13 y validar que no se exponga información de contacto del dador. | Conectar la pantalla de detalle de Flutter con el endpoint y validar la visualización de las fotos, los datos de la mascota y la información pública del dador. |



### Daily 1. Fecha: 19/10/2026 - Hora: 21:00 p.m.

**Invitados :**

***Asistentes - (Developers) Juan Loaiza, Diego García, Yeimy Villanueva***

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [[HU02]] | Juan Loaiza | Se conecta la pantalla de login de Flutter con el endpoint, con mensajes para credenciales inválidas y cuenta bloqueada. | Ninguno. | Ajustar la navegación a la pantalla de inicio después de iniciar sesión y crear el PR. |
| [[HU04]] | Diego García | Se construye la pantalla de perfil en Flutter en modo consulta y se habilita el modo edición de nombre, teléfono y ubicación con validaciones (correo en solo lectura). | Ninguno. | Implementar en Flutter el cambio de foto de perfil y el cambio de contraseña, y probar de punta a punta. |
| [[HU06]] | Yeimy Villanueva | Se construye la pantalla de edición de mascota en Flutter, cargando los datos actuales de la publicación. | Ninguno. | Conectar el guardado al endpoint de edición y mostrar mensajes de éxito/error. |
| [[HU07]] | Diego García | Se incorpora la HU07 al Sprint. Se analiza la historia y su mockup, y se revisan el módulo de mascotas (HU05) y las postulaciones (HU13), necesarias para la advertencia y la notificación a los candidatos. | Ninguno. Se depende de las postulaciones de la HU13; se coordina con Yeimy. | Crear el endpoint de eliminación de la publicación, que la retire del listado público y verifique si tiene postulaciones activas. |
| [[HU11]] | Diego García | Se incorpora la HU11 al Sprint. Se analiza la historia y su mockup, y se revisan los módulos de mascotas (HU05) y de postulación (HU13) sobre los que se construye la ficha de detalle. | Ninguno. Se depende del estado de postulación de la HU13; se coordina con Yeimy. | Crear el endpoint de detalle de mascota con su galería de fotos y los datos públicos del dador (nombre, foto y fecha de registro, sin contacto). |