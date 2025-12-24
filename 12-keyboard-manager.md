# ⌨️ KeyboardManager

El **KeyboardManager** es el componente responsable de **gestionar los atajos de teclado** en Annotix. Centraliza la lógica de teclado para evitar conflictos, duplicaciones y comportamientos inconsistentes entre herramientas.

Este documento explica cómo se manejan los shortcuts, cómo interactúan con las tools y cuáles son los errores más comunes.

---

## 🎯 Responsabilidades principales

El KeyboardManager se encarga de:

* Registrar listeners globales de teclado
* Mapear teclas a acciones
* Activar tools temporales
* Ejecutar comandos globales (undo, redo, zoom)
* Prevenir conflictos con el navegador

❌ **No es responsable de**:

* Renderizado
* Lógica de herramientas
* Estado visual de la UI
* Manejo directo del canvas

---

## 🧠 Rol dentro de la arquitectura

```text
Keyboard Events
   ↓
KeyboardManager
   ↓
ToolManager / HistoryManager / CanvasManager
```

El KeyboardManager actúa como:

* *Intérprete* de entradas del teclado
* *Despachador* de comandos
* *Coordinador* de tools temporales

---

## 🧩 Inicialización

Durante el arranque:

1. Se registran `keydown` y `keyup`
2. Se define el mapa de shortcuts
3. Se activa el estado inicial

Ejemplo conceptual:

```js
{
  'KeyV': 'select',
  'KeyB': 'bbox',
  'Space': 'pan-temp',
  'Ctrl+Z': 'undo',
  'Ctrl+Y': 'redo'
}
```

---

## ⌨️ Shortcuts persistentes

Los shortcuts persistentes **cambian el estado del sistema**.

Ejemplos:

* `V` → SelectTool
* `B` → BBoxTool
* `D` → DrawTool

Flujo:

```text
KeyDown
 → KeyboardManager
 → ToolManager.setTool()
```

---

## ⏱️ Shortcuts temporales

Algunos shortcuts son **momentáneos**.

Ejemplo clásico:

* Mantener `Space` → PanTool
* Soltar `Space` → tool previa

Flujo:

1. Guardar tool activa
2. Activar tool temporal
3. Restaurar al soltar la tecla

Esto mejora la experiencia sin perder contexto.

---

## 🔁 Undo / Redo

Shortcuts comunes:

* `Ctrl + Z`
* `Ctrl + Y` / `Ctrl + Shift + Z`

Flujo:

```text
KeyboardManager
 → HistoryManager.undo()
 → CanvasManager.render()
```

Esto garantiza coherencia visual y de estado.

---

## 🔍 Prevención de conflictos

El KeyboardManager:

* Ignora eventos cuando el foco está en inputs
* Usa `preventDefault()` cuando corresponde
* Evita doble disparo de acciones

Ejemplo:

* Evitar scroll con `Space`
* Evitar zoom del navegador

---

## ⚠️ Errores comunes

### ❌ Shortcut no funciona

Causas típicas:

* Evento no registrado globalmente
* `event.key` vs `event.code`
* Foco en input o modal

### ❌ Tool queda bloqueada

* No restaurar tool previa
* `keyup` no detectado

### ❌ Acciones duplicadas

* Múltiples listeners
* Falta de control de estado

---

## 🧪 Buenas prácticas

* Usar `event.code` en lugar de `event.key`
* Centralizar todos los shortcuts aquí
* Separar shortcuts temporales y persistentes
* Documentar combinaciones

---

## 📌 Relación con otros documentos

* ToolManager → `10-tool-manager.md`
* Tools → `11-tools.md`
* Flujo de la aplicación → `08-flujo-aplicacion.md`

---

**Última actualización**: Diciembre 2025
