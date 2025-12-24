# 🧱 Stack Tecnológico

Este documento describe el **stack tecnológico utilizado en Annotix**, explicando las tecnologías elegidas, su rol dentro del sistema y las razones detrás de cada decisión.

El stack fue seleccionado priorizando:

* Simplicidad
* Portabilidad
* Rendimiento
* Facilidad de mantenimiento
* Uso educativo y profesional

---

## 🌐 Frontend

Annotix es una aplicación **frontend-first**, ejecutada completamente en el navegador.

### JavaScript (ES6+)

**Rol:**

* Lenguaje principal de la aplicación
* Control de lógica, estado y flujos internos

**Motivación:**

* No requiere build system complejo
* Soporte nativo en navegadores modernos
* Facilita el debugging
* Ideal para enseñanza y extensibilidad

Annotix evita frameworks pesados (React, Vue, Angular) para mantener:

* Curva de aprendizaje baja
* Control total sobre el DOM
* Menor complejidad arquitectónica

---

### HTML5

**Rol:**

* Estructura base de la aplicación

**Uso clave:**

* Definición del canvas
* Layout principal
* Carga de módulos JS

---

### CSS3

**Rol:**

* Estilos visuales y layout

**Características:**

* Organización modular por archivos
* Uso de variables CSS
* Soporte responsive

Esto permite personalización sencilla sin modificar la lógica.

---

## 🎨 Canvas API

**Rol:**

* Renderizado de imágenes
* Dibujo de anotaciones
* Interacción directa con el usuario

**Motivación:**

* Alto rendimiento
* Control preciso de píxeles
* Ideal para herramientas de anotación

El uso del Canvas API permite implementar herramientas avanzadas como:

* Zoom y pan
* Selección precisa
* Dibujo dinámico

---

## 📦 Progressive Web App (PWA)

Annotix está diseñado como **PWA**.

### Tecnologías involucradas

* Service Worker (`sw.js`)
* Web App Manifest (`manifest.json`)
* Cache API

**Beneficios:**

* Uso offline
* Instalación como app
* Mejor experiencia de usuario

La PWA está integrada sin acoplarse a la lógica central.

---

## 🌐 Internacionalización (i18n)

**Rol:**

* Soporte multi-idioma

**Implementación:**

* Archivos JSON por idioma
* Carga dinámica

**Ventajas:**

* Fácil agregar nuevos idiomas
* Sin dependencias externas

---

## 💾 Persistencia local

Annotix utiliza almacenamiento local del navegador.

### Tecnologías

* IndexedDB
* LocalStorage (para configuraciones livianas)

**Motivación:**

* Permite trabajo offline
* No requiere backend obligatorio
* Buen rendimiento para datasets medianos

---

## 🤖 Machine Learning (opcional)

La integración con ML es externa y desacoplada.

### Python

**Rol:**

* Backend opcional
* Entrenamiento e inferencia

**Motivación:**

* Ecosistema ML maduro
* Integración con librerías existentes

---

### Ultralytics YOLO

**Rol:**

* Detección de objetos
* Entrenamiento de modelos

**Motivación:**

* Estado del arte
* Documentación amplia
* Comunidad activa

---

### ONNX

**Rol:**

* Formato intermedio de modelos

**Beneficios:**

* Portabilidad
* Posibilidad de inferencia en distintos entornos

---

## 🔌 Comunicación Frontend – Connector

La comunicación entre frontend y connector:

* Es opcional
* Se realiza vía servicios locales
* No bloquea el funcionamiento del frontend

Esto permite usar Annotix:

* Como herramienta de anotación pura
* Como plataforma completa de ML

---

## ⚖️ Trade-offs y decisiones

### Ventajas del stack

* Ligero
* Fácil de entender
* Portable
* Ideal para educación

### Limitaciones

* No pensado para datasets masivos
* No incluye backend distribuido
* Enfoque en uso local

Estas decisiones son conscientes y alineadas con los objetivos del proyecto.

---

## 🚀 Próximo paso

Continúa con:

👉 **[07 - Patrones de Diseño](07-patrones-diseno.md)** – Estructura interna del código

---

<div align="center">

**Annotix Documentation**
Stack Tecnológico

</div>
