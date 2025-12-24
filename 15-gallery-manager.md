# 🖼️ GalleryManager

El **GalleryManager** es el componente responsable de la **gestión de imágenes** dentro de Annotix. Su función principal es controlar la carga, selección y cambio de imágenes, manteniendo sincronizados el estado interno del sistema y la interfaz de usuario.

Este manager es crítico porque **cambiar de imagen impacta a casi todos los subsistemas** (canvas, tools, historial y UI).

---

## 🎯 Responsabilidades principales

El GalleryManager se encarga de:

* Cargar imágenes desde el origen definido
* Gestionar la lista / galería de imágenes
* Controlar la imagen actualmente seleccionada
* Emitir eventos de cambio de imagen
* Coordinar la limpieza de estados dependientes

❌ **No es responsable de**:

* Renderizar anotaciones
* Manejar herramientas
* Gestionar historial directamente
* Manipular el canvas

---

## 🧠 Rol dentro de la arquitectura

```text
Gallery UI
   ↓ (select image)
GalleryManager
   ↓ (events)
CanvasManager
ToolManager
HistoryManager
UIManager
```

El GalleryManager actúa como:

* *Orquestador de contexto visual*
* *Fuente de verdad de la imagen activa*
* *Disparador de reinicialización de estados*

---

## 🧩 Inicialización

Durante el arranque de la aplicación:

1. Se carga la lista de imágenes disponibles
2. Se registra el listener de selección
3. Se define la imagen inicial
4. Se notifica al sistema del estado inicial

Ejemplo conceptual:

```js
galleryManager.init()
galleryManager.loadImages()
galleryManager.selectInitial()
```

---

## 🖼️ Selección de imagen

Cuando el usuario selecciona una imagen:

```text
Click miniatura
 → GalleryManager.select(imageId)
 → emitir image:changed
```

Efectos colaterales esperados:

* Canvas se limpia
* Se carga la nueva imagen
* Se reinician tools activas
* El historial se reinicia o segmenta
* La UI se actualiza

---

## 🔔 Eventos emitidos

Eventos clave:

* `image:changed`
* `image:loaded`
* `gallery:ready`

Estos eventos permiten que otros managers reaccionen **sin acoplamiento directo**.

---

## 🔄 Sincronización con otros managers

### 🎨 CanvasManager

* Limpia el canvas
* Ajusta zoom y pan
* Renderiza la nueva imagen

### 🛠️ ToolManager

* Cancela tool activa
* Resetea estados temporales

### 🕒 HistoryManager

* Limpia undo / redo
* Evita mezclar acciones entre imágenes

### 🎛️ UIManager

* Resalta imagen activa
* Actualiza contadores
* Deshabilita acciones inválidas

---

## ⚠️ Errores comunes

### ❌ El canvas no cambia de imagen

* Evento `image:changed` no emitido
* CanvasManager no suscrito

### ❌ Se mezclan anotaciones de imágenes distintas

* History no reiniciado
* IDs de imagen no aislados

### ❌ El botón funciona pero la imagen no cambia

* Selección no pasa por GalleryManager
* Lógica duplicada en la UI

---

## 🧪 Buenas prácticas

* Toda selección debe pasar por GalleryManager
* Nunca cambiar imagen directamente desde la UI
* Usar eventos para desacoplar
* Aislar estados por imagen

---

## 📌 Relación con otros documentos

* Flujo general → `08-flujo-aplicacion.md`
* CanvasManager → `09-canvas-manager.md`
* UIManager → `14-ui-manager.md`
* HistoryManager → `13-history-manager.md`

---

**Última actualización**: Diciembre 2025
