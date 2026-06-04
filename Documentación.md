# Historias de Usuario
**US-01 Registro de productos** - Prioridad: Must - Estimación: 5 pts

Como administrador, quiero dar de alta un producto ingresando su nombre, descripción, precio, código y stock inicial, para que quede disponible en el sistema de gestión de inventario.

**US-02 Consulta de stock por empleado/vendedor**- Prioridad: Must - Estimación: 3 pts

Como empleado o vendedor, quiero consultar el stock disponible de un producto buscándolo por nombre o código, para informar al cliente si hay unidades disponibles antes de cerrar una venta

**US-03 Actualización de stock**- Prioridad: Must - Estimación: 5 pts

Como empleado o vendedor, quiero registrar una entrada o salida de mercadería en un producto existente, para mantener el inventario actualizado tras cada operación.

**US-04 Inicio de sesión**- Prioridad: Must - Estimación: 3 pts

Como usuario registrado (administrador o empleado/vendedor), quiero iniciar sesión con mi usuario y contraseña, para acceder únicamente a las funciones habilitadas para mi rol.

**US-05 Eliminación de producto**- Prioridad: Must- Estimación: 2 pts

Como administrador, quiero eliminar un producto del catálogo, para mantener el inventario libre de productos obsoletos o incorrectamente cargados.

**US-06 Registro/gestión de usuarios** - Prioridad: Must - Estimación: 5 pts

Como administrador del sistema, quiero dar de alta, editar, visualizar y eliminar usuarios (asignándoles rol de administrador o empleado/vendedor), para centralizar el control de acceso a la plataforma y garantizar que cada persona opere con los permisos adecuados.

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