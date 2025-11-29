### Introducción
Este manual está dirigido al administrador del sistema o personal de TI responsable del mantenimiento, seguridad y operación del sistema.
### Funciones del administrador
El administrador tiene acceso total para:
* Crear, editar y eliminar equipos
* Administrar usuarios
* Generar o anular responsivas
* Validar reportes de daños
* Registrar mantenimientos globales
* Generar métricas e informes
* Respaldar base de datos
* Administrar la configuración del sistema
### Administración del inventario
**Alta de equipos**
1. Acceder a Inventario → Nuevo equipo
1. Registrar:
* Código de activo
* Número de serie
* Marca, modelo
* Área o ubicación
* Responsable (opcional)
3. Guardar

**Editar equipo**
1. Buscar equipo
1. Seleccionar Editar
1. Actualizar información
1. Guardar

**Baja o desasignación**
1. Seleccionar equipo
1. Presionar Marcar como inactivo
1. Registrar el motivo
### Administración de usuarios
1. Ir a Panel de administración → Usuarios
1. Crear nuevos usuarios
1. Asignar roles:
* Admin
* Técnico
* Usuario final
4. Activar o desactivar usuarios
### Mantenimiento de la base de datos
Ejecutar desde MySQL:

mysqldump inventario_nadro > respaldo.sql

Restauración

mysql inventario_nadro < respaldo.sql
### Gestión de despliegue
El administrador también puede:
* Actualizar la versión del sistema
* Revisar logs
* Verificar ejecución del servicio Spring Boot
* Administrar el servidor (local o en la nube)

Reinicio del sistema:

sudo systemctl restart inventario.service

O en modo manual:

java -jar inventario.jar
