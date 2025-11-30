A continuación se describen las funcionalidades y mejoras que se planean implementar en versiones posteriores del Sistema de Inventario de Cómputo. Estos requerimientos permitirán ampliar las capacidades del sistema, mejorar la eficiencia operativa y facilitar la administración del inventario a nivel nacional.
### Módulos y Funcionalidades Futuras
**Módulo de Reportes Avanzados**
* Reportes automáticos mensual/trimestral/anual.
* Gráficas de inventario, mantenimientos y fallas por región.
* Exportación en PDF, Excel y CSV.

**Gestión Nacional Centralizada**
* Sincronización automática entre sucursales.
* Panel nacional para visualizar inventario total.
* Control de niveles de stock entre ubicaciones.

**Integración con Activo Fijo / ERP corporativo**
* Conexión mediante API REST o SFTP.
* Validación automática del número de activo.
* Actualización de estatus en ambos sistemas.

**Notificaciones y Alertas**
* Notificación de mantenimientos pendientes.
* Alertas por equipos sin responsiva.
* Recordatorios automáticos mediante correo.

### Mejoras Técnicas Propuestas
**Autenticación y autorización corporativa**
* Integración con Active Directory / LDAP.
* Roles avanzados (Administrador Regional, Técnico, Auditor).

**Optimización de Base de Datos**
* Mejor normalización del catálogo de equipos.
* Índices para búsquedas rápidas de inventario.

**Mejora de la API REST**
* Versionado de API (v1, v2).
* Endpoints dedicados para auditorías y consultas masivas.

**Automatización CI/CD**
* Añadir análisis de calidad de código (SonarCloud).
* Integrar pruebas de integración.
* Despliegues automáticos a ambientes de prueba y producción.

### Interfaz y Experiencia de Usuario (UX/UI)
**Dashboard interactivo**
* Resumen de inventario, mantenimientos y reportes activos.
* Indicadores clave (KPIs).

**Mejoras visuales**
* Formularios más intuitivos.
* Validaciones dinámicas.
* Modo oscuro.

### Requerimientos Administrativos
**Control de cambios**
* Bitácora completa de acciones por usuario.
* Historial de asignaciones y movimientos.

**Auditorías internas**
* Exportación de historial y evidencias.
* Comparación entre inventario físico vs. sistema.