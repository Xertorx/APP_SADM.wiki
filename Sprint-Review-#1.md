# Sprint Review - Sprint 1

## Información General

| Campo | Detalle |
|--|--|
| Fecha | 05 de octubre de 2026 |
| Hora | 9:00 PM |
| Participantes | Developers: Juan Loaiza, Diego García, Yeimy Villanueva |

## Objetivo del Sprint

El objetivo del Sprint fue construir la base técnica de PetMatch y desarrollar las primeras historias de usuario del flujo principal del sistema: el registro de usuarios, la publicación de mascotas y la postulación a una mascota.

Durante el Sprint se trabajó principalmente en los requerimientos funcionales **RQ-01**, **RQ-05** y **RQ-13**, configurando el proyecto backend en Quarkus, el proyecto frontend en Flutter y la conexión con la base de datos PostgreSQL en Supabase.

## Historias de Usuario Trabajadas

| Código | Nombre de la Historia | Estado | Responsable |
|--|--|--|--|
| [[HU01]](Hu01) | Registro de nuevos usuarios | Completada | Juan Loaiza |
| [[HU05]](Hu05) | Publicación de mascota | Completada | Diego García |
| [[HU13]](Hu13) | Postulación a una mascota | En desarrollo (integrada el 19/10/2026) | Yeimy Villanueva |

> **Nota:** La HU13 registró avances en el backend y en Flutter durante el Sprint, pero su integración a develop se completó después del cierre, el 19 de octubre de 2026.

## Requerimientos Funcionales Relacionados

| Requerimiento | Descripción | Historia relacionada | Estado |
|--|--|--|--|
| RQ-01 | Permitir el registro de nuevos usuarios en el sistema con sus datos personales y credenciales. | HU01 | Completado |
| RQ-05 | Permitir a los dadores publicar una mascota con su información y fotografías. | HU05 | Completado |
| RQ-13 | Permitir a los adoptantes postularse a una mascota disponible. | HU13 | En desarrollo |

## Funcionalidades Implementadas

### HU01 - Registro de nuevos usuarios

De acuerdo con el **RQ-01**, se desarrolló el registro de nuevos usuarios.

Se implementaron:

- Endpoint de registro en Quarkus con reglas de negocio para evitar datos erróneos.
- Conexión con la base de datos PostgreSQL en Supabase mediante variables de entorno.
- Mensajes de error para los diferentes escenarios de respuesta.
- Formulario de registro en Flutter consumiendo el endpoint.

### HU05 - Publicación de mascota

De acuerdo con el **RQ-05**, se desarrolló la publicación de mascotas por parte de los dadores.

Se implementaron:

- Formulario en Flutter con los nueve campos obligatorios: nombre, especie, raza, edad, tamaño, sexo, temperamento, historial de salud y ubicación.
- Validación de campos obligatorios en Flutter antes de enviar al backend.
- Endpoint de publicación en Quarkus que almacena la mascota en PostgreSQL.
- Carga de 1 a 6 fotografías en formato JPG o PNG con un tamaño máximo de 5 MB.
- La mascota publicada queda en estado Pendiente de aprobación.

### HU13 - Postulación a una mascota

De acuerdo con el **RQ-13**, se avanzó en la postulación de los adoptantes.

Se implementaron:

- Endpoint de postulación que valida que la mascota esté disponible y evita postulaciones duplicadas.
- Asignación del estado inicial "Etapa 1 en curso" a la postulación.
- Modal de confirmación en Flutter consumiendo el servicio.

## Resumen de Avances Técnicos

### Backend

- Creación del proyecto Quarkus y de su estructura por módulos.
- Creación de los primeros endpoints REST (registro, publicación y postulación).
- Validaciones y reglas de negocio con mensajes en español.
- Manejo de archivos (fotografías) mediante peticiones multipart.

### Frontend

- Creación del proyecto Flutter.
- Formularios de registro y de publicación de mascota con validaciones.
- Selección y vista previa de fotografías.
- Consumo de los endpoints de Quarkus.

### Base de Datos

- Configuración de la base de datos PostgreSQL compartida en Supabase.
- Creación de las tablas de usuarios, mascotas, fotografías y postulaciones.
- Conexión mediante variables de entorno (.env) sin exponer las credenciales.

### Control de Versiones

- Creación de los repositorios de backend y frontend.
- Trabajo en ramas propias por integrante.
- Realización de Pull Requests hacia develop.

## Bloqueantes Presentados

Durante el Sprint se presentaron algunos inconvenientes técnicos:

- Incompatibilidad de la dependencia de Mockito con el JDK al crear el proyecto Quarkus.
- Problemas de conexión con la base de datos durante el desarrollo de la HU13.
- Configuración de los entornos de desarrollo de cada integrante.

Los bloqueantes fueron abordados mediante investigación y trabajo colaborativo entre los integrantes del equipo.

## Cumplimiento del Sprint

| Métrica | Resultado |
|--|--|
| Historias planificadas | 3 |
| Historias completadas | 2 |
| HU01 | Completada |
| HU05 | Completada |
| HU13 | En desarrollo |
| Puntos de historia (PHU) planificados | 18 |
| Puntos de historia (PHU) completados | 10 |
| Porcentaje de cumplimiento de historias | 67% |

## Principales Logros del Sprint

- Se dejó configurada la base técnica del sistema: Quarkus, Flutter y PostgreSQL en Supabase.
- Se completó el registro de usuarios.
- Se completó la publicación de mascotas con carga de fotografías.
- Se avanzó en la postulación a mascotas.
- Se realizaron Daily's para el seguimiento del avance y los bloqueantes.

## Demostración

<table>
<tr>
<th>Historia de Usuario</th>
<th>Desarrollador</th>
<th>Demostración</th>
</tr>
<tr>
<td>HU01</td>
<td>Juan Manuel Loaiza Pérez</td>
<td>

VIDEO_HU01

</td>
</tr>
<tr>
<td>HU05</td>
<td>Diego Alejandro García Mera</td>
<td>

VIDEO_HU05

</td>
</tr>
</table>

## Acciones para el Próximo Sprint

- Completar la integración de la HU13.
- Fijar un horario para los Daily's (lunes y miércoles).
- Revisar los criterios de aceptación antes de iniciar cada HU.
- Integrar el frontend y el backend progresivamente, no solo al final de cada HU.
