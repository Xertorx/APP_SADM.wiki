# Daily's Sprint 1

***
### Daily 5. Fecha: 30/09/2026 - Hora: 20:00 p.m.
#### Invitados : 

#### Asistentes - (Developers) _Juan Loaiza, Diego Garcia, Yeimy Villanueva_

|HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer?
|-- | -- | -- | -- | --|
|[HU01](Hu01) | Juan Loaiza  | Se realiza apoyo a compañeros sobre dudas, se hace PR de la HU desarrollada  | Ninguno  | Se verifica las HU a trabajar para el siguiente sprint  |
|[HU05](Hu05)| Diego Garcia | Se agregaron mensajes de error en el formulario cuando algún campo obligatorio queda vacío. La validación se hace del lado de Flutter antes de enviar al backend. | Ninguno. | Implementar el criterio 2: carga de fotos en el formulario (mínimo 1, máximo 6, formato JPG o PNG, tamaño máximo 5 MB).|
|[HU13](Hu13) | Yeimy Villanueva | Finalizar e integrar el endpoint de postulación (validaciones de mascota "Disponible", control de duplicados y asignación de estado "Etapa 1 en curso" con puntaje 0) y conectar el modal de confirmación en Flutter con el consumo del servicio. |Ninguno. |Endpoint listo y vista de detalle/modal en Flutter consumiendo el servicio con mensajes de éxito/error  |


***

***
### Daily 4. Fecha: 28/09/2026 - Hora: 20:00 p.m.
#### Invitados : 

#### Asistentes - (Developers) _Juan Loaiza, Diego Garcia, Yeimy Villanueva_

|HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer?
|-- | -- | -- | -- | --|
|[HU01](Hu01) | Juan Loaiza  |Se ajusta mensajes de error de repuesta de Endpoint para diferentes errores, se completa el front con Flutter y se consume el endpoint que expone quarkus| Ninguno | Planear la HU para siguiente Sprint|
|[HU05](Hu05)| Diego Garcia | Se conectó el formulario de Flutter al endpoint POST /mascotas de Quarkus. Al enviar el formulario, los 9 campos del criterio 1 (nombre, especie, raza, edad, tamaño, sexo, temperamento, historial de salud y ubicación) viajan al backend en formato JSON y se guardan en la base de datos PostgreSQL. | Ninguno. | Agregar mensajes de error en el formulario cuando algún campo obligatorio quede vacío.|
|[HU13](Hu13) | Yeimy Villanueva |Se continua con desarrollo del back y se inicia el desarrollo el flutter | Ninguna | Entregar el endpoint y el front consumiendo el endpoint|


***

***
### Daily 3. Fecha: 26/09/2026 - Hora: 02:00 p.m.
#### Invitados : 

#### Asistentes - (Developers) _Juan Loaiza, Diego Garcia, Yeimy Villanueva_

|HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer?
|-- | -- | -- | -- | --|
|[HU01](Hu01) | Juan Loaiza  | Se aplican reglas de negocio para evitar ingreso de datos erróneos al endpoint, se realia conexion con la BD Postgres en Supabase, mediante variables .env | Ninguno | Exponer correctamente el endpoint para ser consumido por el front.|
|[HU05](Hu05)| Diego Garcia | Se construyó el formulario de publicación de mascota en Flutter con los 9 campos que exige el criterio 1: nombre, especie, raza, edad, tamaño, sexo, temperamento, historial de salud y ubicación. Todos quedaron marcados como obligatorios. | Ninguno. |Conectar el formulario al endpoint POST /mascotas de Quarkus para guardar los datos en la base.|
|[HU13](Hu13) | Yeimy Villanueva | Se continua con el desarrollo de HU, se tienen problemas con conexion a BD que se esta corrigiendo en equipo| Problemas con conexión a BD para  | Completar HU de desarrollo para exponer endpoint|


***




***
### Daily 2. Fecha: 23/09/2026 - Hora: 21:00 p.m.
#### Invitados : 

#### Asistentes - (Developers) _Juan Loaiza, Diego Garcia, Yeimy Villanueva_

|HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer?
|-- | -- | -- | -- | --|
|[HU01](Hu01) | Juan Loaiza  | Desarrollo HU01, se desarrolla Endpoint de creación en Quarkus| Ninguno | Realizar el front de la aplicacion|
|[HU05](Hu05)| Diego Garcia | Creacion de HU en la Wiki, ajuste de framework en maquina para trabajar HU | Ninguno. | Implementacion de Quarkus en maquina y creacion de Rama con nombre feature/HU05|
|[HU13](Hu13) | Yeimy Villanueva |Se configura maquina local para realizar desarrollo de actividades en Quarkus y flutter, se inicia con el desarrollo de la HU | Ninguna  | Completar HU de desarrollo para exponer endpoint|


***


***
### Daily 1. Fecha: 21/09/2026 - Hora: 21:00 p.m.
#### Invitados : 

#### Asistentes - (Developers) _Juan Loaiza, Diego Garcia, Yeimy Villanueva_

|HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer?
|-- | -- | -- | -- | --|
|[HU01](Hu01) | Juan Loaiza  | Creacion de HU en la Wiki, ajuste de framework en maquina para trabajar HU| Error al momento de crear proyecto Quarkus por dependecia de Mockito no compatible con JDK | Investigar y solucionar el error.|
|[HU05](Hu05)| Diego Garcia | Creacion de HU en la Wiki, ajuste de framework en maquina para trabajar HU | Ninguno. | Implementacion de Quarkus en maquina y creacion de Rama con nombre feature/HU05|
|[HU13](Hu13) | Yeimy Villanueva |No Asiste a Daily por incapacidad |  | |





