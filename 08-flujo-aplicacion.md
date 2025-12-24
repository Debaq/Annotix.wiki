# 🔄 Flujo de la Aplicación

Este documento describe el flujo completo de ejecución de Annotix, desde que la aplicación se carga en el navegador hasta que el usuario interactúa con el canvas y crea anotaciones.

El objetivo es entender **qué ocurre, en qué orden y qué componentes participan**, facilitando el debugging y la extensión del sistema.

---

## 🟢 1. Carga inicial de la aplicación

Al abrir la aplicación en el navegador:

1. El navegador carga `index.html`
2. Se importa el archivo principal `app.js`
3. Se inicializan los managers centrales
4. Se registran listeners globales
5. Se prepara la UI inicial

```text
index.html
   ↓
app.js
   ↓
initApp()
```

---

## 🧠 2. Inicialización de Managers

Durante el arranque se crean instancias únicas de los managers principales:

* `CanvasManager`
* `ToolManager`
* `UIManager`
* `GalleryManager`
* `KeyboardManager`
* `HistoryManager`

Estos managers:

* Mantienen su propio estado
* Se comunican mediante eventos
* No dependen directamente entre sí

```text
App
 ├─ CanvasManager
 ├─ ToolManager
 ├─ UIManager
 ├─ GalleryManager
 ├─ KeyboardManager
 └─ HistoryManager
```

---

## 🖼️ 3. Selección y carga de una imagen

Cuando el usuario selecciona una imagen:

1. `GalleryManager` detecta el archivo
2. Se valida el formato
3. Se emite un evento `image:selected`
4. `CanvasManager` recibe el evento
5. El canvas se redimensiona
6. Se renderiza la imagen base

```text
Usuario
   ↓
GalleryManager
   ↓ (event: image:selected)
CanvasManager
   ↓
Render imagen
```

---

## 🧰 4. Selección de herramientas (Tools)

Cuando el usuario selecciona una herramienta:

1. UI dispara el evento de selección
2. `ToolManager` activa la tool correspondiente
3. La tool anterior se desactiva
4. Se actualiza el estado visual de la UI

Cada tool:

* Maneja su propio estado interno
* Expone handlers estándar

```js
onMouseDown()
onMouseMove()
onMouseUp()
```

---

## 🖱️ 5. Flujo de eventos de mouse

El flujo de eventos sigue siempre el mismo patrón:

```text
Evento DOM
   ↓
CanvasManager
   ↓
ToolManager
   ↓
Tool activa
```

Ejemplo:

1. Mouse down en canvas
2. `CanvasManager` captura el evento
3. Se delega a `ToolManager`
4. La tool activa procesa el evento
5. Se solicita un re-render

---

## ✏️ 6. Creación de anotaciones

Durante una anotación:

1. La tool calcula coordenadas
2. Se crea una entidad de anotación
3. Se guarda en memoria
4. Se renderiza sobre el canvas
5. Se registra en el historial

```text
Tool
 → Annotation
 → CanvasManager.render()
 → HistoryManager
```

---

## ↩️ 7. Undo / Redo

Cuando el usuario usa undo / redo:

1. `KeyboardManager` detecta el shortcut
2. Se llama a `HistoryManager`
3. Se restaura el estado previo
4. Se fuerza un re-render del canvas

Esto asegura:

* Operaciones reversibles
* Estado consistente

---

## 🔁 8. Render Loop

El renderizado sigue un ciclo controlado:

1. Limpiar canvas
2. Dibujar imagen base
3. Dibujar anotaciones
4. Dibujar overlays temporales

```text
clear()
 → image
 → annotations
 → overlays
```

No existe un loop continuo: el render se dispara **solo cuando es necesario**, mejorando el rendimiento.

---

## ⌨️ 9. Shortcuts de teclado

Los shortcuts funcionan así:

1. Evento de teclado global
2. `KeyboardManager` interpreta la acción
3. Se ejecuta el comando asociado

Ejemplos:

* Cambiar tool
* Undo / Redo
* Zoom
* Pan temporal

---

## 🧩 10. Flujo resumido

```text
App Load
 → Init Managers
 → UI Ready
 → Image Selected
 → Canvas Render
 → Tool Active
 → User Interaction
 → Annotation Created
 → History Updated
```

---

## 🎯 Beneficios de este flujo

* Separación clara de responsabilidades
* Debugging predecible
* Fácil extensión de herramientas
* Evita efectos colaterales
* Control total del estado

---

## 📌 Relación con otros documentos

* Arquitectura general → `03-arquitectura.md`
* Patrones de diseño → `07-patrones-diseno.md`
* Gestión de estado → futuros documentos

---

**Última actualización**: Diciembre 2025
