# ITSM Demo (Aplicación local ASP.NET Core)

README – ITSM Demo (Aplicación local ASP.NET Core)

Descripción general
Esta aplicación es una demo completa de un sistema ITSM (IT Service Management) desarrollada en ASP.NET Core MVC. Permite gestionar usuarios, dispositivos y peticiones simulando un entorno real de soporte informático. La demo funciona completamente en local y utiliza una base de datos SQLite incluida en el proyecto.

Funcionalidades principales
1. Gestión de peticiones
- Listado completo de tickets.
- Ordenación por columnas y búsqueda filtrada.
- Enlace directo a la ficha del usuario asociado.
- Cada ticket se puede abrir o cerrar.
- Las peticiones creadas desde multipetición o petición simple se generan como cerradas.

2. Ficha de usuario
- Muestra nombre, email, grupos del AD simulado y dispositivos asignados.
- Enlaces directos desde dispositivos y peticiones.
- Buscador rápido de usuarios.

3. Inventario de dispositivos
- Listado completo de dispositivos.
- Filtros por columna y búsqueda global.
- Exportación a Excel.
- Enlace a ficha de usuario desde cada línea.

4. Petición simple
- Altas o bajas individuales (impresoras, ordenadores, móviles).
- Campo libre de peticionario.
- Validación automática.

5. Multipetición mediante Excel
Formato esperado:
username, full_name, email, requester_name, action_type, device_type, device_name
Incluye validación, sugerencias y creación de peticiones en bloque.

6. Simulación AD
- Grupos por usuario.
- Buscador combinado.

7. Recursos demo
Ejemplos en Excel y ZIP completo en wwwroot/examples/.

Requisitos
- .NET 8 SDK
- Visual Studio Code o VS2022

Cómo ejecutar
dotnet run
http://localhost:5000/

Créditos
Desarrollado por Oscar Camacho.
