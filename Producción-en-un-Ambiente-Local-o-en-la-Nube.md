# Implementación en Producción
Puedes implementar la solución localmente, en un servidor físico, o en la nube.
Aquí están los métodos más comunes.
### Implementación en producción local
**Paso 1**: Construir el JAR.

Ejecutar en Bash: mvn clean package -DskipTests

Esto generara el siguiente archivo: target/inventario-0.0.1-SNAPSHOT.jar

**Paso 2**: Ejecutar el servidor local.

Ejecutar en Bash: java -jar target/inventario-0.0.1-SNAPSHOT.jar

### Implementación en la nube
Para esta implementación se recomienda Railway.

Es una de las aplicaciones mas utilizadas para proyectos JAVA.

Para utilizarlo es necesario realizar los siguientes paso:
1. Registrase en la web de Railway.
1. Crear un entorno para cargar el repositorio.
1. Crear y gestionar un servidor SQL (dentro del mismo Railway).
1. Ejecutar sesion de pruebas para validar la conectividad.
1. Ejecutar en linea el proyecto y acceder con la URL proporcionada por Railway.