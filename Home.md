# ¡Bienvenidxs a la wiki de CodeLab! 

Somos un equipo de desarrolladores que están cursando la Tecnicatura en Desarrollo Web y Aplicaciones Móviles en el ISPC. Actualmente estamos trabajando en la app 📦 TodoStock, un sistema de gestión de inventario que permite la gestión del stock de productos, proveedores y sucursales stock de distintos tipos de empresas.

## En esta wiki iremos dejando registro de: 

- [DEPLOY] poner link
- [Pasos de instalación] poner link
- [Nuestras Ceremonias Scrum]esto va?
- [Documentación](Documentación) 
- [Integrantes del Equipo y Roles](Integrantes-del-Equipo-y-Roles)

🚀 Configuración del Backend (Django)
Para que el servidor funcione en tu computadora local, seguí estos pasos:

1. Entorno Virtual y Dependencias
Primero, asegurate de tener tu entorno virtual activo y luego instalá todas las librerías necesarias:

Bash
# Navegar a la carpeta backend
cd Backend

# Instalar dependencias
pip install -r requirements.txt

2. Base de Datos (MySQL)
Es obligatorio configurar la base de datos local:

Abrí tu gestor de MySQL (Workbench, phpMyAdmin o consola).

Ejecutá el script que se encuentra en: Backend/database/todostock_db.sql. Esto creará las tablas CATEGORIA y PRODUCTO con datos de prueba.

3. Variables de Entorno (.env)
Para que Django se conecte a tu MySQL y tenga seguridad, necesitás un archivo .env.

Creá un archivo llamado .env en la raíz de la carpeta Backend.

Copiá y pegá el siguiente contenido (completando con tus datos):

Fragmento de código
DB_NAME=todostock
DB_USER=tu_usuario_de_mysql
DB_PASSWORD=tu_contraseña_de_mysql
DB_HOST=127.0.0.1
DB_PORT=3306
SECRET_KEY=cualquier-cosa-2026

4. Ejecución del Servidor
Una vez configurado todo, levantá el backend:

Bash
python manage.py runserver
Podes verificar que los datos están saliendo correctamente entrando a: [http://127.0.0.1:8000/api/productos/](https://www.google.com/search?q=http://127.0.0.1:8000/api/productos/)

🛠️ Tecnologías Usadas
Backend: Django 5.x & Django REST Framework.

Base de Datos: MySQL.

Frontend: Angular (En proceso).

Control de Versiones: Git & GitHub.

📄 Documentación
Los diagramas de diseño (DER y Modelo Relacional) se encuentran disponibles en la Wiki de este repositorio y en el documento de entrega oficial. (FALTA)