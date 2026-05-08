# Trabajo Práctico N°2 - Blazor WebAssembly

**Institución:** ITES (Instituto Tecnológico de Educación Superior)
**Materia:** Programación III / Aplicación Móvil
**Estudiante:** Joaquín Gaspar Seitz
**Ambiente:** .NET 10.0+ / Blazor WebAssembly Stand-Alone

##  Descripción del Proyecto

Este repositorio contiene el código fuente correspondiente al Trabajo Práctico N°2. Se trata de una aplicación web del lado del cliente desarrollada en Blazor WebAssembly (WASM). El proyecto tiene como objetivo demostrar el dominio en la creación de componentes Razor, el ciclo de vida de la aplicación, el modelado de datos en C# y el enrutamiento interno.

##  Características Implementadas

El proyecto cumple con las siguientes consignas requeridas:

1. **Modelado de Datos y Visualización:**
   * Implementación de la clase `Persona` dentro de la carpeta `Models` con las propiedades requeridas (Id, NombreCompleto, Email, Domicilio, FechaNacimiento, RutaImagen).
   * Componente `/lista-personas` (`ListaPersona.razor`) que utiliza el método de ciclo de vida `OnInitialized` para generar y renderizar una colección de 10 instancias ficticias en una tabla HTML dinámica.

2. **Componentes Reutilizables y Parámetros:**
   * Creación del componente encapsulado `Saludo.razor` que recibe un atributo `[Parameter]` de tipo string.
   * Instanciación múltiple del componente en la vista principal (`Home.razor`), demostrando la inyección de distintos valores al parámetro.

3. **Control de Acceso (Login):**
   * Formulario de validación en la ruta `/login` (`Login.razor`) utilizando enlace de datos bidireccional (`@bind`).
   * Lógica de verificación en C# que restringe el acceso exclusivamente a las credenciales predefinidas (Usuario: "alumno" / Contraseña: "1234") y proporciona feedback visual condicional.

4. **Interfaz y Estilos:**
   * Integración de clases utilitarias de **Bootstrap 5** (Grid System, Cards, Flexbox y tablas) para el diseño responsivo de la interfaz de usuario y controles.
   * Actualización del menú de navegación (`NavMenu.razor`) implementando el componente `<NavLink>` para el enrutamiento del lado del cliente.

## Cómo ejecutar el proyecto

Para ejecutar el código de manera local y visualizar la aplicación:

1. Clonar el presente repositorio en la máquina local.
2. Abrir el archivo de solución (`.sln`) utilizando **Visual Studio 2022**.
3. Asegurarse de tener instalado el SDK de .NET 9.0 o superior.
4. Verificar que el proyecto principal esté establecido como "Proyecto de inicio".
5. Ejecutar la solución (F5 o Ctrl+F5). Visual Studio compilará los binarios y lanzará la aplicación en el navegador predeterminado.
*(Nota: El archivo `.gitignore` está configurado para excluir las carpetas `bin` y `obj`, evitando subir las DLLs compiladas al repositorio, tal como se solicita en la consigna).*
