# 🏗️ Arquitectura General

Este documento describe la **arquitectura general de Annotix**, explicando cómo se organizan sus componentes, cómo interactúan entre sí y cuáles fueron las decisiones de diseño que guiaron su implementación.

Annotix está construido bajo una arquitectura **modular, desacoplada y orientada a responsabilidades**, lo que permite escalar el sistema, agregar nuevas herramientas de anotación y extender los flujos de *Machine Learning* sin modificar el núcleo.

---

## 🧠 Principios de diseño

Annotix fue diseñado siguiendo los siguientes principios:

* **Separación de responsabilidades**: cada módulo tiene una función clara
* **Desacoplamiento**: los componentes se comunican mediante eventos y managers
* **Extensibilidad**: agregar nuevos tipos de canvas o herramientas no requiere reescritura
* **Frontend-first**: la aplicación funciona completamente en el navegador
* **Backend opcional**: el connector ML es independiente del frontend

Estos principios se reflejan directamente en la estructura del proyecto y en la interacción entre módulos.

---

## 🗂️ Vista de alto nivel

A nivel conceptual, Annotix se divide en cuatro grandes capas:

1. **Interfaz de Usuario (UI)**
2. **Sistema de Canvas y Herramientas**
3. **Gestión de Datos y Proyectos**
4. **Integración con Machine Learning (opcional)**

Cada capa puede evolucionar de manera independiente.

---

## 🎨 Interfaz de Usuario (UI)

La capa de UI es responsable de:

* Renderizar la interfaz
* Manejar estados visuales
* Conectar acciones del usuario con el sistema interno

### Componentes clave

* `index.html` – Punto de entrada
* `ui-manager.js` – Control central del estado visual
* `modals`, botones y paneles
* `shortcuts-manager.js` – Atajos de teclado

La UI **no contiene lógica de negocio pesada**. Su función es emitir eventos y reflejar cambios de estado.

---

## 🖼️ Sistema de Canvas y Herramientas

Este es el **núcleo funcional** de Annotix.

### Canvas

El canvas es responsable de:

* Dibujar imágenes
* Renderizar anotaciones
* Capturar eventos de mouse

Arquitecturalmente:

* `canvas-base.js` define el comportamiento común
* Cada tipo de anotación extiende esta base

Tipos de canvas incluyen:

* Bounding Boxes
* Polygons
* Masks
* Keypoints
* Landmarks
* Timeseries

### Herramientas

Las herramientas definen **cómo interactúa el usuario** con el canvas:

* Selección
* Pan / Zoom
* Creación de anotaciones

El `tool-manager.js` se encarga de:

* Activar/desactivar herramientas
* Coordinar eventos
* Mantener la herramienta actual

Esto permite cambiar o agregar herramientas sin afectar el canvas base.

---

## 🧩 Gestión de proyectos y datos

Esta capa maneja:

* Proyectos
* Imágenes
* Anotaciones
* Exportaciones

### Módulos principales

* `project-manager.js` – Ciclo de vida de proyectos
* `gallery-manager.js` – Gestión de imágenes
* `export-manager.js` – Serialización de anotaciones
* `database-manager.js` – Persistencia local

Los datos se almacenan **localmente en el navegador**, lo que permite trabajo offline.

---

## 🔄 Comunicación interna (Event Bus)

Para evitar dependencias directas entre módulos, Annotix utiliza un **Event Bus**:

* `event-bus.js`

Este sistema permite:

* Comunicación desacoplada
* Menor acoplamiento entre UI, canvas y datos
* Mayor facilidad para debug y extensión

Ejemplo conceptual:

```
UI → Evento → Tool Manager → Canvas → Evento → UI
```

---

## 🤖 Integración con Machine Learning

La integración con ML es **opcional** y se realiza mediante un **connector externo en Python**.

### Características

* Ejecuta entrenamiento e inferencia
* Usa YOLO (Ultralytics)
* Permite exportar modelos a ONNX

### Arquitectura desacoplada

* El frontend no depende directamente del backend
* El connector puede evolucionar sin afectar la UI
* Annotix puede funcionar sin ML

Esto facilita despliegues livianos y uso educativo.

---

## 📦 Progressive Web App (PWA)

Annotix incorpora capacidades de PWA:

* `sw.js` – Service Worker
* `manifest.json` – Configuración de instalación

Esto permite:

* Cacheo de recursos
* Uso offline
* Instalación como aplicación

La arquitectura PWA está integrada sin acoplarse al resto del sistema.

---

## 🔁 Flujo general del sistema

Flujo típico de uso:

1. El usuario interactúa con la UI
2. La UI emite eventos
3. El Tool Manager procesa la acción
4. El Canvas responde y renderiza
5. Las anotaciones se almacenan
6. Opcionalmente se exportan o envían al connector ML

Este flujo es consistente para todos los tipos de proyectos.

---

## 🧭 Ventajas de esta arquitectura

* Fácil mantenimiento
* Escalable
* Modular
* Ideal para proyectos educativos y profesionales
* Permite agregar nuevas features sin romper existentes

---

## 🚀 Próximo paso

Continúa con:

👉 **[04 - Glosario](04-glosario.md)** – Definición de términos y conceptos clave

---

<div align="center">

**Annotix Documentation**
Arquitectura General

</div>
