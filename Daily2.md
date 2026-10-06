## Daily's Sprint 2

---

<!-- ### Daily 5. Fecha: 19/10/2026 - Hora: 21:00 p.m.

**Invitados :**

***Asistentes - (Developers) Juan Loaiza, Diego García, Yeimy Villanueva***

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [[HU02]] | Juan Loaiza | Se finaliza la HU02: inicio de sesión funcionando de punta a punta y se crea el PR hacia develop. | Ninguno. | Apoyar la integración de la sesión del usuario con la HU04. |
| [[HU03]] | Juan Loaiza | Se construyen las pantallas de solicitud y cambio de contraseña en Flutter y se integran con el backend. | Ninguno. | Realizar pruebas finales y crear el PR de la HU03. |
| [[HU04]] | Diego García | Se habilita la edición del perfil en Flutter con validación en el cliente y mensaje de confirmación. Se prueba de punta a punta (front, back y BD). | Ninguno. | Reemplazar el id temporal por el usuario autenticado de la HU02 cuando esté en develop y crear el PR. |
| [[HU06]] | Yeimy Villanueva | Se conecta el guardado de la edición con el endpoint y se prueba de punta a punta. | Ninguno. | Crear el PR de la HU06 y revisar las HU del siguiente sprint. |  -->

---

### Daily 4. Fecha: 14/10/2026 - Hora: 21:00 p.m.

**Invitados :**

***Asistentes - (Developers) Juan Loaiza, Diego García, Yeimy Villanueva***

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [[HU02]] | Juan Loaiza | Se conecta la pantalla de login de Flutter con el endpoint, con mensajes para credenciales inválidas y cuenta bloqueada. | Ninguno. | Ajustar la navegación a la pantalla de inicio después de iniciar sesión. |
| [[HU03]] | Juan Loaiza | Se resuelve la configuración del correo y se crea el endpoint de cambio de contraseña validando el token. | Ninguno. | Construir las pantallas de recuperación de contraseña en Flutter. |
| [[HU04]] | Diego García | Se construye la pantalla de perfil en Flutter que consume el endpoint de consulta y muestra los datos del usuario. | Ninguno. | Habilitar el modo edición en la pantalla con validaciones y mensajes de error. |
| [[HU06]] | Yeimy Villanueva | Se construye la pantalla de edición de mascota en Flutter, cargando los datos actuales de la publicación. | Ninguno. | Conectar el guardado al endpoint de edición y mostrar mensajes de éxito/error. |

---

### Daily 3. Fecha: 12/10/2026 - Hora: 21:00 p.m.

**Invitados :**

***Asistentes - (Developers) Juan Loaiza, Diego García, Yeimy Villanueva***

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [[HU02]] | Juan Loaiza | Se implementa el bloqueo de la cuenta tras intentos fallidos y se construye la pantalla de inicio de sesión en Flutter. | Ninguno. | Conectar la pantalla de login con el endpoint y manejar los mensajes de error. |
| [[HU03]] | Juan Loaiza | Se configura el envío del correo con el enlace de recuperación de contraseña. | Problemas con la configuración del servidor de correo (SMTP). | Resolver la configuración del correo y crear el endpoint de cambio de contraseña. |
| [[HU04]] | Diego García | Se crea el endpoint PUT de edición del perfil con validaciones (campos obligatorios, formato de correo y teléfono) y mensajes en español. Se prueba desde Swagger. | Ninguno. | Construir la pantalla de perfil en Flutter en modo consulta. |
| [[HU06]] | Yeimy Villanueva | Se implementa la gestión de fotos en la edición (agregar y quitar) validando formato JPG/PNG, tamaño máximo de 5 MB y el límite de 1 a 6 fotos. | Ninguno. | Construir la pantalla de edición de mascota en Flutter. |

---

### Daily 2. Fecha: 07/10/2026 - Hora: 21:00 p.m.

**Invitados :**

***Asistentes - (Developers) Juan Loaiza, Diego García, Yeimy Villanueva***

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [[HU02]] | Juan Loaiza | Se desarrolla el endpoint POST de inicio de sesión en Quarkus, que valida el correo y la contraseña contra la BD. | Ninguno. | Implementar el bloqueo de cuenta tras intentos fallidos y la pantalla de login en Flutter. |
| [[HU03]] | Juan Loaiza | Se crea el endpoint para solicitar la recuperación de contraseña y generar el token con tiempo de vigencia. | Ninguno. | Configurar el envío del correo con el enlace de recuperación. |
| [[HU04]] | Diego García | Se crea el módulo de perfil en Quarkus con el endpoint GET de consulta de datos del usuario. Mientras se termina la HU02, se usa un id enviado desde el front como punto temporal. | Ninguno. Se depende de la HU02 para obtener el usuario autenticado; se trabaja con un id temporal. | Crear el endpoint PUT de edición del perfil con sus validaciones. |
| [[HU06]] | Yeimy Villanueva | Se desarrolla el endpoint PUT de edición de los datos de la mascota, reutilizando el módulo de mascotas de la HU05. | Ninguno. | Permitir agregar y quitar fotos en la edición respetando las reglas de la HU05. |

---

### Daily 1. Fecha: 05/10/2026 - Hora: 21:00 p.m.

**Invitados :**

***Asistentes - (Developers) Juan Loaiza, Diego García, Yeimy Villanueva***

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [[HU02]] | Juan Loaiza | Se revisa y aprueba el PR de la HU05 (merge a develop). Se inicia el análisis de la HU02 y del manejo de sesión. | Ninguno. | Desarrollar el endpoint de inicio de sesión en Quarkus. |
| [[HU03]] | Juan Loaiza | Se analiza el flujo de recuperación de contraseña (enlace por correo con vigencia limitada). | Ninguno. | Crear el endpoint de solicitud de recuperación y el token. |
| [[HU04]] | Diego García | Se migra el entorno de desarrollo a un equipo nuevo y se actualiza la rama diegogarcia con develop (HU05 integrada). Se revisa la HU04 y su mockup. | Ninguno. | Crear el módulo de perfil en Quarkus con el endpoint de consulta de datos del usuario. |
| [[HU06]] | Yeimy Villanueva | Se cierra la HU13 del Sprint 1 y se analiza la HU06 sobre el módulo de mascotas creado en la HU05. | Ninguno. | Desarrollar el endpoint de edición de mascota publicada. |