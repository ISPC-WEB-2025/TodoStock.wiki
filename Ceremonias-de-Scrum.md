# Ceremonias de Scrum

## Sprint Planning

| Campo | Detalle |
|---|---|
| **Fecha** | 4.5.26 |
| **Duración** | 2 hs |
| **Participantes** | Virginia García, Miguel Angel Flores Meehan, Aylen Carolina Bartolino Luna, Candelaria Jazmin Barjollo, Tomás Agustin Huespe, Pedro Gonzalez. |

**Objetivo del sprint:**
Establecer la base técnica y funcional de **TodoStock**, logrando la persistencia de datos inicial, la estructura del frontend en Angular y la implementación del núcleo de gestión de productos e inicio de sesión para asegurar un MVP operativo.

**Historias de usuario seleccionadas:**
*   **US-01:** Registro de productos - Prioridad: **Must** - Estimación: 5 pts.
*   **US-02:** Gestión de Stock - Prioridad: **Must** - Estimación: 3 pts.
*   **US-04:** Inicio de sesión - Prioridad: **Must** - Estimación: 3 pts.

**Tareas asignadas:**

###  Virginia García
*   **Backend:** Implementar los endpoints de "Update" y "Delete" para la gestión del inventario.
*   **Frontend:** Estructurar el esqueleto del Dashboard de Administrador (barra de navegación lateral, contenedores principales) y el ruteo interno de esa sección.
*   **Documentación:** Ajustar y refinar los Requerimientos Funcionales (RF) y No Funcionales (RNF) en el documento modelo.

### Aylén Bartolino Luna
*   **Backend:** Desarrollo de endpoints de Producto y Categoría, y modelado de la BD.
*   **Frontend:** Configurar ruteo centralizado en Angular y maquetar vistas estáticas (HOME y Quiénes Somos).
*   **Documentación:** Integrar el DER y el Modelo Relacional al proyecto final.

### Candelaria Barjollo
*   **Backend:** Desarrollar los serializadores para el modelo proveedor.
*   **Frontend:** Crear componente y HTML para la vista de "Alta de Producto", conectándolo con los endpoints.

###  Miguel Angel Flores Meehan
*   **Backend:** Crear endpoints "GET" detallados de stock y proveedores para el administrador.
*   **Frontend:** Implementar tablas dinámicas en el Dashboard del Admin con botones para editar/eliminar.
*   **Documentación:** Crear la Home de la Wiki en Markdown y la página destinada a ceremonias Scrum.

### Pedro Gonzalez
*   **Backend:** Crear el endpoint de consulta "GET" optimizado para el perfil vendedor.
*   **Frontend:** Armar el Dashboard del Vendedor (enfoque en búsqueda y visualización rápida mediante interpolación).

### Tomas Huespe
*   **Backend:** Implementar serializadores restantes y asegurar la correcta gestión de códigos HTTP (200, 201, 204, 400, 404).
*   **Frontend:** Desarrollar el Formulario Reactivo para el Inicio de Sesión.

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
| Tomás Agustín Huespe | Estuve en espera para asignación de tareas. | Moví la view de la landing page que originalmente estaban en el componente app(principal) hacia el componente home, moví los estilos de dicha view hacia `styles.css`, haciéndolos globales. | No. |

---

**8 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Creé la estructura base del proyecto Angular con las carpetas models, services, components y routing, y configuré el sistema de ruteo centralizado. | Crear la Wiki del repositorio en GitHub con las páginas de Home, pasos de instalación, documentación, ceremonias Scrum e integrantes del equipo. Subir el DER y el Modelo Relacional a la wiki. | No. |
| Candelaria Jazmín Barjollo | Observé cómo están organizados los endpoints del backend para saber qué necesito consumir desde el formulario. | Empezar con el HTML del formulario de Alta de Producto. | No |
| Tomás Agustín Huespe | Moví la view(que era la landing page) de `app.component` hacia `home.component` | Hacer push de los cambios de ayer y crear el componente de registro que falta y empezar a trabajar sobre el template de las páginas de login y registro, dandoles su estructura y estilizado y agregar también sus funcionalidades. | No |
---

**9 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Miguel Flores | Revisión de PRs de Aylén. | Correcciones en la BD, arrancar con el backend. | Ninguno. |
| Pedro González | Revisé el modelo de base de datos y planifiqué el endpoint del vendedor. | Crear la app `vendedor` en Django con modelos y serializer. | No. |
| Candelaria Jazmín Barjollo| Comencé con el formulario, armé la estructura básica del HTML con Bootstrap. | Seguir con el componente, conectar los campos al modelo y vincular el servicio. | No |
| Tomás Agustín Huespe | Comencé con las páginas de login y registro | Agregar dos nuevos servicios para realizar autenticación básico, del formulario de login, agregando los servicios: `temp-users.service` que contiene un objeto con las credenciales de dos usuarios ficticios; `user-auth.service` que realiza la autenticación de los datos ingresados. | No |
---

**10 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Miguel Flores | Aprobé PRs de Aylén. Correcciones en la base de datos (UNIQUE KEY, cambios en script SQL). | Continuar backend y arrancar frontend. | Ninguno. |
| Pedro González | Creé la app `vendedor` con modelos y serializer. | Implementar la view y las rutas del endpoint GET `/api/vendedor/productos/` y pushear la rama. | No. |
| Candelaria Jazmín Barjollo| Continué con el formulario y trabajé en cargar las categorías desde el backend. | Seguir con el componente, conectar los campos al modelo y vincular el servicio. | No |
| Tomás Agustín Huespe | Creé los servicios usados en login y registro | Corregir problemas de estilizado en la página de registro, y agregar un modulo de validación para el formulario de registro, para validar los campos `contraseña` y `confirmar contraseña`. | No |
---

**11 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Corregí el DER y Modelo Relacional según devoluciones del profesor. Reemplacé emoticones por íconos SVG en la home y ajusté styles.css. Corregí detalles en textos de temp-users.service.ts y register.component.ts. | Revisar pendientes del sprint y preparar material para la entrega. | No. |
| Miguel Flores | Backend completo: modelos Sucursal, Proveedor y StockSucursal, serializers, ViewSets y rutas. Frontend: layout del dashboard con sidebar, ruteo anidado, tabla dinámica de stock con interpolación, navegación desde landing, media queries. Actualización del README. | Soporte al equipo, conexión al backend, detalles finales. | Ninguno. |
| Pedro González | Completé el backend del vendedor y lo pusheé. | Crear el dashboard del vendedor en Angular y abrir el PR. | No. |
| Candelaria Jazmín Barjollo| Logré que el formulario funcione correctamente, también armé la lista de productos y aproveché a corregir unos detalles de estilos y el navbar. Subí todo en PRs. | Revisar los códigos de estado HTTP del backend y corregir últimos detalles. | No. |
| Tomás Agustín Huespe | Corregí problemas de estilizado | Corregir una url mala que rompió el backend con los cambios que Pedro realizó. | No. |
---

**12 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Pedro González | Construí el dashboard del vendedor en Angular con VendedorComponent, CatalogoComponent y VendedorService. Abrí el PR a develop. | Completar documentación en Wiki y mover issues al tablero Kanban. | No. |
| Candelaria Jazmín Barjollo| Verifiqué que el endpoint de productos devuelva los códigos HTTP correctos y completé mis tareas del sprint. | Completar documentación faltante. | No. |
| Tomás Agustín Huespe | Corregí un problema con el backend | Agregar un link para volver al inicio en los templates de login y registro, Documentar todo lo que hice, revisar que no falte nada | No. | 
---

## Sprint Review

| Campo | Detalle |
|---|---|
| Fecha | 12 de mayo de 2026 |
| Duración | 2 horas |
| Participantes | Virginia García, Miguel Flores, Candelaria Barjollo, Aylén Bartolino Luna, Pedro González, Tomás Huespe |

**Funcionalidades presentadas:**
- Dashboard del administrador: gestión de stock con operaciones de consulta, edición y eliminación, indicador visual de stock bajo y contador de registros.
- Dashboard del vendedor: vista diferenciada según rol de usuario.
- Registro e inicio de sesión: formulario de autenticación con validaciones.

**Feedback recibido:**
- Pendiente de recibir por parte del docente al momento de la entrega. Se incorporará en el inicio del Sprint 2.

---

## Sprint Retrospective

| Campo | Detalle |
|---|---|
| Fecha | 12 de mayo de 2026 |
| Duración | 30 minutos |
| Participantes | Virginia García, Miguel Flores, Candelaria Barjollo, Aylén Bartolino Luna, Pedro González, Tomás Huespe |

**¿Qué salió bien?**
- La comunicación entre integrantes fue fluida y constante durante todo el sprint.
- Los mensajes de commit fueron descriptivos y permitieron entender los cambios sin necesidad de revisar el código completo.
- La división de tareas por ramas `feature/` funcionó correctamente y permitió trabajar en paralelo sin bloquearse mutuamente.
- Los problemas técnicos (como la configuración de CORS) se resolvieron de forma colaborativa y rápida.

**¿Qué se puede mejorar?**
- El tablero de tareas y los issues en GitHub no se actualizaron en tiempo real durante el sprint; se completaron de forma retroactiva al final.
- La sincronización de horarios entre integrantes generó algunas demoras en la revisión de Pull Requests.

**¿Qué haremos diferente en el próximo sprint?**
- Traer siempre los últimos cambios de `develop` antes de comenzar a trabajar en la rama propia (`git pull origin develop`) para evitar conflictos al momento de mergear.
- Actualizar el tablero de issues y el board en el momento en que se inicia o completa cada tarea, no al final del sprint.
- Establecer un tiempo máximo de 24 horas para revisar y aprobar Pull Requests entre integrantes.