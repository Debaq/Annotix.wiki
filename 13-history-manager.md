# ⏪ HistoryManager

El **HistoryManager** es el componente encargado de **gestionar el historial de acciones** del usuario en Annotix, permitiendo operaciones de **Undo / Redo** de forma consistente y predecible.

Su diseño sigue un comportamiento similar al **Command Pattern**, aunque implementado de forma pragmática y ligera.

---

## 🎯 Responsabilidades principales

El HistoryManager se encarga de:

* Registrar acciones del usuario
* Mantener el historial de estados
* Ejecutar undo y redo
* Garantizar consistencia del sistema
* Coordinar re-render tras cambios

❌ **No es responsable de**:

* Capturar eventos de mouse o teclado
* Renderizar el canvas
* Modificar directamente la UI

---

## 🧠 Rol dentro de la arquitectura

```text
Tool / Command
   ↓
HistoryManager
   ↓
CanvasManager.render()
```

El HistoryManager actúa como:

* *Registro de acciones*
* *Controlador de reversibilidad*
* *Fuente de verdad del estado previo*

---

## 🧩 Concepto de acción

Una **acción** representa un cambio significativo en el sistema.

Ejemplos:

* Crear anotación
* Eliminar anotación
* Mover anotación
* Modificar dimensiones

Cada acción debe poder:

* Aplicarse
* Revertirse

---

## 🗂️ Estructura interna

El HistoryManager utiliza dos pilas:

```text
undoStack ← acciones pasadas
redoStack ← acciones revertidas
```

Estado conceptual:

```js
{
  undoStack: [],
  redoStack: []
}
```

---

## ➕ Registro de acciones

Cuando ocurre una acción:

1. Se crea un objeto acción
2. Se guarda en `undoStack`
3. Se limpia `redoStack`
4. Se ejecuta la acción

Esto garantiza una línea de tiempo coherente.

---

## ↩️ Undo

Flujo de undo:

1. Se toma la última acción del `undoStack`
2. Se ejecuta su método de revertir
3. Se mueve a `redoStack`
4. Se solicita re-render

```text
undoStack.pop()
 → action.undo()
 → redoStack.push()
```

---

## ↪️ Redo

Flujo de redo:

1. Se toma la última acción del `redoStack`
2. Se vuelve a ejecutar
3. Se retorna a `undoStack`
4. Se re-renderiza

---

## 🧱 Granularidad del historial

No todo evento debe registrarse.

Se consideran acciones válidas:

* Cambios persistentes
* Operaciones reversibles

Se ignoran:

* Movimientos temporales
* Overlays
* Cambios visuales sin impacto en datos

Esto evita un historial ruidoso.

---

## ⚠️ Errores comunes

### ❌ Undo no restaura correctamente

* Acción mal definida
* Estado previo incompleto

### ❌ Redo inconsistente

* No limpiar redoStack al crear nueva acción

### ❌ Estado desincronizado

* Render sin restaurar datos

---

## 🧪 Buenas prácticas

* Las acciones deben ser inmutables
* Guardar solo el estado mínimo necesario
* No acceder directamente al canvas
* Centralizar el render tras undo/redo

---

## 📌 Relación con otros documentos

* KeyboardManager → `12-keyboard-manager.md`
* Flujo de la aplicación → `08-flujo-aplicacion.md`
* Patrones de diseño → `07-patrones-diseno.md`

---

**Última actualización**: Diciembre 2025
