# Arquitectura del proyecto

Esta aplicación sigue un enfoque basado en Screaming Architecture, donde la estructura del código refleja claramente la funcionalidad principal del sistema. En este caso, la funcionalidad central es la gestión de tareas. La arquitectura está dividida en capas bien definidas, con un énfasis en la separación de responsabilidades entre la interfaz de usuario y la lógica de negocio.

El proyecto utiliza JavaScript con ViteJS para el desarrollo rápido y eficiente del frontend. La lógica de la aplicación está modularizada y estructurada de manera que cada módulo tiene una responsabilidad específica. Siguiendo el principio de Single Responsibility, los componentes del frontend, la manipulación de datos y las funcionalidades específicas de las tareas (como creación, edición, y eliminación) están desacopladas.

## Estructura de archivos y carpetas

```bash
├─── /public                # Archivos estáticos
├─── /src 
│   ├─── /modules            # Componentes reutilizables de la interfaz
│   ├─── /routes             # Archivo encargado de administrar rutas y llamar componentes 
│   ├─── /services           # Archivos encargados de la lógica de negocio y obtener datos de la API
│   └─── index.js            # Punto de entrada principal de la aplicación
└─── /index.html             # Archivo de inicio de la aplicación
```

### Descripción

`index.html`

El archivo HTML principal que carga la aplicación y donde se inyecta el código del frontend compilado. Este archivo puede contener enlaces a hojas de estilo, scripts u otros recursos de /public.

`/public`

Este directorio contiene archivos estáticos que no se procesan ni se empaquetan, pero que son accesibles directamente desde la aplicación. Estos archivos generalmente incluyen:

* **Imágenes:** Recursos estáticos como iconos, logos o cualquier imagen que se necesite cargar sin procesar.
* **Archivos estáticos:** Archivos como favicon.ico, robots.txt, o archivos que la aplicación necesita en su forma original.

`/src`

Este directorio contiene todos los archivos fuente de la aplicación, incluyendo la lógica del frontend, los componentes y la gestión de rutas.

