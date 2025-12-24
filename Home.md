# 🏠 Wiki de Annotix

Bienvenido a la **documentación técnica oficial de Annotix**, una aplicación web orientada a la anotación gráfica, edición visual y manipulación de elementos sobre un canvas interactivo.

Esta wiki describe en detalle la arquitectura interna, decisiones de diseño y funcionamiento de cada uno de los módulos principales del sistema.

---

## 📚 Índice Principal

### 🎯 Para empezar

* **[Introducción](01-introduccion)** — Visión general del proyecto y objetivos
* **[Instalación](02-instalacion)** — Requisitos y puesta en marcha
* **[Arquitectura General](03-arquitectura)** — Diseño de alto nivel del sistema
* **[Glosario](04-glosario)** — Términos y conceptos clave

### 🏗️ Arquitectura y Diseño

* **[Estructura del Proyecto](05-estructura-proyecto)** — Organización de carpetas y archivos
* **[Stack Tecnológico](06-stack-tecnologico)** — Tecnologías utilizadas y justificación
* **[Patrones de Diseño](07-patrones-diseno)** — Principios arquitectónicos aplicados
* **[Flujo de la Aplicación](08-flujo-aplicacion)** — Ciclo de vida y flujo de eventos

### 🎨 Núcleo del Canvas

* **[Canvas Manager](09-canvas-manager)** — Gestión central del canvas
* **[Tool Manager](10-tool-manager)** — Registro y control de herramientas
* **[Tools](11-tools)** — Implementación de herramientas (select, pan, draw, etc.)
* **[Keyboard Manager](12-keyboard-manager)** — Atajos de teclado y bindings
* **[History Manager](13-history-manager)** — Undo / Redo y gestión de acciones

### 🖥️ Interfaz de Usuario

* **[UI Manager](14-ui-manager)** — Estado visual y sincronización UI
* **[Gallery Manager](15-gallery-manager)** — Gestión de imágenes y navegación

### 🚀 Inicialización y Comunicación

* **[App Init](16-app-init)** — Secuencia de arranque de la aplicación
* **[Event Bus](17-event-bus)** — Sistema de eventos desacoplado

### 🛡️ Robustez y Mantenimiento

* **[Error Handling](18-error-handling)** — Manejo de errores y fallos controlados
* **[Debugging](19-debugging)** — Estrategias y técnicas de depuración
* **[Performance](20-performance)** — Consideraciones de rendimiento y optimización

---

## 🤝 Contribuir a la Wiki

Esta wiki está pensada como documentación técnica viva.

### Guías para contribuir:

1. Mantén el enfoque técnico y descriptivo
2. Usa Markdown estándar
3. Explica el *por qué*, no solo el *qué*
4. Incluye diagramas o ejemplos cuando aporten claridad
5. Actualiza este índice si agregas nuevas secciones

---

## 📌 Notas Finales

Esta documentación **no es un tutorial paso a paso**, sino una referencia técnica pensada para:

* Comprender la arquitectura interna
* Facilitar mantenimiento y extensión
* Justificar decisiones de diseño

---

<div align="center">

**Última actualización**: Diciembre 2025

[⬆️ Volver arriba](#-wiki-de-annotix)

</div>
