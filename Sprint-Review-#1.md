# Sprint Review - Sprint 1

## Información General

| Campo | Detalle |
|--|--|
| Fecha | 28 de octubre de 2026 |
| Hora | 9:00 PM |
| Participantes | Developers: Juan Loaiza, Diego García, Yeimy Villanueva |

## Objetivo del Sprint

El objetivo del Sprint fue avanzar en el desarrollo funcional de PetMatch mediante la implementación e integración de historias de usuario relacionadas con la autenticación, la gestión del perfil del usuario, la edición y eliminación de publicaciones de mascotas y la visualización de los detalles de las mascotas disponibles para adopción.

Durante el Sprint se trabajó en la comunicación entre el frontend desarrollado en Flutter, el backend implementado con Quarkus y la base de datos PostgreSQL, priorizando la construcción de endpoints REST, las validaciones, las reglas de negocio y el consumo de servicios desde la aplicación móvil.

También se realizaron pruebas de integración, ajustes en los mensajes de respuesta, validaciones de formularios y actividades de coordinación entre los integrantes para resolver dependencias entre las historias de usuario.

## Historias de Usuario Trabajadas

| Código | Nombre de la Historia | Estado según los Daily's | Responsable |
|--|--|--|--|
| [[HU02]](Hu02) | Iniciar sesión | En validación | Juan Loaiza |
| [[HU04]](Hu04) | Consultar y editar perfil | En validación | Diego García |
| [[HU06]](Hu06) | Editar publicación de mascota | En validación | Yeimy Villanueva |
| [[HU07]](Hu07) | Eliminar publicación de mascota | En desarrollo e integración | Diego García |
| [[HU11]](Hu11) | Consultar detalle de mascota | En desarrollo e integración | Diego García |

> **Nota:** Los Daily's registran avances en la implementación de estas historias, pero algunas actividades de integración y pruebas todavía estaban pendientes al 28 de octubre de 2026. Por lo tanto, no se consideran automáticamente completadas todas las historias por el hecho de contar con avances técnicos.

## Requerimientos Funcionales Relacionados

Las historias trabajadas durante el Sprint se relacionan con los siguientes requerimientos funcionales:

| Requerimiento | Descripción | Historia relacionada | Estado |
|--|--|--|--|
| RQ-02 | Permitir el inicio de sesión de los usuarios registrados mediante la validación de sus credenciales. | HU02 | En validación |
| RQ-04 | Permitir la consulta y actualización de la información del perfil del usuario, incluyendo la fotografía y la contraseña. | HU04 | En validación |
| RQ-06 | Permitir la modificación de los datos de una mascota publicada para adopción. | HU06 | En validación |
| RQ-07 | Permitir eliminar una publicación de mascota, considerando las postulaciones activas asociadas. | HU07 | En desarrollo e integración |
| RQ-11 | Permitir consultar el detalle de una mascota, incluyendo sus fotografías y la información pública del dador. | HU11 | En desarrollo e integración |

> **Nota:** Los códigos y descripciones de los requerimientos deben contrastarse con la matriz oficial de requisitos de PetMatch. Se presentan de acuerdo con la funcionalidad de las historias descritas en los Daily's.

## Funcionalidades Implementadas

### HU02 - Iniciar sesión

Se trabajó en la integración del proceso de autenticación entre Flutter y el backend desarrollado con Quarkus.

Se realizaron las siguientes actividades:

- Conexión de la pantalla de inicio de sesión de Flutter con el endpoint correspondiente.
- Gestión de mensajes para credenciales inválidas y cuentas bloqueadas.
- Ajustes en la navegación hacia la pantalla de inicio después de iniciar sesión.
- Validación de los mensajes de respuesta del endpoint.
- Preparación de pruebas para diferentes escenarios de autenticación.
- Planificación de la creación del Pull Request para revisión del código.

**Pendiente de validación:**

- Ejecutar pruebas con credenciales válidas e inválidas.
- Verificar la navegación después de la autenticación.
- Comprobar el manejo de las respuestas y los errores del backend.
- Completar la revisión del código mediante el Pull Request.

### HU04 - Consultar y editar perfil

Se avanzó en el desarrollo de la pantalla de perfil del usuario y en la integración de sus funcionalidades de actualización.

Se realizaron las siguientes actividades:

- Construcción de la pantalla de perfil en Flutter.
- Implementación de la consulta de los datos del usuario.
- Habilitación de la edición del nombre, teléfono y ubicación.
- Mantenimiento del correo electrónico en modo de solo lectura.
- Implementación del cambio de fotografía de perfil.
- Implementación del formulario de cambio de contraseña.
- Incorporación de validaciones de campos.
- Gestión de mensajes de respuesta para informar al usuario sobre las operaciones.

**Pendiente de validación:**

- Realizar pruebas integrales de actualización del perfil.
- Verificar la persistencia de los cambios.
- Comprobar el funcionamiento del cambio de fotografía y contraseña.
- Validar el manejo de errores durante las actualizaciones.

### HU06 - Editar publicación de mascota

Se desarrolló la pantalla de edición de una mascota y se avanzó en su conexión con el endpoint correspondiente.

Se realizaron las siguientes actividades:

- Construcción de la pantalla de edición en Flutter.
- Carga de los datos actuales de la publicación.
- Integración del formulario con el endpoint de edición.
- Envío de los datos modificados al backend.
- Incorporación de mensajes de éxito y error al guardar los cambios.
- Implementación de validaciones para los campos del formulario.

**Pendiente de validación:**

- Probar la edición con los campos obligatorios completos e incompletos.
- Verificar la persistencia de los datos modificados.
- Comprobar que los cambios se reflejen correctamente en la publicación.
- Validar las respuestas del endpoint ante operaciones exitosas y fallidas.

### HU07 - Eliminar publicación de mascota

Se incorporó la historia al Sprint y se avanzó en el desarrollo del endpoint de eliminación y su integración con Flutter.

Se realizaron las siguientes actividades:

- Análisis de la historia de usuario y su mockup.
- Revisión de las funcionalidades del módulo de mascotas y de postulaciones.
- Implementación del endpoint para eliminar publicaciones.
- Validación de la existencia de postulaciones activas.
- Preparación de la respuesta del backend para informar al usuario sobre el resultado de la operación.
- Avance en la integración del endpoint con Flutter.

**Pendiente de validación:**

- Completar las pruebas de integración con la HU13.
- Verificar el comportamiento de la eliminación cuando existen postulaciones activas.
- Finalizar la confirmación de eliminación.
- Mostrar las advertencias correspondientes al usuario.
- Comprobar que las publicaciones eliminadas no aparezcan en el listado público.

### HU11 - Consultar detalle de mascota

Se avanzó en la implementación del endpoint de detalle de mascota y en la preparación de su integración con Flutter.

Se realizaron las siguientes actividades:

- Análisis de la historia de usuario y su mockup.
- Revisión de la información disponible en el módulo de mascotas.
- Implementación del endpoint para consultar el detalle de una publicación.
- Inclusión de la información pública de la mascota.
- Integración de la galería de fotografías.
- Inclusión de los datos públicos permitidos del dador.
- Avance en la conexión de la pantalla de detalle con el endpoint.

**Pendiente de validación:**

- Completar las pruebas de visualización del detalle.
- Verificar la carga correcta de las fotografías.
- Comprobar la consistencia de los datos de la mascota.
- Validar la integración con la información relacionada con la HU13.
- Garantizar que no se expongan datos de contacto del dador.

## Resumen de Avances Técnicos

### Backend

- Desarrollo e integración de endpoints REST utilizando Quarkus.
- Implementación de funcionalidades relacionadas con autenticación, perfil y publicaciones de mascotas.
- Gestión de respuestas y mensajes de error de los endpoints.
- Implementación de reglas de negocio para las operaciones de edición y eliminación.
- Validación de las dependencias entre las publicaciones de mascotas y las postulaciones.
- Preparación de respuestas para la consulta de detalles de las mascotas.
- Revisión de la información que debe exponerse en los endpoints públicos.

### Frontend

- Desarrollo de pantallas utilizando Flutter.
- Integración de la pantalla de inicio de sesión con el backend.
- Ajustes de navegación después de la autenticación.
- Implementación de la consulta y edición del perfil.
- Desarrollo de las funcionalidades de cambio de fotografía y contraseña.
- Construcción del formulario de edición de mascotas.
- Integración de la funcionalidad de eliminación de publicaciones.
- Avance en la pantalla de detalle de mascota.
- Incorporación de mensajes de éxito, error y validaciones de formularios.

### Base de Datos

- Utilización de PostgreSQL como sistema de gestión de base de datos.
- Consumo de información persistida mediante los servicios del backend.
- Validación de la persistencia de los cambios realizados en las publicaciones y los perfiles.
- Revisión de las relaciones entre las publicaciones de mascotas y las postulaciones.
- Verificación de la consistencia de los datos consultados y modificados.

### Control de Versiones

- Utilización de ramas para organizar el desarrollo de las historias de usuario.
- Organización de los cambios mediante commits.
- Preparación y realización de Pull Requests para revisión del código.
- Coordinación de cambios entre los integrantes del equipo.
- Seguimiento de las modificaciones necesarias para integrar los diferentes componentes.

## Bloqueantes Presentados

Durante el Sprint se identificaron los siguientes aspectos que requerían atención:

- Dependencia de la HU07 respecto a la HU13 para validar el comportamiento de la eliminación cuando existen postulaciones activas.
- Necesidad de verificar la respuesta del endpoint y la integración con la información relacionada con la HU13 en la HU11.
- Necesidad de completar las pruebas de integración entre Flutter y Quarkus.
- Validación pendiente de la persistencia de los cambios realizados en el perfil y en las publicaciones de mascotas.
- Necesidad de comprobar que las fotografías se carguen correctamente en la pantalla de detalle.
- Validación de que la información de contacto del dador no se exponga en las consultas públicas.

Estos aspectos se identificaron durante los Daily's y se establecieron actividades para continuar con las pruebas y la integración de las funcionalidades.

## Seguimiento del Sprint

Durante los Daily's del 19, 20 y 28 de octubre de 2026, el equipo realizó seguimiento a los avances y a las actividades pendientes de cada historia de usuario.

| Fecha | Principales avances |
|--|--|
| 19/10/2026 | Construcción de las pantallas de perfil y edición de mascota. Análisis e incorporación de las HU07 y HU11 al Sprint. |
| 20/10/2026 | Avance en los endpoints de eliminación y detalle de mascota. Implementación de funcionalidades de actualización del perfil e integración del formulario de edición. |
| 28/10/2026 | Ajustes de navegación de autenticación, integración de funcionalidades del perfil y edición de mascota, y avance en las pruebas de integración de las HU07 y HU11. |

## Cumplimiento del Sprint

| Métrica | Resultado |
|--|--|
| Historias de usuario trabajadas | 5 |
| HU02 - Iniciar sesión | En validación |
| HU04 - Consultar y editar perfil | En validación |
| HU06 - Editar publicación de mascota | En validación |
| HU07 - Eliminar publicación de mascota | En desarrollo e integración |
| HU11 - Consultar detalle de mascota | En desarrollo e integración |
| Historias con actividades de integración pendientes | 2 |

> **Nota:** No se establece un porcentaje definitivo de cumplimiento porque los Daily's muestran avances y actividades pendientes, pero no confirman el cierre formal de las historias de usuario ni su aceptación por parte del Product Owner.

### Alcance funcional del Sprint

| Elemento | Estado |
|--|--|
| HU02 - Autenticación | Implementación e integración con pruebas pendientes |
| HU04 - Gestión del perfil | Implementación e integración con pruebas pendientes |
| HU06 - Edición de mascotas | Implementación e integración con pruebas pendientes |
| HU07 - Eliminación de publicaciones | Pendiente completar las pruebas relacionadas con la HU13 |
| HU11 - Detalle de mascota | Pendiente completar las pruebas de integración y visualización |
| Integración Flutter - Quarkus | En proceso de validación |
| Validación de persistencia en PostgreSQL | Requiere verificación mediante pruebas integrales |
| Revisión de código mediante Pull Requests | Según el estado de cada historia |

## Principales Logros del Sprint

- Se avanzó en la integración entre Flutter y Quarkus.
- Se ajustó el flujo de navegación después del inicio de sesión.
- Se implementaron funcionalidades de consulta y edición del perfil.
- Se avanzó en el cambio de fotografía de perfil y contraseña.
- Se construyó e integró el formulario de edición de mascotas.
- Se desarrolló el endpoint de eliminación de publicaciones.
- Se incorporaron validaciones relacionadas con las postulaciones activas.
- Se desarrolló el endpoint para consultar el detalle de una mascota.
- Se avanzó en la integración de la galería de fotografías y los datos públicos del dador.
- Se identificaron las dependencias entre las HU07, HU11 y HU13.
- Se realizaron reuniones de seguimiento para identificar avances, bloqueantes y actividades pendientes.
- Se mantuvo la coordinación entre los integrantes para facilitar la integración de los componentes.
- Se definieron pruebas pendientes para verificar la funcionalidad y consistencia de las historias desarrolladas.

## Conclusiones del Sprint Review

Durante el Sprint se avanzó en funcionalidades importantes para PetMatch, principalmente en la autenticación de usuarios, la gestión del perfil, la edición de publicaciones y la consulta y eliminación de mascotas.

El trabajo permitió continuar la integración entre el frontend desarrollado en Flutter y el backend implementado con Quarkus, así como identificar dependencias funcionales que requieren coordinación entre las historias de usuario.

Al finalizar el seguimiento del 28 de octubre de 2026, las HU07 y HU11 todavía requerían pruebas de integración relacionadas con la HU13. Además, era necesario completar las pruebas funcionales de las demás historias antes de confirmar su aceptación definitiva.

Como siguiente paso, el equipo debe finalizar las pruebas pendientes, verificar la persistencia de los datos, revisar el comportamiento de los endpoints y completar los Pull Requests correspondientes. Esto permitirá determinar cuáles historias cumplen todos sus criterios de aceptación y pueden considerarse terminadas.
## Demostración

| Historia de Usuario| Desarrollador|Desmostracion| 
|--|--|--| 
| HU001 | Juan Manuel Loaiza Perez| | 
| HU05 | Diego Garcia |  |
| HU13 | Yeimy Villanueva Parra| |



