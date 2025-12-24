# 🧩 Patrones de Diseño

Este documento describe los **patrones de diseño utilizados en Annotix**, explicando cómo se organizan los componentes internos del sistema y por qué estas decisiones mejoran la mantenibilidad, escalabilidad y claridad del código.

Annotix no sigue un framework tradicional, pero sí aplica **patrones clásicos de ingeniería de software** adaptados a JavaScript moderno.

---

## 🎯 Objetivos de diseño

Los patrones utilizados buscan:

* Reducir el acoplamiento entre módulos
* Facilitar la extensión de funcionalidades
* Evitar dependencias circulares
* Mejorar el debugging
* Permitir crecimiento progresivo del proyecto

---

## 🧠 Manager Pattern

### Descripción

Annotix organiza su lógica principal en **managers**, cada uno responsable de un área específica del sistema.

Ejemplos:

* `CanvasManager`
* `ToolManager`
* `ProjectManager`
* `GalleryManager`
* `ShortcutManager`

Cada manager:

* Mantiene su propio estado
* Expone una API clara
* No accede directamente al DOM salvo que sea su responsabilidad

---

### Beneficios

* Separación clara de responsabilidades
* Código más legible
* Cambios localizados
* Facilita testing manual

Este patrón reemplaza la necesidad de un framework MVC completo.

---

## 📡 Event Bus / Pub-Sub

### Descripción

Annotix utiliza un **Event Bus** para la comunicación entre módulos.

Los componentes:

* Publican eventos
* Se suscriben a eventos
* No se conocen directamente entre sí

Ejemplos de eventos:

* `tool:changed`
* `image:selected`
* `annotation:created`
* `project:loaded`

---

### Beneficios

* Desacoplamiento total
* Permite agregar nuevas funcionalidades sin modificar código existente
* Reduce efectos colaterales

Este patrón es clave para evitar bugs difíciles de rastrear.

---

## 🛠 Tool Pattern

### Descripción

Las herramientas de Annotix (select, pan, bbox, etc.) siguen un patrón común.

Cada tool:

* Implementa una interfaz común
* Maneja eventos del mouse/teclado
* No renderiza directamente (delegado al canvas)

Ejemplo conceptual:

* `onMouseDown`
* `onMouseMove`
* `onMouseUp`
* `onKeyDown`

---

### Beneficios

* Permite agregar herramientas nuevas fácilmente
* Evita lógica duplicada
* Aísla errores por herramienta

---

## 🖼 Canvas Abstraction

### Descripción

El Canvas no es accedido directamente por todas las partes del sistema.

Existe una **capa de abstracción** que:

* Centraliza el renderizado
* Gestiona zoom y pan
* Maneja transformaciones

Esto evita que cada herramienta implemente su propia lógica gráfica.

---

## 🧩 State Isolation

### Descripción

Cada módulo mantiene su propio estado interno.

Ejemplos:

* El tool activo vive en `ToolManager`
* La imagen activa vive en `ProjectManager`
* El zoom/pan vive en `CanvasManager`

No existe un estado global monolítico.

---

### Beneficios

* Menor riesgo de efectos colaterales
* Debugging más sencillo
* Mayor claridad mental del sistema

---

## 🧭 Command-like behavior (implícito)

Algunas acciones del sistema se comportan como **comandos**:

* Cambiar herramienta
* Crear anotación
* Eliminar anotación

Esto facilita:

* Extensiones futuras (undo/redo)
* Registro de acciones

---

## ⚖️ Trade-offs

### Ventajas

* Arquitectura clara
* Código extensible
* Fácil de razonar

### Limitaciones

* Requiere disciplina en el diseño
* Más archivos y abstracciones
* Curva inicial mayor que scripts simples

Estas decisiones son conscientes y alineadas con un proyecto escalable.

---

## 🔗 Relación con problemas comunes

Muchos bugs típicos (tools que no responden, shortcuts inconsistentes, estados desincronizados) suelen originarse cuando:

* Se rompe el Event Bus
* Se accede directamente al canvas
* Se mezclan responsabilidades

Esta arquitectura ayuda a detectarlos rápidamente.

---

## 🚀 Próximo paso

Continúa con:

👉 **[08 - Flujo de la Aplicación](08-flujo-aplicacion.md)** – Cómo interactúan los componentes en tiempo real

---

<div align="center">

**Annotix Documentation**
Patrones de Diseño

</div>
