## Daily's Sprint 3

---

### Daily 4. Fecha: 11/11/2026 - Hora: 21:00 p.m.

**Invitados:**

***Asistentes - (Developers) Juan Loaiza, Diego García***

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [[HU12]] | Juan Loaiza | Se completan las pantallas de configuración de etapas y la distribución de puntajes en Flutter, conectadas a los endpoints de configuración. | Ninguno. | Realizar pruebas finales y crear el PR de la HU12 hacia develop. |
| [[HU21]] | Diego García | Se finaliza la pantalla "Mis postulaciones" con el progreso por etapas (endpoint `GET /api/postulaciones/mias`). Se crea el PR y se une a develop (PR #14 back / #8 front). | Ninguno. | Apoyar la integración con las etapas cuando estén las HU14–HU16. |
| [[HU27]] [[HU28]] | Diego García | Se finalizan la búsqueda de usuarios, el detalle con actividad e historial, y la inhabilitación/reactivación con motivo obligatorio. El login bloquea a los inhabilitados y sus mascotas salen del catálogo. Se unen a develop (PR #15 / #9). | Para probar se necesita un usuario ADMINISTRADOR; se crea con un script de pruebas fuera del repositorio. | Desarrollar la HU10 y la HU30. |

---

### Daily 3. Fecha: 09/11/2026 - Hora: 21:00 p.m.

**Invitados:**

***Asistentes - (Developers) Juan Loaiza, Diego García, Yeimy Villanueva***

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [[HU12]] | Juan Loaiza | Se crean los endpoints de consulta, guardado y finalización de la configuración de etapas (`/api/mascotas/{id}/configuracion-seleccion`). La mascota pasa de borrador a pendiente de aprobación al finalizar la configuración. | Ninguno. | Construir la pantalla de configuración en Flutter. |
| [[HU21]] [[HU27]] [[HU28]] [[HU10]] | Yeimy Villanueva | Informa que no podrá desarrollar sus HU asignadas en este Sprint. | No dispone de tiempo para el desarrollo. | Se acuerda reasignar sus HU a Diego García. |
| [[HU21]] | Diego García | Se asumen las HU de Yeimy y se agrupan por módulo para trabajarlas más rápido: HU21 sola, HU27 + HU28 juntas (administración). Se diseña el endpoint de mis postulaciones. | Ninguno. | Finalizar la HU21 y avanzar con HU27 + HU28. |

---

### Daily 2. Fecha: 04/11/2026 - Hora: 21:00 p.m.

**Invitados:**

***Asistentes - (Developers) Juan Loaiza, Diego García, Yeimy Villanueva***

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [[HU12]] | Juan Loaiza | Se define el modelo de la configuración: etapas, preguntas, criterios de evaluación y documentos requeridos por mascota. | Ninguno. | Crear los endpoints de la configuración. |
| [[HU08]] [[HU09]] | Diego García | Se verifica en develop la búsqueda por nombre y los filtros (PR #13 / #7, unidos el 01/11). Se corrige la carga de temperamento que fallaba con `@Transactional`. | Ninguno. | Revisar las HU del Sprint y su orden por dependencias. |
| [[HU21]] | Yeimy Villanueva | Se revisa la HU21 y su mockup. | Ninguno. | Iniciar el desarrollo de la HU21. |

---

### Daily 1. Fecha: 02/11/2026 - Hora: 21:00 p.m.

**Invitados:**

***Asistentes - (Developers) Juan Loaiza, Diego García, Yeimy Villanueva***

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [[HU12]] | Juan Loaiza | Se cierra el Sprint 2 (HU06 unida a develop) y se analiza la HU12 y su mockup. | Ninguno. | Definir el modelo de datos de la configuración de etapas. |
| [[HU08]] [[HU09]] | Diego García | Se cierra el Sprint 2: HU04, HU07 y HU11 unidas a develop el 01/11. Se entregan también HU08 y HU09 en una sola rama. | Ninguno. | Probar la búsqueda y los filtros integrados en develop. |
| [[HU21]] | Yeimy Villanueva | Se revisan las HU asignadas para el Sprint. | Ninguno. | Analizar la HU21. |
