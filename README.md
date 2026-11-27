# Sistema de Gestión de Inventario

Aplicación web para administrar el inventario de una tienda. Permite **registrar, editar, consultar y eliminar** productos y categorías, con validaciones para evitar datos incorrectos.

![Captura del sistema](captura.png)

## Instalación

1. Clonar el repositorio
2. Abrir la solución en Visual Studio
3. Crear la base de datos con el script SQL incluido
4. Ajustar la cadena de conexión en el archivo Web.config
5. Ejecutar el proyecto con F5

## Tecnologías utilizadas

- C#
- ASP.NET MVC (.NET Framework 4.7.2)
- Entity Framework 6
- SQL Server
- Git

## Funcionalidades

- CRUD de productos
- CRUD de categorías
- Validaciones: el nombre es obligatorio, el precio debe ser mayor a 0 y la cantidad no puede ser negativa

Más información sobre ASP.NET MVC en [este enlace](https://learn.microsoft.com/aspnet/mvc).