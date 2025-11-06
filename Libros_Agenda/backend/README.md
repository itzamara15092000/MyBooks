# 📖 Agenda Literaria Personal

## Descripción del Proyecto

La **Agenda Literaria Personal** es una herramienta de productividad diseñada para ayudar a los lectores a **gestionar y optimizar su hábito de lectura**. Esta aplicación permite llevar un registro completo del inventario de libros (TBR - To Be Read), monitorear el progreso de las lecturas activas y obtener métricas clave.

El proyecto está construido inicialmente como un **Frontend puro** (HTML/JS/CSS) con persistencia de datos local, preparando el terreno para una futura migración al **Stack MERN** (MongoDB, Express, React, Node).

## 🚀 Funcionalidades Principales (MVP)

Las siguientes características son funcionales dentro de la versión actual:

* **Gestión de Inventario (CRUD):** Permite al usuario **añadir, editar y eliminar** libros de la agenda.
* **Seguimiento de Estado:** Los libros pueden ser marcados como `Pendiente`, `Leyendo`, `Terminado` o `Abandonado`.
* **Registro de Progreso:** Se puede registrar el número de **página actual** para libros en estado "Leyendo".
* **Métricas de Ritmo:** La aplicación incluye lógica para **calcular y sugerir un ritmo de lectura diario** (páginas/día), ayudando al usuario a estimar la finalización.
* **Estadísticas en Tiempo Real:** Un panel (`dashboard`) muestra métricas agregadas como Total de Libros, Completados, Páginas Leídas y Libros Leyendo Ahora.
* **Persistencia Local:** Los datos se guardan en el **`LocalStorage`** del navegador para mantener la información entre sesiones.

## 💻 Tecnologías (Stack Frontend)

| Componente | Uso |
| :--- | :--- |
| **Frontend** | HTML5 / **JavaScript Puro (Vanilla JS)** |
| **Estilos** | **Tailwind CSS** (vía CDN) |
| **Datos** | **LocalStorage** (Base de datos local simulada) |
| **Backend Mock** | **JavaScript Asíncrono** (`saveBookAPI` para simular llamadas a la API REST) |

## ⚙️ Configuración y Ejecución

### Requisitos

* Un navegador web moderno (para la versión Local).
* **Node.js** y **npm** instalados (para la versión con servidor Mock).

### Modo 1: Ejecución Local (Solo Frontend)

Para ver la interfaz y probar la funcionalidad con `LocalStorage`:

1.  Abre el archivo **`Index.html`** directamente en tu navegador.
2.  La aplicación funcionará completamente, usando el almacenamiento local del navegador para guardar y cargar los datos.

### Modo 2: Ejecución con Servidor Mock (Recomendado para Desarrollo)

Para simular la conexión a la API REST (`saveBookAPI`), se requiere un servidor de *mocking* con Node.js y Express (asumiendo que has creado los archivos `package.json` y `server.js`):

1.  **Instalar dependencias** (Si aún no tienes la carpeta `node_modules`):
    ```bash
    npm install
    ```
2.  **Iniciar el Servidor Mock:**
    ```bash
    npm start
    ```
3.  **Acceder a la Aplicación:** Abre tu navegador y ve a la dirección: `http://localhost:3000/Index.html`

### Observación sobre `saveBookAPI`

La función `saveBookAPI` está incluida en el código como un **ejemplo para la futura integración con una Base de Datos/API real**. Actualmente, envía datos a un *endpoint* simulado (`/api/books`) en el servidor local. Si el servidor Mock no está activo, la función fallará con un mensaje de "Error de conexión con el servidor".

## 📝 Control de Versiones

El proyecto utiliza **Git** para el control de versiones y **GitHub** como plataforma de *hosting* principal.