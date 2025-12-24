# 📡 Event Bus

Este documento describe el sistema de **Event Bus**, el mecanismo central de comunicación desacoplada entre los distintos módulos de la aplicación.

---

## 🎯 Propósito del Event Bus

El Event Bus permite que los distintos managers y componentes:

* Se comuniquen sin conocerse directamente
* Eviten dependencias circulares
* Mantengan una arquitectura modular y escalable
* Faciliten el debugging y la extensión del sistema

> El Event Bus es el **sistema nervioso** de la aplicación.

---

## 🧠 Principio Fundamental

> **Los módulos no se llaman entre sí, se comunican por eventos**

Esto implica:

* Ningún manager importa directamente a otro
* Toda interacción pasa por eventos semánticos
* El flujo es observable y trazable

---

## 🧩 ¿Qué es un Evento?

Un evento es un mensaje con:

* Un **nombre** (string)
* Un **payload** opcional (datos asociados)

Ejemplo:

```js
eventBus.emit('tool:changed', { tool: 'pan' });
```

---

## 🏗️ Implementación Base

Implementación simplificada del Event Bus:

```js
class EventBus {
  constructor() {
    this.listeners = new Map();
  }

  on(event, callback) {
    if (!this.listeners.has(event)) {
      this.listeners.set(event, []);
    }
    this.listeners.get(event).push(callback);
  }

  emit(event, payload) {
    if (!this.listeners.has(event)) return;
    this.listeners.get(event).forEach(cb => cb(payload));
  }
}
```

---

## 🔄 Flujo de Comunicación

Ejemplo completo:

1. UI emite una acción

```js
eventBus.emit('ui:tool-selected', { tool: 'select' });
```

2. ToolManager escucha el evento

```js
eventBus.on('ui:tool-selected', ({ tool }) => {
  this.setTool(tool);
});
```

3. ToolManager emite el cambio

```js
eventBus.emit('tool:changed', { tool });
```

4. UIManager reacciona

```js
eventBus.on('tool:changed', updateUI);
```

---

## 🧱 Convención de Nombres

Para mantener claridad y orden:

### Prefijos por dominio

* `ui:*` → eventos originados desde la interfaz
* `tool:*` → cambios de herramienta
* `canvas:*` → cambios gráficos
* `history:*` → undo / redo
* `image:*` → cambios de imagen
* `app:*` → estado global

Ejemplos:

* `ui:button-click`
* `tool:changed`
* `canvas:updated`
* `history:undo`
* `image:changed`
* `app:ready`

---

## 🧨 Errores Comunes

### Llamadas directas entre managers

❌ `toolManager.setTool()` desde UI

✔ Emitir evento `ui:tool-selected`

---

### Eventos genéricos

❌ `eventBus.emit('update')`

✔ `eventBus.emit('canvas:updated')`

---

### Payload ambiguo

❌ `{ data }`

✔ `{ tool, previousTool }`

---

## 🔍 Debugging con Event Bus

Ventajas clave:

* Se puede loggear todo el tráfico
* Fácil rastreo de flujo
* Permite crear un *event inspector*

Ejemplo:

```js
eventBus.on('*', (event, payload) => {
  console.log(event, payload);
});
```

---

## ✅ Beneficios del Enfoque

* Desacoplamiento total
* Alta mantenibilidad
* Fácil extensión
* Arquitectura limpia
* Ideal para aplicaciones interactivas complejas

---

## 📌 Conclusión

El Event Bus es la base que permite que la aplicación escale sin convertirse en un sistema frágil. Mantener eventos claros, semánticos y bien nombrados es clave para la estabilidad del proyecto.

> Un buen sistema de eventos hace que los bugs sean visibles antes de ser críticos.
    