# 🧰 ToolManager

El **ToolManager** es el componente encargado de **gestionar las herramientas de interacción** del usuario (select, pan, bbox, draw, etc.).

Su función principal es **controlar qué tool está activa**, delegar eventos y garantizar que **solo una herramienta procese la interacción a la vez**.

---

## 🎯 Responsabilidades principales

El ToolManager se encarga de:

* Registrar las tools disponibles
* Activar y desactivar herramientas
* Mantener referencia a la tool activa
* Delegar eventos provenientes del CanvasManager
* Coordinar shortcuts temporales
* Evitar conflictos entre herramientas

❌ **No es responsable de**:

* Renderizado del canvas
* Lógica interna de cada tool
* Estado visual de botones
* Manejo directo de eventos DOM

---

## 🧠 Rol dentro de la arquitectura

```text
CanvasManager
   ↓
ToolManager
   ↓
Tool activa
```

El ToolManager actúa como:

* *Router* de eventos de interacción
* *Controlador de estado* de herramientas
* *Punto único de decisión* sobre qué tool responde

---

## 🧩 Registro de tools

Las tools se registran al iniciar la aplicación:

```js
toolManager.register('select', new SelectTool())
toolManager.register('pan', new PanTool())
toolManager.register('bbox', new BBoxTool())
```

Internamente:

* Se almacenan en un mapa
* Se identifican por un nombre único
* No se instancian dinámicamente

---

## ▶️ Activación de una tool

Cuando una tool es activada:

1. Se desactiva la tool actual (si existe)
2. Se actualiza la referencia interna
3. Se llama a `onActivate()`
4. Se notifica al resto del sistema

```text
UI / Shortcut
   ↓
ToolManager.setTool()
   ↓
Tool.onActivate()
```

Esto garantiza:

* Estado consistente
* Una sola tool activa

---

## ⏸️ Desactivación

Al cambiar de tool:

* Se llama a `onDeactivate()`
* Se limpia cualquier estado temporal
* Se evita que eventos queden colgados

Esto es clave para prevenir:

* Arrastres fantasma
* Overlays persistentes
* Estados inconsistentes

---

## 🖱️ Delegación de eventos

El ToolManager **no genera eventos**, solo los recibe del CanvasManager.

Eventos soportados:

```js
onMouseDown()
onMouseMove()
onMouseUp()
onWheel()
```

Flujo:

```text
Evento
 → CanvasManager
 → ToolManager
 → Tool activa
```

Si no hay tool activa, el evento se ignora.

---

## ⌨️ Shortcuts temporales

Algunas tools pueden activarse temporalmente:

Ejemplo:

* Mantener presionada la barra espaciadora → Pan

Flujo:

1. `KeyboardManager` detecta tecla
2. `ToolManager` guarda tool previa
3. Activa tool temporal
4. Al soltar, restaura la tool original

Esto evita:

* Cambios permanentes innecesarios
* Pérdida del contexto del usuario

---

## ⚠️ Errores comunes

### ❌ La tool está activa pero no responde

Causas típicas:

* Eventos no delegados desde CanvasManager
* Tool no registrada correctamente
* `onActivate()` no ejecutado

### ❌ El pan funciona con mouse pero no con botón

* Tool no activada desde UI
* Shortcut temporal sobrescribiendo estado

### ❌ Conflicto entre tools

* Falta de `onDeactivate()`
* Estado interno no reseteado

---

## 🧪 Buenas prácticas

* Cada tool debe ser **autónoma**
* Nunca asumir que una tool siempre está activa
* Limpiar estado en `onDeactivate()`
* No acceder directamente a otros managers

---

## 📌 Relación con otros documentos

* CanvasManager → `09-canvas-manager.md`
* Shortcuts → `KeyboardManager` (próximo)
* Patrones de diseño → `07-patrones-diseno.md`

---

**Última actualización**: Diciembre 2025
