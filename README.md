# Widsyord – Creador de widgets para YouTube

**Widsyord** es una aplicación web que permite crear widgets personalizados para mostrar información y videos de canales de YouTube en cualquier sitio web.

Su funcionamiento es sencillo: selecciona uno de los diseños disponibles, introduce el enlace de un canal de YouTube, visualiza cómo quedará el widget y genera el código necesario para integrarlo en tu página web.

## Demo

Puedes probar la aplicación en línea:

### [Ver demo de Widsyord](https://widsyord.vercel.app/)

Desde la demo puedes seleccionar uno de los diseños, introducir un canal de YouTube y visualizar el resultado antes de generar el código del widget.

## Vista previa de la aplicación

![INTERFAZ INICIAL](public/imgs/readme/widsyord1.png)

## Características

- **Cuatro diseños disponibles:** explora diferentes apariencias para presentar el contenido de un canal de YouTube.
- **Validación de canales:** introduce el enlace de un canal y comprueba si es válido.
- **Vista previa en tiempo real:** visualiza el diseño seleccionado junto con la información y los videos del canal.
- **Generación de código:** crea el código necesario para insertar el widget en tu sitio web.
- **Copia de código:** copia fácilmente el código generado para utilizarlo donde lo necesites.
- **Interfaz intuitiva:** disfruta de un proceso sencillo que no requiere conocimientos avanzados de programación para crear un widget.

## ¿Cómo utilizar Widsyord?

Crear un widget es un proceso de cuatro pasos:

1. **Selecciona un diseño:** explora los cuatro diseños disponibles y elige el que mejor se adapte a tu sitio web.
2. **Introduce tu canal:** pega el enlace de tu canal de YouTube y selecciona la opción **Comprobar** para validar el enlace.
3. **Visualiza el resultado:** revisa la vista previa con la información y los videos del canal. Si estás conforme, selecciona **Crear widget**.
4. **Integra el widget:** copia el código generado y pégalo en el lugar de tu sitio web donde quieras mostrarlo.
   ![SCRIPT DE WIDGET GENERADO](public/imgs/readme/widsyord4.png)
   > **Nota:** Es necesario contar con conexión a internet para consultar la información del canal de YouTube y mostrar correctamente el contenido del widget.

## Tecnologías utilizadas

La versión actual de Widsyord está desarrollada con las siguientes tecnologías:

| Tecnología   | Uso                                        |
| ------------ | ------------------------------------------ |
| React        | Construcción de la interfaz de usuario.    |
| JavaScript   | Lógica y funcionalidades de la aplicación. |
| HTML5        | Estructura de la aplicación.               |
| CSS3         | Estilos y presentación visual.             |
| Bootstrap    | Componentes y diseño adaptable.            |
| Vite         | Entorno de desarrollo y compilación.       |
| React Router | Navegación entre vistas.                   |
| Font Awesome | Iconografía de la interfaz.                |

La información de los canales y sus videos se obtiene mediante un servicio web.

## Evolución del proyecto

Widsyord comenzó como una aplicación desarrollada con **PHP, HTML, CSS, JavaScript y Bootstrap**.

Posteriormente, el proyecto fue reorganizado y migrado a **React**, manteniendo su propósito original e incorporando una estructura orientada a la selección de diseños, la visualización previa y la generación del código de los widgets.

Esta evolución permitió modernizar la aplicación y organizar mejor sus componentes y funcionalidades.

## 📌 Requisitos

- Un navegador web moderno.
- Conexión a internet para consultar la información de YouTube.
- Un sitio web donde insertar el código generado.
