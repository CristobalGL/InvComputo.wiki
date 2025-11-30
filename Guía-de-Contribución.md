Gracias por tu interés en contribuir al Sistema de Inventario de Cómputo de Nadro. Para mantener un flujo de trabajo ordenado, sigue los pasos que se describen a continuación.
### Clonar el repositorio
Abre una terminal y ejecuta: git clone https://github.com/CristobalGL/InvComputo.git

Entra al proyecto: cd tu-repositorio
### Crear una nueva rama (branch)
Antes de hacer cualquier cambio, genera una nueva rama descriptiva:

git checkout -b feature/nombre-de-la-funcionalidad

Ejemplos:
* feature/agregar-formato-FOMI01
* fix/error-en-controlador
* docs/actualizar-readme

### Realizar cambios y confirmar (commit)
Modifica el código y luego registra tus cambios:

git add .

git commit -m "Descripción clara del cambio realizado"

### Subir tu rama al repositorio (push)
git push origin feature/nombre-de-la-funcionalidad

### Crear un Pull Request (PR)
1. Entra al repositorio en GitHub.
1. Te aparecerá un botón para abrir un Pull Request desde tu rama.
1. Selecciona Compare & Pull Request.
1. Escribe un título claro y una descripción detallada del cambio.
1. Enviar el Pull Request.

### Revisión y Merge
* El administrador del repositorio revisará tu código.
* Si es necesario, dejará comentarios para que ajustes tu contribución.
* Una vez aprobado, se realizará el merge a la rama principal.

### Buenas prácticas recomendadas
* Usa nombres de ramas descriptivos.
* Asegúrate de que el código compile antes de enviar.
* Ejecuta pruebas unitarias si aplica.
* Sigue los estándares definidos en el proyecto.