## Daily's Sprint 3

---

### Daily 4. Fecha: 11/11/2026 - Hora: 21:00 p.m.

**Invitados:**

***Asistentes - (Developers) Juan Loaiza, Diego García, Yeimy Villanueva***

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [[HU12]] | Juan Loaiza | Se completan las pantallas de configuración de etapas y la distribución de puntajes en Flutter, conectadas a los endpoints de configuración. | Ninguno. | Realizar pruebas finales y crear el PR de la HU12 hacia develop. |
| [[HU30]] | Diego García | Se definen las cifras del panel de estadísticas con los estados reales del sistema (mascotas publicadas, usuarios activos por rol y postulaciones en curso) y el formato del reporte CSV. | Las cifras de adopciones y seguimiento dependen de las HU20 y HU22, que aún no existen. | Desarrollar el endpoint de estadísticas, la exportación CSV y la pantalla del panel. |
| [[HU21]] [[HU27]] [[HU28]] | Yeimy Villanueva | Se finaliza la pantalla "Mis postulaciones" con el progreso por etapas y se unen a develop la búsqueda de usuarios y la inhabilitación/reactivación de cuentas (el login bloquea a los inhabilitados y sus mascotas salen del catálogo). | Para probar se necesita un usuario ADMINISTRADOR; se crea con un script de pruebas fuera del repositorio. | Desarrollar la HU10 (búsqueda por geolocalización). |

---

### Daily 3. Fecha: 09/11/2026 - Hora: 21:00 p.m.

**Invitados:**

***Asistentes - (Developers) Juan Loaiza, Diego García, Yeimy Villanueva***

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [[HU12]] | Juan Loaiza | Se crean los endpoints de consulta, guardado y finalización de la configuración de etapas. La mascota pasa de borrador a pendiente de aprobación al finalizar la configuración. | Ninguno. | Construir la pantalla de configuración en Flutter. |
| [[HU30]] | Diego García | Se analiza la HU30 y su mockup, y se revisan los módulos de mascotas, usuarios y postulaciones de donde salen las cifras. | Ninguno. | Definir cada cifra del panel con los estados reales del sistema. |
| [[HU21]] [[HU27]] [[HU28]] | Yeimy Villanueva | Se desarrolla el endpoint de mis postulaciones y se inicia el módulo de administración de usuarios, agrupando HU27 y HU28 en una sola rama. | Ninguno. | Finalizar la HU21 y las pantallas de administración de usuarios. |

---

### Daily 2. Fecha: 04/11/2026 - Hora: 21:00 p.m.

**Invitados:**

***Asistentes - (Developers) Juan Loaiza, Diego García, Yeimy Villanueva***

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [[HU12]] | Juan Loaiza | Se define el modelo de la configuración: etapas, preguntas, criterios de evaluación y documentos requeridos por mascota. | Ninguno. | Crear los endpoints de la configuración. |
| [[HU08]] [[HU09]] | Diego García | Se verifica en develop la búsqueda por nombre y los filtros. Se corrige la carga de temperamento que fallaba con `@Transactional`. | Ninguno. | Analizar la HU30. |
| [[HU21]] | Yeimy Villanueva | Se revisa la HU21 y su mockup, y el módulo de postulaciones de la HU13. | Ninguno. | Desarrollar el endpoint de mis postulaciones. |

---

### Daily 1. Fecha: 02/11/2026 - Hora: 21:00 p.m.

**Invitados:**

***Asistentes - (Developers) Juan Loaiza, Diego García, Yeimy Villanueva***

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [[HU12]] | Juan Loaiza | Se analiza la HU12 y su mockup. | Ninguno. | Definir el modelo de datos de la configuración de etapas. |
| [[HU08]] [[HU09]] | Diego García | Se cierra el Sprint 2 (HU04, HU07 y HU11 unidas a develop) y se entregan HU08 y HU09 en una sola rama. | Ninguno. | Probar la búsqueda y los filtros integrados en develop. |
| [[HU21]] | Yeimy Villanueva | Se cierra la HU06 del Sprint 2 y se revisan las HU asignadas para el Sprint 3. | Ninguno. | Analizar la HU21. |
