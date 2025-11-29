# Requerimientos de Software
## Lenguaje y Frameworks:

Java 17 o Java 21 (LTS recomendado)

Spring Boot 3.x

Spring Data JPA

Spring Web (REST API)

Spring Validation

Spring Boot DevTools (entorno de desarrollo)

# Requerimientos de Hardware
## Para ejecución mínima del sistema o servidor local:

Servidor o PC Local

CPU: 2 núcleos o superior

RAM: 4 GB mínimo (8 GB recomendado para desarrollo)

Almacenamiento: 5 GB libres

Sistema Operativo:

* Windows 10/11

* Linux Ubuntu Server 20.04/22.04

* macOS (opcional)

# Requerimientos de Servidores
## Servidor de Aplicación
La aplicación se ejecuta mediante el servidor embebido de Spring Boot (Tomcat 10), por lo que no requiere configuración adicional.

Parámetros:

* Puerto por defecto: 8080

* Protocolo: HTTP/REST

* Compatibilidad: Java WAR/JAR ejecutable
## Servidor de Base de Datos
MySQL Server
* Versión recomendada: MySQL 8.0.30 o superior
* Motor de almacenamiento: InnoDB
* Codificación: UTF-8
* Usuario dedicado para la aplicación
* Base de datos sugerida: inventario_nadro

Tablas principales:
* equipos
* usuarios
* responsivas
* mantenimientos
* reportes_danos
* historial_acciones
# Requerimientos de Integración Continua (CI)
Archivos:
* .github/workflows/ci.yml
Acciones mínimas:
* Compilación con Maven
* Ejecución de pruebas JUnit
* Construcción del JAR de Spring Boot
Paquetes de CI:
* actions/checkout@v3
* actions/setup-java@v3
* actions/cache@v3 (opcional)