# 📖 Glosario

Este glosario define los **términos clave utilizados en Annotix** y en el resto de esta documentación.

Su objetivo es unificar el vocabulario técnico y facilitar la comprensión del sistema, especialmente para nuevos colaboradores, estudiantes o evaluadores.

---

## 🅰️ A

### **Annotation (Anotación)**

Representación estructurada de una información asociada a una imagen o dato visual.

En Annotix, una anotación puede ser:

* Bounding Box
* Polígono
* Máscara
* Punto clave (Keypoint)
* Serie temporal

Las anotaciones son el **resultado principal** del uso de la herramienta.

---

## 🅱️ B

### **Bounding Box (BBox)**

Rectángulo definido por coordenadas que encierra un objeto de interés dentro de una imagen.

Es uno de los formatos de anotación más comunes en detección de objetos (por ejemplo YOLO).

---

## 🅲 C

### **Canvas**

Área interactiva donde se renderiza la imagen y se dibujan las anotaciones.

En Annotix:

* El canvas captura eventos de mouse y teclado
* Renderiza dinámicamente las anotaciones
* Es extensible mediante clases base

### **Canvas Base**

Clase base que define el comportamiento común de todos los tipos de canvas.

Incluye:

* Gestión de eventos
* Renderizado
* Estados comunes

---

## 🅳 D

### **Dataset**

Conjunto estructurado de imágenes y anotaciones utilizado para entrenar o evaluar modelos de *Machine Learning*.

Annotix permite generar datasets compatibles con distintos pipelines.

---

## 🅴 E

### **Event Bus**

Mecanismo de comunicación interna desacoplada entre módulos.

Permite que componentes como UI, Canvas y Managers se comuniquen sin depender directamente unos de otros.

---

## 🅶 G

### **Gallery**

Conjunto de imágenes cargadas dentro de un proyecto.

Es gestionada por el `gallery-manager` y permite navegación, selección y actualización dinámica.

---

## 🅸 I

### **Inference (Inferencia)**

Proceso mediante el cual un modelo entrenado genera predicciones a partir de datos nuevos.

En Annotix, la inferencia puede realizarse:

* A través del connector en Python
* Mediante modelos exportados a ONNX

### **i18n (Internationalization)**

Sistema que permite mostrar la interfaz en múltiples idiomas.

Annotix utiliza archivos JSON desacoplados para soportar distintos idiomas.

---

## 🅼 M

### **Manager**

Clase encargada de coordinar una responsabilidad específica del sistema.

Ejemplos:

* Canvas Manager
* Tool Manager
* Gallery Manager
* UI Manager

Este patrón mejora la organización y el mantenimiento del código.

### **Mask (Máscara)**

Tipo de anotación que define áreas arbitrarias mediante píxeles o polígonos.

Muy utilizada en tareas de segmentación.

---

## 🅿️ P

### **PWA (Progressive Web App)**

Aplicación web que puede instalarse y ejecutarse como una app nativa.

Annotix utiliza:

* Service Worker
* Manifest
* Cacheo de recursos

### **Project (Proyecto)**

Unidad lógica que agrupa:

* Imágenes
* Anotaciones
* Configuración

Cada proyecto define el tipo de anotaciones permitidas.

---

## 🆂 S

### **Service Worker**

Script que se ejecuta en segundo plano y permite:

* Cacheo
* Modo offline
* Control de recursos

Es un componente clave de la PWA.

### **Shortcut**

Atajo de teclado que ejecuta una acción específica.

Los shortcuts mejoran la productividad durante la anotación.

---

## 🆃 T

### **Tool (Herramienta)**

Modo de interacción activo del usuario con el canvas.

Ejemplos:

* Selección
* Pan
* Creación de Bounding Box

El Tool Manager controla cuál herramienta está activa.

---

## 🆈 Y

### **YOLO (You Only Look Once)**

Familia de modelos de detección de objetos en tiempo real.

Annotix soporta integración con YOLO a través de Ultralytics y exportación ONNX.

---

## 📌 Notas finales

Este glosario crecerá junto con Annotix.

Si se agregan nuevos conceptos, herramientas o flujos, se recomienda actualizar este documento para mantener coherencia en toda la wiki.

---

## 🚀 Próximo paso

Continúa con:

👉 **[05 - Estructura del Proyecto](05-estructura-proyecto.md)** – Organización de carpetas y archivos

---

<div align="center">

**Annotix Documentation**
Glosario

</div>
