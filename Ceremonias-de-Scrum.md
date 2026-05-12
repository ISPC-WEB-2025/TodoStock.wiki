# Ceremonias de Scrum

## Sprint Planning

| Campo | Detalle |
|---|---|
| Fecha | |
| Duración | |
| Participantes | |

**Objetivo del sprint:**

**Historias de usuario seleccionadas:**

**Tareas asignadas:**

---

## Daily Scrum

**4 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Inicié con los primeros pasos del sprint: revisé los requerimientos y empecé a analizar las entidades del sistema para diseñar el DER. | Continuar con el diseño del Diagrama Entidad-Relación (DER). | No. |
| Candelaria Jazmín Barjollo| Reunión inicial del Sprint con mis compañeros, profundizamos en las consignas propuestas por los profesores y comenzamos a trabajar en las bases del proyecto. | Redacción de H-US  basándome en RF y RNF | No |
---

**5 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Avancé con el diseño del DER, definiendo entidades, atributos y relaciones principales. | Terminar el DER y elaborar el Modelo Relacional, revisando coherencia entre ambos diagramas. Discutir con mis compañeros cosas que haya que corregir. | No. |
| Candelaria Jazmín Barjollo| Redacté las historias de usuario, principalmente la US-01 de Alta de Producto. | Arrancar a pensar cómo estructurar el componente del formulario para desarrollar la H-US 01. | No |
---

**6 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Terminé la primera versión del DER y el Modelo Relacional. Los subí al repositorio en la carpeta Docs/Diagrams/. Creé el script SQL con las tablas, claves foráneas y datos de prueba. Implementé las clases Producto y Categoria en models.py y los serializers correspondientes. | Implementar los endpoints CRUD para Producto y Categoria y configurar las rutas de la API. | No. |

---

**7 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Implementé los endpoints CRUD completos para Producto y Categoria y configuré sus rutas en la API REST. | Armar la estructura base del proyecto Angular: carpetas de models, services, components y routing. Configurar el sistema de ruteo centralizado. | No. |

---

**8 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Creé la estructura base del proyecto Angular con las carpetas models, services, components y routing, y configuré el sistema de ruteo centralizado. | Crear la Wiki del repositorio en GitHub con las páginas de Home, pasos de instalación, documentación, ceremonias Scrum e integrantes del equipo. Subir el DER y el Modelo Relacional a la wiki. | No. |
| Candelaria Jazmín Barjollo| Observé cómo están organizados los endpoints del backend para saber qué necesito consumir desde el formulario. | Empezar con el HTML del formulario de Alta de Producto. | No |
---

**9 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Miguel Flores | Revisión de PRs de Aylén. | Correcciones en la BD, arrancar con el backend. | Ninguno. |
| Pedro González | Revisé el modelo de base de datos y planifiqué el endpoint del vendedor. | Crear la app `vendedor` en Django con modelos y serializer. | No. |
| Candelaria Jazmín Barjollo| Comencé con el formulario, armé la estructura básica del HTML con Bootstrap. | Seguir con el componente, conectar los campos al modelo y vincular el servicio. | No |
---

**10 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Miguel Flores | Aprobé PRs de Aylén. Correcciones en la base de datos (UNIQUE KEY, cambios en script SQL). | Continuar backend y arrancar frontend. | Ninguno. |
| Pedro González | Creé la app `vendedor` con modelos y serializer. | Implementar la view y las rutas del endpoint GET `/api/vendedor/productos/` y pushear la rama. | No. |
| Candelaria Jazmín Barjollo| Continué con el formulario, trabajé en el binding con ngModel y en cargar las categorías desde el backend. | Seguir con el componente, conectar los campos al modelo y vincular el servicio. | No |
---

**11 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Corregí el DER y Modelo Relacional según devoluciones del profesor. Reemplacé emoticones por íconos SVG en la home y ajusté styles.css. Corregí detalles en textos de temp-users.service.ts y register.component.ts. | Revisar pendientes del sprint y preparar material para la entrega. | No. |
| Miguel Flores | Backend completo: modelos Sucursal, Proveedor y StockSucursal, serializers, ViewSets y rutas. Frontend: layout del dashboard con sidebar, ruteo anidado, tabla dinámica de stock con interpolación, navegación desde landing, media queries. Actualización del README. | Soporte al equipo, conexión al backend, detalles finales. | Ninguno. |
| Pedro González | Completé el backend del vendedor y lo pusheé. | Crear el dashboard del vendedor en Angular y abrir el PR. | No. |
| Candelaria Jazmín Barjollo| Logré que el formulario funcione correctamente, también armé la lista de productos y aproveché a corregir unos detalles de estilos y el navbar. Subí todo en PRs. | Revisar los códigos de estado HTTP del backend y corregir últimos detalles. | No |
---

**12 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Pedro González | Construí el dashboard del vendedor en Angular con VendedorComponent, CatalogoComponent y VendedorService. Abrí el PR a develop. | Completar documentación en Wiki y mover issues al tablero Kanban. | No. |
| Candelaria Jazmín Barjollo| Verifiqué que el endpoint de productos devuelva los códigos HTTP correctos y completé mis tareas del sprint. | Completar documentación faltante. | No |
---

## Sprint Review

| Campo | Detalle |
|---|---|
| Fecha | |
| Duración | |
| Participantes | |

**Funcionalidades presentadas:**

**Feedback recibido:**

---

## Sprint Retrospective

| Campo | Detalle |
|---|---|
| Fecha | |
| Duración | |
| Participantes | |

**¿Qué salió bien?**

**¿Qué se puede mejorar?**

**¿Qué haremos diferente en el próximo sprint?**