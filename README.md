# Dashboard de Datos con Fetch API - Práctica 2

Este proyecto es una aplicación web interactiva que consume la API REST pública de JSONPlaceholder para mostrar perfiles de usuarios y sus publicaciones correspondientes de forma asíncrona, sin bloquear el hilo principal del navegador.

## 🚀 Características Principales

- **Consumo Asíncrono:** Uso de `Fetch API` con sintaxis `async/await` para peticiones HTTP.
- **Módulos ES6:** El código está dividido en módulos (`api.js` y `dashboard.js`) para separar la lógica de conexión de la lógica de manipulación del DOM.
- **Renderizado Dinámico:** Generación de tarjetas de usuario directamente desde JavaScript.
- **Filtro en Tiempo Real:** Barra de búsqueda que filtra resultados instantáneamente manipulando el DOM.
- **Manejo de Estados:** Indicadores visuales de carga (Spinner), éxito y manejo de errores (bloques try/catch/finally).

## 🛠️ Requisitos de Ejecución (¡Importante!)

Debido a que el proyecto utiliza **Módulos ES6** (`<script type="module">`), por razones de seguridad (políticas CORS), los archivos **no pueden abrirse directamente desde el sistema de archivos** (`file:///`). 

Es estrictamente necesario ejecutar el proyecto a través de un servidor web local.

### Instrucciones para levantar el entorno:

**Opción 1: Usando Python (Recomendado)**
1. Abre una terminal en el directorio raíz del proyecto.
2. Ejecuta el servidor integrado de Python:
   ```bash
   python -m http.server
3. Abre tu navegador web y navega a: http://localhost:8000

**Opción 2: Usando Visual Studio Code**

1. Abre el proyecto en VS Code.

2. Instala la extensión Live Server.

3. Haz clic derecho sobre el archivo dashboard.html y selecciona "Open with Live Server".

## 📂 Estructura del Proyecto
- *index.html:* Estructura base de la interfaz y contenedores dinámicos.

- *estilos.css:* Sistema de grillas y diseño visual de las tarjetas y estados de carga.

- *api.js:* Módulo encargado exclusivamente de las peticiones HTTP (fetch).

- *dashboard.js:* Módulo principal que importa los servicios, escucha los eventos del usuario e inyecta el HTML en el DOM.
