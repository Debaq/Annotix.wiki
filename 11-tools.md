# 🛠️ Herramientas (Tools)

Este documento describe las **tools de Annotix**, su propósito, comportamiento esperado y cómo interactúan con el CanvasManager y el ToolManager.

Cada tool es un **módulo autónomo**, diseñado para resolver una tarea específica de interacción gráfica.

---

## 🧩 Concepto de Tool

Una **Tool**:

* Representa un modo de interacción
* Responde a eventos normalizados del canvas
* Mantiene su propio estado interno
* No renderiza directamente fuera del canvas

Interfaz común:

```js
onActivate()
onDeactivate()
onMouseDown(event, world)
onMouseMove(event, world)
onMouseUp(event, world)
onWheel(event)
```

---

## 🖱️ SelectTool

### 🎯 Propósito

Permite **seleccionar, mover y editar** anotaciones existentes.

### 🧠 Comportamiento

* Detecta colisiones con anotaciones
* Resalta el elemento seleccionado
* Permite drag & drop

### 📌 Estados internos

* `selectedAnnotation`
* `isDragging`

### ⚠️ Errores comunes

* No limpiar selección al desactivar
* No distinguir click vs drag

---

## ✋ PanTool

### 🎯 Propósito

Permite **desplazar la vista** del canvas sin modificar los datos.

### 🧠 Comportamiento

* Actualiza `panX` y `panY`
* No crea ni modifica anotaciones
* Suele usarse como tool temporal

### 📌 Estados internos

* `startX`, `startY`
* `isPanning`

### ⚠️ Errores comunes

* Confundir coordenadas de mundo y pantalla
* No restaurar la tool previa

---

## 📦 BBoxTool

### 🎯 Propósito

Permite crear **bounding boxes** rectangulares sobre la imagen.

### 🧠 Comportamiento

* Click inicial fija el origen
* Drag define dimensiones
* Mouse up confirma la anotación

### 📌 Estados internos

* `startPoint`
* `currentBox`

### ⚠️ Errores comunes

* Crear cajas con dimensiones negativas
* No normalizar coordenadas

---

## ✏️ DrawTool

### 🎯 Propósito

Permite **dibujar trazos libres** sobre el canvas.

### 🧠 Comportamiento

* Registra una secuencia de puntos
* Renderiza un overlay temporal
* Confirma al soltar el mouse

### 📌 Estados internos

* `points[]`
* `isDrawing`

### ⚠️ Errores comunes

* Demasiados puntos (performance)
* No suavizar trazos

---

## 🔍 ZoomTool (opcional)

### 🎯 Propósito

Controlar el **nivel de zoom** del canvas.

### 🧠 Comportamiento

* Responde al wheel del mouse
* Ajusta el zoom manteniendo foco

### 📌 Estados internos

* `zoomLevel`

---

## 🧪 Buenas prácticas para Tools

* Una responsabilidad por tool
* Estado interno mínimo
* Nunca acceder directamente al DOM
* Delegar render al CanvasManager
* Limpiar estado en `onDeactivate()`

---

## 🔄 Relación entre tools

```text
ToolManager
 ├─ SelectTool
 ├─ PanTool
 ├─ BBoxTool
 ├─ DrawTool
 └─ ZoomTool
```

Solo una tool puede estar activa a la vez.

---

## 📌 Relación con otros documentos

* ToolManager → `10-tool-manager.md`
* CanvasManager → `09-canvas-manager.md`
* Patrones de diseño → `07-patrones-diseno.md`

---

**Última actualización**: Diciembre 2025
