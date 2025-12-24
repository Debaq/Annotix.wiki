# ⚡ Performance

Este documento describe las decisiones de **rendimiento** tomadas en la aplicación, los cuellos de botella identificados y las estrategias utilizadas para mantener una experiencia fluida incluso en escenarios complejos.

---

## 🎯 Objetivo de Performance

El objetivo principal es:

* Mantener interacción fluida (60 FPS cuando sea posible)
* Evitar trabajo innecesario
* Escalar con número de herramientas, eventos e imágenes
* Priorizar percepción de rendimiento del usuario

> Performance no es optimización prematura, es diseño consciente.

---

## 🧠 Principios Fundamentales

### 1️⃣ No hacer trabajo innecesario

* No redibujar si no hubo cambios
* No recalcular estado global en cada evento

### 2️⃣ Optimizar caminos calientes

* Mouse move
* Pan / Zoom
* Dibujo interactivo

### 3️⃣ Estado mínimo compartido

* Cada manager maneja su propio estado
* Se evita sincronización costosa

---

## 🖼️ Canvas y Renderizado

### Render incremental

El CanvasManager:

* Redibuja solo cuando es necesario
* Evita `clear + redraw` completos
* Usa flags internos (`dirty`) cuando aplica

```js
if (!this.needsRedraw) return;
```

---

### Separación imagen / overlays

* Imagen base se renderiza una vez
* Overlays (bounding boxes, selección) se redibujan

Esto reduce significativamente el costo de render.

---

## 🧰 Herramientas (Tools)

### Activación única

* Solo una tool activa
* Listeners se adjuntan/desadjuntan

Beneficio:

* Menos handlers ejecutándose
* Menor overhead por evento

---

### Mouse Move controlado

* No toda tool reacciona a `mousemove`
* Early return si no está activa

```js
onMouseMove(e) {
  if (!this.active) return;
}
```

---

## 🔄 Event Bus y Performance

### Eventos semánticos

* Menos eventos genéricos
* Payloads pequeños

Ejemplo:

✔ `tool:changed`

❌ `state:update`

---

### Evitar cascadas

* Un evento no debe disparar muchos otros sin control
* Flujo claro y corto

---

## 🧠 Historial (Undo / Redo)

### Snapshots controlados

* No se guarda estado en cada pixel
* Solo en acciones completas

Beneficio:

* Menor uso de memoria
* Undo rápido

---

## 🎨 UI Performance

### Estado derivado

* UI no mantiene estado duplicado
* Reacciona a eventos

Beneficio:

* Menos renders
* Menos inconsistencias

---

### Batch de cambios

* Cambios visuales agrupados
* Evita reflow innecesario

---

## 🧪 Medición y Diagnóstico

Herramientas usadas:

* DevTools Performance
* FPS meter
* Logs temporales

Estrategia:

* Medir antes de optimizar
* Optimizar lo visible

---

## 🧨 Anti-patrones de Performance

* Redibujar todo en cada evento
* Sincronizar managers constantemente
* Guardar historial excesivo
* UI como fuente de verdad

---

## ✅ Beneficios del Enfoque

* Interacción fluida
* Escalabilidad
* Menor consumo de CPU
* Experiencia consistente

---

## 📌 Conclusión

El rendimiento es una consecuencia directa de una buena arquitectura. Al mantener responsabilidades claras, eventos semánticos y render controlado, la aplicación logra un balance entre simplicidad y eficiencia.

> Una app rápida se siente simple, aunque por dentro sea compleja.
