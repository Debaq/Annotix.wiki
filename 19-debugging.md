# 🐞 Debugging

Este documento describe la estrategia de **debugging del sistema**, cómo identificar errores reales, rastrear el flujo de eventos y aislar fallos en una arquitectura basada en managers y Event Bus.

---

## 🎯 Objetivo del Debugging

El objetivo no es solo "arreglar bugs", sino:

* Entender el flujo completo de la aplicación
* Detectar errores de arquitectura y no solo de código
* Aislar el origen real de un problema
* Evitar soluciones parche

> Un bug que no se entiende vuelve a aparecer.

---

## 🧠 Principio Fundamental

> **Debugear el flujo, no solo la función**

En una arquitectura desacoplada:

* El error rara vez está donde se manifiesta
* El problema suele ser de orden, estado o evento

---

## 🔄 Debugging Basado en Eventos

La herramienta principal de debugging es el **Event Bus**.

### Log global de eventos

```js
eventBus.on('*', (event, payload) => {
  console.log(`[EVENT] ${event}`, payload);
});
```

Permite:

* Ver el orden real de ejecución
* Detectar eventos que no se disparan
* Confirmar payloads

---

## 🧩 Flujo Típico de Debugging

Cuando algo "no funciona":

1️⃣ ¿El evento se emite?

* Agregar `console.log` antes del `emit`

2️⃣ ¿Alguien lo escucha?

* Buscar `eventBus.on('evento')`

3️⃣ ¿El handler se ejecuta?

* Log al inicio del callback

4️⃣ ¿El estado es válido?

* Verificar dependencias inicializadas

---

## 🔍 Debugging por Manager

### UIManager

Problemas comunes:

* Botón no responde

Checklist:

* ¿Se registró el listener del botón?
* ¿Se emite el evento UI?
* ¿El botón está deshabilitado por estado?

---

### ToolManager

Problemas comunes:

* Herramienta no cambia

Checklist:

* ¿Evento `ui:tool-selected` llega?
* ¿`setTool` se ejecuta?
* ¿La herramienta existe?

---

### CanvasManager

Problemas comunes:

* No se puede interactuar con el canvas

Checklist:

* ¿Imagen cargada?
* ¿Tool activa?
* ¿Eventos de mouse correctos?

---

### GalleryManager

Problemas comunes:

* Cambiar imagen rompe el estado

Checklist:

* ¿Se emite `image:changed`?
* ¿Se limpió el canvas?
* ¿Se reseteó el historial?

---

### HistoryManager

Problemas comunes:

* Undo/Redo no funciona

Checklist:

* ¿Se registran snapshots?
* ¿Se respeta el orden?
* ¿Canvas está listo?

---

## 🧨 Bugs Reales y Causas Frecuentes

### "El shortcut funciona pero el botón no"

Causas típicas:

* UI emite evento distinto
* Botón no registrado
* Estado UI desincronizado

Solución:

* Unificar eventos UI
* Usar UIManager como intermediario

---

### "No pasa nada y no hay errores"

Causas típicas:

* Evento no emitido
* Listener registrado tarde
* Early return silencioso

Solución:

* Loggear eventos
* Verificar orden de init

---

## 🛠️ Herramientas Útiles

* `console.group()` para flujos
* Flags de debug
* Logs por dominio

Ejemplo:

```js
console.group('Tool Change');
console.log(tool);
console.groupEnd();
```

---

## ❌ Anti-patrones de Debugging

* Arreglar sin entender
* Agregar timeouts
* Forzar estados
* Duplicar lógica

---

## ✅ Beneficios de esta Estrategia

* Bugs reproducibles
* Menos regresiones
* Arquitectura más limpia
* Mejor mantenimiento

---

## 📌 Conclusión

El debugging efectivo en este sistema consiste en seguir el flujo de eventos y validar estados, no en parchar síntomas.

> Cuando el flujo es claro, los bugs dejan de ser misteriosos.
