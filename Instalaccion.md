# Instalación del Ambiente de Desarrollo
Sigue estos pasos para configurar el entorno necesario para ejecutar el sistema de Gestión de Inventario de Cómputo.
### Requisitos previos
* Java JDK Versión 17 o 21 (LTS)
* Maven Versión 3.8+
* MySQL Server Versión 8.0+
* Git Última versión
* IDE recomendado IntelliJ IDEA, VS Code o Eclipse
### Clonar el repositorio
Abrir la terminal Bash en el equipo donde se desea clonar el repositorio y ejecutar los siguientes comandos en orden.
1. git clone https://github.com/CristobalGL/InvComputo
2. cd "tu-repositorio"
### Configurar la base de datos MySQL
1. Inicia el servidor MySQL.
2. Crea la base de datos: CREATE DATABASE inventario_nadro
3. Crea un usuario (opcional):

CREATE USER 'inventario_user'@'localhost' IDENTIFIED BY 'password123';

GRANT ALL PRIVILEGES ON inventario_nadro.* TO 'inventario_user'@'localhost';
### Configurar application.properties
1. Acceder a la ruta: src/main/resources/application.properties
2. Agregar las siguientes propiedades:

spring.datasource.url=jdbc:mysql://localhost:3306/inventario_nadro

spring.datasource.username=inventario_user

spring.datasource.password=password123

spring.jpa.hibernate.ddl-auto=update

spring.jpa.show-sql=true
### Ejecutar la aplicación
1. En la consola Bash ejecutar: mvn spring-boot:run
2. Acceder a la aplicación en un navegador con la ruta: http://localhost:8080
