# Sprint Review - Sprint 1

## Información General

| Campo | Detalle |
|--|--|
| Fecha | 2 de Octubre de 2026 |
| Hora | 1:30 PM |
| Participantes | Developers: Juan Loaiza, Diego Garcia, Yeimy Villanueva |

## Objetivo del Sprint

### El objetivo del Sprint fue desarrollar e integrar las funcionalidades principales de las HU01, HU05 y HU13, trabajando en el backend con Quarkus, el frontend con Flutter y la conexión con PostgreSQL. Se buscó implementar los endpoints correspondientes, aplicar validaciones y reglas de negocio, conectar el frontend con los servicios del backend y permitir el almacenamiento y consulta de la información.

## Historias de Usuario Entregadas

| Código | Nombre de la Historia | Estado | Responsable |
|--|--|--|--|
| [HU01](Hu01) | Registrar mascota | Completada | Juan Loaiza |
| [HU05](Hu05) | Publicar mascota para adopción | Completada | Diego Garcia |
| [HU13](Hu13) | Postularse para adoptar una mascota | Completada | Yeimy Villanueva |

## Requerimientos Funcionales Implementados

* **HU01:** Creación del endpoint para registrar mascotas, aplicación de reglas de negocio y validaciones para evitar el ingreso de datos incorrectos.
* **HU01:** Conexión del backend desarrollado en Quarkus con PostgreSQL y exposición del endpoint para ser consumido desde Flutter.
* **HU05:** Formulario en Flutter para registrar una mascota con los campos requeridos: nombre, especie, raza, edad, tamaño, sexo, temperamento, historial de salud y ubicación.
* **HU05:** Validación de campos obligatorios directamente desde el formulario antes de enviar la información al backend.
* **HU13:** Implementación del endpoint para realizar la postulación a una mascota.
* **HU13:** Validaciones de disponibilidad de la mascota, control de postulaciones duplicadas y asignación del estado inicial "Etapa 1 en curso" con puntaje 0.
* **HU13:** Integración del modal de confirmación en Flutter con el endpoint y manejo de mensajes de éxito y error.

## Resumen de Avances Técnicos

### Backend

* Configuración del proyecto utilizando **Quarkus**.
* Creación de los endpoints correspondientes a las HU01, HU05 y HU13.
* Implementación de reglas de negocio y validaciones.
* Conexión con la base de datos **PostgreSQL**.
* Configuración de variables de entorno para la conexión con la base de datos.
* Implementación de validaciones para evitar datos incorrectos.
* Manejo de diferentes mensajes de error en las respuestas de los endpoints.
* Implementación de las validaciones necesarias para controlar la disponibilidad y duplicidad de postulaciones.

### Frontend

* Configuración del proyecto utilizando **Flutter**.
* Desarrollo del formulario de publicación de mascotas.
* Implementación de los nueve campos requeridos para el registro de mascotas.
* Validación de campos obligatorios antes de enviar la información.
* Conexión del frontend con los endpoints desarrollados en Quarkus.
* Implementación de mensajes de error para informar al usuario cuando existen campos obligatorios sin diligenciar.
* Integración del modal de confirmación para la postulación de mascotas.
* Consumo de los servicios REST y manejo de respuestas exitosas y de error.

### Integración

* Integración entre **Flutter y Quarkus** mediante servicios REST.
* Integración del backend con **PostgreSQL**.
* Pruebas de comunicación entre frontend, backend y base de datos.
* Realización de Pull Request para integrar los cambios desarrollados.
* Apoyo entre los integrantes para solucionar problemas relacionados con configuración, conexión a la base de datos e integración de servicios.

## Demostración

[Video de demostración](https://drive.google.com/file/d/1pOK4aGv6BHQkPhWmQHC7KhcbToj58IGX/view?usp=sharing)

## Cumplimiento del Sprint

| Métrica | Resultado |
|--|--|
| Historias planificadas | 3 |
| Historias completadas | 3 |
| HU01 | Completada |
| HU05 | Completada |
| HU13 | Completada |
| Porcentaje de cumplimiento | 100% |

## Principales Logros del Sprint

* Se logró desarrollar y exponer los endpoints correspondientes a las historias trabajadas.
* Se realizó la conexión entre **Quarkus, Flutter y PostgreSQL**.
* Se implementaron validaciones tanto en el frontend como en el backend.
* Se aplicaron reglas de negocio para controlar los datos registrados y las postulaciones.
* Se solucionaron problemas de configuración y conexión con la base de datos mediante trabajo colaborativo.
* Se realizaron pruebas de integración entre los diferentes componentes de la aplicación.
* Se utilizaron ramas y Pull Requests para organizar la integración del código.
* Se mantuvo comunicación constante entre los integrantes mediante reuniones virtuales y diferentes medios de comunicación.

## Bloqueantes Presentados

Durante el Sprint se presentaron algunos inconvenientes técnicos que fueron solucionados durante el desarrollo:

* Problema inicial al crear el proyecto Quarkus debido a una incompatibilidad de la dependencia Mockito con la versión del JDK.
* Problemas de conexión con la base de datos PostgreSQL durante el desarrollo de la HU13.
* Ajustes necesarios en la configuración del entorno local para trabajar con Quarkus y Flutter.
* Necesidad de realizar ajustes en los mensajes de error y validaciones de los endpoints y formularios.

Estos bloqueantes fueron solucionados mediante investigación y colaboración entre los integrantes del equipo.

## Acciones para el Próximo Sprint

* Planificar las próximas historias de usuario antes de iniciar el Sprint.
* Revisar previamente los criterios de aceptación de cada HU.
* Continuar con la integración entre Flutter y Quarkus desde las primeras etapas del desarrollo.
* Realizar pruebas de integración de manera progresiva y no únicamente al finalizar cada HU.
* Mantener una estrategia clara para el manejo de ramas, commits y Pull Requests.
* Mejorar la comunicación sobre los cambios realizados en el código y las configuraciones utilizadas.
* Establecer horarios definidos para los Daily's y procurar la participación de todos los integrantes.
* Verificar previamente las versiones y dependencias del proyecto para evitar problemas de compatibilidad.
* Continuar fortaleciendo las validaciones y el manejo de errores en frontend y backend.