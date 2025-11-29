# Configuración del Producto
La aplicación utiliza archivos de configuración estándar de Spring Boot para definir los parámetros de conexión, comportamiento de la aplicación y servicios internos.
### Archivos de Configuración Principales
Configurar en el application.properties
* Conexión a la base de datos
* Parámetros de JPA/Hibernate
* Puerto del servidor
* Comportamientos de logs
### Perfiles de Configuración (Opcionales)
Se pueden agregar archivos según el entorno:
* application-dev.properties → Desarrollo
* application-test.properties → Pruebas
* application-prod.properties → Producción
### Archivo de CI/CD – GitHub Actions
Se configura con las siguientes propiedades:
* Instalación de Java
* Compilación con Maven
* Pruebas automáticas (JUnit)

# Configuración de los Requerimientos
Esta sección describe cómo configurar y preparar los requerimientos necesarios para ejecutar el sistema correctamente.
### Configuración del Entorno Java
Requerimientos:
* Java JDK 17 o 21
* Maven 3.8+
### Configuración de Base de Datos MySQL
* Instalar MySQL 8.0+
* Crear la base de datos: CREATE DATABASE inventario_nadro;
* Crear usuario para la aplicación: CREATE USER 'inventario_user'@'localhost' IDENTIFIED BY 'password123'; GRANT ALL PRIVILEGES ON inventario_nadro.* TO 'inventario_user'@'localhost';
* Actualizar credenciales en application.properties.
### Configuración de Dependencias (pom.xml)
El proyecto utiliza Maven, por lo que los módulos y librerías se definen en:
* pom.xml
### Configuración del Servidor de Aplicación
El sistema usa Tomcat embebido, no requiere instalación externa.
* Puerto por defecto: 8080
* Puerto configurable desde application.properties: server.port=8080