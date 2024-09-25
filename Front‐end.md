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

***

`/public`

Este directorio contiene archivos estáticos que no se procesan ni se empaquetan, pero que son accesibles directamente desde la aplicación. Estos archivos generalmente incluyen:

* **Imágenes:** Recursos estáticos como iconos, logos o cualquier imagen que se necesite cargar sin procesar.
* **Archivos estáticos:** Archivos como favicon.ico, robots.txt, o archivos que la aplicación necesita en su forma original.

***

`/src`

Este directorio contiene todos los archivos fuente de la aplicación, incluyendo la lógica del frontend, los componentes y la gestión de rutas.

***

`/modules`

Este directorio contiene los diferentes módulos que tendrá la app con la estructura descrita en la anterior [gráfica](#estructura-de-archivos-y-carpetas).

***

`/routes`

Este directorio es el encargado de manejar la gestión de rutas dentro de la aplicación. 

***

* `/routes/routes.js`

Archivo encargado de la definición de rutas, como `/`, `/tasks`, o `/login`.

**Ejemplo de rutas:**
```javascript
export const routes = [
  {
    path: 'signup',
    component: SignUp
  }
]
```

***

* `/routes/index.js`

Componente router que se encarga de redirigir las rutas a los componentes correspondientes.

***

`/services`

Este directorio contiene la lógica de negocio de la aplicación. Aquí se alojan los archivos que se encargan de la comunicación con la API o la gestión de datos. En lugar de incluir la lógica en los componentes de la UI, se desacopla la responsabilidad hacia esta capa.

* **Gestión de datos:** Los servicios se encargan de interactuar con la API para obtener, enviar o modificar datos. Por ejemplo, aquí realizarías las peticiones HTTP para obtener las tareas, actualizarlas o eliminarlas.
* **Centralización de la lógica de negocio:** Mantener esta lógica separada facilita la modularidad y reutilización de código. Además, si en el futuro se cambia la fuente de los datos (por ejemplo, cambios en la API), solo se necesitará modificar esta capa.

***

`index.js`

Este es el punto de entrada principal de la aplicación, el archivo donde se inicializa todo el código del frontend. Aquí se inicializa el `router` para que se muestre el contenido requerido.