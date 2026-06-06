# Ceremonias de Scrum

# Ceremonias de Scrum - Sprint 1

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

### Virginia García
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

### Miguel Angel Flores Meehan
*   **Backend:** Crear endpoints "GET" detallados de stock y proveedores para el administrador.
*   **Frontend:** Implementar tablas dinámicas en el Dashboard del Admin con botones para editar/eliminar.
*   **Documentación:** Crear la Home de la Wiki en Markdown y la página destinada a ceremonias Scrum.

### Pedro Gonzalez
*   **Backend:** Crear el endpoint de consulta "GET" optimizado para el perfil vendedor.
*   **Frontend:** Armar el Dashboard del Vendedor (enfoque en búsqueda y visualización rápida mediante interpolación).

### Tomas Huespe
*   **Backend:** Implementar serializadores restantes y asegurar la correcta gestión de códigos HTTP (200, 201, 204, 400, 404).
*   **Frontend:** Desarrollar el Formulario Reactivo para el Inicio de Sesión.

---

## Daily Scrum

**4 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Inicié con los primeros pasos del sprint: revisé los requerimientos y empecé a analizar las entidades del sistema para diseñar el DER. | Continuar con el diseño del Diagrama Entidad-Relación (DER). | No. |
| Candelaria Jazmín Barjollo | Reunión inicial del Sprint con mis compañeros, profundizamos en las consignas propuestas por los profesores y comenzamos a trabajar en las bases del proyecto. | Redacción de H-US basándome en RF y RNF. | No. |

---

**5 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Avancé con el diseño del DER, definiendo entidades, atributos y relaciones principales. | Terminar el DER y elaborar el Modelo Relacional, revisando coherencia entre ambos diagramas. Discutir con mis compañeros cosas que haya que corregir. | No. |
| Candelaria Jazmín Barjollo | Redacté las historias de usuario, principalmente la US-01 de Alta de Producto. | Arrancar a pensar cómo estructurar el componente del formulario para desarrollar la H-US 01. | No. |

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
| Tomás Agustín Huespe | Estuve en espera para asignación de tareas. | Mover la view de la landing page que originalmente estaba en el componente app hacia el componente home, y mover los estilos hacia `styles.css` haciéndolos globales. | No. |

---

**8 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Virginia García | Revisé la estructura del proyecto y las tareas asignadas al Integrante 3 para planificar el trabajo del sprint. | Comenzar la redacción del documento de gestión del proyecto: definición, contexto, viabilidad técnica y económica. | No. |
| Aylén Bartolino Luna | Creé la estructura base del proyecto Angular con las carpetas models, services, components y routing, y configuré el sistema de ruteo centralizado. | Crear la Wiki del repositorio en GitHub con las páginas de Home, pasos de instalación, documentación, ceremonias Scrum e integrantes del equipo. Subir el DER y el Modelo Relacional a la wiki. | No. |
| Candelaria Jazmín Barjollo | Observé cómo están organizados los endpoints del backend para saber qué necesito consumir desde el formulario. | Empezar con el HTML del formulario de Alta de Producto. | No. |
| Tomás Agustín Huespe | Moví la view de la landing page de `app.component` hacia `home.component`. | Hacer push de los cambios de ayer y crear el componente de registro. Empezar a trabajar sobre el template de las páginas de login y registro, dándoles su estructura, estilizado y funcionalidades. | No. |

---

**9 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Virginia García | Redacté la sección 1 (Definición y contexto) y la sección 2 (Viabilidad técnica y económica) del documento de gestión del proyecto. | Continuar con la sección 3 (Alcance) y la sección 4 (Objetivos SMART) del documento. | No. |
| Miguel Flores | Revisión de PRs de Aylén. | Correcciones en la BD, arrancar con el backend. | No. |
| Pedro González | Revisé el modelo de base de datos y planifiqué el endpoint del vendedor. | Crear la app `vendedor` en Django con modelos y serializer. | No. |
| Candelaria Jazmín Barjollo | Comencé con el formulario, armé la estructura básica del HTML con Bootstrap. | Seguir con el componente, conectar los campos al modelo y vincular el servicio. | No. |
| Tomás Agustín Huespe | Comencé con las páginas de login y registro. | Agregar dos nuevos servicios para realizar autenticación básica: `temp-users.service` con credenciales de usuarios ficticios y `user-auth.service` que realiza la autenticación de los datos ingresados. | No. |

---

**10 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Virginia García | Completé las secciones 3 (Alcance) y 4 (Objetivos SMART) del documento de gestión. Configuré el entorno de trabajo e implementé los endpoints PUT y DELETE para StockSucursal con los códigos HTTP correctos y configuré CORS. | Conectar los botones Editar y Eliminar con el backend y crear el formulario reactivo de edición de stock. Continuar con la documentación técnica del sprint. | No. |
| Miguel Flores | Aprobé PRs de Aylén. Correcciones en la base de datos (UNIQUE KEY, cambios en script SQL). | Continuar backend y arrancar frontend. | No. |
| Pedro González | Creé la app `vendedor` con modelos y serializer. | Implementar la view y las rutas del endpoint GET `/api/vendedor/productos/` y pushear la rama. | No. |
| Candelaria Jazmín Barjollo | Continué con el formulario y trabajé en cargar las categorías desde el backend. | Seguir con el componente, conectar los campos al modelo y vincular el servicio. | No. |
| Tomás Agustín Huespe | Creé los servicios usados en login y registro. | Corregir problemas de estilizado en la página de registro y agregar un módulo de validación para el formulario de registro, validando los campos `contraseña` y `confirmar contraseña`. | No. |

---

**11 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Virginia García | Conecté los botones Editar y Eliminar con el backend. Implementé el formulario reactivo de edición de stock con validaciones. Mejoré los estilos del dashboard y apliqué diseño responsivo con breakpoints en 768px y 480px. | Redactar la documentación técnica del sprint: criterios de aceptación, sprint review, retrospectiva y daily scrums. | No. |
| Aylén Bartolino Luna | Corregí el DER y Modelo Relacional según devoluciones del profesor. Reemplacé emoticones por íconos SVG en la home y ajusté styles.css. Corregí detalles en textos de temp-users.service.ts y register.component.ts. | Revisar pendientes del sprint y preparar material para la entrega. | No. |
| Miguel Flores | Backend completo: modelos Sucursal, Proveedor y StockSucursal, serializers, ViewSets y rutas. Frontend: layout del dashboard con sidebar, ruteo anidado, tabla dinámica de stock con interpolación, navegación desde landing, media queries. Actualización del README. | Soporte al equipo, conexión al backend, detalles finales. | No. |
| Pedro González | Completé el backend del vendedor y lo pusheé. | Crear el dashboard del vendedor en Angular y abrir el PR. | No. |
| Candelaria Jazmín Barjollo | Logré que el formulario funcione correctamente, armé la lista de productos y corregí detalles de estilos y el navbar. Subí todo en PRs. | Revisar los códigos de estado HTTP del backend y corregir últimos detalles. | No. |
| Tomás Agustín Huespe | Corregí problemas de estilizado. | Corregir una URL incorrecta que rompió el backend con los cambios que Pedro realizó. | No. |

---

**12 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Virginia García | Redacté la documentación técnica del sprint: criterios de aceptación de la US-02, sprint review, retrospectiva y daily scrums. Actualicé el README con los requerimientos del proyecto y completé las secciones de la Wiki del proyecto. | Presentar la entrega final del Sprint 1. | No. |
| Pedro González | Construí el dashboard del vendedor en Angular con VendedorComponent, CatalogoComponent y VendedorService. Abrí el PR a develop. | Completar documentación en Wiki y mover issues al tablero Kanban. | No. |
| Candelaria Jazmín Barjollo | Verifiqué que el endpoint de productos devuelva los códigos HTTP correctos y completé mis tareas del sprint. | Completar documentación faltante. | No. |
| Tomás Agustín Huespe | Corregí un problema con el backend. | Agregar un link para volver al inicio en los templates de login y registro, documentar todo lo realizado y revisar que no falte nada. | No. |

---

## Sprint Review

| Campo | Detalle |
|---|---|
| **Fecha** | 12 de mayo de 2026 |
| **Duración** | 2 horas |
| **Participantes** | Virginia García, Miguel Flores, Candelaria Barjollo, Aylén Bartolino Luna, Pedro González, Tomás Huespe |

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
| **Fecha** | 12 de mayo de 2026 |
| **Duración** | 30 minutos |
| **Participantes** | Virginia García, Miguel Flores, Candelaria Barjollo, Aylén Bartolino Luna, Pedro González, Tomás Huespe |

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

---
---

# Ceremonias de Scrum - Sprint 2

## Sprint Planning

| Campo | Detalle |
|---|---|
| **Fecha** | 28.5.26 |
| **Duración** | 2 hs |
| **Participantes** | Virginia García, Miguel Angel Flores Meehan, Aylen Carolina Bartolino Luna, Candelaria Jazmin Barjollo, Tomás Agustin Huespe, Pedro Gonzalez. |

**Objetivo del sprint:**
Consolidar una aplicación funcional, escalable, modular y conectada mediante APIs REST, integrando Angular y Django REST Framework bajo buenas prácticas de desarrollo profesional, organización del código y trabajo incremental.

**Historias de usuario seleccionadas:**
*   **US-01:** Alta de Producto - Prioridad: **Must** - Estimación: 5 pts.
*   **US-02:** Gestión de Stock - Prioridad: **Must** - Estimación: 3 pts.
*   **US-03:** Consultas del Vendedor - Prioridad: **Must** - Estimación: 3 pts.
*   **US-04:** Registro/Gestión de Usuarios - Prioridad: **Must** - Estimación: 5 pts.
*   **US-05:** Inicio de Sesión - Prioridad: **Must** - Estimación: 3 pts.

**Tareas asignadas:**

### Virginia García
*   **Backend:** Implementar filtros de búsqueda en el endpoint GET de productos (TK37).
*   **Frontend:** Crear servicio Angular para búsqueda de productos, implementar ListaProductosComponent con manejo de resultados y diseño responsive.
*   **Backend:** Implementar MovimientoViewSet con validación de stock y manejo de transacciones (TK43-44).
*   **Documentación:** Completar dailys y reportes de tareas del sprint.

### Aylén Bartolino Luna
*   **Backend:** Configurar Django REST Framework para emitir tokens JWT (TK48). Crear servicio de autenticación en Angular (TK50). Actualizar modelo Usuario y Movimiento.
*   **Documentación:** Actualizar diagramas DER, Relacional y de Clases con la entidad Usuario.

### Candelaria Barjollo
*   **Frontend:** Desarrollar CRUD completo de usuarios: tabla, formulario de alta, edición con modal de confirmación y eliminación (TK56-64).

### Miguel Angel Flores Meehan
*   **Backend:** Implementar validaciones en ProductoSerializer (TK33). Revisar y mergear PRs del equipo. Implementar feature de movimientos (TK43-44), soporte de localización Angular y toasts/modals reutilizables.
*   **Documentación:** Actualizar README y scripts de base de datos.

### Pedro González
*   **Backend:** Agregar restricción de autenticación al UsuarioViewSet (TK79).
*   **Frontend:** Implementar AuthGuard y mensajes de error en login (TK49, TK51).

### Tomás Huespe
*   **Frontend:** Actualizar el proyecto a Angular 21. Completar US-04 (formulario de registro conectado al backend, issues #186, #189, #192). Navbar con nombre de usuario y botón de cierre de sesión.

---

## Daily Scrum

**28 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | . | . | . |
| Tomás Agustín Huespe | . | Trabajé en actualizar Angular de la versión 19 a la 21, e hice el PR. Candelaria testeó mi rama y no encontró ningún problema. Mañana haré el merge a develop. | No. |
| Miguel Flores | . | Iniciaré la migración del proyecto a Angular 21. Actualizaré las dependencias y verificaré compatibilidad con el backend. | No. |
| Virginia Garcia | . | Participaré de la planificación del sprint. Revisaré las tasks asignadas y comenzaré con la configuración del entorno para Angular 21. | No. |
| Candelaria Barjollo | . | Reunión grupal para leer la consigna y determinar puntos de partida para comenzar a trabajar. | No. |

---

**29 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | . | . | . |
| Tomás Agustín Huespe | Actualicé el proyecto a Angular 21. | Haré el merge a develop. Los cambios están listos para que mis compañeros empiecen a trabajar. | No. |
| Miguel Flores | Inicié la migración a Angular 21 (#98). Actualicé las dependencias del proyecto y verifiqué la compatibilidad con el backend. | Continuaré con la migración, resolviendo conflictos de dependencias y probando los componentes existentes. | No. |
| Virginia Garcia | Participé de la reunión de planificación del sprint. Revisé las tasks asignadas para el sprint. | Comenzaré a trabajar en las tasks asignadas. Revisaré el estado actual del frontend y backend. | No. |
| Candelaria Barjollo | Participé en la reunión grupal. | Contrastación de la consigna brindada en la EA3 con el último trabajo entregado para determinar qué tareas nos faltan hacer. Análisis y redacción de las mismas. Compartí el resultado con el equipo de trabajo. | No. |

---

**30 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Participé de la reunión de meet con el equipo. | Crearé el proyecto de GitHub Project para el sprint actual, redactaré las tasks e issues. Dividiré las tareas equitativamente con mis compañeros. | No. |
| Tomás Agustín Huespe | Hice el merge a develop de mis cambios. | Vi que había un archivo package-lock.json de más así que creé un PR para removerlo y también lo agregué al .gitignore. Esto hizo también que se borrara del repositorio en la nube y por ende también del local al hacer git pull. No hay gran lío ya que simplemente se regenera re-instalando las librerías de npm con `npm install`. | No. |
| Miguel Flores | Continué con la migración a Angular 21. Revisé y actualicé los componentes afectados por los cambios de versión. | Agregaré validaciones en ProductoSerializer para campos obligatorios y código único. | No. |
| Virginia Garcia | Revisé el código existente y el estado de las tasks del sprint. Me puse al tanto del avance del equipo. | Comenzaré con el desarrollo de las funcionalidades asignadas para el sprint. | No. |
| Candelaria Barjollo | Dejé el entorno local 100% funcional y actualizado. | Comenzaré con el componente de la tabla de usuarios y conectaré el GET a la API. | Me tiraba un error 401 porque faltaba mandar el token en los headers de la petición, pero ya lo sumé en el servicio. |

---

**31 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Preparé el backlog del proyecto de GitHub, dividí las tareas del sprint y las asigné. Creé la historia de usuario 6 que nos había faltado en el sprint anterior. Modifiqué los diagramas DER y Relacional para agregar la entidad Usuario (con sus correspondientes relaciones) y corregir algunos errores identificados. Subí los nuevos diagramas a la documentación del código en la rama develop (desde rama docs/diagramas-aylen), al drive del equipo y a la wiki. | Haré el diagrama de clases y continuaré con las tasks que tengo asignadas. | Sí. No puedo avanzar con algunas tasks hasta que el compañero asignado resuelva la TK56. |
| Tomás Agustín Huespe | Hice un cambio menor. | Crearé el documento ABP y el poster ABP con información placeholder. Falta completar con lo que se desarrolle desde el documento ABP. | No. |
| Miguel Flores | Implementé validaciones de campos obligatorios y código único en ProductoSerializer. Mergué el PR #171 (feature/validaciones-producto) a develop. | Revisaré los PRs pendientes del equipo y coordinaré las integraciones a develop. | No. |
| Virginia Garcia | Revisé los PRs mergeados del sprint y me actualicé con los cambios en el proyecto. Planifiqué el desarrollo de las tasks de búsqueda y filtrado (TK37). | Comenzaré con la implementación del filtro de búsqueda en ProductoViewSet y ProductoService. | No. |
| Candelaria Barjollo | Dejé la tabla listando los usuarios correctamente desde el back. | Armar el form de alta de usuarios con sus validaciones, la conexión del POST y agregaré modales de feedback. | No. |

---

**1 de junio:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Hice el diagrama de clases con Mermaid. Lo subí a la documentación del código (rama docs/diagramas-aylen → rama develop), al drive del equipo y a la wiki. Creé el modelo Movimiento, definí la clase dentro de la aplicación Inventario. Actualicé el serializer de Producto con un validador a nivel modelo para precios negativos. Actualicé la clase Usuario. Comencé la TK48: configuración en Django REST Framework para emitir tokens en el endpoint de login. Resolví la TK56 que había quedado bloqueada. | Continuaré con la TK48 y empezaré con la TK50. | No. |
| Tomás Agustín Huespe | Creé el poster ABP. | Creé dos nuevas issues #186 y #189 para intentar finalizar la US-04 y me puse a trabajar en ella. En este mismo día fue completada la #186. | No. |
| Miguel Flores | Revisé y mergué múltiples PRs a develop: backend de usuarios (Pedro), TK57-58-59 (Cande), endpoint POST productos (TK32), formulario reactivo de productos (TK36), frontend TK49-51 (Pedro), auth backend (TK79) y filtro de búsqueda (TK37). También refactoricé la ruta de productos. | Continuaré integrando el trabajo del equipo y comenzaré con las tasks de movimientos (TK43-44). | No. |
| Virginia Garcia | Implementé la funcionalidad de búsqueda: agregué filtrado en ProductoViewSet (backend), actualicé ProductoService en Angular, implementé la búsqueda en ListaProductosComponent con manejo de resultados no encontrados y agregué estilos para el buscador. Resolví conflictos de merge en package.json y actualicé dependencias de Angular. Mergué el PR #188 (feature/tk37-filtro-busqueda-get) a develop. | Comenzaré con las tasks de movimientos de stock (TK43-44): serializers y vistas en backend. | No. |
| Candelaria Barjollo | Terminé el alta de usuarios. | Trabajaré en la edición de usuarios. | No. |

---

**2 de junio:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Terminé la TK48. Hice la TK50: crear un servicio de autenticación que gestione el login, guarde el token y maneje el estado de la sesión. | Completaré los reportes de tareas para que mis compañeros estén al tanto de mis acciones. | No. |
| Tomás Agustín Huespe | Creé dos issues y completé una de ellas. | Finalicé la issue #189. Creé la issue #192 ya que vi que el formulario de registro aún no enviaba datos al backend mediante el consumo de API REST. Esta fue otra issue ligada a la US-04. | No. |
| Miguel Flores | Trabajé en la feature TK43-44 de movimientos: agregué el campo id_usuario a la clase Movimiento, actualicé el modelo con clave foránea y mergué el PR #194. | Continuaré con el desarrollo de movimientos en backend y frontend. | No. |
| Virginia Garcia | Desarrollé la feature de movimientos (TK43-44): implementé MovimientoViewSet con validación de stock y manejo de transacciones, MovimientoSerializer con campos adicionales opcionales, formulario de registro de movimientos con validaciones y visualización de movimientos con manejo de estados de carga y error. Refactoricé el enrutamiento de URLs. Mergué el PR #191 a develop. | Revisaré el código junto al equipo, haré testing de los endpoints de movimientos y resolveré bugs si los hay. | No. |
| Candelaria Barjollo | Dejé el formulario de edición trayendo los datos. | Conectar el método PUT con el backend y trabajar en la función para el borrado. | El back me rebotaba la edición con error 400 por no mandar el password. Lo hice obligatorio también al editar y se solucionó. |

---

**3 de junio:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Tomás Agustín Huespe | Finalicé una issue y creé otra. | Creé dos PRs: uno para cambiar el funcionamiento del form de registro en el frontend (PR #193) y otro para agregar las URL de registro y la vista en el backend (PR #196) para comunicarse con la BDD y crear nuevos usuarios desde el frontend. Con estos dos cambios, finalicé la issue #192. | No. |
| Miguel Flores | Continué con la feature TK43-44 de movimientos. Regeneré package-lock.json para ajustarlo a las dependencias de Angular v21. Mergué el PR #195. | Seguiré con las mejoras de UX en el formulario de movimientos y el filtrado por sucursal. | No. |
| Virginia Garcia | Realicé testing de los endpoints de movimientos implementados. Revisé el código integrado en develop y coordiné con el equipo. | Revisaré posibles mejoras en los componentes de movimientos y apoyaré al equipo con sus tasks. | No. |
| Candelaria Barjollo | Terminé la conexión de la edición y probé el delete. | Trabajar en la TK64 armando un modal de Bootstrap para confirmar antes de eliminar usuarios. | La API hace un borrado lógico pero no filtra inactivos en el GET. |

---

**4 de junio:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Me mantuve al tanto vía WhatsApp con mis compañeros, pero no trabajé en el código. | Actualizar nuevos errores detectados en los diagramas. | No. |
| Tomás Agustín Huespe | Trabajé en el form de registro y finalicé una issue. | Trabajé en la realización del documento ABP. Vi también que había páginas en las que faltaba autenticación y que no hay feedback si el usuario hizo login. Si el usuario es recién registrado, se emite una alerta desde la consola "Usuario sin rol definido". Creé dos issues al respecto para rastrear estos problemas: #206 y #207. | No. |
| Miguel Flores | Me mantuve al tanto del avance del equipo vía WhatsApp, pero no trabajé directamente en el código. | Retomaré el trabajo en la feature de movimientos: filtrado por sucursal, nombre de producto y sucursal en movimientos. | No. |
| Virginia Garcia | Me mantuve al tanto del avance del equipo vía WhatsApp. Revisé el código integrado en develop. | Revisaré y documentaré los endpoints implementados. Apoyaré al equipo con las tasks pendientes. | No. |
| Candelaria Barjollo | Avancé en la finalización del CRUD. | Continuar con tareas pendientes en edición y borrado de usuarios. | No. |

---

**5 de junio:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Actualicé los diagramas y los subí a la documentación del código, a la wiki y al drive del equipo. | Completar las dailys que me faltó registrar. | No. |
| Tomás Agustín Huespe | Trabajé en el documento ABP y en el navbar. | Trabajé en cerrar la issue #206. Creé e hice merge del PR #209: ahora se muestra el nombre de usuario y el botón de cerrar sesión cuando se inicia sesión. También trabajé en finalizar el documento ABP y la documentación. | No. |
| Miguel Flores | Agregué soporte de localización de Angular (polyfills y TypeScript). Reemplacé alerts nativos por toasts y modals reutilizables. Refactoricé modelos duplicados y corregí imports. Actualicé URLs del frontend con el nuevo prefijo /api/inventario/. Agregué scripts de inicialización y reseteo de base de datos (#202). Mergué los PRs #203, #204 y #205. | Completaré las dailys y reportes de tareas pendientes. | No. |
| Virginia Garcia | Revisé el estado final del sprint, verifiqué la integración de los componentes de movimientos en develop y apoyé al equipo en la revisión de PRs. | Completaré las dailys y reportes de tareas pendientes del sprint. | No. |
| Candelaria Barjollo | Dejé el CRUD listo y funcionando. | Cerrar las TK62 y TK63 agregando diseño responsive general, la navbar hamburguesa y CSS Grid. Subir la documentación de mis dailys. | No. |

---

## Sprint Review

| Campo | Detalle |
|---|---|
| **Fecha** | 6 de junio de 2026 |
| **Duración** | 2 horas |
| **Participantes** | Virginia García, Miguel Flores, Candelaria Barjollo, Aylén Bartolino Luna, Pedro González, Tomás Huespe |

**Funcionalidades presentadas:**
- Alta de Producto: endpoint POST con validaciones en serializer y formulario reactivo en Angular.
- Gestión de Stock: CRUD completo con filtro de búsqueda y diseño responsive.
- Consultas del Vendedor: catálogo con filtrado por sucursal y registro de movimientos (entradas/salidas).
- Gestión de Usuarios: CRUD completo con roles, modal de confirmación y diseño responsive.
- Inicio de Sesión: autenticación JWT, AuthGuard, routing por rol y persistencia de sesión en localStorage.

**Feedback recibido:**
- Pendiente de recibir por parte del docente al momento de la entrega. Se incorporará en el inicio del Sprint 3.

---

## Sprint Retrospective

| Campo | Detalle |
|---|---|
| **Fecha** | 6 de junio de 2026 |
| **Duración** | 30 minutos |
| **Participantes** | Virginia García, Miguel Flores, Candelaria Barjollo, Aylén Bartolino Luna, Pedro González, Tomás Huespe |

**¿Qué salió bien?**
- La integración entre frontend y backend mediante APIs REST se completó exitosamente en todas las User Stories.
- El uso de ramas `feature/` y la revisión de PRs permitió trabajar en paralelo sin bloqueos graves.
- La resolución colaborativa de problemas técnicos complejos (JWT, CORS, conflictos de merge, migración a Angular 21).
- La comunicación constante por WhatsApp y reuniones de Meet permitió coordinar dependencias entre tareas.
- Se completaron las 5 User Stories planificadas con el 100% de sub-issues cerradas en GitHub.

**¿Qué se puede mejorar?**
- Algunas dailys no se registraron en tiempo real y debieron completarse de forma retroactiva al cierre del sprint.
- La detección tardía de issues de autenticación en páginas secundarias (#206, #207) generó trabajo adicional al final del sprint.
- La sincronización de horarios entre integrantes siguió generando demoras en la revisión de Pull Requests.

**¿Qué haremos diferente en el próximo sprint?**
- Mantener el hábito de `git pull origin develop` antes de cada sesión de trabajo para evitar conflictos de merge.
- Registrar las dailys y actualizar el tablero de issues en el momento en que se inicia o completa cada tarea.
- Sostener el tiempo máximo de 24 horas para revisar y aprobar Pull Requests entre integrantes.
- Incorporar testing de autenticación y rutas protegidas desde el inicio del sprint para detectar problemas de acceso con anticipación.