# 🚀 Inicialización de la Aplicación (App Init)

Este documento describe el proceso completo de arranque de la aplicación, el orden de inicialización de los distintos managers y la razón técnica detrás de cada paso.

---

## 🎯 Objetivo del App Init

El objetivo del proceso de inicialización es:

* Garantizar que todos los managers estén disponibles antes de ser usados
* Evitar condiciones de carrera y estados inconsistentes
* Centralizar la configuración global de la aplicación
* Permitir una arquitectura escalable y mantenible

La inicialización **no contiene lógica de negocio**, solo configuración y wiring.

---

## 🧠 Principio Clave

> **Nada debería ejecutarse antes de estar correctamente inicializado**

Esto significa:

* Ningún evento se emite antes de registrar listeners
* Ningún manager accede a otro que aún no existe
* Ningún input del usuario se procesa antes de que el estado esté listo

---

## 🧩 Componentes Inicializados

Durante el arranque se inicializan los siguientes componentes:

1. EventBus
2. CanvasManager
3. ToolManager
4. KeyboardManager
5. HistoryManager
6. GalleryManager
7. UIManager

Este orden **no es arbitrario**.

---

## 🔄 Orden de Inicialización y Justificación

### 1️⃣ EventBus

```js
eventBus = new EventBus();
```

* Es el sistema nervioso de la aplicación
* Todos los managers dependen de él
* Debe existir antes de cualquier comunicación

---

### 2️⃣ CanvasManager

```js
canvasManager = new CanvasManager(eventBus);
```

* Es el núcleo visual
* Otros managers necesitan acceso al canvas
* Se prepara el contexto gráfico

---

### 3️⃣ ToolManager

```js
toolManager = new ToolManager(canvasManager, eventBus);
```

* Depende del canvas
* Registra herramientas disponibles
* No debe activarse antes del canvas

---

### 4️⃣ KeyboardManager

```js
keyboardManager = new KeyboardManager(eventBus, toolManager);
```

* Escucha inputs globales
* Emite acciones, no ejecuta lógica directa
* Requiere herramientas ya registradas

---

### 5️⃣ HistoryManager

```js
historyManager = new HistoryManager(eventBus, canvasManager);
```

* Escucha acciones ya procesadas
* Depende del canvas listo
* Registra estados válidos

---

### 6️⃣ GalleryManager

```js
galleryManager = new GalleryManager(eventBus);
```

* Maneja contexto de imagen
* Notifica cambios al resto del sistema
* No interactúa directamente con el canvas

---

### 7️⃣ UIManager

```js
uiManager = new UIManager(eventBus);
```

* Capa superior
* Solo escucha y emite eventos
* Nunca debe inicializarse antes que los managers lógicos

---

## 🧱 Archivo de Bootstrap

El proceso suele centralizarse en un archivo tipo:

```text
src/
 └─ app-init.js
```

Ejemplo simplificado:

```js
export function initApp() {
  const eventBus = new EventBus();

  const canvasManager = new CanvasManager(eventBus);
  const toolManager = new ToolManager(canvasManager, eventBus);
  const keyboardManager = new KeyboardManager(eventBus, toolManager);
  const historyManager = new HistoryManager(eventBus, canvasManager);
  const galleryManager = new GalleryManager(eventBus);
  const uiManager = new UIManager(eventBus);

  eventBus.emit('app:ready');
}
```

---

## 📡 Evento `app:ready`

Una vez inicializado todo el sistema:

```js
eventBus.emit('app:ready');
```

Este evento indica que:

* La aplicación está lista para interacción
* Los listeners pueden activarse
* El UI puede habilitar controles

---

## ❌ Errores Comunes

### Inicializar UI primero

* Botones sin handlers
* Estados inválidos
* Herramientas no disponibles

### Emitir eventos antes de tiempo

* Eventos perdidos
* Estado incompleto

### Managers acoplados entre sí

* Difícil testeo
* Bugs en cascada

---

## ✅ Beneficios de este Enfoque

* Inicialización determinista
* Debugging predecible
* Arquitectura escalable
* Facilita tests unitarios
* Reduce bugs difíciles de reproducir

---

## 📌 Conclusión

El App Init define el **orden correcto del sistema**. Mantener este orden es crítico para la estabilidad de la aplicación y para permitir futuras extensiones sin romper funcionalidades existentes.

> Una buena arquitectura comienza **antes** de que el usuario haga clic.
