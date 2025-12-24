# 📘 Introducción

Bienvenido a la documentación oficial de **Annotix**.

Annotix es una aplicación web moderna orientada a la **anotación de datos para Computer Vision**, diseñada para facilitar la creación, edición y exportación de datasets utilizados en tareas de *Machine Learning* como detección de objetos, segmentación, clasificación y análisis temporal.

Esta wiki tiene como objetivo servir como **referencia técnica completa** tanto para usuarios que desean utilizar Annotix como para desarrolladores que necesiten **entender, mantener o extender el sistema**.

---

## 🎯 ¿Qué es Annotix?

Annotix es una herramienta **frontend-first**, ejecutada directamente en el navegador, que permite:

* Anotar imágenes usando múltiples tipos de herramientas (BBox, Polygon, Mask, Keypoints, etc.)
* Gestionar proyectos y galerías de imágenes
* Exportar anotaciones en formatos compatibles con pipelines de ML
* Integrarse con un **connector en Python** para entrenamiento e inferencia con modelos de *Computer Vision* (por ejemplo YOLO)
* Funcionar como **Progressive Web App (PWA)**, permitiendo uso offline y una experiencia similar a una aplicación de escritorio

El proyecto está pensado para ser **modular, extensible y desacoplado**, de forma que nuevas herramientas, formatos o flujos de trabajo puedan agregarse sin reescribir el núcleo del sistema.

---

## 🧠 Problema que resuelve

En muchos proyectos de *Machine Learning*, la anotación de datos suele ser:

* Manual y repetitiva
* Dependiente de herramientas externas
* Poco integrada con el flujo de entrenamiento e inferencia

Annotix busca resolver estos problemas ofreciendo:

* Una **interfaz unificada** para anotación y revisión
* Herramientas especializadas según el tipo de proyecto
* Exportación directa a formatos usados por modelos de visión por computador
* Un flujo claro desde **imagen → anotación → dataset → modelo**

---

## 🧩 Principales capacidades

Entre las funcionalidades más importantes de Annotix se encuentran:

* 🎨 **Sistema de Canvas avanzado**

  * Múltiples tipos de anotación
  * Manejo preciso de eventos de mouse y teclado
  * Soporte para zoom, pan y selección

* 🖼️ **Gestión de imágenes y proyectos**

  * Galerías dinámicas
  * Tipos de proyecto configurables

* ⌨️ **Shortcuts y herramientas**

  * Atajos de teclado
  * Cambio dinámico de herramientas

* 🌐 **Internacionalización (i18n)**

  * Soporte multi-idioma
  * Archivos de traducción desacoplados

* 🤖 **Integración con Machine Learning**

  * Connector en Python
  * Entrenamiento con YOLO (Ultralytics)
  * Inferencia y exportación ONNX

* 📦 **PWA**

  * Service Worker
  * Caché de recursos
  * Instalación como app

---

## 👥 Público objetivo

Esta documentación está pensada para:

* 👨‍💻 **Desarrolladores** que quieran entender o modificar el código
* 🤖 **Ingenieros de Machine Learning** que necesiten generar datasets
* 🧪 **Investigadores** que trabajen con Computer Vision
* 🎓 **Estudiantes** que quieran aprender sobre herramientas de anotación

No es necesario conocer todo el stack desde el inicio; la wiki está organizada para poder leerse **de forma progresiva**.

---

## 🗺️ Cómo usar esta Wiki

Se recomienda seguir el siguiente orden:

1. Introducción (este documento)
2. Instalación y setup del entorno
3. Arquitectura general del sistema
4. Módulos específicos según tu interés (Canvas, Tools, ML, PWA)

Cada sección profundiza tanto en el **qué hace** cada componente como en el **por qué fue diseñado de esa manera**.

---

## 📌 Alcance de la documentación

Esta wiki cubre:

* Arquitectura frontend (JavaScript)
* Diseño del sistema de canvas y herramientas
* Flujo de datos interno
* Integración con el backend/connector
* PWA e internacionalización

No cubre en profundidad:

* Teoría matemática de Machine Learning
* Uso genérico de YOLO u OpenCV fuera de Annotix

---

## 🚀 Próximos pasos

Continúa con:

👉 **[Instalación](wiki/02-instalacion.md)** – Cómo ejecutar Annotix localmente y preparar el entorno de desarrollo

---

<div align="center">

**Annotix Documentation**
Versión inicial de la Wiki

</div>
