# 🗂️ Estructura del Proyecto

Este documento describe la **estructura de carpetas y archivos de Annotix**, explicando el propósito de cada componente y cómo se relaciona con el resto del sistema.

La organización del proyecto refleja una arquitectura **modular y desacoplada**, pensada para facilitar el mantenimiento, la extensibilidad y el trabajo colaborativo.

---

## 📁 Vista general

La estructura principal del proyecto es la siguiente:

```
Annotix-main/
├── index.html
├── manifest.json
├── sw.js
├── favicon.ico
├── css/
├── js/
├── locales/
├── icons/
├── connector/
├── LICENSE
├── README.md
└── .gitattributes
```

Cada uno de estos elementos cumple una función específica dentro del sistema.

---

## 📄 Archivos raíz

### `index.html`

Punto de entrada de la aplicación.

* Define la estructura base del DOM
* Carga hojas de estilo y módulos JavaScript
* Inicializa la aplicación

---

### `manifest.json`

Archivo de configuración de la **Progressive Web App**.

Define:

* Nombre de la aplicación
* Íconos
* Modo de visualización
* Colores y comportamiento de instalación

---

### `sw.js`

Service Worker de Annotix.

Responsable de:

* Cacheo de recursos
* Soporte offline
* Control del ciclo de vida de la PWA

---

### `favicon.ico`

Ícono mostrado en la pestaña del navegador.

---

## 🎨 Carpeta `css/`

Contiene todos los estilos de la aplicación, organizados por responsabilidad.

Archivos destacados:

* `variables.css` – Variables globales (colores, tamaños)
* `base.css` – Reset y estilos base
* `layout.css` – Estructura general
* `canvas.css` – Estilos del canvas
* `components.css` – Componentes reutilizables
* `modals.css` – Ventanas modales
* `responsive.css` – Adaptación a distintos tamaños

Esta separación facilita el mantenimiento y la personalización visual.

---

## 🧠 Carpeta `js/`

Contiene el **núcleo lógico** de Annotix.

### Archivos principales

* `app.js` – Bootstrap e inicialización global
* `ui-manager.js` – Estado y control de la UI
* `tool-manager.js` – Gestión de herramientas activas
* `canvas-manager.js` – Coordinación del canvas
* `event-bus.js` – Comunicación desacoplada
* `gallery-manager.js` – Gestión de imágenes
* `project-manager.js` – Ciclo de vida de proyectos
* `export-manager.js` – Exportación de anotaciones
* `shortcuts-manager.js` – Atajos de teclado
* `database-manager.js` – Persistencia local

Estos archivos implementan el patrón **Manager**, centralizando responsabilidades.

---

## 🎨 Subcarpeta `js/canvas/`

Define los distintos tipos de canvas y anotaciones.

Estructura:

```
js/canvas/
├── canvas-base.js
├── canvas-bbox.js
├── canvas-polygon.js
├── canvas-mask.js
├── canvas-keypoints.js
├── canvas-landmarks.js
├── canvas-obb.js
├── canvas-timeseries.js
└── canvas-factory.js
```

### Componentes clave

* `canvas-base.js` – Comportamiento común
* `canvas-factory.js` – Creación dinámica según tipo
* Archivos específicos por tipo de anotación

Este diseño permite agregar nuevos tipos de canvas sin modificar los existentes.

---

## 🌐 Carpeta `locales/`

Contiene los archivos de internacionalización.

Ejemplo:

```
locales/
├── en.json
├── es.json
├── fr.json
├── pt.json
├── ja.json
└── ...
```

Cada archivo define las traducciones para un idioma específico.

---

## 🖼️ Carpeta `icons/`

Incluye los íconos utilizados por la PWA en distintos tamaños.

Son referenciados desde `manifest.json`.

---

## 🤖 Carpeta `connector/`

Contiene el **backend opcional en Python** para tareas de *Machine Learning*.

Estructura simplificada:

```
connector/
├── motor_server.py
├── requirements.txt
├── BUILD_INSTRUCTIONS.md
├── CONNECTOR_README.md
├── ROADMAP.md
└── modules/
```

### Subcarpeta `modules/`

Incluye módulos de ML independientes.

Ejemplo:

```
modules/
└── ultralytics_yolo/
    ├── trainer.py
    ├── module.json
    └── requirements.txt
```

Esto permite agregar nuevos modelos o pipelines sin afectar el resto del sistema.

---

## 📐 Organización y convenciones

* Separación clara entre UI, lógica y datos
* Uso consistente de nombres descriptivos
* Archivos pequeños y especializados
* Evitar dependencias circulares

Esta estructura facilita:

* Debugging
* Escalabilidad
* Incorporación de nuevos desarrolladores

---

## 🚀 Próximo paso

Continúa con:

👉 **[06 - Stack Tecnológico](06-stack-tecnologico.md)** – Tecnologías utilizadas y justificación

---

<div align="center">

**Annotix Documentation**
Estructura del Proyecto

</div>
