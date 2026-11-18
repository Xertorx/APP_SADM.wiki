# Sprint Review - Sprint 3

## Información General

| Campo | Detalle |
|---|---|
| Fecha | 18 de noviembre de 2026 |
| Hora | 9:00 PM |
| Participantes | Developers: Juan Loaiza, Diego García, Yeimy Villanueva |

## Objetivo del Sprint

El objetivo del Sprint fue completar la experiencia del adoptante dentro de PetMatch, habilitar las herramientas de administración del sistema y dejar configurable el proceso de selección de cuatro etapas de cada mascota.

Durante el Sprint se trabajó principalmente en los requerimientos funcionales **RQ-08**, **RQ-09**, **RQ-10**, **RQ-12**, **RQ-21**, **RQ-27**, **RQ-28** y **RQ-30**, ampliando la comunicación entre el frontend realizado en Flutter, el backend desarrollado con Quarkus y la base de datos PostgreSQL en Supabase.

También se aplicaron las mejoras acordadas en la retrospectiva del Sprint 2: una rama por historia de usuario creada desde develop, módulos propios para cada HU y Pull Requests revisados antes de unir los cambios.

## Historias de Usuario Entregadas

| Código | Nombre de la Historia | Estado | Responsable |
|---|---|---|---|
| [[HU08]] | Búsqueda de mascotas por nombre | Completada | Diego García |
| [[HU09]] | Filtros de búsqueda | Completada | Diego García |
| [[HU10]] | Búsqueda por geolocalización | Completada | Diego García |
| [[HU12]] | Configuración de etapas del proceso de selección | Completada | Juan Loaiza |
| [[HU21]] | Estado de postulaciones del adoptante | Completada | Diego García |
| [[HU27]] | Búsqueda de usuarios registrados | Completada | Diego García |
| [[HU28]] | Inhabilitación y reactivación de cuentas | Completada | Diego García |
| [[HU30]] | Panel de estadísticas generales | Completada | Diego García |

> **Nota:** Las HU10, HU21, HU27 y HU28 estaban asignadas inicialmente a Yeimy Villanueva y fueron reasignadas a Diego García durante el Sprint.

## Requerimientos Funcionales Relacionados

Las historias desarrolladas durante el Sprint se encuentran relacionadas principalmente con los siguientes requerimientos funcionales:

| Requerimiento | Descripción | Historia relacionada | Estado |
|---|---|---|---|
| RQ-08 | Permitir a los adoptantes buscar mascotas por nombre, sin distinguir mayúsculas ni tildes. | HU08 | Completado |
| RQ-09 | Permitir a los adoptantes filtrar las mascotas por especie, raza, edad, tamaño y sexo. | HU09 | Completado |
| RQ-10 | Permitir a los adoptantes ver las mascotas ordenadas por cercanía a su ubicación. | HU10 | Completado |
| RQ-12 | Permitir a los dadores configurar las cuatro etapas del proceso de selección de cada mascota. | HU12 | Completado |
| RQ-21 | Permitir a los adoptantes consultar el estado de sus postulaciones. | HU21 | Completado |
| RQ-27 | Permitir al administrador buscar y consultar los usuarios registrados. | HU27 | Completado |
| RQ-28 | Permitir al administrador inhabilitar y reactivar cuentas de usuario. | HU28 | Completado |
| RQ-30 | Permitir al administrador consultar estadísticas generales de uso del sistema. | HU30 | Completado |

> **Nota:** Los demás requerimientos funcionales de PetMatch hacen parte del alcance general del sistema y serán desarrollados en el Sprint 4.

## Funcionalidades Implementadas

### HU08 - Búsqueda de mascotas por nombre

De acuerdo con el **RQ-08**, se desarrolló la búsqueda de mascotas disponibles por su nombre.

Se implementaron:

- Endpoint de búsqueda en Quarkus que solo devuelve mascotas en estado Disponible.
- Coincidencia parcial del nombre sin distinguir mayúsculas ni tildes.
- Mensaje cuando no hay resultados: "No se encontraron mascotas con ese nombre".
- Buscador en la pantalla de mascotas en adopción en Flutter.

### HU09 - Filtros de búsqueda

De acuerdo con el **RQ-09**, se desarrolló el filtrado de las mascotas disponibles.

Se implementaron:

- Filtros por especie, raza, rango de edad, tamaño y sexo, combinables con la búsqueda por nombre.
- Endpoint con el listado de razas disponibles para el filtro.
- Panel de filtros y chips de filtros activos en Flutter.

### HU10 - Búsqueda por geolocalización

De acuerdo con el **RQ-10**, se desarrolló la búsqueda de mascotas por cercanía.

Se implementaron:

- Botón "Buscar cerca de mí" con solicitud de permiso de ubicación al navegador.
- Cálculo de la distancia en kilómetros con la fórmula de Haversine en el backend.
- Ordenamiento de los resultados de menor a mayor distancia.
- Uso de la ubicación registrada en el perfil cuando el usuario niega el permiso.
- Ubicación de referencia en el perfil y ubicación opcional al publicar una mascota.
- Las coordenadas de la mascota se guardan redondeadas y no se envían al cliente, por privacidad del dador.

### HU12 - Configuración de etapas del proceso de selección

De acuerdo con el **RQ-12**, se desarrolló la configuración del proceso de selección de cada mascota.

Se implementaron:

- Configuración de las cuatro etapas: formulario, documentos, entrevista y visita domiciliaria.
- Preguntas, documentos requeridos y criterios de evaluación por etapa.
- Distribución de los puntajes entre las etapas.
- Al finalizar la configuración, la mascota pasa a estado Pendiente de aprobación.

### HU21 - Estado de postulaciones del adoptante

De acuerdo con el **RQ-21**, se desarrolló la consulta de las postulaciones del adoptante.

Se implementaron:

- Endpoint que lista las postulaciones del usuario autenticado.
- Pantalla "Mis postulaciones" con el estado y la barra de progreso por etapas.
- Mensaje cuando no hay postulaciones: "Aún no te has postulado a ninguna mascota".

### HU27 - Búsqueda de usuarios registrados

De acuerdo con el **RQ-27**, se desarrolló la consulta de usuarios por parte del administrador.

Se implementaron:

- Búsqueda por coincidencia parcial del nombre, sin distinguir mayúsculas ni tildes.
- Resultados con nombre, correo, rol, estado y fecha de registro.
- Detalle de cada usuario con su actividad en el sistema.

### HU28 - Inhabilitación y reactivación de cuentas

De acuerdo con el **RQ-28**, se desarrolló la gestión del estado de las cuentas.

Se implementaron:

- Inhabilitación con confirmación y motivo obligatorio, y reactivación de la cuenta.
- Historial de inhabilitaciones y reactivaciones.
- Bloqueo del inicio de sesión con el mensaje "Tu cuenta ha sido inhabilitada. Contacta al administrador".
- Las mascotas de un dador inhabilitado se ocultan del catálogo público.

### HU30 - Panel de estadísticas generales

De acuerdo con el **RQ-30**, se desarrolló el panel de estadísticas del administrador.

Se implementaron:

- Total de mascotas publicadas, postulaciones en curso y usuarios activos por rol en un gráfico de barras.
- Filtro por rango de fechas.
- Exportación del reporte consolidado en formato CSV.
- Las cifras de adopciones completadas y en seguimiento quedan marcadas como no disponibles hasta que existan las HU20 y HU22.

## Resumen de Avances Técnicos

### Backend

- Creación de endpoints REST para búsqueda, filtros, cercanía, configuración de etapas, postulaciones del adoptante, administración de usuarios y estadísticas.
- Protección de los endpoints de administración con el rol ADMINISTRADOR.
- Cálculo de distancias en el backend sin depender de servicios externos de mapas.
- Consultas de conteo directamente en la base de datos para las estadísticas.
- Organización del código por módulos independientes para cada HU.

### Frontend

- Desarrollo del buscador, panel de filtros, búsqueda por cercanía, pantalla de configuración de etapas, Mis postulaciones, administración de usuarios y panel de estadísticas en Flutter.
- Opciones de administración visibles solo para usuarios con rol ADMINISTRADOR.
- Gráfico de barras construido con componentes propios.
- Descarga del reporte CSV desde el navegador.

### Base de Datos

- Uso de la base de datos PostgreSQL compartida en Supabase.
- Creación de nuevas tablas para las funcionalidades del Sprint (configuración de etapas, historial de moderación de usuarios y ubicación de referencia).
- Nuevas columnas de ubicación en las mascotas para el cálculo de distancias.

### Control de Versiones

- Una rama por historia de usuario creada desde develop.
- Agrupación de HU del mismo módulo en una sola rama (HU08 + HU09 y HU27 + HU28).
- Commits con el prefijo de cada HU.
- Pull Requests hacia develop revisados antes de unir los cambios.

## Bloqueantes Presentados

Durante el Sprint se presentaron algunos inconvenientes:

- Reasignación de las HU de una integrante que no pudo desarrollarlas durante el Sprint.
- Ausencia de la moderación de publicaciones (HU26), que obligó a preparar mascotas disponibles con scripts de prueba.
- Las HU14, HU15 y HU16 no se completaron y bloquean las HU17 a HU20.

Los bloqueantes fueron abordados mediante la reorganización del trabajo, scripts de prueba fuera del repositorio y la priorización de las dependencias para el siguiente Sprint.

## Cumplimiento del Sprint

| Métrica | Resultado |
|---|---|
| Historias planificadas | 8 |
| Historias completadas | 8 |
| HU08 | Completada |
| HU09 | Completada |
| HU10 | Completada |
| HU12 | Completada |
| HU21 | Completada |
| HU27 | Completada |
| HU28 | Completada |
| HU30 | Completada |
| Puntos de historia (PHU) planificados | 55 |
| Puntos de historia (PHU) completados | 55 |
| Porcentaje de cumplimiento de historias | 100% |

### Alcance funcional del Sprint

| Elemento | Estado |
|---|---|
| RQ-01, RQ-02, RQ-04 a RQ-07, RQ-11, RQ-13 | Implementados (Sprints 1 y 2) |
| RQ-08 - Búsqueda por nombre | Implementado |
| RQ-09 - Filtros de búsqueda | Implementado |
| RQ-10 - Búsqueda por geolocalización | Implementado |
| RQ-12 - Configuración de etapas | Implementado |
| RQ-21 - Estado de postulaciones | Implementado |
| RQ-27 - Búsqueda de usuarios | Implementado |
| RQ-28 - Inhabilitación y reactivación | Implementado |
| RQ-30 - Panel de estadísticas | Implementado |
| RQ-03, RQ-14 a RQ-20, RQ-22 a RQ-26, RQ-29 | Pendientes para el Sprint 4 |

## Principales Logros del Sprint

- Se completó la experiencia de búsqueda del adoptante: nombre, filtros y cercanía.
- Se habilitó la configuración del proceso de selección de cuatro etapas.
- El adoptante puede seguir el estado de sus postulaciones.
- El administrador puede gestionar usuarios y consultar estadísticas exportables.
- Se alcanzaron 16 de 30 historias de usuario completadas en el producto.
- Se cumplió el 100% de las historias planificadas pese a la reasignación de trabajo.

## Demostración

<table>
<tr>
<th>Historia de Usuario</th>
<th>Desarrollador</th>
<th>Demostración</th>
</tr>
<tr>
<td>HU08</td>
<td>Diego Alejandro García Mera</td>
<td>

VIDEO_HU08

</td>
</tr>
<tr>
<td>HU09</td>
<td>Diego Alejandro García Mera</td>
<td>

VIDEO_HU09

</td>
</tr>
<tr>
<td>HU10</td>
<td>Diego Alejandro García Mera</td>
<td>

VIDEO_HU10

</td>
</tr>
<tr>
<td>HU12</td>
<td>Juan Manuel Loaiza Pérez</td>
<td>

VIDEO_HU12

</td>
</tr>
<tr>
<td>HU21</td>
<td>Diego Alejandro García Mera</td>
<td>

VIDEO_HU21

</td>
</tr>
<tr>
<td>HU27</td>
<td>Diego Alejandro García Mera</td>
<td>

VIDEO_HU27

</td>
</tr>
<tr>
<td>HU28</td>
<td>Diego Alejandro García Mera</td>
<td>

VIDEO_HU28

</td>
</tr>
<tr>
<td>HU30</td>
<td>Diego Alejandro García Mera</td>
<td>

VIDEO_HU30

</td>
</tr>
</table>

## Acciones para el Próximo Sprint

- Completar primero la moderación de publicaciones (HU26) y las etapas 1 a 3 (HU14, HU15 y HU16), porque desbloquean el resto del proceso.
- Desarrollar la aprobación de avance y el ranking de candidatos (HU18 y HU19) una vez estén las etapas.
- Integrar a develop la recuperación de contraseña (HU03).
- Cerrar el proceso de selección con la visita y el ganador (HU17 y HU20) y el seguimiento con las HU22 a HU24 y HU29.
