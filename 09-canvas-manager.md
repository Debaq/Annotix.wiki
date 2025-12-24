# 🖼️ CanvasManager

El **CanvasManager** es uno de los componentes centrales de Annotix. Su responsabilidad principal es **gestionar el canvas HTML5**, coordinar el renderizado y actuar como punto de entrada de todos los eventos de interacción gráfica.

Este documento explica **qué hace**, **qué NO hace** y **cómo se relaciona con el resto del sistema**.

---

## 🎯 Responsabilidades principales

El CanvasManager es responsable de:

* Inicializar el elemento `<canvas>`
* Gestionar el contexto 2D
* Renderizar la imagen base
* Renderizar anotaciones persistentes
* Renderizar overlays temporales
* Administrar zoom y pan
* Normalizar eventos de mouse
* Delegar interacción a las tools activas

❌ **No es responsable de**:

* Lógica de herramientas
* Estado de la UI
* Atajos de teclado
* Historial (undo / redo)

---

## 🧠 Rol dentro de la arquitectura

```text
Eventos DOM
   ↓
CanvasManager
   ↓
ToolManager
   ↓
Tool activa
```

El CanvasManager actúa como:

* *Gateway* de eventos gráficos
* *Orquestador* del render
* *Adaptador* entre DOM y lógica

---

## 🧩 Inicialización

Durante el arranque de la aplicación:

1. Se obtiene la referencia al `<canvas>`
2. Se crea el contexto `2d`
3. Se configuran listeners de mouse
4. Se inicializa el estado interno

Estado típico:

```js
{
  zoom: 1,
  panX: 0,
  panY: 0,
  image: null,
  annotations: []
}
```

---

## 🔍 Sistema de coordenadas

Uno de los roles más importantes del CanvasManager es **traducir coordenadas**.

### Coordenadas involucradas:

* Coordenadas de pantalla (DOM)
* Coordenadas del canvas
* Coordenadas del mundo (imagen)

El flujo es:

```text
Mouse Event (clientX/Y)
 → Canvas Space
 → World Space
```

Esto permite:

* Zoom sin perder precisión
* Pan consistente
* Anotaciones independientes del nivel de zoom

---

## 🔎 Zoom y Pan

### Zoom

* Se aplica mediante transformaciones del contexto
* Mantiene el punto focal bajo el cursor
* Afecta solo al render, no a los datos

### Pan

* Desplazamiento del origen del canvas
* Puede activarse por tool dedicada o shortcut
* Se acumula en el estado interno

Errores comunes:

* Mezclar coordenadas sin normalizar
* Aplicar transformaciones directamente a los datos

---

## 🖌️ Pipeline de renderizado

El CanvasManager controla **todo el ciclo de render**:

```text
clear canvas
 → draw image
 → draw annotations
 → draw overlays
```

### Imagen base

* Siempre se dibuja primero
* Escalada y desplazada según zoom/pan

### Anotaciones

* Datos persistentes
* Renderizadas desde el modelo

### Overlays

* Temporales
* Usadas durante interacción (drag, preview)

---

## 🖱️ Manejo de eventos de mouse

El CanvasManager escucha:

* `mousedown`
* `mousemove`
* `mouseup`
* `wheel`

Flujo:

1. Captura evento DOM
2. Normaliza coordenadas
3. Llama a `ToolManager`
4. Solicita re-render si es necesario

Esto asegura:

* Un solo punto de entrada
* Comportamiento consistente

---

## 🔄 Comunicación con ToolManager

El CanvasManager **no conoce** la implementación de las tools.

Solo llama a una interfaz común:

```js
tool.onMouseDown(event, worldCoords)
tool.onMouseMove(event, worldCoords)
tool.onMouseUp(event, worldCoords)
```

Esto permite:

* Agregar nuevas tools sin modificar el canvas
* Mantener bajo acoplamiento

---

## ⚠️ Errores comunes

### ❌ El pan no funciona

Causas frecuentes:

* Tool de pan no activa
* Eventos no delegados correctamente
* Coordenadas no transformadas

### ❌ Zoom descontrolado

* Transformaciones acumuladas
* Falta de reset del contexto

### ❌ Anotaciones desalineadas

* Mezclar coordenadas de mundo y canvas

---

## 🧪 Buenas prácticas

* Resetear transformaciones antes de renderizar
* Centralizar el render en un solo método
* Nunca modificar datos por efecto visual
* Mantener el estado mínimo necesario

---

## 📌 Relación con otros documentos

* Flujo de la aplicación → `08-flujo-aplicacion.md`
* ToolManager → próximo documento
* Patrones de diseño → `07-patrones-diseno.md`

---

**Última actualización**: Diciembre 2025
