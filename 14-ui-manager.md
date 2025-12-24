# 🎨 UIManager

El **UIManager** es el componente encargado de **coordinar el estado visual de la interfaz de usuario** en Annotix. Su objetivo es mantener la UI sincronizada con el estado interno del sistema sin mezclar lógica de negocio con manipulación directa del DOM.

Este documento describe cómo se gestiona la UI, cómo se conecta con los managers internos y por qué su correcta implementación evita bugs comunes de botones y estados inconsistentes.

---

## 🎯 Responsabilidades principales

El UIManager se encarga de:

* Sincronizar botones con la tool activa
* Actualizar estados visuales (activo / deshabilitado)
* Reflejar cambios del sistema en la UI
* Centralizar la manipulación del DOM
* Escuchar eventos del sistema y reaccionar visualmente

❌ **No es responsable de**:

* Lógica de herramientas
* Manejo de eventos de mouse del canvas
* Ejecución de comandos (undo, redo)
* Gestión de datos o anotaciones

---

## 🧠 Rol dentro de la arquitectura

```text
Managers internos
   ↓ (events)
UIManager
   ↓
DOM / Interfaz
```

El UIManager actúa como:

* *Adaptador* entre estado interno y UI
* *Observador* del sistema
* *Fuente única de verdad visual*

---

## 🧩 Inicialización

Durante el arranque de la aplicación:

1. Se referencian elementos del DOM
2. Se registran listeners de botones
3. Se suscribe a eventos del sistema
4. Se establece el estado visual inicial

Ejemplo conceptual:

```js
uiManager.init()
uiManager.bindButtons()
uiManager.subscribeEvents()
```

---

## 🔘 Gestión de botones

Cada botón de la UI:

* Representa una acción o tool
* Tiene un estado visual asociado
* No ejecuta lógica directamente

Flujo típico:

```text
Click botón
 → UIManager
 → ToolManager / HistoryManager
```

Esto evita duplicación de lógica y estados inconsistentes.

---

## 🎛️ Sincronización con ToolManager

Cuando cambia la tool activa:

1. ToolManager emite `tool:changed`
2. UIManager recibe el evento
3. Se actualiza el botón activo
4. Se limpian estados anteriores

Esto asegura:

* Botón correcto resaltado
* UI consistente con el sistema

---

## 🔄 Actualización del estado visual

El UIManager maneja estados como:

* Tool activa
* Botones deshabilitados
* Indicadores de acción
* Estados temporales

Ejemplos:

* Activar clase `active`
* Desactivar botones inválidos
* Mostrar tooltips o hints

---

## ⚠️ Errores comunes

### ❌ El botón no hace nada

Causas frecuentes:

* Listener no registrado en UIManager
* Acción ejecutada fuera del manager
* Estado visual no sincronizado

### ❌ El shortcut funciona pero el botón no

* UI no suscrita a `tool:changed`
* Estado actualizado solo por teclado

### ❌ Botón activo incorrecto

* No limpiar estados previos
* Múltiples fuentes de verdad visual

---

## 🧪 Buenas prácticas

* Toda manipulación del DOM debe pasar por UIManager
* No ejecutar lógica de negocio desde botones
* Usar eventos para sincronización
* Mantener el estado visual derivado del estado real

---

## 📌 Relación con otros documentos

* ToolManager → `10-tool-manager.md`
* KeyboardManager → `12-keyboard-manager.md`
* Flujo de la aplicación → `08-flujo-aplicacion.md`

---

**Última actualización**: Diciembre 2025
