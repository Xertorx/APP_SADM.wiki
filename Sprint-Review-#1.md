# Sprint Review - Sprint 1
## Información General
|Campo | Detalle
|-- | --|
|Fecha | 4 de Octubre|
|Hora | 3:30 PM|
|Participantes | Developers: Juan Loaiza, Diego Garcia, Yeimy Villanueva|

## Objetivo del Sprint
### El objetivo fue implementar la configuración inicial del proyecto y el flujo completo de registro básico de libros, permitiendo la creación de nuevos libros con campos obligatorios y opcionales, así como la visualización de sus detalles completos.


## Historias de Usuario Entregadas
|Código	|Nombre de la Historia	|Estado	|Responsable|
|-- | --|-- | --|
|[HU001](https://github.com/DespairJuice/proyectoBibliotecaPersonal/wiki/HU001-%E2%80%90-Registrar-nuevo-libro)|	Registrar nuevo libro	Completada|	[kkagehirak@ucentral.edu.co](mailto:kkagehirak@ucentral.edu.co)|
|[HU002](https://github.com/DespairJuice/proyectoBibliotecaPersonal/wiki/HU002-%E2%80%90-A%C3%B1adir-informaci%C3%B3n-opcional-al-libro)|	Añadir información opcional al libro|	Completada|	[jinetor4@ucentral.edu.co](mailto:jinetor4@ucentral.edu.co)|
|[HU003](https://github.com/DespairJuice/proyectoBibliotecaPersonal/wiki/HU003-%E2%80%90-Ver-detalles-completos-del-libro)|	Ver detalles completos del libro|	Completada|	[kkagehirak@ucentral.edu.co](mailto:kkagehirak@ucentral.edu.co)|

## Requerimientos Funcionales Implementados
 * RQ-1: Sistema de registro con formulario emergente y validaciones de campos obligatorios
 * RQ-2: Campos opcionales diferenciados visualmente
 * RQ-3: Vista de detalles con todos los datos almacenados del libro
## Resumen de Avances Técnicos
## Backend
Configuración inicial del proyecto con Spring Boot
Diseño del modelo de datos para libros
Configuración de la base de datos H2 (Prueba) y PostgreSQL (Render)
Implementación del repositorio JPA
Creación de endpoints REST para registro y consulta
Validaciones de formato ISBN y campos obligatorios
## Frontend
Implementación de formulario emergente para registro
Vista de detalles completos con todos los campos
Validaciones en tiempo real
Navegación entre lista principal y vista de detalles
Demostración
[Video de demostración](https://drive.google.com/file/d/1pOK4aGv6BHQkPhWmQHC7KhcbToj58IGX/view?usp=sharing)

## ## Cumplimiento del Sprint
|Métrica|	Resultado|
|--|--|
|Historias planificadas	|3|
|Historias completadas	|3|
|PHU planificadas	|18|
|PHU completadas	|18|
|Porcentaje de cumplimiento	|100%|
## Acciones para el Próximo Sprint
 * Implementar funcionalidad de edición de libros (HU004)
 * Desarrollar registro automático de fecha/hora actualización (HU005)
 * Mejorar validaciones durante la edición