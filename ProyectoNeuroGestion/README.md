# Sistema de Gestión - NeuroGestión Atacama

Este repositorio presenta el desarrollo del sistema de gestión para NeuroGestión Atacama, bajo una arquitectura de 3 capas.

## Estructura del Repositorio
- **/Backend**: Proyecto ASP.NET Core Web API que contiene la lógica de negocio.
- **/Database**: Script SQL (`script_neurogestion.sql`) que contiene la definición de tablas y datos.
- **/Frontend**: Interfaz de usuario (`index.html`) para la interacción básica con el sistema.

## Documentación Técnica
- **Conexión SQL**: El script incluido define las tablas necesarias para el funcionamiento del sistema.
- **Arquitectura**: Se ha implementado una arquitectura de 3 capas para asegurar la separación de responsabilidades entre la interfaz, la lógica y los datos.

## Despliegue
1. Ejecutar el script SQL en SQL Server para crear la base de datos.
2. Abrir la solución `NeuroGestionApi.sln` en Visual Studio.
3. Configurar la cadena de conexión en `appsettings.json`.