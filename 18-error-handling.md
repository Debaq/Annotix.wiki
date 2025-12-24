# ❌ Manejo de Errores (Error Handling)

Este documento describe cómo la aplicación maneja errores, estados inválidos y situaciones inesperadas sin romper el flujo ni dejar la UI en un estado inconsistente.

---

## 🎯 Objetivo del Error Handling

El sistema de manejo de errores busca:

* Evitar crashes de la aplicación
* Mantener el estado consistente
* Hacer visibles los errores durante desarrollo
* Permitir recuperación controlada

> Un error no manejado es peor que una funcionalidad incompleta.

---

## 🧠 Principio Fundamental

> **Los errores no se ocultan, se controlan y se comunican**

Esto implica:

* No usar `try/catch` silenciosos
* No ignorar estados inválidos
* Emitir eventos de error cuando corresponde

---

## 🧱 Tipos de Errores

### 1️⃣ Errores de Estado

Ocurren cuando una acción se ejecuta en un contexto inválido.

Ejemplos:

* Activar una herramienta sin canvas
* Hacer undo sin historial
* Dibujar sin imagen cargada

Manejo:

```js
if (!this.canvas) {
  eventBus.emit('error:state', {
    source: 'ToolManager',
    message: 'Canvas no inicializado'
  });
  return;
}
```

---

### 2️⃣ Errores de Usuario

Acciones válidas pero sin efecto.

Ejemplos:

* Click en botón deshabilitado
* Repetir undo sin cambios

Manejo:

* No lanzar excepción
* Actualizar UI para reflejar el estado

---

### 3️⃣ Errores Técnicos

Problemas internos o inesperados.

Ejemplos:

* Excepción en listener
* Datos corruptos

Manejo:

```js
try {
  processAction();
} catch (err) {
  eventBus.emit('error:runtime', {
    error: err,
    context: 'HistoryManager'
  });
}
```

---

## 📡 Eventos de Error

Todos los errores se comunican vía Event Bus.

Convención:

* `error:state`
* `error:user`
* `error:runtime`

Ejemplo:

```js
eventBus.emit('error:state', {
  source: 'CanvasManager',
  message: 'Imagen no cargada'
});
```

---

## 🎨 Rol del UIManager

El UIManager es el único responsable de:

* Mostrar mensajes al usuario
* Loggear errores visualmente
* Deshabilitar controles

Ejemplo:

```js
eventBus.on('error:state', showWarning);
```

Nunca:

* Lanza errores
* Corrige estado

---

## 🛑 Early Returns

Se privilegia el patrón **fail fast**:

```js
if (!this.activeTool) return;
```

Ventajas:

* Código más claro
* Menos anidamiento
* Errores visibles

---

## 🧨 Errores Comunes

### Silenciar errores

❌ `catch (e) {}`

✔ Emitir evento de error

---

### Corregir estado automáticamente

❌ Activar tool por defecto

✔ Notificar estado inválido

---

### UI tomando decisiones lógicas

❌ UI valida estado

✔ Managers validan, UI refleja

---

## 🔍 Debugging

Durante desarrollo:

```js
eventBus.on('error:*', console.error);
```

Permite:

* Detectar errores temprano
* Rastrear origen

---

## ✅ Beneficios

* Sistema robusto
* UI predecible
* Menos bugs silenciosos
* Arquitectura clara

---

## 📌 Conclusión

El manejo de errores es parte de la arquitectura, no un parche. Un sistema que comunica sus errores es más fácil de mantener, depurar y escalar.

> Los errores bien manejados construyen confianza en el sistema.
