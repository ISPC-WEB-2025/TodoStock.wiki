# Historias de Usuario

## US-01 Registro de productos
**Prioridad:** Must | **Estimación:** 5 pts

Como administrador, quiero dar de alta un producto ingresando su nombre, descripción, precio, código y stock inicial, para que quede disponible en el sistema de gestión de inventario.

**Criterios de aceptación**
- Dado que el administrador está autenticado y accede al formulario de nuevo producto, cuando completa todos los campos obligatorios (nombre, descripción, precio, código y stock inicial) y confirma el alta, entonces el producto queda registrado y aparece en el listado de productos del sistema.
- Dado que el administrador intenta dar de alta un producto, cuando deja vacío uno o más campos obligatorios y confirma el alta, entonces el sistema muestra un mensaje de error indicando qué campos son obligatorios y no registra el producto.
- Dado que el administrador ingresa un código que ya existe en el sistema, cuando confirma el alta, entonces el sistema muestra un mensaje indicando que el código ya está en uso y no duplica el producto.

---

## US-02 Gestión de Stock
**Prioridad:** Must | **Estimación:** 3 pts

Como administrador, quiero gestionar el stock de productos desde el dashboard, para mantener el inventario actualizado y accesible.

**Criterios de aceptación**
- Dado que el administrador está en el dashboard, cuando navega a la sección Productos, entonces debe ver un botón o acceso claro para dar de alta un nuevo producto, que lo lleve a un formulario con los campos: nombre, descripción, precio, código y stock inicial.
- Dado que el administrador está completando el formulario, cuando intenta guardar sin completar nombre, código o precio, entonces el sistema debe mostrar mensajes de error en rojo junto a cada campo faltante y no debe enviar el formulario al backend.
- Dado que el administrador está en el formulario de alta, cuando hace clic en cancelar, entonces debe volver al listado de productos sin que se haya creado ningún registro en la base de datos.

---

## US-03 Actualización de stock
**Prioridad:** Must | **Estimación:** 5 pts

Como vendedor, quiero registrar una entrada o salida de mercadería en un producto existente, para mantener el inventario actualizado tras cada operación.

**Criterios de aceptación**
- Dado que el vendedor selecciona un producto y elige registrar una salida, cuando ingresa una cantidad válida (mayor a cero y menor o igual al stock disponible) y confirma, entonces el sistema descuenta la cantidad del stock y registra el movimiento con fecha y usuario.
- Dado que el vendedor intenta registrar una salida, cuando la cantidad ingresada supera el stock disponible, entonces el sistema muestra un mensaje de error indicando stock insuficiente y no realiza el descuento.
- Dado que el administrador registra una entrada de mercadería, cuando ingresa la cantidad recibida y confirma, entonces el sistema suma la cantidad al stock actual y registra el movimiento.

---

## US-04 Registro/Gestión de Usuarios
**Prioridad:** Must | **Estimación:** 5 pts

Como administrador del sistema, quiero dar de alta, editar, visualizar y eliminar usuarios (asignándoles rol de administrador o vendedor), para centralizar el control de acceso a la plataforma y garantizar que cada persona opere con los permisos adecuados.

**Criterios de aceptación**
- Dado que el administrador del sistema se encuentra en el panel administrador y selecciona la pestaña usuarios, cuando ingresa nombre, apellido, DNI, correo electrónico y selecciona rol del sistema (Administrador o Empleado) y hace clic en el botón "Guardar Usuario", entonces el sistema guarda los datos del usuario registrado y muestra una tabla con los datos registrados: Nombre, Apellido, Email, Rol y Acciones sobre el usuario correspondiente.

---

## US-05 Inicio de Sesión
**Prioridad:** Must | **Estimación:** 3 pts

Como usuario registrado (administrador o empleado), quiero iniciar sesión con mi usuario y contraseña, para acceder únicamente a las funciones habilitadas para mi rol.

**Criterios de aceptación**
- Dado que el usuario ingresa a la pantalla de inicio de sesión, cuando introduce usuario y contraseña correctos y confirma, entonces el sistema autentica al usuario y lo redirige al panel correspondiente a su rol.
- Dado que el usuario intenta iniciar sesión, cuando ingresa usuario o contraseña incorrectos, entonces el sistema muestra un mensaje de credenciales inválidas y no concede acceso.
- Dado que un usuario no autenticado intenta acceder a una URL restringida directamente, cuando el sistema detecta que no hay sesión activa, entonces redirige al usuario a la pantalla de inicio de sesión.

---

## US-06 Eliminación de producto
**Prioridad:** Must | **Estimación:** 2 pts

Como administrador, quiero eliminar un producto del catálogo, para mantener el inventario libre de productos obsoletos o incorrectamente cargados.

**Criterios de aceptación**
- Dado que el administrador selecciona un producto y elige eliminarlo, cuando confirma la acción en el mensaje de confirmación, entonces el producto deja de aparecer en el listado y no puede ser consultado ni seleccionado en nuevos movimientos.
- Dado que el administrador inicia el proceso de eliminación de un producto, cuando cancela la acción en el mensaje de confirmación, entonces el sistema no realiza ningún cambio y el producto permanece en el catálogo.

---

# Frontend
## Estructura de menú
_Home - Quienes somos - Contacto_

## Estructura de carpetas del Frontend
<img width="258" height="619" alt="image" src="https://github.com/user-attachments/assets/f3654c4a-8afd-4f75-afa8-ea6a26a5b9da" />

# Backend
## Planificación de la app
## 🛠️ Planificación de Módulos 
| Módulo | Funcionalidad en TodoStock |
| :--- | :--- |
| **🧍‍♀️ Usuarios y Roles** | Gestión de permisos diferenciados entre **Administradores** (gestión total) y **Empleados/Vendedores** (registro de movimientos). |
| **📦 Gestión de Productos** | Catálogo centralizado con carga de nombre, código, precio y stock inicial, reemplazando las planillas físicas. |
| **🔄 Movimientos de Stock** | Registro en tiempo real de entradas y salidas de mercadería, asegurando trazabilidad total. |
| **🏬 Gestión de Sucursales** | Control de inventario distribuido, permitiendo consultar stock en diferentes depósitos o puntos de venta. |
| **📜 Historial y Auditoría** | Registro histórico de transacciones (quién, cuándo y cuánto) para eliminar la confusión del personal. |
| **🔔 Alertas de Reposición** | Notificaciones automáticas cuando un producto alcanza su umbral mínimo para evitar faltantes. |
| **🤝 Gestión de Proveedores** | Directorio de proveedores asociados a productos para agilizar las órdenes de compra. |

## Diagrama DER
<img width="1196" height="1002" alt="TodoStock-DER-corregido" src="https://github.com/user-attachments/assets/e6662e5c-88a2-4cf2-b072-27536404fcca" />


## Modelo relacional (lógico)
<img width="1127" height="1472" alt="TodoStock-Modelo relacional (lógico)-corregido3" src="https://github.com/user-attachments/assets/2103252b-cf43-4c0f-a7d2-7818611f7e83" />



## Diagrama de clases

```mermaid

classDiagram
    class Categoria {
        - int id_cat
        - String nombre
        + __str__() String
    }

    class Producto {
        - int id_art
        - String nombre
        - String descripcion
        - String codigo
        - float precio_venta
        + __str__() String
    }

    class Sucursal {
        - int id_suc
        - String nombre
        - String direccion
        + __str__() String
    }

    class Proveedor {
        - int id_prov
        - String nombre
        - String cuit
        - String telefono
        - String email
        - String direccion
        + __str__() String
    }

    class StockSucursal {
        - int id_stock
        - int cantidad_stock
        - int stock_min
        + verificarStockMinimo() boolean
        + actualizarStock(cantidad) void
    }

    class ProductoProveedor {
        - int id_enlace
        - float precio_costo
    }

    class Role {
        - int id
        - String nombre
        - String descripcion
        + __str__() String
    }

    class Usuario {
        - int id_usuario
        - String nombre
        - String email
        - String dni
        - Date fecha_nacimiento
        - String password
        - boolean activo
        + __str__() String
    }

    class Movimiento {
        - int id_mov
        - String tipo
        - DateTime fecha_hora
        - int cantidad
        - String motivo
        + registrarMovimiento() void
    }

    %% Relaciones %%
    Categoria "1" -- "*" Producto : clasifica
    Producto "1" -- "*" StockSucursal : tiene
    Sucursal "1" -- "*" StockSucursal : almacena
    
    Producto "1" -- "*" ProductoProveedor : provisto_por
    Proveedor "1" -- "*" ProductoProveedor : provee
    
    Role "1" -- "*" Usuario : asignado_a
    
    %% Relaciones del Movimiento (basadas en tu modelo lógico) %%
    Movimiento "*" -- "1" Producto : involucra
    Movimiento "*" -- "1" Sucursal : ocurre_en
    Movimiento "*" -- "0..1" Proveedor : origina
    Movimiento "*" -- "1" Usuario : registra

```