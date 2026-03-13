# Requisitos funcionales

## Funcionalidad Core

| ID REQ | Requerimiento Funcional | Prioridad |
|------|------|------|
| RF-0101 | El sistema debe permitir a los usuarios autorizados crear un nuevo proyecto ingresando información básica como nombre, descripción, fecha de inicio, fecha estimada de finalización y equipo asignado. | Alta |
| RF-0102 | El sistema debe permitir consultar en una sola vista toda la información relevante del proyecto, incluyendo integrantes, roles asignados, fechas clave, sprints, estado actual, porcentaje de avance y cualquier registro histórico relacionado. | Alta |
| RF-0103 | El sistema debe permitir asignar, modificar y actualizar los roles de cada integrante dentro del proyecto (por ejemplo: líder, desarrollador, tester, etc.), asegurando que los cambios se reflejen inmediatamente. | Alta |
| RF-0104 | El sistema debe permitir editar las fechas de inicio y entrega del proyecto, así como fechas planeadas y reales de los sprints o milestones, manteniendo un registro de los cambios realizados. | Alta |
| RF-0105 | El sistema debe permitir crear, visualizar, modificar y eliminar sprints de forma independiente, incluyendo su duración, objetivos, estado y tareas asociadas. | Alta |
| RF-0106 | El sistema debe permitir marcar funcionalidades o tareas como pendientes, en progreso o completadas, y reflejar automáticamente estos cambios en el porcentaje general de avance del proyecto. | Alta |
| RF-0107 | El sistema debe permitir eliminar proyectos cuando sea necesario, ya sea de forma permanente o mediante un estado de desactivación, asegurando que solo usuarios autorizados puedan realizar esta acción. | Media |

---

## IA y seguridad

| ID REQ | Requerimiento Funcional | Prioridad |
|------|------|------|
| RF-0201 | El sistema debe recibir y leer datos del proyecto desde la UI o desde la API, con validación de entrada. | Alta |
| RF-0202 | El sistema debe mostrar los factores principales que contribuyen al riesgo, como retrasos. | Media |
| RF-0203 | El sistema debe generar un resumen en lenguaje natural con estado, riesgo, causas clave y próximos pasos. | Media |
| RF-0204 | Permitir login y logout con credenciales. | Alta |
| RF-0205 | Toda acción visible debe validarse en backend según rol y permisos, no solo en la UI. | Alta |
| RF-0206 | El sistema debe proporcionar una función de recuperación de cuenta vía email. | Media |

---

## Métricas y dashboard

| ID REQ | Requerimiento Funcional | Prioridad |
|------|------|------|
| RF-0301 | El sistema debe mostrar en el dashboard métricas del proyecto, incluyendo el progreso por miembro del equipo, calculado automáticamente según las tareas asignadas y completadas, con su porcentaje de avance y el total de tareas finalizadas. | Alta |
| RF-0302 | El sistema debe mostrar en el dashboard gráficas comparativas entre el trabajo planeado y el trabajo real, considerando fechas de inicio y fin, así como la diferencia en días entre ambos valores. | Media |
| RF-0303 | El sistema debe permitir actualizar cambios manuales en el calendario, incluyendo modificaciones en tareas, sprints o hitos. | Alta |
| RF-0304 | El sistema debe actualizar automáticamente las gráficas relacionadas con los cambios en el calendario. | Alta |
| RF-0305 | El sistema debe permitir al usuario acceder a una vista de dashboard ejecutiva u operativa, según el rol asignado, mostrando métricas y visualizaciones específicas para cada tipo de usuario. | Alta |
| RF-0306 | La vista ejecutiva debe mostrar el estado general del proyecto mediante un formato de semáforo, donde los colores representen el nivel de cumplimiento del sprint (verde, amarillo o rojo). | Media |

---

## Colaboración y Comunicación

| ID REQ | Requerimiento Funcional | Prioridad |
|------|------|------|
| RF-0401 | El sistema debe permitir añadir comentarios y menciones (@usuario) en las tareas. | Alta |
| RF-0402 | El sistema debe permitir filtrar tareas por prioridad, vencimiento o etiquetas. | Alta |

---

## Gamificación y Desempeño

| ID REQ | Requerimiento Funcional | Prioridad |
|------|------|------|
| RF-0501 | El sistema deberá otorgar insignias cuando el usuario cumpla condiciones específicas. | Media |
| RF-0502 | Las insignias deberán visualizarse en el perfil del usuario. | Media |
| RF-0503 | El sistema deberá calcular un nivel de usuario basado en puntos acumulados. | Media |
| RF-0504 | El sistema deberá calcular un nivel de usuario basado en puntos acumulados. | Media |

---

## Administración y Reportes

| ID REQ | Requerimiento Funcional | Prioridad |
|------|------|------|
| RF-0601 | El sistema debe permitir la gestión de roles (ejecutivo / operativo). | Alta |

---

## Arquitectura & DevOps

| ID REQ | Requerimiento Funcional | Prioridad |
|------|------|------|
| RF-0701 | El sistema debe permitir hacer un CRUD desde el lado del administrador para que pueda dar permisos a nuevos usuarios. | Alta |
| RF-0702 | El sistema debe poder tener la opción de cambiar entre un usuario con permisos de administrador y un usuario con permisos moderados. | Media |
| RF-0703 | El sistema debe notificar por correo electrónico al ejecutivo en dado caso que se haya hecho una modificación en las fechas del proyecto, o si hay probabilidades de que el proyecto no se complete. | Media |

---

# Requisitos no funcionales

## Funcionalidad Core

| ID REQ | Requerimiento No Funcional | Prioridad |
|------|------|------|
| RNF-0101 | El sistema debe garantizar tiempos de respuesta inferiores a 3 segundos en las operaciones CRUD de los proyectos, asegurando que las acciones se ejecuten eficientemente el 95% de las veces. | Alta |
| RNF-0102 | El sistema debe ser capaz de soportar hasta 20 proyectos activos simultáneamente sin afectar el desempeño general. | Media |
| RNF-0103 | El sistema debe mantenerse disponible de forma continua el 99.7% del tiempo en un año. | Alta |
| RNF-0104 | El sistema debe restringir el acceso mediante control basado en roles (RBAC) y expirar sesiones tras 2 horas de inactividad. | Alta |
| RNF-0105 | El sistema debe seguir las Guías de Interfaz Humana (HIG) y permitir crear un proyecto en menos de 3 minutos. | Media |
| RNF-0106 | El sistema debe disponer de infraestructura escalable con 99% de durabilidad de datos y backups semanales. | Alta |

---

## IA y seguridad

| ID REQ | Requerimiento No Funcional | Prioridad |
|------|------|------|
| RNF-0201 | El sistema debe cumplir con el principio de privacidad por diseño y eliminar datos tras 12 meses de inactividad. | Alta |
| RNF-0202 | El sistema debe cifrar información sensible como contraseñas utilizando SHA-256 y rotar llaves cada 12 meses. | Alta |
| RNF-0203 | El sistema debe bloquear cuentas tras 5 intentos fallidos en 10 minutos durante 30 minutos. | Media |

---

## Métricas y dashboard

| ID REQ | Requerimiento No Funcional | Prioridad |
|------|------|------|
| RNF-0301 | El sistema debe mostrar información clara con etiquetas descriptivas y colores diferenciados. | Media |
| RNF-0302 | El dashboard debe actualizarse en máximo 2 segundos sin recargar la página. | Alta |
| RNF-0303 | El dashboard debe ser intuitivo y requerir menos de 1 hora de capacitación básica. | Media |

---

## Gamificación y desempeño

| ID REQ | Requerimiento No Funcional | Prioridad |
|------|------|------|
| RNF-0401 | El sistema debe permitir crecimiento horizontal sin afectar el cálculo de métricas. | Alta |
| RNF-0402 | El sistema debe cargar el contenido principal en menos de 2.5 segundos. | Media |
| RNF-0403 | El sistema debe ser compatible con Chrome, Firefox y Edge en resolución mínima 1280x720. | Alta |
| RNF-0404 | El sistema debe asignar insignias automáticamente en menos de 3 segundos tras cumplir los criterios. | Media |
| RNF-0405 | El sistema debe cargar la galería de insignias en el perfil en menos de 2 segundos. | Media |

---

## Arquitectura & DevOps

| ID REQ | Requerimiento No Funcional | Prioridad |
|------|------|------|
| RNF-0501 | El sistema debe generar documentación técnica y funcional en formato PDF o HTML en menos de 30 segundos tras cada despliegue exitoso. | Media |
| RNF-0502 | El sistema debe garantizar disponibilidad del 99.5% permitiendo mantenimiento solo fines de semana entre 02:00 y 05:00 hrs. | Alta |
| RNF-0503 | El sistema debe asegurar que el 100% de las notificaciones por correo electrónico se envíen en máximo 5 minutos tras el evento. | Alta |