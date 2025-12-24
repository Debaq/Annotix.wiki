# ⚙️ Instalación

Este documento describe cómo instalar y ejecutar **Annotix** en un entorno local, tanto para **uso normal** como para **desarrollo**.

Annotix es una aplicación **100% frontend** que se ejecuta en el navegador, con un **connector opcional en Python** para tareas de *Machine Learning*.

---

## 📋 Requisitos previos

### 🧰 Requisitos mínimos

Para ejecutar Annotix necesitas:

* Navegador moderno:

  * Google Chrome (recomendado)
  * Microsoft Edge
  * Firefox (funcional, con limitaciones menores en PWA)

* Sistema operativo:

  * Windows
  * Linux
  * macOS

> ⚠️ No se recomienda abrir `index.html` directamente con doble clic, ya que algunas funcionalidades (PWA, Service Worker, módulos JS) requieren un servidor HTTP.

---

## 📦 Obtener el proyecto

Clona el repositorio desde GitHub:

```bash
git clone https://github.com/Annotix/Annotix.git
cd Annotix
```

O bien descarga el ZIP y extrae su contenido.

---

## 🚀 Ejecución rápida (recomendada)

La forma más simple de ejecutar Annotix es utilizando un **servidor local**.

### Opción A – Live Server (VS Code)

1. Abre el proyecto en **Visual Studio Code**
2. Instala la extensión **Live Server**
3. Haz clic derecho sobre `index.html`
4. Selecciona **"Open with Live Server"**

La aplicación se abrirá automáticamente en el navegador.

✅ Esta opción habilita correctamente:

* Módulos ES6
* Service Worker
* Shortcuts
* Carga de recursos

---

### Opción B – Servidor HTTP simple

Si tienes Python instalado:

```bash
python -m http.server 5500
```

Luego abre en el navegador:

```
http://localhost:5500
```

También puedes usar Node.js:

```bash
npx serve .
```

---

## 📱 Progressive Web App (PWA)

Annotix soporta ejecución como **PWA**.

### Instalación como aplicación

1. Ejecuta Annotix desde un servidor HTTP
2. Abre la aplicación en Chrome o Edge
3. Aparecerá el ícono **"Instalar"** en la barra de direcciones
4. Instala la app

Esto permite:

* Uso en ventana independiente
* Cacheo de recursos
* Experiencia similar a app de escritorio

---

## 🔌 Connector de Machine Learning (opcional)

Annotix incluye un **connector en Python** para:

* Entrenamiento de modelos
* Inferencia
* Integración con YOLO (Ultralytics)

### Requisitos del connector

* Python 3.9 o superior
* pip

### Instalación del connector

```bash
cd connector
pip install -r requirements.txt
```

### Ejecución del connector

```bash
python motor_server.py
```

El connector se ejecuta como un servicio local y se comunica con el frontend.

> 📌 El uso del connector es opcional. Annotix puede utilizarse únicamente como herramienta de anotación sin ML.

---

## 🌐 Configuración de CORS y seguridad

Algunas funciones avanzadas (inferencias, PWA, Service Worker) **no funcionarán** si:

* Se abre el archivo vía `file://`
* El navegador bloquea el acceso a storage

Por eso **siempre se recomienda usar un servidor local**.

---

## 🧪 Verificación de la instalación

Una instalación correcta cumple lo siguiente:

* La aplicación carga sin errores en consola
* Se pueden seleccionar imágenes
* Las herramientas de anotación funcionan
* Los shortcuts responden
* El Service Worker se registra correctamente

---

## ❗ Problemas comunes

| Problema               | Causa común        | Solución         |
| ---------------------- | ------------------ | ---------------- |
| Pantalla en blanco     | Abrir sin servidor | Usar Live Server |
| SW no registrado       | Protocolo inválido | Usar http://     |
| Shortcuts no funcionan | Focus incorrecto   | Click en canvas  |

Más detalles en:

👉 **[Troubleshooting](41-troubleshooting.md)**

---

## 🚀 Próximo paso

Continúa con:

👉 **[03 - Arquitectura General](03-arquitectura.md)** – Cómo está diseñado Annotix a alto nivel

---

<div align="center">

**Annotix Documentation**
Instalación y Setup

</div>
