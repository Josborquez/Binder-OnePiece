# 🏴‍☠️ One Piece TCG Digital Binder

Una aplicación web Full Stack para gestionar y visualizar una colección de cartas de **One Piece Card Game**. Este proyecto permite consultar el catálogo oficial, descargar las imágenes para uso **offline** y filtrar cartas con una interfaz moderna y responsiva.

![Project Screenshot](https://via.placeholder.com/800x400?text=Vista+Previa+del+Binder) 
*(Puedes reemplazar este link con una captura real de tu proyecto más adelante)*

## 🚀 Características

* **Arquitectura MVC:** Backend (Node.js) y Frontend (React) separados limpiamente.
* **Web Scraper Automatizado (Puppeteer):**
    * Descarga automática de metadatos y cartas desde el sitio oficial.
    * Sistema anti-crash con reintentos automáticos.
    * Soporte para cartas Paralelas (Alt-Art).
    * Paginación inteligente y recuperación de fallos.
* **Modo Offline:** Las imágenes se guardan localmente para una carga instantánea.
* **Búsqueda Avanzada:** Filtrado por Color, Tipo, Set, Icono de Bloqueo y Texto.
* **UI Moderna:** Diseño "Dark Mode" utilizando TailwindCSS v3.4.
* **Paginación en Cliente:** Manejo fluido de miles de cartas.

## 🛠️ Tecnologías

### Frontend (Client)
* React + Vite
* TailwindCSS 3.4.17
* Lucide React (Iconos)

### Backend (Server)
* Node.js + Express
* Puppeteer (Scraping)
* fs-extra (Manejo de archivos)
* Axios

---

## 📋 Requisitos Previos

Antes de instalar, asegúrate de tener en tu computador:
1.  **Node.js** (Versión 18 o superior recomendada).
2.  **Git**.

---

## ⚙️ Instalación y Configuración (Paso a Paso)

Si descargas este proyecto en un **nuevo PC**, sigue estos pasos:

### 1. Clonar el Repositorio
```bash
git clone <URL_DE_TU_REPOSITORIO>
cd op-binder

2. Instalar Dependencias del Servidor
Bash

cd server
npm install
Esto instalará Express, Puppeteer y las herramientas de sistema.

3. Instalar Dependencias del Cliente
Abre una nueva terminal (o regresa atrás con cd ..) y ve a la carpeta del cliente:

Bash

cd client
npm install
▶️ Ejecución del Proyecto
Necesitas correr dos terminales simultáneamente.

Terminal 1: Backend (Puerto 3001)
Este proceso maneja la API y el Scraping.

Bash

cd server
npm run dev
Nota: Al arrancar por primera vez, si no existe la base de datos, el sistema comenzará automáticamente a descargar las cartas. Puedes ver el progreso en esta terminal.

Terminal 2: Frontend (Puerto 5173)
Este proceso levanta la interfaz visual.

Bash

cd client
npm run dev
Abre tu navegador en: http://localhost:5173

🔧 Comandos Útiles y Utilidades
Forzar actualización / Reparar Base de Datos
Si tienes imágenes descargadas pero no aparecen en la aplicación (imágenes huérfanas), o si se interrumpió una descarga:

Abre una terminal en la carpeta server.

Ejecuta el script de reparación:

Bash

node src/utils/fixDb.js
Esto escaneará tu carpeta de imágenes y sincronizará el archivo db.json automáticamente.

Estructura del Proyecto
Plaintext

op-binder/
├── client/                 # Frontend React
│   ├── src/
│   │   ├── components/     # UI (Cards, Pagination, Filters)
│   │   ├── hooks/          # Lógica (useCards)
│   │   └── services/       # Conexión API
│   └── ...
└── server/                 # Backend Node.js
    ├── data/               # Aquí vive db.json (Base de datos)
    ├── public/images/      # Aquí se guardan las imágenes (JPG/PNG)
    ├── src/
    │   ├── controllers/    # Lógica de endpoints
    │   ├── scrapers/       # Lógica de Puppeteer (Scraping)
    │   └── utils/          # Scripts de reparación y descarga
    └── nodemon.json        # Configuración para ignorar reinicios
🐛 Solución de Problemas Comunes
Error "Execution context was destroyed": Es normal durante el scraping si la web oficial tarda en responder. El script V6+ está diseñado para reintentar automáticamente. Solo espera.

Las imágenes no cargan: Asegúrate de que el servidor (Backend) esté corriendo en el puerto 3001.

Loop infinito de reinicios: Verifica que exista el archivo server/nodemon.json y que esté configurado para ignorar la carpeta data y public.

Hecho con 🏴‍☠️ para el Rey de los Piratas.


---

### Pasos extra para subirlo a GitHub (Guía Rápida)

Como vas a subir esto a GitHub, hay un detalle **CRÍTICO**: No querrás subir las 3900 imágenes ni la carpeta `node_modules` porque pesan demasiado.

1.  **Configura el `.gitignore` en la raíz (o en cada carpeta):**
    Asegúrate de que en `server/.gitignore` tengas esto para **no** subir las imágenes (cada usuario debe descargarlas con tu scraper):

    ```text
    node_modules
    .env
    /public/images/cards/*
    !/public/images/cards/.gitkeep
    /data/*.json
    ```
    *(Nota: Si quieres respaldar tu `db.json` sí puedes quitar la última línea, pero las imágenes se recomienda no subirlas).*

2.  **Comandos para subir:**
    ```bash
    git init
    git add .
    git commit -m "Initial commit: One Piece Binder V1"
    git branch -M main
    git remote add origin <URL_DE_TU_GITHUB>
    git push -u origin main
    ```